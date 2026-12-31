# BrainBites schedule log (THE live log: read + update every run; the Drive copy is outdated)

## CURRENT STATUS (Dec 31 scheduling run, 15:38-16:00 Israel) - READ THIS FIRST
BOTH PLATFORMS ARE CAUGHT UP and hold the same videos. All of Batch 7 is scheduled on YouTube AND Instagram. THE BACKLOG IS EMPTY: Batch 8 is needed.
Dec 31 run: uploaded the last 8 Batch 7 videos to YouTube (CharmPricing .. ConfirmationBias, Jan 4 03:00 - Jan 7 07:00), each date/time confirmed in Studio. Instagram queue checked in Content > Scheduled (nothing to add).
| Date | YT 03:00 | YT 07:00 | YT 19:00 | IG 07:00 | IG 19:00 |
|---|---|---|---|---|---|
| Dec 30 | - | - | IllusoryTruth | SpacingEffect | LaborIllusion |
| Dec 31 | SpacingEffect | LaborIllusion | Doodling | Doodling | PowerOfFree |
| Jan 1 | PowerOfFree | BlindSpot | - | BlindSpot | MontyHall |
| Jan 2 | MontyHall | DenominationEffect | - | DenominationEffect | MosesIllusion |
| Jan 3 | MosesIllusion | PhantomVibration | - | PhantomVibration | CharmPricing |
| Jan 4 | CharmPricing | BoubaKiki | - | BoubaKiki | WhiteBear |
| Jan 5 | WhiteBear | BatAndBall | - | BatAndBall | FalseMemory |
| Jan 6 | FalseMemory | RubberHand | - | RubberHand | CandleProblem |
| Jan 7 | CandleProblem | ConfirmationBias | - | ConfirmationBias | free -> Batch 8 #1 |
Everything in the table is scheduled (or already public).
- NEXT UPLOADS: none until Batch 8 exists. 8 YouTube uploads were used on Dec 31, no daily-limit message.
- Next free: Instagram Jan 7 19:00, YouTube Jan 8 03:00 -> Batch 8 (production run Wed Jan 6).
- The PC was offline 09:49-10:13 on Dec 30, then came back; the Instagram work continued until 10:35.
- STUCK COPY (user OK given Dec 30; PC offline at the Dec 31 16:35 attempt; the Dec 30 production session retries Wed Jan 6 09:10, other runs leave it alone): "brainbites067's Video" (Conformity, reel ID 1052181660527287), scheduled Jan 15, 2027 19:00. Delete before Jan 15.
- No dead entry "Paid less, liked it more" (NJibDzEsZPk) was seen in the first 30 rows of the Shorts list on Dec 30; the published copy is fine.
- VOICE MODEL ENDS: "Gemini 2.5 Flash Preview TTS" is shut down on January 30, 2027. Test Sadaltager on Gemini 3.8 Flash TTS (or 3.8 Flash-Lite TTS) before then.

### Batch 7 (Dec 30) - source, topics, stats
- Source + engine updates: G:\My Drive\Brainbites\brainbites_batch7_final.tgz (NOTES.md inside: restore, workflow, sources). It includes kit7.py. Voices: BrainBites_VO7_<folder>.wav in the same folder.
- Stats Dec 30, YouTube: ContagiousYawning 1,241, Stroop 1,203, Conformity 695; IllusionOfTransparency 129, IdentifiableVictim 116, Obedience 106; the rest under 50. -> "Try this now" videos win.
- Stats Dec 30, Instagram views: UltimatumGame 1,453, CognitiveDissonance 1,451, IdentifiableVictim 1,194; IllusoryTruth 188, SpacingEffect 173, MozartEffect 165, SerialPosition 60. -> Money and choice studies win; study tips are weak.
- So Batch 7 = interactive puzzles/illusions (BlindSpot, MontyHall, MosesIllusion, BoubaKiki, WhiteBear, BatAndBall, FalseMemory, RubberHand, CandleProblem, ConfirmationBias) + money (PowerOfFree, DenominationEffect, CharmPricing) + one story (PhantomVibration).

### YouTube script notes (Dec 31, about 30 s per video)
- Date text goes in 'ytcp-date-picker input' (NOT the first input in the dialog: that is the time box), then a real Enter.
- The time zone sometimes starts unset (a "Time zone" button): pick Jerusalem, then re-check the time. Time list: retry up to 3 times.
- After Schedule, wait up to 12 s for the confirmation dialog before closing it, or the next upload finds no file input. The dialog can wrongly say "Video published" with the file name; check the video's Visibility (CandleProblem was fine).

### Upload method that worked Dec 30
- FRONT the tab you upload in (tabs_select): Studio's title/description stay empty in a background tab, and Business Suite uploads crawl in one.
- YouTube: define helpers once (prefetch blob, open Create via .ytcpAppHeaderCreateIcon button, fill, 3x Next, insert the date text), then a REAL Enter key confirms the date, then time + Schedule by script. Keep one script call under 25 s.
- Instagram: relay blob; in the patched HTMLInputElement.prototype.click set the files after a 300 ms setTimeout (setting them synchronously attaches nothing). Wait for 100% before Next. Then Schedule, focus the date input by script, real ctrl+a + mm/dd/yyyy + Enter, spinbutton arrows with a wait for each aria-valuenow change.

### Older method (Dec 24) (about 35 s per video)
- YouTube: prefetch the mp4 blobs into window vars first (a fetch hanging inside a 50 s browser batch looks like a failure but can still upload: check the Shorts
  list for a draft before retrying). execCommand title/description worked with the Studio tab in front. After the first upload, click Create > Upload videos and
  reuse the page. Date: real click on the date box, ctrl+a, type "27 Dec 2026", Enter; then time, then time zone.
  One video per browser batch. Upload cap = 10 per day unless the user does the one-time "Verify".
- Instagram: load the Reels composer, attach via relay, focus the caption box by JS, type with computer type (\n works), Escape, click Next until the "Schedule"
  button exists, date box: real click, ctrl+a, mm/dd/yyyy, Enter. Time: dispatch keydown ArrowUp/ArrowDown on the [role=spinbutton] inputs until
  aria-valuenow matches (scripted keys work). Check date/time by script, then click the last "Schedule" button. Verify in Content > Scheduled.

## Rules (Asia/Jerusalem)
- Until YouTube catches up with Instagram (est. ~Dec 6, 2026): YouTube 3/day at 03:00, 07:00, 19:00; Instagram 1/day at 07:00.
- After catch-up: both twice a day. YouTube 03:00 + 07:00; Instagram 07:00 + 19:00. Same videos, same order.
- TikTok dropped. Max 5 hashtags. Never enable AI-generated/altered-content labels. Fact-check everything; caveats in captions.
- Production needed: ~14 new videos/week after catch-up.

## Engine
Drive file brainbites_engine_full.tgz (id 1GdrLxBdl5GggzXySySaRyykK2ovEGhKA), see SETUP.md inside.

## Hosting
Repo idohamo15/brainbites-media (public). videos/*.mp4. relay.html on GitHub Pages fetches from raw.githubusercontent and postMessages the Blob to the parent (used inside Business Suite). yt_meta.json = YouTube titles/descriptions for the backlog.

## Instagram scheduled (Business Suite, all 07:00)
Nov 25 GamblersFallacy | Nov 26 HaloEffect | Nov 27 CurseOfKnowledge | Nov 28 DefaultEffect | Nov 29 EndowmentEffect | Nov 30 CocktailParty | Dec 1 ChameleonEffect | Dec 2 Overjustification | Dec 3 PygmalionEffect | Dec 4 LossAversion
Next free: Dec 5 07:00 -> Batch 5 (see below). Instagram also posted the older videos before Nov 25 (Metricool / Business Suite).

## YouTube scheduled
| Date | 03:00 | 07:00 | 19:00 |
|---|---|---|---|
| Nov 25 | Decoy | BenFranklin | - |
| Nov 26 | DunningKruger | DoorInTheFace | Anchoring |
| Nov 27 | HeadStart | Barnum | Spotlight |
| Nov 28 | Bystander | IKEA | SunkCost |
| Nov 29 | Frequency | DoorwayEffect | ParadoxOfChoice |
| Nov 30 | SocialProof | Scarcity | PlanningFallacy |
| Dec 1 | PeakEnd | Pratfall | MereExposure |
| Dec 2 | - | - | Zeigarnik |
| Dec 3 | GamblersFallacy | HaloEffect | CurseOfKnowledge |
| Dec 4 | DefaultEffect | EndowmentEffect | CocktailParty |
| Dec 5 | ChameleonEffect | Overjustification | PygmalionEffect |
| Dec 6 | LossAversion | - | - |
Mint already public. No Anchoring draft exists (Anchoring is public since Nov 26).
Dec 2 run (not logged at the time): Zeigarnik .. Overjustification uploaded and scheduled as above.
Dec 3 run: uploaded PygmalionEffect (Dec 5 19:00) and LossAversion (Dec 6 03:00). Verified in Studio (scheduled timestamps checked).
Stray duplicate CocktailParty draft (PCUnS4INwMY) deleted Dec 3 with the user's OK; no drafts left. Real CocktailParty stays scheduled Dec 4 19:00 (JKf5kddKSPM).
Studio upload tips (Dec 9): execCommand title/description no longer sticks when the pane is in the background; click the textbox ref, ctrl+a and TYPE (computer type). Hashtag suggestion popups can cover the date picker: hide them via style.display=none (never Escape). Time: click the time input, then JS-click the [role=option] with the exact 'HH:MM' text.
Studio upload tips (Dec 2 run): the date input in the date picker accepts typed "D Mon YYYY" + Enter; time zone sometimes resets to "Local Time (GMT+0200)" after a date change: re-pick Jerusalem. Never send Escape (closes the dialog and cancels the upload). ~10 uploads/day limit (a cancelled upload still counts; user asked to tap Verify on Dec 2).

## YouTube backlog to upload (order)
Old backlog EMPTY: YouTube is caught up with Instagram as of Dec 6 03:00 (LossAversion). Next: Batch 5 below.

## Batch 5 (made Dec 2, pushed to videos/ Dec 3) - NEW videos, order for BOTH platforms
1 InattentionalBlindness, 2 Because, 3 TestingEffect, 4 LikingGap, 5 Misinformation, 6 ImplementationIntentions, 7 ChangeBlindness, 8 PricePlacebo, 9 AttributionError, 10 FreshStart, 11 ChoiceBlindness, 12 Framing, 13 HindsightBias, 14 SocialLoafing
Titles/descriptions in yt_meta.json (use the same text as the Instagram caption). Files: videos/BrainBites_<Name>.mp4 (copies also in G:\My Drive\Brainbites).
Planned Instagram: Dec 5 07:00 #1; Dec 6 07:00 #2, 19:00 #3; Dec 7 #4/#5; Dec 8 #6/#7; Dec 9 #8/#9; Dec 10 #10/#11; Dec 11 #12/#13; Dec 12 07:00 #14.
Planned YouTube: Dec 6 07:00 #1; Dec 7 03:00 #2, 07:00 #3; Dec 8 #4/#5; Dec 9 #6/#7; Dec 10 #8/#9; Dec 11 #10/#11; Dec 12 #12/#13; Dec 13 03:00 #14.
Batch 5 SCHEDULED so far (Dec 3, verified in both schedulers):
- Instagram: Dec 5 07:00 InattentionalBlindness | Dec 6 07:00 Because, 19:00 TestingEffect | Dec 7 07:00 LikingGap, 19:00 Misinformation | Dec 8 07:00 ImplementationIntentions, 19:00 ChangeBlindness | Dec 9 07:00 PricePlacebo
- YouTube: Dec 6 07:00 InattentionalBlindness | Dec 7 03:00 Because, 07:00 TestingEffect | Dec 8 03:00 LikingGap, 07:00 Misinformation | Dec 9 03:00 ImplementationIntentions, 07:00 ChangeBlindness
- Dec 9 run: YouTube #8-#14 SCHEDULED and verified in Studio: Dec 10 03:00 PricePlacebo, 07:00 AttributionError | Dec 11 03:00 FreshStart, 07:00 ChoiceBlindness | Dec 12 03:00 Framing, 07:00 HindsightBias | Dec 13 03:00 SocialLoafing. Batch 5 is now fully scheduled on both platforms (IG to Dec 12 07:00, YT to Dec 13 03:00).
Dec 9 run (15:50-16:30 Israel, PC was on late): Instagram #9-#14 SCHEDULED via the Reels composer and verified in Planner: Dec 9 19:00 AttributionError | Dec 10 07:00 FreshStart, 19:00 ChoiceBlindness | Dec 11 07:00 Framing, 19:00 HindsightBias | Dec 12 07:00 SocialLoafing.
OLD NOTE (Dec 3) - NEXT RUN (Wed Dec 9 08:30): Instagram from Dec 9 19:00 = #9 AttributionError, then #10 FreshStart Dec 10 07:00 ... #14 SocialLoafing Dec 12 07:00. YouTube from Dec 10 03:00 = #8 PricePlacebo, #9 AttributionError Dec 10 07:00 ... #14 SocialLoafing Dec 13 03:00.
Instagram caption format: title line, newline, YouTube description with #shorts removed (Dec 5 InattentionalBlindness went out without the title line and with #shorts).
Business Suite tip (Dec 9): use the REELS composer (business.facebook.com/latest/reels_composer/?asset_id=1451188294741823&business_id=1840334900439428); the normal post composer rejects 9:16 video. Type the caption with real keystrokes (computer type + Enter Enter); scripted execCommand/paste breaks the Lexical editor. Attach video by patching HTMLInputElement.prototype.click to set the relay Blob, then click Add Video. Next, Next, Schedule tab, date box mm/dd/yyyy + Enter, hours/minutes/meridiem spinbuttons with ArrowUp/Down (minutes step 1).
Older tip: use find refs (mm/dd/yyyy textbox, "<Weekday>, D Month YYYY" calendar button, hours/minutes spinbuttons with ArrowUp/Down); coordinate clicks hit the wrong things (once toggled "Add a poll"). Always confirm the Schedule tab is selected (else the blue button says Share).
Stats on Dec 2 (YouTube views): SocialProof 1.2k, DoorwayEffect 420, Decoy 124, Frequency 120, PeakEnd 116; most others 10-100. Relatable everyday hooks + crowd/real-experiment visuals win. Instagram is not connected in Metricool (only TikTok), so no IG analytics there.

## Batch 6 (Dec 9 run) - 14 NEW videos: scripts + visuals + audio code done, NOT YET VOICED/RENDERED
Blocked: the PC went offline at 16:17 Israel time mid-voiceover (first AI Studio run), and git push to this repo was refused
(the Wed production task's session was not given idohamo15/brainbites-media). Work is saved in Drive: brainbites_batch6_wip.tgz
(id 1diJC2Z2CDzTPHinOSMbIgHf2dcAxtTs-, in the Brainbites folder) with NOTES.md (exact AI Studio settings + build steps).
Titles/descriptions for all 14 are already in yt_meta.json (keys below). Order for BOTH platforms:
1 Obedience, 2 Stroop, 3 Conformity, 4 ContagiousYawning, 5 IllusionOfTransparency, 6 CognitiveDissonance, 7 IdentifiableVictim,
8 SerialPosition, 9 MozartEffect, 10 UltimatumGame, 11 IllusoryTruth, 12 SpacingEffect, 13 LaborIllusion, 14 Doodling
Planned Instagram: Dec 12 19:00 #1; Dec 13 07:00 #2, 19:00 #3; ... two a day -> Dec 19 07:00 #14.
Planned YouTube: Dec 13 07:00 #1; Dec 14 03:00 #2, 07:00 #3; ... -> Dec 20 03:00 #14.
AI Studio note (Dec 9): speech page redesigned; default model is Gemini 3.8 Flash TTS - pick "Gemini 2.5 Flash Preview TTS" in the
model picker, "Create new dialog", voice settings -> Sadaltager + Audio Profile; Scene box above the speech block.
Stats Dec 9 (YouTube views): SocialProof 1.2k, CocktailParty 1.1k, Pygmalion 1.1k, Overjustification 1.06k, InattentionalBlindness 1.04k,
ChangeBlindness 1.0k (first day), CurseOfKnowledge 1.0k, EndowmentEffect 660, LossAversion 520; decision-bias topics mostly <100.
Famous classic experiments with a perception/social twist win -> Batch 6 topic choice.

## Dec 23 run (Wed production) - Batch 6 VOICED + RENDERED
- All 14 voiceovers generated 08:40-09:10 (AI Studio, Gemini 2.5 Flash Preview TTS, Sadaltager + Audio Profile + Scene from v6/NOTES.md), saved as
  G:\My Drive\Brainbites\BrainBites_VO6_<folder>.wav. Built-in browser downloads land directly in that folder with the name given by a JS <a download>.
  (Two downloads silently went missing while a second tab was navigating; regenerated. Keep only the AI Studio tab open while downloading.)
- QA fixes before final build: Obedience (camera widened, labels no longer clipped at the right edge, "450 volts" off the face), UltimatumGame (title pill and
  end title were clipped by the zoom), ContagiousYawning (label clipped at the edge), IllusoryTruth (pills overlapped the meter label).
- Finished mp4s (1080x1920, 60 fps) copied to G:\My Drive\Brainbites\BrainBites_<Name>.mp4. NOT in this repo: git push from the scheduled production run
  is refused (repo not authorized for the scheduled tasks), and the Drive connector only takes files under ~7.5 MB.
  => The next run with repo access must first copy the Batch 6 mp4s from the Drive folder into videos/ (relay.html and the Studio fetch read from here).
- yt_meta.json now holds Batch 6 titles/descriptions (merged from the Dec 9 Drive copy).
- NOTHING has been scheduled since Instagram Dec 12 07:00 (SocialLoafing) and YouTube Dec 13 03:00 (SocialLoafing): the Dec 17 scheduling run also lacked repo access.
- Batch 6 posting order (both platforms): 1 Obedience, 2 Stroop, 3 Conformity, 4 ContagiousYawning, 5 IllusionOfTransparency, 6 CognitiveDissonance,
  7 IdentifiableVictim, 8 SerialPosition, 9 MozartEffect, 10 UltimatumGame, 11 IllusoryTruth, 12 SpacingEffect, 13 LaborIllusion, 14 Doodling.
  Suggested restart: Instagram from the first free slot (e.g. Dec 24 19:00, then 07:00 + 19:00 daily); YouTube from the next 03:00 slot (03:00 + 07:00 daily).
- Stats Dec 23: YouTube last 28 days 11.9k views; Shorts since Dec 9: ChangeBlindness 1,022, Because 336, TestingEffect 145, Misinformation 103, rest 3-64.
  Instagram (Business Suite, last 30 days): Framing 1,549 views (5 shares, 6 saves), PricePlacebo 1,202, SocialLoafing 314, AttributionError 274, others 130-190.
  => Counter-intuitive "same thing, opposite result" studies with money/choices do best on Instagram; perception tricks do best on YouTube.
- Batch 7 is due by ~Dec 30 (Batch 6 covers about 7 days once scheduling resumes).

## Catch-up status (Dec 3)
CAUGHT UP. Both platforms end with LossAversion (Instagram Dec 4 07:00, YouTube Dec 6 03:00).
From now on: YouTube 03:00 + 07:00, Instagram 07:00 + 19:00, same videos in the same order.
All 21 older mp4s are on both platforms. Batch 5 (14 videos) covers Instagram to Dec 12 and YouTube to Dec 13. Next batch needed by ~Dec 12.

## Fact-check caveats (already in captions)
LossAversion (raising scene = illustration; "twice" = average), SunkCost (only first half of season), ParadoxOfChoice (replications mixed), Pygmalion (debated, small effects), DunningKruger (statistical-artifact critique), DefaultEffect (registered consent, not donations), ChangeBlindness (small study), Because (small study, mixed replications), ImplementationIntentions (one-week student study), PricePlacebo (small single study), FreshStart (correlational), LikingGap (Maya = dramatization), HindsightBias (on-screen % = labelled examples).
Batch 6: Conformity (1950s US male students), CognitiveDissonance (small study, mild ratings), IdentifiableVictim (later studies smaller; child = illustration), IllusionOfTransparency (Dan = dramatization), SerialPosition (Sam = dramatization), UltimatumGame ($100 = illustration), Obedience (later doubts about belief in shocks), MozartEffect (myth-busting), SpacingEffect (Zoe/Leo = dramatization), Doodling (original not replicated).
Batch 7: PowerOfFree (figures = buyers only; cart = illustration), BlindSpot (none), MontyHall (humans ~66% vs pigeons ~96% by the end of training), DenominationEffect (Leo/Maya = dramatization), MosesIllusion (~half of the ANSWERS, not people), PhantomVibration (Nina = dramatization; cause is a theory), CharmPricing (parcels = illustration), BoubaKiki (weak in Romanian/Turkish/Mandarin), WhiteBear (red car = red Volkswagen in exp 2), BatAndBall (17% = all three items), FalseMemory (55% = exp 2), RubberHand (n=10), CandleProblem (Adamson 1952 "about twice" via secondary source), ConfirmationBias (6 of 29 without a wrong guess first).
