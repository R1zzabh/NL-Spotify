# 🎵 TasteBridge AI — Spotify Discovery Case Study

> **An AI-native music discovery concept** that solves Spotify's repeat-recommendation problem by giving listeners a controllable path from familiar comfort to meaningful novelty.

![Status](https://img.shields.io/badge/status-case_study-1DB954?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)
![Deploy](https://img.shields.io/badge/deploy-GitHub_Pages-222?style=flat-square&logo=github)

---

## 🚀 Live Demo

Deploy with **GitHub Pages** and open the evidence pack as the entry point:

```
https://<your-username>.github.io/NL-Spotify/spotify_framework_evidence_pack.html
```

| Page | URL |
|------|-----|
| 📊 Research Evidence Pack | [`spotify_framework_evidence_pack.html`](spotify_framework_evidence_pack.html) |
| 🔍 AI Review Discovery Engine | [`spotify_review_discovery_workflow.html`](spotify_review_discovery_workflow.html) |
| 🎧 TasteBridge MVP Prototype | [`tastebridge_mvp.html`](tastebridge_mvp.html) |

---

## 📋 Problem Statement

**Active seekers with mature Spotify taste profiles repeatedly fall back into familiar songs** because recommendations infer preference from listening history, while the user is actually seeking controlled novelty.

Spotify's own research shows that more diverse listening is associated with higher conversion and lower churn — yet the current recommendation surfaces optimize for comfort, not exploration.

---

## 📦 Project Structure

```
NL-Spotify/
├── spotify_framework_evidence_pack.html   # Full research evidence pack with sources
├── spotify_review_discovery_workflow.html  # Interactive review analysis engine demo
├── tastebridge_mvp.html                   # TasteBridge AI concept prototype
├── spotify_review_analysis_n8n.json       # n8n workflow blueprint (importable)
├── spotify_user_interview_kit.md          # User research interview protocol
└── README.md                              # This file
```

---

## 🧩 Deliverables

### 1. Research Evidence Pack
A fully sourced research document with:
- 16 public sources (Spotify official, Community, Reddit, App Store, competitors)
- Coded themes: repetition fatigue, over-personalization, taste contamination, opaque steering
- 6 testable hypotheses for primary research
- Interview protocol with screener, guide, and coding template

### 2. AI Review Discovery Engine
An interactive demo that:
- Ingests user feedback (paste, CSV, or sample data)
- Classifies discovery pain themes using keyword taxonomy
- Segments users (active seekers, context listeners, library guardians, etc.)
- Generates product hypotheses from the corpus
- Supports a "Ask the corpus" Q&A interface

### 3. TasteBridge AI MVP Prototype
A working concept prototype featuring:
- **Natural-language discovery prompts** — describe what you want
- **Comfort-to-novelty slider** — control how adventurous recommendations get
- **Discovery guardrails** — no repeats, avoid viral, prefer deep cuts, explain bridges
- **Anchor → Bridge → Leap architecture** — safe-to-new track progression
- **AI explanations** — why each track was chosen
- **Mid-session feedback** — "Too weird" / "Too familiar" steering

### 4. n8n Workflow Blueprint
A production-ready automation schema (`spotify_review_analysis_n8n.json`) with:
- Webhook + scheduled ingestion from App Store, Reddit, Spotify Community
- GPT-4o-mini extraction with structured product-insight schema
- OpenAI embeddings + pgvector storage
- GPT-4o opportunity brief generation
- Google Sheets PM dashboard output

### 5. User Interview Kit
A research-ready interview protocol with:
- Target segment definition (algorithm-aware power listeners)
- 6-participant sample plan
- Screener questions
- 30-minute semi-structured interview guide
- Coding template for synthesis

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Vanilla HTML, CSS, JavaScript |
| Design | Dark theme, Spotify-inspired palette, responsive grid |
| AI Analysis | Client-side keyword taxonomy + segment classification |
| Production Workflow | n8n, OpenAI GPT-4o / GPT-4o-mini, pgvector, Google Sheets |
| Deployment | GitHub Pages (static HTML) |

---

## 🌐 Deploy to GitHub Pages

1. Go to your repo **Settings → Pages**
2. Under **Source**, select `Deploy from a branch`
3. Choose `main` branch and `/ (root)` folder
4. Click **Save**
5. Your site will be live at `https://<username>.github.io/NL-Spotify/`

### Quick links after deploy:

| Deliverable | Path |
|------------|------|
| Evidence Pack (start here) | `/spotify_framework_evidence_pack.html` |
| Review Engine Demo | `/spotify_review_discovery_workflow.html` |
| TasteBridge Prototype | `/tastebridge_mvp.html` |

> **Tip:** Append `?demo` to the TasteBridge or Review Engine URLs to auto-load sample data.

---

## 📊 Key Research Findings

| Theme | Evidence Count | Root Cause |
|-------|---------------|------------|
| Repetition fatigue | High | Historical taste signals overpower novelty |
| Over-personalization | High | Optimization for relevance, not exploration intent |
| Same vibe but new | Medium | Users want constrained novelty, not random |
| Taste contamination | Medium | Contextual listening pollutes identity-level taste |
| Opaque steering | Medium | Users lack control and feedback clarity |

---

## 🎯 Target Segment

**Algorithm-aware power listeners** with mature taste profiles:
- 5+ hours/week on Spotify
- Uses 2+ discovery surfaces (Discover Weekly, daylist, Radio, Smart Shuffle, DJ, AI Playlist)
- Has felt recommendations are repetitive in the last 3 months
- Mix of Premium and Free (skewed Premium for business case)

---

## 📄 License

This project is released under the [MIT License](LICENSE).

---

## 👤 Author

Built as a product management case study demonstrating AI-native product thinking, evidence-based research methodology, and interactive prototyping.

---

<p align="center">
  <b>⭐ Star this repo if you found it useful!</b>
</p>
