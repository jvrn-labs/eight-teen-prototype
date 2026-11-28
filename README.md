# EIGHT TEEN · prototypes

Clickable prototypes of EIGHT TEEN, a verified, campus-only social app for Thai university students. There's no backend. Everything runs in the browser, and the data stays on the device.

**Link for testers:** https://jvrn-labs.github.io/eight-teen-prototype/

This link always opens the current test build. Right now that's **v2.3 A**. The older links testers already have, `/v2.1/` and `/v2.2/`, also open the current build.

**A/B test (from 27 Nov 2026):** v2.3 A and v2.3 B are the same app with a different home feed. Give testers either the root link (A) or the B link; each version keeps its own saved data.

## Versions

| Version | Link | What it is |
| --- | --- | --- |
| **v2.5** (for founder review, 28 Nov) | [/v2.5/](https://jvrn-labs.github.io/eight-teen-prototype/v2.5/) | Last round before development. **Bubble = activities:** a real map (OpenStreetMap) of bubbles; each bubble holds the activities students created at that place; open one to see time, place, creator and members, then join to enter its group chat (members-only, no member limit, chats with 30+ members start muted). Create an activity with name, icon, location and an optional date + start–end time (timed activities leave the map when they end; untimed ones stay until closed). Filters: now / today / no time; list view; "✋ I'm here" check-in in the chat. **Group chats:** create from Chat → + (pick people, name the group), rename, add people, mute, leave; the creator can remove members. **Location:** posts and activities take any place — search (Chula places + OpenStreetMap search), current GPS, or a dropped pin; with GPS the user chooses between exact coordinates and the nearest named place; everything opens in Google Maps. **Avatars:** upload your own photo in onboarding and the profile, or pick 2-letter initials on a colour or a character. **Round 2 (28 Nov):** Bubble is its own tab in a docked 5-item bar (หน้าแรก · บับเบิล · ＋ · แชท · ฉัน); notifications moved to a bell in the header; the centre ＋ creates an activity on Bubble and asks post-or-activity elsewhere; activities sit in a pull-up sheet over the map; thumb-only date/time picker (day pills, 30-min slots, duration chips, quick presets); chats send photos, GIFs, locations (mini map → Google Maps) and voice notes; nobody can add people to an activity — members get a DM invite card and join themselves; an off-campus banner brings the map back to Chula. **Round 3 (28 Nov):** floating pill tab bar, icon-only like Instagram/Threads (active tab = soft pill); ＋ always makes a post, and activities are created from the "＋ กิจกรรม" button in the Bubble header (or Chat → +); the activity list floats above the bar; longer activities: 1 day, 2 days, 3 days, 1 week, a weekend preset, or "pick end date" (end day + end time, up to 30 days). **Round 4 (28 Nov):** glass (glassmorphism) pill tab bar; the ⏰ daily-question button left the header (the question lives in the feed only); activity time is now free-form Start and End rows, each with a month calendar and an hour:minute wheel (5-min steps, like iOS/Google Calendar), shortcuts (now, this evening, tomorrow, this weekend, +30 min/+1/+2/+3 h), moving the start keeps the length, and the summary shows the total length. **Round 5 (28 Nov):** reply to a chat message (swipe right or long-press; the quote jumps back to the original); the Home header is just จุฬาฯ + bell (no feed label, no Hot/New); the comment box grows into a multi-line box like Facebook/Instagram (Return = new line on phones); the ＋ has the lime accent; text posts with 10 Facebook-style backgrounds; tap a photo (feed, post, chat) to view it full size, double-tap to zoom. The post sheet no longer offers to change name/photo or the faculty/year toggle; both live in the profile ("แก้โปรไฟล์"). **Round 6 (29 Nov):** one composer for every post, like Threads/X/Facebook: opens on text with the keyboard up; toolbar for camera, gallery, voice, text background and location; tap an attached photo to open the editor (filters, frames, stickers, blur, voice-over); Post is top-right and publishes immediately (no 'ready to post' sheet), then a 'View post' toast; the reach notice shows only until your first post; the name guard appears only when it finds a name; closing asks to save a draft, which reopens next time. Photo captions show on the post. **Sample posts (29 Nov):** the seed feed now shows every post type the composer makes — text on backgrounds (c1, c3, n1, t1–t4), long plain text (t5), text + voice (p2, t2), photo + typed caption (p1, p3, p5, p6, p10, p11, c2, c4), edited photos with filters/frames/stickers (p7, p9, c4, n2, p12), photo + voice (p6), voice only (p4, p8), and place or exact-GPS locations (p9). Existing testers' feeds are migrated once (their own posts are kept). |
| v2.4 A (for founder review) | [/v2.4a/](https://jvrn-labs.github.io/eight-teen-prototype/v2.4a/) | v2.3 A restyled as a Story-style frame (rounded media with space around it, author on top, actions in a bar below) + "all of Chula hears it": every post is guaranteed its first 300 viewers (new posts get every 3rd slot in Hot), a "👁 seen by" count on every post, a live 🚀 0→300 progress chip on your own post, a reach onboarding slide, a one-question survey ("where would you have posted this?"), the daily question as a post in the feed (4th item; skip it and it returns once 6 posts later, skip twice and it is gone for the day; ⏰ in the header always opens it). Co-founder round (27 Nov): no anonymous aliases (everyone sets a name + photo), tap a name for a profile page with a Direct Message button, a Chat tab, share posts to people in the app or to other apps, comments as a list under the post (Stories-style comment timeline removed), ATE is the only reaction (🔥 + "ATE" animation), ATE breakdown by faculty/year visible to the post owner only, posts are photo or voice (GIF only in comments), a 🫧 Bubble chip/tool instead of the location pin, one mute button on the post itself (none in voice players or the header), and replies to comments (post > comment > reply) that @tag and notify the person. The first-300 guarantee is no longer shown to users (no 🚀 chip, progress bar, toast, notification or survey); ranking still gives new posts their first audience behind the scenes. Comments can be typed: the comment bar is a text field with GIF and camera inside and a hold-to-talk mic (swaps to send while typing); names in typed comments are auto-hidden |
| v2.4 B (retired) | [/v2.4b/](https://jvrn-labs.github.io/eight-teen-prototype/v2.4b/) | Card feed dropped on 27 Nov 2026; the link now redirects to v2.4 A |
| **v2.3 A** (current) | [/v2.3a/](https://jvrn-labs.github.io/eight-teen-prototype/v2.3a/) | Full-bleed feed (one post per screen) + photo filters, frames and emoji stickers |
| **v2.3 B** | [/v2.3b/](https://jvrn-labs.github.io/eight-teen-prototype/v2.3b/) | Facebook-style card feed with text + voice posts first, plus the same photo filters and decorations |
| v2.2 | [/archive/v2.2/](https://jvrn-labs.github.io/eight-teen-prototype/archive/v2.2/) | User-testing round 1 fixes: speech-bubble comments, photo + voice, name or anonymous, one-tap poll and GIF answers, "same here" with faculty/year breakdown |
| v2.1 | [/archive/v2.1/](https://jvrn-labs.github.io/eight-teen-prototype/archive/v2.1/) | Stoic-style daily ritual, full-bleed feed, comment highlights |
| v2 | [/v2/](https://jvrn-labs.github.io/eight-teen-prototype/v2/) | Media pivot: voice, photo and GIF posts, anonymous-first |
| v1 | [/archive/v1/](https://jvrn-labs.github.io/eight-teen-prototype/archive/v1/) | MVP 1 (PRD v1.3, design v1.7): text-first campus feed, installable app |

## How versions work

- **Testers get one link: the root.** `index.html` at the root redirects to the current build. To switch builds, change `CURRENT` (and the `<noscript>` line) in `index.html`.
- **The current build has its own folder** (now `v2.3a/` and `v2.3b/`) with its own saved data on the phone.
- **A and B share the same code.** Near the top of each `index.html`, `const LAYOUT` is `'full'` in A and `'feed'` in B, and the storage key differs. Apply a bug fix to both folders.
- **A link that testers already have keeps working.** When a version is replaced, its build moves into `archive/` and its old folder becomes a small redirect to the root, so it follows the current build too. `v2.1/` and `v2.2/` work this way. When moving a build into `archive/`, change its `../img/` and `../icons/` paths to `../../img/` and `../../icons/`.
- **Small fixes go into the current folder. A new idea to test gets a new folder** (copy the folder, bump the version in the title, footer and storage key), so results from one test round always match one build.
- **Shared files** live at the root and are used by every version: `img/` (sample photos and GIFs), `icons/`, `brand/`.
- **`sw.js` at the root is retired.** It clears the offline cache from when v1 was installed at the root. Keep it for a few weeks after 27 Nov 2026, then delete it.

---

# v1 (archive)

**Open it:** https://jvrn-labs.github.io/eight-teen-prototype/archive/v1/

## Use it like an app on your phone

- **iPhone (Safari):** Share → **Add to Home Screen**.
- **Android (Chrome):** ⋮ menu → **Install app** (or **Add to Home screen**).

It then opens full screen from its own icon and keeps working offline.

Phone support: works from 320px (iPhone SE) up to large phones, keeps inputs above the keyboard, follows the iPhone text-size setting (or Settings › Theme & text › Text size), and asks you to turn the phone upright in landscape.

## Links to each screen

Every v1 screen has its own link (add it after `/archive/v1/`), so testers can open it directly or send it in a bug report. The link in the address bar updates as you move around the app, and **Prototype test tools → Copy link** copies it. Opening an app link skips onboarding with a test account.

| Screen | Link |
| --- | --- |
| University feed | `#/home` |
| Bubble map | `#/home/bubble` |
| New post | `#/compose` |
| Post detail | `#/post/p1` (any post id, e.g. `p8` voice post, `p9` GIF post) |
| Search | `#/search` |
| Activity | `#/activity` |
| My profile / a classmate | `#/profile` / `#/profile/u2` |
| Edit profile | `#/editProfile` |
| Settings and its pages | `#/settings`, `#/account`, `#/privacy`, `#/language`, `#/theme`, `#/help` |
| Help pages | `#/rules`, `#/privacyPolicy`, `#/support/contact`, `#/support/problem`, `#/deleteAccount`, `#/credits` |
| A place / a hashtag | `#/bubble/lib`, `#/hashtag/สามย่าน` |
| Onboarding steps | `#/onboarding/welcome`, `consent`, `sso`, `dob`, `profile`, `interests`, `location`, `push` |

## Testing

- On the sign-in step, use one of the test accounts, or type any email:
  - `@student.chula.ac.th` gets in.
  - Another university's domain (`.ac.th`, `.edu`) puts you on that university's waitlist.
  - Gmail or Outlook is refused.
- Test tools on a phone: **Prototype test tools** on the welcome screen, or **Me → ⚙ → Prototype test tools** after sign-up. On a desktop they show beside the phone. You can jump to any screen, simulate events, reset the demo and watch the analytics event log there.
- To try the AI moderation, type one of these in a post: `โอนเงินก่อน` (blocked as a scam), `อยากตาย` (shows the support sheet), `ขายต่อ` (published with reduced reach).

## Files

- `archive/v1/eight-teen-prototype.html`: the v1 app source (an HTML fragment, also published as a claude.ai artifact)
- `archive/v1/build.py`: wraps the source into `archive/v1/index.html` and generates `archive/v1/sw.js` (`python3 archive/v1/build.py`)
- `archive/v1/manifest.webmanifest`, `archive/v1/sw.template.js`: what makes v1 installable and work offline
- `img/`, `icons/`: shared by every version

## Sample photo credits (Wikimedia Commons, resized, EXIF removed)

| File | Photo | Author | License |
| --- | --- | --- | --- |
| chicken-rice.jpg | [Hainanese chicken rice](https://commons.wikimedia.org/wiki/File:Hainanese_chicken_rice.jpg) | Misaochan | CC BY 4.0 |
| library.jpg | [Chula UltimateX Library](https://commons.wikimedia.org/wiki/File:Chula_UltimateX_Library_20201124_182323.jpg) | Apiwat K. | CC BY 4.0 |
| arts-library.jpg | [Faculty of Arts Library, Chulalongkorn University](https://commons.wikimedia.org/wiki/File:Faculty_of_Arts_Library,_Chulalongkorn_University.jpg) | Geonuch | CC BY-SA 4.0 |
| auditorium.jpg | [Chulalongkorn University Auditorium](https://commons.wikimedia.org/wiki/File:Chulalongkorn_University_Auditorium.jpg) | Supanut Arunoprayote | CC BY-SA 4.0 |
| sala.jpg | [Entrance of Sala Phra Kiao](https://commons.wikimedia.org/wiki/File:Entrance_of_Sala_Phra_Kiao.jpg) | Supanut Arunoprayote | CC BY 4.0 |
| sala-night.jpg | [Event in Sala Phra Kiao at night](https://commons.wikimedia.org/wiki/File:Event_in_Sala_Phra_Kiao_at_night.jpg) | Supanut Arunoprayote | CC BY 4.0 |
| samyan.jpg | [Samyan Mitrtown (back)](https://commons.wikimedia.org/wiki/File:Samyan_Mitrtown_Back.jpg) | Chainwit. | CC BY-SA 4.0 |

### Profile pictures (v1.5)

The 12 sample profile pictures in `img/av/` are Unsplash photos served by Picsum. They are free to use under the [Unsplash License](https://unsplash.com/license). They were cropped to 256×256 with EXIF removed. Photographers: Ryan Mcguire (cat), André Spieker (dog), Alexander Shustov (golden hour), Ilham Rahmansyah (sneakers), Daniel Robert (concert), Steven Spassov (petals), Sebastian Muller (bokeh), Coley Christine (dandelion), Rula Sibai (blossom), Nicola Perantoni (camera), Sonja Langford (tea), J Duclos (sky). The in-app credits screen has the links.
