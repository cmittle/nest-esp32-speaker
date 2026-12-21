# TEMPLATE #

# Flash Instructions

1. Generate a unique per-unit `api.encryption.key` locally (for example, `openssl rand -base64 32`) and store it in your offline vault—never in Git.
2. Populate your local, gitignored `secrets.yaml` and flash the sanitized ESPHome configuration.
3. Verify boot logs and confirm the embedded `project.version` before final housing closure.