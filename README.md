# مكتبة النيل — Nile Bookshop · AI Connect demo

An Arabic-first demo page for a fictional online bookshop, built with
[AI Connect](https://tensorpass.app/docs), TensorPass's open-source SDK.
The search bar and the chat popup answer on each visitor's own AI account
(ChatGPT, Claude, Gemini, OpenRouter…) through AI Wallet — the site pays
nothing per answer and holds no provider key.

Built by Ismael AlShabrawy as a project to show TensorPass alongside his
iOS Engineer application. Arabic is the default view, laid out right to
left; an English view is one tap away (`?lang=en`).

## What is in the page

- `index.html` — the whole demo: catalogue, styling, and the integration.
  No build step, no backend.
- Two AI Connect Web Components from `@tensorpass/aiconnect-elements`,
  loaded with one script tag from npm via jsDelivr:
  - `<aiconnect-search>` — an "ask the bookshop" search bar in the hero.
  - `<aiconnect-chat variant="popup">` — the chat popup.
- Both elements get `locale="ar"` (or `"en"`), an Arabic/English `system`
  prompt, `heading`, `intro`, `placeholder` and `suggestions`.
- The book catalogue travels inside the system prompt, so the model can
  recommend real titles with real prices without any server. A production
  shop would expose its catalogue as MCP tools instead and pass
  `mcp="/api/mcp"` to the same elements.
- A language toggle that flips `dir` between `rtl` and `ltr` and re-renders
  the page and the modules in the other language, using CSS logical
  properties throughout so the layout mirrors correctly.

## Run it locally

Serve the folder over HTTP (the wallet does not attach to `file://` pages):

```bash
cd tensorpass-aiconnect-demo
python3 -m http.server 8000
# open http://localhost:8000
```

To try the chat you need one AI account connected in AI Wallet: the
browser extension on desktop, or the TensorPass app on iPhone/iPad, which
adds the wallet to Safari. Visitors without the wallet are offered the
install step and a sign-in with OpenRouter.

## Publish it (GitHub Pages)

1. Create a public repository, for example `aiconnect-demo`, and push
   `index.html`, `README.md` and `.nojekyll` to it.
2. In the repository settings, enable GitHub Pages from the `main` branch.
3. The demo is then live at `https://<username>.github.io/aiconnect-demo/`.

## Optional: turn on "Sign in with TensorPass"

Visitors without AI Wallet can also sign in with a TensorPass plan if the
page carries a site key:

1. Create a key for your domain at <https://plan.tensorpass.app/sites>
   (or run `npx @tensorpass/aiconnect site-key <your-domain>`).
   The key starts with `tpk_`, is public like a publishable key, and also
   works on `http://localhost` for development.
2. Paste it into the `SITE_KEY` constant at the top of the script in
   `index.html`. The page passes it to the elements script as
   `data-site-key`, which applies it to every module on the page.

## Notes and honest limits

- This is a front-end demo. There is no MCP server and no checkout; the
  catalogue is small and fixed, and it lives in the system prompt.
- Answers depend on the visitor's own account and model, so wording and
  quality vary. The system prompt tells the model to recommend only from
  the list and never invent prices.
- On iPhone the flow runs through Safari with the TensorPass app's
  extension. Worth checking there: the Arabic connect flow, that a
  question typed before connecting survives as a draft, and the
  Chrome-to-Safari handover keeping that draft.
