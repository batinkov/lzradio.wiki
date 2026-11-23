# Frequently Asked Questions

Common questions about LZ Radio.

## General

### What is LZ Radio?

LZ Radio is a web-based amateur radio tool for ham radio operators worldwide. It provides a digital logbook for tracking contacts, exam preparation specifically for Bulgarian Class 1 and Class 2 licenses, and a radio codes reference.

### Is it free?

Yes. LZ Radio is free and open-source software. The source code is available at [github.com/batinkov/lzradio](https://github.com/batinkov/lzradio).

### Where is my data stored?

All data is stored locally in your browser:
- **LogBook contacts**: IndexedDB (persistent local database)
- **Language and theme preferences**: LocalStorage
- **Exam answers**: In-memory only (not saved)

Your data never leaves your browser and is never sent to any server.

### Can I use it offline?

Partially. Once you load the app, you can use it without internet as long as you keep the browser tab open. Full offline support (PWA) is planned for a future release.

### What if I clear my browser data?

Clearing browser data will delete your logbook and settings. Always export your logbook regularly as a backup (see [Import & Export](en-LogBook-ImportExport)).

## LogBook

### How do I backup my logbook?

Export your contacts to a JSON file:
1. Go to `LogBook`
2. Click the `⋮` menu button
3. Select `📤 Export Data`
4. Save the JSON file to your computer

See the [Import & Export guide](en-LogBook-ImportExport) for details.

### Can I import logs from other software?

Currently only JSON format from LZ Radio exports is supported. ADIF import is planned for a future release.

### Is my data safe?

Your data is stored locally in your browser using IndexedDB. It's as safe as your computer. We recommend:
- Export your logbook regularly as backup
- Keep exported files in a safe location
- Don't share devices without clearing browser data first

### Can I edit or delete contacts?

Yes. Click the `⋮` menu button in the Actions column of a contact, then select `✏️ Edit` or `🗑️ Delete`.

## Exam Preparation

### Are these the official exam questions?

Yes. The questions are taken from the official PDFs published by the Communications Regulation Commission (CRC) and checked before they reach LZ Radio. See [How the questions are produced](en-Exam-Guide#how-the-questions-are-produced) for details, and [Reporting a question error](en-Exam-Guide#reporting-a-question-error) if a question doesn't match the PDF.

### How many questions do I need to pass?

You need 48 correct answers out of 60 questions (80%) to pass the simulated exam. This matches the official exam passing criteria.

### Can I retake the simulated exam?

Yes. You can take unlimited simulated exams. Each exam randomly selects 60 questions from all sections.

### Do my exam results get saved?

No. Exam results are not currently saved. This feature is planned for a future release.

### What's the difference between Preparation Mode and Simulated Exam?

- **Preparation Mode**: Study at your own pace, get immediate feedback, choose specific categories
- **Simulated Exam**: Timed exam (40 minutes), no feedback until submission, all sections, pass/fail scoring

## Radio Codes

### Why can't I find a code by its English meaning on the Bulgarian page?

Meanings are searched in the current language only. Switch the language, or search for the code itself, which works in both languages. See the [Radio Codes guide](en-Radio-Codes).

## Technical

### Which browsers are supported?

LZ Radio works on all modern browsers:
- Chrome/Edge (recommended)
- Firefox
- Safari
- Opera

Requires JavaScript enabled.

### I found a bug. How do I report it?

Report bugs on GitHub Issues: [github.com/batinkov/lzradio/issues](https://github.com/batinkov/lzradio/issues)

Include:
- Browser and version
- Steps to reproduce the bug
- Expected vs actual behavior

### Can I contribute to the project?

Yes! LZ Radio is open-source. Visit the repository at [github.com/batinkov/lzradio](https://github.com/batinkov/lzradio) to contribute code, translations, or documentation.

### Who maintains LZ Radio?

LZ Radio is maintained by LZ3DY. Contact via GitHub issues or the links in the About section.

---
📝 Updated: 2026-11-23
