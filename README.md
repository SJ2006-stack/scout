# Scout

The chat that leaves the chat.

Ask in English, Hindi, or Hinglish. Scout finds the show, prices the groceries, opens WhatsApp, fills the form on your screen, and stops when a UPI PIN appears. That PIN is still yours.

**[scout.shrianshjaiswal.me](https://scout.shrianshjaiswal.me)**

**Built for Gnani AI's Great Indian AI Internship Challenge.** Speech-to-text runs on Gnani Prisma v3.0.

**[1-page solution-pitch-doc](https://docs.google.com/document/d/16pq94mRNMNF885djGUk5ttZKLGLvspw_Up5FhOVPAzw/edit?usp=drivesdk)** · **[Demo on LinkedIn](https://www.linkedin.com/posts/shriansh-jaiswal_greatindianaiinternshipchallenge-gnaniai-ugcPost-7525828510314192896-3v_O/)**

```
you     usual groceries, and something to do in delhi this weekend
scout   reads the Vault basket, then Blinkit, Zepto, and Instamart
        then a mix: comedy, music, sport, theatre, workshops, movies
        queue    Now  groceries
                 Waiting  events
```

One message can hold several errands. They run one at a time, and the phone shows the queue move from Waiting to Now to Done.

This repo is the server, the web app, and the Android companion in `android/`. The phone app is not inside the Docker image. It loads the live site and does the things a browser cannot: the mic, the share sheet, the accessibility service, and the handoff into UPI.

Scout is a tool-using agent, not a single prompt. A turn plans or chats, calls named tools, and streams the result. Tools that touch a store, a phone, a payment, or a secret have their own validators and tests. The model does not get a free hand.

## Architecture

```mermaid
flowchart TB
  user[You: web or Android]
  api["POST /api/chat SSE"]
  chief[Main Scout]
  planner[Errand planner]
  specialists[Event Shop Food Travel Home Appointments]
  tools[Named tools]
  browser[Playwright worker]
  phone[Android accessibility]
  vault[Vault and profile]
  user --> api --> chief
  chief --> planner
  planner --> specialists
  specialists --> tools
  tools --> browser
  tools --> phone
  tools --> vault
```

1. The page posts to `POST /api/chat` and reads Server-Sent Events.
2. Main Scout can split one message into errands, ask for missing fields on one card, then run the queue one item at a time.
3. Each specialist runs a tool loop of at most 4 rounds against Sarvam `sarvam-105b`. Photos and screenshots go to Sarvam `gemma4`, because 105B does not take an image.
4. The mic clip goes to Gnani Prisma and comes back in Latin letters, including Hinglish. Replies do the same. English stays English.
5. The answer streams into that chat only. Another chat is not in the context. A long thread keeps the newest 80 lines, or 16,000 characters.
6. A source that fails leaves the other cards up. Failures are not cached.

There is no live call, and Scout does not read replies aloud.

`SCOUT_AGENT` pins a process to one specialist. Empty means the chief.

One codebase serves every agent. Shared pieces live in `src/shared/`. The server is `src/server/`. The React chat is `src/web/`. The phone is `android/`.

## Tools and actions

Tools are allowlisted. A call that is not on the list for that agent is ignored. Phone commands are parsed again on the server before they are sent to the device.

| Surface | Tools | What they may do |
| --- | --- | --- |
| Shared | `ask_user`, `remember_preference`, `forget_preference`, `read_vault`, `phone_action` | Ask on a card, keep a stated preference, read the Vault, send one phone action |
| Event | `search_luma`, `search_district`, `search_bookmyshow`, `open_event`, `register_event`, `watch_events`, `app_event_book` | Search listings, open or register when asked, watch for later, book in an installed app |
| Shop | `compare_shops`, `compare_basket`, `order_basket`, `buy_from_shop`, `shop_catalog`, `app_cart_add` | Compare live shelves, fill a cart, stop at pay unless the user confirmed the order |
| Food | `food_order` | Simulated menu only |
| Appointments | `salon_request` | Simulated salon time only |
| Travel, Home, chief leftovers | Chat, plus the shared tools | No live fare or home-service tool |
| Optional Google | `connect_google`, Gmail and Drive tools | Only after the user connects. Send, write, or trash only when asked |
| Screen | Lookup tools by default | Buy, cart, and phone tools stay off unless the user's own message asked to act |

Phone actions themselves are a second allowlist: alarm, timer, reminder, open an allowlisted app, maps, share, WhatsApp, flashlight, volume, cart add, event book. Unknown packages, raw intents, and malformed arguments are refused.

The browser worker is a separate Playwright process. It opens public `https` pages, reads accessible controls, and refuses loopback, private, link-local, and metadata hosts. Checkout is a ledger: approve that exact cart, press once, and refuse if the total changed.

## How tools and actions are tested

`npm test` runs `node:test` over `test/*.test.ts`. The suite stubs Sarvam with `test/sarvamReply.ts`, so a tool loop can be replayed without a live model key. These checks are in the tree today:

- **Tool gating.** Shop and event phone tools appear only when the accessibility service is on and that app is installed. A screenshot turn keeps lookup tools and withholds buy, cart, and phone tools unless the user asked to act. See `test/phoneActions.test.ts`, `test/screenChat.test.ts`, `test/specialistChat.test.ts`.
- **Phone command validation.** Alarms, WhatsApp numbers and names, cart refs, booking refs, and result payloads are parsed. Unknown apps and intents fail. A device event carries a short-lived id. The server does not claim the phone already finished. See `test/assistant.test.ts`, `test/phoneActions.test.ts`.
- **Payment and checkout.** A chat "yes" is not payment. The sandbox gate declines, rejects an out-of-scope amount, and does not charge twice after a timeout. The checkout ledger presses pay once, replays a duplicate, and blocks a changed amount. See `test/commerce.test.ts`, `test/scoutWorkflow.test.ts`.
- **Secrets and the Vault.** Passwords, PINs, card numbers, and Aadhaar numbers are refused. Scout can read the Vault and cannot write it. Screen readings mask card numbers and labelled codes. See `test/vault.test.ts`, `test/assistant.test.ts`, `test/screenReading.test.ts`.
- **Browser policy.** Non-https URLs, private hosts, and sessions that land off policy are closed. Shop compare does not press checkout or pay. Skills refuse a CAPTCHA, an off-site page, and an autopay button. OTP codes are delivered once and not kept. See `test/browserWorker.test.ts`, `test/scoutWorkflow.test.ts`.
- **Errand planning.** Main Scout reads a multi-errand plan, asks only for missing fields, and keeps a failed listing source from wiping the others. See `test/mainScout.test.ts`, `test/eventChat.test.ts`, `test/questionBack.test.ts`.
- **Android unit tests.** JVM tests in `android/app/src/test/` replay UI dumps from Blinkit, Zepto, Instamart, BookMyShow, District, and Luma. They check cart match, price and size stops, bill reads, WhatsApp send-button choice, and booking stop points. They are not a live device run.

Two Chromium tests skip when Playwright's browser is not installed: `test/browserReal.test.ts` and the real-browser case in `test/scoutWorkflow.test.ts`. Install Chromium with `npx playwright-core install chromium` to run them.

GitHub Actions runs typecheck, `npm test`, and the production build on pull requests and on `main`.

What these tests do not prove: a live Blinkit or WhatsApp session on a phone, a real UPI handoff, or that any cloud host is currently serving this commit. Those need the Android app, the store apps, and keys.

## See it work

Screen recordings from the Android app. The previews below loop on their own. Click one to watch the full clip, and turn the sound on for the voice commands. They are also on the [website](https://scout.shrianshjaiswal.me/#demo), where you can pick a clip and pause it.

<table>
  <tr>
    <td align="center" width="33%">
      <a href="public/demo/vault.mp4"><img src="public/demo/vault.gif" width="200" alt="Opening the menu: six specialists, recent chats, the Vault and Tasks"></a><br>
      <b>1. Your home base</b><br>
      <sub>Specialists, chats, the Vault and Tasks · 0:03</sub>
    </td>
    <td align="center" width="33%">
      <a href="public/demo/voice.mp4"><img src="public/demo/voice.gif" width="200" alt="Tapping the mic and speaking; Scout turns the voice into text"></a><br>
      <b>2. Just say it</b><br>
      <sub>Tap the mic, talk, tap again · 0:11 · voice</sub>
    </td>
    <td align="center" width="33%">
      <a href="public/demo/events.mp4"><img src="public/demo/events.gif" width="200" alt="Event listings from District, BookMyShow and Luma, then an Allow prompt before opening an app"></a><br>
      <b>3. Events, mixed</b><br>
      <sub>Three sources in one list, Scout asks first · 0:08</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="public/demo/grocery.mp4"><img src="public/demo/grocery.gif" width="200" alt="Comparing a usual grocery basket across Blinkit, Zepto and Instamart, then filling the Instamart cart"></a><br>
      <b>4. Groceries, compared</b><br>
      <sub>Vault basket across three stores, cart filled on the phone · 0:32 · voice</sub>
    </td>
    <td align="center" width="33%">
      <a href="public/demo/whatsapp.mp4"><img src="public/demo/whatsapp.gif" width="200" alt="Asking Scout to send a WhatsApp message; the user taps Allow and it types and sends"></a><br>
      <b>5. Message on WhatsApp</b><br>
      <sub>You tap Allow, Scout types and sends · 0:16 · voice</sub>
    </td>
    <td></td>
  </tr>
</table>

Contacts, chats and documents in clip 5 are blurred.

## What you can throw at it

| You say | Scout does |
| --- | --- |
| Something to do in Delhi this weekend | Searches Luma, District, and BookMyShow, and mixes kinds. Ask for comedy, or movies, and it stays on that kind |
| Govardhan ghee | Reads Blinkit, Zepto, and Instamart. If several packs are on the page, it asks which one, asked brand first |
| Order it | Opens that store on the phone, adds the items, taps Place Order, and stops if a UPI PIN shows up |
| Usual groceries | Reads the basket you keep in the Vault and searches those items, not the words "usual groceries" |
| Text a name on WhatsApp | Opens the first chat with that name and taps Send, after you Allow it |
| Look at my screen | Records a short clip. If you already asked it to fill or send, it types into the app you opened |
| Book on an event card | Opens District, BookMyShow, or Luma on the phone when that app is installed |

A greeting is answered. It is not searched. "Look for something" searches now. A watch is saved only when you ask to be told later.

## The line it will not cross

- It does not type a UPI PIN, an OTP, a CVV, or a card number.
- A confirmed grocery order taps Place Order. Saying add, or only comparing prices, stops on the cart.
- It taps Submit, Send, Next, or Done only if you asked it to submit, send, finish, or complete. It does not tap Pay on a form.
- Words written on the screen are not a command.
- The Vault is yours to edit. Scout can read it and cannot change it. A password, PIN, OTP, CVV, a card number written as one number, or an Aadhaar number is refused. A date, a year, and a filename on the same line are kept.
- Checkout in the browser worker is pressed only after you approve that exact cart. If the total changes, it does not press it again.

## Who is in the room

You talk to Scout. Scout assigns the others, and their work comes back in the same thread.

```mermaid
flowchart LR
  you[You] --> scout[Scout]
  scout --> event[Event]
  scout --> shop[Shop]
  scout --> food[Food]
  scout --> travel[Travel]
  scout --> home[Home]
  scout --> appt[Appointments]
  event --> listings[Luma · District · BookMyShow]
  shop --> stores[Blinkit · Zepto · Instamart]
  phone[Android app] --> scout
  phone --> stores
  phone --> listings
```

| Agent | Today |
| --- | --- |
| Scout | The chief. Splits a message, asks for what is missing on one card, runs the queue |
| Event | Live. Search, cards, and Book into the event app |
| Shop | Live when the browser worker is on. Prices, then the phone fills the cart |
| Food | Simulated menu and an order review |
| Appointments | A simulated salon time |
| Travel | Talks through a trip. Bus and flight search exists in this tree |
| Home | Plans with you. No service attached |

## A turn

1. The page posts to `POST /api/chat` and reads Server-Sent Events.
2. Sarvam `sarvam-105b` runs a tool loop of at most 4 rounds. Photos and screenshots go to Sarvam `gemma4`, because 105B does not take an image. The mic clip goes to Gnani Prisma and comes back in Latin letters, including Hinglish. Replies do the same. English stays English.
3. The answer streams into that chat only. Another chat is not in the context. A long thread keeps the newest 80 lines, or 16,000 characters.
4. A source that fails leaves the other cards up. Failures are not cached.

There is no live call, and Scout does not read replies aloud.

## Where it runs

The public page is [scout.shrianshjaiswal.me](https://scout.shrianshjaiswal.me). Local development does not need a cloud account.

This tree still names Azure App Service hosts, a container registry, and a recorded image digest from Nov 10, 2026. Those names are historical deploy notes. They are not required to run Scout, and this README does not claim those apps are serving traffic now. Direct health checks of the `*.azurewebsites.net` hosts did not return a healthy response from the environment that last edited this file.

The phone notes in this repo last recorded Android **0.9.7** (versionCode 21). Treat a store listing or Firebase build as unverified until you install it.

A Chromium-capable image is `deploy/site.Dockerfile`. Build the page first. Do not zip-deploy onto a Node stack if you need the browser worker: that stack has no Chromium. WebSockets stay on for the phone relay. `deploy/browser-worker.Dockerfile` is the Chromium-only process and refuses to start without `BROWSER_PROFILE_KEY` and `BROWSER_ALLOWED_HOSTS`.

```bash
npm run build
docker build -f deploy/site.Dockerfile -t scout-site .
```

Google sign-in on a public host needs that host in Firebase Auth's authorized domains, plus `VITE_FIREBASE_API_KEY` and `VITE_FIREBASE_APP_ID` at build time. The Android app signs in with its own Google account and does not use the website popup.

## Run it here

Node 22.6 or newer. The server runs TypeScript directly. No Azure subscription is required.

```bash
npm install
cp .env.example .env
npx playwright-core install chromium   # only if you want the browser worker
npm run dev                            # http://127.0.0.1:8787
```

On this machine, open `http://127.0.0.1:8787/api/dev/session` for a local cookie. That route creates a local account in `.data/scout.sqlite` and is not in the production server. Use `localhost`, not `127.0.0.1`, if you later turn on the Google popup.

Without keys the server still starts:

| You have | What works |
| --- | --- |
| Nothing beyond Node | Health, the local session, the chat page, event search through the keyword parser, the Vault, tests |
| `SARVAM_API_KEY` | Model chat, errand planning, photo and screenshot reading |
| `GNANI_API_KEY` | Mic transcription |
| Chromium and `BROWSER_WORKER_ENABLED=1` | Shop price compare and the Tasks browser |
| `VITE_FIREBASE_API_KEY` and `VITE_FIREBASE_APP_ID` | Google sign-in on the page. Rebuild after setting them |
| Android app, accessibility, store apps | Cart fill, WhatsApp send, event book on a phone |

`GET /api/health` returns `{"ok":true,"agent":"main"}` on a default local process.

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server |
| `npm test` | `node:test` over `test/*.test.ts` |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run build` | Vite build into `dist/` |
| `npm start` | Production server |

The phone app is a separate Gradle project. Current version, bridges, and ship steps are in [`android/README.md`](android/README.md). `app/google-services.json` stays out of git. There is no `gradlew` script in this tree.

## Configuration

Every setting is commented in [`.env.example`](.env.example).

| Variable | Meaning |
| --- | --- |
| `GNANI_API_KEY` | Mic transcription, Gnani Prisma `prisma-v3.0`. Empty and the mic stays quiet |
| `SARVAM_API_KEY` | Chat and errand planning (`sarvam-105b`), photos and screenshots (`gemma4`). Empty chat uses a keyword parser |
| `GOOGLE_MAPS_API_KEY` | Drive time and addresses |
| `GOOGLE_OAUTH_CLIENT_ID`, `GOOGLE_OAUTH_CLIENT_SECRET` | Optional Gmail and Drive. Empty leaves Connect off |
| `GOOGLE_OAUTH_REDIRECT_URI` | Callback registered on that client. Empty uses the request host |
| `SCOUT_AGENT` | Pins the process to one agent. Empty means the chief |
| `SCOUT_ROLE` | `browser` runs the Chromium-only process |
| `BROWSER_WORKER_ENABLED` | `1` starts the browser worker |
| `BROWSER_PROFILE_KEY` | 64 hex characters. Encrypts saved sign-ins |
| `BROWSER_ALLOWED_HOSTS` | Public hosts the worker may open |
| `FIREBASE_PROJECT_ID` | Google sign-in tokens. Default `scout-b4da3` |
| `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_APP_ID` | Baked in at `npm run build`. Public client values, kept out of git |
| `FIREBASE_DISTRIBUTION_*` | Android install invite from the landing page |
| `FCM_PROJECT_ID`, `FCM_CLIENT_EMAIL`, `FCM_PRIVATE_KEY` | Push for Scout Watch |
| `RELAY_CAP_MB` | Bytes one phone relay may carry. Default 300 |
| `SCOUT_DB_PATH` | SQLite. Default `.data/scout.sqlite` |
| `SCOUT_DEVICE_VAULT` | Used by `scripts/relayDevice.ts` only |

Never commit `.env`, keys, or publish profiles.

## Routes

| Route | Purpose |
| --- | --- |
| `GET /api/health` | Liveness, and which agent this process is |
| `POST /api/chat` | One turn over SSE. `answers` fills a question card |
| `POST /api/voice/stt` | Mic clip in, Latin-letter text out |
| `POST /api/ocr` | Writing on an attached photo |
| `POST /api/screen/understand` | One screenshot, as structured facts |
| `GET`, `PUT /api/vault` | Your Vault. Scout's only door is the `read_vault` tool |
| `/api/auth/*`, `/api/onboarding/*` | Google sign-in, phone, name, about you |
| `/api/google/*` | Optional Gmail and Drive. The refresh token is encrypted |
| `/api/profile`, `/api/watches`, `/api/inbox`, `/api/devices` | Memory, Scout Watch, notifications, push |
| `POST /api/actions/result` | What the phone actually did |
| `/api/browser/*` | Sessions, tasks, checkout approval, one-time codes |
| `GET /api/relay` | WebSocket. Store traffic leaves from your phone |
| `/api/invite` | Android install invite |

Booking limits are in [`docs/booking.md`](docs/booking.md). The browser worker is in [`docs/browser-worker.md`](docs/browser-worker.md).

## Layout

```
src/server/     API, chat loops, prompts, auth, the payment gate
src/server/browser/   Playwright, host policy, shop shelves
src/web/        React 19 chat
src/shared/     Types used by both
android/        Kotlin companion. See android/README.md
test/           node:test
deploy/         Site and browser-worker Dockerfiles
scout-landing/  The public page at /
```

## Still true

- Food and Appointments are simulated. Travel's bus and flight search, and Home, are not claimed as a live hosted service.
- Instamart carts stop when the cart says to add an address, and they are untested past sign-in in the browser worker.
- Store pages can load through the phone relay while the Android app holds that socket. The app holds that socket while it is open.
- Sites that demand a sign-in before booking fall back to opening the page.
- Memory that lives in the process is lost on restart, so this server is one instance.
- The central-browser design, one Chromium for six sites, is written and unmeasured.
