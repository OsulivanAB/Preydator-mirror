# Preydator Rewrite — Session Status / Handoff

**Updated 2026-12-02 — 4.0.12, 12.1.7 compatibility release (uncommitted at time of writing).**

- WoW 12.1.7 went live around 2026-12-01; its interface number is `120107` (confirmed from
  Plumber/Baganator/Syndicator/BugSack/GatherMate2 TOCs; Baganator/Syndicator needed only a
  TOC bump). `Preydator.toc` now lists `## Interface: 120107` only (`120100`/`120105` dropped
  at the product owner's request) and `## Version: 4.0.12`.
- **Live-confirmed by the product owner on 12.1.7:** two full prey hunts in different zones,
  start to finish, no errors, all behavior correct. BugGrabber showed no Preydator errors on
  the new client (12.1.7 breakage seen that session was other addons: BetterWardrobe,
  ManuscriptsJournal, AllTheThings). No code changes. Watch for player reports.
- **4.0.11 (2026-10-25), shipped before this block existed:** stopped opening
  `AdventureMapQuestChoiceDialog` from addon code (reward scan + Accept) — another source of
  the World Assault/timed-map-icon "secret number" taint. See `CHANGELOG.md`.
- **Still open, deliberately not in 4.0.12:** the `EventRuntime.lua` `isRestrictedInstance()`
  `== true` latent bug below (one-line `~= nil` fix, needs its own test).

**Updated 2026-10-21 — read this block first. 4.0.10 supersedes the 4.0.9 "RESOLVED" claim
in the 2026-09-20 block below: that fix was incomplete.**

**4.0.10 (2026-10-21), all live-confirmed by the product owner:**

1. **GameTooltip taint, actually fixed this time.** Holy_Z and the product owner both still
   hit the "secret number ... tainted by 'Preydator'" errors on 4.0.9, hovering a World
   Assault (AreaPOI) icon — repeating every hover until `/reload`, with item widgets for
   things unrelated to Prey (Aqir Research Satchel). Mechanism, confirmed from Blizzard's own
   source (Gethe/wow-ui-source, `live`): `GameTooltip_OnHide` → `GameTooltip_ClearWidgetSet`
   → `UIWidgetContainerMixin:UnregisterForWidgetSet` writes `widgetSetID = nil`,
   `widgetFrames = {}`, etc. on `GameTooltip.widgetContainer`. When Preydator's code caused
   that hide, those writes are tainted; the next `RegisterForWidgetSet` reads
   `self.widgetSetID` on its first line, runs tainted, and rewrites the same fields tainted
   again — self-perpetuating. 4.0.9 only gated `getRewardTooltipLines` (invisible
   `SetOwner` → `QuestUtils_AddQuestRewardsToTooltip` → `Hide` on the real GameTooltip) for
   chest-reward hunts; it still ran for every other hunt on every scan. **Fix:** replaced it
   with `getRewardEntries` in `Core/Adapters/QuestApiAdapter.lua`, which reads
   `C_QuestLog.GetQuestRewardCurrencies` / `GetQuestLogRewardHonor` / `GetQuestLogRewardXP`
   directly (the same APIs Blizzard's builder reads) and touches no frames. Also guarded every
   Preydator OnLeave `GameTooltip:Hide()` to only hide when Preydator still owns the tooltip
   (`HuntTablePanel.lua`, `Launcher.lua`, `SettingsPanel.lua`). **Rule going forward: never
   call methods on the shared `_G.GameTooltip` from non-hover code.** Confirmed: World
   Assault hover clean, Escape check clean.
2. **Bar hiding in open-world event areas.** The Zul'Aman World Assault area reports
   `IsInScenario()`/`GetScenarioInfo()` with stage metadata while the player is in the open
   world (`IsInInstance()` false, playerMapID 2437 is a regular Zone map), so
   `MapContextAdapter.IsRestrictedInstance()` returned `"scenario"` and
   `RefreshPreyContext`'s fail-closed gate stopped tracking and hid the bar. 2.2.3 already
   narrowed this same fallback once for hiding the bar outside instances. **Fix:** the
   scenario fallbacks are skipped when `IsInInstance()` is false AND the player's map is an
   outdoor Zone (`Enum.UIMapType.Zone`); real instance types are still caught first.
   Confirmed: bar stays up there, `/pd zinspect` shows tracking running.

**Tried and reverted (not shipped):** a `hooksecurefunc(UIWidgetTemplatePreyHuntProgressMixin,
"OnReset")` lifecycle signal, meant to close Decisions Log item 73's "icon suppressed AND out of
combat" gap. Live traces showed neither it nor the existing `Setup` hook fired after a
`/reload` — the live prey-icon frame predates the hooks (Blizzard copies mixin methods at frame
creation and reuses pooled frames), so mixin-level hooks never see it. A real version would
need to hook the captured frame instance itself; not attempted. **That gap remains open:**
with "Hide Blizzard's Prey Icon" on and out of combat, the bar can still drop in areas where
`isOnMap` is false.

**Known latent bug, not fixed:** `Core/Runtime/EventRuntime.lua`'s local
`isRestrictedInstance()` compares `MapContextAdapter.IsRestrictedInstance()` `== true`, but
the adapter returns a type string (`"scenario"`, `"party"`, ...), so it is never true. Only
gates Hunt Table scanning (which happens in a city), so harmless in practice; one-line fix
(`~= nil`) for a future release, with its own test.

**Updated 2026-09-20** (historical — the 4.0.9 claim below was superseded by 4.0.10 above).
Five more versions had shipped by then (4.0.5 through 4.0.9, see `CHANGELOG.md`).

**RESOLVED, shipped 4.0.9: the persistent GameTooltip-taint bug (Holy_Z, this session's
`SetPassThroughButtons`/World Map report below turned out to be the same underlying class,
not a separate cause).** Root cause, finally nailed down via a live, on-demand repro (a
first for this bug class — every prior report/fix in this doc was code-review-driven,
never independently reproduced before shipping): `Core/Adapters/QuestApiAdapter.lua`'s
`GetQuestRewardSummary`/`getRewardTooltipLines`, used by `HuntScannerRuntime`'s reward-cache
warm-up, calls Blizzard's `QuestUtils_AddQuestRewardsToTooltip` against the real, shared
`_G.GameTooltip` (not a private one — a private tooltip previously crashed on container-type
rewards, see that function's own comment). When the quest's reward includes a container-type
item (a mystery chest — confirmed live via a crash showing `itemName="Preyseeker's Champion
Chest"` in the tainted widget's locals), that call builds Blizzard's own embedded
item-preview widget, which leaves the GameTooltip's widget subsystem **permanently tainted
by 'Preydator' for the rest of the session** — not just for that one call. Every later
Blizzard tooltip anywhere that uses a widget set (any AreaPOI map pin, in any zone, with zero
further Preydator interaction) then throws `"secret number"`/arithmetic taint errors. This is
a different, more severe mechanism than the HookScript taint class fixed across
4.0.3/4.0.6/4.0.7 (call-chain taint, one-shot, already covered by `WidgetAdapter.lua`'s
comments) — this one contaminates the shared object itself.

Fixed (`Core/Adapters/QuestApiAdapter.lua`, `GetQuestRewardSummary`) by checking
`hasBonusItemReward` first and skipping `getRewardTooltipLines()` entirely whenever the quest
has an item/container reward slot — `HuntTablePanel.lua` already renders a generic
mystery-chest icon for that case regardless (see `MYSTERY_REWARD_ICON`), so nothing is lost
for the common case; the only tradeoff is losing a separate currency/XP icon on the rare hunt
that has both a bonus item and a distinct currency/XP reward. `luacheck` clean (0/0).
**Live-confirmed by the product owner (2026-09-20):** full turn-in → accept → abandon cycle,
a completed third hunt, repeated return-to-Silvermoon map hovering — no recurrence. Shipped
as 4.0.9.

**Also investigated same session, ruled NOT Preydator:** a `SetPadding`/"Secret values are
only allowed during untainted execution" error (`Blizzard_FrameXMLUtil/AreaPoiUtil.lua:65`),
reported while hovering Bountiful Delve map highlights specifically. No addon named in the
error (`debugstack()`/`debuglocals()` both redacted as secrets, unlike every Preydator-tainted
error in this doc, which always names `'Preydator'` explicitly) — confirmed unrelated via a
full-codebase grep (zero references to `AreaPoiUtil`, `SetPadding`, `Bountiful`, or delve-map
pins/highlights anywhere in Preydator; the only "delve" code that exists is
`MapContextAdapter.lua`'s own-instance-type detection and `WidgetAdapter.lua`'s post-Delve
bar-visibility handling, neither touching map pins) and by the product owner reproducing it a
second time with Preydator fully inactive/no quests active. Appears to be a Blizzard
client-side bug specific to Bountiful Delve reward-preview highlights. No Preydator action
taken or needed.

---

**Updated 2026-09-15 — superseded by the 2026-09-20 block above for the report below (same
root cause, now resolved) — kept for the investigation history.**

**New player report today (Holy_Z, same reporter as the 4.0.3 World Map taint fix):**
`3x [ADDON_ACTION_BLOCKED]` — `Button:SetPassThroughButtons()` — while closing the World
Map (`TOGGLEWORLDMAP`) during an active hunt (gathering herbs). Stack trace is 100%
Blizzard-internal (`HideUIPanel` → `QuestLogOwnerMixin` → `UIParentPanelManager` →
`QuestDataProvider:AddQuest` → `AcquirePin` → `CheckMouseButtonPassthrough` →
`SetPassThroughButtons`) — same taint signature as the bug fixed in 4.0.3 (also reported by
Holy_Z: `ADDON_ACTION_BLOCKED` on `SetPropagateMouseClicks` while *opening* the World Map,
root-caused to a `HookScript("OnShow", ...)` on Blizzard's shared `UIWidget*ContainerFrame`
frames in `Core/Adapters/WidgetAdapter.lua`, since removed).

Investigated this session (no live-game access available — code review only, not yet
live-tested). `WidgetAdapter.lua`'s own Setup-hook code correctly defers all suppression
side-effects via `C_Timer.After(0, ...)`, so that file is not implicated this time. Found
two remaining `HookScript("OnShow"/"OnHide", ...)` sites on shared Blizzard frames —
`UI/BarFrame.lua`'s `EditModeManagerFrame` hook and
`Modules/HuntScanner/HuntTablePanel.lua`'s `_G.SettingsPanel` hook — both previously
commented as "the same established, taint-safe hook pattern," which is now known to be
wrong per `WidgetAdapter.lua`'s own updated 2026-09-09 reasoning (HookScript on a
Blizzard-owned frame's script handler runs inside whatever call chain triggered Show()/
Hide(), tainting it downstream, regardless of how harmless the callback itself is).
**Neither frame actually appears in Holy_Z's stack trace**, so this is circumstantial
pattern-matching, not a confirmed root cause — converted both to `hooksecurefunc(frame,
"Show"/"Hide", ...)` anyway (the same genuinely taint-safe pattern already proven for the
widget mixin's `Setup` hook) as a no-downside hardening, `luacheck` clean (0/0, both files),
but **this is not yet confirmed as the actual fix** — needs a live repro from the product
owner or another report from Holy_Z to close out. If it recurs after this ships, the next
step is the standard elimination method (memory `preydator-taint-elimination-method`):
get every trigger variant nailed down live, then bisect further — the remaining candidates
if this fix doesn't hold are anything else that touches Blizzard's `UIParentPanelManager`/
Edit Mode integration, which neither of the two hooks converted here was confirmed to be
part of.

**Follow-up same day, product owner testing in progress.** Live findings narrow this down
further, with one dead end corrected in the process:
1. **90 minutes of gathering, repeatedly opening/closing the World Map with an active hunt
   tracked, did not reproduce Holy_Z's error.** This is the exact code path in Holy_Z's
   stack trace (`ToggleWorldMap` → `UIParentPanelManager`), tested more thoroughly than the
   single incident, with no repro — tempers confidence that the `EditModeManagerFrame`/
   `SettingsPanel` hook conversion (shipped above) is the *sole* explanation, though it's a
   no-downside hardening regardless of whether it's the actual fix.
2. **Dead end, corrected:** initially reasoned that "opening the Hunt Table auto-closes the
   World Map, and vice versa" (Blizzard's `UIParentPanelManager` treats them as
   mutually-exclusive panels) meant a repro should specifically switch between the two. The
   product owner corrected this — the Hunt Table can only be interacted with at its one
   fixed physical location (a building in the city), which cannot be reached while
   gathering, so Holy_Z's report (out gathering herbs) cannot have involved the Hunt Table
   at all. Moot anyway on reflection: plain World Map open/close alone already goes through
   the same `UIParentPanelManager` chain shown in the trace, Hunt Table or not, so no new
   repro condition survives from this angle.
3. **Also cleared by live behavior, not just code review:** the 90-minute test included 3
   real nameplate-based triggers (2 true prey ambush, 1 Pack Ambush scout) — so
   `Core/Runtime/AlertsRuntime.lua`'s `NAME_PLATE_UNIT_ADDED` handling (sound playback, bar
   text swap, `State` writes) fired for real, layered on top of the repeated map toggling,
   with no repro. That file was already clean on code review (plain `RegisterEvent`/
   `OnEvent`, never touches a Blizzard secure frame) — this confirms it live too.

No further code-level candidate identified after this pass. Further one-sided code review
has diminishing returns without a reliable repro — next useful step is more detail from
Holy_Z directly if the product owner can get it (does it happen every time they close the
map during a hunt, or only sometimes; their full addon list, in case another addon holds
the taint that a Preydator API call merely triggers).

Also audited the rest of the codebase this session for other taint vectors (full sweep:
every `HookScript`/`hooksecurefunc`/`SetAttribute`/shared-global-table-write/secure-frame
pattern across every file). One more candidate found and assessed:
`HuntTableAdapter.AcceptHunt`/`GetRewardWidgets` ([Modules/HuntScanner/HuntTableAdapter.lua](../Modules/HuntScanner/HuntTableAdapter.lua))
drive `_G.AdventureMapQuestChoiceDialog` directly (`SetAlpha`/`ClearAllPoints`/`SetPoint`/
`Hide`/`ShowWithQuest`/`AcceptQuest`) off-screen to accept hunts without a visible dialog
flash — initiated by Preydator's own code, so architecturally the same class of risk as the
already-fixed bug. **De-prioritized, not ruled out:** product owner confirmed live (same
day) that both the Preydator panel's Accept button and native Hunt Table Accept have been
exercised repeatedly since 4.0.0 shipped (2026-09-06) with zero errors — real, ongoing
evidence against this being the cause, even though it wasn't specifically instrumented.
`HuntTableAdapter.OpenHuntDialog` (same file, same dialog-driving pattern, but literally
dead code — confirmed zero callers anywhere) was removed outright, no behavior change,
`luacheck` clean.

---

Last updated: 2026-09-06 (historical framing below, superseded by the block above). Read
this before doing anything else in a fresh session — it's the fastest way back to full
context after a restart. This supplements, not replaces, `CLAUDE.md` Section 0's reading
list.

**Start here, not at Section 0 below (that's the 2026-09-02 session's own summary, kept
for history):** four commits now exist on this branch (`e09e583`, `c74fb36`, `440e291`,
`55301c3`), covering everything through the achievement system, Hunt Panel/Settings
polish, the vertical bar sign-off, sound amplification, the Voidstorm zone-detection
chain, old-monolith cleanup, and the PTR-found bugs. **Section 5f has the product owner's
current prioritized punch list** for what's actually left before full release — read that
first for "what's next." **As of 2026-09-06, every item on that punch list is closed**:
ambush/Pack Ambush bar-text wiring (item 3, Decisions Log item 78) is built and confirmed
live, and today's live test pass also re-confirmed the minimap drag fix (item 76) and
sound amplification (item 68). The only remaining open item project-wide is the
`koKR`/`zhCN` difficulty-detection locale gap (item 4), blocked on finding a native
speaker, not on engineering — now documented as a Known Limitation rather than a release
blocker (see below).

**Also done today, ahead of the 4.0.0 release itself (Decisions Log item 79):**
`CHANGELOG.md`'s `## Unreleased` section replaced with a single player-facing `## 4.0.0`
entry (plain language, no internal function/API names — it ships inside the release zip);
`README.md` fully rewritten (the old one described `v3.0.5`, dead Currency Tracker
features, and removed slash commands) with Known Limitations up top; new `UI/Splash.lua`
one-time "what's new" popup (ported from the old codebase's own splash pattern, ~/pd
Advanced → "Show What's New" to reopen); and a second old-file cleanup pass (nine more
files `git rm`'d — see Decisions Log item 79 for the full list and why each was safe).
`CURSEFORGE_DESCRIPTION.md` is just as stale (`v2.1.0`, leads with the removed Currency
Tracker) but wasn't rewritten — flag to the product owner before the CurseForge listing
goes out, since that copy is customer-facing marketing, not just internal docs.

**`UI/Splash.lua` rendered blank in-game, found and fixed the same day (Decisions Log item
79 follow-up).** The first version's scroll-frame content-sizing math (`OnSizeChanged`,
`GetHeight()`, a parent-relative width anchor) was all read before the frame was ever
shown, and came back unreliable -- title/close/Got It all rendered fine, only the body text
was affected. Fixed by dropping the scroll frame entirely in favor of a plain fixed-size
frame (600x620) with explicit fixed-width fontstrings, closer to the old codebase's own
proven 3.0 splash shape.

**Retested immediately, found a second bug: `"GameFontNormalMedium"` isn't a real font
template** (`Frame:CreateFontString(): Couldn't find inherited node "GameFontNormalMedium"`)
-- this aborted `ensureFrame()` before any section got built at all, the real reason nothing
showed even after the scroll-frame fix. Switched to `GameFontNormal`, already proven working
elsewhere in this codebase (`UI/BarFrame.lua`, `UI/SettingsPanel.lua`). `luacheck`: 0
warnings/0 errors (this class of bug -- an invalid string argument to a Blizzard API --
isn't something `luacheck` can catch; only a live test surfaces it). **Not yet re-tested
live** -- next step is confirming all three sections now show and 620px doesn't overflow
past the button.

**Real bug found and fixed today, from a live report (Decisions Log item 80):** the bar
froze showing stale hunt progress indefinitely inside a Delve instead of correctly going
quiet. Root cause was a genuine internal bug, not a Blizzard API surprise --
`EventRuntime.HandleEvent`'s own fail-closed branch had a second, incomplete copy of
`PreyContextRuntime.RefreshPreyContext()`'s already-correct restricted-instance clear, and
by returning early it also prevented the real one from ever running. Fixed by having the
dispatcher call `RefreshPreyContext()` directly instead of duplicating its logic.
`luacheck`: 0 warnings/0 errors. **Not yet re-tested live** -- next step is confirming the
bar/sounds go quiet immediately on entering a restricted instance with an active hunt.

Nothing is currently uncommitted except today's changes (ambush-text wiring, the
documentation/splash/cleanup pass, and this Delve fix) and a harmless local
`.vscode/settings.json` diff.

---

## 0. 2026-09-02 session at a glance

Focus: achievement signals (Epic 4) and HuntScanner grouping/sorting, both previously
Full-scope/parked items — unblocked because the product owner now has a live hunt with a
completable achievement. Full narrative in Sections 5b/5c below; Decisions Log items 44-57
in `issues/rewrite_architecture.md` have the complete design reasoning for every item here.

**Shipped and live-confirmed today:**
- Achievement badges on the Hunt Table panel (icon-only, hover for count + names), gated
  correctly on per-target completion, with a name-matching fallback for hunts not yet in
  `PreyQuestData`.
- HuntScanner grouping/sorting with full collapsible headers, plus on-panel Group/Sort/
  Direction buttons — all settings confirmed persisting across `/reload` and a full relog.
- Zone display-name override ("The Coiled Isle" instead of Blizzard's "Quel'Thalas") and
  article-insensitive zone sort/group order.
- Reward row fixes: stable ordering (Coffer Key → Preyseeker's Journey → Mistcrest →
  other → chest/bag always last), a corrected `reward_display_style` (icon_inline vs.
  icon_count), a caching bug that could permanently drop the chest/bag reward for a whole
  difficulty, and a 4-icon row cap that was truncating Nightmare's 5th reward.
- A locale gap in `resolveDifficulty`'s text-fallback (ported the old addon's own
  `L["Nightmare"]`/`L["Hard"]`/`L["Normal"]` fix rather than inventing one).

**Removed:** the `text_only` reward display style — built, live-tested, and rejected by
the product owner as not a viable look, same session.

**Still open, Hunt-Panel-specific:**
1. ~~Achievement-earned live-update path~~ -- **RESOLVED 2026-09-03**, see Section 5d.
2. ~~Reward-row/Accept-button visual overlap~~ -- **RESOLVED 2026-09-03**: confirmed live
   (both the achievement badge and Accept button), fixed via a width floor (`hunt.width`
   slider min + a matching render-time clamp in `HuntTablePanel.lua`, tuned live to 330 after
   two rounds of adjustment). See Decisions Log item 60.
3. ~~`PreyQuestData` gap for 95021-95024~~ -- **RESOLVED 2026-09-03**, see Section 5d (these
   turned out to belong to a separate achievement family, not the Mode series -- sourced
   from the Plumber addon's own shipped data).
4. `koKR`/`zhCN` difficulty-detection locale fix is partial — those two locales lack a
   plain "Normal"/"Hard"/"Nightmare" translation key (only compound keys like "Normal
   Difficulty" exist today); needs a native speaker, not a guessed translation. **Still open.**

## 5e. Hunt Table Settings polish (2026-09-03) -- three more Full-scope items closed

Full detail in `issues/rewrite_architecture.md` Decisions Log item 60. Short version:

- **Slider value-number display, addon-wide** (long-standing Full-scope backlog item):
  every slider built via `registerSlider` now shows its live current value beside the bar,
  not just the fixed min/max endpoints Blizzard's native API provides on its own. Two rounds
  of live correction: a first guess at the internal widget's field name (`frame.Slider`) was
  wrong, replaced with `findSliderDescendant` (searches by actual widget type instead of a
  guessed name); the first placement also overlapped the increment stepper arrow, padding
  widened 8px -> 28px to clear it. Scale-type sliders (0.05 step) format to exactly 2
  decimals; whole-step sliders (Width, Height, Font Size) format as plain integers.
  **Confirmed live and working** by the product owner.
- **Hunt Panel Settings preview now groups/sorts** like the real panel (previously
  deliberately flat, Decisions Log item 48) -- `HuntScannerRuntime.GetGroupedDisplayList`
  gained an optional list-override parameter so the preview's placeholder rows or real
  cached data can run through the same grouping/sorting logic instead of duplicating it.
- **"Link Border Color to Fill Color"** moved from the separate "Bar Display" native
  category into "Bar Colors" itself, positioned above the color swatches it actually
  affects -- also gained an immediate refresh on toggle instead of only updating next time
  the tab is shown. **Confirmed live** (product owner: "the fill color does appear
  correctly").

**luacheck: 0 warnings / 0 errors across the whole active `.toc` load list** as of the end
of this session (397 pre-existing warnings remain, all confined to old off-`.toc` monolith
files not touched this session — `Modules/Settings.lua`, `Modules/SlashCommands.lua`,
`Modules/HuntScanner.lua`). No warning-561 concern anywhere.

**Nothing committed.** See Section 6 (Housekeeping) — this branch has no commits at all
yet; everything since the rewrite began is still sitting in the working tree.

---

## 1. Where the code actually lives right now

**Updated 2026-09-10 — this section was stale (described a pre-commit, pre-push state
that no longer applies). Current reality:**

- **`AddOns\Preydator`** (this folder — where WoW loads from) is git-linked to branch
  **`rewrite/v2-architecture`**. This is the sole active development/testing/release
  location going forward. Run `git branch --show-current` to confirm if unsure.
- Every 4.0.x commit (4.0.0 through 4.0.5) lives on this branch, and as of 2026-09-10 it's
  been fast-forward-pushed straight to **`origin/main` on GitHub** (`git push origin
  HEAD:main`) — `origin/main` and this branch's tip are now the same commit.
- **`D:\Dev\PreydatorLive`** (a separate worktree holding a local `main` branch, and the
  physical location of this repo's real `.git` storage) is **no longer used** — the
  product owner confirmed all testing now happens directly in `AddOns\Preydator`. Left on
  disk untouched (do not delete without first migrating `.git` storage — see memory
  `preydator-worktree-setup` and `git-worktree-move-gotchas`). Its local `main` ref is
  stale/behind `origin/main` and should be ignored, not treated as a source of truth.
- **`D:\Dev\PreydatorRewrite`** — a stale, orphaned plain-file duplicate, no longer
  git-linked to anything. Safe to delete whenever; low priority.
- Confirm current state with `git status --short` / `git log --oneline -5` before
  continuing regardless of the above — don't trust this snapshot blindly if more time has
  passed.

---

## 2. What's built, and confirmed working (not just lint-clean)

Per the architecture doc's build order (`CLAUDE.md` Section 14): bootstrap → State →
Settings → Adapters → Runtime → HuntScanner data/logic layer. All of the following now
exist, pass `luacheck` with **0 warnings / 0 errors across the 23 files actually in the
active `.toc` load list**, and — critically — have been exercised against the live game,
not just reviewed as code:

- `Preydator.lua` (bootstrap only, ~50 lines — nowhere near the 200-local ceiling)
- `Core/State.lua`, `Core/Settings.lua`
- `Core/Adapters/*.lua` (7 files): `QuestApiAdapter`, `MapContextAdapter`,
  `WidgetAdapter`, `SoundAdapter`, `SettingsStore`, `LocalizationAdapter`,
  `DiagnosticsAdapter`
- `Core/Runtime/*.lua` (7 files): `PreyContextRuntime`, `BarRuntime`, `SoundsRuntime`,
  `AlertsRuntime`, `DiagnosticsRuntime`, `EventRuntime`, `SettingsRuntime`
- `Modules/HuntScanner/{PreyQuestData,HuntTableAdapter,HuntScannerRuntime}.lua`

**`UI/BarFrame.lua` — in-game confirmed working (2026-08-27):** bar is created, is
draggable, shows the Edit Mode preview correctly, and its position survives a `/reload`
(re-moving it after switching characters is expected — that's a profiles gap, not a bug,
see the Decisions Log). Orientation (`bar.orientation = vertical`) was **not** testable in
that pass — no in-game way yet to flip the setting — see the `UI/SettingsPanel.lua` callout
below, which exists specifically to unblock that. See `issues/rewrite_architecture.md`
Decisions Log items 6-8 for the design decisions behind `BarFrame.lua` (label-mode-in-
vertical-mode unification, single lock/mouse gate, event-driven Edit Mode hook, simplified
position schema, and the "looks like the old bar" clarification — new render code, old
default *values*, both deliberate). `bar.show_spark_line` is explicitly **not implemented
yet**, a real open item, not an oversight (see item 7's last bullet).

**`UI/SettingsPanel.lua` — in-game confirmed working (2026-08-27):** the in-game options UI.
Uses Blizzard's modern Settings API for most categories (General — on the root page, not a
subcategory, Bar Display, Sound & Alerts, Hunt Scanner) plus three small custom-canvas
categories (Bar Colors, Text & Labels, Advanced) for controls the native API doesn't
support (color swatches, free text, action buttons). Reachable via Escape → Options →
AddOns → Preydator, or `/preydator`. Every category, the color picker, the accessibility
theme preset, text editing, and every Advanced button were exercised live with no errors.
See `issues/rewrite_architecture.md` Decisions Log items 9-11 for the full design reasoning
and the Section 5.8 action-button resolution (Reset Hunt Table Position is explicitly not
built — blocked on `HuntTablePanel.lua` not existing yet). One open, non-blocking item: a
taint error when opening a Sound & Alerts dropdown, root cause unconfirmed — see Section 3.

**`Modules/HuntScanner/HuntTablePanel.lua` — in-game tested, two bugs found and fixed
(2026-08-27):** the hunt-list UI. MVP row subset only (icon + name + zone + Accept, no
rewards line — Full-scope per Section 15). Also added: `HuntScannerRuntime.Subscribe()`
(new, mirrors `State.lua`/`Settings.lua`'s pattern) so the panel reacts to hunt-list
changes without the panel registering its own raw WoW events.
1. **Panel docked to a fixed screen edge instead of Blizzard's own Hunt Table UI.** Fixed
   to anchor to `CovenantMissionFrame` (the Adventure Map frame the pins live on) per
   `hunt.panel_side`, falling back to a screen edge only if that frame isn't shown.
2. **Difficulty icons looked squished.** The first-pass texcoords assumed the 3 skull
   icons filled three full-height thirds of the sprite sheet; actually viewing the image
   (`media/PreyHuntTableDifficulty_light.png`) showed they sit in a narrow band with wide
   transparent margins above/below — mapping the full height in squished the visible art
   down to a sliver. Re-cropped per-icon after visual inspection; still an eyeballed crop,
   may need one more nudge.

**Round 2 (still 2026-08-27):** docking and icons confirmed fixed by the product owner.
3. **Panel stayed empty the whole time the Hunt Table was open, only picked up real hunts
   after closing it — took seven rounds of incremental patching to actually resolve, and
   the pattern itself became the issue.** Rounds 1-7 each fixed something real (a missing
   staggered rescan schedule; `GOSSIP_CLOSED` not reliably correlating with
   `CovenantMissionFrame`'s visibility; the noisy `UPDATE_UI_WIDGET`/`UPDATE_ALL_UI_WIDGETS`
   trigger the old code actually relies on; an undebounced `QUEST_DATA_LOAD_RESULT` causing
   a genuine spam/thrashing loop — dozens of rescans/renders per second) but each round
   surfaced the *next* missing piece, because the old codebase's mechanism is one coherent
   state machine, not independent parts that can be reconstructed piecemeal. The product
   owner correctly called this out as reactive patching rather than holistic development
   after round 7. **Resolved (2026-08-27) by a full, deliberate port** — not a redesign —
   of the old `Modules/HuntScanner.lua` interaction-tracking state machine into
   `Core/Runtime/EventRuntime.lua`: the `huntInteractionActive` flag,
   `syncNoisyEventSubscriptions`, and the exact debounce-then-staggered-burst logic of
   `queueInteractionSnapshotPasses` (debounce = `0.15s`, matching the old code's own
   constant exactly — an earlier guess of `0.5s` was wrong), plus faithful per-event
   dispatch for every relevant WoW event. **Explicitly not ported**, per the product
   owner's direction: the old panel's own *rendering* — `HuntTablePanel.lua` is untouched
   by this port, still the freshly-designed panel built earlier. Also caught in the
   process: `UPDATE_UI_WIDGET`/`UPDATE_ALL_UI_WIDGETS` had been registered since round 4
   but never added to `HANDLED_EVENTS`, so every firing was silently dropped before
   dispatch — dead code the whole time, not a contributor to the spam either way.

   **The full port then regressed the bug (panel didn't render even after clicking a
   quest pin)** — this was a real design flaw in the old code itself, not a porting
   mistake. A pasted debug-log trace (2026-08-27) proved `GOSSIP_SHOW`/
   `PLAYER_INTERACTION_MANAGER_FRAME_SHOW` both make one synchronous check the instant
   they fire (a gossip-option scan / `CovenantMissionFrame:IsShown()`), decide
   `huntInteractionActive` once from that single result, and never recheck —
   `CovenantMissionFrame:IsShown()` is proven still `false` even on its own `..._SHOW`
   event and only flips `true` several seconds later, so the old mechanism only ever
   *appeared* to work because an unrelated `QUEST_DATA_LOAD_RESULT` firing coincidentally
   landed after that delay. **Fixed (2026-08-27) by removing the single-check assumption
   entirely**, not by porting more of the old code: both events now start a staggered
   *watch* (`beginHuntTableWatch`, reusing the same `0.05`–`10.00`s schedule) where every
   pass — immediate plus each delay — re-evaluates `HuntTableAdapter.IsHuntTableActive()`
   fresh, so whichever pass lands after the frame is actually visible is the one that
   activates tracking. The two adapter helpers the port had added
   (`IsMissionFrameVisible()`, `HasHuntTableGossipOption()`) were exactly the kind of
   single-instant check that caused the regression, so both were removed again —
   `EventRuntime.lua` now reads only the one already-robust `IsHuntTableActive()` signal,
   repeatedly. Full design detail in `issues/rewrite_architecture.md` Decisions Log item 12.

   **Re-tested in-game (2026-08-27, later same session): still does not render.** The
   staggered-watch fix did not resolve the symptom — no luck, panel stayed empty/hidden
   through the whole interaction. This means the working theory (the only problem was a
   single stale synchronous check) is **not fully confirmed** — either something is
   still wrong with the watch/check logic itself, or the deeper problem is upstream of it
   (see Section 5 "Next step" for the concrete, prioritized diagnostic plan for next
   session — the fastest next move is confirming with a fresh, minimal print whether
   `GOSSIP_SHOW`/`PLAYER_INTERACTION_MANAGER_FRAME_SHOW` fire at all for this specific NPC
   interaction, since if they don't, the whole watch mechanism never starts regardless of
   how correct its internal logic is). Session paused here for the night at the product
   owner's request; nothing further attempted after this point today.
4. **Icons no longer squished but looked low-resolution.** Likely inherent, not a bug: the
   source art is a detailed painted skull (glows/gradients), not flat vector art, so it
   reads softer than a crisp icon once downsampled to a small display size. Bumped
   `ICON_SIZE` 40→48 (fits within the existing 56px row height) to give it a bit more room;
   this won't fully eliminate the softness, which is close to the ceiling of what this
   source asset can do at icon size. Superseded shortly after by the icon-sheet
   replacement below anyway.

**Icon sheet replaced with three separate files (2026-08-27).** Rather than continuing to
tune texcoords against the shared `PreyHuntTableDifficulty_light.png` sheet (two rounds of
correction already), the product owner supplied `media/Preydator_{Normal,Hard,Nightmare}_
Difficulty.png` — pre-cropped, one file per difficulty. `HuntTablePanel.lua` now does a
plain `SetTexture(path)` per difficulty (`DIFFICULTY_ICON_PATHS`), no texcoord math left at
all. **Confirmed looking good in-game** by the product owner.

**In-game validation results (2026-08-25):**
- Full addon loads with **zero Lua errors** on login.
- Hunt Table pin scanning: all 15 live pins read correctly.
- `IsHuntTableActive()` correctly detects active/inactive.
- Difficulty resolution correct (via `PreyQuestData` primary + text-parse fallback).
- Zone resolution correct for all 15 hunts — **manually cross-checked by the product
  owner** against real zone IDs. Needed both the primary path
  (`C_TaskQuest.GetQuestZoneID`) and a coordinate-based fallback
  (`C_Map.GetMapInfoAtPosition` using each pin's own normalizedX/Y) — the primary alone
  returns nil for offered-but-unaccepted hunts.
- Accept → list shrinks by 1; abandon → full list of 15 re-offered. Confirmed working,
  no stuck state.

As of 2026-08-25 there was **no UI yet** — nothing rendered on screen; `UI/BarFrame.lua`
now exists (see the callout above) but has not itself been through a live-game pass. All
of the 2026-08-25 results below were verified via
`/run` commands calling `Preydator:GetModule("X").Function()` directly in chat (see
memory: `preydator-ingame-verification` for the pattern — layer checks from raw/live data
down to fully-processed output so a failure narrows down *where* the pipeline breaks).

---

## 2b. `UI/BarFrame.lua` bugs found via live testing after `SettingsPanel.lua` unblocked
orientation testing (2026-08-27, same day)

Three real bugs, all fixed:

1. **Vertical-mode label text sat ~70px away from the bar, either side.** Root cause:
   `applyLabelRegionAnchor` anchored an EDGE point of the fontstring (e.g. `BOTTOMLEFT`)
   then called `SetRotation` — but WoW rotates a region around its own CENTER, not the
   anchor point, so an edge-anchored, auto-sized (text-length-dependent) fontstring swings
   away from the intended spot by roughly half its own length once rotated. Fixed by
   anchoring via the fontstring's own CENTER instead — rotation is then invisible to the
   anchor math regardless of text length. The same latent bug existed in
   `applyPercentText`'s `above_bar`/`below_bar` branches; fixed there too, and simplified so
   only the `inside` percent-display mode rotates at all (above/below sit in open space and
   don't need it).
2. **Releasing a drag snapped the bar to a different position.** Root cause:
   `SetPoint`'s offset arguments are interpreted in the *calling frame's own effective
   scale*, but `SavePosition` computed the offset via `GetCenter()` deltas (which are
   scale-independent/absolute) and fed that same number straight back into
   `frame:SetPoint(...)` unchanged — any scale other than exactly matching the frame's
   current scale (which includes the player's overall UI scale, almost never exactly 1.0)
   silently re-scaled the position.
3. **Moving the horizontal or vertical scale slider re-centered the bar,** independent of
   lock state. Same root cause as #2: an existing anchor's offset is continuously
   re-resolved against the frame's *current* scale, so calling `frame:SetScale(...)` alone
   (no `SetPoint`) shifts where the existing offset numbers land on screen.

Fix for both #2 and #3: `BarFrame.ApplyPosition`/`SavePosition` now divide the stored
absolute `bar.position_x`/`position_y` by `frame:GetScale()` before passing to `SetPoint`,
and `Render()` calls `ApplyPosition` every render (after `SetScale`), not just on
drag/creation — so a scale change alone always re-derives the correct screen position.
**Confirmed fixed in-game** by the product owner (2026-08-27) — drag/scale/Edit-Mode-
preview/reload-persistence-of-*something* all work now.

**4. CRITICAL, found right after the above: the bar reset to its default position on every
`/reload`.** Not a position-specific bug — `UI/BarFrame.lua`'s self-init called
`RequestRender()` (which reads `Settings.Get(...)`) synchronously at file-load time,
before `ADDON_LOADED`/SavedVariables population, so `Core/Settings.lua`'s cache got
permanently stuck on default values for the whole session (Section 12 of the architecture
doc: the cache loads once and is never re-read). See Decisions Log item 10 for the full
explanation — this affected every setting, not just position, it just happened to be most
visible there. Fixed by deferring the first `RequestRender()` to `PLAYER_LOGIN`; the same
precaution was applied to `UI/SettingsPanel.lua`'s whole category-registration block as a
precaution (unconfirmed whether it was actually affected, but free to fix since Options
can't open before `PLAYER_LOGIN` anyway). **Any future `UI/*.lua` file with file-scope
self-init must gate its first Settings/State read behind `PLAYER_LOGIN` — this is now a
standing rule, not a one-off patch.** Not yet re-verified in-game.

**5. UX change, not a bug:** `UI/SettingsPanel.lua`'s General checkboxes (enable bar/
sounds/hunt, lock bar, etc.) now live directly on the root "Preydator" page instead of a
separate "General" subcategory tab — the product owner pointed out the root page was
otherwise empty. `buildGeneralCategory` → `buildGeneralSettings`, registers straight onto
the root category object.

**6. Dragging the bar "bounced"/snapped to odd locations relative to the mouse, but only
for roughly the first minute after login/reload, consistently reproducible.** Root cause:
`Render()` unconditionally re-anchors the frame to its *stored* position every time it
runs (needed for the scale-slider fix, #3 above) — but `Render()` also fires on every
State/Settings change, and quest-log/zone events fire frequently in the ~60s right after
`PLAYER_ENTERING_WORLD` while things settle. Each of those firing *during* an active drag
yanked the frame back to its last-saved position, fighting `StartMoving()`'s mouse-follow —
hence "bounces for about a minute, then stops" (once the post-login event storm quiets
down, `Render()` stops firing mid-drag). Fixed with a `frame.isDragging` flag set in
`OnDragStart`/cleared in `OnDragStop`; `Render()` skips the re-anchor step while it's true.
**Confirmed fixed in-game** by the product owner (2026-08-27).

**Bar positioning is now fully confirmed working end-to-end**: create, drag (no bounce,
any time after login), scale slider (no recenter), reload persistence (real data, not
stale defaults), Edit Mode preview. This closes out the position-bug chain from this
session (items 1-4 and 6 above).

**Taint bug — RESOLVED (2026-08-28).** The `ADDON_ACTION_FORBIDDEN`/`SpellStopCasting`
error (via `ToggleGameMenu` on Escape) turned out to reproduce on two independent
triggers, not just Hunt Table interaction as the prior session had narrowed it to: a
plain relog with zero Hunt Table interaction also reproduced it (a `/reload` alone never
did). Root-caused via systematic elimination (whole `Modules/HuntScanner/*` set, then
`WidgetAdapter.lua`'s `hooksecurefunc` hook, then `BarFrame.lua`'s `EditModeManagerFrame`
hook — all ruled out) to `UI/SettingsPanel.lua`'s "Reset All Settings" button registering
its confirmation dialog into Blizzard's shared `_G.StaticPopupDialogs` table. Neither
deferring that registration to `PLAYER_LOGIN` nor removing its `hideOnEscape` field fixed
it — the table write itself was the trigger, not timing or any one field. Fixed by
replacing it with `ensureResetConfirmFrame()`, a small Preydator-owned confirm frame that
never touches any Blizzard global table. Confirmed clean in-game across all three original
repro paths (plain reload, full relog, Hunt Table interaction) plus the rebuilt "Reset All
Settings" flow itself. Full elimination method and reasoning in `issues/rewrite_architecture.md`
Decisions Log item 14, and in memory `preydator-taint-staticpopupdialogs` (reusable
methodology for any future Preydator taint report). The separate minor `ADDON_ACTION_FORBIDDEN`
sighting on a Sound & Alerts dropdown (Section 5, prior sessions) was not specifically
re-tested but is very likely the same now-fixed root cause, since it's the same
`SettingsPanel.lua` file — flag if it recurs. The one-off `ADDON_ACTION_BLOCKED`/
`SetAvatarTexture` (Guild Roster) sighting was never reproduced a second time and stays
unexplained, but is a different addon interaction (Guild Roster Manager) and not currently
blocking anything.

---

## 3. Bugs found and fixed via live testing this session

These were **only discoverable by actually playing the game** — luacheck and code review
caught none of them. Full detail in memory (`preydator-blizzard-api-quirks`,
`preydator-event-loop-incident`) but the short version:

1. **`IsHuntTableActive()` needed 3 OR'd signals, not 1.** A gossip-option spellID check
   alone only works in the brief instant gossip is open — useless once the map/pin view
   replaces it. Fixed with a 3-signal check (gossip spellID, target NPC ID, or pins simply
   being present).
2. **`C_TaskQuest.GetQuestZoneID` returns nil for unaccepted hunts**, even after calling
   `C_QuestLog.RequestLoadQuestByID`. Added a `C_Map.GetMapInfoAtPosition` fallback using
   the pin's own coordinates (a live API call, not the hardcoded coordinate-bucket
   heuristic the architecture doc says to drop — that's a different thing).
3. **`CovenantMissionFrame.MapTab:GetMapID()` is the correct current-patch call** — the
   old code's nested `MapTab.ScrollContainer`/`MapTab.MapCanvas` child lookup is stale
   (Blizzard restructured this since the old code was written).
4. **CRITICAL — hung the client once**: wiring `QUEST_DATA_LOAD_RESULT` to trigger a
   rescan, where the rescan itself re-issued `RequestLoadQuestByID` for all 15 quests
   unconditionally, created an unbounded feedback loop (event → rescan → new requests →
   more events → ...). Fixed with a once-per-questID guard
   (`requestedLoadForQuestID` in `HuntScannerRuntime.lua`). **Any future code that wires
   "async Blizzard request" + "event fired when it resolves" + "handler that can re-issue
   the same request" must be checked for this pattern before it ships, not after.**

---

## 4. What's NOT built yet

- **`UI/EditMode.lua`, `UI/ReportWindow.lua`, `UI/Launcher.lua`** — `UI/BarFrame.lua` and
  `UI/SettingsPanel.lua` are now both built (2026-08-27; `SettingsPanel` not yet in-game
  verified, see Section 2). `bar.accessibility_theme`'s dropdown in `SettingsPanel.lua`
  calls `Core/Settings.lua`'s new `ApplyBarAccessibilityTheme(themeKey)`, which now carries
  the actual ported preset data (`BAR_ACCESSIBILITY_PRESETS`, the deuteranopia/protanopia
  RGBA values from the old code) and bulk-overwrites the six `bar.*_color` fields + the
  border-link flag in one call — this was initially missed while building `SettingsPanel`
  (the dropdown existed but only stored the enum) and was caught and fixed in the same
  session, so it's not a loose end.
- HuntScanner grouping/sorting, achievement-signal matching, reward display — these are
  explicitly Full-scope-only per the architecture doc's Section 15 MVP table, not MVP.
  Not an oversight; don't build them yet without checking scope first.
- The old **`Modules/HuntScanner.lua`** (5045 lines) is still sitting in the tree,
  **only partially superseded now** (the scan/list/select/zone core AND the new
  `Modules/HuntScanner/HuntTablePanel.lua` — icon/name/zone/Accept rows only — now live
  outside it). Grouping, sorting, achievement matching, and reward display logic still
  only exist there. Don't `git rm` it until those are ported.
- **SUPERSEDED, don't trust this bullet's old framing:** Bloody Command / Echo of Predation
  were originally Season 1 mechanics kept dormant (`sound.bloody_command_enabled` defaulted
  `false`). That's no longer current — both have live Season 2 successors, Pack Ambush and
  Exploding Corpse Snakes, fully renamed and defaulting `true` (Decisions Log items 33/34).
  See memory `preydator-season2-mechanic-names` for current state, not
  `preydator-deprecated-mechanics` (also marked superseded).
- **Ambush/Pack-Ambush text on the bar itself is not wired end-to-end.** The settings
  for it exist (`text.ambush_prefix`, `text.ambush_suffix_template`, the Pack Ambush
  equivalents), but `AlertsRuntime.lua` today only plays sounds — it never writes to
  `Core/State.lua`, and `State.lua` has no field for "ambush currently active." `BarFrame`
  therefore has no signal to temporarily swap the label text on. Needs: a new `State`
  field (+ setter, probably with an expiry timestamp so it clears itself), an
  `AlertsRuntime` write when a trigger fires, and a `BarRuntime` branch to surface it in
  the view-model. Not built yet; explicitly descoped from the `UI/BarFrame.lua` work
  rather than guessed at, since the duration/timeout behavior isn't decided.

---

## 5. Next step

**`UI/BarFrame.lua` and `UI/SettingsPanel.lua` are both fully in-game confirmed** as of
2026-08-27 — creation, drag, scale, colors, dropdowns, text editing, accessibility theme,
Advanced actions, reload persistence, and the whole position-bug chain (Sections 2b and 3)
are closed out. `bar.orientation = vertical` was specifically verified live (the original
reason this settings panel got built). The `ADDON_ACTION_FORBIDDEN`/`SpellStopCasting`
taint error is now **resolved** (2026-08-28, see Section 2 bottom) — `SettingsPanel.lua`'s
"Reset All Settings" dialog no longer registers into `_G.StaticPopupDialogs`.

**RESOLVED (2026-08-28): the Hunt Table panel now renders.** A temporary event-name print
at the top of `EventRuntime.HandleEvent` (diagnostic step 1 from the prior plan) confirmed
the trigger events fire, and showed the actual root cause: this NPC's real interaction
flow is `GOSSIP_SHOW` → `PLAYER_INTERACTION_MANAGER_FRAME_SHOW` → `GOSSIP_CLOSED` →
`PLAYER_INTERACTION_MANAGER_FRAME_HIDE`, all within about one frame, *before*
`CovenantMissionFrame` (the actual map) ever opens — gossip closing here is an
intermediate UI transition (gossip → map), not the player leaving. The previous design
treated `GOSSIP_CLOSED`/`..._HIDE` as an immediate "player left" signal
(`hidePanel()`), which bumped the watch's sequence token and cancelled the in-flight
staggered watch from the `SHOW` event a moment earlier — killing the mechanism before any
pass ever got a chance to see the map become visible. Not a rendering bug at all. Fixed in
`Core/Runtime/EventRuntime.lua`: all five lifecycle events (`GOSSIP_SHOW`,
`PLAYER_INTERACTION_MANAGER_FRAME_SHOW`, `GOSSIP_CLOSED`,
`PLAYER_INTERACTION_MANAGER_FRAME_HIDE`, `QUEST_FINISHED`) now trigger the same
re-checking watch (`HUNT_RECHECK_EVENTS`, merged from the old separate watch/hide sets) —
`HuntTableAdapter.IsHuntTableActive()`'s 3-signal check is the single source of truth for
enter/leave, never a raw event name. Also fixed in the same pass: `checkHuntInteraction()`
now rescans on the active→inactive transition too (previously only while staying active,
so leaving via this path left a stale list on screen).

**Follow-on bug found and fixed during live confirmation:** once active, `UPDATE_UI_WIDGET`/
`UPDATE_ALL_UI_WIDGETS` (which fire for *any* UI widget change anywhere in the game) stayed
registered for the full open-ended duration of `huntInteractionActive` — and since "pins
visible" alone can sustain that indefinitely just from leaving the map open, the noisy
widget events kept firing and re-scanning forever even with no further genuine NPC
interaction. Per the product owner, the underlying pin data barely changes (weekly, or on
prey completion), so this was pure waste. Fixed: `beginHuntTableWatch()` now
auto-unregisters the noisy widget events once its bounded window (`WATCH_DELAYS`' last
entry, ~10s) concludes; a fresh `HUNT_RECHECK_EVENTS` event re-arms both the watch and
noisy-event listening from scratch. Confirmed live: only a single one-shot
`UPDATE_UI_WIDGET` now, not a continuous loop. Panel visibility itself is unaffected by
this — it's driven by `huntInteractionActive`/the last fetched list, not by the listener.

Full reasoning in `issues/rewrite_architecture.md` Decisions Log item 15.

**"Scanning and displaying" phase — CONFIRMED COMPLETE (2026-08-28).** Full checklist
verified live by the product owner: hunt list populates correctly, icon-per-difficulty
accuracy is correct across all quests, `hunt.panel_side`/`width`/`height`/`scale`/
`font_size` all react live from `SettingsPanel.lua` (including the new
`hunt.preview_enabled` toggle, Decisions Log item 16), and Accept → abandon → accept a new
hunt all work with no issues.

Also built this session, not originally planned: a **"Preview Hunt Panel" checkbox**
(Settings → Preydator → Hunt Scanner) that force-shows the real panel — docked beside the
Settings window while it's open, using real cached hunts or 3 placeholder rows — so
layout/scale/font changes are visible without leaving Settings. Auto-unchecks itself when
Settings closes (reversed from an initial "stays on" design after live testing showed that
wasn't actually wanted). See Decisions Log item 16 for the full design history.

**"Zones" phase — CONFIRMED COMPLETE (2026-08-28).** The queued "Quel'Thalas" issue was
root-caused, not just patched: `C_TaskQuest.GetQuestZoneID` returns the broad
continent/region map (`2561`, "Quel'Thalas") for these Hunt quests rather than the
specific leaf zone the pin — and the player, once there — is actually in (e.g. `2512`,
"The Coiled Isle"). Fixed in `HuntScannerRuntime.RefreshFromAdapter()` by making the
pin-coordinate-based lookup (`MapContextAdapter.GetMapInfoAtPosition`) the primary zone
source instead of the fallback, with quest metadata (`GetQuestZoneID`) only used when
position data isn't available — resolves 12 of 15 live-tested hunts to their specific
zone now, no regression on the other 3. For those remaining 3, live testing proved
*both* signals (quest metadata **and** direct position lookup) independently agree on
`2561` — Blizzard's own API has no more specific zone for those particular hunts, so this
isn't a bug to keep chasing; a hardcoded per-quest override to force something more
specific would reintroduce the exact stale-mapping pattern `CLAUDE.md` Section 4 bans.
Full reasoning in `issues/rewrite_architecture.md` Decisions Log item 18.

**"Rewards" phase — CONFIRMED COMPLETE (2026-08-28), including real item/container icons.**
Two safe data sources feed `HuntTablePanel.lua`'s reward icons (icon + quantity, hover for
full name — new, the old codebase never had per-icon hover): `QuestApiAdapter.GetQuestRewardSummary`
(currency/money/XP, via `QuestUtils_AddQuestRewardsToTooltip` against the real shared
`GameTooltip` — a custom-built scratch tooltip crashes on container rewards) as the
baseline, and `HuntTableAdapter.GetRewardWidgets` (real icon/name/quantity for *every*
reward including the actual chest/bag, via `Blizzard`'s own `.rewardType` field —
`"currency"` vs `"item"` — no name-guessing) as the preferred source once available.
The old codebase's own comments flagged this exact widget-introspection technique as a
repeat taint offender ("has repeatedly tainted Blizzard tooltip/money arithmetic paths");
confirmed live, twice, that a strictly *read-only* extraction (`type()`/`GetText()`/
`GetTexture()` only, zero arithmetic on scraped values) does not reproduce it — first for
a single peek, then again for 3 rapid back-to-back peeks (the real per-difficulty caching
pattern, `HuntScannerRuntime.rewardWidgetsByDifficulty` — one peek per difficulty covers
all 15 offered hunts, since rewards are identical within a difficulty and only rotate
every 2 completions/week per the product owner). Full reasoning, including the exact field
names confirmed for this client build, in `issues/rewrite_architecture.md` Decisions Log
item 19 and memory `preydator-safe-widget-introspection`.

`hunt.reward_display_style`'s three catalog values (`icon_inline`/`icon_count`/`text_only`)
were **not yet actually differentiated** as of this point in the session — **closed out
2026-09-02, see Decisions Log item 52** for the final design (confirmed with the product
owner rather than guessed, since this setting is new to the rewrite with no old-addon
feature to port).

**Achievements moved to Full-scope (2026-08-28), not a scope regret — a real testing
constraint.** The product owner can't currently test achievement progress on this account
(would need a different account/region/level, e.g. activating a family member's account).
Matches Section 15's existing Full-scope classification anyway, so this isn't a deviation
from the architecture, just confirms the phase order in practice.

**Next MVP milestone: live end-to-end Prey Hunt tracking** (accept → bar shows/updates
stage+percent progress → ambush sound on chat trigger → zone-based show/hide → turn-in
clears state) — the product owner's own call for what comes next, and genuinely
unconfirmed territory: nothing this session (or apparently since the 2026-08-25 initial
build pass) has live-tested `PreyContextRuntime`/`BarRuntime`/`SoundsRuntime` against a
real active hunt. Everything tested so far was either UI mechanics (drag/scale/Edit Mode,
2026-08-27) or Hunt Table scanning/accepting (this session) — not "is the bar/sound
correct while actually doing a hunt."

**Found and fixed before/during that test (2026-08-28): two settings that visibly did
nothing, same root cause shape.** `general.only_show_in_prey_zone` (bar didn't appear in
the correct zone) and `general.disable_default_prey_icon` (Blizzard's own prey icon stayed
visible) — both traced to `SoundsRuntime.PlayStageSound`/`WidgetAdapter.SuppressDefaultPreyIcon`
being fully built (from the 2026-08-25 pass) but never actually *called* from anywhere.
`PreyContextRuntime.RefreshPreyContext()` now calls both on every refresh (both
self-guard/are idempotent, safe every tick); icon suppression only applies while a hunt is
actively tracked, so it correctly un-suppresses when tracking stops. Ambush sound was
already correctly wired (`AlertsRuntime` → `SoundsRuntime.PlayAmbushSound`); Bloody
Command/Echo of Predation remain intentionally dormant (Decisions Log item 5). Neither fix
has been live-confirmed yet (found via code audit while investigating the zone-bar report,
not yet re-tested in-game) — that's the immediate next step.

**Built the same session: `Core/SlashCommands.lua`, a `/pd inspect|qinspect|hinspect|pinspect [bs]`
diagnostic command** (matches the old codebase's exact convention, `bs` = also dispatch to
BugSack via `geterrorhandler()`, the pattern validated during the rewards phase). Reuses
`DiagnosticsRuntime`'s `BuildGeneralInspectReport`/`BuildProgressInspectReport`/
`BuildQuestInspectReport` (built 2026-08-25, never wired to a command until now) plus a new
`BuildHuntInspectReport` (Hunt Table active-state, raw pin count vs. scanned list with
each hunt's zone/reward summary, and `EventRuntime`'s otherwise-invisible private
interaction-tracking state via a new `GetHuntTrackingDebugState()` getter). `ainspect`
(achievement) not built — Full-scope, not testable on this account right now. Full
reasoning in `issues/rewrite_architecture.md` Decisions Log item 20.

**Live Prey Hunt stage/progress tracking — root-caused and fixed (2026-08-28), through two
rounds.** Round 1: `/pd wdebug` found the widget hook never installed
(`mixinHooked=false` despite the mixin existing) because the one-shot `ADDON_LOADED`
trigger ran before it was ready; `WidgetAdapter.GetWidgetStage()` now retries every call.
Also: ambush detection redesigned from a real live chat log to key off Blizzard's own
"Ambushed!" system message instead of guessing prey dialogue phrasing (which both missed
the real ambush and would have false-matched an unrelated NPC's line in the same log); the
quest's "Hunt your Prey" objective reaching `finished` now also force-confirms the final
stage as a widget-independent safety net; `sound.alert_cooldown_seconds` exposed in
Settings for the first time, 30→60s default. Full reasoning in Decisions Log item 21.

**Round 2 (still 2026-08-28): the bar still didn't update without a zone change.**
`Setup` turned out to essentially never fire this session at all (`widgetSnapshot` stayed
`nil` even with `mixinHooked=true`) — a new deep field dump added to `/pd wdebug` found
`progressState`/`tooltip` sitting as plain, always-current fields directly on the live
widget frame, no `Setup` call needed at all. `WidgetAdapter.GetWidgetStage()` now reads
these live off the frame as the preferred source (confirmed live: data is now always
accurate on demand) — but the bar still needed something to actually call
`RefreshPreyContext()` more often than incidental context events did. Rejected registering
`UPDATE_UI_WIDGET`/`UPDATE_ALL_UI_WIDGETS` for the whole tracked-hunt duration (unbounded,
unlike Hunt Table's already-fixed bounded watch) in favor of a plain, bounded
`C_Timer.NewTicker` (2s interval, `EventRuntime.lua`) that starts/stops with whether a hunt
is actively tracked. Full reasoning in Decisions Log item 22.

**CONFIRMED LIVE (2026-08-28): the round-2 fix worked — full stage 1→2→3→4 sequence
tracked correctly with no zone change needed, sounds played on each transition, bar hit
100%/stage 4 at the finish. The live Prey Hunt progress-tracking MVP milestone is
functionally complete.** One more gap found in the same test and fixed: an ambush leading
directly into the stage 3→4 transition played no sound, because the ambush gate required
`stage < 4` and the polling ticker had already raced ahead to stage 4 by the time the chat
message was processed. Removed the stage upper bound entirely (the "Ambushed!" system
message is already authoritative on its own) rather than trying to tune the race. Not yet
re-tested live.

**Two more found live right after, both fixed:**
1. A lingering glow/shine "aura" stayed visible on the default prey icon even after
   suppression hid the icon itself. Checked the old codebase's `main` branch for its
   suppression logic — it explicitly cancelled a separate `effectController` system;
   `WidgetAdapter.lua`'s `stopFrameAnimations` now does the same (via the widget's own
   `ClearEffects()` method, confirmed present) plus stops this client's actual animation
   sub-fields (the old code's hardcoded field names didn't match current structure).
2. Stage-transition sounds were replaying on every `/reload` for a hunt already past
   stage 1, regardless of current location — the previously-parked tradeoff (Decisions Log
   item 21) got resolved in favor of fixing it, since it caused a real, confusing symptom
   live. `SoundsRuntime`'s first-observation-per-quest-per-session now baselines silently
   instead of playing.

Also added **`/pd sinspect [bs]`** (product owner's request): shows the last 12 sound
play attempts (trigger, played/blocked, and why if blocked) — `SoundsRuntime` now records
every `playPath` call, not just successful ones.

**`sinspect` immediately proved its worth: caught a real ambush with zero sound.** Live log
showed `Ambushed!` in chat but `sinspect` showed *zero* ambush attempts at all (not even a
blocked one) — meaning `AlertsRuntime`'s `event == "CHAT_MSG_SYSTEM"` gate itself rejected
it before ever checking the message. "Ambushed!" is plausibly delivered as a different
event type (not confirmed which). Broadening to check every `CHAT_TRIGGER_EVENTS` type
would have reintroduced the exact false-positive already fixed once (Astalor Bloodsworn's
own "I suspect an ambush" dialogue) — fixed properly instead by requiring an *empty
sender* (no NPC-name attribution) alongside the "ambush" text match, which
distinguishes the real notification from any NPC's own dialogue regardless of event type.
Also closed the diagnostic blind spot that let this slip past `sinspect` in the first
place: `PlayAmbushSound`/`PlayBloodyCommandSound` now record a "blocked" entry even when
their own `_enabled` setting check stops them before reaching `playPath`.

**Ambush detection redesigned entirely (2026-08-28) — chat-message matching abandoned,
replaced with nameplate-based detection.** The sender-based chat fix above still didn't
work when re-tested live, and the wide-net diagnostic that followed it (a dozen extra
`CHAT_MSG_*` types plus `RaidNotice_AddMessage`/`UIErrorsFrame:AddMessage` hooks) also
caught nothing against a confirmed real ambush — three chat-based attempts in a row,
conclusively no chat/banner API reliably exposes "Ambushed!" in current content. Product
owner proposed the fix: detect the prey mob's own presence directly (RareScanner/
SilverDragon-style) instead of waiting on a message. `EventRuntime.lua` now registers
`NAME_PLATE_UNIT_ADDED` and forwards to a new `AlertsRuntime.HandleNameplateEvent(unit)`,
which compares the newly-visible nameplate's name against `state.preyTargetName` and plays
the ambush sound on a match. The old chat-matching function and the entire TEMP wide-net
block are removed. Full reasoning in Decisions Log item 30. **Not yet re-tested live** —
needs the product owner to trigger a real ambush and confirm the sound plays.

**Icon flash/pulse fix re-done (2026-08-28) — the previous fix (hooking
`PlayGainProgressAnim`) proved incomplete when re-tested live.** The icon still pulsed on
every progress gain. Root cause, more precisely this time: Blizzard's generic UIWidget
container can also show the icon through its own layout/pooling code, entirely separate
from the PreyHunt-specific mixin method that was hooked. Rather than chasing individual
Blizzard methods one at a time again, `WidgetAdapter.lua` now hooks the icon frame's own
`OnShow` script directly (`HookScript("OnShow", ...)`, a standard taint-safe pattern) —
this catches the icon becoming visible regardless of which code path caused it. The now-
redundant `PlayGainProgressAnim` hook was removed (single-source-of-truth, `OnShow` is a
strict superset of what it caught). **Current suppression behavior is still hardcoded, not
configurable** — a future toggle for users who want to see the flash is still a real
Full-scope follow-up, not built now. Full reasoning in Decisions Log item 31. **Not yet
re-tested live.**

**Also wired live (2026-08-28): `HuntScannerRuntime.OnPreyQuestEnded` was never actually
called from anywhere.** Product owner completed two Normal-difficulty hunts and correctly
expected the cached reward data to refresh (rewards can rotate on completion). Wired via
`EventRuntime.lua`'s `QUEST_TURNED_IN` dispatch, gated on `PreyQuestData`'s static table to
confirm it was a real Prey Hunt. Now clears the *entire* `rewardWidgetsByDifficulty` cache
(all 3 difficulties, not just the completed one) on any completion — deliberately not
trying to pin down which single difficulty changed, per the product owner's own "small
cost, just always do it" call. Full reasoning in Decisions Log item 27. Not yet
re-tested live.

**Also fixed live (2026-08-28): the bar was not appearing on The Coiled Isle for an active
Nightmare hunt the player was genuinely standing in.** Product owner correctly diagnosed
this themselves from `/pd inspect`/`/pd qinspect` output: `inPreyZone=false` even though
`isOnMap=true`, because `PreyContextRuntime`'s zone pre-filter (Section 8) was
short-circuiting to false and never reaching the authoritative check at all. Root cause:
the pre-filter's `expectedZone ~= playerMapID` was a raw equality check, but
`expectedZoneMapID` for this hunt had resolved to the broad continent map (2561,
Quel'Thalas — `HuntScannerRuntime`'s `GetQuestZoneID` fallback path) while `playerMapID`
was the specific leaf zone nested inside it (2512, The Coiled Isle) — always a mismatch by
raw equality even though the player was correctly in the zone. Fixed by adding
`MapContextAdapter.DoesMapContain(ancestorMapID, mapID)` (walks the `parentMapID` chain up
to 10 hops) and only short-circuiting the pre-filter to false when the maps are both
unequal *and* not nested.

**Re-tested live (2026-08-28) — found the same bug in the opposite direction, on a
different hunt (Janoa the Fang, Voidstorm).** This time `expectedZoneMapID=2479` (from the
Hunt Table pin's own position-based lookup, resolving to a specific named sub-area) was
*narrower* than `playerMapID=2405` (Voidstorm, the broader zone `GetBestMapForUnit`
reports) — the reverse of the Coiled Isle case, so the one-directional `DoesMapContain`
fix didn't cover it. This also silently broke the brand-new nameplate ambush detection
(below), since it also gates on `inPreyZone`. Fixed with a symmetric
`MapContextAdapter.AreMapsRelated(mapIDA, mapIDB)` (checks `DoesMapContain` both ways),
now used in place of the one-directional check. Full reasoning in Decisions Log items 29
and 32. **Not yet re-tested live.**

**A real ambush confirmed the nameplate sound fires (2026-08-28), which surfaced a design
problem, not a bug.** `/pd sinspect` showed 3 `trigger=ambush` attempts within ~41 seconds
(2 played, 1 correctly blocked by the 35s cooldown) — the cooldown gate working as
designed. But the product owner recognized the sound that fired was triggered by "Pack
Hunter" (a Season 2 mob, confirmed to replace **Bloody Command**, not Echo of Predation —
correcting an earlier same-session guess), not the hunt's own prey — and found it wrong to
route a mob unrelated to the true ambush mechanic through that same sound.

**Built a proper Mob Scanner instead of continuing to patch the ambush path (2026-08-28).**
Per the product owner's direction: Season 1's Bloody Command and Echo of Predation are
**renamed** (not kept alongside) to their real Season 2 identities — **Pack Ambush**
(mobs: Pack Scout, Pack Hunter) and **Exploding Corpse Snakes** (mob: Venom-Bloated
Python) — each gets its own dedicated, player-configurable sound
(`sound.pack_ambush_enabled`/`_path`, new `sound.exploding_corpse_snakes_enabled`/`_path`),
and both are detected the same nameplate-based way as the true ambush. `AlertsRuntime.HandleNameplateEvent`
now runs two independent checks per nameplate: the true-ambush check, and a new Mob Scanner
check with its own rule specified directly by the product owner — gated on
`QuestApiAdapter.GetQuestIsOnMap()` queried directly (bypassing the bar's `inPreyZone`
pre-filter entirely, sidestepping the two zone-hierarchy bugs above), and allowed for the
hunt's **entire duration**, not gated to specific stages ("unlike the ambushes they can
trigger until we are all the way done"). Not difficulty-gated either — the old Bloody
Command's nightmare-only restriction wasn't confirmed to carry over, and under-triggering
is worse than over-triggering here.

**A third zone false negative found immediately after (2026-08-28, Zul'Aman) — this time it
was the true-ambush sound itself, not the bar.** `isOnMap=True` and a confirmed real ambush
(stage genuinely advanced 1→2), but no sound — because the true-ambush check still gated on
`state.inPreyZone` (the same pre-filtered value Decisions 29/32 already patched twice for
the bar), not on `GetQuestIsOnMap()` directly like the Mob Scanner already does. Fixed the
same way: the true-ambush check now queries `GetQuestIsOnMap()` directly too. Full reasoning
in Decisions Log item 35.

**Resolved (2026-08-28): the bar now trusts isOnMap directly too, same as both sound
triggers.** Asked the product owner first, since the pre-rewrite codebase had a documented
opposite-direction bug (`isOnMap` true from broad quest-log membership alone, no real zone
match — a Zul'Aman hunt's bar showing while standing in Eversong Woods, the same zone
involved in this session's own bug). Product owner's only concern was whether calling
`GetQuestIsOnMap()` directly, every refresh, would be resource-intensive — confirmed it's
two lightweight pcall-guarded quest-log lookups, actually cheaper than the up-to-10-hop
`parentMapID` walk the removed pre-filter did. `PreyContextRuntime.RefreshPreyContext()`'s
zone-gating step no longer reads `expectedZoneMapID`/`playerMapID` at all —
`MapContextAdapter.DoesMapContain`/`AreMapsRelated` are now dead code and were deleted.
`expectedZoneMapID` is still captured/stored for Hunt Table zone display and diagnostics,
just no longer used as an `inPreyZone` gate. Accepted tradeoff: if the old
Eversong-Woods-style false positive resurfaces, the fix is scoped to one function. Full
reasoning in Decisions Log item 36. **Not yet re-tested live.**

**Confirmed working end-to-end (2026-08-28) except one new bug: the default prey icon
reappears with stale progress on hunt turn-in.** Product owner confirmed everything from
this session's fixes checked out from start to finish, then found this: `general.disable_default_prey_icon`
correctly hides the icon during a hunt, but turning the hunt in makes it visibly reappear
showing its last progress state — even though Blizzard's own icon is never shown at all
without an active hunt (product owner's own domain knowledge). Root cause: `PreyContextRuntime`'s
two early-return branches were explicitly un-suppressing (calling `WidgetAdapter`'s
un-suppress path, which itself calls `frame:Show()`) every time a hunt ended, trying to
"restore" an icon that never needed restoring. Fixed by removing both un-suppress call
sites — suppression is now only ever touched while a hunt is actively tracked. Full
reasoning in Decisions Log item 37. **Not yet re-tested live.**

**Restricted-instance audit, requested explicitly by the product owner (2026-08-28): "no
part of Prey is to function in any instanced zones."** Full audit found this already
comprehensively covered, not a gap — `PreyContextRuntime.RefreshPreyContext()` (master
gate), `EventRuntime`'s FAIL-CLOSED dispatch step (re-checks independently before every
event, including nameplate events), `EventRuntime.checkHuntInteraction()` (blocks Hunt
Table scanning, the taint-sensitive part), `AlertsRuntime.HandleNameplateEvent` (double
-checks directly), and `SoundsRuntime.playPath()` (final gate before any sound, regardless
of caller). No code changes needed — formalized as an explicit MVP acceptance line in
Section 15, with the full audit written up inline in Section 9 ("Fail-Closed Behavior in
Restricted Instances").

**Continuing toward MVP (2026-08-28): built `UI/Launcher.lua`, descoped `UI/EditMode.lua`
and `UI/ReportWindow.lua`.** Before porting either unbuilt MVP-table item wholesale, audited
what they'd actually add: `EditMode.lua`'s core function (auto-unlock + drag the bar during
Blizzard Edit Mode) turned out to already be built into `UI/BarFrame.lua`
(`EnableMouse((not lockBar) or editModeActive)`, from earlier bar work); its remaining
piece — a floating quick-settings mini-window — is a straight duplicate of
`UI/SettingsPanel.lua`'s existing General/Bar Display categories. `ReportWindow.lua` is
superseded by the `/pd` chat+BugSack flow, used successfully all session. Both descoped
from MVP (moved to Full-scope if still wanted) rather than built redundantly.
`UI/Launcher.lua` **was** built — nothing already covers a minimap/Addon Compartment entry
point: LibDataBroker/LibDBIcon optional integration (OptionalDeps, not bundled) with a
custom-drawn fallback button, left-click opens Settings (`SettingsPanel.OpenSettings()`,
new public function, shared with `/preydator`), right-click prints the general inspect
report to chat. New settings `general.minimap_hidden`/`minimap_angle`, with old
`currencyMinimapButton`/`currencyMinimapAngle` migrated forward. Full reasoning in
Decisions Log item 38.

**CONFIRMED (2026-08-28): the minimap button works live** — left-click opens Settings,
right-click prints the quick inspect report, both as built. Product owner also confirmed
`UI/EditMode.lua`'s descope directly: the desired behavior really is just "drag the bar
during Edit Mode, then return to whatever the lock checkbox says" — already fully covered
by `UI/BarFrame.lua`, no floating settings window wanted at all, not even later as
Full-scope. Both Section 15 rows are closed out for good. Full reasoning in Decisions Log
item 39.

**A real ambush miss (2026-08-28, the actual prey objective) — root cause still unknown,
but the diagnostic blind spot around it is fixed.** `/pd sinspect` showed zero entries at
all for the missed attempt (found the same mob again shortly after and it worked that
time). Zero entries meant `SoundsRuntime.PlayAmbushSound()` was never even called —
`AlertsRuntime.HandleNameplateEvent`'s own gates (polling active, restricted instance,
active quest, sounds enabled, `isOnMap`) all ran *before* the prey-name match check and
none of them recorded anything when they blocked, the same blind spot Decision 19 already
fixed once for `SoundsRuntime`'s own internal gates. Product owner theorized it might be
"old chat wiring" reacting differently since the mob spoke in chat the first time but not
the second — checked directly (grepped every active file for `CHAT_MSG`/chat event
registration) and confirmed zero live chat listeners remain anywhere, so it isn't literally
that. **Fixed the blind spot, not yet the underlying cause:** reordered the function so the
name-match check happens first (unrelated nameplates still bail with no logging, so this
doesn't spam the history), then every gate that can block a *confirmed* match now logs a
specific reason via a new `SoundsRuntime.RecordBlockedAttempt(key, detail)`. Next real
occurrence, `/pd sinspect` will show exactly which gate stopped it instead of nothing at
all — including whether the chat-dialogue correlation the product owner noticed lines up
with a real `isOnMap`/quest-state hiccup, rather than guessing further. Full reasoning in
Decisions Log item 40. **Not yet re-tested live.**

**Built an opt-in nameplate trace so the product owner can record and share raw data, not
just wait for another miss (2026-08-28).** `/pd sinspect` only ever sees actual
`PlayXSound` attempts — silent if a nameplate never even reached a match (e.g. if the
`NAME_PLATE_UNIT_ADDED` event never fired at all for the prey, still not ruled out).
Wired up `debug.pack_ambush_verbose` (existed as a Settings checkbox since the Decision 34
rename, never actually connected to anything) into a real 50-entry trace: every nameplate
seen while a hunt is active, with name/timestamp/match-status, readable via new
`/pd ninspect [bs]`. Off by default — the product owner turns it on, goes and finds the
mob, then dumps the trace. Full reasoning in Decisions Log item 41.

**ROOT CAUSE FOUND (2026-08-28), using the nameplate trace above.** The product owner ran
`/pd ninspect` across a couple of hunts and spotted it directly: a `name=Unknown | no
match` entry for the exact moment the real prey's nameplate first appeared, followed later
by the same mob's nameplate correctly matching once its real name had resolved. This is a
well-documented WoW timing quirk — `NAME_PLATE_UNIT_ADDED` can fire before the client has
cached a unit's name yet, most commonly for a mob that just became visible/spawned (exactly
what an ambush is). The one-shot name comparison happened to run during that window and
never got a second chance. Not chat, not old wiring, not zone/isOnMap — a pure client-side
name-caching race, invisible without the raw trace built specifically because `/pd
sinspect` alone couldn't see this class of miss. **Fix:** `AlertsRuntime.lua` now tracks
units seen as `"Unknown"` (keyed by unit token + `UnitGUID`, 30s bounded expiry) and
listens for Blizzard's own `UNIT_NAME_UPDATE` event to recheck once the name resolves,
GUID-verified since nameplate tokens are pooled/reused. This also retroactively explains
why finding the mob a second time always "just worked" throughout this whole session's
debugging saga — the second encounter's name had already resolved by then, disguising the
timing race as something else every previous time. Full reasoning in Decisions Log item
42.

**CONFIRMED LIVE (2026-08-28): two full Prey Hunts, start to finish, no errors.** All
sounds working (ambush, Pack Ambush, Exploding Corpse Snakes), nameplate scanning
issue-free, and the Hunt Table's reward cache updates correctly after completion (the
Decisions Log item 27 fix, confirmed live for the first time). The prey-icon-on-turn-in fix
(Decision 37) is also now confirmed — not seen again across 6 Prey Hunts since it landed.
**Every fix from this session is now live-confirmed. No known open bugs.**

The now-fully-replaced chat-text detection path (`isBloodyCommandMessage`, `CHAT_TRIGGER_EVENTS`,
`HandleChatEvent`) is deleted, not left dormant — along with `EventRuntime.lua`'s entire
`CHAT_EVENTS` dispatch category, since nothing consumed it anymore. Settings renamed
end-to-end (`SettingsStore`/`SettingsRuntime`/`UI/SettingsPanel.lua`), including updating
the old-schema migration path so an upgrading `main`-branch user's real Bloody Command
preference carries forward into the new Pack Ambush settings instead of being dropped.
Full reasoning in Decisions Log item 34. **Not yet re-tested live.**

**One item intentionally left unfixed, needs the product owner's call:**
`SoundsRuntime`'s stage-sound anti-replay tracking is session-lifetime only, so a hunt
already past stage 1 replays that stage's sound on every `/reload` — fixing it means the
very first stage of a genuinely *new* hunt would go silent instead (can't distinguish the
two cases with current state). Parked pending a decision on which tradeoff is preferred.

**Update (2026-09-02): every item in this paragraph except the bar items is now closed.**
HuntScanner grouping/sorting shipped and was live-confirmed (Decisions Log items 48-49,
Section 5c). Reward ordering and `hunt.reward_display_style` differentiation both shipped
the same day as this update (Decisions Log item 52) — the Hunt Panel itself has no known
open items left except achievement-earned live-testing (Section 5b/5c), which is blocked on
the product owner's character reaching that stage, not on code. Still genuinely open,
unrelated to the Hunt Panel: deciding `bar.show_spark_line`'s fate (Decisions Log item 7)
and the ambush/Pack-Ambush bar-text wiring (`text.ambush_prefix`/`pack_ambush_prefix`
settings exist but `BarRuntime` never reads them). `UI/EditMode.lua` is permanently closed
(Decisions Log item 39, not a deferred item), and `UI/Launcher.lua` is built and confirmed
working — neither belongs on this open-items list anymore.

**Four more Full-scope items logged 2026-08-28 (product owner's explicit choice: log now,
build later, not this session):** sound amplification (modeled on the "Better Fishing"
addon, exact mechanism not yet researched); slider value-number display in
`UI/SettingsPanel.lua` (every slider currently shows only its min/max endpoints, not the
current value); custom sound files — a real "Add File"/"Remove File" UI (the backing
`sound.custom_file_names` data/dropdown plumbing already exists, just no way to add to it;
product owner pointed at the old codebase as the reference to port); and the Text & Labels
category's two-column layout (currently one long single-column scroll — product owner
provided both a screenshot of the problem and a mockup of the fix: pair each Prefix field
with its Label field on the same row instead of stacking them). Full detail, including the
mockup's exact layout, in Decisions Log item 43 — that item is the one to read before
picking any of these four up.

See `issues/rewrite_architecture.md` Decisions Log items 6-19 for the full design
reasoning (accessibility-theme correction and fix, `BarFrame`'s fresh-design rationale, the
label-mode/lock-gate/Edit-Mode/position-schema decisions, `SettingsPanel`'s
native-API-plus-hybrid-canvas design, the critical PLAYER_LOGIN-deferral rule for any
future file with file-scope self-init, `HuntTablePanel`'s MVP-scope/Subscribe/auto-dock
decisions, the "modern appearance"/vertical-orientation scope calls, the
`StaticPopupDialogs` taint fix, the Hunt Table interaction-tracking root cause/fix, the
`hunt.preview_enabled` Settings-preview toggle, the zone-resolution root cause/fix, and the
reward display build including the taint-safety verification for real item/container
icons), and `issues/bar_rendering_research.md` for the old-code research several of those
decisions were based on.

---

## 5b. Achievement signals built (2026-09-01) — the account-level blocker cleared

The product owner now has a live hunt with a completable achievement, unblocking the one
Section 15 full-scope item that had been explicitly parked for lack of a way to test it
(see the "Achievements moved to Full-scope" note in Section 5 above). Built this session,
per Decisions Log item 44 in `issues/rewrite_architecture.md` (full design reasoning
there):

- New `Core/Adapters/AchievementAdapter.lua` — sole Blizzard API boundary for
  `GetAchievementInfo`/`GetAchievementCriteriaInfoByID`.
- `HuntScannerRuntime.lua` resolves each hunt's still-needed achievements from
  `PreyQuestData`'s existing tables, session-memoized per questID, wiped wholesale on a new
  `ACHIEVEMENT_EARNED` event (`EventRuntime.lua`).
- Gating is whole-achievement completion only (not per-criteria) — ported faithfully from
  the old codebase's own live-validated behavior, not redesigned.
- `HuntTablePanel.lua` renders an icon+count badge directly above each row's Accept button
  (the product owner pointed out that space was empty) with a hover tooltip listing names.
- New `hunt.achievement_signals_enabled` checkbox in `UI/SettingsPanel.lua`'s Hunt Scanner
  category (the setting itself already existed from earlier scaffolding).
- `luacheck`: 0 warnings/0 errors across all 5 touched/new files
  (`Core/Adapters/AchievementAdapter.lua`, `Modules/HuntScanner/HuntScannerRuntime.lua`,
  `Core/Runtime/EventRuntime.lua`, `Modules/HuntScanner/HuntTablePanel.lua`,
  `UI/SettingsPanel.lua`). No warning-561 concern anywhere (`Preydator.lua` bootstrap is
  still ~50 lines).

**First live test (2026-09-01) — achievement detection itself confirmed correct, but the
badge showed on every hunt of a difficulty, including already-killed targets.** Root cause
and fix in Decisions Log item 45: gating was whole-achievement completion only, but the
Mode I/II/III meta achievements each cover ~30 targets, so they stay incomplete (badge
showing everywhere) until literally all are done. `HuntScannerRuntime.computeAchievementNeeds`
now also gates on this hunt's own per-criteria completion (new `AchievementAdapter.IsCriteriaComplete`)
-- a hunt only counts as needed when both the achievement overall AND this specific
target's own criterion are incomplete. Same round: `ACHIEVEMENT_ICON_SIZE` doubled
(16→32, icon only, not the count text) per the product owner's request, and
`/pd hinspect` now lists each hunt's `achievementNeeds` (count + one line per achievement
ID/name) plus the relevant settings, for future troubleshooting. **Not yet re-tested
live** -- next step is confirming the badge now only appears on hunts whose specific
target is still outstanding, and that the enlarged icon looks right.

**Second round (2026-09-01, same day): `/pd hinspect`'s new output immediately proved its
worth.** Product owner pasted a full dump — confirmed Decision 45's fix works correctly for
the ~90 hunts `PreyQuestData` already maps (only the one genuinely outstanding target,
Crusader Luxia Maxwell/Normal, showed a need; everything else correctly showed 0). But 4
Nightmare hunts (questIDs 95021-95024, not in `PreyQuestData` at all -- new content added
since that table was last updated) still showed needed for Nightmare Mode III despite those
specific targets already being killed. Cause: no table entry means no `criteriaID`, so the
per-criteria check had nothing to verify against and silently fell back to
whole-achievement-only gating for just these 4. Fixed (Decisions Log item 46):
`computeAchievementNeeds`'s Mode I/II/III bucket now requires a known `criteriaID` before
running at all -- unverifiable is now treated as "don't show," not "guess needed." Also
tightened the achievement icon-to-count gap (`-2` → `-1`) per feedback. **Follow-up, not
done now:** `PreyQuestData.lua` is likely missing entries for these 4 (and maybe other)
new questIDs -- adding them would let the badge cover these hunts precisely instead of
skipping them, whenever the product owner wants to source the real criteriaIDs.

**CONFIRMED LIVE (2026-09-01): achievement badges now work correctly on the real Hunt
Table.** Product owner confirmed the per-criteria fixes (Decisions Log items 45/46)
resolved the false positives. Follow-up requested and built same session: dropped the
in-row count text, icon-only now, count + achievement names moved entirely to the hover
tooltip (title line reads "Achievements Needed (N)"). Full reasoning in Decisions Log item
47.

**Marked tentatively complete (2026-09-01), not fully closed.** The product owner is
testing on their only account with an in-progress achievement, so the one thing still
unverified is the `ACHIEVEMENT_EARNED` cache-wipe path -- does the badge actually disappear
the instant the achievement is earned -- since that's a single, non-repeatable real-world
event they can't safely retry if it doesn't work (a second test account is in progress for
exactly this). Everything else (badge display, gating correctness, tooltip, icon-only
layout) is live-confirmed. Revisit this one path once the second account is ready, or if a
stale badge is ever reported after a real completion. The only other known gap is the 4
unmapped Nightmare questIDs (95021-95024) noted above -- a `PreyQuestData.lua` data
task, not a bug.

## 5c. HuntScanner grouping/sorting built (2026-09-01) — full collapsible headers

Next item picked off the open-items list (Section 5's "HuntScanner grouping/sorting...
remain open Full-scope items"). Product owner chose the highest-effort of three offered
options: full collapsible group headers matching the old addon's exact feature, not just
sort-and-cluster or static headers. Full design/porting reasoning in Decisions Log item 48
of `issues/rewrite_architecture.md`; short version:

- `HuntScannerRuntime.GetGroupedDisplayList()` (new) is the sole owner of grouping/sorting,
  faithfully porting the old `Modules/HuntScanner.lua` algorithm rather than redesigning it
  -- including preserving the old code's quirk that group *order* (Nightmare, then Hard,
  then Normal for difficulty; alphabetical for zone) never actually read
  `hunt.sort_direction`, only the hunts *within* a group do.
- New `HuntScannerRuntime.ToggleGroupCollapsed(groupKey)` persists through
  `Settings.Set("hunt.collapsed_groups", ...)` (new setting, migrated from the old
  `huntScannerCollapsedGroups` key).
- `HuntTablePanel.lua` gained a shorter header-row style (24px vs. a real hunt row's 56px)
  and switched from fixed `index * ROW_HEIGHT` row positions to an accumulated `yOffset`,
  since row height is no longer uniform. `MAX_ROWS` bumped 20→24 for the extra header rows.
- The `hunt.preview_enabled` preview path deliberately stays flat/ungrouped.
- `luacheck`: 0 warnings/0 errors across `HuntScannerRuntime.lua`, `HuntTablePanel.lua`,
  `SettingsStore.lua`, `SettingsRuntime.lua`.

**Not yet tested live** -- next step is confirming in-game that both grouping modes
(difficulty/zone), all three sort fields/directions, and collapse/expand (including that
it persists across a reload) work as expected.

**Follow-up, same day: on-panel controls + zone naming fixes (Decisions Log item 49).**
Product owner didn't want to need Settings open just to change grouping/sorting -- added
three cycle-through buttons directly on the Hunt Table panel (Group/Sort/Direction), all
writing through the same `hunt.group_by`/`sort_by`/`sort_direction` settings
`HuntScannerRuntime` already reads, so they and Settings stay in sync automatically.
Separately: mapID 2561 was displaying Blizzard's own name "Quel'Thalas" (meaningless to
most players) -- now shows "The Coiled Isle" via a new, single-source-of-truth
`HuntScannerRuntime.ResolveZoneDisplayName()` that both the panel and `/pd hinspect` route
through. Zone sorting/grouping also now ignores a leading "The " when deciding order (but
never in the displayed text) -- "The Coiled Isle" sorts under C, not T.

**CONFIRMED LIVE (2026-09-01): the three panel buttons work, and every setting involved
(group/sort/direction, plus collapsed-group state) persists correctly across both a
`/reload` and a full relog.** HuntScanner grouping/sorting (Decisions Log items 48-49) is
now fully closed out -- no known open items on this feature.

**Achievement name-matching fallback added (2026-09-02), closing the "new hunts need a
manual PreyQuestData entry" gap from earlier.** Product owner asked why scanning doesn't
already give us everything needed -- it does for questID/title/zone, but not the
achievement criteriaID (a Blizzard achievement-system number, not quest data, with no
API mapping a questID to it directly) -- that's what `PreyQuestData`'s static table sources
by hand. New `AchievementAdapter.GetAllCriteria()` + `HuntScannerRuntime.resolveFallbackCriteriaID()`
now match a hunt's own title against its achievement's criteria labels (normalized
text match) when the static table has no entry, instead of leaving the gap permanent.
Confirmed locale-safe by construction (both compared strings are Blizzard's own live
client-locale text, nothing addon-hardcoded). **Surfaced, not fixed, a separate pre-existing
locale gap:** `resolveDifficulty`'s own text-fallback searches for the literal English
words "nightmare"/"hard"/"normal" -- would misdetect on a non-English client. Flagged for a
future pass. Full reasoning in Decisions Log item 50. **Not yet tested live** -- no current
hunt/locale combination to exercise the fallback path against.

**The surfaced locale gap itself is now fixed (2026-09-02, Decisions Log item 51).**
`resolveDifficulty`'s text-fallback now also matches against
`LocalizationAdapter.L("Nightmare"/"Hard"/"Normal")`, not just the literal English words --
ported directly from the old codebase's own already-validated `AddToken` approach rather
than invented fresh. Confirmed `Locales/*.lua` already has real translations for these
exact keys in 8 of 11 locales. `koKR.lua`/`zhCN.lua` only have compound keys ("Normal
Difficulty") today -- explicitly left as a known gap for a native speaker to fill, not
guessed at. **Not yet tested live** (no non-English client available) -- but this is a
faithful port of the old addon's own field-tested fix, not new/unverified design.

**Reward ordering + `reward_display_style` differentiation shipped (2026-09-02, Decisions
Log item 52), closing out the Hunt Panel.** Product owner asked what was left before
signing off -- these two cosmetic items were the only remaining ones.
`HuntScannerRuntime.RefreshFromAdapter` now sorts `rewardEntries` by name (quantity as
tiebreaker) so a hunt's reward row always renders in the same order. Since
`hunt.reward_display_style` is new to the rewrite (no old-addon feature to port), its
visual meaning was confirmed with the product owner rather than guessed: `icon_count`
drops the per-icon quantity number (icons only, quantity still on hover), `text_only`
replaces the icon row with one comma-separated line
(`"10x Reward A, 1000x Reward B, Bonus item reward"`).

**Live test, same day: `text_only` rejected; `icon_inline`/`icon_count` turned out to be
swapped, not confirmed-correct as first recorded here.** Product owner tried all three --
`text_only`'s plain comma-separated line was called "not really viable" for this row and
**removed entirely (Decisions Log item 53)**, not left dormant:
`HuntTablePanel.buildRewardText` and `row.rewardText` are deleted, `applyRow`'s reward
dispatch is back to a single `applyRewardIcons` call, and `text_only` is gone from both the
Settings dropdown and `SettingsRuntime`'s allowed-values list (anyone with it already saved
self-heals to `icon_inline` automatically). The other two were then found to behave
backwards from their names ("Icons Inline" showed icon+quantity, "Icon + Count" showed
icons only) -- **corrected in the same session (Decisions Log item 54)** by flipping
`applyRow`'s dispatch condition: `icon_inline` is now icons-only (hover for quantity),
`icon_count` is icon-plus-quantity-inline (still repeated on hover).

**Also from item 54: reward order needed to be difficulty-independent, not just
scan-independent.** Item 52's name-based sort made one hunt's own row stable, but different
difficulties have differently-named rewards, so the same reward *category* could still
land in a different slot between difficulties. Sort key is now category-first (`currency` /
`item`, from Blizzard's own `.rewardType` field, now preserved instead of dropped; anything
untyped buckets as "other" in between), name/quantity only as a tiebreaker within one
category. **The exact bucket order is a judgment call, not confirmed with the product
owner** -- flag if it doesn't look right live, it's a one-line change. **Not yet tested
live for either fix in this update.**

**Reward sort replaced again, same day (Decisions Log item 55) -- product owner asked if
chest-reward scanning had regressed.** They reported seeing every reward except the chest
and asked directly. Confirmed no: `HuntTableAdapter.GetRewardWidgets`' item/container
scanning (Decisions Log item 19) is untouched. The actual issue was item 54's own
type-based bucket order sorting all currencies together alphabetically, which put a
`"...Mistcrest"` currency before `"Preyseeker's Journey"` -- not the intended result once
spelled out. Replaced with the product owner's exact hand-specified order: `"Coffer Key"`
first, `"Preyseeker's Journey"` second, any `"Mistcrest"`-named currency third (alphabetical
among themselves), unmatched fourth, anything with `"Chest"`/`"Bag"` always last. New
`HuntScannerRuntime.namedRewardPriority()` (case-insensitive name-substring match) replaces
the same-day type-based version; the now-unused `rewardType` field item 54 added was
removed again. **Not yet tested live** -- including whether this actually fixes the
chest's visibility or something else (e.g. row-width truncation) is also involved; flagged
to check `/pd hinspect`'s per-hunt `rewards=N` count if it's still not showing.

**Chest/bag reward missing entirely, not just misordered -- root-caused (2026-09-02,
Decisions Log item 56).** Product owner confirmed after item 55's reorder that the chest
never showed at all for any hunt, despite being visible on the real quest. Working
hypothesis (matches this project's recurring "Blizzard widget not populated yet at the
instant we read it" pattern): `HuntTableAdapter.GetRewardWidgets`' single synchronous peek
can catch the reward pool before its item/container widget finishes populating, and since
the result was cached **unconditionally** per difficulty for the whole session, one
incomplete first peek permanently dropped the chest with nothing to ever re-check it.
**Fix:** cross-check the peek against `QuestApiAdapter.GetQuestRewardSummary`'s independent
`hasBonusItemReward` signal (reliable pre-accept) before caching -- if it says an item
should exist but wasn't found, use the peek for just this render pass (falls through to
the generic mystery placeholder in the meantime) but don't lock it into the cache, so the
next rescan gets another chance. **Not a confirmed root cause, just the best-fitting
hypothesis** -- if the chest is still missing after this, next step is a raw diagnostic
dump of the dialog's reward-pool widgets for a known-missing hunt, not another guess.
**Not yet tested live.**

**Real cause of the Nightmare-only missing chest found: a 4-icon row cap, not item 56's
widget-timing race (2026-09-02, Decisions Log item 57).** Product owner reported the chest
now shows for Normal/Hard but not Nightmare, and Nightmare has 5 distinct rewards --
pointed straight at `HuntTablePanel.MAX_REWARD_ICONS = 4`, which silently truncates
anything past the 4th slot. Since the chest always sorts last (item 55's
`namedRewardPriority`), any 5-reward difficulty always loses exactly that one. Bumped to 6
(one past the known max of 5). **Flagged, not fixed:** a fully-populated 5-icon row likely
runs close to or past the Accept button at the default 336px panel width -- not confirmed
live, but the pixel math makes it plausible. Revisit if the product owner sees actual
overlap. **Not yet tested live.**

**Hunt Panel signed off (2026-09-02), one item carried forward, pending re-confirmation of
today's corrections.** With `text_only` removed and the display-style/ordering bugs fixed,
the Hunt Panel has no known open items left except the achievement-earned live-update path
(Section 5b/5c) -- blocked on the product owner's character reaching that stage, not on
anything code-side -- plus confirming today's two corrections actually look right in-game.

## 5d. Achievement system fully closed out (2026-09-03) -- the account-level blocker
mentioned throughout Section 5b/5c is gone; every open item is now resolved and live-confirmed

The product owner's account reached a completable achievement, unblocking real end-to-end
testing. Two real bugs found and fixed, one architectural gap discovered and closed, full
detail in `issues/rewrite_architecture.md` Decisions Log items 58-59:

- **Tooltip bug fixed:** the achievement badge tooltip was showing the kill-target's name
  (e.g. "Magister Sunbreaker") instead of the achievement's own name (e.g. "Prey: Mad
  Magisters (Hard)") -- `HuntScannerRuntime.lua` was preferring the criterion's own label
  over `AchievementAdapter.GetAchievementName`. Fixed; the now-unused adapter function was
  removed.
- **New achievement family discovered and wired in:** live-testing surfaced 4 questIDs
  (95021-95024, a new side questline behind intro quest 96004) that don't belong to the
  Mode I/II/III series at all -- they're covered by two separate achievements (63451
  "Scales for Days", 63452 "Fangs for the Memories") the addon had no way to discover on
  its own. Resolved by cross-referencing the Plumber addon's own shipped data
  (`Modules/HuntTable.lua`/`Modules/Shared/SharedData.lua`) rather than guessing or
  scraping Wowhead -- see memory `preydator-quest-achievement-mapping` for the reusable
  workflow this established. New `PREY_HUNT_ACHIEVEMENT_OVERRIDES_BY_QUEST` table +
  `computeAchievementNeeds` branch, mutually exclusive with the Mode series per quest.
- **CONFIRMED LIVE:** completing quest 95023 (Batani the Scaled) cleared quest 95024
  (Kadani the Claw)'s badge on the very next `hinspect`, no `/reload` in between -- closes
  the `ACHIEVEMENT_EARNED` cache-wipe path Section 15 had marked tentative since
  2026-09-01, and reveals "Scales for Days" only needs one of its two paired targets, not
  both (a real design detail, not a bug). Per-criteria Mode I/II/III gating also confirmed
  still tracking correctly as real progress accrues (Normal-tier `achievementNeeds` dropped
  3->2 after an additional real completion). Full hunt lifecycle (accept, bar stage
  tracking, ambush sound, turn-in) reconfirmed on this same newer-content hunt too, not
  just the original 30-target roster.

**No known open items left in the achievement system.** Section 15's achievement row is
updated from "✅ (tentative)" to a plain "✅".

## 5f. Product owner's prioritized order for what's left before full release (2026-09-03,
updated 2026-09-04 -- see the status note after each item)

Given directly, after a review of every open item across Sections 4/5/15 as of this point.
Read top to bottom as the actual next-up order, not just a backlog dump:

1. ~~**Commit the branch.**~~ **DONE.** Two commits landed 2026-09-03/09-04
   (`e09e583`, `c74fb36`), covering everything through this session's vertical bar,
   text-box, icon-suppression, and custom-sound work. `rewrite/v2-architecture` no
   longer has zero history.
2. ~~Lower-priority/cosmetic backlog, batched together: custom sound file add/remove UI,
   the Text & Labels category's two-column layout, and sound amplification/loudness-boost
   research.~~ **DONE, fully signed off.** Text & Labels layout, custom sound file UI, and
   sound amplification (Decisions Log items 61-62, 67-68) are all **CONFIRMED LIVE**
   (2026-09-04) -- no known open items on any of the three.
3. ~~**Ambush/Pack Ambush bar-text wiring.**~~ **DONE, CONFIRMED LIVE 2026-09-06**
   (Decisions Log item 78): `BarRuntime` swaps in `text.ambush_prefix`/`pack_ambush_prefix`
   + a rendered suffix template for ~6 seconds whenever the corresponding sound actually
   plays, then reverts to normal stage text. Product owner triggered both a real ambush
   and a real Pack Ambush and confirmed the swap/revert worked both times. No known open
   items.
4. `koKR`/`zhCN` difficulty-detection locale gap -- needs a native speaker, not a guessed
   translation (Section 5c). **Still open**, blocked on finding a native speaker, not on
   engineering effort.
5. ~~`bar.orientation = vertical` visual QA pass~~ **SIGNED OFF 2026-09-04** (Decisions Log
   item 66) -- fill gradient, percent text, and stage label text all confirmed correct
   live. No known open items.
6. ~~**Delete the old `Modules/HuntScanner.lua` monolith** (5045 lines, only partially
   superseded) -- still open, still last on purpose.~~ **DONE (2026-09-04).** Confirmed
   fully superseded (grouping/sorting/achievements/rewards all live-tested in the rewrite),
   then `git rm`'d along with five other old off-.toc files (`DebugInspect.lua`,
   `EditMode.lua`, `ReportWindow.lua`, `Settings.lua`, `SlashCommands.lua`) once grep
   confirmed zero active-file references to any of them. Full reasoning in Decisions Log
   item 75.

**New, product-owner-initiated cleanup pass (2026-09-04), beyond the original punch list:
old code + locale file audit, fully closed out.** Alongside the six old module files above,
audited every `Locales/*.lua` file against the real set of 200 keys the rewrite currently
calls `L(...)` with. `deDE`/`esMX`/`frFR`/`itIT`/`ptBR`/`zhTW` were already clean. Fixed a
real bug in `esES` (translated "AMBUSH" entry had silently stopped matching the code's
actual key, `"AMBUSH: "`) and removed one genuinely dead entry from `ruRU` (an old Warband
feature, permanently out of scope). Regenerated `enUS.lua` (previously 100% inert but
listing ~500 stale example keys from the pre-rewrite Currency/Warband/Options UI) to
reflect the real current key set. For `koKR`/`zhCN` -- large, real, credited translations
built almost entirely for old-codebase features -- flagged the scale directly to the
product owner rather than deciding alone; **chose to strip both to their still-used
subset**, same as the others. Also found and fixed a genuine pre-existing bug along the
way: `zhCN.lua` had assigned two different translations to the same key (`"Vertical"`),
with only the later one ever actually taking effect (Lua overwrites, doesn't merge) --
kept the effective one, dropped the dead duplicate. Full reasoning in Decisions Log item
75. `luacheck`: 0 warnings/0 errors introduced across every touched file.

**Dropped from consideration:** `bar.show_spark_line` (Section 15) -- explicitly deprioritized
out of scope for now, not merely deferred like the items above.

**Remaining, in order: #3 (ambush bar-text wiring, the one genuine functional gap left), #4
(locale, blocked on a native speaker), #6 (old monolith cleanup). Item 2 is fully closed.**

**New item found live (2026-09-04), not on the original list: a fourth zone false negative,
this time isOnMap itself was wrong, not a pre-filter heuristic bug.** Product owner found a
PvP-optional sub-zone in Voidstorm where a genuinely active hunt (`0/1 Hunt your Prey`,
`isOnQuest=true`) reported `isOnMap=false` for the whole encounter via `/pd qinspect`, while
Blizzard's own default prey icon stayed visible there the entire time -- direct evidence
`isOnMap` isn't authoritative for every zone shape, contradicting item 36's working
assumption. Fixed by adding a second, independent Blizzard signal
(`WidgetAdapter.IsPreyWidgetVisible()`, reading whether Blizzard's own prey-hunt widget
frame currently wants to be shown) as a fallback ONLY when isOnMap is a confirmed `false` --
new `PreyContextRuntime.ResolveQuestOnMap()` is the single source of truth both the bar's
zone-gating step and `AlertsRuntime`'s ambush/Mob-Scanner checks now go through, so one fix
covers all three. `/pd qinspect` now shows both `isOnMap` (raw) and `resolvedIsOnMap`
(post-fallback) so a future divergence is visible directly. Full reasoning in
`issues/rewrite_architecture.md` Decisions Log item 69. `luacheck`: 0 warnings/0 errors
across all 4 touched files. **Not yet re-tested live** -- next step is the product owner
re-checking `/pd qinspect` in that same Voidstorm sub-zone to confirm `resolvedIsOnMap=true`
and that the bar/sounds actually work there now.

**Retested live, came back `resolvedIsOnMap=false` again -- the fallback itself didn't find
anything.** Widened `WidgetAdapter.captureLiveFrames()` (which `IsPreyWidgetVisible()` relies
on) to scan all three widget container names `DebugWidgetState`'s own diagnostic already
checks, not just one -- a free, read-only, purely additive change, unconfirmed as the actual
fix since the product owner progressed past the failing state (reached the hunt's final
stage, `isOnMap` came back `true` on its own) before it could be retested in the act. Full
reasoning in Decisions Log item 70. **Genuinely open** -- next occurrence, check
`/pd qinspect`'s `resolvedIsOnMap` line: `true` confirms this fix, `false` again means it's
a real Blizzard-side limitation for this zone shape, not something to keep patching.

**New always-on `/pd zinspect [bs]` trace added (2026-09-04), same session, at the product
owner's suggestion.** Manual `/pd qinspect` checks depend on running the command at the
right moment, which is exactly why item 70's retest was inconclusive -- the failure resolved
on its own before it could be checked again. `PreyContextRuntime` now passively records
(bounded, 20 entries, no setting to remember to enable) every time the raw `isOnMap` answer
is `false`, alongside a `WidgetAdapter.GetVisibilityDebugInfo()` snapshot (was a widget frame
found at all, was suppression active, was it directly shown, how recently was it last
shown) -- so the NEXT time this zone issue happens, the data needed to actually diagnose it
is already captured, no need to catch it live. Full reasoning in Decisions Log item 71.
`luacheck`: 0 warnings/0 errors. **Not yet tested live** -- next Voidstorm-style occurrence,
run `/pd zinspect` and see what it recorded.

**`/pd zinspect` proved its worth immediately -- the trace showed the real bug wasn't the
widget-container scan at all.** Product owner ran it live (questID 91251): all 20 entries
showed `iconFrameFound=true`, meaning the widget was found consistently the whole time --
item 70's container widening wasn't the fix that was needed. The real defect: Blizzard only
re-triggers `OnShow` on the icon roughly every ~14.6s (observed directly in the trace), not
every ~2s as first assumed, but `WIDGET_RECENTLY_SHOWN_WINDOW` was only 6s -- so
`resolvedIsOnMap` correctly followed that too-short window and flickered `false` for about
half of every cycle even though the player never left the zone. Fixed by raising the window
to 20s, comfortably clearing the observed gap -- a data-derived fix, not another guess,
made possible specifically because the new trace captured the real cadence. Full reasoning
in Decisions Log item 72. `luacheck`: 0 warnings/0 errors. **Not yet re-tested live** --
next occurrence, `resolvedIsOnMap` should stay `true` continuously instead of flickering.

**Item 72's window fix retested, disproven outright by two more live traces -- Blizzard's
`OnShow` has no predictable cadence at all (one sample: 70+s with zero re-triggers), and a
real combat-lockdown gap was found and fixed instead (2026-09-04).** No fixed window number
was ever going to work reliably. Cross-referencing `/pd iinspect` (to check whether
`desiredSuppression=true` in the traces was a settings-sync bug -- it wasn't; the setting
really is on) surfaced the actual missing piece: the product owner was repeatedly blocked by
`suppress_blocked_combat` -- Preydator's suppression `Hide()` cannot run at all during combat
(an existing, accepted restriction, Decisions Log item 63), so `IsPreyWidgetVisible()` should
have trusted a direct `IsShown()` read in that state (untouched by Preydator) but never
checked combat status at all. **Fixed:** now checks `InCombatLockdown()` and trusts a direct
read whenever suppression isn't actually able to touch the frame (setting off, or blocked by
combat) -- the unreliable recency fallback is kept only as a harmless secondary catch, not
the primary signal anymore. The product owner also pointed out combat is one of the core ways
a hunt progresses in the first place (not incidental) -- meaning this fix likely covers the
bulk of real playtime in this zone shape, not a narrow slice; the genuinely unsolved
remainder narrows to "suppressed AND out of combat AND no recent OnShow." New `inCombat`
field threaded through `/pd zinspect`'s trace so this can be verified directly next time.
Full reasoning in Decisions Log item 73. `luacheck`: 0 warnings/0 errors across all 3 touched
files. **Not yet tested live.**

**New "confirmed active" latch, built from the product owner's own diagnosis of the actual
symptom (2026-09-04).** They pinned it down precisely: the bar only ever appeared in brief
windows right after a container/ambush/Pack Ambush/Exploding Corpse Snakes event (all of
which tend to coincide with combat starting -- exactly item 73's now-reliable window), then
vanished again the moment that window closed -- "if we can show it during those brief
windows why can we not show it the entire time." Added a bounded 120s latch:
`PreyContextRuntime.ResolveQuestOnMap` now remembers the last time a quest was confirmed
in-zone (via isOnMap or the widget fallback) and, if both signals go false again shortly
after, trusts that recent confirmation instead of flipping off immediately. Deliberately
bounded, not sticky for the whole hunt -- an unbounded version would reintroduce the exact
false-positive shape (bar staying on well after actually leaving) that caused the old
pre-rewrite codebase's Eversong Woods bug. `/pd zinspect` now shows `resolvedVia`
(`widget`/`latch`/`none`) and `latchAgeSeconds` so it's directly visible which mechanism
resolved each moment. Full reasoning in Decisions Log item 74. `luacheck`: 0 warnings/0
errors. **Not yet tested live** -- next occurrence, the bar/sounds should stay continuously
on through normal combat gaps instead of flickering; also watch for the opposite failure
(staying lit noticeably after genuinely leaving), which would mean shortening the window.

**CONFIRMED LIVE (2026-09-04): the 120s latch works well.** Product owner tested in the same
Voidstorm zone -- no more flickering, no reported false-positive (bar staying lit after
leaving). `CONFIRMED_ACTIVE_WINDOW_SECONDS = 120` is signed off, not just a starting guess
anymore. Documented as a known limitation (not a bug) in `CHANGELOG.md`'s Known Limitations
section: Blizzard's own map-tracking API can misreport location in a small number of zone
shapes, mitigated by the widget-visible fallback + latch, with a brief flicker still
possible right at a hunt's very start before those signals catch up.

**Also CONFIRMED LIVE the same session: sound amplification (item 2) and the custom sound
file Add/Remove UI both work correctly.** Both are now fully signed off, not just built --
no known open items on either. Item 2 on the Section 5f punch list is fully closed.

**Clarified, not a new confirmation: "Pack Ambush text works" refers to the Settings ->
Text & Labels editbox saving/persisting correctly** (the blank-textbox bug fixed and
confirmed earlier this session, Decisions Log items 64-65) -- NOT the separate, still-open
punch-list item 3 (the bar itself changing its displayed text during a live Pack Ambush).
Verified directly against current code (`Core/Runtime/BarRuntime.lua` still has zero
references to `text.ambush_prefix`/`text.pack_ambush_prefix`) before accepting this as
confirmation, rather than assuming the report meant the bigger feature. **Item 3 remains
the one genuine open functional gap** -- unchanged from before this session.

## 5g. Item 2 fully closed; icon-reappearing report investigated and closed as a known
limitation, not a bug (2026-09-04)

Full detail in `issues/rewrite_architecture.md` Decisions Log items 62-63. Short version:

- **Vertical bar confirmed fully working live** -- both the gradient-rotation and
  percent-text fixes from the prior session held up under real testing.
- **Text field persistence confirmed holding** ("the stage text is holding") after
  porting the old codebase's round-trip-confirm editbox pattern (re-displays via
  `getter()` after every commit) on top of the earlier `OnEditFocusLost` fix.
- **Blank text box bug: actual root cause found and fixed, not a data/timing bug at all**
  (Decisions Log items 64-65). A `Settings.Subscribe` refresh alone (item 62) wasn't
  enough; an `OnShow`-based follow-up attempt was tried and confirmed to make things
  *worse* (no box showed text at all afterward, reverted immediately). Live diagnostic
  prints then proved every box's `getter()`, `PreydatorDB`, and even the box's own live
  `GetText()`/`IsShown`/`GetAlpha` were all completely correct the whole time -- this
  was a known WoW `EditBox` rendering quirk (text set before the box's on-screen width
  settles can leave it scrolled out of the visible view) fixed with
  `SetCursorPosition(0)` after every `SetText` call. **CONFIRMED LIVE 2026-09-04** --
  product owner confirmed text is working correctly, including custom text surviving a
  reload. No known open items on this bug.
- **Second "Restore Default Names" button added to Text & Labels itself** (top-right),
  alongside the existing one in Advanced.
- **Custom sound file Add/Remove UI built** -- `SoundsRuntime.AddCustomSoundFile`/
  `RemoveCustomSoundFile`, ported normalize/validate rules from the old codebase, UI in
  Advanced matching where the old app had it. **Not yet tested live.**
- **Item 2 on the priority list (Section 5f) is partially closed**: Text & Labels layout
  and the custom sound UI are both done; sound amplification research (the third
  sub-item) was never picked up this session, still open.

**Item 2 fully closed (2026-09-04): sound amplification built.** Modeled on the Better
Fishing addon (product owner's own reference) — new `Core/Adapters/SoundAdapter.lua`
`BoostVolume`/`RestoreVolume` functions temporarily mute ambience/music/pet-sound CVars and
push SFX+Master volume to a user-chosen scale while a Preydator alert plays, ref-counted so
overlapping alerts don't restore early; `SoundsRuntime.playPath()` triggers it, gated on new
`sound.amplify_enabled` (default off)/`sound.amplify_scale` settings, with a new checkbox +
slider in Settings → Sound & Alerts. Deliberately diverges from Better Fishing's own
"boost for the whole indeterminate wait" model — Preydator instead boosts for a fixed ~4s
window per alert via `C_Timer.After`, since muting music/ambience for a hunt's entire
multi-minute duration would be too intrusive. Full reasoning in `issues/rewrite_architecture.md`
Decisions Log item 67. `luacheck`: 0 warnings/0 errors across all 6 touched files, no
warning-561 concern. **Not yet tested live** — next step is confirming in-game that the
toggle audibly changes alert volume and that the normal mix returns correctly afterward.

**Bug found and fixed same day: amplification wasn't audible at `amplify_scale=0.5`.**
Product owner tested immediately and reported no change. Root cause: `BoostVolume` set
`Sound_SFXVolume`/`Sound_MasterVolume` directly to `scale` — for anyone whose normal volume
was already at/above 0.5 (the common case, WoW's own default is 1.0), that made Preydator's
alert the same or *quieter*, not louder. Fixed: `scale` is now an additive boost on top of
the player's actual current volume (read live via `GetCVar`), clamped to WoW's 1.0 ceiling —
can no longer end up quieter than normal. Also added `/pd sinspect`'s new `last volume
boost:` line (requested scale + real before/after SFX/Master numbers via new
`SoundAdapter.GetLastBoostSnapshot()`) so this class of "setting says X but nothing audibly
changed" bug is diagnosable from numbers next time, not guesswork. Full reasoning in
Decisions Log item 68. `luacheck`: 0 warnings/0 errors. **Not yet re-tested live** — next
step is confirming the product owner now hears a real increase and that `/pd sinspect`'s
new line shows sane before/after values.

Also verified while picking this up: the **custom sound file Add/Remove UI (built
2026-09-03/04) is fully wired end-to-end**, not a loose end as it may have read from the
"not yet tested live" note above — `UI/SettingsPanel.lua`'s Advanced-category Add/Remove
buttons correctly call `SoundsRuntime.AddCustomSoundFile`/`RemoveCustomSoundFile`, and
`registerSoundPathDropdown`'s `getOptions` reads `sound.custom_file_names` fresh every time
a dropdown opens, so a newly added file appears in every sound-path dropdown without a
reload. Still only unconfirmed live, not unfinished.

**Default prey icon reappearing mid-hunt -- root-caused and closed as a known, accepted
limitation, not a bug.** New always-on trace (`WidgetAdapter.GetSuppressionTrace`, `/pd
iinspect`) caught it on the first real occurrence: Blizzard shows the icon while the
player is in combat, and nothing can re-suppress it (WoW's own protected-frame
restriction, not overcautious code -- the old codebase has the identical hard block with
its own "taint safety" comment) until combat ends. Product owner chose to leave this
as-is rather than risk an unverified in-combat loosening that could trade a cosmetic icon
flash for a real taint cascade. `/pd iinspect` stays in the addon permanently as a
diagnostic tool, not temporary scaffolding.

## 7. PTR Test Pass (2026-09-04, patch 12.1.5)

Deployed the exact `build-release.ps1` file set to a clean PTR AddOns install (fresh
`PreydatorDB`, deliberately not carrying over retail SavedVariables, per the product
owner's own request -- testing real default behavior). Two real findings:

1. **Bug found and fixed: the built-in minimap button (no LibDBIcon present) could only be
   dragged to the right side of the minimap, never anywhere else.** Root cause:
   `UI/Launcher.lua`'s drag handler called `math.atan(my - cy, mx - cx)` -- WoW's Lua has
   no two-argument `math.atan`; the real function is the distinctly-named `math.atan2`. The
   extra argument was silently ignored, so the angle only ever depended on vertical mouse
   offset, which after normalizing always lands in the right half of the circle. Confirmed
   against every other addon in the folder using the same pattern (`LibDBIcon-1.0`,
   `AllTheThings`, `BtWQuests`, the `HandyNotes_*` family) -- all use `math.atan2`, none use
   a two-arg `math.atan`. Fixed, `luacheck` clean, redeployed to the PTR copy. Full
   reasoning in `issues/rewrite_architecture.md` Decisions Log item 76. **Not yet
   re-tested live** -- next step is confirming the drag now tracks the mouse correctly.
2. **Investigated, resolved as a documented limitation, not a bug: occasional sound
   cutoff with `sound.channel = "Dialog"`.** `/pd sinspect` showed every trigger correctly
   passing its gates; cross-checked against retail (same channel) and confirmed the same
   behavior there too, ruling out anything PTR- or amplification-specific. Root cause is
   WoW's own `Dialog` channel only ever playing one sound at a time -- a new Dialog sound
   cuts off whatever Dialog sound was still in flight, an engine property no addon can
   override. Product owner chose to keep `Dialog` (their normal retail setting) and have
   this documented rather than switch channels. Added to `CHANGELOG.md`'s Known
   Limitations; full reasoning in Decisions Log item 77.

Also: the product owner edited `Preydator.toc`'s `## Interface:` line directly to
`120100, 120105` (comma-separated multi-version declaration) after Claude's own earlier
single-value bump to `120105` -- this is the more correct fix (declares support for both
retail's 12.1.0 and PTR's 12.1.5 from one file, rather than only the newer one), kept as
the product owner set it.

## 6. Housekeeping

- `.vscode/settings.json` has an uncommitted local change (Lua language server WoW-API
  annotations) — not made by Claude, left as-is, harmless.
- Commit `e09e583` covers the achievement system and the first round of Hunt Panel/
  Settings polish (Decisions Log items 58-61). Commit `c74fb36` covers the vertical bar
  gradient/percent-text fixes, the Text & Labels persistence/rendering bugs, the icon
  suppression diagnostic, and the custom sound file UI (Decisions Log items 62-66).
  **Significant uncommitted work has accumulated since those two commits** (as of
  2026-09-04): sound amplification + its volume-math bug fix (items 67-68), the Voidstorm
  zone-detection chain (items 69-74, including the confirmed-active latch), the old-code +
  locale cleanup pass (item 75, six file deletions plus locale fixes), and this session's
  PTR-test fixes (items 76-77). Whenever the next commit is wanted, it should follow
  `.github/commit-template.md` per `CLAUDE.md` Section 11, signed as RagingAltoholic --
  given the range of unrelated changes involved, consider whether the product owner wants
  this split into multiple commits rather than one large one.
