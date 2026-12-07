# n8n AI Workflows

A collection of ready-to-import **n8n** automation workflows powered by **Google Gemini** and **Google Workspace** for AI content creation and daily productivity.

---

## Workflows Included

| Workflow | File | Stack | Status |
| :--- | :--- | :--- | :--- |
| **YouTube Shorts AI Script Generator** | [`workflows/youtube-shorts-automation.json`](workflows/youtube-shorts-automation.json) | n8n, Google Gemini API (`gemini-3.5-flash-lite`), Google Sheets | Active (v1) |

---

## 1. YouTube Shorts AI Script Generator

Generates structured, high-retention 60-second YouTube Shorts scripts from a niche and topic prompt, parses the JSON output into clean fields, and logs every script directly into a Google Sheets content tracker.

### Pipeline Architecture

1. **Manual Trigger (`When clicking 'Test workflow'`)** – Starts an on-demand script generation run[cite: 4].
2. **Set Niche & Topic** – Defines the target `niche` and `topic` variables[cite: 2].
3. **Generate Script (LLM)** – Sends a structured JSON-mode request to Google Gemini's OpenAI-compatible endpoint (`gemini-3.5-flash-lite`) to generate a `title`, `hook`, `body`, `twist`, and `cta`[cite: 2].
4. **Parse Script JSON** – Extracts and cleans the structured JSON fields from the model response[cite: 2, 4].
5. **Append row in sheet (Google Sheets)** – Logs the parsed script into Google Sheets with `status` set to `Draft`[cite: 11, 12].

---

## Quick Setup Guide

1. **Import the Workflow**
   - Download [`workflows/youtube-shorts-automation.json`](workflows/youtube-shorts-automation.json)[cite: 21].
   - In n8n, open a new workflow, click the **`...`** menu in the top bar, and select **Import JSON**[cite: 17].

2. **Configure Google Gemini API**
   - Get a free API key from [Google AI Studio](https://aistudio.google.com/)[cite: 1].
   - Open the **Generate Script (LLM)** node, go to **Headers → Authorization**, and replace `YOUR_GEMINI_API_KEY` with your key (keep `Bearer ` in front)[cite: 25].

3. **Set Up Google Sheets**
   - Create a Google Sheet named **`Youtube Shorts Scripts`** with Row 1 column headers:
     `title` | `hook` | `body` | `twist` | `cta` | `status`[cite: 9]
   - Open the **Append row in sheet** node, connect your Google account via OAuth, and select **`Youtube Shorts Scripts`** → **`Sheet1`**[cite: 11].

4. **Run & Verify**
   - Click **Execute** in n8n[cite: 15]. Your generated script will appear in Row 2 of your spreadsheet marked as `Draft`[cite: 12].

---

## Roadmap

- [x] Structured script generation via Google Gemini API (`gemini-3.5-flash-lite`)[cite: 2]
- [x] Automated script logging and status tracking in Google Sheets[cite: 12]
- [ ] Scheduled trigger with automated daily topic ideation
- [ ] Text-to-speech voiceover generation node
