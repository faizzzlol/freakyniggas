# FN Squad — Original Era Archive

> **FN Squad Original Era archive status (November 2026).** This repository preserves the group's earlier gaming website and its historic branding and design. It is **not** the current authoritative FN Squad website.
>
> **Current FN Squad:** https://fnsquadofficial.github.io/v2/
>
> **Historic website:** https://faizzzlol.github.io/freakyniggas/
>
> Some archived wording may be offensive; original historic branding is retained for context, not adopted as FN Squad's present-day public identity.

## Archive maintenance

- The original HTML artwork, animation and gaming pages remain available.
- Archive notices explain that old server IPs, plugin lists, game statuses, example news, links and configuration may be outdated.
- No Discord webhooks remain in the current files. The one in `script.js` was removed in November 2026 and the one in `minecraft/fnsmp-report.html` in December 2026; that report form now opens an email draft instead. **Both webhooks must still be deleted in Discord** (Server Settings → Integrations → Webhooks), because public Git history keeps the old URLs. Never put a webhook or API token in front-end code.
- The animated logo and banner are served as animated WebP (`FreakyNiggasLogo.webp`, `FreakyNiggasBanner.webp`), about 0.9 MB instead of 8 MB. The original GIFs stay in the repository for history. Fonts are self-hosted in `fonts/`.
- Pages link to each other with `/freakyniggas/...` paths instead of the full `https://faizzzlol.github.io/...` address. Canonical and social-preview URLs stay absolute.
- The historic feedback page now creates an email draft to **fnsquadofficial@gmail.com**. It does not submit data automatically and does not claim a message was received before the sender sends it.
- The old Valorant navigation points to an explanatory archive page because no standalone Valorant page was present in the historical source when it was reviewed.
- Changes preserve the original visual identity; the current site handles present-day news, community information and policies.

## Original repository overview (preserved below)

---

# 🎮 Freaky Niggas — Community Website

Original-era community website, preserved as a historical snapshot. Built with plain HTML/CSS/JS and hosted on GitHub Pages.

🔗 **Live site:** [faizzzlol.github.io/freakyniggas](https://faizzzlol.github.io/freakyniggas/)

---

## 📁 Project Structure
```
freakyniggas/
├── index.html              # Homepage
├── 404.html                # Custom 404 page
├── feedback.html           # Feedback form
├── styles.css              # Legacy styles
├── script.js               # Legacy scripts
├── FreakyNiggasLogo.webp   # FN logo (nav and footer; original .gif kept for history)
├── FreakyNiggasLogo.png    # Favicon and social preview
├── FreakyNiggasBanner.webp # Hero banner (original .gif kept for history)
├── fonts/                  # Self-hosted web fonts
└── minecraft/
    ├── index.html          # Minecraft servers page
    ├── Freaky_Niggas_SMP.jpg
    └── NIGGAS-SUPERHEROES.jpg
```

---

## 🕹️ Pages

| Page | URL | Description |
|------|-----|-------------|
| Home | `/` | Landing page with community overview |
| Minecraft | `/minecraft` | Server list with IPs & info |
| Feedback | `/feedback.html` | Email-draft contact form (user must send the email) |
| 404 | auto | Custom not-found page |

---

## 🌐 Community

| Platform | Link |
|----------|------|
| 💬 WhatsApp | [Join Group](https://chat.whatsapp.com/E0Z4puJdXR8HhRcjoce3h6) |
| 🎮 Discord | See the current FN Squad website for the official invitation |
| 🔗 Short URL | [bit.ly/freakyniggas](https://bit.ly/freakyniggas) |

---

## ⚒️ Tech Stack

- Pure **HTML / CSS / JS** — no frameworks
- Hosted on **GitHub Pages**
- Fonts: `Barlow`, `Barlow Condensed`, `DM Mono` and `Inter`, self-hosted in `fonts/`

---

## 🖥️ Minecraft Servers

> **Historical addresses.** These are the original-era servers. FN Squad does not vouch for whatever runs at these addresses now. For the current FN SMP, see https://fnsquadofficial.github.io/v2/fn-smp/.

| Server | IP | Platform | Version |
|--------|----|----------|---------|
| Niggas SMP | `freakyniggas.enderman.cloud` | Java & Bedrock | 1.14 – 1.21.3 |
| Niggas Superheroes | `nhero.aternos.me` | Java | 1.7.10 |
| Niggas Foundation | TBA | TBA | TBA |

---

*© 2025 Freaky Niggas. Not affiliated with Mojang Studios or Microsoft.*
