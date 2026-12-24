# Open-Source Mobile Apps — Android & iOS

Open-source apps for everyday phone utilities, with **no ads and no in-app purchases**, available from the **official stores** (Google Play / Apple App Store) wherever possible.

Most existing lists cover one platform, or include F-Droid-only apps without saying so, or stop at "open source" without checking whether an app is actually free of ads and purchases. This one tracks all of that per app, and marks how each entry was checked.

## Verification key

| Mark | Meaning |
|------|---------|
| ✅ | Store listing checked directly — app confirmed present |
| 📋 | Taken from a curated index, not individually checked |
| ⚠️ | Unverified — treat as a lead, not a fact |
| 📦 | Published only as a release download (GitHub APK, .dmg) — in no store |
| ❌ | Searched for and not found (**see caveat below**) |
| — | No entry recorded yet — *not* a claim of absence |

**The ❌ marks are the weakest claims here.** Store search ranks by popularity and truncates, and many open-source apps never mention their licence in the store description — so an app can be present and still invisible to a search. Several entries in this list were initially recorded as ❌ and later found. Read ❌ as "not found yet."

---

## Health & body

| Category | Android | iOS |
|---|---|---|
| Period / cycle tracking | ✅ **Periodical** — GPL-3.0, no data collected | ✅ **drip** (Heart of Code e.V.), **Euki** — both free, open source, data stays on device |
| Medication reminders | ✅ **MedTimer** — offline | ✅ **Vzato** — MPL-2.0, no server, no account, iCloud sync |
| Weight tracking | ✅ **openScale** | ⚠️ **MyWeight History** — MIT, but **$0.99** (paid, not free) |
| Food / calorie logging | ✅ **Waistline**, **OpenNutriTracker** | ✅ **Open Food Facts – Product Scan** — free; Apache-2.0 |
| Habit tracking | ✅ **Loop Habit Tracker** — GPL-3.0, no network permission | ✅ **Habo** — free, listing states "OPEN SOURCE". ✅ **Sbu Habits** (MIT). **KHabit is not on the App Store** despite being listed in the curated index |
| Meditation | ✅ **Medito** — "No ads. No subscriptions." | ✅ **Medito** — free; AGPL-3.0 |
| Baby tracking | ⚠️ **Baby Monito** (GPL-3.0+, F-Droid), **LibreBaby** (GPL-3.0, APK only) | ⚠️ **Little Baby Log** — GPL-3.0 *with an App Store exception* |

## Finance

| Category | Android | iOS |
|---|---|---|
| Expenses / budget | ✅ **Paisa** | ✅ **Outlayr** — free, listing says "open source". ⚠️ **Dime** — on store and free, but its expected repository 404s. ⚠️ **BeeCount** — the App Store "BeeCount" appears to be a different app of the same name |
| Vehicle / fuel log | **F-Droid only** — **Vectura Garage** (MIT), Autometer (GPL-3.0), OpenOdo (GPL-3.0) | ❌ — but **Sbu Fuel** (MIT) is built and in TestFlight, not yet on the App Store |

## Utilities

| Category | Android | iOS |
|---|---|---|
| Calculator | ✅ **OpenCalc**, **Fossify Calculator** | ✅ **OpenCalc** — "100% free and open source, no ads, no IAP, no tracking" |
| Scientific calculator | **Calculator++** (Apache-2.0), **ArityCalc** (Apache-2.0), **AlexCalc** (AGPL-3.0) — *F-Droid; Play not checked* | ✅ **Free42** — GPL-2.0 (RPN only) |
| Sound / noise meter | ✅ **OpeNoise** — GPL-3.0, 100k+ installs | ✅ **OpeNoise** — same app, by Arpa Piemonte. Also ✅ **Sbu Noise** (MIT) |
| Document scanner | ✅ **OSS PDF Document Scanner**, **OpenScan** | ⚠️ **Scan Now** — on store and free, no licence declared. *(Sbu Scanner is QR/barcode, not documents — see that row)* |
| QR / barcode | **QR & Barcode Scanner** (Unlicense), **Barcode Scanner** (GPL-3.0), **Verdetto** (GPL-3.0) — *F-Droid; Play not checked* | ✅ **Sbu Scanner QR Barcode** — free, [MIT](https://github.com/mgiuditta/sbu-apps). **QR Share Pro is not on the App Store** |
| Weather | ✅ **OSS Weather** — MIT | ✅ **OSS Weather** — same app |
| Clipboard manager | **F-Droid only** — **Copypus** (MIT), package `com.emilioaugust.copypus`, F-Droid v1.7.1, confirmed not on Play | ✅ **Yank Clipboard Manager** — free, "no ads, subscriptions, analytics"; [MIT](https://github.com/koksalmehmet/yank) |
| Magnifier | **Magnifica** (GPL-3.0) — **free on F-Droid, $2.29 on Play**, package `com.jarsilio.android.magnifica` | 📦 **[LibreMagnifier](https://github.com/Ozfer/LibreMagnifier)** — GPL-3.0 with an App Store exception; source only, not yet submitted |
| Compass | **F-Droid only** — **Compass** (Apache-2.0), package `live.fourthepeople.compass`, confirmed not on Play. 📦 **Bearings** (MIT) also ships an Android APK | ✅ **Bearings Compass** — free, "no account, no ads, no tracking"; [MIT](https://github.com/bradleycowdrey/bearings) |
| Spirit level | **F-Droid only** — inside the **Compass** app above, "laid out like the iPhone's". 📦 also inside **Bearings** (MIT) | ✅ **Sbu Level** — free, MIT, a dedicated clinometer + bubble level. Also inside **Bearings Compass** (MIT) |
| Wi-Fi analyzer | ✅ **WiFi Analyzer (open-source)** — 10M+ installs, no internet permission | ❌ — *not possible; iOS has no public API for scanning nearby access points* |
| SSH / terminal | ✅ **ConnectBot** — 5M+ installs | ✅ **Termix**, **Termphin** |
| Core utilities suite | ✅ **Fossify** — gallery, calendar, contacts, files, notes, clock, camera, phone, SMS | — |

## Media & documents

| Category | Android | iOS |
|---|---|---|
| Podcasts | ✅ **AntennaPod** — 1M+ installs | ✅ **Pocket Casts** — free; MPL-2.0. ✅ **Podverse** — free; AGPL-3.0 |
| RSS | ✅ **Feeder** (GPL-3.0, NoNonsenseApps), ✅ **FeedFlow** (Apache-2.0) — both on Play | ✅ **NetNewsWire**, **Keryx** — *both list in-app purchases* |
| eBooks | ⚠️ **BookOrbit** (AGPL-3.0) — self-hosted library client, not a standalone reader | ✅ **Readest** |
| Video editor | **F-Droid only** — **LibreCuts** (MIT, 1.3k★), Open Video Editor (GPL-3.0+), Miniter (GPL-3.0), Videomator (AGPL-3.0, multi-track) | ❌ *(see Gaps)* |
| Audio editor | **Videomator** (AGPL-3.0) — multi-track video *and* audio editor; *F-Droid; Play not checked* | — *(use [AudioMass](https://audiomass.co/), open source, runs in-browser)* |
| Notes / outliner | ✅ **Orgzly**, **Orgzly Revived** — GPL-3.0 | ✅ **Zavala** — MIT; **Logseq** |
| Journal | ❌ — no F-Droid result for "journal" or "diary" | ✅ **MirrorNotes** — free; AGPL-3.0. **Pulse** could not be found on the App Store |
| Mind map (visual) | ❌ | — |

## Security & navigation

| Category | Android | iOS |
|---|---|---|
| Password manager | ✅ **Bitwarden** — 10M+ installs, listing says "trusted open source password manager", no IAP badge | ✅ **Bitwarden**, **Proton Pass**, **Codebook** |
| 2FA authenticator | ✅ **Aegis Authenticator** — on Play, 1M+ installs, 4.6★. Also **Clockwork** (MIT) on F-Droid, no network permission | ✅ **2FAS**, **Authenticator** (Matt Rubin), **Duo Mobile** |
| Offline maps | ✅ **Organic Maps** — 5M+ installs, no IAP badge. ⚠️ **OsmAnd** — 10M+ installs but **its Play listing shows an In-app purchases badge** | ✅ **Organic Maps**, **OsmAnd**, **MAPS.ME** |

---

## Gaps

### Not found on the App Store as open source

**Vehicle / fuel log**, **video editor**, and until now **magnifier**.

The magnifier gap is now filled at the source level by
[LibreMagnifier](https://github.com/Ozfer/LibreMagnifier), written because
eight App Store phrasings turned up nothing: free, GPL-3.0 with a section 7
App Store exception, no ads, no in-app purchases, no tracking, and no
networking code at all. It carries the features the paid magnifiers charge
for — Read Aloud, ten colour filters, stabilisation, manual focus, a reading
guide, colour identification, 4K/60fps. It is marked 📦 rather than ✅
because it is not on the App Store yet, which is the honest mark for it.

Each was checked four ways: a curated open-source iOS index, 16 App Store search-API queries across synonyms, web searches, and a GitHub repository search cross-checked against the store. Nothing surfaced.

For all three, **the MIT-licensed building blocks exist but nobody shipped an app**:

- Magnifier — [SimpleMagnifyingView](https://github.com/Tomortec/SimpleMagnifyingView) (MIT), LNSMagnifierView (MIT) — confirmed to be SwiftUI **view components**, not apps: their GitHub topics are `ui`/`swiftui`/`magnifier-glass`, and the first describes itself as a view that "can be used as a magnifier as the one iOS provides". Eight App Store phrasings in total have now returned nothing open source
- Video editing — [AnyImageKit](https://github.com/AnyImageKit/AnyImageKit) (MIT, 790★), [FMPhotoPicker](https://github.com/congnd/FMPhotoPicker) (MIT, 853★) — developer toolkits
- Fuel logging — [Pump Log](https://github.com/rwrife/pump-log), Fuel-Info, FuelTrackingApp — Swift projects, none published to the store, most without a declared licence

Two of the three probably stay empty because iOS ships a built-in Magnifier and Photos/iMovie cover basic video editing. **Fuel logging has no built-in** — but over 30 closed-source apps serve it, including CARFAX Car Care (130k ratings) and Driversnote (40k), so the need is met commercially.

### Available on F-Droid but not Google Play

Clipboard manager, magnifier, spirit level, vehicle/fuel log, video editor.

The software exists and is good — [Vectura Garage](https://github.com/fearmikey/Vectura-Garage) is MIT-licensed, offline, ad-free — but these developers never published to Play. Google's $25 is trivial next to Apple's $99/year; the friction is the Play Console itself: identity verification, a privacy policy, and target-API deadlines that force a yearly rebuild or delisting.

---

## Projects worth watching

**[sbu-apps](https://github.com/mgiuditta/sbu-apps)** (MIT) — one developer remaking paid App Store utilities as free native iOS apps: no subscription, no in-app purchases, no account, no ads, no tracking, Apple frameworks only, nothing third-party. Live and free in the **US** store: Sbu Level, Sbu Habits, Sbu Noise, Sbu Find, Sbu Scanner, Sbu Clean, Sbu Chats, Sbu Squares, Sbu Subscriptions.

**Sbu Fuel** (remaking Fuelly) is in TestFlight and **Sbu Shrink** (video compression, not editing) in development, so one gap below may close. The project has no magnifier.

Its README draws the line this list cares about: specs come only from public App Store data, and nothing decompiles or extracts assets from other apps.

## Porting to iOS

If you want to fill an iOS gap by porting an Android app, **the licence decides whether you can.**

- **MIT / Apache-2.0 / BSD** — port it, ship it, license your version however you like. Keep the copyright notice.
- **GPL-3.0** — the copyright *holder* can publish to the App Store (Signal and Free42 both do), but a third party generally cannot: Apple's terms add redistribution restrictions the GPL forbids. VLC and GNU Go were both pulled after complaints.

For a GPL project, the clean route is to ask the author for an **additional permission under GPLv3 §7** — an App Store exception. The app stays GPL and the source stays public; only the distribution restriction is waived. [Little Baby Log](https://github.com/harrisliangsu/little-baby-log) ships with exactly this.

**Permissively licensed Android apps that fill an iOS gap:**

| App | Licence | Fills |
|---|---|---|
| [Vectura Garage](https://github.com/fearmikey/Vectura-Garage) | MIT | Vehicle / fuel log |
| [LibreCuts](https://github.com/tharunbirla/LibreCuts) | MIT | Video editor |

A licence grants rights to the **code, not the name**. App names are trademarks and no open-source licence conveys them — this is why Debian shipped Firefox as Iceweasel. Pick your own name and credit the original in the description.

Also watch for **source-available ≠ open source**. [DIYCompanion](https://github.com/cttech-io/DIYCompanion) is on the App Store with public source, but its terms permit personal and educational use only and require written permission for store distribution.

---

## Method

- **Google Play** — listings checked by exact app name. Generic searches ("open source weather no ads") return nothing useful; only name searches work.
- **App Store** — the iTunes Search API, scanning descriptions for licence declarations, then following the listing's `sellerUrl` to the developer's own page. That second hop matters: Bearings Compass and Yank both say only "open source" in the description, with no repository link, and both were resolved through `sellerUrl`.
- **F-Droid** — its own search index, which reports SPDX licences directly.
- **Cross-store checks** — the most reliable method is to take an app's package ID from its F-Droid page and request that exact ID on Play. Package IDs are globally unique, so a 404 on a *known* ID is real evidence of absence; a 404 on a *guessed* ID is worthless.
- **Licences** — read from the GitHub API where a repository was identifiable, otherwise from the F-Droid or store listing.
- **iOS index** — [dkhamsing/open-source-ios-apps](https://github.com/dkhamsing/open-source-ios-apps), the source of 📋 entries.

Checked the other way round, against the index generated December 23, 2026 (1,839 projects): **17 of this list’s 40 iOS entries are absent from it** — drip, Euki, Vzato, MyWeight History, Little Baby Log, OpenCalc, Free42, OpeNoise, Yank, Bearings, Termix, Keryx, Proton Pass, Codebook, Duo Mobile and MAPS.ME, plus AntennaPod, which is Android-only and correctly absent. The split is clean: every entry verified here against a live store listing is missing from the index, and every 📋 entry is in it. The two lists are close to complementary, so neither is a substitute for the other.

Of 14 iOS entries taken from that index and then checked against a live store listing, **three could not be found on the App Store at all** (KHabit, QR Share Pro, Pulse) and one appears to be a name collision with an unrelated app (BeeCount). Curated indexes go stale; treat a remaining 📋 as a lead.

### Known limitations

**In-app purchases: Play can be checked, the App Store cannot.** A Play listing prints an "In-app purchases" badge just under the developer name, so loading the page by package ID settles it — that is how OsmAnd's purchases were caught. Apple's search API has no IAP field at all; its `advisories` field holds *content* ratings, not purchases. iOS entries are marked IAP-free only where the app's own description says so.

Checked for the Play badge and clean: Bitwarden, Organic Maps, AntennaPod, Loop Habit Tracker, Medito, Periodical, MedTimer, WiFi Analyzer, ConnectBot. Badge present: OsmAnd.

**Search results differ by store region.** A US query for "Sbu" surfaced one of these apps; the same query against the Italian store returned twelve. Every one was in fact available in the US store, findable only by exact name. A regional result set is not regional availability.

**Store search misses apps that don't advertise their licence.** OpenCalc was invisible to three queries including "open source calculator," and only surfaced under "calculator free no ads." F-Droid's own search returned nothing for "baby tracker" while Baby Monito's package page was live.

**Popularity ranking buries small apps.** An App Store API sweep for "period tracker" returned no open-source results, because drip and Euki rank below the top 25 against Flo and Clue. Both are on the store and both are open source. Any category dominated by large commercial apps should be searched by app name, not by category.

**An app name alone is not evidence the app exists on the platform.** Two clipboard entries previously listed here as Android apps, ClipHistory and MemoryGuardian, do not exist as Android clipboard managers: the repositories under those names are a macOS clipboard manager and an NVDA screen-reader add-on, and a Linux memory tool and a macOS menu-bar monitor, respectively. Nothing anchored them to Android — no package ID, no store or F-Droid page. An entry now needs a package ID, a store link or a repository before it earns a name in a table.

**A store listing's repository link can be stale.** Yank's App Store listing points at `The-PatientZero/yank`, which now redirects to `koksalmehmet/yank`. GitHub follows the rename, but the API returns 301 with no body, so a licence lookup silently reads as “no licence” unless the redirect is followed.

**An app can be free on F-Droid and paid on Play.** Magnifica is GPL-3.0 and free from F-Droid, while its Play listing charges $2.29. The licence permits this — copyleft governs source availability, not price — and selling on Play while giving the F-Droid build away is a common way to fund a FOSS app. So "on Play" and "free" are separate questions, and a category can look absent from Play when it is merely priced.

**Play builds and F-Droid builds of the same app are not always identical** — a Play release can include analytics that the F-Droid build strips, since F-Droid requires a reproducible build from source.

Data current as of December 2026.

## Contributing

Corrections welcome, especially:

- Apps wrongly marked ❌ — a store link settles it
- 📋 entries verified against a live store listing
- Licence corrections, particularly source-available projects described as open source
- Confirmation of whether an app has in-app purchases

Please include a store link or repository URL.

## Licence

[CC0 1.0](LICENSE) — public domain. Copy it, fork it, republish it.
