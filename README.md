# ElseHub for Claude Code

AI-native project management for small teams. Roadmaps, decisions, docs, and progress — all managed through conversation.

## What It Does

- **Roadmap management** — Create epics, stories, and tasks through conversation. Claude knows how to break features into trackable work.
- **Decision logging** — Capture architectural decisions with rationale so future-you (and future teammates) understand why the codebase is the way it is.
- **Project tracking** — Ask Claude "what's the status?" and get a real answer from your actual data.

## Setup

### 1. Get an API Key

Sign up at [elsehub.io](https://elsehub.io) and go to **Settings > API Keys** to create a key.

### 2. Set the Environment Variable

```bash
export ELSEHUB_API_KEY=ehk_user_...
```

Add this to your shell profile (`~/.zshrc`, `~/.bashrc`) to persist it.

### 3. Install the Plugin

```bash
claude plugin marketplace add BishopCrypto/elsehub-cowork
```

### 4. Connect Your Project

In your project directory, connect it to an ElseHub project:

```
/elsehub:connect
```

Or set the project manually using the `X-ElseHub-Project-Id` header in your MCP config.

## Commands

| Command | Description |
|---------|-------------|
| `/elsehub:roadmap` | Show current roadmap — epics, stories, progress |
| `/elsehub:add-task` | Quick-add a task or story |
| `/elsehub:log-decision` | Log an architectural decision with rationale |
| `/elsehub:capture` | Capture session knowledge to ElseHub |
| `/elsehub:status` | Project health summary |

## Skills

The plugin teaches Claude three skills that activate automatically:

- **Roadmap management** — Triggers when you discuss features or planning
- **Decision logging** — Triggers when you make architectural trade-offs
- **Project tracking** — Triggers when you ask about status or progress

## Example Conversation

```
You: We need to add two-factor authentication before launch.

Claude: I'll add that to your roadmap. Creating an epic "Two-Factor Authentication"...
  - Story: User can enable 2FA from account settings
  - Story: User receives TOTP codes via authenticator app
  - Story: User can disable 2FA with confirmation
  Done. Epic created with 3 stories.

You: We went with TOTP over SMS because SMS is less secure and adds Twilio dependency.

Claude: Good call. Logging that decision...
  Decision logged: "Use TOTP over SMS for 2FA"
  Rationale: TOTP is more secure (not susceptible to SIM swapping) and avoids
  adding Twilio as a dependency.
```

## MCP Config

The plugin uses the ElseHub HTTP MCP endpoint — no local server to install or maintain.

See [CONNECTORS.md](./CONNECTORS.md) for full details.

## License

MIT. Built by [Nomic](https://nomic.ventures).
