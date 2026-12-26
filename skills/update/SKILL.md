---
name: update
description: Release a new version of software that is already on Crela. Prechecks the new build, uploads it as an update and follows the review. Use when the user wants to ship an update, a fix or a new version to Crela.
---

# Update software on Crela

A new build reads the ZIP from disk and needs the local Crela server: if `update_software` is not
available, run `/crela:setup-local` first.

## Steps

1. Call `list_my_software` and pick the tool to update (ask the user if there is more than one).
   `list_builds` shows the versions already submitted.
2. Raise the version number in the project, build the release and pack it as a ZIP.
3. Call `precheck_build` with the absolute path of the ZIP and fix every finding until it passes.
4. Call `update_software` with the tool, the new version, short release notes and the
   `storage_path` from the precheck. Updates are limited per tool and day; `check_review_status`
   shows what is left.
5. Follow the review with `check_review_status`: wait while `state.actor` is "crela"; when it is
   "you", read `get_review_report`, fix `to_fix` and update again.

Changes to text, price or tags without a new build go through `set_metadata` instead
(see `/crela:listing`).
