# LogBook Guide ⚠️ Beta

The LogBook feature helps you track your amateur radio contacts (QSOs).

**Note:** LogBook is in beta. Export your data regularly and report any problems on [GitHub Issues](https://github.com/batinkov/lzradio/issues).

## Overview

LogBook is a digital contact log that stores all your QSO data locally in your browser. All data is stored using IndexedDB and never leaves your device. You can export your contacts as backup and import them on another device.

## Setting Your Station Callsign

Configure your station callsign to personalize your logbook.

**To set your callsign:**
1. Navigate to `LogBook`
2. Click your callsign in the header (shows "(not set)" if not configured)
3. Enter your callsign in the `Station Callsign` field
4. Click `Save`

Your callsign appears in the logbook header and is included in export files.

## Adding a Contact

**To add a new contact:**
1. Navigate to `LogBook`
2. Click the `+ Add Contact` button
3. Fill in the required fields (marked with *)
4. Optionally fill in additional fields (Power, RST reports, QSL status, Remarks)
5. Click `Save Contact`

**Required fields:** Callsign, Date, Time (UTC), Frequency (MHz), Mode

## Understanding Callsigns

LZ Radio supports callsigns with prefix and suffix.

**Callsign format:** `[prefix/]base[/suffix]`

**Examples:**
- `W1ABC` - Base callsign only
- `HB/W1ABC` - With prefix (portable in Switzerland)
- `W1ABC/P` - With suffix (portable operation)
- `HB/W1ABC/P` - With both prefix and suffix

The app automatically parses and stores these components separately.

## Viewing Contacts

Your contact list displays all logged QSOs in a table.

**Table columns:**
- Callsign (with prefix/suffix if present)
- Date
- Time (UTC)
- Frequency (MHz)
- Mode
- Remarks (truncated if long)
- Actions (dropdown menu)

The header shows your station callsign and total contact count.

## Searching Contacts

Use the search feature to quickly find contacts.

**To search:**
1. Type in the search field (searches callsign and remarks)
2. Results appear automatically as you type
3. Use `Esc` or click `×` to clear search

**Search features:**
- **Fuzzy matching** - Finds partial matches (e.g., "w1" finds "W1ABC")
- **Real-time filtering** - Updates as you type
- Shows result count: "Showing X of Y contacts"

**Keyboard shortcut:** Press `Ctrl+F` (Windows/Linux) or `Cmd+F` (Mac) to focus the search field.

## Editing a Contact

**To edit a contact:**
1. Locate the contact in the table
2. Click the `⋮` menu button in the Actions column
3. Select `✏️ Edit`
4. Modify the fields
5. Click `Save Contact`

## Deleting a Contact

**To delete a contact:**
1. Locate the contact in the table
2. Click the `⋮` menu button in the Actions column
3. Select `🗑️ Delete`
4. Confirm deletion in the modal

**Warning:** Deletion is permanent and cannot be undone. Export your logbook regularly as backup.

## LogBook Settings

Access settings from the top-right menu.

**To open settings:**
1. Click the `⋮` menu button (top-right)
2. Select `⚙️ LogBook Settings`

**Available settings:**
- **Station Callsign** - Your amateur radio callsign

## Export and Import

See the [Import & Export guide](en-LogBook-ImportExport) for detailed information about backing up and restoring your logbook.

## Available Modes

The mode dropdown includes common amateur radio modes:
- **SSB** - Single Sideband
- **CW** - Continuous Wave (Morse code)
- **FM** - Frequency Modulation
- **AM** - Amplitude Modulation
- **FT8** - Digital mode (8-FSK)
- **FT4** - Digital mode (4-FSK)
- **RTTY** - Radio Teletype
- **PSK31** - Phase Shift Keying

## Tips

**Data safety:**
- Export your logbook regularly
- Keep exported files in a safe location
- Data is stored locally - clearing browser data will delete your logbook

---
📝 Updated: 2025-01-21
