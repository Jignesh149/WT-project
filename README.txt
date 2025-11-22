PhotoGallery Project
===================

Files:
- index.html         : Client gallery view (uses built-in images + any user images you add via Admin)
- admin.html         : Admin interface to add/delete user images (stored in browser localStorage)
- css/styles.css     : Project CSS
- js/main.js         : Small JS helper
- assets/images/*    : Built-in sample images included

How to use:
1. Unzip the archive and open index.html in a modern browser for client view.
2. To add photos, open admin.html and use the file input. Photos added there are saved to your browser (localStorage) and will appear on index.html in this browser.
3. This project uses only HTML/CSS/JS and Bootstrap via CDN; no server is required.

Notes:
- User-added photos are stored only in the local browser that added them. They are not uploaded anywhere.
- If you need more sample images, copy files into assets/images/ and update the built-in array in index.html, or re-generate a new ZIP.

Created for user's project request.
