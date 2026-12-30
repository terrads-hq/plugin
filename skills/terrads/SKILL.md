---
name: terrads
description: "Create ad creatives for a brand's products with Terrads — list brands, products, angles, audiences and models, create an image or video run, answer its questions, approve its copy, plan or stills and collect the finished images and videos — and check, answer, cancel or finish runs made earlier. Use when the user asks to make, check or fetch Terrads ads or runs."
license: MIT
metadata:
  last-updated: "2026-12-30"
---

# Terrads

Terrads makes finished ad creatives for a brand's products. This skill drives it through the Terrads MCP server from your coding agent, such as Claude Code or Cursor, or any MCP client: the plugin signs in at `https://mcp.terrads.com/mcp`, and a client that sends an API key uses `https://terrads.com/api/mcp`. Every tool named below is a tool on the `terrads` MCP server; if that server is not connected, follow Setup.

## What this does to your account

- A run spends the team's credits. `creditCost` in the `create_run` reply is what was charged.
- Before `create_run`, get the exact price and agree it with the user, unless they told you not to ask. Send the brief you are about to create (`brandId` and `config`) to `quote_run`: it is free, creates nothing, and its `quote.creditCost` is what `create_run` would charge now. Pass that number as `maxCredits`. Never work a price out from `list_models`: its `creditCost` is one render, and a run costs more than its renders.
- When `quote.free` is true, `create_run` charges nothing for that brief. Still pass `quote.creditCost` as `maxCredits`, and tell the user it costs nothing.
- If the price is above `maxCredits`, the call answers `quote_changed` with `details.creditCost`, the exact price; nothing is charged and no run exists. Tell the user the price and ask. If they agree, call `create_run` again with `maxCredits` set to that price and a fresh `idempotencyKey`.
- Without `maxCredits` the run is created at the current price, whatever it is. Only omit it when the user said so.
- A video run is the exception: creating one is free (`creditCost` 0, and a number in `maxCredits` is refused). It is charged when you approve its plan with `approve_run_plan`, whose `maxCredits` is required — read the price from `get_run` first and agree it with the user. Re-rolling a still with `reroll_run_still` costs that still's own price.
- Results land in the team's library at terrads.com, next to the runs made in the app.
- A connection (a key, or the plugin's sign-in) acts for its whole team, not just the person who made it. Anything you create, cancel or approve is visible to the team.

## Setup

- A Terrads API key needs a Terrads plan or a credit pack; it is created in Settings → Integrations → API keys at terrads.com and shown once. The Terrads plugin needs no key: it signs in with the user's Terrads account in the browser. With it, the user can connect, set up their brand and make one free image ad without a plan; other ads use credits, from a plan or a credit pack, and a tool that needs them says so. A client connected by hand, without the plugin, uses a key.
- If no `terrads` MCP server is connected in this session, tell the user how to connect one and stop:
  - In Claude Code, the plugin is the recommended path: `/plugin marketplace add terrads-hq/plugin`, then `/plugin install terrads@terrads`. After enabling it, the user runs `/mcp`, picks `terrads` and signs in to Terrads in the browser.
  - If the plugin is installed but the `terrads` server needs authentication, ask the user to sign in: in Claude Code they run `/mcp` and pick `terrads`; in another app they open the `terrads` server in its MCP or plugin settings. You cannot do it for them.
  - For any other MCP client, the client setup is documented at https://terrads.com/docs/mcp.
- Never look for a Terrads key in environment files, keychains, shell history or dotfiles, and never ask the user to paste one into the conversation. Ask them to connect the server instead.

## Tools

| Tool | What it does |
|---|---|
| `list_brands` | The team's brands. Every run belongs to one brand. |
| `list_products` | The products the team can advertise, optionally only one brand's, plus the shared system products. |
| `list_angles` | A brand's saved marketing angles: the message an ad leads with. A run needs one. |
| `list_audiences` | A brand's saved audiences. A run takes one, or none. |
| `list_models` | The image models a run may use, each with its current `creditCost` per render. |
| `quote_run` | The exact price of an image run, from the brief you would send `create_run`. Free; creates nothing. |
| `create_run` | Creates a run for one product, angle and audience across the requested formats and languages. Spends credits; returns a `runId` at once. |
| `get_run` | A run's status, its `kind` (`image` or `video`), its event log, `pendingInput` (the gate waiting on you, or null) and `webUrl` (a video run's page in the app, or null). |
| `list_runs` | The team's runs, newest first, with a cursor for the next page. |
| `answer_run` | Answers every open question of a run paused at the questions gate. |
| `approve_run_copy` | Approves, edits or rejects the copy drafts of a run paused at the copy gate. |
| `cancel_run` | Cancels a run that has not finished yet. Work not yet started is refunded; renders already in progress are not. Cannot be undone. |
| `get_run_results` | The finished creatives as image URLs (a video's MP4 and its poster) with their format and size. The URLs expire. Signed in through the plugin, a finished run also answers up to four of its ads as small pictures. |
| `get_video_options` | What a video brief can name: voices, music, captions, lengths, sizes, styles, what each AI motion choice makes, and an audio ad's lengths and sizes. |
| `list_hooks` | Opening lines for an ad, sorted by what they do, with blanks to fill in. A filled one is an image brief's `openingLine`. |
| `list_templates` | Finished image and video ads to remake with the person's product, each with the part of the brief that makes it. |
| `approve_run_plan` | Approves a video run's plans — the charge of a video run — with the AI motion per variation and a credit ceiling. |
| `update_run_plan` | Changes the words of a video plan's scenes (on screen and voice) before approval. Free. |
| `retry_run_plan` | Plans again a video variation that could not be planned. Free, five times a run; then `plan_retry_limit`: create a new run with a changed brief. |
| `list_run_stills` | A video run's stills, the pictures its AI clips are made from, with their state and re-roll price. The URLs expire. |
| `reroll_run_still` | Makes one still again, at its own price. |
| `approve_run_stills` | Approves a video run's stills; its AI clips are made next. Free. |
| `get_account` | The signed-in account: whether a brand is set up, its credits, and what to do next. |
| `list_sample_ads` | Finished example ads of four fictional sample brands. Costs nothing. |
| `scan_website` | Reads a website and drafts a brand kit from it: name, colours, fonts, voice and the products it finds. Nothing is saved until the brand is created. Without a plan an account keeps one brand; with a plan it can draft another, up to the plan's brand limit. |
| `create_brand` | Saves a reviewed scan draft as a brand of the account, with one of the products it found. Only after the person agrees. |
| `get_brand` | A brand's kit, with the preferences Terrads learned from the user's reactions (memory lines), or a scan's draft by its id. With several brands, pass the `brandId`. |
| `update_brand` | Changes a brand's or a draft's name, description, colours, fonts or voice; sets a brand's logo from a link or an attachment; archives a brand (`archive: true`) or brings it back (`restore: true`); keeps, takes back or drops a memory line. One kind of change a call. Ask before archiving or changing a memory line. |
| `add_product` | Adds a product to the brand from a product-page link, an image link, or a photo the person attached. |
| `update_product` | Renames a product, changes its description, or removes it so it is no longer offered for new ads; removing cannot be undone. Adds a photo from a link or an attachment, removes one, or picks the main one, one photo change a call, by the photo numbers `show_products` lists. Ask before removing. |
| `show_products` | The team's products, for when the user asks to see them: the same list as `list_products`. |
| `show_brand` | The team's brand kit, for when the user asks to see it: a saved brand, or a scan's draft by its id. |
| `prepare_ad` | Gets an image ad ready from what the user asked for: the product and where the ad will run. Answers the brief and its exact price, charges nothing and creates nothing; `create_run` with that brief and price makes the ad. |
| `start_first_ad` | Goes from the user's website to an image ad ready to approve in one call: reads the site, saves the brand and one product, and answers the brief and its exact price as `prepare_ad` does. Charges nothing and makes no ad. Confirm the website with the user first. If it says something is not ready yet, call it again with the same arguments. |
| `read_ad_link` | Keeps an ad the user likes as a private style reference, from its link (a TikTok video, an Instagram post or reel, or an ad in Meta's Ad Library), for "make one like this". Pass the `reference` it answers to `prepare_ad`. Needs credits or a plan. It never shows the ad: don't describe or copy its words. |
| `compare_ad_to_page` | Reads the page an ad opens and says whether it keeps what the ad said, with the words it found on each side. Pass the page's address, the ad's text and the words in its picture; ask for what is missing. Uses no credits; an account without credits or a plan gets three in all. It reads the page's text only, so what it did not find may still be there: say so. |
| `check_image_ad_against_page` | Checks one image ad against the page it opens, reading the ad's picture itself: the offer and price, the product, the main point, who it is for, what the picture shows, the kind of ad and the time of year. Pick it first whenever you can give the ad's picture; `compare_ad_to_page` is for when you have only its words. Pass a saved product (`list_products`, or `add_product` first; sample products don't work), the page's address and the picture, one way: `adId`, `pictureUrl`, or an attachment if your client can pass one on. Ask which side is right before offering a new ad: the page may be the wrong one. Saves the check with the product, where the newest eight are kept. Uses no credits; an account without credits or a plan gets three, shared with `compare_ad_to_page`. |
| `save_angle` | Saves a marketing angle for a brand, or changes, favourites or archives one (ids from `list_angles`). Without credits or a plan an account keeps three of its own per brand. Ask before archiving. |
| `save_audience` | Saves an audience for a brand (a name, gender, ages and interests), or changes, favourites or archives one (ids from `list_audiences`). Without credits or a plan an account keeps three per brand. Ask before archiving. |
| `get_ad` | One finished ad (ids from `get_run_results`): whether it is a favourite, whether the user said it worked, what the user said they don't like about it, its versions and which one is current. |
| `update_ad` | Favourites an ad, records that it worked where it ran (`worked`, only on the user's word), records what the user doesn't like about it, picks which version is current, shows or hides the brand's logo on it, or removes it from the library. One change a call. Ask before removing. |
| `make_more_like` | Gets a new image ad ready that follows one of the person's own finished image ads, for "this one worked, make more like it": the same product, layout and style, with new words. Pass what it answers to `prepare_ad`. Makes no ad and charges nothing. |
| `quote_ad_edit` | The exact price of an edit of a finished image ad: a change in words, a bigger picture, the background removed or replaced, the picture extended to another size, a fresh take, more sizes, a translation, or variations. Charges nothing; answers the request and the `maxCredits` to pass on. |
| `edit_ad` | Makes the edit `quote_ad_edit` priced, with its request, its `maxCredits` and an `idempotencyKey`. Spends credits; an edit that fails is refunded. Tell the user the price and ask before calling it. |
| `quote_video_hooks` | Writes up to three new openings (hooks) for a finished video ad with a voice-over, with the price of each. Charges nothing. Needs credits or a plan. Read them to the user and ask which to make; each call writes new ones. |
| `make_video_hooks` | Makes the openings the user picked, each a new ad in the same run. Pass the quote's `adVersionId`, those hooks as given, `maxCredits` as their credits added up, and an `idempotencyKey`. Spends credits; one that fails is refunded. `get_run_results` shows them after a few minutes. |
| `get_ad_specs` | A platform's published specs for one ad placement, or every placement on it: size, ratio, file types and length, with the page link. Uses no credits. |
| `get_safe_zones` | The area a platform's buttons and captions cover on a vertical or square ad, in percent and pixels, with a template link. Uses no credits. |
| `check_ad` | One ad in one go: its picture's or video's size, its text lengths and the wording Meta's ad policies warn about, with the worst problem first and what to change. Uses no credits. |
| `check_ad_size` | Whether a file of a given width, height and type (and bytes and seconds, if known) fits each Facebook, Instagram, TikTok and YouTube placement, and why not. Uses no credits. |
| `check_ad_text` | Counts primary text, headline and description against each placement's length. Uses no credits. |
| `check_ad_policy` | Wording in ad text that Meta's ad policies and help pages warn about, with Meta's page and what to change. Uses no credits. |
| `check_ad_delivery` | Walks why a Meta ad isn't spending, from its Ads Manager status: call with no answers, then with the option ids chosen so far, until it returns the cause and the fix. Uses no credits. |
| `check_learning_phase` | Results a week from a daily budget and a cost per result, against Meta's about 50 a week to leave learning. Uses no credits. |
| `check_ad_results` | Where an ad loses people, from its Ads Manager numbers, for "why isn't this selling?": the ad, the click, the page or the checkout, and what to do first. Read the numbers off a screenshot or ask for them. If it says it is too early, say that. Uses no credits. |
| `check_all_ads` | Which ads to stop, keep or leave alone, for "which ads should I turn off?". Read the ads from the person's Ads Manager export or a screenshot, up to 40 a call, whole ad sets together, with everything each has spent. Ask for the most they can pay for one result; never guess it. "Change nothing" is a normal answer. Uses no credits. |

## The first ad

When the plugin's sign-in is new, or `get_account` says there is no brand yet:

1. Call `get_account`; it names the next step.
2. Ask for the person's website. In a coding project, offer that project's own site. Once they confirm it, call `start_first_ad` with it: it reads the site, saves the brand and a product, and answers the brief with its price. If they want to check the brand before it is saved, use `scan_website` and `create_brand` instead.
3. If no product was found (software usually has none), ask for a product page link or a photo and call `add_product`. For an app or a website, a screenshot of it works as the photo. If this client cannot attach a file, the person can add it at https://terrads.com/assets?new=product.
4. Show the brief `start_first_ad` answered (`prepare_ad` answers one for a product added since), and call `create_run` with it after a yes.

## The workflow

1. Find the inputs. `list_brands`, then `list_products` for the brand; `list_angles` (a run needs an angle) and `list_audiences` (optional); then `list_models`. Every id comes from these calls in this session — never invent one or reuse one from memory.
2. Confirm the brief with the user: product, angle, audience, formats, languages, number of concepts, model, and the price `quote_run` gives for it. Then call `create_run` with the same `brandId` and `config`, a new `idempotencyKey` (a short unique string of letters, digits and `_ . : -`) and `maxCredits` set to that price. For a video run, set `config.kind` to `"video"` and pick its voice, music, length, style and sizes from `get_video_options` (or leave them to the defaults); the product must be one of the team's own. For an audio ad (a script read over one product photo, delivered as an MP3 plus 9:16, 1:1 and 16:9 videos), also set `config.video.spot` to `"audio"`, `formatIds` to `["story", "feed", "land"]`, `languageIds` to `["en"]`, and `lengthS` 15 or 30; it needs a voice and takes no captions or style.
3. Poll `get_run` every few seconds while the status is `queued`, `analyzing`, `generating` or `verifying`, passing `after` with the last `seq` you have. When the status is `awaiting_input`, read `pendingInput.gate`:
   - `"questions"`: show the user each question with its options and call `answer_run` with an answer for every open question. A value is an option id from the question, or `custom:` followed by your own short text, or `asset:` followed by the id of an asset the user gives you, where the question allows an image.
   - `"copy"`: show the drafts to the user, unless they delegated copy approval, and call `approve_run_copy` with `drafts` carrying every draft, edited or not, keyed (as strings) by each draft's position in `pendingInput.drafts`, and `rejectedConcepts` listing those same positions for the ones to drop. Those positions are base-creative indexes, not concept numbers: a run makes one base creative per reference per concept, `max(1, references) × concepts` in all, so on a run with two references and three concepts there are six drafts and position 1 is the second of them, not the second concept. A draft that carries a `slots` array instead of the three fields is returned with `slots`, edited or not. Pass `basedOnSeq` from the same `pendingInput`: if the user rewrote a draft in the app after you read it, the call fails with `copy_changed` and its details carry the current drafts — show those and ask again rather than approving stale copy.
   - `"plan"` (a run whose `kind` is `"video"`): show the user each variation's scenes, its Checked lines and the price, and agree the AI motion and the ceiling. `pendingInput.prices.base` is every variation without AI motion; each variation's `motion` gives, per choice, its `credits` with that choice (add `credits` of the pick minus `credits` of none), or `unavailable` when it cannot be picked. Change words with `update_run_plan` (it answers the `basedOnSeq` to use next), re-plan a variation whose status is `"failed"` with `retry_run_plan`, then call `approve_run_plan` with `basedOnSeq`, `motion` and `maxCredits`. That call is the charge; calling it again never charges twice. Pictures, scene lengths and order are changed in the app, at `webUrl`. On an audio ad (`pendingInput.spot` is `"audio"`) each variation is a `script`, a `headline` and a `cta`: show those, change them with `update_run_plan` (send `script`, `headline` or `cta` instead of `scenes`), and approve with no AI motion and no stills check; `over_budget` means the script is longer than the ad — shorten it.
   - `"stills"` (a video run with AI motion and the stills check on): `list_run_stills` shows each still; let the user look at them, `reroll_run_still` one they reject (paid; pass its `attempt` as `expectedAttempt`), and call `approve_run_stills` once `pendingInput.ready` equals `pendingInput.stills`.
   - If the user would rather answer a gate in the app, hand it to them: stop polling, give them `webUrl` (a video run's page in the app; null for an image run) and wait for them to tell you it is done.
4. When the status is `completed` (or `failed` or `canceled`, which keep the creatives already finished), call `get_run_results` and hand the user the image or video URLs (an audio ad's MP3 is `audioUrl` on its 9:16 result, its 640×640 companion image `companionUrl` on the 1:1). Tell them the URLs expire after `expiresInSeconds` and that calling again gives fresh ones; download promptly if the files must be kept.
5. `list_runs` finds earlier runs. `cancel_run` stops one, and only when the user asked to stop it: it cannot be undone, and only work not yet started is refunded.

## Idempotency and duplicates

- `idempotencyKey` names this run. If a `create_run` call fails, times out, or you never see a reply, retry with the same key and the same arguments: a run may already exist and be charged, and the same key replays it (`replayed: true`) instead of charging again. Use a new key only for a genuinely new run, or after `quote_changed`, `too_many_active_runs`, `idempotency_key_spent`, `idempotency_key_reused` or `create_failed`.
- On `duplicate_run`, a run with the same brief was created recently and `details.existingRunId` names it. Do not retry on your own: tell the user, and only if they want a second run call again with `allowDuplicate: true`. Never set `allowDuplicate` pre-emptively.
- `edit_ad` works the same way: the same `idempotencyKey` with the same request makes nothing new and charges nothing. Its `duplicate_run` names the earlier edit in `details.existingVersionId`; ask the user before calling again with `allowDuplicate: true`.
- `make_video_hooks` keeps the key rule too: the same key with the same hooks charges nothing more.

## Errors

A tool that cannot do what was asked returns an error result carrying the same envelope as the HTTP API, `{ "error": { "code": "…", "message": "…", "details": { } } }`. Branch on `code`. The ones to act on:

- `insufficient_credits` — the run costs more than the team's balance; nothing was charged. Tell the user to top up or shrink the run.
- `quote_changed` — the price is above `maxCredits`; `details.creditCost` is the price and nothing was charged. Ask the user before calling again.
- `rate_limited` — too many calls; wait, then retry with backoff.
- `upgrade_required` — the plan does not include API access.
- `no_subscription` — the team has no active plan and no bought credits. With the plugin's sign-in, when `details.reason` is `"free_ad_shape"`, the brief can still go ahead once it is changed: `details.change` lists what to change. Agree the change with the user, quote the changed brief again and create the run; do not stop.
- `past_due` — the last payment failed; the connection resumes once the card is updated in the app.
- `duplicate_run` — see the section above.

Errors about the request itself — a revoked key, an expired or removed sign-in, a key whose team has no API access (no plan and no bought credits), a spent rate-limit budget — come back on the HTTP response before any tool runs. With the plugin's sign-in, a plan error comes back from the tool that needs credits or a plan instead, as `no_subscription`, `past_due` or `upgrade_required`; tell the user what it says and stop that step, unless it is the brief change described above. With the plugin, an expired or removed sign-in means the user runs `/mcp`, picks `terrads` and signs in again; there is no key to check. The full list of codes is the reference page at https://terrads.com/docs/errors.

## Updating

Tell the user they can update with `/plugin marketplace update terrads` then `/plugin update terrads@terrads`, or `npx skills update` where the skill was installed with `npx skills add`.
