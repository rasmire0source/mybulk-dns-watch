# bulk-dns-watch
Bulk DNS Watch

A fast, 100% browser-based bulk DNS lookup, provider detection, and IPv4/domain blacklist reputation checker—built as a single-file web application with zero backend and zero stored history.

Features

Bulk DNS Resolution: Query A, AAAA, CNAME (with full CNAME chain chasing), MX (sorted by priority), TXT, NS, SOA, CAA, DMARC, A + NS + DMARC combo, and automatic reverse PTR records for IPv4 addresses.

Multi-Resolver Engine: Resolves via Google (8.8.8.8), Cloudflare (1.1.1.1), and Quad9 (9.9.9.9) DNS-over-HTTPS with authoritative tie-breaking and a Compare Both mode that flags resolver mismatches (DIFF).

Smart DMARC Diagnostics: Detects misplaced DMARC records (e.g., published on root @ or duplicated domain suffixes) and generates a one-click copyable v=DMARC1 template when missing.

45+ DNS & Hosting Provider Detection: Automatically identifies Cloudflare, AWS Route 53, GoDaddy, Namecheap, Spaceship, Dynadot, NameBright, Porkbun, Hostinger, ClouDNS, DreamHost, BigRock, Cosmotown, Atak Domain, DigitalOcean, Vercel, Netlify, and more.

Real-Time Blacklist (DNSBL) Checks:

IPv4 Lists: Spamhaus ZEN, Barracuda, RATS Spam, and Suomispam.

Domain Lists: Spamhaus DBL, SURBL, URIBL, SEM URI, NordSpam DBL, and Barracuda (with automatic 2x confirmation on listed hits).

Input Sanitizer & Bulk Workflow: Automatically strips http(s)://, paths, ports, whitespace, and duplicates; converts IDN domains to Punycode; supports live filtering, click-to-copy values, bulk Copy Values, and Export CSV.

Privacy-First (No-History): Stores zero data on disk (localStorage, sessionStorage, and browser caches are wiped on load, on Clear, and automatically every 60 minutes).
