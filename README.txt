<!-- ===== README.txt ===== -->

/* Quick start guide
1) Create a new Google Sheet. Make two sheets (tabs) named exactly: Products, Orders.

Products sheet header row (row 1): id | name | price | description | image
Orders sheet header row (row 1): id | name | phone | note | items | createdAt

2) In Google Apps Script (script.google.com) create a new project and paste gs_api.gs content.
   - Replace SHEET_ID with your Google Sheet ID (from URL)
   - Deploy -> New deployment -> Select type Web app -> execute as: Me -> Who has access: Anyone
   - Copy the Web app URL.

3) Open index.html and admin.html and replace REPLACE_WITH_YOUR_APPS_SCRIPT_WEB_APP_URL with your web app URL.

4) Hosting: You can open index.html and admin.html locally (double click) or host on GitHub Pages.

5) Images: For local images in storefront you can use local file input and preview; for persistent product images use Google Drive shareable links or host images somewhere and put URL into product.image.

6) Security note: Allowing "Anyone" anonymous access is convenient for demo but not secure. For production, restrict access and enable authentication.

Done. If bạn muốn, mình có thể: chỉnh CSS theo màu thương hiệu, convert thành 1 project Node/Express + SQLite, hoặc thêm xác thực cho portal.
*/
