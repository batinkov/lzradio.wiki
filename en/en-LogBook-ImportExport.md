# LogBook Import & Export

Backup and restore your logbook data using JSON export and import.

## Exporting Your Logbook

Export creates a JSON file containing all your contacts and metadata.

**To export your logbook:**
1. Navigate to `LogBook`
2. Click the `⋮` menu button (top-right)
3. Select `📤 Export Data`
4. Save the JSON file to your computer

**Export filename format:** `lzradio-logbook-[CALLSIGN]-YYYY-MM-DD.json`

**What gets exported:**
- All contacts with complete data
- Your station callsign (if set)
- Export date and timestamp
- Schema version and contact count

After exporting, a success notification shows:
- Number of contacts exported
- Contact dates (earliest to latest)
- File size in KB

### When to Export

Export your logbook regularly:
- **Before major changes** - Creating backup before bulk edits
- **Regular backups** - Export weekly or monthly
- **Device changes** - Moving to a new computer or browser
- **Browser updates** - Before clearing browser data

## Importing Contacts

Import adds contacts from a previously exported JSON file.

**To import contacts:**
1. Navigate to `LogBook`
2. Click the `⋮` menu button (top-right)
3. Select `📥 Import Data`
4. Select a JSON export file
5. Review the import preview
6. Click `📥 Import X Contact(s)` to confirm

### Import Preview

Before importing, a preview modal displays:

**File information:**
- Filename
- Station callsign (from export)
- Export date

**Import summary:**
- Existing contacts in your logbook
- Total contacts in import file
- New contacts to be imported (highlighted in green)
- Duplicate contacts to be skipped (highlighted in orange)

### Duplicate Detection

Duplicates are automatically detected and skipped to prevent data duplication.

**A contact is considered duplicate if it has the same:**
- Base callsign (without prefix/suffix)
- Date
- Time

This allows you to log the same station multiple times on the same date at different times.

**If duplicates are found:**
- Up to 5 duplicates are listed with callsign, date, and time
- If more than 5, shows "and X more..."
- Duplicates are automatically skipped during import
- Only new contacts are added

### Import Results

After importing, a success notification shows:
- Number of contacts imported
- If your callsign was auto-set from the import file

**Automatic callsign setting:**
If you have no station callsign configured and the import file contains one, LZ Radio will automatically set it for you.

## File Format

LZ Radio uses JSON format with metadata and contacts array.

**File structure:**
```json
{
  "metadata": {
    "appName": "LZ Radio",
    "appVersion": "1.0.0",
    "exportDate": "2025-01-21T14:30:00.000Z",
    "contactCount": 150,
    "schemaVersion": 1,
    "stationCallsign": "LZ1ABC"
  },
  "contacts": [
    {
      "id": 1,
      "baseCallsign": "W1ABC",
      "prefix": null,
      "suffix": null,
      "date": "2025-01-20",
      "time": "14:30:00",
      "frequency": 14.250,
      "mode": "SSB",
      "power": 37,
      "rstSent": "59",
      "rstReceived": "57",
      "qslSent": false,
      "qslReceived": false,
      "remarks": "Nice chat"
    }
  ]
}
```

**Note:** Only contacts from LZ Radio exports are currently supported. ADIF import is planned for a future release.

## Troubleshooting

### Import fails with "Invalid JSON file"

The file is not valid JSON. Make sure you selected a file exported from LZ Radio.

### Import fails with validation error

The file structure doesn't match the expected format. Only import files exported from LZ Radio.

### All contacts shown as duplicates

You're importing contacts that already exist in your logbook. This is safe - no duplicates will be created.

### Callsign changed after import

If you had no callsign set and the import file contains one, LZ Radio automatically sets it. You can change it in LogBook Settings.

## Tips

- Export your logbook regularly as backup
- Keep export files in a safe location (cloud storage, external drive)
- Duplicates are automatically skipped during import
- Importing never deletes existing contacts

---
📝 Updated: 2026-10-31
