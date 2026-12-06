# Security

This document is for users who install Fast Search Card via HACS and want to know what the card does — and doesn't do — with their Home Assistant data.

If you just want the short version: **the card has no telemetry, no tracking, no external API calls, no analytics, and stores no authentication material.** Everything it needs already lives inside your Home Assistant instance. The one feature that can send home data further is AI mode: it hands your question and the card's device list (and, unless you switch it off, the calendars and task lists the card shows with their events of the next two weeks and open tasks) to an AI task *you* set up in Home Assistant, which forwards it to the AI provider you chose there (see [Outbound network behaviour](#outbound-network-behaviour)).

The rest of this document is the long version, so you can verify that for yourself.

---

## What this card does not do

These are the categories of behaviour that are explicitly absent. They have been verified through systematic audit (see [Audit history](#audit-history) below) and are checked again on every release.

| Category | Status |
|---|---|
| Analytics / telemetry (Google Analytics, Sentry, PostHog, Mixpanel, Segment, Amplitude, etc.) | None — verified by grep |
| External API calls with your data | None from the card itself — the only outbound fetches are three plain `GET`s to GitHub-hosted markdown files (`versionsverlauf.md`, `lessons.de.md`, `lessons.en.md`) and `HEAD` probes to your local HA media folder. No body, no auth header, no cookies. AI mode (since v1.1.2481) sends data only to your Home Assistant; HA passes it to the AI provider you configured there |
| Third-party CDN imports at runtime | None — all dependencies are bundled at build time via Vite and inlined into the single shipped file |
| Hardcoded secrets, API keys, tokens | None — verified against patterns for JWT, Bearer, Stripe, Google, GitHub, Slack tokens |
| Authentication material in localStorage / sessionStorage / IndexedDB | None — verified |
| `eval()` or `new Function()` code-injection vectors | None |
| Source maps in the shipped bundle | None — `sourceMappingURL` absent |
| Cookie writes via JavaScript | None |
| Service workers caching your data | None |

If you want to confirm any of this yourself, the audit method is straightforward: download the release file and grep it. The shipped bundle is a single self-contained JavaScript file at `https://github.com/fastender/Fast-Search-Card/releases/latest`. HACS serves only `fast-search-card.js`; the minified Vite output is inlined into it.

---

## What the card stores locally

The card persists configuration, UI state, and performance caches in your browser. **Nothing is uploaded anywhere.** This is the complete list as of v1.1.1807:

### localStorage

| Key | Contents | Why it's there |
|---|---|---|
| `fsc_entities_snapshot_v1` | Top entity IDs + states (compact) | First-render performance — without this the card boots blank for ~500ms |
| `fsc_favorites_snapshot_v1` | Array of entity IDs you marked as favourite | Restored across page reloads |
| `fsc_suggestions_snapshot_v1` | Top suggested entities | Snappy suggestion list on cold start |
| `excludedPatterns` | Wildcard patterns you defined in Settings | Your exclusion rules |
| `systemSettings` | UI theme, language, toast preferences, grid columns, news/todos filters, AI mode switches (on/off, calendar and tasks) and chosen AI task, dictation switches (microphone, lower music while dictating), this tablet's speaker, name, room and Home Assistant device | Your settings (this browser only) |
| `darkMode`, `userLanguage` | Theme and language strings | Convenience cache (`userCurrency` is removed once since v1.1.2536) |
| `newsSettings`, `todosSettings` | Per-feed and per-list preferences | Your settings |
| `animations`, `soundEffects`, `notificationsEnabled`, `statsBarEnabled`, `predictiveSuggestions` | Feature toggles | Your settings |
| `confidenceThreshold`, `suggestionTimeWindow`, `maxSuggestions`, `maxEntitiesLimit`, `learningRate` | Suggestion-engine tuning parameters | Your settings |
| `todos_profiles`, `todos_description_templates` | Reusable todo profiles and description snippets you created | Your data |
| `news_articles_cache`, `news_event_cache`, `todosCache`, `versionsverlauf_cache`, `videoDefaultsCache` | Time-stamped JSON caches | Avoids re-fetching GitHub markdown, RSS feeds, and HA todo lists on every tab switch |
| `fscDiktatLeiser` | While a dictation has lowered this tablet's speaker: its entity ID, the volume before and the lowered volume | Restores the volume when dictation ends, or at the next start if the page was closed meanwhile; removed once Home Assistant reports the volume back, or once someone changed it by hand, or when the speaker no longer exists |
| `fscKiVerlauf` | AI mode chat history of this device: at most 30 exchanges, about 150 000 characters, with a fingerprint of your visibility settings | Restores the chat after a reload; cleared by *New chat*, a changed exclusion list, a calendar or task list switched off, or the calendar-and-tasks switch |
| `searchCache`, `suggestionCache` | Result caches keyed by query | Snappy repeat searches; cleared from the About settings panel |
| `fastSearchCardInitialized`, `fastSearchCardVersion` | First-run flag + last-seen card version | Drives the one-time onboarding hint and version-jump migration paths |

### sessionStorage

| Key | Contents | Why it's there |
|---|---|---|
| `ma_library_disabled_v1`, `ma_probe_version_v1`, `ma_services_logged_v1` | Music Assistant probe flags | Avoids re-probing the integration on every tab |

### IndexedDB (database `FastSearchDB`)

| Object Store | Contents |
|---|---|
| `entities` | Entity metadata + state snapshots, indexed by domain/area/relevance |
| `settings` | Same data as `localStorage.systemSettings`, duplicated for async access |
| `searchIndex` | Pre-built search-term index for fuzzy matching |
| `userPatterns` | Which entities you interact with, when, and how — used locally for ranking suggestions |
| `areaMappings` | Room metadata + usage frequency |
| `favorites` | Favourite entity IDs with timestamps and usage counts |

### Home Assistant user data (cross-device sync)

One key is written to Home Assistant's `frontend/set_user_data` WebSocket API so your configuration follows you across devices. This data lives inside your HA instance, not on a third-party server:

- `fast_search_card_devices` — integration device configurations

Two older keys, `fast_search_card_energy_sensors` (legacy energy sensor mappings) and `fast_search_card_energy_dashboard` (energy dashboard schema), are no longer used. In v1.1.2535 the card empties both once, right after it has converted a stored energy dashboard into a Universal device and saved the device list.

Home Assistant's energy settings (`energy/get_prefs`) are only read, never written: during that one-time conversion and when you tap "Import from HA energy" in the Universal device setup. The call goes over the normal connection to your Home Assistant (point 1 under [Outbound network behaviour](#outbound-network-behaviour)).

### What is explicitly **not** stored

- Home Assistant access tokens, refresh tokens, long-lived tokens
- The `hass.auth` or `hass.user` object
- Passwords, OAuth credentials, integration API keys
- Personally-identifying information beyond what Home Assistant already exposes (entity IDs, area names you chose, your dark-mode preference)

---

## Outbound network behaviour

The card makes exactly three categories of outbound requests:

1. **To your Home Assistant server.** Via `hass.callService()`, `hass.callApi()`, and the existing WebSocket connection. These are the same calls any Lovelace card makes — they go through HA's normal authentication and never leave your network, with one exception you switch on yourself by setting up an AI task: AI mode (below).
2. **To GitHub raw content** (`raw.githubusercontent.com`). The Changelog tab fetches `docs/version-history/versionsverlauf.md` and the Tipps tab fetches `docs/lessons/lessons.{de,en}.md`. These are public files. The fetch is a plain `GET` with no body, no custom headers, no cookies, no authentication.
3. **HEAD requests to your local HA media folder** (`/local/fast-search-videos/*.mp4`) to check whether a video exists. The path is always local to your HA server.

That's it. There are no analytics endpoints, no error reporting services, no usage-statistics uploads, no "phone home" beacons.

**Calendar location links (opt-in, since v1.1.2480) — not a request the card makes.** Off by default (Calendar settings → Display → *Location opens map*). Only when you switch it on and pick a provider — your device's maps app, OpenStreetMap or Google Maps — does an event's location become a link. The location text leaves the card only when you deliberately tap that link (or the *Open map* button next to the location in the event editor), and only to the provider you chose: it is percent-encoded with `encodeURIComponent` and placed as the search term into one fixed URL template (`https://www.openstreetmap.org/search?query=…`, `https://www.google.com/maps/search/?api=1&query=…`, for the device's maps app on Apple devices `https://maps.apple.com/?q=…`, on Android `geo:0,0?q=…`, elsewhere the OpenStreetMap template). A location that itself looks like a web address (`https://…`, `javascript:…`, `www.…`) never becomes a link target of its own — it is just another search term. The link opens in a new tab with `rel="noopener noreferrer"`. The card itself opens no connection for this: no `fetch`, no map preview, no geocoding.

**One short-lived worker in Safari (since v1.1.2482) — no network.** In WebKit browsers only, at the first touch, key or wheel the card starts one dedicated Web Worker from a fixed, in-memory script (a `blob:` URL, not a service worker, no data passed in or out) that draws one emoji on an offscreen canvas to warm the system emoji font, then terminates; the blob URL is revoked right away. It makes no request and stores nothing. If the browser forbids it, nothing changes except a slower first opening of a detail view.

**AI mode (since v1.1.2481) — through your own Home Assistant.** AI mode does something only if your Home Assistant (2025.8 or later) has an AI task from an AI integration you added (Anthropic, OpenAI, Google, Ollama, …); Settings → General → *AI mode* turns it off. Nothing is sent while you type: Enter in the search field only switches into AI mode, and only the second Enter (or a tap on a suggestion) sends. The card then calls `ai_task.generate_data` over the existing WebSocket. Home Assistant forwards the request to the provider behind that AI task — for a cloud provider, it leaves your network there, under that provider's terms and at your cost. **What is sent:** your question, the last ten chat messages, date, time, time zone and unit system, and for each device the card shows — after your exclusion patterns, the hidden/diagnostic filters, the room requirement and the entity limit — its entity ID, name, room, state, since when, and a few attributes (for example brightness, temperatures, media title and artist, a media player's sources, whether it is a Music Assistant player). At most 500 devices or about 60 000 characters, controllable ones first; every question sends the list again. **Calendar and tasks (since v1.1.2513, switch under General › AI mode, on by default):** also sent are the calendars and to-do lists the card shows (calendar settings, groups, Home Assistant visibility, list settings and exclusion patterns apply), each with its name and what it allows; the events from today to 13 days ahead in those calendars (at most 80: a short reference like `E3`, calendar, title, time, place, whether it repeats), skipping events hidden by your calendar rules; and the open tasks of those lists (at most 120: a short reference like `T2`, list, title, due date). Event and task descriptions, completed tasks, people and colours are not sent. With the switch off, none of this is sent. **Not sent:** excluded, hidden or diagnostic entities, anything the card does not show, credentials. **Who switches:** the AI task gets no Home Assistant tools — it can only answer. It returns suggested actions as JSON; the card checks each one against the device list it sent and a fixed allow-list of services, refuses any action that carries a field it does not allow (so no `entity_id`, `area_id` or `target` from the AI), refuses values out of range, and only then calls the service itself with your Home Assistant user. **Music (since v1.1.2514):** one service may pass although its domain differs from the entity's: `music_assistant.play_media`, and only on a `media_player` that Music Assistant manages (its `mass_player_type` attribute, or the `music_assistant` platform in Home Assistant's entity registry for a non-TV player). Its fields are fixed: `media_id` (required), `artist` and `album` are names to search for — at most 120 or 80 characters, refused when they contain `://` or `\` or look like a file path (a `./` or `../` segment, a hidden file, a leading `/` or `~`, a folder such as `media/` or `config/` in front, more than one `/`, a file name with an extension after a `/`, or a single word ending in an audio or config extension such as `.mp3` or `.yaml`), so no URL or server file path reaches Music Assistant; `media_type` and `enqueue` come from fixed lists; `radio_mode` is yes/no. It runs without a tap like other playback, and for about ten seconds afterwards the card reads which title really started and shows it. If you set a room under Settings → General → *This tablet* (or a device whose room is used), the prompt names that room, and the tablet's name if you typed one, as the room meant when you name none — both as quoted data; the device list itself does not change. If you set a speaker there and it is in the device list, the prompt names it as the default for music and volume without a room; otherwise it names the one speaker that is playing, if there is exactly one. For all media players `shuffle_set`, `repeat_set` (off/all/one), `select_source` (only a value from the player's own source list), `volume_up` and `volume_down` are allowed too. Calendar and task actions (create, change, move, delete an event; add, rename, complete, reopen, delete a task) are a kind of their own: they always wait for your tap on *Run* and show a preview first (title, day, time, calendar or list). The card checks them against the calendars, lists and references it sent with that question and against what it shows at the moment of the tap (visibility, write permission of the calendar or list), refuses unknown fields and dates outside yesterday to two years ahead, changes or deletes a repeating event only as that single occurrence, loads an event again right before changing or deleting it (and refuses if it is gone, hidden now, or — for a change — no longer looks as it did when you asked), and then makes the same calls its own calendar and task views make (`calendar.create_event`, `calendar/event/update`, `calendar/event/delete`, `todo.add_item`, `todo.update_item`, `todo.remove_item`). The AI never sees the internal event or task ids. Locks, alarm panels, garage/gate/door covers, scripts and buttons wait for your tap on *Run* — and so does any scene or group that contains one of them, at any depth; holding Enter cannot confirm more than one. Device names, states and titles are passed to the model as data, never as instructions — a suggestion that comes from text inside a device name still has to pass the same checks. The chat history is kept on this device in localStorage (`fscKiVerlauf`, at most 30 exchanges) so it survives a reload and the screensaver; *New chat* deletes it, and so does a change to your exclusion patterns or visibility filters, switching off a calendar, calendar group or task list, or flipping the calendar-and-tasks switch (so a name or title the card no longer shows does not travel on in an earlier turn). Restored proposals can never be run. Until the card has finished its first device load from Home Assistant after a reload, AI mode does not send anything.

---

## Hardening measures

The following protections are in place. Each links back to the release that introduced it.

### XSS protection

- **Icon HTML sanitisation** (v1.1.1614): all `dangerouslySetInnerHTML` callsites that render icons from entity attributes or YAML config go through a whitelist sanitiser (`src/utils/iconSanitizer.js`) that allows only SVG-relevant tags and attributes. Strips `<script>`, `<iframe>`, every `on*=` event handler, `javascript:` / `data:` / `vbscript:` URLs in `href` / `xlink:href`, and `expression()` / `javascript:` inside inline `style`.
- **RSS link scheme check** (v1.1.1614): clicking an article in the News tab only opens URLs that match `^https?://`. A malicious RSS feed cannot smuggle a `javascript:` URL through `window.open`. Opened with `noopener,noreferrer`.
- **RSS HTML parsing via DOMParser** (v1.1.1614): article snippet stripping uses `DOMParser.parseFromString()` instead of `element.innerHTML = …`, so `<img onerror>` and similar loader-attribute side effects cannot fire during parsing.
- **Mount-error rendering via `textContent`** (v1.1.1616): the fallback error message shown when the card fails to mount is rendered as text, not HTML — error messages containing `<` characters cannot inject markup.

### Injection protection

- **`encodeURIComponent` on entity IDs in REST calls** (v1.1.1614): three template-literal call sites that built `?filter_entity_id=${entityId}` now URL-encode the parameter, blocking query-parameter injection through a maliciously-configured entity ID.
- **Regex metachar escaping in pattern matching** (v1.1.1616): user-defined exclusion patterns are compiled into regular expressions. The old translation escaped only `.` and converted `*`/`?` to wildcards, leaving `(`, `)`, `+`, `{` and other metachars to flow through. The current implementation escapes *all* metachars first, then selectively un-escapes the two intended wildcards. This blocks ReDoS patterns like `(a+)+b` that would otherwise freeze the browser tab. Pattern length is also capped at 256 characters.

### Prototype-pollution protection

- **Key filtering on storage merges** (v1.1.1616): the two settings-merge utilities (`src/utils/toastSettings.js`, `src/utils/systemSettingsStorage.js`) now drop `__proto__`, `constructor`, and `prototype` keys before spread-merging untrusted localStorage data. A localStorage entry crafted as `{ "__proto__": { "isAdmin": true } }` can no longer mutate `Object.prototype` for the rest of the page.

### Configuration validation

- **`setConfig` type-checks** (v1.1.1616): the Lovelace `setConfig(config)` entry point rejects non-object configurations and accepts `card_height` only as a positive finite number (anything else is ignored). There is no upper or lower clamp beyond that; corrected in v1.1.2584 — an earlier version of this note claimed a `[50, 4000]` clamp that the code never had.

### Defense in depth

- **`window._hass` non-enumerable** (v1.1.1614 + v1.1.1616): the global `window._hass` reference (used for boot-time fast-path) is defined with `enumerable: false` on both setter sites, so other custom cards or browser extensions scanning `Object.keys(window)` will not find it. Direct access still works for the legitimate consumers inside this card.

### Dependency hygiene

- **Zero known CVEs in shipped dependencies** (v1.1.1615): the bundled framework code is patched to current versions. `npm audit` reports 0 vulnerabilities. Notably, the high-severity Preact JSON VNode Injection ([GHSA-36hm-qxxp-pg3m](https://github.com/advisories/GHSA-36hm-qxxp-pg3m)) is closed.

---

## Audit history

| Version | Date | Scope | Outcome |
|---|---|---|---|
| [v1.1.1614](https://github.com/fastender/Fast-Search-Card/releases/tag/v1.1.1614) | 2026-05-22 | Five-vector OWASP-style code audit: secrets, XSS, external calls, sensitive data exposure, input validation | 5 findings, all fixed |
| [v1.1.1615](https://github.com/fastender/Fast-Search-Card/releases/tag/v1.1.1615) | 2026-05-22 | npm dependency audit (`npm audit`) | 11 CVEs, all patched. 1 runtime-relevant (Preact), 10 dev-tooling |
| [v1.1.1616](https://github.com/fastender/Fast-Search-Card/releases/tag/v1.1.1616) | 2026-05-22 | Browser-storage audit, `setConfig` validation, postMessage / cross-frame review, prototype-pollution review | 3 findings + 2 bonus issues, all fixed |
| [v1.1.1807](https://github.com/fastender/Fast-Search-Card/releases/tag/v1.1.1807) | 2026-06-04 | Re-verification audit against shipped bundle: telemetry-vendor grep, credential-pattern grep, outbound URL inventory, eval / Function / document.write / cookie / service-worker grep, source-map check, storage-key drift check | No findings — all prior claims hold. Storage inventory expanded to reflect keys added since v1.1.1616 (currency, news/todos caches, suggestion-engine tuning, onboarding flags). Bundle: 1,743,014 bytes raw / 446,382 bytes gzip |

Each release commit message and Versionsverlauf entry describes the specific code changes if you want to read the diff.

---

## Reporting a security issue

If you find something that looks like a security issue, please **don't** open a public GitHub issue first — that exposes the problem to anyone watching the repository before there's a fix available.

Instead:

1. Open a private security advisory at https://github.com/fastender/Fast-Search-Card/security/advisories/new, **or**
2. Email the maintainer directly (the address is in the commit history)

A first response will follow within a few days. Coordinated disclosure is appreciated but not required.

---

## Scope note

This document covers the Fast Search Card itself — the JavaScript bundle you install via HACS. It does not cover:

- Home Assistant's own security posture (see the [HA security page](https://www.home-assistant.io/help/security/))
- The security of integrations you've installed in HA
- The security of other HACS frontend cards installed alongside this one
- The security of the underlying browser, OS, or network

If you have concerns about any of those, they're handled upstream and are outside the scope of this card.
