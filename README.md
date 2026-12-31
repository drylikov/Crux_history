# CrUX Historical Data

<p>
  <a href="https://github.com/drylikov/Crux_history/actions/workflows/ci.yml">
    <img src="https://github.com/drylikov/Crux_history/actions/workflows/ci.yml/badge.svg?branch=drylikov" alt="CI" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" />
  </a>
  <a href="https://nextjs.org/">
    <img src="https://img.shields.io/badge/Next.js-14.1-000000.svg?logo=next.js&logoColor=white" alt="Next.js: 14.1" />
  </a>
  <a href="https://www.typescriptlang.org/">
    <img src="https://img.shields.io/badge/TypeScript-5-3178C6.svg?logo=typescript&logoColor=white" alt="TypeScript: 5" />
  </a>
  <a href="https://www.chartjs.org/">
    <img src="https://img.shields.io/badge/Chart.js-4.4-FF6384.svg?logo=chartdotjs&logoColor=white" alt="Chart.js: 4.4" />
  </a>
</p>

The CrUX historical data dashboard is intended to surface trends in Core Web Vitals over time.

## What is this?

This project is a small collection of charts that shows CrUX (Chrome User Experience Report) historical data. The API provides a number of metrics, all of which are displayed in the dashboard:

- **CLS** (Cumulative Layout Shift)
- **TTFB** (Time to First Byte)
- **FCP** (First Contentful Paint)
- **LCP** (Largest Contentful Paint)
- **FID** (First Input Delay)
- **INP** (Interaction to Next Paint)

For more info on what CrUX data entails and how it is gathered, see [Chrome UX Report documentation](https://developer.chrome.com/docs/crux).

## How to interpret the charts

Each chart is a histogram spanning the past 25 weeks. Each "week" on the chart is actually the last date of a 28-day rolling window. The bins into which the histogram is divided (red = bad, yellow = okay, green = good) are defined by Google and returned in the API response.

The unit of measurement for all charts is milliseconds, except for CLS, which uses a scoring system.

As of March 28, 2024, the TTFB metric is still considered experimental.

> **Important:** The Y-axis on the graph is logarithmically scaled to amplify changes in "bad" and "okay" user groups. Since these charts are meant to show change over time rather than raw magnitudes, do not assume that a big red bar necessarily means a high percentage of users with a bad experience.

## Getting Started

1. Install dependencies:

```bash
npm install
```

2. Create a `.env.local` file in the project root with your Chrome UX Report API key:

```env
GOOGLE_API_KEY=your_api_key_here
```

3. Run the development server:

```bash
npm run dev
```

4. Build for production:

```bash
npm run build
npm start
```

## Rate limits

The CrUX History API has a rate limit of 150 requests/minute. See [this page](https://developer.chrome.com/docs/crux/history-api#crux_api_key) for instructions on creating a free API key. Once you have it, set the `GOOGLE_API_KEY` environment variable for your project.

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
