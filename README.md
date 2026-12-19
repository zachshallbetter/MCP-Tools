# MCP-Tools

**A browser automation toolkit for local development, in two parts: an HTTP API server that drives Chromium (screenshots, Lighthouse audits, element interaction, JavaScript execution, network interception, and a WebDriver BiDi client), and an MCP server that exposes some of those calls as tools to MCP clients such as Cursor or Claude Desktop.** It is for developers who want an agent or a script to inspect and test web pages from their own machine.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Status: personal project, last changed in September 2025. It is not packaged for npm and has not been hardened for use on a shared network (see [Security](#security)).

## Requirements

- Node.js 18 or later
- Chromium at `/usr/bin/chromium`: the services hard-code that path, and the Docker image installs Chromium there. Running the server directly on macOS or Windows needs that path edited in `src/services/*.js`.
- Docker and Docker Compose, if you use the container

## Install and run

```bash
git clone https://github.com/zachshallbetter/MCP-Tools.git
cd MCP-Tools
npm install
npm run build                      # builds the MCP server (src/mcp-server/dist) and installs the HTTP server's dependencies
```

Start the HTTP API, either with Docker:

```bash
cd docker && docker-compose up -d
```

or directly:

```bash
cd src/http-server && npm start
```

Check it: `curl http://localhost:3025/.identity`. Port 3025 is the default in both cases. The HTTP server has no environment variable for the port; to change it, change the compose port mapping or the `port` argument in `src/http-server/browser-connector-extended.js`.

The root scripts `npm run start`, `stop` and `dev` call `docker-compose` from the repository root, but the compose file is `docker/docker-compose.yml`, so use the `docker:*` scripts (`npm run docker:up`, `docker:down`, `docker:logs`) or the commands above. `npm run test:api` points at a `tests/test-extended-api.js` that is not in the repository.

## MCP server

Build it (above), then add it to your client's MCP configuration, for example `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "browser-tools": {
      "command": "node",
      "args": ["/path/to/MCP-Tools/src/mcp-server/dist/mcp-server.js"],
      "env": {}
    }
  }
}
```

The MCP server finds the HTTP server on `127.0.0.1` or `localhost` at port 3025, then 3026 to 3035. Set `BROWSER_TOOLS_HOST` and `BROWSER_TOOLS_PORT` to point it elsewhere. Start the HTTP server first.

Tools it registers: `takeScreenshot`, `runLighthouseAudit`, `clickElement`, `fillInput`, `fillForm`, `evaluateJavaScript`, `executeFunction`, `enableNetworkInterception`, `blockRequests`, `mockResponse`, `connectBiDi`, `createBrowsingContext`, `getConsoleLogs`, `getNetworkLogs` and `wipeLogs`. The HTTP API has many more endpoints than the MCP server exposes.

## HTTP API

`GET /api` on the running server lists the endpoints. The main groups:

| Group | Endpoints (under `http://localhost:3025`) |
| --- | --- |
| Screenshots and page analysis | `POST /capture-screenshot`, `/analyze-performance`, `/test-accessibility`, `/analyze-seo`, `/test-responsive`, `/generate-report`, `/user-flow` |
| Lighthouse | `POST /lighthouse-audit`, `/lighthouse-performance`, `/lighthouse-accessibility`, `/lighthouse-seo`, `/lighthouse-best-practices` |
| Logs | `GET /console-logs`, `/console-errors`, `/network-success`, `/network-errors`; `POST /wipelogs` |
| Element interaction | `POST /interact/click`, `/fill`, `/hover`, `/scroll`, `/wait`, `/type`, `/mouse-click`, `/fill-form`, `/text-selector`, `/aria-selector`, `/shadow-dom` |
| JavaScript | `POST /js/evaluate`, `/execute-function`, `/execute-on-element`, `/execute-on-elements`, `/inject-script`, and others |
| Network interception | `POST /network/enable-interception`, `/block-requests`, `/block-resource-types`, `/modify-headers`, `/mock-response`, `/throttle-requests`; `GET /network/request-log` and related logs |
| WebDriver BiDi | `POST /bidi/connect`, `/create-context`, `/navigate`, `/screenshot`, `/evaluate`, `/locate-nodes`, `/set-viewport`, `/end-session`; `GET /bidi/get-tree`, `/events` |

Examples:

```bash
curl -X POST http://localhost:3025/capture-screenshot \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com", "fullPage": true}'

curl -X POST http://localhost:3025/lighthouse-audit \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com", "categories": ["performance", "accessibility"]}'

curl -X POST http://localhost:3025/js/evaluate \
  -H "Content-Type: application/json" \
  -d '{"script": "return document.title;", "url": "https://example.com"}'

curl -X POST http://localhost:3025/network/block-requests \
  -H "Content-Type: application/json" \
  -d '{"patterns": [".png", ".jpg", "analytics"], "reason": "performance optimization"}'
```

Request bodies are defined in `src/http-server/browser-connector-extended.js` and the service files in `src/services/`.

## Repository layout

```text
src/mcp-server/      MCP server (TypeScript, stdio transport)
src/http-server/     HTTP API (Express); secure-server.ts is an unfinished HTTPS wrapper
src/services/        Screenshot, Lighthouse, interaction, JavaScript, network and BiDi services
docker/              Dockerfile, docker-compose.yml, start script (ports 3025 and 3026)
scripts/             Docker helper and test scripts
tests/               Ad hoc test scripts, not a test runner suite
docs/                HTTPS test notes
browser-tools-mcp/   Vendored copy of AgentDesk's browser-tools-mcp (MIT, its own LICENSE); not used by the build above
```

## Security

The HTTP server listens on all interfaces with permissive CORS, no authentication and no rate limiting, and it can navigate to any URL and run JavaScript in a browser on your machine. Run it only on localhost or an isolated network, and do not publish its ports.

HTTPS is not wired up: the compose file publishes port 3026 and sets `ENABLE_HTTPS`, `CERT_DIR` and `CHROMIUM_PATH`, but the server code reads none of them and `secure-server.ts` imports a `certificate-generator.js` that is not in `src/http-server`. [docs/HTTPS_TEST_RESULTS.md](docs/HTTPS_TEST_RESULTS.md) records an earlier test of the HTTPS approach and is not a statement about the current code.

## Contributing

Open an issue or pull request on GitHub. Follow the existing code style and keep the README in step with the endpoints and scripts.

## License

MIT. See [LICENSE](LICENSE). The vendored `browser-tools-mcp/` directory carries its own MIT license from AgentDesk LLC.
