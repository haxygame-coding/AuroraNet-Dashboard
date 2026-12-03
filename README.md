# AuroraNet Dashboard

The web interface for an AuroraNet management server. It is a Next.js app
compiled to a static export and served by nginx, so it ships as a plain
container image with no Node.js runtime in production.

The dashboard talks to the management API over REST and gRPC and signs users in
through the identity provider configured on the server (the self-hosted
installer uses an embedded Dex instance).

## Requirements

- Node.js 20 or newer, and npm.
- A running management server to point at. The self-hosted installer publishes
  one at `https://<your-domain>`.

## Local development

```bash
npm ci
npm run dev
```

The dev server listens on <http://localhost:3000> and reads its runtime
configuration from `.local-config.json`, which points at a management API on
`http://localhost:8080` by default. Edit that file to target another server. It
is imported through the `@/config/local` path alias in `tsconfig.json`, so it is
not part of the production build.

## Configuration

In production the app reads `config.json` from its own web root. That file
contains placeholders such as `$AURORANET_MGMT_API_ENDPOINT` and `$AUTH_AUTHORITY`
rather than values. In the container image, `docker/init_react_envs.sh` expands
them from the environment at startup, which is how the same image is configured
for different deployments.

The variables that matter most:

| Variable | Purpose |
| --- | --- |
| `AURORANET_MGMT_API_ENDPOINT` | Public URL of the management REST API |
| `AURORANET_MGMT_GRPC_API_ENDPOINT` | Public URL of the management gRPC endpoint |
| `AUTH_AUTHORITY` | OIDC issuer URL |
| `AUTH_CLIENT_ID` | OIDC client ID |
| `AUTH_AUDIENCE` | Expected token audience |
| `AUTH_SUPPORTED_SCOPES` | Scopes requested at login, `openid profile email groups` by default |
| `USE_AUTH0` | `true` to use Auth0 instead of a generic OIDC provider |
| `AURORANET_CLOUD` | `true` for a hosted deployment |
| `AURORANET_LICENSED` | `true` when the server is licensed |

The complete list, with defaults, is in
[`config.json`](config.json). For certificates, the standard image also accepts
`LETSENCRYPT_DOMAIN` and `LETSENCRYPT_EMAIL` (Certbot) and `NGINX_SSL_PORT`.

## Build

```bash
npm run build
```

`next build` writes the static site to `out/`. `npm run postbuild` then moves the
inline scripts out of the generated HTML so a strict Content Security Policy can
be applied, and `npm start` serves the result on port 3000 for a local check.

## Tests

```bash
npm run lint        # ESLint
npm run test:unit   # Vitest
npm test            # Playwright end-to-end, needs a test environment
npm run storybook   # component workbench on port 6006
```

The end-to-end suite needs a local test server. Create it with
`npm run test:setup`, and remove it with `npm run test:clean` when you are done.

## Container image

Images are published as `ghcr.io/haxygame-coding/auroranet-dashboard`, with
`-rootless` and `-ubi` variants for Kubernetes and OpenShift. Usage, ports and
the variant differences are documented in [`docker/README.md`](docker/README.md).

## Related

- [AuroraNet](../auroranet-0.71.6/README.md): the server, agent and network
  services.
- [Guides](../auroranet-0.71.6/docs/guides/README.md): installation and
  operations documentation.

## License

Released under the GNU Affero General Public License v3.0. See [LICENSE](LICENSE).

_WireGuard_ is a registered trademark of Jason A. Donenfeld. AuroraNet is an
independent project and is not affiliated with or endorsed by the WireGuard
project.
