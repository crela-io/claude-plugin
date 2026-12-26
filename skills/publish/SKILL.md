---
name: publish
description: Publish a new Windows or Linux app or game on Crela. Learns the submission rules, prechecks the build, fixes what the submit gate finds, submits it with screenshots and follows the security review. Use when the user wants to sell or share their software on Crela.
---

# Publish on Crela

Crela is a marketplace for software and games you buy once and keep. Every build goes through an
automated security review before it is listed. Free and paid tools are welcome.

The steps below use the Crela MCP tools. Building, prechecking and submitting read files from disk
and need the local server: if `precheck_build` is not available, run `/crela:setup-local` first.

## Steps

1. Call `get_submission_requirements` and read the rules, required fields and K.O. criteria. For a
   paid tool, the Crela SDK must be built into the app; `get_sdk_marker` and `preview_marker`
   explain the marker.
2. Build the release for Windows or Linux as the requirements describe and pack it as a ZIP.
3. Call `precheck_build` with the absolute path of the ZIP. It runs the submit gate without starting
   a review. Fix every finding in the project, rebuild and precheck again until it passes. Keep the
   `storage_path` from the last precheck.
4. Optional: `check_build` runs a free Crela Check and returns a report before the real submission.
5. Ask the user for what only they can decide: title, short and long description, price
   (0 for free), categories and the content questions. Answer the content questions truthfully.
6. Call `submit_new_software` with the metadata and the `storage_path` from step 3, so the ZIP is
   not uploaded twice.
7. Upload at least two screenshots with `upload_screenshot` (at least 640 x 360 px).
   `capture_screenshot` can take them from the running app. A logo and a preview clip
   (`upload_clip`) improve the product page.
8. Follow the review with `check_review_status` and act on `state.next_step`: wait while
   `state.actor` is "crela"; when it is "you", read `get_review_report`, fix what it lists under
   `to_fix` and submit the fixed build with `update_software`.

When the tool is approved, `/crela:listing` helps with the product page. More on the review:
https://crela.io/developer-guidelines?ref=plugin-claude
