# Kickerino download stats

Cumulative downloads of Kickerino release files and Microsoft Store installs. A [GitHub Actions workflow](https://github.com/VDiPaola/Kickerino-releases/actions/workflows/download-stats.yml) updates this branch daily.

Back to the [main README](https://github.com/VDiPaola/Kickerino-releases).

## Total installs

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/VDiPaola/Kickerino-releases/stats/total-dark.svg">
  <img alt="Line chart of cumulative installs over time, including the Microsoft Store. Total: 3,106." src="https://raw.githubusercontent.com/VDiPaola/Kickerino-releases/stats/total-light.svg">
</picture>

## Installer downloads

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/VDiPaola/Kickerino-releases/stats/installs-dark.svg">
  <img alt="Line chart of cumulative installer downloads over time. Total: 426." src="https://raw.githubusercontent.com/VDiPaola/Kickerino-releases/stats/installs-light.svg">
</picture>

## Microsoft Store

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/VDiPaola/Kickerino-releases/stats/ms-store-dark.svg">
  <img alt="Line chart of cumulative Microsoft Store installs over time. Total: 2,680." src="https://raw.githubusercontent.com/VDiPaola/Kickerino-releases/stats/ms-store-light.svg">
</picture>

2,680 installs as of 2026-11-30, the last day in the uploaded report.

## Updates

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/VDiPaola/Kickerino-releases/stats/updates-dark.svg">
  <img alt="Line chart of cumulative update package downloads over time. Total: 201." src="https://raw.githubusercontent.com/VDiPaola/Kickerino-releases/stats/updates-light.svg">
</picture>

## Current totals

As of 2026-12-17 (latest release: v1.3.4).

| Release file | Downloads |
|---|---|
| Windows Setup | 264 |
| Windows Portable | 102 |
| Linux AppImage | 60 |
| Windows updates | 168 |
| Linux updates | 33 |

## How the data is collected

- Totals include every release, not only the latest one.
- Installs count `Kickerino-win-Setup.exe`, `Kickerino-win-Portable.zip` and `Kickerino.AppImage`.
- Microsoft Store installs come from the Partner Center installs report, uploaded manually as [`Apps-and-Games-Installs.csv`](Apps-and-Games-Installs.csv).
- Each run merges that report into [`ms-store.csv`](ms-store.csv), so days older than the report's date range are kept.
- Total installs include Microsoft Store installs up to the last day in the uploaded report.
- Updates count the `.nupkg` packages downloaded by the auto-updater.
- Update checks (`releases.*.json` and `RELEASES`) are not counted.
- A row is added to [`downloads.csv`](downloads.csv) only when a total changes.
- History before daily tracking started is estimated by counting each release's downloads on its publish date.
