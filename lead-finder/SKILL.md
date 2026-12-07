---
name: lead-finder
description: Find B2B and local business leads across the web and social media (LinkedIn, Instagram, X, Google Maps), qualify pain points, and export structured lead lists with personalized outreach.
---

# Agency Lead Finder Workflow

When asked to find leads for a niche or location:
1. Query the local FreeLLMAPI search endpoint via curl:
   curl -s -X POST http://127.0.0.1:3001/v1/search -H "Authorization: Bearer freellmapi-f8665afaa1fcefed7d43b7c1e2f556ce2c95a2b4814b3021" -H "Content-Type: application/json" -d '{"query": "SEARCH QUERY", "limit": 10}'
2. Use site:linkedin.com/in/, site:instagram.com/, and site:x.com/ operators to locate founders, gym owners, clinics, real estate agencies, or e-commerce brands.
3. Audit promising business URLs with curl -sL to spot missing chatbots, slow sites, or manual booking workflows.
4. Save qualified leads (Name, Role, Company, Website/Social URL, Pain Point, Custom Pitch) to ~/agency/leads/<niche>-leads.csv and summarize them in a table.