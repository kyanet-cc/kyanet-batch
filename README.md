# Kyanet Batch

A single HTML file for bulk IP, domain and CIDR lookups. Open it in a browser, paste a list (or a whole log, it picks out the IPs and domains), press LOOK UP, then sort the table or export CSV or JSON. No install, no server, no accounts.

![screenshot](docs/screenshot.png)

## Use

Download `index.html` and open it, or host it anywhere static (GitHub Pages works). It runs entirely in your browser.

- Paste IPv4, IPv6, CIDRs or domains, or free text. Private addresses, file names like `index.html` and duplicates are dropped.
- Up to 200 items per run, 3 requests at a time.
- Columns: ASN, holder, prefix, country, city, reverse DNS for IPs and CIDRs; registrar, expiry and nameservers for domains. Click a header to sort.

## Where the data comes from

Each item goes straight from your browser to free public services. Nothing passes through a Kyanet server, and the page has a Content-Security-Policy that blocks everything else.

| Data | Source |
| --- | --- |
| ASN, holder, prefix | RIPEstat |
| Country, city | ipwho.is |
| DNS | Cloudflare DNS over HTTPS |
| Domain registration | RDAP through rdap.org |

Those services rate limit. A big batch can hit limits and the failing cells show a short error in the note column. Threat lists (Tor, abuse.ch, GreyNoise) are in the [Kyanet Lens](https://github.com/kyanet-cc/kyanet-lens) extension and the [kyanet](https://github.com/kyanet-cc/kyanet-py) command line tool, because those sources do not allow direct browser requests.

MIT licensed.
