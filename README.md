# Rewarded Interactive Ad Tag

MRAID-compatible playable ad for AdMob/Google Ad Manager rewarded ad slots.

## Live URL

```
https://creativehubiion.github.io/rewarded-interactive-ad-tag/
```

## Third-Party Tag for Google Ad Manager

```html
<script src="mraid.js"></script>
<iframe src="https://creativehubiion.github.io/rewarded-interactive-ad-tag/"
  style="position:fixed;top:0;left:0;width:100%;height:100%;border:none;"
  allowfullscreen allow="autoplay"></iframe>
```

## Setup in Google Ad Manager

1. **Create Line Item:**
   - Ad type: **Display ad** (not video)
   - Sizes: `320x480`, `480x320` (interstitial sizes)

2. **Add Creative:**
   - Type: **Third-party**
   - Paste the third-party tag above

3. **Targeting:**
   - Inventory format: **Rewarded**

## Structure

```
rewarded-interactive-ad-tag/
├── index.html              # Main ad entry point
├── creatives/
│   └── current/
│       └── index.html      # Current creative (swap this for new playables)
└── README.md
```

## How to Update Creative

Edit the iframe `src` in `index.html` or `creatives/current/index.html` to point to your playable:

```javascript
var CONFIG = {
  clickUrl: 'https://your-landing-page.com/',
  ctaDelay: 3000,  // CTA appears after 3 seconds
  trackingBase: 'https://your-tracking-url.com?event_name='
};
```

## Features

- MRAID 2.0/3.0 compatible
- Fallback for non-MRAID environments
- CTA button with configurable delay
- Click tracking via `mraid.open()`
- Event tracking support
- Listens for postMessage from embedded playable

## Supported Platforms

- Google AdMob
- Google Ad Manager
- Any MRAID-compatible SDK
