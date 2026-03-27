# Dwar Tunnel Agent

Expose local services to the internet through the Dwar tunnel gateway.

## Install

**Standalone binary (no dependencies):**

```bash
# Linux x64
curl -fsSL https://github.com/harichada/dwar-agent/releases/latest/download/dwar-linux-x64 -o dwar
chmod +x dwar && sudo mv dwar /usr/local/bin/

# macOS Apple Silicon
curl -fsSL https://github.com/harichada/dwar-agent/releases/latest/download/dwar-macos-arm64 -o dwar
chmod +x dwar && sudo mv dwar /usr/local/bin/

# macOS Intel
curl -fsSL https://github.com/harichada/dwar-agent/releases/latest/download/dwar-macos-x64 -o dwar
chmod +x dwar && sudo mv dwar /usr/local/bin/
```

**Windows:** Download [dwar-win-x64.exe](https://github.com/harichada/dwar-agent/releases/latest/download/dwar-win-x64.exe)

**npm (requires Node.js 18+):**
```bash
npm install -g @harikishore/dwar-agent
```

## Quick Start

1. Register at https://tunnel.opensourcebox.com/register
2. Wait for admin approval, then login to get your token
3. Configure and run:

```bash
dwar config set server wss://tunnel.opensourcebox.com
dwar config set token YOUR_TOKEN
dwar http 3000
```

## Commands

```
dwar http <port>              Expose local HTTP service
dwar tcp <port>               Expose local TCP service
dwar http <port> -s myapp     Use custom subdomain (Pro/Enterprise)
dwar http <port> -d domain    Use specific domain (Enterprise)
dwar domains                  List available domains for your tier
dwar list                     List active tunnels
dwar inspect                  Show recent request log
dwar config set <key> <val>   Set config (server, token)
dwar config show              Show current config
```

## Supported Platforms

| Platform | Binary |
|----------|--------|
| Linux x64 | `dwar-linux-x64` |
| Linux arm64 | `dwar-linux-arm64` |
| macOS Intel | `dwar-macos-x64` |
| macOS Apple Silicon | `dwar-macos-arm64` |
| Windows x64 | `dwar-win-x64.exe` |
