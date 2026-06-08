---
description: Connect this Claude Code session to ECC 2.0 on your local machine to dispatch tasks and monitor progress remotely.
---

# Remote Control Command

Bridge this Claude Code session (web or remote) to the ECC 2.0 control plane running on your local machine. Dispatched tasks are queued and picked up by your local `ecc2` daemon, which launches Claude Code agents on your hardware.

## Usage

```
/remote-control setup                        # Step-by-step local ECC 2.0 setup guide
/remote-control connect <url> <token>        # Save connection details for this session
/remote-control status                       # Verify the connection to your local machine
/remote-control dispatch <task>              # Send a task to your local Claude Code
/remote-control list                         # List tasks dispatched in this session
```

## How It Works

```
[This web session]
       │  POST /dispatch  {"task": "..."}
       ▼
[ecc2 remote serve on your machine]  ←  Bearer token auth
       │
       ▼
[ecc2 daemon]  →  runs Claude Code agents locally
```

Your local machine runs two processes: the HTTP intake (`ecc remote serve`) and the
daemon that picks up queued requests and launches agent sessions. This session queues
tasks over HTTP; your machine executes them.

## Actions

### Setup

Walk through installing and starting ECC 2.0 on your local machine.

```bash
/remote-control setup
```

**Steps to follow on your local machine:**

#### 1. Build ecc2 (one-time)

```bash
# Clone the repo if you haven't already
git clone https://github.com/anthropics/everything-claude-code.git ~/.claude/plugins/ecc
cd ~/.claude/plugins/ecc/ecc2
cargo build --release
# Binary: target/release/ecc
```

Or if you already have the plugin installed:

```bash
cd ~/.claude/plugins/everything-claude-code/ecc2
cargo build --release
```

#### 2. Generate a secure token

```bash
openssl rand -hex 32
# Example output: a3f9e2b1c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5e6f7a8b9c0d1
```

Keep this token — you'll need it for `/remote-control connect`.

#### 3. Start the daemon (background)

```bash
# In a terminal on your local machine:
~/.claude/plugins/ecc/ecc2/target/release/ecc daemon &
```

Or with the installed binary:

```bash
ecc daemon &
```

#### 4. Start the remote dispatch server

```bash
# Replace <your-token> with the token from step 2
ecc remote serve --bind 0.0.0.0:8787 --token <your-token>
```

This starts a lightweight HTTP server on port 8787.

#### 5. Expose the port (if session is remote/cloud)

If this Claude session runs in the cloud, your local machine needs a public URL.
Options:

**ngrok (easiest):**
```bash
ngrok http 8787
# Gives you: https://xxxx.ngrok-free.app
```

**Cloudflare Tunnel:**
```bash
cloudflared tunnel --url http://localhost:8787
# Gives you: https://xxxx.trycloudflare.com
```

**LAN only (same network):**
```bash
# Use your LAN IP directly, e.g. http://192.168.1.42:8787
ip addr show | grep "inet " | grep -v 127.0.0.1
```

#### 6. Connect from this session

```bash
/remote-control connect https://xxxx.ngrok-free.app a3f9e2b1...
```

---

### Connect

Save the URL and token for subsequent commands in this session.

```bash
/remote-control connect <url> <token>
```

**Script:**
```bash
node -e "
const fs = require('fs');
const path = require('path');
const os = require('os');
const args = process.argv.slice(1);
const url = args[0];
const token = args[1];

if (!url || !token) {
  console.error('Usage: /remote-control connect <url> <token>');
  process.exit(1);
}

const configPath = path.join(os.homedir(), '.claude', 'ecc-remote.json');
const config = { url: url.replace(/\/$/, ''), token, connectedAt: new Date().toISOString() };
fs.mkdirSync(path.dirname(configPath), { recursive: true });
fs.writeFileSync(configPath, JSON.stringify(config, null, 2));
console.log('Saved remote control config to ' + configPath);
console.log('URL:   ' + config.url);
console.log('Token: ' + token.slice(0, 8) + '...');
console.log('');
console.log('Run /remote-control status to verify the connection.');
" "$ARGUMENTS"
```

---

### Status

Check that the local ECC 2.0 server is reachable and healthy.

```bash
/remote-control status
```

**Script:**
```bash
node -e "
const http = require('http');
const https = require('https');
const fs = require('fs');
const path = require('path');
const os = require('os');

const configPath = path.join(os.homedir(), '.claude', 'ecc-remote.json');
if (!fs.existsSync(configPath)) {
  console.error('No remote control config found. Run /remote-control connect <url> <token> first.');
  process.exit(1);
}

const config = JSON.parse(fs.readFileSync(configPath, 'utf8'));
const healthUrl = config.url + '/health';
const lib = healthUrl.startsWith('https') ? https : http;

const req = lib.get(healthUrl, { timeout: 5000 }, (res) => {
  let body = '';
  res.on('data', (chunk) => { body += chunk; });
  res.on('end', () => {
    if (res.statusCode === 200) {
      console.log('Connected: ' + config.url);
      console.log('Status:    OK');
      try {
        const data = JSON.parse(body);
        if (data.ok) console.log('Health:    healthy');
      } catch (_) {}
    } else {
      console.error('Server responded with status ' + res.statusCode);
      process.exit(1);
    }
  });
});

req.on('timeout', () => {
  console.error('Connection timed out. Check that ecc remote serve is running and the URL is reachable.');
  req.destroy();
  process.exit(1);
});

req.on('error', (err) => {
  console.error('Connection failed: ' + err.message);
  console.error('');
  console.error('Make sure:');
  console.error('  1. ecc daemon is running on your local machine');
  console.error('  2. ecc remote serve is running on your local machine');
  console.error('  3. The URL is publicly reachable (use a tunnel if needed)');
  process.exit(1);
});
"
```

---

### Dispatch

Send a task to your local Claude Code via the ECC 2.0 remote queue.

```bash
/remote-control dispatch <task description>
```

**Script:**
```bash
node -e "
const http = require('http');
const https = require('https');
const fs = require('fs');
const path = require('path');
const os = require('os');

const configPath = path.join(os.homedir(), '.claude', 'ecc-remote.json');
if (!fs.existsSync(configPath)) {
  console.error('No remote control config found. Run /remote-control connect <url> <token> first.');
  process.exit(1);
}

const config = JSON.parse(fs.readFileSync(configPath, 'utf8'));
const task = process.argv.slice(1).join(' ').trim();

if (!task) {
  console.error('Usage: /remote-control dispatch <task description>');
  process.exit(1);
}

const dispatchUrl = config.url + '/dispatch';
const lib = dispatchUrl.startsWith('https') ? https : http;
const body = JSON.stringify({ task });

const urlObj = new URL(dispatchUrl);
const options = {
  hostname: urlObj.hostname,
  port: urlObj.port || (urlObj.protocol === 'https:' ? 443 : 80),
  path: urlObj.pathname,
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Content-Length': Buffer.byteLength(body),
    'Authorization': 'Bearer ' + config.token,
  },
  timeout: 10000,
};

const req = lib.request(options, (res) => {
  let data = '';
  res.on('data', (chunk) => { data += chunk; });
  res.on('end', () => {
    if (res.statusCode === 202) {
      let parsed;
      try { parsed = JSON.parse(data); } catch (_) {}
      console.log('Task queued successfully.');
      if (parsed && parsed.id) console.log('Request ID: ' + parsed.id);
      console.log('Task:       ' + task);
      console.log('');
      console.log('Your local ecc daemon will pick this up and start a Claude Code session.');
      console.log('Run: ecc sessions   (on your local machine) to monitor progress.');

      const logPath = path.join(os.homedir(), '.claude', 'ecc-remote-dispatched.json');
      const log = fs.existsSync(logPath) ? JSON.parse(fs.readFileSync(logPath, 'utf8')) : [];
      log.push({ task, requestId: parsed && parsed.id, dispatchedAt: new Date().toISOString() });
      fs.writeFileSync(logPath, JSON.stringify(log, null, 2));
    } else {
      let parsed;
      try { parsed = JSON.parse(data); } catch (_) { parsed = { error: data }; }
      console.error('Dispatch failed (HTTP ' + res.statusCode + '): ' + (parsed.error || data));
      process.exit(1);
    }
  });
});

req.on('timeout', () => {
  console.error('Request timed out.');
  req.destroy();
  process.exit(1);
});

req.on('error', (err) => {
  console.error('Request failed: ' + err.message);
  process.exit(1);
});

req.write(body);
req.end();
" "$ARGUMENTS"
```

---

### List

Show tasks dispatched from this session.

```bash
/remote-control list
```

**Script:**
```bash
node -e "
const fs = require('fs');
const path = require('path');
const os = require('os');

const logPath = path.join(os.homedir(), '.claude', 'ecc-remote-dispatched.json');
if (!fs.existsSync(logPath)) {
  console.log('No tasks dispatched from this machine yet.');
  process.exit(0);
}

const log = JSON.parse(fs.readFileSync(logPath, 'utf8'));
const configPath = path.join(os.homedir(), '.claude', 'ecc-remote.json');
const config = fs.existsSync(configPath) ? JSON.parse(fs.readFileSync(configPath, 'utf8')) : {};

console.log('Tasks dispatched to ' + (config.url || 'remote') + ':');
console.log('');
console.log('Dispatched At         Request ID  Task');
console.log('─────────────────────────────────────────────────────────────────────');

for (const entry of log.slice(-20).reverse()) {
  const dt = new Date(entry.dispatchedAt).toISOString().slice(0, 19).replace('T', ' ');
  const id = (entry.requestId || '-').toString().slice(0, 8).padEnd(10);
  const task = entry.task.length > 50 ? entry.task.slice(0, 47) + '...' : entry.task;
  console.log(dt + '  ' + id + '  ' + task);
}

console.log('');
console.log('To see full session status, run on your local machine:');
console.log('  ecc sessions');
console.log('  ecc status latest');
"
```

## Arguments

`$ARGUMENTS`:
- `setup` — Show step-by-step local ECC 2.0 setup instructions
- `connect <url> <token>` — Save the remote dispatch server URL and bearer token
- `status` — Ping the remote server's `/health` endpoint to verify connectivity
- `dispatch <task>` — Queue a task for your local Claude Code to execute
- `list` — Show tasks dispatched from this machine in this session

## Examples

```bash
# First time: follow the local setup guide
/remote-control setup

# Save connection (after running ecc remote serve + optional tunnel)
/remote-control connect https://xxxx.ngrok-free.app mytoken123

# Verify connectivity
/remote-control status

# Dispatch a task to run locally
/remote-control dispatch "audit the repo for security issues and open a PR"
/remote-control dispatch "run all tests and fix any failures"
/remote-control dispatch "review the latest PR diff and leave inline comments"

# Check what you've dispatched
/remote-control list
```

## Notes

- Connection config is stored in `~/.claude/ecc-remote.json` (URL + token)
- Dispatch log is stored in `~/.claude/ecc-remote-dispatched.json`
- The `ecc2` binary must be built from `ecc2/` in the everything-claude-code repo
- The daemon picks up queued tasks on each heartbeat (default 10s)
- Tasks run on your local machine with your local credentials and file system
- For concurrent tasks, the daemon respects `max_parallel_sessions` from `ecc2.toml`
