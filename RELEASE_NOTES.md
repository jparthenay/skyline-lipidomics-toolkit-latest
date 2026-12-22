# Release notes

What each release changes, in a few lines, newest first. The desktop app's update window shows the newest entry and
links here. The app's About > Version history and `docs/changelog/` hold the full detail.

## 0.7.12 (22 Dec 2026)

- The app's text is rewritten in plainer sentences: tabs, messages, Help, guides and integration notes. The steps, limits
  and rules are the same.
- Trace check: isotope peaks are matched better. The M+2 and M+4 masses are corrected, an isotope is matched to the
  lighter lipid's own peak, and a standard that was not spiked is never named as the source. Some labels and flags change.
- The compound guide names the four level 1 standards, and the PS and PE mass note in Technical notes is corrected.
- Open previous results offers Update guides once, because the notes are reworded. Picks and guides do not move.

## 0.7.11 (22 Dec 2026)

- Peak labels in both methods: one line per top of a cluster, each named, with Baker's full label where it matches. "likely"
  shows only where no single species is known. Isotopes, sodium adducts and coeluting species are named.
- Baker method: picks that broke the elution order are corrected or called not detected, and the PC(O) and PC(P) review is
  built in. Phospholipid Method Package: every label checked; PS(42:10), PI(34:0) and PS(38:1) are called not detected.
- The molecule table and results workbook say when one peak is counted in two rows.
- Fixed: standards that were not spiked are left out of the SERRF and MetaboAnalyst files again. Files made with 0.7.10
  or earlier may hold them: make them again.
- Open previous results offers Update guides once. Both editions; the Researcher edition also gets everything since 0.7.6.

## 0.7.10 (22 Dec 2026)

- Security fix: the app answers only its own page. A web page open in your browser, or a shared results folder you
  have not trusted, can no longer change the app's settings or start a program through it.
- Desktop app security update (Electron 44.13.3). Full (technician) edition only for now.

## 0.7.9 (15 Dec 2026)

- Update guides moves a held target onto the molecule's own RT when the other study injections agree on it (e.g.
  PC(O-16:0/20:3) NHS samples 10.07 to 10.30). Other moves stay held and flagged "check guides".
- Isotope labels sit where their parent tops, not on the target's top. Integration notes for PC(40:4)_(ab), PC(40:5)_(ab),
  PC(40:7)_(abc), PC(40:8) and PC(O-16:0/16:0).
- Peak viewer: a button beside a label that names another list molecule jumps to it, with Back on the large chart. "all
  links" opens Help > Compound references.
- Help: the window has a fixed height, and compound references have one row per lipid with sortable columns. Check
  setup's version warning is fixed and the install is faster. Full (technician) edition only for now.

## 0.7.8 (14 Dec 2026)

- Peak viewer labels: each isotope, isomer and isobar label sits where that lipid sits in the injection shown; an
  isotope name stays on a top only where its parent's own top is close by and tall enough. The target line runs down
  through every integrated top, and lettered tops carry their isomer names.
- Guides: an edge stopping partway down a peak, close above the valley before the next peak, now runs on to that valley.
  New integration notes for several PCs (e.g. PC(39:5)_(ab), PC(39:6)_(ab), PC(O-18:0/22:6) / PC(P-18:0/22:5)).
- Update guides flags "check guides" instead of moving a target onto another peak. The large chart's border shows the
  S/N of the injection shown. There is a grey "blank height ≥ peak" chip (information only), and the molecule list is in
  natural name order.
- Installer pages in the update window's look. Full (technician) edition only for now.

## 0.7.7 (11 Dec 2026)

- Open previous results: the chart's Look up links now show on older runs too (refreshed with the layout).
- Peak viewer: an (ab) / (abc) form that sits as a shoulder with no top of its own gets a shoulder mark and its letter
  (e.g. PC(18:1_22:6)_(ab)). Guides and calls are unchanged, and older runs get the marks through Update guides.
- Full (technician) edition only for now; the Researcher edition follows after review.

## 0.7.6 (10 Dec 2026)

- Open previous results no longer greys out the app: the Update guides question shows, and the viewer draws its
  charts.
- After Restart and install, the app starts again by itself (first seen on the update to this release).
- The batch file list shows the .lcd files, then one "Other files: not used" group.

## 0.7.5 (10 Dec 2026)

- Peak viewer: Baker PC review calls built in (agreed ranges, clusters, shoulders, first tops, longer PC tails), and the
  guides hold up better to RT shifts between batches and changing neighbour heights. The unshifted test batch is
  unchanged.
- Open previous results takes today's viewer layout at once, and offers Update guides when the run's guides are from
  older rules (hand-moved guides kept). Reset integration gains "This sample and compound only".
- Clearer large charts: the target top is named, cluster tops get their own bands, and labels sit on the tops the
  trace shows. The mouse wheel zooms anywhere over the chart.
- Help > Compound references: every target with its database and literature links; the viewer shows a "Look up" line.
- Code audit fixes: MeOH blanks never count as study injections. The app and SST tracker share one rule (cut-off peak
  REVIEW at best, a missing area is never a pass). The Skyline Data Review code is removed (Skyline Data Import does it
  all).

## 0.7.4 (8 Dec 2026)

- Less scrolling: Report, Results and Skyline Link fill the window and scroll inside their parts. On Report the molecule
  table and charts share one height, with the chart key behind a Key chip.
- Focus mode on the Report tab: table and charts only, with an icon rail for Next steps, the batch summary, RT
  alignment and Export.
- Peak viewer: moving a guide onto a small top missing from a trace's peak list keeps the other injections' integration.
- SST: S/N measured on the SST's own guide, and a saturated top with dips stays one peak. The Skyline area comparison no
  longer stops on rows with no File Name.

## 0.7.3 (27 Nov 2026)

- SST report: Summary and Trends fold away, and per-injection values show on hover (Injections table removed). The peak
  area trend is a Levey-Jennings chart.
- SST area %CV over 20% to under 30% is REVIEW, 30% or more FAIL (report, history and tracker).
- The peak viewer's charts scroll on their own beside the molecule list.
- Skyline: boundaries apply whether or not names carry "(ISTD)". The Baker batch list and SST list take their Explicit
  RT from the viewer's guides.

## 0.7.2 (27 Nov 2026)

- Updates now show the installer's own progress window (no clicks needed), then the app starts again with its usual
  loading window. First seen on the update after this release.
- Fatty Acid SST: all its lines are ticked by default again (switching from Class ID kept the Class ID ticks).
- SST standards list: "Tick or untick by type" buttons, e.g. untick every LPG(17:1) line at once.

## 0.7.1 (27 Nov 2026)

- Phospholipid SST: each lyso standard has an optional sn-2 entry (unticked) with its own area %CV, tailing factor and
  trends. sn-1 stays the default.
- Fatty Acid SST lists its standards as the Fatty Acid analysis does: Class ID transitions on their own line (shared
  with the Class ID SST history), the other transitions together, measured on the quantifier.
- The Skyline area comparison box is wider.

## 0.7.0 (25 Nov 2026)

- SST: a run whose standards all fail or were not run (e.g. 3 FAIL and 1 NOT RUN) now reads FAIL.
- SST runs can be marked Accepted or Rejected when saved or later; the tracker and the copied rows get a Decision
  column (add it to the online form after Comment), and rejected runs show hollow in the trends.
- A saved run's WIS prep date can be corrected, and the history, the tracker's lots and charts, and the trends follow.

## 0.6.9 (25 Nov 2026)

- Phospholipid Method Package SST: pick the Class ID or the Fatty Acid Composition SST. Each has its own standards
  (Class ID 10, Fatty Acid all 25 IS transitions) and Run IDs end -CID or -FA.
- Both save to one SST history and tracker, marked in a new SST column, so the shared transitions share their
  trends. A Show switch (All / Class ID / Fatty Acid) filters the report's trends and the tracker's summary and charts.
- SST: Run ID fills in for more file names, Skyline gets a 5 min RT window per standard, and the Skyline comparison
  shows the viewer's %CV beside Skyline's.
- Updates: the install progress window shows again (from the next update after this one).

## 0.6.8 (24 Nov 2026)

- Updates: the "available" label opens the updater directly, the app checks again every few hours while open, and
  the update windows open on the app's screen.
- SST: the area change comes from the last run in the SST history (the Previous SST results field is gone). Each run
  writes its own Skyline transition list of the ticked standards, and Run ID refreshes with a new folder. A WIS prep
  date after the run is flagged, and Save to SST history always says where it saved.
- SST tracker workbook: Run IDs of digits only no longer leave the summary tabs empty (rebuild the tracker).
- Saturated peaks: one reading at the detector limit no longer inflates the area (TG_D5 %CV now close to Skyline's).
- The four Baker internal standards are annotation level 1. Dropdowns close when clicked again.

## 0.6.7 (24 Nov 2026)

- SST: a run whose standards elute late or early (e.g. after a blockage) is now found and measured where the peaks
  are, with the RT shift flagged; a peak cut off by its acquisition window is flagged and never passes.
- SST: sync integration copies a guide to every injection again (it used to blank injections it found no peak in).
- SST: the dashboard follows the Peak viewer areas / Skyline's areas switch, so the %CV and pass/fail can be on
  either. The SST settings fold away (Checks; areas in Skyline, watching and batch label).

## 0.6.6 (24 Nov 2026)

- System suitability (SST), Full edition only: one SST for the Baker method and the Phospholipid Method Package,
  with pass/fail as the FM-00063 form (area %CV and mean tailing factor per standard). The tailing factor, RT and
  areas were checked against LabSolutions Insight.
- Drop in the injections as they come off the instrument; test injections are shown with an IS mix check and kept
  out of the stats. Drag an integration guide and the SST is recalculated at once.
- Each method keeps its SST history in its own folder on the PC: you can save a run, copy its rows for the form online,
  pick the standards saved and remove runs. The Report tab shows peak area over time and trends.
- The Phospholipid Method Package SST also checks the Fatty Acid list's internal standard transitions, for the
  head groups that saturate.

## 0.6.5 (23 Nov 2026)

- Desktop app: the app window now always opens after the start-up window. It used to wait for Windows to report the
  page ready, and could stay on "Opening the window". It now opens once the page has loaded, or after 30 seconds at
  the latest. A window position saved on a screen that is no longer connected is placed again, and a page that does
  not load is tried again.

## 0.6.4 (23 Nov 2026)

- Skyline Link tab: it shows only the run that has just finished, or the earlier results you opened with Open previous
  results (the same run as the Report tab). Until then it is empty, with a short note saying so. It no longer fills in
  the document, files or fields of an earlier run. Opening earlier results chooses that batch's newest Skyline document
  (the adjusted copy, when Apply in Skyline made one). Before a run is loaded or finished, Sample groups opens empty
  with a note saying why, and the tab's buttons say the same.
- Desktop app: while an update installs, a small "Installing release ..." window stays on screen with a moving bar
  and the time so far. The install runs in the background and takes a few minutes (Windows unpacks and checks the
  app's own R and Python), and until it finishes the app's shortcut does not work. The window closes once the app is
  running again. If the app was closed with an update waiting, it says when to start the app again.
- The window first appears with the update after this one: the update to 0.6.4 itself still installs the old way.

## 0.6.3 (22 Nov 2026)

- Apply in Skyline shows its progress: a bar with Skyline's own percentage while it takes in the boundaries, and the
  time so far, with a Stop button (Apply works on a copy, so stopping leaves the document as it was). Export peak
  report and the results show it the same way.
- One results workbook, `results_<label>.xlsx` (raw areas, SERRF corrected, QC %CV summary and per molecule, About),
  in place of three. The SERRF input and the MetaboAnalyst file stay .csv files of their own.
- Sample groups: a one-line intro with a new Help section. Esc and Cancel close it, asking first when a Group was
  changed. "Fill in from file names again" no longer deletes the saved groups.
- Skyline Link tab: SERRF online or on this computer is chosen in the Results panel only (the line beside Export peak
  report shows which). The "by hand" steps are folded away. Log buttons are greyed out until there is a Log.
- Tutorial: "Pull the report and make the results" is now two shorter steps.
- Desktop app: the Full edition has its own icon (dark blue, teal peak), so it is easy to tell from the Researcher
  edition (blue, amber peak).

## 0.6.2 (19 Nov 2026)

- Desktop app updates fixed: the researcher edition now updates itself (0.6.0 and 0.6.1 copies were sent the lab
  installer). Install 0.6.2 by hand once; later releases update in the app.
- The update window shows what a release changes and links to these notes.
- Researcher edition: the technician-only options are hidden instead of greyed out.
- About: the release and Python come first. The list of scripts is folded away (opens by itself if a part does not
  match). Shorter wording in the desktop app.

## 0.6.1 (18 Nov 2026)

- Desktop app: Check setup shows Skyline's command line and one line for the app's own Python and scripts. The Python
  and script folder fields are hidden.

## 0.6.0 (17 Nov 2026)

- Skyline Link tab: files for Skyline, Apply in Skyline, Sample groups, Open in Skyline and Export peak report in one
  place, then SERRF and the MetaboAnalyst file.
- Results as Excel tables with an About sheet; the SERRF input and the MetaboAnalyst file stay .csv.
- First desktop app (Windows): its own R and Python, installed without administrator rights.
