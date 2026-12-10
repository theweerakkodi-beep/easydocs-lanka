EasyDocs Lanka — Share PDF update (fix4)

Replace these three files in the root of your GitHub repository:
- index.html
- manifest.webmanifest
- sw.js

Commit all three files. Download a JSON backup before testing.
After GitHub Pages finishes deploying, close the old Safari tab and reopen the site.

The Share PDF button now creates a PDF of the invoice and shares the PDF file itself when the browser supports file sharing. It no longer shares the GitHub Pages URL. If file sharing is unavailable, the PDF is downloaded so it can be shared from the iPhone Files app.

The PDF generation library is loaded from cdnjs, so an internet connection is needed when creating the PDF.
