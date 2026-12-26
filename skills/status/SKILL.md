---
name: status
description: Show where a Crela review stands and what to fix. Reads the review status and report of the user's tools and turns every finding into a concrete fix in the project. Use when the user asks about their Crela submission, a rejection or the review report.
---

# Review status on Crela

The hosted server that comes with this plugin can do all of this; it asks the user to sign in to
Crela in the browser the first time.

## Steps

1. Call `list_my_software` to find the tool (ask the user if there is more than one).
2. Call `check_review_status`. Report the phase, the result and `state.next_step` in plain words.
   While `state.actor` is "crela", there is nothing to do but wait.
3. When `state.actor` is "you" or the result is a rejection, call `get_review_report`. For every
   entry under `to_fix`, name the rule, explain the finding and find the place in the project that
   causes it. Propose the fix and, if the user agrees, make it.
4. A fixed build goes back with `update_software`, which needs the local server: offer
   `/crela:setup-local` if it is not set up, then follow `/crela:update`.

`list_builds` shows earlier builds and their results, `get_my_software_details` the whole listing.
