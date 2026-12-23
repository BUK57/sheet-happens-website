# Sheet Happens website

The pages behind https://play-sheethappens.com, published with GitHub Pages.

This repository is public: only add files that anyone may read. Keep `privacy.html`, `delete-account.html` and `app-ads.txt` at these addresses, because the app stores link to them.

## Switching things in the game (`liveops.json`)

The game reads `liveops.json` when it opens, when the player comes back to it and between nights (at most every 10 minutes). Use it to turn features on, run events, post notes, or switch off something that's broken, without an app update.

- To turn a feature on for every player, change its `false` to `true`.
- To switch something off, add it to `off`, for example `"off": ["ads", "mechanic:mosquito"]`.
- Raise `version` by 1 with every change. The game ignores a file with a lower number than the one it has.
- Check the file before publishing: `npm run liveops:check -- <path to liveops.json>` in the game's repository. Every field is explained there in `docs/liveops/README.md`.
