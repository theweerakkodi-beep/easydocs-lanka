EasyDocs Lanka – iPhone layout fix (fix3)

Replace these three files in the root of your GitHub repository:
- index.html
- manifest.webmanifest
- sw.js

Commit all three files. Keep your existing backup JSON safe before testing.
After GitHub Pages finishes deploying, close the old Safari tab and open the site again.
The service worker cache name has been changed to fix3 and old easydocs caches are deleted on activation.
