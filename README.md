# DNS and WHOIS Information Gathering

- **Student:** Ekansh Poonia
- **Roll No.:** 2503201000489
- **College:** ABES Engineering College
- **Target Domain:** example.com

## Commands Executed
- `dig +noall +answer example.com A` (and AAAA, NS, MX, TXT)
- `host -a example.com`
- `whois example.com`

## Output Files
- `outputs/example.com_dig.txt` — DNS records (A, AAAA, NS, MX, TXT)
- `outputs/example.com_host.txt` — `host` lookup output
- `outputs/example.com_whois.txt` — WHOIS lookup output

## Key Observations
- **A Records:** `104.20.23.154`, `172.66.147.243` (TTL 106)
- **AAAA Record:** `2606:4700:90c5:72db:f2ef:14a:ef6b:ff98` (TTL 51)
- **NS Records:** `elliott.ns.cloudflare.com.`, `hera.ns.cloudflare.com.` (TTL 40811)
- **MX Record:** `0 .` (null MX — domain does not accept email)
- **TXT Records:** `v=spf1 -all` (blocks unauthorized email sending) and a verification token (`_k2n1y4vw3qtb4skdx9e7dxt97qrmmq9`)
