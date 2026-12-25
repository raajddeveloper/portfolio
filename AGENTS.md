# AGENTS.md — Portfolio Repository Guide for AI Agents

This is Raaj's PUBLIC portfolio repository (github.com/raajddeveloper/portfolio).
It presents products to freelance clients. It contains NO product source code.

## Owner / context
- Owner: Raaj, GitHub @raajddeveloper, full-stack developer (Tamil Nadu, India).
- Business model: product code lives in PRIVATE repos (whatsapp-business-os,
  clinic-os, restaurant-qr-os, salon-os, school-os). This public repo is the
  shop window: live demo links, demo logins, screenshots, demo videos.
- Clients get a deployed, customised system with hosting + support.

## Structure
- `README.md` — root portfolio: product table with live links + demo logins,
  tech, services, how working with Raaj works, contact.
- `<product>/README.md` — one folder per product: what/who/features, live demo
  + login, demo videos, screenshots, tech, honest scalability summary,
  customisation offer, private-source note.
- `<product>/demo-tamil.mp4`, `<product>/demo-english.mp4` — demo videos
  (Tamil female voiceover + English). Large binaries: parent decides upload
  route (repo push vs GitHub Releases). If videos are absent in a checkout,
  READMEs note they are in Releases / available on request.
- `<product>/screenshots/` — 2–3 best screenshots per product.

## Products (live demos, Render free tier, seeded demo data)
1. whatsapp-business-os — https://whatsapp-business-os-prv9.onrender.com — owner@demo.local/demo12345
2. clinic-os — https://clinic-os-a9i8.onrender.com — doctor@demo.local/demo12345
3. restaurant-qr-os — https://restaurant-qr-os.onrender.com — owner@demo.local/demo12345 — public /menu/spice-route?table=T1
4. salon-os — https://salon-os-kvic.onrender.com — owner@demo.local/demo12345 — public /book/glow-studio
5. school-os — https://school-os-ot76.onrender.com — admin@demo.local/demo12345

## Rules for agents
- Never add product source code, secrets, .env files or client data here.
- Demo credentials above are intentional public demo logins (seeded data only).
- Keep claims honest: free-tier demos sleep/reset; scalability section must
  keep the honest current-limits + scale-path framing. No fake stats/users.
- When a product changes (new URL, features, video), update BOTH the root
  README table and that product's folder README.
- Adding a product: create `<slug>/README.md` + screenshots + videos following
  the existing folder pattern, add a root table row, update this file.
- Tone: clear, simple English for Indian small-business owners; Tamil video
  first where relevant. No emoji-heavy marketing; a 🎬 for videos is fine.
