KAMAU SHOP — WEBSITE FILES

WHAT IS INCLUDED
- index.html — responsive online shop homepage, search, category filters, cart and WhatsApp order form.
- assets/ — the product photos supplied in this chat (sneakers, clothes and accessories).

IMPORTANT: BEFORE TAKING ORDERS
1. Open index.html in a code editor such as Visual Studio Code or Notepad.
2. Find this line:
   const WHATSAPP_NUMBER = "2547XXXXXXXX";
3. Replace 2547XXXXXXXX with your real WhatsApp number in international format:
   Kenya country code 254 followed by your number, digits only.
   Example format: 2547XXXXXXXX. Do not include +, spaces or dashes.
4. Product prices are intentionally not invented. The website says “Price confirmed on WhatsApp”.
   Add real prices only after you confirm the prices you will charge.
5. Check actual sizes, colours and stock before accepting payment.

HOW THE CUSTOMER ORDERS
1. Customer browses products and taps ADD TO CART.
2. Customer chooses size and types a preferred colour/variant.
3. Customer adjusts quantity.
4. Customer fills in name, phone, county, town/area, delivery address, landmark (optional),
   delivery preference, payment preference and notes (optional).
5. Customer taps SEND ORDER ON WHATSAPP.
6. WhatsApp opens a pre-filled message. The customer must press Send.
7. Kamau Shop replies to confirm stock, product price, delivery fee and final total.
   The order is NOT confirmed just because the customer opened WhatsApp.

TEST LOCALLY
- Extract the ZIP.
- Open the kamau_shop folder.
- Double-click index.html to preview in a browser.
- WhatsApp checkout will not work until you replace the placeholder number.

UPLOAD TO GITHUB
1. Sign in at https://github.com and create a new repository named kamau-shop.
2. Choose Public if you want to publish with GitHub Pages. Do not add a README from GitHub if uploading this complete folder.
3. On the repository page choose Add file > Upload files.
4. Extract this ZIP on your computer first.
5. Upload index.html and the entire assets folder (not the ZIP file itself).
6. Commit the files.
7. Open Settings > Pages.
8. Under Build and deployment choose Deploy from a branch.
9. Choose branch main and folder /(root), then Save.
10. Wait for GitHub Pages to publish. Your site address will look like:
    https://YOUR-GITHUB-USERNAME.github.io/kamau-shop/

IMPORTANT LIMITATIONS
- This is a static storefront, not a full Jumia-scale marketplace.
- No customer accounts, admin dashboard, live inventory, database, automatic M-Pesa STK Push,
  automatic delivery pricing or payment processing is connected.
- WhatsApp order submission is the checkout method.
- Do not claim a product is an authentic branded item unless you can verify that.
- Confirm delivery options, charges and payment arrangements with the customer before dispatch.
