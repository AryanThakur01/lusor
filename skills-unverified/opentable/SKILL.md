---
name: opentable
description: "Search restaurants by city or cuisine, set party size and time, apply filters, read menus and reviews, and reach reservation confirmation in the OpenTable Android app."
keywords: [opentable, restaurant, dining, reservation, table, booking, menu, reviews, filters]
platform: android
app_package: com.opentable
---

# OpenTable

## Launch and permissions
- Open with `phone_open({app: "com.opentable"})` and wait 3 to 4 seconds for the splash screen to clear (`seq` may initially report no elements).
- On first launch, tap `Next` on the onboarding screen.
- On the Android location permission dialog, tap `Don’t allow` (note the curly apostrophe in `Don’t allow`) unless the user explicitly asks to use current GPS location. If location is not granted, ask the user for a city or neighborhood instead of guessing.
- On the notification permission dialog, tap `Don’t allow` unless the user explicitly asks for alerts.

## Search, city selection, party size and time
- The Search tab loads a map and a half-expanded bottom sheet asynchronously. Target stable resource IDs (`search_results_header_field`, `search_results_dtp_pill`, `search_results_header_contextual_all`) rather than early snapshot refs to avoid `stale_ref` shifts while pins load.
- The bottom bar holds `Home`, `Search`, `Rewards` and `Profile`. Browsing, filtering and checking time slots work signed out.
- To change city or neighborhood, tap `search_results_header_field`, wait for the soft keyboard to settle, tap `location_input_wrapper`, type the city, and select the matching autocomplete row. Confirm the `"See tables available for ...?"` modal with `YES` if prompted.
- To change party size or time, tap `search_results_dtp_pill` (labeled like `2 • Tonight at 7:00 PM`) to open `bottom_sheet_dtp`, pick a party size from `party_size_horizontal_scroll_view` (`radio "1"` through `radio "7"`), adjust date or time, and tap `Done`.

## Filtering results
- Quick filter chips sit in `search_results_header_contextual_recycler` (for example `Romantic`, `Italian`, `Brunch`, `Mexican`, `Pizza`). Tap a chip by label to filter, or tap `Clear filters` to reset.
- For nested filters (`Sort`, `Distance`, `Price`, `Neighborhood`, `Offers`, `Seating Options`), tap `search_results_header_contextual_all`. Every selection updates the footer count (`Apply (1)`, `Apply (2)`) and invalidates prior snapshot refs, so target subsequent filter rows by label or take a fresh snapshot between taps.
- Restaurant names appear both as map pins and as cards inside `search_results_recycler_view`. Target the card inside `search_results_recycler_view` rather than a generic text match so you do not tap an occluded map pin.
- Some filtered cards show `Tap to see availability` instead of inline slots, and unavailable inline slots render as `timeslot_empty`. Only tap slots with an explicit time label such as `5:00 PM` or `9:30 PM`.

## Restaurant profile, menus, reviews and booking gate
- Opening a restaurant card shows rating, review count, price tier (for example `$50 and over`), cuisine, address, `Favorite`, `Share`, `rest_profile_dtp`, available time slots, `Notify me` and `View full availability`.
- Off-network restaurants show `Call restaurant` and `Email me when available` instead of time slots, followed by nearby recommended restaurants with slots.
- Scrolling down reveals AI Q&A prompts (`Ask a question`), popular dishes (`dishes_list`), `See full menu`, and `review_header_summary` (`Food`, `Service`, `Ambiance`, `Noise`).
- Note that `See full menu` opens an in-app web screen with unlabeled nodes in the Android accessibility tree; use `phone press back` to return to the native profile if the menu screen cannot be parsed.
- Tapping an available time slot opens the `Select your seating option` bottom sheet (for example `Standard` or `Cancel`).
- Selecting a seating option advances to `Enter your phone number` (`phone_input_field` or `Use email instead`) when signed out, or the final reservation confirmation screen when signed in.
- Always stop at the phone/email verification or final reservation confirmation screen. Never enter synthetic contact details, never bypass OTP or sign-in, and never complete a reservation without explicit user confirmation.
