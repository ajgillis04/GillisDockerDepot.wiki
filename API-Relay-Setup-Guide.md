# API Relay Setup Guide

## Introduction
Some networks, such as an office firewall, block a particular HTTPS API that you need for a tool you're allowed to use. **api-relay** is a tiny keyed reverse proxy on your home server. The tool talks to `https://relay.example.com`, and the relay passes the request on to the real API through your home connection.

It only passes requests that carry the right key header. Anything else gets `403`.

> Check that using it is allowed on the network you're on. With your employer's network, read their policy first.

## How It's Set Up Here
`compose/server1/api-relay.yaml`:
```yaml
services:
  api-relay:
    container_name: api-relay.${HOST_NAME}
    image: caddy:2.10.2-alpine
    environment:
      TZ: ${TZ}
      RELAY_KEY: ${RELAY_KEY}            # random, in .env
      RELAY_UPSTREAM: ${RELAY_UPSTREAM}  # the API's hostname, in .env
    networks:
      - mediaserver
    volumes:
      - ${COMPOSE_DIR}/api-relay/Caddyfile:/etc/caddy/Caddyfile:ro
    restart: always
```
No port is published. It's reached only through the [[Cloudflared Tunnel Setup]].

`compose/server1/api-relay/Caddyfile`:
```
{
	admin off
	auto_https off
}

:8080 {
	@authorized header X-Relay-Key {$RELAY_KEY}

	handle @authorized {
		request_header -X-Relay-Key
		reverse_proxy https://{$RELAY_UPSTREAM} {
			header_up Host {$RELAY_UPSTREAM}
			flush_interval -1 # stream replies as they arrive
		}
	}

	handle {
		respond 403
	}
}
```
* **The key header is removed** before the request goes on, so the API never sees it.
* **`flush_interval -1`** passes streamed replies through as they arrive.

## Two Locks: Relay Key and Cloudflare Service Token
Your other sites sit behind Cloudflare Access with a browser login, which a command-line tool can't complete. Give the relay hostname its own Access application that allows only a **service token**:

1. Zero Trust → Access → **Service Auth → Service Tokens → Create**. Save the Client ID and Secret; the secret is shown once.
2. Create a policy with action **Service Auth**, including that token.
3. Create a self-hosted Access application for `relay.example.com` with only that policy. A specific hostname takes priority over a wildcard application.

The client then sends three headers: the two Cloudflare ones and the relay key.
```
CF-Access-Client-Id: <id>
CF-Access-Client-Secret: <secret>
X-Relay-Key: <key>
```
**Testing:** any one header on its own should get `403`. All three should reach the API.

## Client Side
Point the tool at the relay instead of the API, if it lets you set a base URL and extra headers. Many API clients do, through environment variables for the base URL and for custom headers.

## Troubleshooting
* **`SSLV3_ALERT_HANDSHAKE_FAILURE` from the client:** the network blocks the host the client is trying to reach. Check whether that request actually goes through the relay; sign-in flows often go to a different host.
* **Certificate errors on a work network:** the firewall is decrypting HTTPS with its own certificate. The client needs that company certificate trusted, e.g. `NODE_EXTRA_CA_CERTS` for Node-based tools. It also means the firewall can read the traffic.
* **Pick a dull hostname.** Names that sound like a product or a category can get blocked by category filters.
