---
name: listing
description: Improve a tool's listing on Crela - title and descriptions, price, categories and tags, the product page, the cover image, screenshots, logo and preview clip. Use when the user wants to change how their software looks or reads on Crela.
---

# Listing and product page on Crela

Text, price, product page and cover work with the hosted server that comes with this plugin.
Uploading screenshots, a logo or a clip reads files from disk and needs the local server: if
`upload_screenshot` is not available, run `/crela:setup-local` first.

## Steps

1. Call `list_my_software` and `get_my_software_details` to see the current listing.
   `check_review_status` also says what would make the presentation ideal (logo, four screenshots
   in Full HD, a video).
2. Text, price, categories and tags: `set_metadata`. Explain before sending that a new title or
   description on an approved tool gets a quick text check, and that new categories, a new age
   rating or a first price on a free tool start a new review.
3. Product page: read it with `get_product_page`, then change the sections with
   `set_product_page`. Pick the cover image with `set_cover`.
4. Media: `capture_screenshot` takes a screenshot of the running app, `upload_screenshot` uploads
   screenshots and the logo, `upload_clip` a short preview clip. `update_media` changes order and
   captions, `delete_media` removes a file (ask the user first).

Write every text for buyers in clear English and never promise what the software does not do.
