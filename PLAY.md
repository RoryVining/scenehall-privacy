# Play Console — Scenehall ads

Copy these into Play Console. They match the privacy policy and the AdMob IDs on Cyclops `main` (`f3f53e45`).

## Store listing

- Privacy policy URL: https://roryvining.github.io/scenehall-privacy/
- Developer website: https://roryvining.github.io/
- Contains ads: **Yes**

## Advertising ID

Declaration: **Yes, the app uses the advertising ID.**

Used for: advertising or marketing (Google AdMob). Not used for analytics by the developer, not used for fraud prevention by the developer.

The app does not call the Advertising ID API itself. Google Mobile Ads SDK does.

## Data safety

Collected by the developer: **No**.

Shared with third parties: **Yes** — Google AdMob, for advertising.

| Data type | Collected | Shared | Purpose | Optional |
|---|---|---|---|---|
| Device or other IDs (Advertising ID) | Yes (by Google) | Yes, with Google | Advertising | No |
| Approximate location (from IP) | Yes (by Google) | Yes, with Google | Advertising | No |
| App interactions (ad views and taps) | Yes (by Google) | Yes, with Google | Advertising | No |
| Crash / diagnostics | Yes (by Google) | Yes, with Google | Advertising, analytics | No |

- Encrypted in transit: Yes
- Users can request deletion: not applicable for developer-held data (none is held). On-device files are deleted by clearing app data or uninstalling.
- Data is not sold.

## app-ads.txt

Live at https://roryvining.github.io/app-ads.txt

```
google.com, pub-1392673108298041, DIRECT, f08c47fec0942fa0
```

In AdMob, set the developer website to `https://roryvining.github.io` so the crawler finds that file at the domain root. A file inside `scenehall-privacy/` does not count.

## AdMob IDs (public)

- App: `ca-app-pub-1392673108298041~2715183190`
- Banner: `ca-app-pub-1392673108298041/9720283085`
- Interstitial: `ca-app-pub-1392673108298041/4953886610`

Debug builds keep Google's test banner and test interstitial.
