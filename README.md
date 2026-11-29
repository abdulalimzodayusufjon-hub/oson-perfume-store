# OSON perfume catalogue

A single-page, mobile-friendly catalogue for oson.shop.tj. The site is plain HTML, CSS, and JavaScript, so it can be published directly from the root of the `main` branch with GitHub Pages.

## Before taking real orders

The six catalogue cards, names, prices, costs, and stock levels are examples. Replace them in the **Inventory** panel and confirm every product detail and price. Do not present authenticity, origin, or other product claims unless you have checked and can support them. Product changes are saved in the browser's local storage on the device where they were made.

The WhatsApp button opens a prefilled message to +90 542 163 0231. The customer still has to review and send it. WhatsApp does not send order details back to the site. Record received orders manually in the **Orders** panel; these records also stay only in that browser. This static demo has no account sign-in, shared database, or secure admin area, so do not use it to store sensitive customer details. The profit tool is an estimate and does not include other costs.

## Publish with GitHub Pages

1. Open the repository on GitHub and select **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save. `index.html` is in the repository root, which is the entry page for this setup.
4. Wait for the Pages deployment to finish. The repository's Pages settings show the generated `github.io` address.
5. To use `oson.shop.tj`, first add that exact custom domain under **Settings → Pages → Custom domain**. At the DNS provider for `shop.tj`, add a `CNAME` record for host `oson` pointing to `abdulalimzodayusufjon-hub.github.io` (the account's GitHub Pages host, without the repository name). Then wait for DNS to update and enable **Enforce HTTPS** in Pages when the option appears.

GitHub's current setup details: [publishing sources](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) and [custom domains](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

## Update the catalogue

Open the site on the device you use for managing it, go to **Захира** (Inventory), and add or edit products. Set accurate prices, cost, size, quantity, and names; select the checked-details option only after checking the listing. The edit is local to that browser. To update the public catalogue for everyone, the product data must be changed in the site source and committed to GitHub, or the site must be connected to a shared backend.
