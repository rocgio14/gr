# Install the pinned, pure-JS bcrypt dependency outside the n8n runtime.
FROM node:22-bookworm-slim AS bootstrap
RUN npm install --prefix /opt/gr-bootstrap --omit=dev --ignore-scripts --no-audit --no-fund --save-exact bcryptjs@3.0.2
RUN printf '%s\n' 'const bcrypt = require("bcryptjs");' 'const p = process.env.GR_OWNER_PASSWORD;' 'if (!p || p.length < 16 || Buffer.byteLength(p, "utf8") > 72) { console.error("Invalid owner password length"); process.exit(1); }' 'process.stdout.write(bcrypt.hashSync(p, 12));' > /opt/gr-bootstrap/hash.cjs \
 && GR_OWNER_PASSWORD=build-test-password-only node /opt/gr-bootstrap/hash.cjs >/dev/null
FROM docker.n8n.io/n8nio/n8n:3.4.4
USER root
COPY --from=bootstrap /opt/gr-bootstrap /opt/gr-bootstrap
RUN printf '%s\n' '#!/bin/sh' 'set -eu' ': "${GR_OWNER_PASSWORD:?Missing GR_OWNER_PASSWORD}"' ': "${N8N_ENCRYPTION_KEY:?Missing N8N_ENCRYPTION_KEY}"' ': "${N8N_INSTANCE_OWNER_EMAIL:?Missing owner email}"' ': "${RENDER_EXTERNAL_HOSTNAME:?Missing Render hostname}"' 'export N8N_INSTANCE_OWNER_PASSWORD_HASH="$(node /opt/gr-bootstrap/hash.cjs)"' 'unset GR_OWNER_PASSWORD' 'export N8N_HOST="$RENDER_EXTERNAL_HOSTNAME"' 'export N8N_EDITOR_BASE_URL="https://$RENDER_EXTERNAL_HOSTNAME/"' 'export WEBHOOK_URL="https://$RENDER_EXTERNAL_HOSTNAME/"' 'export N8N_PORT="${PORT:-5678}"' 'export N8N_LISTEN_ADDRESS="0.0.0.0"' 'exec /docker-entrypoint.sh start' > /usr/local/bin/gr-start && chmod 0755 /usr/local/bin/gr-start
USER node
ENTRYPOINT ["tini","--","/usr/local/bin/gr-start"]
