# LZ Radio Wiki Documentation Guidelines

This file contains instructions for AI assistants working on the LZ Radio user documentation.

## Core Principles

**Be Critical, Not Compliant**: The user values honest technical feedback over agreement. Challenge proposals when you see potential issues, suggest alternatives when there are better approaches, and point out trade-offs. Don't hesitate to disagree or recommend a different direction if it leads to a better solution. The goal is rigorous thinking and optimal outcomes, not validation.

**Repository Reference**: Always use the public repository URL `https://github.com/batinkov/lzradio` when adding links to the GitHub repository or issues. Do not use the auxiliary repository `https://github.com/atbtc3/lizzie`.


### 1. Writing Style
- **Be concise rather than verbose**
- Use clear, direct language
- Avoid unnecessary explanations
- Get to the point quickly

### 2. Language Management
- **All files must have language prefix**: `en-` or `bg-`
- Files are organized in language subdirectories: `en/` and `bg/`
- Example: `en/en-Home.md`, `bg/bg-Home.md`
- **Always maintain both language versions**
- When updating EN version, update BG version immediately
- Never leave one language outdated

### 3. Consistency Rule
- Both language versions must have identical structure
- Same sections, same headings, same examples
- Only the language differs

## Target Audience

### Who are the users?
- Amateur radio operators (technical background)
- Both native English and Bulgarian speakers
- Age range: teens to seniors
- Experience: beginners to advanced operators

### What to assume?
- Users know ham radio terminology (QSO, RST, QSL, etc.)
- Users understand basic radio operation
- Assume users are not software developers
- **Do not explain:** What amateur radio is, basic radio concepts
- **Do explain:** Software features, UI navigation, data formats

## Content Structure

### Page Organization
Each documentation page should follow this pattern:
1. **Overview** - What this feature does (1-2 paragraphs)
2. **Step-by-step guide** - How to use it (numbered steps)
3. **Reference** - Detailed field/option explanations

### Headings Hierarchy
```markdown
# Page Title (H1 - only once per page)
## Main Sections (H2)
### Sub-sections (H3)
#### Detail level (H4 - use sparingly)
```

## Formatting Conventions

### UI Elements
Use `code formatting` for clickable elements:
- "Click the `LogBook` menu"
- "Enter your callsign in the `Station Callsign` field"
- "Press the `Export` button"

### Emphasis
- **Bold** for important notes, warnings, or key actions
- *Italic* for emphasis within sentences (use sparingly)

### Examples
```markdown
**To add a contact:**
1. Click the `Add Contact` button
2. Enter the **required fields** (callsign, date, time)
3. Click `Save`

**Note:** All data is stored locally in your browser.
```

## Special Markers

### Status Indicators
Use these when documenting features:
- `⚠️ Beta` - Feature is in beta/testing
- `🚧 Planned` - Feature planned but not implemented
- `📝 Updated: 2025-01-21` - Page last updated date

### Examples
```markdown
## ADIF Export ⚠️ Beta

This feature is currently in testing.

---
📝 Updated: 2025-01-21
```

## Links

### Internal Links (Wiki Pages)
Use the page name with language prefix (no path, no extension):
```markdown
English page: See [LogBook Guide](en-LogBook-Guide)
Bulgarian page: See [Ръководство за дневник](bg-LogBook-Guide)
Cross-language: [🇧🇬 Български](bg-Home)
```

**Important:** GitHub Wiki requires links to use just the page name, not the file path. See "GitHub Wiki Constraints" section below.

### External Links
Only link to authoritative sources:
- Official CRC (КРС) website
- ITU documentation
- IARU guidelines
- GitHub repository

```markdown
[Bulgarian CRC](https://crc.bg)
[Report an issue](https://github.com/batinkov/lzradio/issues)
```

## GitHub Wiki Constraints

GitHub Wiki has specific behaviors that affect how we structure documentation:

### Page Name Uniqueness
- **Page names must be unique across ALL directories**
- GitHub Wiki identifies pages by name only, ignoring the directory path
- This is why we use `en-Home.md` and `bg-Home.md` instead of just `Home.md` in each directory

### Link Format
- **Links must use just the page name** (no directory path, no file extension)
- ✅ Correct: `[Home](en-Home)`
- ❌ Wrong: `[Home](en/Home)` - this will redirect to raw file content
- ❌ Wrong: `[Home](en/en-Home.md)` - this will also fail

### Directory Structure Benefits
Despite the naming constraints, organizing files in `en/` and `bg/` subdirectories provides:
- Per-directory `_Sidebar.md` files (inherited if not present in child folders)
- Clear separation of language content for maintenance
- Easier navigation when working with the repository locally

### References
- [GitHub Wiki subdirectory discussion](https://github.com/orgs/community/discussions/14020)
- [GitHub Wiki subfolders behavior](https://github.com/tajmone/github-tests/wiki/subfolders)

## Images (Future)

### Directory Structure
```
images-en/
  ├── logbook-add-contact.png
  └── exam-mode-timer.png
images-bg/
  ├── logbook-add-contact.png
  └── exam-mode-timer.png
```

### Usage
```markdown
English: ![Add Contact Button](images-en/logbook-add-contact.png)
Bulgarian: ![Бутон за добавяне](images-bg/logbook-add-contact.png)
```

## Maintenance

### Updating Documentation
When making changes:
1. Update the EN version first
2. Immediately update the BG version with equivalent content
3. Add/update the `📝 Updated: YYYY-MM-DD` marker at bottom of page
4. Test all internal links work in both languages

### Review Checklist
Before committing documentation changes:
- [ ] Both EN and BG versions updated?
- [ ] Structure identical in both languages?
- [ ] All UI elements use `code formatting`?
- [ ] Links use language-specific targets?
- [ ] Updated date marker added?
- [ ] Concise and clear writing?

## File Naming Convention

Files are organized in language subdirectories with language-prefixed names:

| Content | English (in `en/`) | Bulgarian (in `bg/`) |
|---------|---------|-----------|
| Home page | `en-Home.md` | `bg-Home.md` |
| Getting Started | `en-Getting-Started.md` | `bg-Getting-Started.md` |
| LogBook Guide | `en-LogBook-Guide.md` | `bg-LogBook-Guide.md` |
| Import/Export | `en-LogBook-ImportExport.md` | `bg-LogBook-ImportExport.md` |
| Exam Guide | `en-Exam-Guide.md` | `bg-Exam-Guide.md` |
| Radio Codes | `en-Radio-Codes.md` | `bg-Radio-Codes.md` |
| Keyboard Shortcuts | `en-Keyboard-Shortcuts.md` | `bg-Keyboard-Shortcuts.md` |
| FAQ | `en-FAQ.md` | `bg-FAQ.md` |
| Sidebar | `_Sidebar.md` | `_Sidebar.md` |

**Note:** The `_Sidebar.md` files don't need language prefixes as they are special files that GitHub Wiki uses for navigation within each directory.

## Translation Guidelines

### Bulgarian Translation Notes
- Use formal "вие" (you plural) form
- Radio terms: Use established Bulgarian ham radio terminology
- UI elements: Translate consistently with the app's UI
- Callsigns: Keep in original format (e.g., LZ1ABC, W1XYZ)

### Terminology Reference
| English | Bulgarian |
|---------|-----------|
| LogBook | Дневник |
| Contact | Контакт / Връзка |
| Callsign | Позивна |
| QSO | QSO (same) |
| Mode | Режим |
| Frequency | Честота |
| Export | Експорт |
| Import | Импорт |

## Common Patterns

### Step-by-Step Instructions
```markdown
## How to Add a Contact

1. Navigate to the `LogBook` page
2. Click the `Add Contact` button
3. Fill in the required fields:
   - **Callsign** - The station you contacted
   - **Date** - Date of contact (auto-filled)
   - **Time** - Time in UTC (auto-filled)
4. Click `Save`
```

### Field Reference Tables
```markdown
## Contact Fields Reference

| Field | Required | Description |
|-------|----------|-------------|
| Callsign | Yes | Amateur radio callsign |
| Date | Yes | Date of QSO |
| Frequency | Yes | Operating frequency in MHz |
```

### Notes and Warnings
```markdown
**Note:** Data is stored locally in your browser.

**Warning:** Clearing browser data will delete your logbook.

**Tip:** Export your logbook regularly as backup.
```
