# HackMeFirst — the customer page

Type a website address, get a plain-language report of the doors a stranger could open, ranked fix-tonight to fix-this-month.

- Read-only by design: the page fetches your site the way a stranger's browser would. No exploit code, no password guessing, nothing touched.
- Scans your own site or our live practice target: https://khetkumar52-crypto.github.io/hackmefirst-demo/
- The scan engine that caught all 11 planted holes in the practice target lives at https://github.com/khetkumar52-crypto/hackmefirst-demo
- Honest limits, printed on every report: surface only. It does not see what happens after login, server settings, malware inside, or APIs.
- Cross-origin reads go through public relays when a site blocks direct browser reads; the production engine reads from its own server instead.

Only scan sites you own or have permission to test.
