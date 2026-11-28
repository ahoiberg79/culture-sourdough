# CULTURE v1
Static, dependency-free app. Upload all files in this directory to a new GitHub repository, import into Vercel, choose Other framework, no build command, output directory root. Or run `python -m http.server 8000` here and open http://localhost:8000. Install from the mobile browser menu after loading over HTTPS. Offline cache is best effort. Browser storage is origin/device specific; export JSON regularly.

Formula includes all seed flour and water. Prefermented flour includes seed flour. Seed inoculation is seed mass divided by fresh levain flour. Vermont preset normalizes King Arthur's published Hamelman formula (assumes 100% hydration white seed); process defaults are approximate, not a reproduction of the book edition. Other presets are original starting points. Yeast is instant and hybrid mode requires entering a positive yeast percentage if desired.

Model: Q10=2 working assumption; matched history is normalized to 75F and blended with two baseline pseudo-observations. It does not infer causation or guarantee readiness. Bulk temperature input updates the estimate; levain uses the recipe temperature as a proxy. No background notification, cloud sync, images, backward planner or automatic yeast dose model in v1. Cold proof and preheat are sequential in this release. Use a suitable baking vessel and monitor doneness. No dependencies or build step.

## v1.1 update
Replace the root application files with this release, including the new styles.css. Existing local data uses the same storage key. Back up before updating. Previous/next browse independently of the active timer; Complete & advance changes the active step. Reopening resets later step timestamps after confirmation, retaining observations. The service worker cache is versioned separately from stored data. Close and reopen installed app tabs if an older cached version remains.

## v1.2
Independent persistent countdowns on each schedule step, including a fold interval timer. Start, pause, resume, stop, reset, edit duration or extend. Countdown controls do not change actual process timestamps. Start upcoming step countdowns by browsing to them; the timer shelf is available on every tab. Fold logging restarts the interval until the final fold. Timers show overdue time but do not deliver background alarms. Original estimates and countdown adjustments are retained in JSON backups. Existing active bake countdowns migrate from their current step start. Back up before upgrading.

## v1.3
New plans open in preview. Begin bake activates the session without starting a clock. Start step explicitly records process start; countdowns remain independent. Completing a step leaves the next step pending. Manage bake allows reset or discard; step timing details allow resetting the current step. Existing sessions retain their recorded progress and can be reset to preview. No background alarms.
