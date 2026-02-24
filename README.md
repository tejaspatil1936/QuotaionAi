# QuotationAI

A client-side React app that turns a plain-language project description into a structured, priced quotation using Google's Gemini API.

## Overview

QuotationAI takes a short description of a client's project (for example, "an ecommerce website with admin panel and payment gateway") and sends it to Google's Gemini API with a prompt engineered to return a structured quotation as JSON: a title, a services breakdown with per-item pricing, an estimated duration, a total cost, and notes.

The generated quotation is rendered as an interactive document where the user can apply a discount, switch the display currency, and export the result as a text file or copy a summary to the clipboard. The entire app runs in the browser with no backend server: it is a Vite-built React single-page app that calls the Gemini REST API and a public exchange-rate API directly from client code.

## Features

- AI-generated quotations from a free-text project description, returned as structured JSON (title, services, duration, total cost, notes).
- Discount selector (10%, 20%, 30%, 50%) applied to the generated total.
- Currency display in INR, USD, EUR, or GBP, using live exchange rates with a hardcoded fallback if the rate API is unavailable.
- Export the quotation as a downloadable `.txt` file, or copy a short summary to the clipboard.
- Quick-start sample prompts (e-commerce site, food delivery app, portfolio site, SaaS dashboard) that prefill the input.
- Keyboard shortcut (Ctrl+Enter) to submit the form, plus a live character counter (500 character limit).
- Local usage analytics (quotation count, average project value, most common project type) stored entirely in `localStorage`, viewable from a floating stats panel.

## Tech Stack

**Frontend**
- React 19
- Vite 7
- Tailwind CSS 4 (via `@tailwindcss/vite`)

**AI/ML**
- Google Gemini API (`gemini-pro` model, called through the `generateContent` REST endpoint)

**Other**
- ESLint 9 with `eslint-plugin-react-hooks` and `eslint-plugin-react-refresh`
- exchangerate-api.com (free tier) for live INR/USD/EUR/GBP conversion rates

## Architecture

The app has no backend. All logic lives in the browser:

- `src/hooks/useQuotationAI.js` builds a fixed instruction prompt, sends it to `https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent`, strips any markdown code fences from the response, and parses the result as JSON. Parse failures and network errors are caught and surfaced as user-facing error messages instead of crashing the UI.
- `src/hooks/useCurrencyConverter.js` fetches live rates from `api.exchangerate-api.com` on mount and falls back to hardcoded approximate rates if that call fails.
- `src/utils/analytics.js` is a small class that records each successful generation (project type, cost, session duration) to `localStorage`, capped at the last 50 events, and computes aggregate stats for the stats panel.
- UI state (the current quote, loading/error state, selected discount and currency) is held in React component state; there is no global store or routing.

## Project Structure

```
QuotationAi/
├── index.html
├── package.json
├── vite.config.js          # Vite + React + Tailwind plugin setup
├── eslint.config.js
├── FEATURES.md              # Extended feature notes
├── public/
│   └── vite.svg
└── src/
    ├── main.jsx              # React root / StrictMode entry point
    ├── App.jsx                # Page layout and top-level state wiring
    ├── App.css
    ├── index.css              # Tailwind import + base font
    ├── assets/
    │   └── react.svg
    ├── components/
    │   ├── QuotationForm.jsx     # Requirement input, char counter, Ctrl+Enter submit
    │   ├── QuotationDisplay.jsx  # Renders the quote, discount/currency controls
    │   ├── SampleExamples.jsx    # Quick-start prompt buttons
    │   ├── StatsPanel.jsx        # Floating local usage stats panel
    │   ├── ExportButton.jsx      # Text-file export and clipboard copy
    │   └── LoadingSpinner.jsx    # Loading state while waiting on Gemini
    ├── hooks/
    │   ├── useQuotationAI.js         # Gemini prompt + fetch + response parsing
    │   └── useCurrencyConverter.js   # Live/fallback currency conversion
    └── utils/
        └── analytics.js       # localStorage-based usage tracking
```

## Getting Started

### Prerequisites

- Node.js and npm
- A Google Gemini API key

### Environment variables

| Variable | Required | Description |
|---|---|---|
| `VITE_GEMINI_API_KEY` | Yes | Google Gemini API key, read via `import.meta.env.VITE_GEMINI_API_KEY` and sent as a query parameter to the Gemini `generateContent` endpoint. |

Create a `.env` file in the project root:

```
VITE_GEMINI_API_KEY=your_api_key_here
```

### Run locally

```bash
npm install
npm run dev
```

### Build

```bash
npm run build     # production build to dist/
npm run preview   # preview the production build locally
npm run lint      # run ESLint
```

## Usage

1. Enter a project description in the text area, or click one of the quick-start examples to prefill it.
2. Submit the form (button click or Ctrl+Enter).
3. Review the generated services breakdown, estimated duration, and total cost.
4. Optionally apply a discount and switch the display currency.
5. Export the quotation as a text file or copy a summary to the clipboard.

## Design Decisions

- **Fully client-side architecture.** There is no server component; `useQuotationAI` calls the Gemini API directly from the browser, and `useCurrencyConverter` calls a public exchange-rate API directly. This keeps the app deployable as static files (Vercel, Netlify, or any static host) but means the Gemini API key is present in the client bundle rather than held server-side.
- **Resilient currency conversion.** `useCurrencyConverter` fetches live rates on load but keeps a hardcoded fallback table (`INR`, `USD`, `EUR`, `GBP`) so the UI still functions if the exchange-rate API is down or rate-limited.
- **Defensive AI response handling.** The Gemini prompt asks for raw JSON, but `useQuotationAI` still strips ` ```json ` / ` ``` ` fences before parsing and catches parse errors separately from network errors, showing a distinct message for each failure mode.
- **Privacy-first local analytics.** `utils/analytics.js` never sends data anywhere; it stores the last 50 generation events in `localStorage` and derives stats (total quotations, average cost, most common project type) client-side for the stats panel.

## Future Improvements

- Move the Gemini API call behind a serverless function or lightweight backend so the API key is not exposed in the client bundle.
- `ExportButton.jsx` currently defines its own small currency table (`INR`/`USD`/`EUR`, no `GBP`, static rates) instead of reusing `useCurrencyConverter`; unifying these would keep exported totals consistent with what's shown on screen.
- Add automated tests; none exist in the project currently.

