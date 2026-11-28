# Hillington Tales

A top-down adventure game set in the Hillington Ct neighborhood, starring Kevan the Great. Kevan and his friends get Graham's bat back from Arman the T: clear the corner house basement, burn the red tree, beat the tunnels, then take on Arman in his hideout. On the side: wade into Difficult Run to fish, and ride the buck on the back lawn.

- Launch: say "launch kevan-the-great" (serves `index.html` on port 8765), or open `index.html` in a browser.
- Play online: https://kevanmoniri.github.io/hillington-tales/ (public, but asks search engines not to list it), or the claude.ai link at https://claude.ai/artifact/JcjkF3ff2f9kFZjbFghTbZ (ask Claude to republish it after changes to `index.html`).
- Data: the map was drawn by hand from satellite and Street View screenshots. Characters are friends' names; their looks are placeholders. No outside data, no server.
- Leaderboard: players type a name at the start. On the GitHub Pages link, results go to one shared board (the claude.ai link can't reach outside services, so there only signed-in claude.ai viewers share a separate board): a free Supabase project ("hillington-tales", in the "Hillington Tales" organization), table `runs`. Its rules let anyone add a run and read runs, but not change or delete one; bad values (stars outside 1-4, odd times) are refused. The key in `index.html` is Supabase's public "publishable" key, meant for web pages. Remove a fake or test score in the Supabase SQL editor. Ranked by stars, then fastest time, per mode. Each browser also keeps its own copy, so a run still shows if the board can't be reached.
- Stars: 3 under 5 minutes, 2 under 7, 1 for finishing, plus 1 for the hidden time capsule.
