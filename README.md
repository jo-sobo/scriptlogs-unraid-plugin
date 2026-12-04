<p align="center">
  <img src="source/scriptlogs.png" alt="ScriptLogs icon" width="72">
</p>

<h1 align="center">ScriptLogs for Unraid</h1>

<p align="center">
  Status and log output of your User Scripts, directly on the Unraid dashboard.
</p>

<p align="center">
  <img src="scriptlogs_screenshot_running.png" alt="ScriptLogs dashboard tile showing the live log of a script running in the background" width="560">
</p>

## Screenshots

<p>
  <img src="scriptlogs_screenshot_idle.png" align="top" alt="Idle script with the last log of its previous background run and the Run and Full log buttons" width="49%">
  <img src="scriptlogs_screenshot_scroll.png" align="top" alt="Many scripts in a scrollable tab bar, one running in the foreground" width="49%">
</p>
<p>
  <img src="scriptlogs_screenshot_run.png" align="top" alt="Confirmation before a script is started in the background from the dashboard" width="49%">
  <img src="scriptlogs_screenshot_slim.png" align="top" alt="Collapsed tile with one status chip per script and a play control on idle scripts" width="49%">
</p>

The screenshots show the tile with script controls turned on.

## Features

**Dashboard tile**

- One tab per selected User Script, in the order set in the settings.
- Status dot per script: green while it runs in the background or foreground, grey when idle.
- Live log output for scripts running in the background, updated at the refresh interval.
- Optional last log for idle scripts, taken from their last background run.
- A short notice for scripts running in the foreground, whose live output stays in the User Scripts window.
- Collapsed tile with one status chip per script.
- With many scripts the tab bar scrolls, with its own scrollbar and keyboard navigation.
- Follows the Unraid theme (black, white, gray, azure).

**Script controls (optional, off by default)**

- **Run** starts the selected script in the background, the same way as "Run In Background" in User Scripts.
- Every start asks for confirmation first. Run is locked while the script is running.
- **Full log** opens the whole log of the selected script as plain text in a new browser tab.
- In the collapsed tile, idle scripts get a play control.
- Only scripts selected in the settings can be started or opened.

**Log view**

- The last 100 lines (up to 256 KB) of each log, with a marker when older output is cut off.
- Auto-scroll to new output, which can be switched off while reading.
- Five font sizes and optional removal of empty lines.

**Settings**

- Choose the scripts to show and reorder them by drag handle or arrows.
- Unraid's native settings layout with inline help.

## Requirements

- Unraid 6.9 or newer.
- [User Scripts](https://forums.unraid.net/topic/48286-plugin-user-scripts/) by Andrew Zawadzki.

## Installation

ScriptLogs is available through Unraid **Community Applications**.

For manual installation, open **Plugins > Install Plugin**, paste this URL and install:

```text
https://raw.githubusercontent.com/jo-sobo/scriptlogs-unraid-plugin/main/scriptlogs.plg
```

**Development builds** come from the `dev` branch and are meant for testing only:

```text
https://raw.githubusercontent.com/jo-sobo/scriptlogs-unraid-plugin/dev/scriptlogs.plg
```

Installing one URL over the other switches the update channel. Your settings are kept.

## Configuration

Open **Settings > User Utilities > ScriptLogs Settings**.

- **Automatic refresh** and **refresh interval:** how often the tile checks script status and logs (1 to 86400 seconds). With automatic refresh off, the tile loads once when the dashboard opens.
- **Idle script logs:** show the last saved background log of scripts that are not running.
- **Log font size:** text size of the log view.
- **Empty log lines:** remove or keep blank lines in the log output.
- **Script controls:** show the Run and Full log buttons and the play control on collapsed chips. While this is off, ScriptLogs does not start scripts or serve full logs.
- **Script selection:** the User Scripts shown on the dashboard and their tab order.

Click a setting's label for its help text. Click **Apply** to save; the tile picks up the changes on the next refresh.

## How it works

The tile polls a small plugin API at the configured interval. The API reads the runtime state of the User Scripts plugin:

- Foreground runs are detected from the process list via `startScript.sh`.
- Background runs are detected through `/tmp/user.scripts/running/`.
- Logs are read from `/tmp/user.scripts/tmpScripts/<script-name>/log.txt`, from the end of the file.

The selected tab stays selected across refreshes.

With script controls on, Run copies the script to `/tmp/user.scripts/tmpScripts/<script-name>/script` and hands it to User Scripts' `backgroundScript.sh`, as the "Run In Background" button does. Each start is written to the syslog. The requests go through Unraid's CSRF check, and the API refuses starts and full logs while the setting is off.

## Known limitations

- Foreground runs write their live output only to the User Scripts window, so ScriptLogs shows a notice instead. A last log for idle scripts exists only for background runs.
- Only the end of each log is shown (100 lines, 256 KB).
- ScriptLogs starts scripts only in the background, and only with script controls turned on. Foreground runs, stopping and scheduling stay in User Scripts.

## Support

Unraid forum thread: https://forums.unraid.net/topic/192397-plugin-scriptlogs

Source code and issues: https://github.com/jo-sobo/scriptlogs-unraid-plugin/issues

## Acknowledgments

Thanks to Andrew Zawadzki for creating and maintaining the User Scripts plugin.

## License

GPL v3. See [LICENSE](LICENSE).
