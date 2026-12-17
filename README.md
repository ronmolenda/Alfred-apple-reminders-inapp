# Open Reminders List

An [Alfred](https://www.alfredapp.com/) workflow to search and open any Apple Reminders list—including lists nested inside folder groups—directly in **Reminders.app**.

## Usage

Type `rlist` in Alfred to filter your Reminders lists by list name or account.

* `↩`: Open the selected list directly in **Reminders.app**.

## Configuration

Open **Configure Workflow** in Alfred Preferences to customize the trigger keyword (defaults to `rlist`).

## Requirements

* macOS with Apple Reminders
* [Alfred](https://www.alfredapp.com/) with the [Powerpack](https://www.alfredapp.com/powerpack/)
* Reminders permission granted to Alfred (`System Settings > Privacy & Security > Reminders`)

## Installation

1. Download the latest `Open Reminders List.alfredworkflow` file from the [Releases](https://github.com/ronmolenda/Alfred-apple-reminders-inapp/releases) page (or repository root).
2. Double-click the downloaded file to import it into Alfred.
3. On first run, allow Alfred access to your Reminders when prompted by macOS.

## Notes

* New, renamed, or deleted standard lists appear automatically via macOS `EventKit` without requiring any updates to the workflow.
* Custom Smart Lists and built-in views (*Today*, *Scheduled*, *Flagged*) are not exposed by `EventKit`.

## Credits

* Created by [ronmolenda](https://github.com/ronmolenda)
* Workflow scripts, packaging, and documentation generated with assistance from Google's AI assistant (Gemini)
