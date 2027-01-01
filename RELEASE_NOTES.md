# Release notes

What each release changes, in a few lines, newest first. The app shows the latest ones in About > Version history, with a list of
what to redo after updating. The releases before 0.6.0 came before the desktop app.

## 0.7.41 (1 Jan 2027)

- Reloading or closing the page during a run or a long step, such as Apply in Skyline or Update guides, now asks first. If the page goes anyway, the run or step stops. For a run or a Skyline step, the Log is saved, and the app says so when the page is loaded again.
- Sums such as PC(38:4)_(abc) and PE(38:5)_(ab) now cover their whole cluster, with the same range in every injection. Before, some injections held only one of the tops, so their areas couldn't be compared. 54 sums change.
- A molecule with an agreed range is now counted on the peak inside its range, not on a taller one beside it. With no peak inside, it isn't counted.
- After you move an integration, its S/N uses the noise of that trace. Before, it could be wrong beside a taller peak.
- In a narrow window, Tutorial, Help and About no longer run under the Windows buttons after a run. The batch's name is shown in full where there's room.
- Notices no longer cover the Close button of Help in a narrow window.
- If an update fails to download after you press Hide, the update window comes back and says so. Try again downloads it again.
- When the app finds a newer release while it's open, the label next to About shows it too.
- The tick box under Updates in Settings is now called Look for newer releases automatically.
- At larger text sizes, closing Version history no longer leaves an empty strip at the right edge.

## 0.7.40 (31 Dec 2026)

- About opens much faster. It reads the scripts' versions from their files now.
- About is wider and fits the window at every text size. Its title and Close stay in place, and only the middle scrolls. Version history works the same way.
- Version history shows this release and the four before it. All releases opens the full release notes in your browser, and After updating lists the releases that ask you to redo something with older results.

## 0.7.39 (31 Dec 2026)

- Runs with Transition list ticked are much faster, and the bar shows how far that task is. Results are the same as before.
- Larger text sizes: Help and About no longer sit behind the Windows buttons, and Help fits a narrow window with its Close button.
- The cards on the Results tab match, and borders in Light are easier to see. In a narrow window the reference chart is above the large chart.
- After Stop, the Results tab says the run was stopped and which tasks weren't finished.
- With the Updates box in Settings unticked, the app no longer looks for a newer release by itself. Check for updates in About still does.
- On the charts, the small arrow that opens another molecule no longer covers the end of its name.

## 0.7.38 (31 Dec 2026)

- The Windows buttons are in the dark blue top bar, so the pale bar above it is gone. Drag the top bar to move the window. The app's mark at its left end opens the App menu, which Alt used to show. The update window, the installer and the start-up window match.
- Peak names on the charts say "tentative" or "candidate" instead of likely or possibly. Tentative means the mass and the RT both fit. Candidate means the mass fits, but the RT evidence is weak or missing. Earlier results show the new words too, and Suspected in Compound references is now Tentative.
- Drawing an integration takes Shift and the left mouse button. Ctrl no longer draws. The start and end lines both show while you draw.
- The reference beside the large chart has larger words. Show larger puts it above the chart at full width.
- A label on a chart, its lines and its marker always have the same colour.
- There are fewer special peak rules. An isotope's name now depends on how many carbons the lighter lipid has, and a standard that wasn't spiked in is never counted.
- Earlier runs offer Update guides, which applies the new peak rules. It's faster, a large batch has up to an hour to finish, and a ring shows how far it is. The Skyline steps show the same ring, and the run's bar has its percentage.

## 0.7.37 (28 Dec 2026)

- New run: while results are open, the + at the top of the icons on the left opens the full setup page again, with your choices still filled in. Back to results returns to them.
- Apply in Skyline: a very narrow integration is sent slightly wider, so Skyline no longer drops its peak.
- Very large batches (about 200 files or more) go into Skyline in parts.
- The page no longer moves to the left when a pop-up opens.

## 0.7.36 (28 Dec 2026)

- A new look for the whole app: a dark blue bar at the top, a setup page that says what's ready and what's missing, and a setup that folds to icons after a run.
- Report: the molecule list is on the left and the charts are on the right. The counts above the list are filters. Charts, flags and peak rules are the same.
- Results: starts with how the run went, then one line for each task with its files.
- Skyline Link: four numbered steps in the order you do them.
- Apply in Skyline: when a boundary isn't taken, the notice names the molecule and injection and says why.
- An SST no longer shows the Guidance only notice.
- Help: about half as long, sorted by task, with labelled drawings.
- Focus mode is gone, because the new Report has the same room.
- Updating Full no longer closes an open Researcher app. The first update to this release still can.
- For both editions. A copy of 0.7.36 that was installed by hand doesn't look for updates, so install this one over it once.

## 0.7.35 (24 Dec 2026)

- For both editions. Full also gets everything since 0.7.16, and Researcher everything since 0.7.12. The points below are the main changes.
- Peak viewer: Undo last takes back your last change, and No peak says there's nothing to integrate, in one injection or in every one you tick.
- Peak viewer: the counts of detected, variable, not detected and weak molecules follow your adjusted integrations.
- Results: a pooled QC with no peak is left out of a molecule's %CV. Before, it counted as 0. The Found in QCs column says how many had a peak.
- A stopped run can be opened again. If R stops by itself, the app says so and offers Restart R.
- Every numbered step folds, and the Log is saved after every run.
- Full: SST runs make their report again. They stopped with an error from 0.7.5 to 0.7.19.
- Researcher: Help, the Tutorial and the tasks no longer send you to parts only Full has.
- Runs made with 0.7.12 or earlier offer Update guides once.

## 0.7.34 (24 Dec 2026)

- In the peak viewer, Undo last takes back your last change to an integration, with the copies sync made. It works after Reset integration too.
- No peak says there's nothing to integrate in an injection. It's exported as #N/A.
- Peak seen in now follows all your adjusted integrations. Before, it missed those kept from an earlier session until you changed that molecule again, and it didn't go back after Reset integration.
- Built and installed by hand, Full (technician) edition only.

## 0.7.33 (24 Dec 2026)

- The general peak picking rules are now shared with the GC app. Lipid peaks and guides are the same as before, and earlier runs aren't offered Update guides.
- The update window shows release numbers without the ## in front.
- Built and installed by hand, Full (technician) edition only.

## 0.7.32 (24 Dec 2026)

- The peak viewer's page is now shared with the GC app. For lipid runs it looks and works as before.
- Built and installed by hand, Full (technician) edition only.

## 0.7.31 (24 Dec 2026)

- The peak viewer opens data that has only the basics (names, transitions, traces, peaks), so other methods and the GC app can use it later. For lipid runs it looks and works as before.
- The update window shows only what's new since the installed release.
- If R stops, that window's title says so. It used to say "Starting".
- Built and installed by hand, Full (technician) edition only.

## 0.7.30 (24 Dec 2026)

- The Method drop-down and the cards under it are now shared with the GC app. They look and work as before.
- The installer is about 8 MB smaller, because it no longer carries files Python makes by itself.
- Built and installed by hand, Full (technician) edition only.

## 0.7.29 (24 Dec 2026)

- If you choose Restart and update during a run, the update window comes back once the run has ended. Before, you had to look for it yourself.
- The app only installs an update that is newer, complete, for your edition and from its own releases. It checks before and after the download.
- The installed program only runs its own files, and only if they're unchanged.
- The update window, the newer-release check, the installer's pages and the R and Python build are now shared with the GC app. They look and work as before.
- Built and installed by hand, Full (technician) edition only.

## 0.7.28 (24 Dec 2026)

- If R stops by itself while the app is open, the app says so, shows R's last lines and offers Restart R. Before, the page only turned grey. Any script still running is stopped too.
- A window that no longer responds can be closed: after 2 seconds the app asks whether to close.
- The desktop log stays under about 1 MB. Before, it grew without a limit.
- The SST report states its PASS, REVIEW and FAIL limits in plain sentences. The limits are the same.
- The start-up window, the main window and the code that starts and stops R are now shared with the GC app. They look and work as before.
- Built and installed by hand, Full (technician) edition only.

## 0.7.27 (24 Dec 2026)

- Every numbered step in the panel folds. Steps 1 and 2 start open, and folded they show the batch folder with its number of files, and the output folder.
- The text of the SST and phospholipid tasks, the Skyline Link tab, Before you run and Help is shorter and more direct. No choice or default changed.
- In the SST tracker workbook, PASS is blue instead of green, as in the app. It changes the next time the app writes to the tracker.
- If a molecule is in the Skyline document twice, the Results table shows CHECK and names it. Before, its areas were added together and nothing said so.
- The results workbook's About sheet says which release made it, when, and with which SERRF and spiked standards.
- The SST's rules, the results tables, SERRF on this computer and the code that runs Skyline are now shared with the GC app. Results are the same as in 0.7.26.
- A warning shown soon after a run that went well stays on screen. It could close early.
- The installer's page for choosing the folder is white.
- A setting changed in the last second before you close the app is saved.
- If a file is open in another program, the app no longer stands still for up to 20 seconds while it tries to save.
- In the app's own file browser, the Type path button can be read in the dark themes.
- Built and installed by hand, Full (technician) edition only.

## 0.7.26 (24 Dec 2026)

- The Tasks step folds, like Method files. It starts open and stays the way you leave it. Folded, it lists the chosen tasks in one line.
- Update guides, and the code behind sample groups, S/N and saving files, are now shared with the GC app. Peaks, guides and results are the same as in 0.7.25, so earlier runs aren't offered an update because of this release.
- If a results file is open in Excel, the step tries again for a few seconds, then says which file to close.
- If updating an earlier run's guides stops half way, the run is put back as it was. If there's nothing to update them from, the app says so.
- An injection with QC anywhere in its name, such as PMQC_01, now counts as a QC in the results tables and sample groups too, as in the peak viewer.
- The installer's side picture fills its space, with a retention time axis under the peaks, and the page for choosing the folder is white.
- The text in the settings panel is shorter and more direct. No choice or default changed.
- In the app's own file browser, every folder row has the same height, and the box for typing a path has room for one.
- Built and installed by hand, Full (technician) edition only.

## 0.7.25 (24 Dec 2026)

- Settings, Check setup, the Progress tab and the Run and Stop steps are now shared with the GC app. They look and work as before, apart from the points below.
- In Windows High Contrast, the charts keep their own colours and background. In the Light theme their lines and numbers were almost invisible.
- A choice changed just before the app closes is remembered. If the settings can't be saved, the app says so.
- A task added to a finished run, such as Create new master list, shows its own progress.
- Esc still closes Help after you follow a link in it to another Help page.
- In the app's own file browser, the list of places no longer shows one with no name.
- Built and installed by hand, Full (technician) edition only.

## 0.7.24 (24 Dec 2026)

- Browse buttons, Help, About and Version history are now shared with the GC app. They look and work as before, apart from the points below.
- Version history, About and Check setup say what to do in the installed app: run the installer again. They told you to replace the app folder.
- About lists the tools the app is built with.
- When the folder in a box has gone, Browse opens the folder above it. It opened C:\.
- The links under the peak viewer's large chart open Help at the right section.
- The app's own file browser shows its Type path button in full, and gives .lcd files their own icon. It opens when Windows' dialogs are switched off.
- Built and installed by hand, Full (technician) edition only.

## 0.7.23 (23 Dec 2026)

- Buttons, tables, notes and pop-ups are now shared with the GC app. They look as before, except that the circle in the cards that choose what to do sits inside the card.
- When a pop-up closes, the keyboard goes back to the button that opened it, not to the top of the page.
- In Windows High Contrast, what is chosen now stands out: buttons, cards, tabs, chips and the molecule on show. Progress bars show too.
- Report: a chosen class button is easier to read in Charcoal and Dark. Earlier runs keep the page they were made with.
- Built and installed by hand, Full (technician) edition only.

## 0.7.22 (23 Dec 2026)

- The layouts of the window, Report, SST and Skyline Link are now shared with the GC app. They look and work as before. The handle between the panes also takes the arrow keys, and Home puts it back.
- On a narrow window, the Skyline Link results panel sits below the steps. It was above them.
- A de-identified Log or support file keeps ordinary words like SST and lcd, even when a folder or group has that name. Names and folders are hidden as before.
- SST: the WIS container box follows the Charcoal and Dark themes, the line by Run says Fatty Acid for a Fatty Acid SST, and a missing date no longer puts an error above the report.
- Built and installed by hand, Full (technician) edition only.

## 0.7.21 (23 Dec 2026)

- Results: a pooled QC with no peak for a molecule is left out of its %CV, mean and SD. Before, it counted as 0, so one missed QC gave a very high %CV. The new Found in QCs column says how many had a peak, e.g. 5 of 6. The %CVs of molecules missing from some QCs change. The SERRF and MetaboAnalyst files don't.
- A stopped run can be opened again, and says which tasks weren't finished. Before, Open previous results could show an earlier run's results after you replaced it and pressed Stop.
- If the integrations you moved can't be saved, the app says so and keeps trying.
- SST: a standard with no tailing factor in some injections needs review, in the report and in the tracker.
- A downloaded update installs only when you choose Restart and update, not when you close the app.
- Safe mode, for a results page this app didn't make, stays cut off from the app when the page is opened in a browser too. Trust this folder works as before.
- Built and installed by hand, Full (technician) edition only.

## 0.7.20 (23 Dec 2026)

- SST runs make their peak viewer and report again. They stopped with an error in every release from 0.7.5 to 0.7.19.
- Save a support file now hides injection names, sample groups and folders everywhere in the file: the Log, the settings and the setup check. Before, some were left in.
- The Log shows when each step started, and a stopped run keeps what it had written. It's saved by itself after every run, in the output folder's logs.
- SST charts: the line where a new WIS mix starts is grey, so it isn't mistaken for a limit.
- Built and installed by hand, Full (technician) edition only.

## 0.7.19 (23 Dec 2026)

- Focus mode: a drawer stays open when the same results page is drawn again, and drawers fit a narrow window at Larger text.
- Esc in Full screen leaves Full screen only.
- The Tutorial's Show me leaves Focus mode first, so you can see the part it points to.
- Focus mode and the Guidance only notice now come from the files the Skylink apps share. They look the same.
- Built and installed by hand, Full (technician) edition only.

## 0.7.18 (23 Dec 2026)

- Apply in Skyline also asks when you removed the peak of only one transition in Skyline. Before, it put that peak back.
- Skyline no longer asks about its audit log when it opens a document with qualifiers that the app made.
- The note about a stopped or failed run goes away when you start the next run.
- About and Check setup no longer say that a sound install is damaged.
- Installer: the sidebar picture is sharp, and the line under the title is no longer cut off.
- Built and installed by hand, Full (technician) edition only.

## 0.7.17 (23 Dec 2026)

- Apply in Skyline asks before it replaces peaks you changed in Skyline, and reports peaks that moved or are gone.
- Large Skyline documents (phospholipid Fatty Acid) have their qualifiers unticked as Quantitative. Make earlier ones
  again to fix them; the results tables were right.
- The app no longer picks a part of a web-installed Skyline that can't start.
- The Tutorial opens on the tutorial and step you left, and Next works after a restart.
- Built and installed by hand, Full (technician) edition only.

## 0.7.16 (23 Dec 2026)

- Edges of fields and buttons are easier to see in every theme. Expected RT is a lighter violet in Charcoal and Dark,
  and the noise bar, weak-signal frames and integration lines are a little darker in Light.
- Chart lines that can sit side by side differ in style as well as colour: qualifiers solid, dashed and dotted, isotope
  lines long dashes, likely names dash-dot.
- The app window always fits on the screen, above the taskbar, including on a laptop.
- The Tutorial and the colours now come from the shared Skylink files. Nothing else changes in how they work.
- Full (technician) edition only for now.

## 0.7.15 (23 Dec 2026)

- Installer: the "install for" page is gone, so an update goes straight to the progress bar. The line above the version
  text shows.
- The Method drop-down is taller, so its text is no longer cut off.
- Full (technician) edition only for now. The Researcher edition gets these changes in the next content release.

## 0.7.14 (23 Dec 2026)

- The app is now called Skylink: LC/MS, with a new sub-title and a line in About saying it is independent of Shimadzu and
  the Skyline team. Settings, folders and updates are unchanged; shortcuts are renamed.
- New icon: two peaks joined by a bridge, lettered LC/MS, in dark blue for Full and light blue for Researcher. The
  installer pages and the start-up and update windows use it.
- The app window reopens where you left it, on the same screen, and no longer hangs on "Opening the window". Restart R
  no longer shows the window before it is ready.
- Full (technician) edition only for now. The Researcher edition gets these changes in the next content release.
- There is no 0.7.13: its build stopped before anything was published.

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

## 0.5.2 (31 Oct 2026)

- Researcher package: Skyline Data Import is open again (the batch's curated transition list, Skyline document and peak viewer from the .lcd files), Review as before; System suitability and the technician's fields (method recommendations, new or other master list, tables to share, researcher data package, phospholipid Fatty Acid method) are shown greyed out, marked Technician only, and never run.
- Help: Technical notes, a page of its own opened from Help (Reference) and from Flags: every limit and threshold the app uses, its value and where it comes from (a published reference, a lab call, the test batch or the instrument), with the references.
- Help: a new How-to group after Start here, with step-by-step guides for common jobs: run a new batch from start to finish, set up Python, the scripts and the Skyline link, handle batch RT drift, read the flags and the peak viewer, adjust integrations in the peak viewer and apply them in Skyline, build the batch's Skyline document from a template, export the peak report, make the results table (SERRF, then MetaboAnalyst), open previous results, update the template list, and share tables and send the researcher data package, in the order of the workflow. The researcher package shows the ones that apply to it.
- Trace profiles (the pooled trace in the shared tables) are scaled to the tallest point inside each molecule's RT window, so a taller neighbour just outside no longer squashes a small target.
- Open previous results and every Browse... button open the Windows dialog from the moment the page shows (a click straight after the app opened could get the app's own browser).
- A rerun into a folder that OneDrive is syncing, or that was copied with read-only files, no longer stops the peak viewer with Access is denied; the peak viewer's saved guide adjustments are kept on a rerun.
- Peak viewer: blanks are integrated where the samples and QCs are, not on a blank's own peak; AC(12:1) takes its ~1.4 peak with the following shoulder (integration notes).
- Peak viewer: S/N (RMS) of each target peak, per injection on the large chart and as the median in the table and its CSV (none where the baseline is cut to zero); a static header above the charts with the molecule and an S/N threshold (default 10) that flags the charts at or below it. Data Import runs no longer show the Skyline pick outside window count.

## 0.5.1 (30 Oct 2026)

- Peak viewer: the green integration guide, placed by the rules, has drag handles on the large chart (or arrow keys) to adjust it per injection; Reset to the rules undoes it. Adjustments are kept in the browser and one button, Export peak boundaries, writes the whole batch as a Skyline peak boundaries file (every molecule in every injection, adjusted where moved); Load reads one back.
- Peak viewer in the Report tab: follows the app's theme. Your adjustments are kept by the app, so they survive restarting it.
- Peak viewer: detection is now detected (every sample and pool), variable or not detected; flags are split into those to review in Skyline and those for information (grey). Every summary count filters the table, with All compounds to show them all again. On wide screens the table and charts sit side by side (J and K step through), and the large chart's labels sit above the plot.
- App: tasks grouped under headings, Review's optional sources are folded and About lists mismatched parts at the top; accessibility fixes from a design audit.
- Skyline Data Review: Apply in Skyline, under the Skyline document, imports that file into a copy of the document (`<document>_adjusted_<time>.sky`, the document itself unchanged), exports its peak report and chooses both. The result says how many boundaries are now in the document.

## 0.5.0 (30 Oct 2026)

- Skyline link: Skyline's own command line, on this PC (no AI, nothing leaves the PC).
- New option under Transition list, Skyline document: the batch's Skyline document made from your template document, with the list and the .lcd files imported and Skyline's own picks exported.
- Skyline Data Review: Export under the batch folder exports the peak report from the batch's saved Skyline document and uses it.
- Check setup shows the Skyline command line found; another can be set under Display and configuration settings > Skyline.

## 0.4.0 (28 Oct 2026)

- Template: new Spiked column (PC_19:0_19:0, PG(17:0_17:0), TG_D5, PE_D31); the transition lists name these 'Name (ISTD)' as in the Skyline documents, and every task reads either form.
- Trace check and Peak viewer: RTs marked confirmed in the template (RT Source) are the target, ahead of the Baker-mapped RT; a target at the same RT as a lighter lipid's isotope is labelled target+isotope; new flags isotope_peak_in_window and baker_trace_low (worded as an estimate, not a verdict on Baker's data).
- Method recommendations: the MRM events come from the batch's .lcd file (as acquired); the Compound Table export is checked against them.
- New task: Results table (Skyline Data Review): the peak report as one area table, the SERRF input, the pooled-QC %CV check and the MetaboAnalyst file; with SERRF's result in the batch folder, the corrected tables too.
- New task: Researcher data package, the transition list, the peak viewer as one file, the compound guide and a README in one folder and a zip to send (Skyline Data Import; optionally with the .lcd files).
- Tables to share: new Trace summary, each molecule's peaks and median trace shape over the batch with no intensities and no single injection, so a batch that may not leave the lab can still be reviewed.
- Two modes at the top: Skyline Data Import (before Skyline, from the .lcd files) and Skyline Data Review (after Skyline, with the peak report). Each shows its own tasks.
- The traces are read straight from the LabSolutions .lcd files (new first step, Read .lcd files), with saturated readings marked; in Skyline Data Review the chromatogram export is needed only when the folder lacks the .lcd file of an injection in the peak report.
- The trace check runs from the .lcd files, with or without a peak report, and moves the expected RTs by the RT calibration.
- Transition list: windows can be fitted from the app's own picks (Import); fitted windows hold Baker's integration range; the status is CHECK only when an RT lies outside its acquisition window.
- New task: Method recommendations, a Compound Table with acquisition windows that hold every RT window, and a changes file with margins, cycle times and points per peak.
- Peak viewer: one target peak per trace (others drawn as 'also in the window', or as tops of a merged group), why a target is not counted, links to the Baker pages, and Baker's peaks and integration range on the large chart.
- Tables to share: the share label defaults to the first injection's acquisition date from the .lcd files; method_changes is shared too.
- Trace check only in Skyline Data Review, worded as the table version of the peak viewer; in Import it runs on its own for the shared tables. Method recommendations: Fixed window around each RT (default ±2 min) replaces Also narrow windows.
- Integration notes (method folder): molecules integrated with a shoulder or as a cluster are treated as merged groups; one still to settle is flagged needs_review. Optional Range Start and Range End columns (template RTs) give an agreed integration range for a cluster: the Peak viewer's guide is that range, moved by the batch's shift. Fitted windows also hold Baker's integration range at its width on Baker's own time scale.
- Method drop-down at the very top: Baker Lipidomics Method; Phospholipid Method Package is listed as a placeholder (nothing runs with it yet).
- Batch folder: every file listed by name, used or not used in the chosen mode.
- Python: only a version older than the scripts need stops a run; an untested one is a note in Check setup.
- Renamed Skyline Lipidomics Analysis Pipeline (the folder is still batch_rt_toolkit).
- Results: a download link on every file written, and Next steps in Skyline (what to import, how to set up the peak report and its live view, how to export it for Review). Under the steps: a peak report picker (a report saved outside the batch folder) and a template list picker (another master list, for example another lab's; Help lists the columns it needs).
- Peak viewer: flags in plain words with icons; saturated points marked as in the GC-MS/MS toolkit; green dashed suggested integration from the rules; a Baker reference chart per molecule (Baker's own trace, with the Baker traces method file); an All compounds panel; a blank mark beside Peak seen in when the blanks reach 80% (amber) or 100% (red) of the peak; a download link for the batch list.
- Two files to send on: this batch's peak viewer as one .html file (injection names kept), and the method's compound guide (.html, no batch data: every compound, its RT, how to integrate it, its Baker charts).
- Suggested integration: edges at 2% of the peak over the baseline; grouped molecules take only the tops joined to the target inside Baker's integration range.
- Notes for Skyline (under Transition list): each molecule's flags written into the list's Molecule Note column, so Skyline shows them.
- Peak viewer: a peak counts against the blanks by its height over the baseline (so drift onto a higher blank baseline no longer drops it); new flag rt_drift when the target is 0.1 min or more off its batch median in 2 or more injections.
- Results and Report say what each file is for, with the file name in small type; the transition list to import into Skyline is named as such.
- Skyline Data Review shows only its own tasks: RT calibration runs by itself with Peak viewer or Trace check, and the transition list is made in Import.
- Python 3.9 to 3.14 tested (full Import and Review runs give identical outputs).
- Skyline Data Review: a chromatogram export picker under the batch folder (files saved elsewhere; used instead of the .lcd files). Download links always give the file of the latest run, never the browser's saved copy.
- Create new master list (under Method files, or from the New master list recommended note when, for most molecules, a batch's shift is larger than half their RT window): a new template version on the batch's RTs, with the batch reference, RT calibrants, isotope pairs and in-house RT table to match, for a new column, gradient or instrument.
- Open previous results (beside Run): the Results, Report and Next steps of an earlier run, read back from its output folder; summary.csv now records the mode.
- Researcher package: a separate zip in which Skyline Data Import is locked; researchers check their own batch with Skyline Data Review (batch check, RT calibration, peak viewer, trace check).
- After updating: Peak viewer counts from 0.3.0 could count a small peak beside the real one: run the peak viewer again to compare batches.

## 0.3.0 (27 Oct 2026)

- The method folder holds the template list (`LIPIDS_Template_V02-02-04`) instead of the released list; every task builds its Skyline list from it.
- New task: Transition list for this batch, from the template: RTs shifted by the RT calibration (or the anchors) and windows fitted to the batch, with a check file that flags large window changes and RTs or windows outside the acquisition window.
- New task: Tables to share, per-molecule tables with no injection, sample or folder names, in fixed layouts, after a search for those names.
- New Report tab: the peak viewer page with a batch summary on top (counts, RT alignment, window changes).
- RT calibration and Batch check no longer write shifted lists; the Transition list task does.
- About lists every method script's version (held in the manifest).
- After updating: Shifted lists from 0.2.0 kept the template's windows; build the list again to fit them to the batch.

## 0.2.0 (27 Oct 2026)

- New task: Peak viewer, a page with every molecule's trace in every injection at the aligned expected RT, marking peaks seen, isomers, isotopes, saturation and Skyline's picks.
- Results: Open the peak viewer button.

## 0.1.0 (27 Oct 2026)

- First release: batch check (with a batch-shifted transition list), RT calibration, trace check and acquisition method on one batch folder of Skyline exports.
- Made from the Shiny app foundation (GC-MS/MS toolkit app 7.7.2).
