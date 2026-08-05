# StuCo Attendance Chrome Extension

This extension connects the Schoology gradebook at `learn.sowashco.org` to [attendance.coderhue.dev](https://attendance.coderhue.dev). It lets the attendance administrator link a Schoology gradebook item to an attendance event and import present students as 2 points. Students without a check-in remain unsubmitted.

## Install

1. Open this repository on GitHub.
2. Click **Code**, then **Download ZIP**.
3. Unzip the downloaded file.
4. In Google Chrome, open `chrome://extensions`.
5. Turn on **Developer mode** in the upper-right corner.
6. Click **Load unpacked**.
7. Select the unzipped folder containing `manifest.json`.
8. Return to Schoology and refresh the page.

Keep the unzipped folder after installation. Chrome loads the extension directly from that folder.

## Use it

1. Sign in to the admin area at [attendance.coderhue.dev](https://attendance.coderhue.dev).
2. Open the gradebook at `learn.sowashco.org`.
3. Open a gradebook item's action menu.
4. Click **Import attendance**.
5. If the grade is not linked yet, choose an existing attendance event or create and link a new one.
6. Review the present students and start the import.

After Schoology confirms the import, the gradebook refreshes automatically. Present students receive 2 points; everyone else remains unchanged.

## Update

1. Download and unzip the newest version from GitHub.
2. Replace the old extension folder with the new one.
3. Open `chrome://extensions`.
4. Find **StuCo Attendance Grade Import** and click the reload icon.
5. Refresh any open Schoology tabs.

## Troubleshooting

If **Import attendance** does not appear:

- Confirm the extension is enabled at `chrome://extensions`.
- Reload the extension and refresh Schoology.
- Confirm you are using `https://learn.sowashco.org` and are on the gradebook page.
- Open the gradebook item's action menu again after the page finishes loading.

If attendance cannot be loaded or linked, sign in to [attendance.coderhue.dev](https://attendance.coderhue.dev) in the same Chrome profile and try again.

The extension does not contain a hard-coded Schoology login or session token. It uses your current signed-in Schoology and attendance website sessions.
