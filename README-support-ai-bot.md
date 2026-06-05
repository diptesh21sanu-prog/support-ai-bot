# 🤖 SupportAI — Customer Support Bot with Escalation Logic

> A production-grade AI customer support chatbot with confidence scoring, RAG over a knowledge base, and intelligent human escalation.

![SupportAI](https://img.shields.io/badge/AI-Claude%20Sonnet-blue) ![HTML](https://img.shields.io/badge/Stack-HTML%2FJS-orange) ![License](https://img.shields.io/badge/License-MIT-green)

## ✨ Features
- 🧠 **RAG-powered Responses** — Answers grounded in a structured knowledge base
- 📊 **Confidence Scoring** — Real-time 0–100% confidence indicator per response
- ⚠️ **Auto Escalation** — Detects frustration, fraud, repeated issues → routes to human agent
- 💬 **Quick Replies** — Context-aware follow-up suggestion buttons
- 📈 **Session Analytics** — Live metrics: resolved, escalated, avg confidence, message count
- 📚 **KB Article Panel** — Clickable knowledge base articles in sidebar
- 🏷️ **Topic Classification** — Auto-detects: orders, returns, billing, account, product

## 🧩 Escalation Logic
The bot escalates to a human agent when:
- Confidence score drops below 60%
- Keywords detected: "fraud", "unauthorized", "legal action"
- High-value order (>₹50,000)
- Customer expresses repeated or extreme frustration

## 🚀 How to Run
1. Clone repo and open `index.html` in browser
2. Chat with the bot — it responds using the built-in KB
3. Try triggering escalation: *"This is fraud, I want to sue you!"*

## 🛠️ Tech Stack
- **Frontend:** Vanilla HTML, CSS, JavaScript
- **AI:** Anthropic Claude Sonnet API
- **Pattern:** RAG (Retrieval Augmented Generation) with in-context KB
- **Fonts:** DM Sans, DM Mono

## 📋 Knowledge Base Coverage
- Order tracking & shipping
- Returns & refunds (30-day policy)
- Billing & payment methods
- Account & password recovery
- Product warranty claims

## 💼 Resume Description
> Developed a production-grade AI customer support chatbot with confidence-based escalation logic, RAG over a structured knowledge base, topic classification, quick-reply suggestions, and a live session analytics dashboard.

## 🌐 Deployment Options
- GitHub Pages (static)
- Hugging Face Spaces
- Vercel / Netlify

---
Built with ❤️ as part of Gen AI / AIML portfolio
