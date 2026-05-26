# OAuth Token Hijacking & Scope Abuse Detector

> A cybersecurity research project that simulates a full OAuth 2.0 token hijacking attack and detects it in real time using an algorithmic risk scoring engine and a SOC analyst dashboard.

---

## What This Project Does

Modern OAuth-based attacks don't steal passwords. They trick users into granting dangerous permissions to a malicious app through a legitimate Google consent screen. Once the user clicks **Allow**, the attacker receives an access token and a refresh token — a persistent credential that survives logout, session expiry, and even password changes.

This project demonstrates the full attack lifecycle end to end, and builds a defensive system that detects and kills the compromised token in real time.

**Offensive track** — simulates the attacker. Hosts a phishing lure disguised as a corporate HR tool, hijacks the OAuth flow, captures tokens, and automatically exfiltrates Gmail and Drive data.

**Defensive track** — simulates the SOC team. Continuously audits all connected OAuth apps using a scope-based risk scoring engine, surfaces live attack events in a threat feed, and provides a one-click kill switch to evict stolen tokens.

---

## Key Concepts Demonstrated

- OAuth 2.0 Authorization Code Flow with PKCE
- Scope abuse and the principle of least privilege
- Refresh token persistence via `offline_access`
- Automated data exfiltration through legitimate Google APIs
- JWT identity extraction without signature verification
- Real-time security event ingestion (simulated SIEM pipeline)
- Algorithmic risk scoring against scope combination threat patterns
- Active token revocation (kill switch)

---

## Project Structure

```
OAuth-Token-Hijacking-and-Scope-Abuse-Detector/
│
├── shared/
│   ├── events_log.json         # Shared event bus — offensive writes, defensive reads
│   └── mock_apps.json          # Simulated OAuth app registry (6 pre-loaded apps)
│
├── offensive/                  # Port 5001 — Attacker C2
│   ├── attacker_server.py      # Flask C2 server — lure, /authorize, /callback, /evict
│   ├── token_decoder.py        # JWT payload decoder (base64, no signature verification)
│   ├── token_store.py          # In-memory stolen token registry
│   ├── exfiltrator.py          # Automated Gmail + Drive API exfiltration
│   ├── client_secret.json      # Google Cloud Console OAuth credentials (gitignored)
│   ├── requirements.txt
│   └── templates/
│       ├── lure.html           # Phishing portal disguised as "HR Rewards Planner"
│       └── c2.html             # Attacker C2 dashboard (terminal aesthetic)
│
└── defensive/                  # Port 5000 — SOC Backend
    ├── app.py                  # Flask SOC server — /api/apps, /api/events, /api/kill
    ├── ingestion_daemon.py     # Background thread — polls events_log.json every 5s
    ├── scorer.py               # Algorithmic risk scoring engine (0–100)
    ├── risk_rules.json         # Threat weight config — combos, weights, penalties
    ├── requirements.txt
    └── templates/
        └── dashboard.html      # SOC Analyst Dashboard — Bootstrap + live JS polling
```

---

## Attack → Detection → Kill Pipeline

```
OFFENSIVE (port 5001)                     DEFENSIVE (port 5000)
─────────────────────                     ─────────────────────

1. Victim visits phishing lure
   localhost:5001/
         │
2. Clicks "Continue with Google"
         │
3. Attacker builds malicious OAuth URL
   (Gmail + Drive + offline_access scopes)
         │
4. Victim logs in on Google's real UI
   and clicks Allow
         │
5. Google redirects to /callback
   with ?code=XYZ
         │
6. Attacker swaps code → tokens          7. Ingestion daemon detects new event
   Captures access + refresh token  ──►     in events_log.json (polls every 5s)
         │                                            │
8. Exfiltration runs in background       9. Risk engine scores app → CRITICAL
   Gmail + Drive APIs called                          │
         │                               10. SOC dashboard shows live attack
9. C2 dashboard shows                                 │
   stolen tokens + exfil data    ◄──  11. Analyst clicks KILL TOKEN
         │                              POST /api/kill/<token_id>
10. Token marked EVICTED                              │
    on C2 dashboard             ◄──  12. Defensive fires POST to /evict/<id>
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.13 |
| Web framework | Flask + Flask-CORS |
| OAuth / Auth | google-auth-oauthlib, requests-oauthlib, oauthlib |
| JWT decoding | Custom — Python built-in `base64` + `json` |
| HTTP client | requests |
| Google APIs | Gmail API, Google Drive API |
| Concurrency | Python threading (daemon threads) |
| Risk engine config | JSON-driven rule file |
| Data storage | In-memory dict + JSON flat file |
| Frontend | Jinja2 templates, Bootstrap, Vanilla JS |
| Environment | python-dotenv, client_secret.json |

---

## Setup — Offensive Track (Port 5001)

### Step 1 — Google Cloud Console (one-time, ~10 minutes)

1. Go to [console.cloud.google.com](https://console.cloud.google.com) → create a new project
2. **APIs & Services → Library** → enable:
   - Gmail API
   - Google Drive API
3. **APIs & Services → Credentials → Create OAuth 2.0 Client ID**
   - Application type: `Web application`
   - Authorized redirect URI: `http://localhost:5001/callback`
4. Download the JSON → save as `offensive/client_secret.json`
5. **OAuth consent screen** → set to `External` → add your test Google account as a test user

### Step 2 — Install and Run

```bash
cd offensive
pip install -r requirements.txt
python attacker_server.py
```

Server starts at `http://localhost:5001`

### Step 3 — Run the Attack

1. Visit `http://localhost:5001/` — the phishing lure
2. Click **Continue with Google**
3. Log in with your test Google account and click **Allow**
4. You are redirected to the C2 dashboard at `http://localhost:5001/c2`
5. Stolen token, victim email, and exfiltrated Gmail + Drive data are visible

---

## Setup — Defensive Track (Port 5000)

```bash
cd defensive
pip install -r requirements.txt
python app.py
```

Server starts at `http://localhost:5000`

### What the SOC Dashboard Shows

- **App Auditor** — all 6 mock OAuth apps scored from 0–100 with risk level badges
- **Live Threat Feed** — polls `events_log.json` every 3 seconds, shows new token captures in real time
- **REVOKE** — marks an app as revoked in the daemon state
- **KILL TOKEN** — fires a POST to the offensive server's `/evict/<id>` endpoint, evicting the stolen token immediately

---

## Running Both Tracks Together (Full Demo)

Open two terminals:

```bash
# Terminal 1 — Offensive
cd offensive
python attacker_server.py

# Terminal 2 — Defensive
cd defensive
python app.py
```

**Demo sequence:**

1. Open `http://localhost:5000` in one browser tab — SOC dashboard
2. Open `http://localhost:5001` in another tab — phishing lure
3. Click **Continue with Google** and authorize with your test account
4. Watch the SOC dashboard threat feed — the `token_captured` event appears within 5 seconds
5. Click **KILL TOKEN** in the dashboard
6. Switch to `http://localhost:5001/c2` — token is marked **EVICTED**

---

## Risk Scoring Engine

The scoring engine in `scorer.py` evaluates OAuth apps on three layers:

### Layer 1 — Dangerous Combo Detection
Pre-defined scope combinations with fixed scores:

| Combination | Score | Reason |
|---|---|---|
| Gmail + Drive + offline_access | 97 | Full persistent data exfiltration |
| admin.directory.user + offline_access | 96 | Full org compromise vector |
| Gmail + offline_access | 92 | Persistent Gmail access |
| Drive + offline_access | 72 | Long-lived Drive exposure |
| Gmail + Drive | 65 | Broad data exposure in one grant |

### Layer 2 — Individual Scope Weights
Applied to scopes not covered by a matched combo:

| Scope | Weight |
|---|---|
| admin.directory.user | 60 |
| mail.google.com | 40 |
| auth/calendar | 40 |
| gmail.modify | 38 |
| auth/drive | 35 |
| gmail.readonly | 22 |
| offline_access | 15 |
| auth/spreadsheets | 18 |
| openid / email | 3 |
| profile | 2 |

### Layer 3 — Compounding Penalty
`+15` added when any write-capable scope coexists with `offline_access`. Write access + persistence = indefinite exfiltration window.

### Score Bands

| Score | Level | Action |
|---|---|---|
| 0 – 39 | 🟢 LOW | No action required |
| 40 – 69 | 🔵 MEDIUM | Review recommended |
| 70 – 89 | 🟡 HIGH | Revoke recommended |
| 90 – 100 | 🔴 CRITICAL | Immediate eviction required |

### Formula

```
score = best_matching_combo_score
      + max(0, individual_weights_for_unmatched_scopes − 10)
      + compounding_penalty (if write_scope + offline_access)
      capped at 100
```

---

## Shared Event Bus

`shared/events_log.json` is the only connection between the two servers. The offensive server appends structured events to it; the defensive daemon reads it every 5 seconds.

Event types:

| Type | Emitted by | Meaning |
|---|---|---|
| `auth_attempt` | Offensive | Victim clicked authorize |
| `token_captured` | Offensive | Token exchange succeeded |
| `exfil_complete` | Offensive | Gmail + Drive data pulled |
| `token_evicted` | Both | Kill switch fired |

---

## Standalone Exfiltration Test

Test exfiltration without running the full OAuth flow:

```bash
cd offensive
python exfiltrator.py <your_access_token_here>
```

Outputs victim Gmail profile, last 5 inbox email subjects and senders, and last 5 modified Drive files.

---

## Ports Reference

| Service | Port |
|---|---|
| Offensive C2 server | 5001 |
| Defensive SOC backend | 5000 |
| Shared event bus | File — `shared/events_log.json` |

---

## Security Notice

> This project is built exclusively for cybersecurity education, research, and hackathon demonstration. It must only be run against Google accounts you own and have added as test users in your Google Cloud Console OAuth consent screen. Do not deploy either server on a public network. The `client_secret.json` file must never be committed to version control.

---

## Cybersecurity Concepts Covered

- OAuth 2.0 Authorization Code Flow with PKCE (RFC 6749, RFC 7636)
- Token hijacking via malicious OAuth app registration
- Scope abuse and violation of the Principle of Least Privilege
- Refresh token persistence and offline access exploitation
- Data exfiltration through legitimate cloud APIs (T1530 — MITRE ATT&CK)
- Steal Application Access Token (T1528 — MITRE ATT&CK)
- JWT structure and payload decoding
- SIEM-style security event ingestion and correlation
- Algorithmic risk scoring (CVSS-inspired scope weight matrix)
- Active incident response — token revocation and kill switch
