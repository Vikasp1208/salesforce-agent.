# Salesforce Agent

A free, fast Salesforce chat assistant that runs in your browser. Ask about admin,
Flow, Apex, SOQL, LWC, integrations, security and certifications, and answers
stream back as they are written.

**Live site:** `https://vikasp1208.github.io/salesforce-agent/` (after enabling Pages)

## Turn on GitHub Pages (one time)

1. **Settings → Pages → Build and deployment**
2. Source: **Deploy from a branch**. Branch: `main`, folder: `/ (root)`. Save.
3. After about a minute, open the URL above.

## First use

1. Get a free Gemini API key: <https://aistudio.google.com/apikey>
2. Open the site, click **Settings**, paste the key, and save.
3. Ask a question.

The key is stored only in your browser (localStorage) and sent only to the provider
you choose. It is never committed to this repo. Each visitor uses their own key, so hosting
and sharing cost nothing.

**Other free options:** In Settings, choose **OpenAI-compatible** to use Groq
(free key at <https://console.groq.com/keys>) or another OpenAI-compatible endpoint
that allows browser requests.

**Model:** The default is `gemini-flash-latest`, which follows Google's current Flash
model. You can enter any model name in Settings.

**Privacy:** Everything you type goes to the AI provider. Don't paste credentials,
confidential org data or personal records.

## Files

- `index.html`: the whole app (HTML, CSS and JS in one file, with no build step or dependencies)
- `.nojekyll`: tells GitHub Pages to serve the files as they are
