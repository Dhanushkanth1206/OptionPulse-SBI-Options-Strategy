# Technology stack notes

This document describes how the technologies appear in the supplied OptionPulse Python application.

## Python

Python contains the application flow: configuration, authentication, instrument selection, price handling, P&L calculation, exit checks and logging.

## Angel One SmartAPI

The code creates a `SmartConnect` client, generates a session using the client ID, password/PIN and current TOTP, then obtains a JWT token and feed token. The exact permissions and API behaviour depend on the broker account and current SmartAPI documentation.

## SmartWebSocketV2

The application creates a `SmartWebSocketV2` client and assigns callbacks for open, data, error and close events. When the connection opens, it subscribes to option tokens and index tokens. Incoming `last_traded_price` values are divided by 100 before being stored as rupee prices; this conversion follows the supplied code's assumption about the feed field units.

## Pandas and CSV

Pandas is used to create DataFrames and append rows to a CSV log. The CSV contains timestamps, symbols, entry prices, current prices, CE/PE P&L and total/combined P&L.

## Flask

Flask exposes a GET route at `/api/status`. The route returns the shared in-memory status as JSON. In the supplied code, Flask binds to `127.0.0.1:5000`, which means it listens on the server's loopback interface.

## Threading

Background threads run the Flask app, news polling and WebSocket connection. Locks are used around shared state and live-price dictionaries to reduce unsafe concurrent access.

## Requests and XML

Requests downloads the instrument master JSON and the RSS feed. `xml.etree.ElementTree` parses the RSS XML to extract news titles and links.

## python-dotenv and PyOTP

`python-dotenv` loads configuration from a `.env` file. PyOTP generates the current time-based one-time password from the TOTP secret. Secrets should never be committed to a public repository.

## SBI-only strategy scope

The configured underlying for this project is State Bank of India (SBI). The strategy buys one CE lot and one PE lot simultaneously. It is a long straddle only when both option legs share the same strike and expiry; otherwise it is not technically a straddle. The supplied October monthly-expiry starting reference premiums are CE ₹28 and PE ₹23. The stated lot size is 750, giving a reference combined premium outlay of ₹38,250 for one lot of each leg before costs. These are not assumed to be the daily entry prices.
