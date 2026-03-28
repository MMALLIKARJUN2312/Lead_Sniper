# Lead Sniper — High Value GitHub Lead Tracker

## Overview

Lead Sniper is an automated workflow built using n8n that detects high-value GitHub users (based on followers or repositories) who star a repository and generates a personalized sales pitch.

---

## Features

* Tracks GitHub stargazers
* Enriches user data via GitHub API
* Filters high-value users
* Generates personalized sales pitch
* Sends alert to Discord

---

## Workflow Logic

1. Cron/Webhook triggers workflow
2. Fetch stargazers from GitHub repo
3. Fetch detailed user profile
4. Apply filter:

   * followers > 100 OR public_repos > 50
5. Generate AI sales pitch
6. Send message to Discord

---

## Live Demo

* App URL: https://lead-sniper-automation.onrender.com
* Webhook URL: https://lead-sniper-automation.onrender.com/webhook/lead-sniper

---

## Setup Instructions

1. Import `workflow.json` into n8n
2. Add GitHub API token
3. No external API key required (AI logic implemented via Code node)
4. Add Discord webhook URL
5. Activate workflow

---

## AI Pitch Generation

To ensure the workflow is fully portable and does not depend on external APIs, the sales pitch is generated using an n8n Code node.

This creates a simple personalized message using user data (name, bio, company).

In production, this can be replaced with an LLM like OpenAI or Gemini.

---

## Output Example

A message is sent to Discord:

-- High Value Lead  
-- Name  
-- Company  
-- Bio  
-- AI Sales Pitch  

---

### Logic Log

- Used GitHub API with proper headers (`User-Agent`, `Accept`)
- Implemented batching using "Loop Over Items" (1 user at a time)
- Used webhook-based trigger for controlled execution
- Avoided external LLM APIs to eliminate rate-limit failures and improve reliability
- Added delay between requests to handle Discord webhook rate limits

---

## Demo

[[Loom/Screen Recording](https://drive.google.com/file/d/1HwY8LuPzEHBK_Vj-2GkoOef3UnaIcpal/view?usp=drive_link)]

---

## Files Included

* workflow.json → n8n workflow
* screenshots → Proof of execution
* README file
  
## Future Improvement

* Replace the Code node with an LLM (OpenAI/Gemini) for dynamic personalization.

---
