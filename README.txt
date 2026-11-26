ACH180 Trainer with Carrier VFD-13SI manual — flat GitHub Pages upload

Upload every file in this folder to the ROOT of your GitHub Pages repository. Keep all files together in the same directory. This package has no subfolders and every file has an .html or .txt extension.

Required website files (upload all of these):
  index.html                              trainer home page
  manual.html                             manual viewer for both manuals
  ACH180-firmware-manual-base64.txt       ACH180 firmware manual data
  VFD-13SI-base64.txt                     Carrier VFD-13SI manual data
  pdfjs-library.txt                       PDF.js library source
  pdfjs-worker.txt                        PDF.js worker source
  PDFJS-LICENSE.txt                       PDF.js license

README.txt contains these instructions. index.txt and manual.txt are plain-text copies for reference only; they are not used by the website.

The PDF attachments have been encoded into TXT payloads so the upload stays folder-free and contains only HTML/TXT files. The viewer fetches these files from the same root directory. Do not rename them. Open the site through GitHub Pages (HTTP/HTTPS), not directly as a file:// URL.

The Carrier attachment supplied for this package is VFD-13SI(3).pdf. It contains 88 PDF pages and is packaged as VFD-13SI-base64.txt. The ACH180 firmware manual (3AXD50000955893 Rev B, 522 pages) is packaged as ACH180-firmware-manual-base64.txt. The trainer's existing Carrier page links and ACH180 viewer are retained.

Keep PDFJS-LICENSE.txt when redistributing the package.
