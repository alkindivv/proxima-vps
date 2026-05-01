# Proxima VPS Setup Skill

This skill is used to help AI agents such as OpenClaw, Hermes Agent, or other agents that support AgentSkills to set up **Proxima on an Ubuntu VPS** with remote GUI and secure MCP access.

## Purpose

This skill guides the agent to:

- Install and run Proxima on a VPS
- Run Electron as a **non-root user**
- Set up a virtual GUI with **XFCE + Xvfb**
- Open remote access via:
  - **VNC** on `127.0.0.1:5902`
  - **noVNC** on `127.0.0.1:6081`
- Enable **REST API** on `127.0.0.1:3210`
- Provide **MCP via SSH stdio** using the command:

```bash
ssh -T proxima-vps proxima-mcp
```

- Prepare config for local IDEs such as:
  - Antigravity
  - Windsurf
  - Zed

## When to Use

Use this skill when the user requests any of the following:

- Install Proxima on a VPS
- Set up remote GUI for Proxima
- Fix Electron root / sandbox errors
- Make Proxima REST accessible from a laptop via SSH tunnel
- Make Proxima MCP usable from a local IDE
- Troubleshoot MCP, noVNC, VNC, or REST connection issues

## Skill Structure

```text
proxima-vps-setup/
├── SKILL.md
├── README.md
└── references/
    ├── security-and-architecture.md
    ├── server-setup-runbook.md
    ├── local-access-and-mcp.md
    └── troubleshooting.md
```

## File Contents

### `SKILL.md`
The main skill entry point. Describes triggers, core rules, workflow, and reference files the agent must read.

### `references/security-and-architecture.md`
Covers:
- Deployment architecture
- Safe exposure boundaries
- Proxima security caveats
- Model routing / `/v1/models` caveats

### `references/server-setup-runbook.md`
Complete server-side runbook:
- Ubuntu packages to install
- Creating the `proxima` user
- Global Node setup for non-root
- Systemd GUI service
- `proxima-app` service
- `proxima-mcp` wrapper
- Final validation

### `references/local-access-and-mcp.md`
Covers:
- SSH tunnel for GUI/REST
- `~/.ssh/config` configuration
- MCP config for Antigravity, Windsurf, and Zed
- How to test MCP from an IDE

### `references/troubleshooting.md`
Contains common cases such as:
- `curl localhost:3210` fails from laptop
- Electron root sandbox error
- MCP IDE fails to connect
- `ERR_INVALID_HTTP_RESPONSE` on port 5902
- Poor noVNC clipboard behavior

## Architecture Principles

This skill follows these principles:

1. **Never run Electron as root**
2. **Never expose sensitive ports to the public internet**
3. **Bind all services to loopback where possible**
4. **Use SSH tunnel for GUI and REST**
5. **Use SSH stdio for MCP**, not a public TCP port
6. **Verify actual results**, not assumptions

## Expected End State

Setup is considered complete when:

- `proxima-app.service` is active
- `127.0.0.1:3210` is active for REST
- `127.0.0.1:5902` is active for VNC
- `127.0.0.1:6081` is active for noVNC
- `ssh -T proxima-vps proxima-mcp` succeeds
- Local IDE can detect MCP server `proxima-vps`

## Security Notes

This skill does not claim Proxima is a fully secure application.

The correct stance:
- Relatively safe to download the source
- Not ideal for a primary machine / main laptop
- Better suited to run on a VPS or isolated VM
- Residual operational risk remains due to browser automation, session cookies, file access, and TLS bypass findings in prior audits

## Packaging

The built skill package is available at:

```text
/root/.openclaw/workspace/dist/proxima-vps-setup.skill
```

## Summary

When another agent is given this skill, it should be able to complete the Proxima VPS setup from scratch — fully ready via GUI, REST, and MCP — without needing to be guided again through many small prompts.
