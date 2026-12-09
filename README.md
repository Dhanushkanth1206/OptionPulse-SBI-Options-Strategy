# OptionPulse – Options Strategy Monitoring & Performance Analytics

> A Python-based, cloud-hosted application for monitoring simulated CE/PE options strategies, calculating live mark-to-market P&L, and reviewing historical performance.

## Project overview

OptionPulse connects to Angel One SmartAPI for authentication and market data. It uses SmartWebSocketV2 to receive live price updates, calculates simulated strategy P&L, exposes application status through a Flask HTTP endpoint, and writes time-stamped records to CSV.

The application was deployed on an AWS Lightsail Linux virtual server. WinSCP/SFTP was used to retrieve output files from the remote server for analysis.

**Scope clarification:** The supplied implementation labels entries as `PAPER BUY`. It records simulated entry prices and calculates mark-to-market P&L; it does not place live buy/sell orders. The displayed results are therefore simulated results, not verified realized brokerage-account profits.

**Underlying instrument:** State Bank of India (SBI) only.

**Strategy:** Simultaneous purchase of one SBI CE lot and one SBI PE lot. This is a long-straddle structure if both options have the same expiry and strike; confirm the strike details before describing it definitively as a straddle.

**October monthly-expiry starting reference premiums supplied by the project owner:**

| Contract | Premium at the start of the October monthly-expiry period |
|---|---:|
| SBI CE | ₹28 |
| SBI PE | ₹23 |
| Combined premium | **₹51** |

With a lot size of 750 and one lot of each leg, the illustrative combined premium outlay at those reference premiums is:

`(₹28 + ₹23) × 750 = ₹38,250`

These are reference premiums at the start of the October monthly-expiry period, not fixed daily entry prices and not current quotes. Daily trade returns must use that day's actual CE and PE entry premiums.

## Main capabilities in the supplied implementation

- Angel One SmartAPI session authentication using credentials and TOTP.
- Download and processing of the Angel One instrument master.
- Selection of listed CE and PE contracts around the underlying spot price.
- SmartWebSocketV2 subscription for option and index price updates.
- Simulated entry-price capture and CE/PE mark-to-market P&L calculation.
- Per-strategy profit target and time-based exit checks.
- Combined P&L target monitoring across configured strategies.
- CSV trade logging using Pandas.
- Flask `/api/status` endpoint returning application state as JSON.
- Background market-news retrieval from an RSS feed.
- Cloud execution on AWS Lightsail and file retrieval over SFTP using WinSCP.

## Technology stack

| Technology | Role in this project |
|---|---|
| Python | Main application language and strategy logic |
| Angel One SmartAPI | Broker authentication, LTP lookup and instrument data |
| SmartWebSocketV2 | Streaming market-price updates |
| PyOTP | Time-based one-time password generation |
| Pandas | Instrument data processing and CSV logging |
| Flask | HTTP endpoint for application status |
| Flask-CORS | Cross-origin request configuration |
| Requests | HTTP requests for master data and RSS news |
| Python threading | Background WebSocket, Flask and news tasks |
| python-dotenv | Loading credentials from environment variables |
| XML ElementTree | Parsing RSS XML |
| CSV | Local trade-log persistence on the server |
| AWS Lightsail | Cloud virtual server hosting |
| Linux / SSH | Remote server administration |
| WinSCP / SFTP | Securely downloading server output files |

## High-level architecture

See [`architecture/system-architecture.png`](architecture/system-architecture.png).

1. The Python application loads credentials from its environment.
2. It authenticates with Angel One SmartAPI.
3. It downloads the instrument master and identifies option contracts.
4. It connects to SmartWebSocketV2 and subscribes to relevant tokens.
5. Incoming prices update an in-memory price dictionary.
6. The strategy loop calculates CE, PE and combined P&L.
7. The application checks target and time-based exit conditions.
8. Pandas appends time-stamped records to a CSV file.
9. Flask exposes shared application state at `/api/status`.
10. WinSCP/SFTP is used from a Windows computer to download files from Lightsail.

## Screenshots

### October 2026

- [October performance dashboard](screenshots/october-performance-dashboard.webp)
- [October daily trade details](screenshots/october-daily-trade-details.webp)

### November 2026

- [November performance dashboard](screenshots/november-performance-dashboard.png)
- [November daily trade details](screenshots/november-daily-trade-details.webp)

These are the dashboard screenshots supplied for this project. Missing dates in the November records were attributed to days when the application was not started in time; the screenshots alone do not establish the cause of every missing record.

## Performance interpretation

The dashboard screenshots show the following displayed P&L totals:

| Month | 9:15 AM entry | 9:16 AM entry | Sum of displayed totals |
|---|---:|---:|---:|
| October 2026 | ₹8,813 | ₹5,175 | ₹13,988 |
| November 2026 | ₹5,363 | ₹4,425 | ₹9,788 |
| **Combined** | **₹14,176** | **₹9,600** | **₹23,776** |

These figures are copied from the dashboard summary cards. They are not independently recalculated from the raw trade data in this repository.

A return percentage cannot be established from P&L alone. It requires a clearly defined capital denominator and the underlying entry premiums, quantities/lot sizes, and applicable costs. Brokerage, taxes, exchange charges, slippage and execution differences may change actual results.

## Deployment overview

The application was run on an AWS Lightsail Linux instance. The Windows computer was used to connect to the server and retrieve files using WinSCP over SFTP.

This repository intentionally documents the deployment at a high level. It does not contain server IP addresses, login credentials, SSH private keys, API credentials, TOTP secrets, or the private application source code.

## Repository contents

```text
OptionPulse-Options-Analytics/
├── README.md
├── .gitignore
├── screenshots/
│   ├── october-performance-dashboard.webp
│   ├── october-daily-trade-details.webp
│   ├── november-performance-dashboard.png
│   └── november-daily-trade-details.webp
├── architecture/
│   └── system-architecture.png
└── docs/
    ├── technology-stack.md
    ├── deployment-overview.md
    └── performance-analysis.md
```

## Security and privacy

This is a documentation-only portfolio repository. Do not add:

- `.env` files or API keys
- Angel One client IDs, passwords, TOTP secrets, JWTs or feed tokens
- SSH private keys or server passwords
- Account identifiers or private broker statements
- The private Python source code, unless you later decide to publish it after a security review

Before publishing, inspect every screenshot for personal, account or infrastructure details you do not want public.

## Limitations and future improvements

The supplied code is a monitoring and paper-entry implementation. Potential engineering improvements include:

- Preserve existing CSV history instead of recreating the CSV header on every startup.
- Use date-partitioned output files and backups.
- Add WebSocket reconnection, resubscription and stale-price detection.
- Add daily session scheduling and service supervision.
- Improve structured logging and failure alerts.
- Validate simulated results against broker order/trade records before making claims about realized performance.
- Include transaction costs and slippage in performance analysis.

## Author

Dhanushkanth M
