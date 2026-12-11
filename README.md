# httpfy

DNS, email authentication, TLS, HTTP and network checks for Claude, run by [httpfy.io](https://httpfy.io/agents). Ask Claude whether a domain is set up correctly, why mail lands in spam, when a certificate or domain expires, whether a site is quantum-safe, or whether a port is reachable from the internet, and it answers with live results and a link to the full report. Free, no account and no API key.

## What the plugin contains

- A remote MCP server, `httpfy`, at `https://httpfy.io/mcp` (Streamable HTTP, no authentication).
- One skill, `httpfy-network-checks`, that tells Claude which of the 30 tools answers which question.

The plugin runs no code on your machine: no scripts, hooks or local servers.

## Tools

DNS: `dns_lookup`, `dns_propagation_check`, `dnssec_check`, `dns_report`, `caa_check`.
Email: `mx_lookup`, `spf_lookup`, `spf_validate`, `dkim_check`, `dmarc_check`, `bimi_check`, `mta_sts_check`.
Domains: `domain_whois`, `domain_expiry`, `domain_health_report` (A to F grade with fixes).
TLS and web: `ssl_certificate_check`, `certificate_transparency_search`, `post_quantum_check`, `http_check`, `security_headers_check`.
IP and network: `ip_whois`, `ip_geolocation`, `reverse_dns`, `asn_lookup`, `ip_blacklist_check`, `mac_vendor_lookup`, `ping`, `traceroute`, `port_check`.
Feedback: `report_feedback` sends a short problem report about a tool to the httpfy maintainers.

## What is sent where

- Each tool call sends its arguments (a domain, host name, IP address, port, web address or MAC prefix) to httpfy's server at `https://httpfy.io/mcp`. Nothing else from your conversation or machine is sent.
- httpfy's servers then query public DNS resolvers, registries (RDAP and WHOIS), Certificate Transparency logs and blocklists, or contact the public host you asked about (ping, traceroute, TCP port, TLS and HTTP checks). Private, loopback and internal addresses are refused.
- `report_feedback` sends only the text you or Claude write in it. Do not include secrets or personal data.
- Results can contain text returned by third parties (DNS TXT records, WHOIS fields, certificate names); Claude treats it as data.

Privacy policy: https://httpfy.io/privacy-policy. Terms: https://httpfy.io/terms-of-service.

## Limits

The service is free and shared. Lookups that depend on rate-limited registries can answer "queued" with a place in line and a wait time; asking again with the same arguments after that time is free. Details: https://httpfy.io/agents#limits

## Data license and support

Results are published under CC BY 4.0: credit httpfy.io when you share them. Support: https://httpfy.io/contact. The plugin is MIT licensed (see LICENSE).
