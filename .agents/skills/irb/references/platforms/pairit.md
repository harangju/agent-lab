# Pairit — Hosting Platform Privacy & IRB Reference

Platform-specific technical facts, code checks, and protocol boilerplate for studies hosted on **Pairit** (independent of institution).

- **Canonical live guide:** https://docs.pairium.ai/pairit/guides/irb-and-data-privacy/
- **CLI data deletion docs:** https://docs.pairium.ai/pairit/cli/#delete-study-data

---

## 1. Verified Platform Architecture & Security Facts

Use these exact facts in privacy/confidentiality sections (do not over-claim):

- **Application servers:** Google Cloud Platform (Cloud Run, `us-central1`, United States), stateless containers running as dedicated least-privilege service accounts; secrets in Google Cloud Secret Manager.
- **Study database:** Managed **MongoDB Atlas** (production uses a dedicated `pairit` database isolated from staging). Stores `sessions`, `events`, `chat_messages`, `groups`, `workspace_documents`, `workspace_updates`, and `timers`.
- **Media bucket:** Google Cloud Storage (`us-central1`, United States). Objects are readable by anyone with the URL (bucket is not listable). Use **only** for public study stimuli—never upload participant data or sensitive files.
- **Encryption:** HTTPS/TLS in transit (including verified TLS to MongoDB Atlas and GCS); managed AES-256 at rest; per-config LLM API keys are additionally encrypted at the application layer (AES-256-GCM bound to `configId` and provider).
- **Access control:** Researchers authenticate with an allowlisted Google account (`pairit login`). All config, export, summary, and deletion endpoints enforce strict ownership (`owner === user.id`). Platform administrators retain underlying GCP and MongoDB Atlas access for maintenance, backups, and operational support.

---

## 2. What Pairit Collects (and Does Not Collect)

### Prolific / anonymous runs (`?PROLIFIC_PID=...` or `requireAuth: false`)
- **Stored in MongoDB:** Random session UUID (`sessionId`), `configId`, provenance (`configRevision`, `configChecksum`, `labVersion`, `labRevision`), pseudonymous Prolific URL params (`PROLIFIC_PID`, `STUDY_ID`, `SESSION_ID`) when present, and study responses defined by `experiment.yaml` (`session_state`, survey answers, events, chat messages, workspace edits, timestamps).
- **Not stored in MongoDB:** Names, email addresses, IP addresses, geolocation, device fingerprints, or third-party analytics/trackers.
- **Cookies & headers:** One strictly necessary `HttpOnly`, `Secure`, `SameSite=Lax` cookie (`pairit_s_<sessionId>`) holding a random session secret (only its SHA-256 hash is stored server-side). Lab pages send `Referrer-Policy: no-referrer` and `Content-Security-Policy: frame-ancestors 'none'` so Prolific IDs do not leak via `Referer`. Group peers see only opaque IDs (`p_...`), never each other's `sessionId` or `PROLIFIC_PID`.
- **Transient cloud HTTP logs:** Google Cloud Run's standard HTTP request logs automatically retain transient network metadata (IP address, user-agent, request URL) under Google Cloud's default 30-day log retention. **Phrase IRB text accurately:** say the study application/database does not record IP addresses, and standard cloud server HTTP logs rotate automatically.

### Google sign-in trap (`requireAuth`)
- `requireAuth` defaults to **`true`** in Pairit. Participants entering via Prolific URL params bypass Google OAuth, **but** anyone opening the bare study URL without `?PROLIFIC_PID=...` will be prompted to sign in with Google, storing their Google `name`, `email`, `ipAddress`, and `userAgent` in MongoDB via Better Auth.
- For protocols stating no names/emails are collected, set **`requireAuth: false`** in `experiment.yaml` (or note explicitly that recruitment is strictly via Prolific links).

### Live AI agents (`agents:`) & `.ai` domain clarity
- If `experiment.yaml` does **not** define `agents:`, no participant data is sent to any LLM provider. Because Pairit's domain ends in `.ai` (`pairit.pairium.ai`), IRB reviewers routinely ask whether AI/ML agents participate; state explicitly in the protocol (`9.3`) that Pairit is used solely to host the study, match human participants, randomize conditions, and collect data, with no AI/ML models participating in the task.
- If `experiment.yaml` **does** define `agents:`, prompts and chat/workspace context are sent server-side to OpenAI or Anthropic using the **researcher's own API key** uploaded with the config (Pairit never falls back to a shared platform key). Disclose the LLM provider and API data-retention/no-training terms in the IRB and consent.

### Survey optionality & matchmaking timeout parity
- **`likert7` / `text` skip wording:** Items with `required: false` allow skipping by leaving the item blank (Pairit's `likert7` does not auto-render a `"Prefer not to answer"` option). Phrase consent and IRB text as *"skip any question by leaving it blank"* unless an explicit `"Prefer not to answer"` choice is added via `multiple_choice`.
- **`matchmaking` timeout & `end: true` screens:** When `timeoutTarget` points to an `end: true` page with `endRedirectUrl` and `allowRetake: false`, participants **cannot re-enter the matchmaking queue**; they are routed to the timeout screen and click **Continue** to return to Prolific. Use consistent wording across `experiment.yaml`, consent, recruitment, and IRB protocol sections (avoid saying "automatically redirected" in one place and "click Continue" in another).

### Custom HTML embeds (`type: html`)
- Run inside a sandboxed iframe and only persist what the script passes to `pairit.setState()` or `pairit.logEvent()`. Keep embeds self-contained (no external trackers, third-party scripts, or remote fonts).

---

## 3. Post-Payout Export, De-Identification & Deletion

1. **Export to institutional storage:** `pairit data export <configId>` (writes 7 files; only `{configId}-sessions.*` carries `prolific.*` columns—all other files key off `sessionId`).
2. **Strip Prolific IDs** from `{configId}-sessions.*` after payout verification to unlink Prolific IDs from the analysis dataset.
3. **Purge raw participant data from Pairit:**
   ```bash
   pairit data delete <configId>
   ```
   Permanently deletes all `sessions`, `events`, `chat_messages`, `groups`, `workspace_documents`, `workspace_updates`, and `timers` for `<configId>` (previews counts and live activity, offers a local JSON backup or export confirmation, and requires typing `<configId>`).
   - **Order matters:** Always run `pairit data delete <configId>` **before** `pairit config delete <configId>`. Deleting the config first removes only the config definition and leaves participant records orphaned without an owner check.
