# Giggles Attendance

Daily attendance register for Giggles Preschool, as an installable web app.

Live at https://wesleyandersonza.github.io/giggles-attendance/ (open in Chrome on Android and tap Install).

- `index.html` holds the whole app. Data is saved on the phone; use Backup, Send the data and Restore in the gear screen.
- `sw.js` keeps it working offline. Change `VERSION` with every release so installed copies update.
- School holiday dates are loaded for 2026 and 2027 (`SCHOOL_HOLIDAYS` in `index.html`). Add new years there.
