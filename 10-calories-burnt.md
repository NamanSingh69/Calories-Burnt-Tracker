# Calories Burnt Model — Complete Standalone Agent Prompt

## Project Identity

| Field | Value |
|-------|-------|
| **Project Folder** | `C:\Users\namsi\Desktop\Projects\calories burnt model` |
| **Tech Stack** | Vanilla HTML/CSS/JS frontend + Python backend (Vercel Serverless Functions) + XGBoost ML model |
| **Vercel URL** | https://calories-burnt-tracker.vercel.app/ |
| **GitHub Repo** | `NamanSingh69/Calories-Burnt-Tracker` (create if not exists) |
| **Vercel Env Vars** | `GEMINI_API_KEY` is set |

### Key Files
- `index.html` — Main HTML page ("Calorie Burn & AI Recovery Coach"), contains the biometric input form
- `app.py` — Flask backend with XGBoost prediction + Gemini AI recovery plan generation
- `gemini-client.js` — v2 (28KB, verified: 28,655 bytes) — provides Pro/Fast toggle, rate limit, model cascade
- `calories_burned_xgb_model.pkl` — Pre-trained XGBoost model for calorie prediction
- `scaler.pkl` — Feature scaler for the ML model
- `calories.csv`, `exercise.csv` — Training data
- `api/` — Vercel Serverless Functions
- `vercel.json` — Route configuration
- `requirements.txt` — Python deps (`xgboost`, `scikit-learn`, `flask`, etc.)

---

## Shared Infrastructure Context (CRITICAL)

### Design System — "UX Mandate"
4 states: Loading (skeletons), Success (toasts), Empty (beautiful null), Error (actionable recovery). Never `alert()`.

### Gemini Client (Python/Vanilla JS)
`gemini-client.js` v2 (28KB) is present at 28,655 bytes ✅. It provides Pro/Fast toggle, rate limit counter, model cascade.
- Config: `window.GEMINI_CONFIG = { needsRealTimeData: false }`

### Smart Model Cascade (Updated March 2026)
The model selection should follow this priority — highest version, then highest capability:

**Free Tier Cascade** (for projects using free API):
1. `gemini-2.5-pro` — Best free model, deep reasoning
2. `gemini-2.5-flash` — Fast, cost-effective reasoning
3. `gemini-2.5-flash-lite` — Ultra-fast, lightweight

**Paid Tier Cascade** (if budget allows):
1. `gemini-3.1-pro-preview` — Top Artificial Analysis benchmark performer
2. `gemini-3-flash-preview` — Frontier-class at lower cost
3. `gemini-3.1-flash-lite-preview` — Best speed/cost ratio (381 tok/s)

**Grounding/Search Tasks** (Deep Research, Sentiment on live data): Use `gemini-2.5-pro` or `gemini-2.5-flash` which include free Google Search grounding (5,000 grounded queries/month free).

**Note:** `gemini-2.0-flash` and `gemini-2.0-flash-lite` were **deprecated March 3, 2026** — do NOT use them.

The Pro/Fast toggle should map to:
- **Pro** → First model in cascade (highest capability)
- **Fast** → Second model in cascade (speed-optimized)

### Security: Never hardcode API keys. Use `os.environ.get("GEMINI_API_KEY")` or Vercel Serverless Functions.
### Mobile: 375px–1920px, touch targets ≥ 44px

---

## Current Live State (Verified March 10, 2026)

| Feature | Status | Details |
|---------|--------|---------|
| Site loads | ✅ 200 OK | Calorie prediction form with biometric inputs |
| Login wall | ✅ None | |
| Pro/Fast Toggle | ❌ NOT VISIBLE | Despite gemini-client.js v2 (28KB) being present, toggle is not rendering |
| Rate Limit Counter | ❌ NOT VISIBLE | Same issue |
| Empty State | ❌ MISSING | No friendly initial message in results area |
| Skeleton Loaders | ❌ MISSING | No animated placeholders |
| Toasts | ❌ MISSING | No toast notifications |
| Mobile Responsive | ✅ Yes | Layout stacks at 375px |
| **Rendering Bug** | ❌ `??` visible | Literal `??\"` string rendered in the top-left corner above the card header |
| **Core Functionality** | ❌ BROKEN | "Predict & Plan Recovery" button is non-functional — no action, no UI update |
| **HTML Structure** | ❌ MALFORMED | Meta tags (charset, viewport, title) placed inside `<body>` instead of `<head>` |

---

## Required Changes

### 1. Fix HTML Structure (CRITICAL)
The `index.html` has malformed HTML:
- Move `<meta charset="UTF-8">`, `<meta name="viewport" ...>`, `<title>` from `<body>` to `<head>`
- Fix the `??\"` rendering bug — search for `??` in the source:
  ```bash
  grep -n "??" index.html
  ```
  This is likely a broken nullish coalescing operator (`??`) or template literal in the body. In HTML/vanilla JS, `??` in a template string that's directly in the DOM will render literally. Either:
  - Remove the `??` and use a ternary or `||` instead
  - Or move the logic into a `<script>` block so it's executed, not rendered

### 2. Fix "Predict & Plan Recovery" Button (CRITICAL)
The button does nothing when clicked.

**Debugging steps:**
1. Find the button's click handler: `grep -n "Predict\|predict\|onclick\|addEventListener" index.html`
2. Check if the JS depends on `window.gemini` object — the `gemini-client.js` must load before the main app logic
3. Verify the button calls the Python backend correctly:
   - Collect biometric inputs: Age, Gender, Height, Weight, Duration, Heart Rate, Body Temp
   - POST to `/api/predict` or `/predict` with the form data
   - Backend should: (a) run XGBoost prediction using the `.pkl` model, (b) call Gemini for recovery plan
   - Display results in the output section
4. Ensure `vercel.json` routes map correctly to the Python backend

### 3. Fix gemini-client.js Integration
The file exists at 28,655 bytes but isn't injecting the UI:
- Verify `<script src="gemini-client.js"></script>` is present before `</body>`
- Add `window.GEMINI_CONFIG = { needsRealTimeData: false }` before the script tag
- Check console for errors that prevent the script from initializing
- After fixing, the ⚡ PRO / 🚀 FAST toggle and rate limit badge should auto-inject

### 4. Update Model Names in Backend
Check `app.py` for outdated model references:
- Replace any `gemini-2.0-flash` → `gemini-2.5-flash` (2.0 deprecated March 3, 2026)
- Replace any `gemini-2.0-flash-lite` → `gemini-2.5-flash-lite`
- Replace any `gemini-1.5-*` references → `gemini-2.5-*`
- Implement cascade: try `gemini-2.5-pro` first, fallback to `gemini-2.5-flash`, then `gemini-2.5-flash-lite`

### 5. Add Empty State
Show a friendly initial message in the results area:
```html
<div id="empty-state" class="empty-state">
  <svg><!-- friendly icon --></svg>
  <h3>Enter Your Biometric Data</h3>
  <p>Fill in the form above to get a calorie burn prediction and personalized AI recovery plan.</p>
</div>
```
Hide it when results are displayed.

### 6. Add Skeleton Loaders
While the API processes (XGBoost prediction + Gemini recovery plan):
- Show animated skeleton placeholders in the results area
- Skeletons should mimic: calorie count, recovery plan sections

### 7. Add Toast Notifications
- Success: "Prediction complete! Calories: X kcal burned"
- Error: "Prediction failed. Please check your inputs and try again."
- CSS-animated, auto-dismiss 4s

### 8. Mobile Responsiveness
- Biometric form inputs must be full-width on mobile
- Number inputs should trigger numeric keyboard on mobile (`inputmode="numeric"`)
- Results area scrolls properly

### 9. GitHub & Deployment
- Create repo `Calories-Burnt-Tracker` under `NamanSingh69`
- Ensure `.gitignore` covers `.env*`, `node_modules/`, `.vercel/`, `__pycache__/`, `.pkl` files if they're large (or include them if needed for prediction)
- Push and redeploy: `npx vercel --prod --yes`
- Verify at https://calories-burnt-tracker.vercel.app/

---

## Verification Checklist
1. ✅ No `??\"` rendering bug on the page
2. ✅ HTML structure valid (meta tags in `<head>`, not `<body>`)
3. ✅ Pro/Fast toggle visible (floating button)
4. ✅ Rate limit counter visible
5. ✅ Enter biometric data → click "Predict & Plan Recovery" → skeleton loader appears
6. ✅ Prediction completes → calorie count + recovery plan display → success toast
7. ✅ Empty state visible before any prediction
8. ✅ Resize to 375px → fully usable, numeric inputs trigger number keyboard
9. ✅ DevTools console → zero errors
10. ✅ No deprecated model names (no `gemini-2.0-*` or `gemini-1.5-*`)
