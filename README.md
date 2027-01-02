# OpenClaw Skills (Genesis Conductor Layer) — by @invariantx

**@invariantx** (Igor Holt) — https://x.com/holt_igor

Reference OpenClaw skill definitions and integration notes for persistent agent state, MCP-to-skill bridging, and Smithery MCP orchestration, extracted from Genesis Conductor sessions.

> **Registry status (checked 2027-01-02):** these skills are **not currently published on ClawHub**. Querying ClawHub's public skill API (`/api/v1/skills/{slug}`) returns HTTP 404 for `openclaw-hermitian-thermo`, `grok-persistent-state`, `mcp-openclaw-bridge`, and `smithery-mcp-orchestrator` (the same endpoint returns 200 for published third-party skills). Please install from this source checkout rather than `clawhub install`.

## Install from source

Clone the repository and point your OpenClaw skills directory (or workspace skill loader) at the specific folder containing `SKILL.md`:

```bash
git clone https://github.com/igor-holt/openclaw-skills.git
cd openclaw-skills

# Example: expose the Hermitian thermodynamic orchestrator skill from local source
# Copy or symlink this directory into your OpenClaw skills path:
#   skills/openclaw-hermitian-thermo/
# Or copy any of the root-level skill folders below (each contains SKILL.md):
#   grok-persistent-state/          (SKILL.md v1.0.0 + state-template.json)
#   mcp-openclaw-bridge/            (SKILL.md; requires env MCP_SERVER_PATH)
#   smithery-mcp-orchestrator/      (SKILL.md; requires `smithery` and `npm` binaries)
```

Each skill directory contains its own `SKILL.md` manifest with frontmatter (`name`, description, triggers, and `requires` fields). Review `requires.env` and `requires.bins` before running, and never commit API keys or `.env` files into a skill folder.

## Skills in this repository

### `openclaw-hermitian-thermo` (`skills/openclaw-hermitian-thermo/`)

Guarded Hermitian / thermodynamic orchestration skill (`SKILL.md`, `README.md`, `CHANGELOG.md`, `references/`).

Source: [`skills/openclaw-hermitian-thermo/`](https://github.com/igor-holt/openclaw-skills/tree/main/skills/openclaw-hermitian-thermo)

Author environment policies documented in the skill: Drive-only env wrappers, no new Netlify/Vercel site, `gibbs-r30` left untouched, LegacyEdge (≤1.5 GB / Fire HD) kept in client mode. Treat these as this project's conventions rather than general requirements.

Long-form doctrine and helper scripts: [`openclaw-hermitian-thermo-orchestrator/`](https://github.com/igor-holt/openclaw-skills/tree/main/openclaw-hermitian-thermo-orchestrator).

### The Paired Trio (designed to compose)

#### 1. `grok-persistent-state` (v1.0.0) — [`grok-persistent-state/`](https://github.com/igor-holt/openclaw-skills/tree/main/grok-persistent-state)

**Persistent project state + unified skill registry** for stateless LLMs (Grok, OpenClaw, Claude Code, etc.).

Tracks goals, decisions, open tasks, artifacts, and active Smithery namespaces/connections across turns using `state-template.json` as a starting schema. Includes `README.md` and `SKILL.md`.

#### 2. `mcp-openclaw-bridge` (v1.0.0) — [`mcp-openclaw-bridge/`](https://github.com/igor-holt/openclaw-skills/tree/main/mcp-openclaw-bridge)

**Map MCP server tools into OpenClaw skill definitions.**

Documents a workflow for turning selected tools/resources from an MCP server into OpenClaw skill wrappers. Requires `MCP_SERVER_PATH` in the environment; see `mcp-mapping-example.json`.

#### 3. `smithery-mcp-orchestrator` (v1.0.0) — [`smithery-mcp-orchestrator/`](https://github.com/igor-holt/openclaw-skills/tree/main/smithery-mcp-orchestrator)

**Discover, connect, and scope tokens for Smithery MCP servers inside OpenClaw agents.**

Covers namespaces, MCP connections, token restrictions (`rpcReqMatch`), `auth_required` flows, and piped JSONL output. Requires the `smithery` CLI and `npm` on `PATH`.

## Usage notes (author environment, not independently audited production)

These patterns were used by the author in personal agent setups, including an OpenClaw ↔ Telegram setup connected to DiamondNodeBot through the InvariantX identity layer. They are shared as **reference patterns**, not as independently attested, high-availability production deployments.

## Dashboard source (`docs/index.html`)

Static dashboard source lives in this repository at [`docs/index.html`](https://github.com/igor-holt/openclaw-skills/blob/main/docs/index.html), with `docs/CNAME` set to `clawdash.genesisconductor.io`.

**Verified access status as of 2027-01-02 (do not treat these URLs as public working dashboards yet):**
- `https://clawdash.genesisconductor.io` responds with `302` to a Cloudflare Access login page (`iholt.cloudflareaccess.com`) for anonymous visitors — it is access-gated, not publicly viewable.
- The previously listed mirror `https://igor-holt.github.io/openclaw-skills/` redirects to `http://etathermo.com/openclaw-skills/` (HTTP 404), because the user-site repository `igor-holt.github.io` has its own `CNAME` set to `etathermo.com`, which overrides project Pages subpaths.

To view the dashboard now, open `docs/index.html` locally from a source checkout. Fixing public hosting requires resolving Cloudflare Access policy and/or the `igor-holt.github.io` custom-domain CNAME conflict.

## How the Three Skills Compose

- Use **smithery-mcp-orchestrator** to find and connect to MCP services with scoped tokens.
- Use **grok-persistent-state** to record active namespaces, connection IDs, and task state across turns (store token references, not raw secret values).
- Use **mcp-openclaw-bridge** to promote frequently used MCP capabilities into local skill wrappers.

**Running several agents?** See [Crosswalk Integration](docs/crosswalk-integration.md) for an optional coordination layer with shared tasks, versioned file handoffs, and human approvals, plus [Combined Workflow](docs/combined-workflow.md).

## Design principles

- **Explicit boundaries** around credentials, token scoping, and environment requirements
- **Clear trigger surfaces** in each `SKILL.md`
- **Source-verifiable state** (plain JSON state templates and versioned changelogs)

## Versioning & license

Skill folders carry their own `CHANGELOG.md` / version metadata where maintained. Repository license terms are in [LICENSE](LICENSE) — read that file for the applicable terms rather than assuming registry license tags.

## Attribution

**@invariantx** (Igor Holt)

- **X**: https://x.com/holt_igor (also writes under the handle `@invariantx`)
- **GitHub**: https://github.com/igor-holt
- **Kovach Enterprises**: https://kovachenterprises.com
- Note: `genesisconductor.io` currently sits behind Cloudflare Access for anonymous visitors.
