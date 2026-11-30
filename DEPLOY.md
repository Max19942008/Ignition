# Deploy

Every push to `master` deploys the website automatically
(`.github/workflows/deploy.yml`):

1. **check**: `yarn install`, typecheck, `next build`. This also runs on every pull request to `master`.
2. **image**: builds the Docker image on GitHub and pushes it to
   `ghcr.io/max19942008/ignition:<commit>` and `:latest`. The API URLs are baked in
   here from `API_DOMAIN` (repository variable, default `api.motopresto.online`).
3. **deploy**: connects to the VPS over SSH and runs `scripts/remote-deploy.sh`. The script:
   - fast-forwards the server checkout (`/home/ubuntu/apps/ignition`) to `master`;
   - pulls the new image and tags it `ignition:latest`;
   - restarts only the `web` container (`ignition-web`);
   - health-checks `GET /` inside the container;
   - if the health check fails, retags `ignition:previous` and restarts the old version.

The API and Caddy belong to the MotoHub repo, which deploys itself the same way.
The website joins its `motohub_default` network, and Caddy proxies
`motopresto.online` to `ignition-web:3000`.

## Setup (already done)

- VPS: `/home/ubuntu/apps/ignition` is a git clone of this repo with no local edits.
  The deploy key `github-actions-deploy-ignition` is in `~ubuntu/.ssh/authorized_keys`.
- GitHub secrets: `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`, `VPS_APP_DIR` (`VPS_PORT` optional).
- Optional repository variable `API_DOMAIN` to point the site at another API.

## Manual deploy / rollback

- Re-run a deploy from the **Actions** tab with **Run workflow**.
- On the VPS, return to the version before the last deploy:
  ```bash
  cd ~/apps/ignition
  docker tag ignition:previous ignition:latest
  docker compose -f docker-compose.prod.yml up -d --no-build --no-deps web
  ```
- If GitHub is down, build on the server instead with `./deploy.sh`.
