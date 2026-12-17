# Open Reminders List & Tasks

An [Alfred](https://www.alfredapp.com/) workflow to search and open any Apple Reminders list—including lists nested inside folder groups—or task directly in **Reminders.app**.

![Alfred searching Reminders lists](images/screenshot-alfred.png)

## Usage

### Open a List (`rlist`)
Type `rlist` in Alfred to filter all standard Reminders lists (including lists nested inside folder groups) by list name or account.

* `↩`: Open the selected list directly in **Reminders.app**.

### Search Tasks (`rtask`)
Type `rtask` in Alfred to search incomplete and completed tasks across all lists by title, notes, list name, or status (`completed` / `incomplete`). Incomplete tasks appear first, followed by completed tasks marked with `✓`.

* `↩`: Open the selected task directly in **Reminders.app**.
* `⌘↩`: Open the task's parent list in **Reminders.app**.

![Selected list or task opened in Reminders.app](images/screenshot-reminders.png)

## Configuration

Open **Configure Workflow** in Alfred Preferences to customize the trigger keywords:

* **Open List Keyword** (defaults to `rlist`)
* **Search Tasks Keyword** (defaults to `rtask`)

## Requirements

* macOS with Apple Reminders
* [Alfred](https://www.alfredapp.com/) with the [Powerpack](https://www.alfredapp.com/powerpack/)
* Reminders permission granted to Alfred (`System Settings > Privacy & Security > Reminders`)

## Installation

1. Download the latest `Open Reminders List.alfredworkflow` file from the [Releases](https://github.com/ronmolenda/Alfred-apple-reminders-inapp/releases) page (or repository root).
2. Double-click the downloaded file to import it into Alfred.
3. On first run, allow Alfred access to your Reminders when prompted by macOS.

## Notes

* New, renamed, or deleted standard lists and tasks appear automatically via macOS `EventKit` without requiring any updates to the workflow.
* Custom Smart Lists and built-in views (*Today*, *Scheduled*, *Flagged*) are not exposed by `EventKit`.

## Credits

* Created by [ronmolenda](https://github.com/ronmolenda)
* Workflow scripts, packaging, and documentation generated with assistance from Google's AI assistant (Gemini)
