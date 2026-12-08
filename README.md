# Asset Scanner

A single-page tool for checking scanned EP asset tags against a ServiceNow export and a "need to be updated" list. It runs entirely in the browser: no install, no server, and no data leaves your computer.

## Use it

1. Put `AssetScan.html`, `ding.mp3` and `donk.mp3` in the same folder.
2. Open `AssetScan.html` in Chrome or Edge.
3. Load the two CSVs (click or drag them onto the boxes):
   - **ServiceNow export** (`alm_asset.csv`): columns `asset_tag`, `ci`.
   - **Target check list** (`Need to be updated(Sheet1).csv`): service tag in the first column, an optional flag in the second.
4. Scan EP barcodes into the scan box.

| Result | Sound | Meaning |
| --- | --- | --- |
| Green | ding | In ServiceNow, and the CI contains a service tag on the target list |
| Amber | none | In ServiceNow, not on the target list |
| Red | donk | Not in the ServiceNow export; a popup asks for the asset tag |

The matched CI is copied to the clipboard on every successful scan.

## Features

- **Still to find:** target service tags not scanned yet; click one to copy it.
- **Scan history:** filter by result and search by tag or CI.
- **Exports:** matched assets, the target list with checkmarks, tags missing from ServiceNow, and the full scan log, all as CSV.
- **Session saving:** scans and loaded files are kept in the browser's local storage, so a refresh loses nothing. **Clear session** resets the scans and keeps the files.

## Data

CSV files are ignored by git, so asset exports never get committed.
