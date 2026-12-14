# Setup guide (beginner friendly)

This takes about 20 minutes the first time. Everything is free, and none of the services ask for a card.

You already have from the Lead Responder project: n8n running, a Gemini API key, and Google credentials for Gmail and Sheets. If so, skip the steps marked *(already done)*.

---

## Step 1. Run n8n *(already done)*

```bash
docker volume create n8n_data

docker run -it --rm --name n8n -p 5678:5678 \
  -e GENERIC_TIMEZONE="Asia/Karachi" -e TZ="Asia/Karachi" \
  -e N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true \
  -v n8n_data:/home/node/.n8n n8nio/n8n
```

Open http://localhost:5678. This workflow has no web form, so it **does not need a Cloudflare tunnel**. It runs on a schedule from your own computer, which has to be on, with n8n running, on Monday at 10 AM. (Or just click **Execute workflow** whenever you want a report.)

## Step 2. Get 2 new free API keys

**Groq** (runs OpenAI's free open model, GPT-OSS 120B):
1. Go to https://console.groq.com and sign in with Google.
2. Open **API Keys > Create API Key**, name it `n8n`, and copy the key (starts with `gsk_`).

**Tavily** (live web search, 1,000 free searches a month; one weekly run uses 20):
1. Go to https://app.tavily.com and sign in with Google.
2. Copy the API key shown on the home page (starts with `tvly-`).

Keep both keys somewhere private for the next steps.

## Step 3. Create the Google Sheet

1. Create a new Google Sheet called **AI Visibility – Your Brand**.
2. Rename the first tab to exactly **`Visibility Log`** and paste this into cell A1 (it splits into columns if you use **Data > Split text to columns** with a comma):
   ```
   Week,Market,Topic,Question,AI Engine,Brand Mentioned,Position,Competitors Named,Answer Preview
   ```
3. Add a second tab named exactly **`Weekly Score`** with these headers in row 1:
   ```
   Week,Visibility Score,Change,Gemini,GPT-OSS (Groq),Web AI Search,Local Score,Pakistan Score,Overseas Score,Website in Web Results,Answers Checked,Top Competitors,Summary,Top Fix
   ```
4. Copy the sheet's URL from the browser address bar.

(The same headers are in the `sheet-template/` folder as CSV files. You can also import those with **File > Import**.)

## Step 4. Import the workflow

1. In n8n click **Create workflow**, then **⋯ (top right) > Import from File**.
2. Choose `workflow/ai-search-visibility-fixer.json`.

## Step 5. Fill in Brand Settings

Double-click the **Brand Settings** node and change these values:

| Field | What to put |
| --- | --- |
| `brandAliases` | All spellings of the brand, separated by commas. The check ignores spaces and capital letters. |
| `city`, `nearbyCity`, `localMarket` | Set to `Islamabad`, `Rawalpindi` and `Islamabad & Rawalpindi` in this example. Shoppers search for both twin cities, so the local questions cover both and are scored together. Change them to your brand's city. |
| `targetMarkets` | Who the brand sells to. Already set to Pakistan plus Pakistanis in the USA, UK and Europe. |
| `brandName`, `website`, `instagram` | Your brand's name and real links. |
| `brandFacts` | **Important.** Real facts only: collections, the store address (word for word as on Google Maps), phone or WhatsApp, price range, delivery times abroad, how overseas and custom orders work, store hours. The AI writes the FAQ and schema from these facts only and will not make anything up. |
| `reportEmail` | Where the weekly report goes. |
| `sheetUrl` | The Google Sheet URL from Step 3. |

Leave the model names as they are unless you get a "model not found" error (see the table at the end).

To change the questions, open the **Shopper Questions** node and edit the list. There are 20 questions about outfits, events, prices, custom orders, delivery abroad, festive wear, reviews and trends. Each has a `market` (local, `Pakistan` or `Overseas`) and a `topic`, so the report can score each one separately. The last question asks about the brand by name and is marked `scored: false`, so it doesn't count in the score. Around 20 questions stays well inside the free limits.

## Step 6. Connect the credentials

**Gemini**: open **Ask Gemini**, and under **Credential for Google Gemini(PaLM) Api** choose your existing Gemini credential *(already done)*. Do the same in **Answer from Web Results**, **Analyze & Write Fixes** and **Analyze (backup model)**.

**Groq**: open **Ask GPT-OSS (Groq)**. Under **Credential for Header Auth** choose **Create new credential** and fill in:
- Name: `Authorization`
- Value: `Bearer gsk_YOUR-GROQ-KEY` (the word `Bearer`, one space, then the key)

Save it and rename the credential to **Groq** so you can tell it apart.

**Tavily**: open **Search the Web (Tavily)** and create another Header Auth credential:
- Name: `Authorization`
- Value: `Bearer tvly-YOUR-TAVILY-KEY`

Rename it to **Tavily**.

**Google Sheets**: select your Google Sheets credential in **Get Past Scores**, **Log Answers to Sheet** and **Save Weekly Score** *(already done)*.

**Gmail**: select your Gmail credential in **Email the Report** *(already done)*.

## Step 7. Test it

1. **Quick test first:** in **Brand Settings** switch `quickTest` on, then click **Execute workflow** at the bottom. It runs only 3 questions (about 1 minute), so you can check every key without using up free requests.
2. If the email and sheet look right, switch `quickTest` off and run it again. A full run takes about 9 minutes, because the requests are spaced out to stay inside the free limits. Leave the tab open; you can watch each node turn green.
3. Check your inbox for the report, and check both tabs of the sheet.
4. Click any node to see exactly what it received and sent. That is the fastest way to find a problem.

## Step 8. Turn on the weekly schedule

Click **Publish** (or toggle **Active** in older n8n versions). It now runs every Monday at 10 AM Pakistan time. To change the day or time, open **Every Monday 10 AM**.

**Tip for your portfolio:** run it once, wait a week (or improve something and run it again), so the **Weekly Score** tab shows a trend and the email shows "+X points vs last week". Then take your screenshots.

---

## Free limits, explained

| Service | Free limit | One weekly run uses |
| --- | --- | --- |
| Gemini Flash-Lite | about 15 requests a minute, about 500 a day | 40 |
| Gemini Flash (analysis) | about 5 a minute, about 20 a day | 1 |
| Groq GPT-OSS 120B | 30 a minute, 1,000 a day, 8,000 tokens a minute | 20 (one every 15 seconds) |
| Tavily | 1,000 searches a month | 20 |

Google changes the Gemini free limits from time to time. You can see yours in [Google AI Studio](https://aistudio.google.com) under **Usage**. Note that on Gemini's free tier, Google may use the prompts to improve its products, so for a paying client's private data, put a billing account on their own Gemini key.

## Problems and fixes

| Error / symptom | Cause | Fix |
| --- | --- | --- |
| `429` / `RESOURCE_EXHAUSTED` on a Gemini node | Free-tier limit reached | Wait a minute and run again. If it happens every time, remove 2 questions or raise **Batch Interval** in the node's Options to `6000`. |
| `404 model not found` on a Gemini node | Google renamed or retired the model | In AI Studio, check which Flash and Flash-Lite models your key can use, and put their names in `geminiAskModel` and `geminiAnalysisModel`. |
| Groq `model_decommissioned` or `404` | Groq retired the model (it retired Llama 3.3 in August 2026) | Pick a current model at https://console.groq.com/docs/models and put its id in `groqModel`. |
| Some answers say "could not be fetched" in the report | A free-tier limit was hit for a few requests | Nothing to do: they are left out of the score. If it happens every week, raise **Batch Interval** in that node's Options. |
| `401` on Groq or Tavily | The key was pasted without `Bearer ` in front, or with a space at the end | Edit the credential: the value must be `Bearer ` + key. |
| Tavily `432` | The month's 1,000 free searches are used up | Wait for the next month. The run still works with Gemini and GPT-OSS only. |
| An engine shows "not run" in the report | That node failed or is switched off | Open the node to see the error. You can also switch off Groq or Tavily on purpose (right-click > Deactivate) and the run continues without them. |
| `Sheet with name … not found` | The tab names don't match | Rename the tabs to exactly `Visibility Log` and `Weekly Score`. |
| Brand always "No", even when the answer names it | The spelling in the answer isn't in `brandAliases` | Add that spelling to `brandAliases`. |
| Report says "The AI analysis could not be read" | Gemini Flash was busy or hit its daily limit | Run again later. The scores in the report are still correct. |
| Google nodes stop working after about a week | Your Google OAuth app is in Testing mode | Google Cloud > **Google Auth Platform > Audience > Publish app**, then reconnect the Google credentials in n8n. |

---

## How this was tested

- The workflow was imported into **n8n 2.50** (the current release) and run end to end with stand-in versions of the Gemini, Groq and Tavily services. All 20 questions went through, the brand check, scores, report email and both sheet outputs were built, and the API keys were sent in the right place.
- Failure cases were tested too. If one answer fails, the run continues and the report says so. If the analysis model hits its limit, the workflow waits 60 seconds and finishes with the backup model.
- The model names and free limits were checked against Google, Groq and Tavily documentation in December 2026.
- **Your first real run** is the last check: it confirms that your keys work, that Google's model aliases still point to free models, and that the Google Sheets and Gmail steps connect. Use `quickTest` for this.
