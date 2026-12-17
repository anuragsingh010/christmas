# The Christmas Glitch — The Night of Wishes

Complete static website source from the final published version (17 December 2026).

## Files
- index.html — page structure and accessible interaction controls
- night-wishes-v2.css — responsive styling, backgrounds and animations
- night-wishes-v2.js — countdown, interactive story, constellation, particles, audio, card generator, PNG download and share link
- village.webp, winter.webp — bundled background images

## Run locally
No npm install, backend, API keys or build command are required.
For all features, serve this folder using a local web server:
- Python: `python -m http.server 8000` (or `python3 -m http.server 8000`)
- Open http://localhost:8000/ in a browser.
- Alternatively use the VS Code Live Server extension.

## Deploy to Vercel
1. Extract the ZIP. Upload the extracted files (not the ZIP itself) to the root of a GitHub repository.
2. Import the repository into Vercel.
3. Select the **Other** framework preset, and use the repository root as the root directory. No build command or installation is needed; serve the root as static output (use `.` for output directory when needed).
4. Deploy. Check the homepage, countdown, all chapters and card generation at the resulting HTTPS URL.

Keep both WebP files in the same directory as index.html and preserve the file names and letter case.
The countdown uses the visitor's local time. Sound is optional. The share link contains the entered recipient and message in its URL fragment; use the deployed website's URL when sharing. No server database is required.

The published design and code are unchanged in this export. The README is an extra deployment guide.
