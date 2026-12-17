# Actuarial Science Hub — updated package

Repository: https://github.com/SOATMU24/Actuarial_Hub

## Files
`index.html`, `styles.css`, `app.js`, `courses.json`, `resources.json`, `README.md`.

## Filename convention
Use `UNIT-CODE-YEAR.pdf`, e.g. `MAC-403-2025.pdf`. No semester is included in filenames, catalogue fields or filters. Suggested folders: `past-papers/`, `cats/`, `notes/`.

## Add a resource
Append an object to `resources.json`:
```json
{
  "title": "MAC 403 — Actuarial Life Contingencies II (2025)",
  "unitCode": "MAC 403",
  "category": "Past Papers",
  "examYear": "2025",
  "description": "MAC 403 past examination paper.",
  "fileType": "PDF",
  "filePath": "past-papers/MAC-403-2025.pdf",
  "keywords": ["actuarial life contingencies", "life contingencies", "MAC-403"]
}
```
Search covers resource title, unit code, official unit title, category, year, description, filename and keywords. Autocomplete matches unit codes and titles.

## Course list
All 50 previously listed units have been entered using the supplied course-title screenshots and first-semester timetable images. The Year 4 Semester 2 units are still outstanding and have not been invented. Semester is not used in the portal's resource structure.

## MAC 407 record
The known MAC 407 entry is retained, but its year and exact PDF path are blank pending confirmation of the actual filename. Update both fields before expecting a working file link.

## Deployment
Extract the ZIP and upload/replace the root files in the existing repository. Preserve existing PDFs. Commit to `main` and test search, filters and resource links.

## Admin security
This is the public student portal only. A real admin login and private storage for letterheads, stamps, signatures and internal records require a secure backend. Do not put credentials or private documents in this public repository.
