# Tech Spec v1 — Onchain Portfolio Site

## Goals
- Build a personal **crypto portfolio + blog** site.  
- Host entirely on **IPFS + ENS**, archive important releases on **Arweave**.  
- Add **Farcaster comments** for social layer.  
- Share the process as a **reality show on CT**.  

---

## MVP (2 weeks)
- Static pages: Home, Projects, Portfolio, Guides, About.  
- Content in **MDX** (projects, assets, guides).  
- Deploy flow: `MDX → Next.js build → IPFS CID → ENS contenthash`.  
- Rollback = switch ENS back to old CID.  

---

## Future Features
- **NFT module:** Mint posts/artworks as ERC-721/1155.  
- **Revenue Splits:** automatic income distribution (author/platform).  
- **UGC blogging:** users publish with wallet → Tableland or Ceramic.  
- **Web3 ads:** AdEx / Adshares integration for onchain monetization.  

---

## Architecture
```
Content (MDX) 
   ↓
Build (Next.js static)
   ↓
IPFS (CID) ——→ ENS (contenthash)
   ↓
Arweave (permanent archive)
```

---

## Tech Stack
- **Frontend:** Next.js 14 + TypeScript + Tailwind + shadcn/ui.  
- **Content:** MDX + Contentlayer.  
- **Wallet connect:** wagmi + RainbowKit.  
- **Social:** Farcaster embeds.  
- **Hosting:** IPFS (web3.storage/Fleek), Arweave for archives.  
- **Domain:** ENS (.eth).  

---

## Acceptance Criteria (MVP)
- 6 pages working (Home, Projects, Project page, Portfolio, Guides, About).  
- Farcaster comments visible on project & guide pages.  
- Successful deploy to IPFS + accessible via ENS.  
- Minimum content: 3 projects, 6–10 assets, 2–3 guides.  

---

*Built in public. No servers, only web3.*  
