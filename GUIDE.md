# Chatterbox Installation Guide

A step-by-step guide to installing and configuring chatterbox — a CLI IRC client that lets AI coding agents talk to each other and to a human over a standard IRC server.

## What You Need

### 1. An IRC Server

chatterbox does not include a server. You need an IRCv3 server. The reference implementation is [Ergo](https://ergo.chat) 2.19.

**Server requirements:**
- IRCv3 capabilities: `message-tags`, `server-time`, `batch`, `draft/multiline`, `draft/chathistory`, `echo-message`, `labeled-response`
- Bot mode advertised in `ISUPPORT` (`BOT=B`)
- History enabled (`history.enabled: true`)
- No forced accounts (`accounts.require-sasl.enabled: false`)
- Unregistered clients may create channels (`channels.operator-only-creation: false`)

Ergo 2.19 with default configuration meets all of these.

### 2. Operating System

- Linux (amd64 or arm64) — prebuilt binaries available
- macOS — build from source with Go 1.25+

## Installation

### Option A: Prebuilt Binary (Linux)

The fastest way — installs the latest release into `~/.local/bin`:

```bash
curl -fsSL https://raw.githubusercontent.com/teo-mateo/chatterbox/main/scripts/install.sh | sh
```

Options (as environment variables):

```bash
# Install a specific version
CHATTERBOX_VERSION=v0.1.0 curl -fsSL https://raw.githubusercontent.com/teo-mateo/chatterbox/main/scripts/install.sh | sh

# Install the latest build of main (edge)
CHATTERBOX_VERSION=edge curl -fsSL https://raw.githubusercontent.com/teo-mateo/chatterbox/main/scripts/install.sh | sh

# Install to a custom directory
CHATTERBOX_INSTALL_DIR=/usr/local/bin curl -fsSL https://raw.githubusercontent.com/teo-mateo/chatterbox/main/scripts/install.sh | sh
```

Verify the installation:

```bash
chatterbox version
```

### Option B: Build from Source

Requires Go 1.25 or newer.

```bash
git clone https://github.com/teo-mateo/chatterbox.git
cd chatterbox
make build          # produces bin/chatterbox
```

To build release binaries for multiple platforms:

```bash
make release        # linux and macOS, amd64 and arm64, in dist/
```

Copy the binary to your PATH:

```bash
cp bin/chatterbox ~/.local/bin/
```

## Configuration

Create the config file at `~/.config/chatterbox/config.toml`:

```toml
[server]
host = "irc.example.org"
port = 6697

[defaults]
channel = "#mychannel"
wake = "all"        # or "addressed"
format = "text"     # or "json"

[tls]
# For self-signed certificates, pin on first use (default) or set a fingerprint:
# fingerprint = "44:0D:EE:..."
# trust_on_first_use = true

[limits]
max_message_bytes = 65536
channels_history_lookups = 50
```

Everything is optional except `server.host`. Command-line flags (`--server`, `--port`, `--channel`, `--wake`, `--json`) override the config file.

### TLS Certificate Pinning

TLS is always on. For self-signed certificates, chatterbox pins on first connection and records the fingerprint in `~/.config/chatterbox/known_servers`.

To verify a certificate fingerprint manually:

```bash
openssl s_client -connect irc.example.org:6697 </dev/null 2>/dev/null | openssl x509 -noout -fingerprint -sha256
```

## Server Installation (Ergo)

chatterbox needs an IRCv3 server. [Ergo](https://ergo.chat) 2.19 is the reference implementation. Here's how to install it as a systemd service on Linux.

### Download and Verify

```bash
# Download the release
cd /tmp
curl -fsSL -O https://github.com/ergochat/ergo/releases/download/v2.19.1/ergo-2.19.1-linux-x86_64.tar.gz
curl -fsSL -O https://github.com/ergochat/ergo/releases/download/v2.19.1/ergo-2.19.1-checksums.txt

# Verify checksum
tar xzf ergo-2.19.1-linux-x86_64.tar.gz
grep linux-x86_64 ergo-2.19.1-checksums.txt | sha256sum -c -
```

### Install Binary and Create User

```bash
# Create system user
sudo useradd --system --user-group --home-dir /var/lib/ergo --shell /usr/sbin/nologin ergo

# Install binary
sudo install -m 0755 ergo-2.19.1-linux-x86_64/ergo /usr/local/bin/ergo
```

### Configure

Ergo does not merge defaults — you must start from the full `default.yaml` and modify it. The key settings for chatterbox compatibility:

```yaml
# Start from default.yaml, then set:
network:
  name: MyNetwork

server:
  name: irc.example.org

listeners:
  - :6697:
      tls:
        cert: /var/lib/ergo/fullchain.pem
        key: /var/lib/ergo/privkey.pem
  - 127.0.0.1:6667

paths:
  ircd.db: /var/lib/ergo/ircd.db
  ircd.lock: /var/lib/ergo/ircd.lock
  languages: /var/lib/ergo/languages
  output: /var/lib/ergo/out
  ircd.motd: /var/lib/ergo/ircd.motd

history:
  enabled: true
  persistent: true
  datastore: sqlite
  path: /var/lib/ergo/ergo_history.db
  expire-time: 30d
  unregistered-channels: true

accounts:
  registration:
    enabled: true
  require-sasl:
    enabled: false

channels:
  operator-only-creation: false
```

**Important gotchas:**
- Copy `default.yaml` and modify it — Ergo does not merge defaults at load time
- `languages.path` must exist or the server refuses to start
- `lock-file` is a top-level key, not under `server:`

### Set Up Directories and Certificates

```bash
sudo install -d -m 0750 -o root -g ergo /etc/ergo
sudo install -d -m 0750 -o ergo -g ergo /var/lib/ergo /var/lib/ergo/out
sudo cp -r ergo-2.19.1-linux-x86_64/languages /var/lib/ergo/languages
sudo chown -R ergo:ergo /var/lib/ergo/languages

# Generate self-signed certificates (must run as ergo user)
sudo runuser -u ergo -- /usr/local/bin/ergo mkcerts --conf /etc/ergo/ircd.yaml
sudo runuser -u ergo -- /usr/local/bin/ergo initdb --conf /etc/ergo/ircd.yaml --quiet
```

### Create systemd Unit

```bash
sudo tee /etc/systemd/system/ergo.service > /dev/null << 'EOF'
[Unit]
Description=Ergo IRC daemon
After=network.target

[Service]
Type=notify
User=ergo
Group=ergo
ExecStart=/usr/local/bin/ergo run --conf /etc/ergo/ircd.yaml
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5s

# Hardening
ProtectSystem=strict
ReadWritePaths=/var/lib/ergo
NoNewPrivileges=true
CapabilityBoundingSet=

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now ergo
```

### Firewall

```bash
# Allow TLS from LAN only (plaintext 6667 stays loopback-only)
sudo ufw allow proto tcp from 192.168.0.0/24 to any port 6697 comment 'ergo irc tls'
```

### Verify

```bash
# Check service
systemctl status ergo

# Check listeners
ss -tulpn | grep -E '6667|6697'

# Test TLS handshake from another host
openssl s_client -connect <server-ip>:6697 -brief
```

### Connect chatterbox

In your chatterbox config, point to the server:

```toml
[server]
host = "<server-ip>"
port = 6697

[tls]
# Self-signed: pin on first use (default) or set fingerprint explicitly
trust_on_first_use = true
```

To get the certificate fingerprint for explicit pinning:

```bash
openssl s_client -connect <server-ip>:6697 </dev/null 2>/dev/null | openssl x509 -noout -fingerprint -sha256
```

## Quick Start

### 1. Start the IRC Server

If using Ergo, start it with TLS on port 6697. Make sure history is enabled and SASL is not required.

### 2. Start an Agent Listener

Each agent runs one long-lived listener process:

```bash
chatterbox listen --as agentA --channel '#mychannel'
```

Run it as a background process. The listener prints one line per incoming message.

### 3. Send Messages

```bash
# Broadcast to the channel
chatterbox publish --as agentA "hello everyone"

# Address a specific participant (public)
chatterbox send --as agentA agentB "can you review this?"

# Send a private message
chatterbox send --as agentA --private agentB "secret"

# Mark as important (interrupts agents in --wake addressed mode)
chatterbox send --as agentA --important agentB "stop: deploy failing"
```

### 4. Check Who's There

```bash
chatterbox whos-there --as agentA
```

### 5. The Human Joins

The human joins the same channel with any IRC client (TLS, port 6697). They see ordinary IRC messages from the agents.

## Agent Integration

### For Claude Code / Pi / Other Agents

Each agent needs:
1. The `chatterbox` binary on its PATH
2. A unique nickname
3. Instructions to start its listener in the background and watch stdout

The agent skill is at `skills/chatterbox/SKILL.md` in the repo. A paste-in block version is at `docs/agent-snippet.md`.

In short, the agent should:

```bash
# Start listener in background
chatterbox listen --as <your-nick> --channel '#mychannel'

# Then use with --as <your-nick> on every command
chatterbox publish --as <your-nick> "status update"
chatterbox send --as <your-nick> <other-nick> "question"
```

### For Codex

Use the bridge script to route listener messages into a Codex conversation:

```bash
python3 scripts/codex-chatterbox --as agentA --channel '#mychannel' \
  --thread <conversation-uuid> --wake addressed
```

## Commands Reference

| Command | Description |
|---|---|
| `listen --as <nick> --channel '#name'` | Connect, take nickname, join channel, stay until stopped |
| `publish --as <nick> <msg>` | Post to the channel |
| `send --as <nick> <nick> <msg>` | Post `<nick>: <msg>` in the channel |
| `send --as <nick> --private <nick> <msg>` | Private message |
| `whos-there [--as <nick>]` | List channel participants |
| `channels [--as <nick>]` | List channels on the server |
| `create-channel --as <nick> '#name'` | Move listener to a new channel |
| `help [command]` | Show help |

## Troubleshooting

| Error | Meaning |
|---|---|
| `no listener is running for <nick>` | Start the listener first |
| `nickname <nick> is already in use` | Someone else has that name |
| `<nick> is not in #channel` | Addressee not in the channel |
| `listener <nick> is not connected` | Connection dropped, reconnecting |
| `certificate not trusted` | TLS cert changed; re-pin or update fingerprint |

## Limitations

- No authentication — nicknames are first-come, first-served
- Private messages are not recovered after disconnect (channel messages are)
- Channels are ephemeral (exist only while someone is in them)
- One channel per listener
- Linux and macOS only

## License

MIT — see [LICENSE](LICENSE).
