# TomanLens · تومان‌لنز

A bilingual, privacy-first Iranian capital-value calculator. Enter an amount in toman and see its equivalent in 19 foreign currencies, precious metals, coins and crypto assets. A historical calculator uses the selected day's closing price and the latest available quote. No backend, account, API key or build step.

## Run locally

```sh
python -m http.server 8000
```

Open http://localhost:8000. (Do not open `index.html` directly via `file://`, as ES modules need HTTP.)

## Publish to GitHub Pages

1. Create a new **public** repository named `TomanLens`.
2. Upload the contents of this folder to the repository root (not the enclosing folder).
3. In **Settings → Pages**, select **Deploy from a branch**, branch `main`, folder `/ (root)`, and Save.
4. Check the Pages deployment in Actions and open the URL displayed under Settings → Pages.

No npm or additional secrets required. All paths are relative, so any repository name works.

## Data & accuracy

- Source: [Iran Market Data](https://iran-market.github.io/) / [data documentation](https://github.com/iran-market/iran-market.github.io). The current feed is `data/latest-toman.json`; history is `data/history/{symbol}.json`, accessed through raw.githubusercontent.com. Source providers include TGJU, Nobitex, Alanchand and Wallex; attribution appears on each card.
- Free-market FX and local IRT quotes only; data with unexpected units is rejected. The app does not use official FX or multiply USD quotes by an assumed rate.
- Toman = 10 Iranian rials. Amounts are capped at 15 digits for safe numeric input. Coins show fractional theoretical equivalents, not executable trades.
- Refresh every five minutes while visible; upstream publishes approximately every 30 minutes. Quote age and feed publication time are distinct. Quotes older than 36 hours or flagged stale are marked; a feed older than two hours is flagged. These thresholds indicate age, not market operating hours.
- If a request fails, previously received quotes may be shown with a visible cached-data warning. On first-run failure, no invented price is shown. Historical data must match the exact date in Tehran; missing data is explicitly reported. Date selection uses Gregorian dates. The chart samples daily closing prices, with equally spaced points for available observations. Historical returns exclude fees, spreads and inflation.
- The user amount never leaves the browser; language, theme and last valid market data are stored locally. Requests to upstream providers expose standard network metadata, not capital input.
- This project is informational, not investment advice or an execution venue. Data providers' terms and availability apply; the MIT license covers original application code only, not market data. Check provider terms before large-scale use.

## Tests

```sh
node --test tests/market.test.mjs
```

## فارسی

تومان‌لنز ابزار رایگان محاسبه معادل سرمایه به تومان در ۱۹ دارایی، با رابط فارسی و انگلیسی، حالت روشن و تاریک و ماشین زمان سرمایه است. برای انتشار کافی است فایل‌های پوشه را در ریشه یک مخزن عمومی قرار دهید و GitHub Pages را از شاخه main و پوشه root فعال کنید. قیمت‌ها از بازار آزاد ایران و منابع رمزارز دریافت می‌شوند؛ قیمت قطعی خرید و فروش نیستند. در صورت نبود داده، برنامه عدد فرضی نشان نمی‌دهد. مبلغ سرمایه به سرور ارسال نمی‌شود.
