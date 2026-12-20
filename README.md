# Santa Tracker 🎅

A Christmas Eve Santa tracker for Asher, Malia, Liam, Charlie, Stella, Henry & Jack.

- Santa leaves the North Pole about 6 PM on Christmas Eve and arrives at **midnight** (local time on each device).
- After midnight: a "Santa Was Here!" screen and a letter from Santa.
- Tabs: Tracker, Flight Log, Nice List, Meet the Elves, Elf Cam, Storybook, Elf Mail, North Pole, Elf Games, Elf Kitchen.

## Editing
Everything kid-specific lives in the `CONFIG` block near the top of the script in `index.html`
(search for `EDIT THESE SETTINGS`): Nice List reports, Santa's letter, times.

## Test mode
Add `?test` to the URL (or `?test=5` for a 5-minute run) to watch a quick full trip on one device.

## Elf Mail
Letters the kids write are saved on the device they were written on and shown in a "Letters sent to Santa" list under Elf Mail.

## Hosting
Hosted with GitHub Pages from the `main` branch (Settings → Pages → Deploy from a branch → main / root).
