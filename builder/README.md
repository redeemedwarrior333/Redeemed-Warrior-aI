# Redeemed Warrior Builder (standalone app)

A separate, self-contained app for the Redeemed Warrior platform: visitors describe an app idea in plain English and get a complete, beginner-friendly app blueprint from Redeemed Warrior AI.

This app is intentionally **standalone**. It is a single static page (`index.html`) with no build step and no server of its own. It talks to your existing **Redeemed Warrior AI API** (`Redeemed-Warrior-aI` repo), so the AI brain, member accounts, and Store redemption all stay in one place.

## What it does

| Feature | How |
|---|---|
| Idea → blueprint | Calls `POST /api/apps/plan` on your AI API |
| Refine with AI | Calls `POST /api/chat` with conversation memory |
| My projects | Saved in the visitor's browser (localStorage), nothing stored server-side |
| Download blueprint | Exports a Markdown file |
| Settings | Visitor sets your API address (and optional API key) in the app; stored only in their browser |

## Deploy it as its own app (free, from your phone or computer)

The easiest way is **GitHub Pages**:

1. Go to your repo on GitHub: **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`. *(GitHub Pages serves the whole repo, so if you prefer a clean root, copy `builder/index.html` into a dedicated repo first — see "Moving it to its own repo" below.)*
3. Wait a minute. Your Builder is live at `https://redeemedwarrior333.github.io/Redeemed-Warrior-aI/builder/`.

Then set the API address once:

- The app ships with a default API URL. Open `builder/index.html`, find `DEFAULT_URL`, and replace it with your real Render address (for example `https://redeemed-warrior-ai-api.onrender.com`). Commit. Done.
- If your API requires `API_KEY`, visitors can paste a key in **Settings** inside the app, or you can keep public chat on (`PUBLIC_CHAT_ENABLED=true`) so no key is needed.

### Moving it to its own repo (optional, for a cleaner address)

1. On GitHub, click **New repository** → name it `Redeemed-Warrior-Builder` → Public → Create.
2. Upload `builder/index.html` as `index.html` in the new repo.
3. In the new repo: **Settings → Pages → Deploy from a branch → main / root**.
4. Your Builder now has its own address: `https://redeemedwarrior333.github.io/Redeemed-Warrior-Builder/`.

## Offer it on redeemedwarrior.store

1. **Link to it** — add a "Build your app with AI" button in your Store that opens the Builder's URL.
2. **Embed it** — paste this into any Store page (embed / custom HTML block):

   ```html
   <iframe src="https://YOUR-BUILDER-URL"
           style="width:100%;height:760px;border:0;border-radius:12px"
           title="Redeemed Warrior Builder"></iframe>
   ```

3. Because the Builder is one static page, it also works inside a popup or a new tab from your product delivery emails.

## Files

- `index.html` — the entire app (HTML + CSS + JS, no dependencies).

## Cost

Free. GitHub Pages hosting is free, and AI usage runs through your existing Redeemed Warrior AI API on Render's free plan (subject to your AI provider's free-tier quota).
