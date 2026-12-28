# unraid-templates

Community Applications XML templates for Unraid. Currently ships the full [OpenUEM](https://openuem.eu) stack (Unified Endpoint Manager).

## Install (one-time setup)

1. Create the shared docker network (Terminal on your Unraid box):

   ```bash
   docker network create openuem
   ```

2. Add this template repository to Community Applications:
   **Apps → Settings → Template Repositories →** add
   `https://github.com/Devority/unraid-templates`
   — or install each app from the Docker tab via **Add Container → Template**.

3. Install containers **in this order**:

   | # | Container | Notes |
   |---|-----------|-------|
   | 1 | `OpenUEM-DB` | PostgreSQL 17, keep autostart ON |
   | 2 | `OpenUEM-Certs` | One-shot bootstrap — generates CA, all certs and `nats.cfg`. **Do not enable autostart.** Start it, watch the log until it exits successfully |
   | 3 | `OpenUEM-OCSP` | OCSP responder |
   | 4 | `OpenUEM-NATS` | message bus |
   | 5–7 | `OpenUEM-Notification-Worker`, `OpenUEM-CertManager-Worker`, `OpenUEM-Agents-Worker` | background workers |
   | 8 | `OpenUEM-Console` | web UI at `https://<unraid-ip>:1323` |

4. Before first start of the console, set `JWT_KEY` to a random 32+ character string and consider changing the default `openuem` DB password (set the same value in every template's `DATABASE_URL`/`POSTGRES_PASSWORD`).

## Notes

- All containers live on the custom `openuem` bridge network and resolve each other by container name — no extra DNS needed.
- Data lives under `/mnt/user/appdata/openuem/` (postgres data, jetstream, generated certificates, nats config).
- `OpenUEM-Certs` is a one-shot init container. Re-run it only if you need to regenerate certificates.
- Upstream docs: <https://openuem.eu/docs/Installation/Server/docker>
