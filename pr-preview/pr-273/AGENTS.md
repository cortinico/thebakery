# Repository agent instructions

These instructions apply across the repository. Read `CLAUDE.md` for the site architecture, layouts, data model, and detailed script behavior. Keep this file focused on working conventions and the editorial workflow for podcast episodes.

## Working in this repository

- Inspect the current branch and working tree before editing. Preserve existing user changes and keep unrelated work out of the task.
- Use the requested episode branch (`nc/<episode-number>`) for episode work. Create a separate worktree when requested for parallel or unrelated work, based on the branch that contains the files needed.
- Do not rename a branch that already has the requested name. Do not commit, push, or open a pull request unless asked.
- Do not add or run tests unless the user asks. Use `git diff --check` and inspect generated artwork when appropriate.

## Episode creation workflow

Use these steps when preparing a new Developers' Bakery episode.

## Branch and post

- Confirm the release date and episode number. Use the date in the post filename and front matter; use the unpadded episode number in the canonical permalink (`/<number>/`).
- Generate the initial post from `scripts/` with `yarn create-episode --title '<title>' --slug '<slug>' -d YYYY-MM-DD -n <number>`. Set the right format; Fresh from the Oven episodes use the three-host layout.
- Base the title on the whole episode. For a news roundup, don't let the first story dominate the title if the discussion covers several topics. Offer title options when useful, then update the post filename, title, slug redirect, audio filename, excerpt, and description together when the title changes.
- Write show copy in the hosts' collective voice (“we”). Keep the introduction concise, representative of the whole episode, and specific about the main topics.
- Read and use the latest transcript and any description the user has edited. Do not invent topics, project names, or URLs. Preserve corrections the user provides.

## Artwork

- Generate artwork after the title is settled: `yarn create-artwork -n <number> --host-episode` for Fresh from the Oven, or use the guest image option for a guest episode. Run the command from `scripts/`.
- Include both the square podcast cover (1200×1200) and wide social artwork (1200×630). Review the wide artwork after generation because it renders the episode title.
- For 100-series square covers, keep the episode number's left edge aligned with the #9x covers. Use the current `episode-cover.svg` and `episode-artwork.ts`; do not shift only the number of the current episode or alter the 9x layout.

## Show notes and Audacity chapters

- Keep chapters concise and well spaced; around 8–10 chapters is usually enough. Use chapter names that make listeners curious while still describing the segment. Avoid labeling every tangent or blooper.
- Include `00.00 Intro` and an `Episode Start` entry at its transcript timestamp. Keep the chapter list in the same format as recent posts.
- Create/update root `labels.txt` in Audacity tab-separated label format: start time in seconds, end time in seconds, then label. Use equal start and end times for point chapters. Make its labels and timestamps match the post's chapter list.
- Add the relevant primary links under Resources and Recipe of the Week cards. Verify links for tools and announcements; if a project URL cannot be verified, leave it out rather than guessing. Recipe cards use a host id from `_data/hosts.yml` and include the same named tools in the body/resources where appropriate.
- Keep names and branding as provided by the user (for example, Ciacola), and use the canonical project URL they supply.

## Spotify and audio

- The post body starts with the Spotify iframe: the RSS template uses the first `</iframe>` to extract the episode description. Keep the iframe commented while an episode is unpublished; uncomment it once the Spotify episode is live.
- Prefer Spotify's episode-specific embed code, not a show-level player. Use the current generated style used by episode 105: `https://open.spotify.com/embed/episode/<id>...`, full-player height 352, and the current iframe attributes. Use the exact episode ID from Spotify; never guess it. If space calls for a compact player, Spotify recommends 152px for new placements.
- Leave `podcast_duration` and `podcast_length` as `TODO` until the audio file is available. Then use `yarn attach-audio -n <number> -a <file>.m4a` to fill duration, byte length, and the audio link.

## Episode review

- Before wrapping up, check that the post filename, title, redirect, canonical permalink, artwork, audio filename, chapters, and labels agree.
- Keep generated episode assets and edits scoped to the requested episode.
