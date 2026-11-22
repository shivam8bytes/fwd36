CI LAB UPDATED HOMEPAGE

Files:
- index.html: Updated, data-driven homepage. The extracted data is embedded in this file, so it works without fetching cilab-data.json.
- cilab-data.json: Separate copy of the extracted Firestore records for reference or future development.

Hosting:
1. Upload index.html to your hosting provider's public web root (for InfinityFree, usually htdocs).
2. Keep the existing website image assets in their expected /images/ folder. This file refers to image paths from the original site's data (for example /images/amit_shukla.jpg).
3. If your homepage is currently named Homepage.html, either rename this index.html to Homepage.html or upload it as index.html to make it the default homepage.

Content notes:
- Software cards use the 3 codebase records.
- Research cards use the 21 research-area records.
- Publication cards display the 8 newest records out of 55; the count is shown.
- Updates combine 5 news records and 6 event records.
- Honors display up to 6 of 13 records.
- People preview displays the PI/current members/collaborators (up to 6); alumni are not displayed in this homepage preview.
- Equipment and openPositions were not included in the captured Firestore response and have not been fabricated.
