# CartUp Analytics — Price Tracker & Intelligence Dashboard

Real-time price tracker, catalog analyzer, and historical price intelligence dashboard for CartUp Bangladesh.

---

<!-- launch -->
## 🎬 Launch film

<p align="center">
  <a href="https://ranehal.github.io/CARTup-analytics/launch.mp4"><img src=".github/media/launch.gif" width="100%" alt="CARTup Tracker launch film, silent preview. Select it to open the full film with sound."></a>
</p>

<p align="center">
  <b><a href="https://ranehal.github.io/CARTup-analytics/">Open the live dashboard</a></b> ·
  <a href="https://ranehal.github.io/CARTup-analytics/launch.mp4">Watch the full film with sound</a> (1080p, 20 s) ·
  <a href=".github/media/SPEC.md">Read the film spec</a>
</p>

The film is one conveyor belt. A parcel label collects 15 price stickers; its bar code turns out to be the price chart.

## 🌐 The dashboard

<table>
  <tr>
    <td width="76%"><a href="https://ranehal.github.io/CARTup-analytics/"><img src=".github/media/launch-desktop.jpg" alt="CARTup Tracker on a desktop screen"></a></td>
    <td width="24%"><a href="https://ranehal.github.io/CARTup-analytics/"><img src=".github/media/launch-phone.jpg" alt="CARTup Tracker on a phone"></a></td>
  </tr>
</table>

Kraft-paper parcel labels. A price chart carries the last price forward, so quiet products no longer show an empty chart. It adapts to desktop, tablet and phone.

In the data behind the film (2 August 2026 to 28 December 2026): **5,916** products, **3,496** with a price that moved, **1,992** at a real low. A price counts as a low only if it has been at least 3% and ৳1 higher before.

---

## 🛠️ Features & Architecture

- **Automated Price Tracking**: Scrapes live catalog prices and logs historical deltas.
- **Fast Interactive UI**: Clean, responsive frontend with search, filters, and movers panels.
- **Automated GitHub Pipeline**: Continuous scraping and daily snapshot deployments via GitHub Actions & Kaggle orchestrator.

## ⚡ Local Run Instructions

```bash
# Run the scraper entry point
python scraper.py

# Serve dashboard locally
python -m http.server 8000
```
