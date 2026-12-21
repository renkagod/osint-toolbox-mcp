# Changelog

The project follows [Semantic Versioning](https://semver.org/). The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [1.1.1] - 2026-12-22

### Fixed

- `--install` puts dnsrecon on Python 3.14, which dnsrecon 1.7.0 requires; on 3.12 it no longer built.
- `--install` shows why a Python tool failed to build instead of uv's general hint, and retries downloads after a dropped connection or a server error.
- `--install` reads ExifTool's version and checksums from SourceForge when exiftool.org doesn't answer.
- crt.sh and Wayback Machine lookups wait up to a minute for the site to recover from a 502 before giving up.

### Changed

- The Docker image updates Maigret to 0.6.7, dnspython to 2.9.2 (fixes two denial-of-service vulnerabilities) and idna to 3.22.

## [1.1.0] - 2026-09-24

### Added

- `osint-toolbox-mcp --install` installs the missing tools without admin rights: Python tools with `uv tool install`, SpiderFoot and Blackbird as checkouts with their own environments, PhoneInfoga, subfinder and ExifTool as downloads checked against their published checksums. `--install sherlock maigret` installs only the tools named.
- `osint_toolbox_status` tells the agent which tools are installed and how to install the missing ones.
- subfinder (passive subdomain search), dnstwist (registered lookalike domains) and dnsrecon (DNS reconnaissance).
- Built-in lookups that need nothing installed: WHOIS (RDAP, with a fallback to plain WHOIS for registries without RDAP), DNS records over HTTPS, certificate transparency search (crt.sh) and Wayback Machine snapshots.
- Built-in lookups honor HTTP and SOCKS5 proxies from `HTTP_PROXY`, `HTTPS_PROXY` and `ALL_PROXY`.
- `OSINT_TOOLBOX_HOME` sets where `--install` puts checkouts and downloads; the server looks there without further setup.

### Changed

- The Docker image adds subfinder, dnstwist and dnsrecon.

## [1.0.1] - 2026-09-24

### Fixed

- Run from `uvx` (or any virtual environment), the server started SpiderFoot and Blackbird checkouts without their own `.venv` with its own Python, which lacks their packages. It now looks for Python on PATH outside its own environment.
- `--check` shows tool paths in the platform's usual form.

## [1.0.0] - 2026-09-24

First release.

### Added

- MCP server over stdio with nine tools: Sherlock, Holehe, Maigret, GHunt, theHarvester, SpiderFoot, Blackbird, PhoneInfoga and ExifTool.
- Tools are found on PATH, in the folders `uv tool` and `pipx` install into, or through `OSINT_*` variables. Tools that aren't installed are not offered.
- `osint-toolbox-mcp --check` shows which tools are installed and whether they start.
- Supports MCP protocol revisions 2024-11-05 to 2025-11-25 (initialize handshake) and 2026-07-28 (stateless requests).
- Requests run concurrently. A cancelled request stops its tool together with the processes the tool started.
- Compact results: Maigret's report is reduced to profile URLs and the data found on them, SpiderFoot events are grouped by type without duplicates, and every result is capped at 100,000 characters (`OSINT_MAX_OUTPUT_CHARS`).
- Values that start with `-` are rejected, so no tool can mistake an input for an option.
- Docker image for linux/amd64 and linux/arm64 with every tool except Blackbird, which has no license that allows redistributing it.
- MCP bundle (`.mcpb`) for desktop clients that install servers with one click.
