# Asset Scanner

A single-page tool for checking scanned EP asset tags against a ServiceNow export and a "need to be updated" list. It runs entirely in the browser: no install, no server, and no data leaves your computer.

<img width="1903" height="907" alt="image" src="https://github.com/user-attachments/assets/d50a7402-9007-4dd7-85df-a77fc854dacb" />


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

## Room log

The **Room log** tab records everything in an asset room. It doesn't need the target list.

1. Load the ServiceNow assets export (required). Any number of columns works; the EP tag column is found by its `asset_tag` / `Asset tag` header, and line breaks inside quoted fields are handled.
2. Type a room or location name, press Enter, and scan EP tags.

Each scanned EP tag is checked against the export's asset tags, and a popup shows every non-empty field ServiceNow has for that asset. Scanning continues while it's open; the next scan replaces it and Esc closes it.

A tag scanned twice in the same room is ignored. A tag logged in more than one room is flagged with "also in". Remove a mistaken entry with ×, switch rooms from the Rooms list, and export one room or all rooms as CSV. Exports include every column from the ServiceNow export.

## Features

- **Still to find:** target service tags not scanned yet; click one to copy it.
- **Scan history:** filter by result and search by tag or CI.
- **Exports:** matched assets, the target list with checkmarks, tags missing from ServiceNow, and the full scan log, all as CSV.
- **Session saving:** scans and loaded files are kept in the browser's local storage, so a refresh loses nothing. **Clear session** resets the scans and keeps the files.

## Data

CSV files are ignored by git, so asset exports never get committed.
