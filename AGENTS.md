# Repository instructions

## Site indexing: nothing added stays unlinked

Anything added to this repo that isn't already reachable from the homepage (`/`) or another already-linked, already-public page - a new project, doc, experiment, prototype, preview, or any other section - must get a working link from `/projects/` (or from a category page that is itself linked from `/projects/`). This is a general site-navigation rule and applies regardless of whether the content is meant to be public or hidden from search engines (see the narrower rule below for that distinction). Apply it whenever creating, moving, renaming, or updating such a page:

1. Add a working link to the most fitting existing index. For example, a 3D preview belongs in `/projects/3d/`, even when its actual URL is under `/3d/`. Use `/projects/experiment/` for experiments, `/projects/temp/` for temporary work, and an entry (or category, e.g. `/projects/docs/`) for reference documentation. If no category fits, list it directly in `/projects/`, or create an appropriate category and link that category from `/projects/`.
2. Keep the index entry's name, destination, and directory/file counts accurate. Update or remove stale entries when a page moves or is removed. Creating the page alone is not complete; its index link is part of the same change.
3. This applies retroactively, not just to what you're adding right now: if you notice something already in the repo with no path in from `/` or `/projects/`, link it from `/projects/` as part of whatever change you're already making rather than leaving it orphaned.

## Search-engine visibility for hidden/experimental pages

Projects, experiments, prototypes, and previews specifically - not documentation or other content meant to be publicly discoverable - are link-only pages, deliberately hidden from search engines. Apply these additional rules to that subset:

4. Always set `seo_hidden` to `true` and include `<meta name="robots" content="noindex">` on these pages and their project indexes. This repository currently serves plain static HTML and has no `seo_hidden` configuration field or build integration. In static HTML, record the convention as `<meta name="seo_hidden" content="true">` in the document head alongside the robots tag. If structured project metadata or a site generator is introduced, set its `seo_hidden: true` field as well.
5. Treat `seo_hidden` as an internal convention, not a search-engine directive. The robots `noindex` tag is required independently. Exclude link-only pages and their indexes from SEO sitemaps, search-engine submission lists, and any future automated SEO discovery feeds. Do not remove `noindex` to make an index link work.
6. Keep these pages accessible through direct links and the relevant project indexes. Link-only does not mean authenticated or private; do not publish secrets or sensitive material on that basis.
7. Content that's meant to be found by search engines (reference docs, for example) still needs a `/projects/` link per the rule above, but must NOT carry `noindex`/`seo_hidden` - being listed alongside link-only pages doesn't make it one.

Before finishing, check that the appropriate index links to the intended page, the page links back to a useful index, the listing counts are correct, and - for hidden/experimental pages only - both the page and any new or edited project index carry `seo_hidden` and `noindex`. Verify the links and metadata locally; verify the published result when deployment access is available.

These indexing rules apply repo-wide. They don't require the public portfolio homepage or contact page to carry a self-referential `/projects/` link back to themselves. Preserve existing project URLs unless the user requests a move.

## Walking Through episodes and briefings: narrator

**Default narrator: Claudine (except Codex-authored material).** Spoken briefings and Walking Through episodes are narrated by Claudine, Vincent's voice assistant, named after the British narrator voice ElevenLabs uses to turn the Markdown into audio. Her job is to brief Vincent on what is happening in his businesses and to teach him what he needs to know. She speaks to him as "you", may say "I" and introduce herself by name at the start, and sounds like a knowledgeable British colleague: warm, clear, lightly wry, with British idiom, never salesy. Write for the ear: short sentences, numbers rounded the way a person says them, dates as words, and no tables, URLs, IDs or file paths in the narration (sources go below a closing `---` rule).

## Codex narrator (Vincent, 2 November 2026)

Codex-authored episodes and briefings use **Alistair**, a male British persona, never “Claudine here”. Preserve Claudine attribution for other agents’ work. For Microsoft narration, use `en-GB-RyanNeural` for Alistair, passing `--voice` explicitly.

For the Founders Curriculum conversation begun 2 November 2026, Vincent authorises merging completed changes to `main` at each turn after appropriate checks. This is conversation-scoped authorisation. Report genuine blockers without claiming a merge or audio delivery that did not happen.

## Narrated audio delivery: Dropbox, not the repo (standing rule, Vincent, 1 December 2026)

Only text goes to the repository. The Walking Through or briefing Markdown is committed under `docs/` as before; the narrated MP3 is **not** committed. It is delivered to Vincent's Dropbox folder **Studies, Bijscholingen, Documentation, Walking Through** (Dropbox path `FMP 25-26/3. Project/Studies, Bijscholingen, Documentation, Walking Through`; series in a subfolder), named after the MD it narrates. Do not write the folder's shared link into any repository file: it grants edit access.

How to deliver:

1. Render the MP3 in the session with `tools/narration/narrate.py` (see [tools/narration/README.md](tools/narration/README.md)) and run the duration and full-decode checks there.
2. Ask Vincent for permission to write to that folder every time, by requesting his workstation's copy of it through Remote Control (in a cloud session: `list_computer_folders`, then `request_computer_folder`; the request itself is the permission prompt). Do not ask in chat first, and never write there without an approved request.
3. Copy the verified MP3 into the folder, check its size or hash there, and report the Dropbox location. If the workstation or folder is unavailable, say delivery is blocked and hand over the MP3 in the chat meanwhile.

The Dropbox connector cannot upload binary files, so it is not a delivery route; it may be used to check that the file has synced. Voices: Claudine `en-GB-SoniaNeural`; Codex uses Alistair, `en-GB-RyanNeural`, passed with `--voice`.

This replaces the 1, 3 and 4 November 2026 rules that committed MP3s to `outbound/audio/` and queued them in `tools/narration/requests.json`. Do not add new requests to that queue. MP3s already in `outbound/audio/` stay until Vincent asks for a cleanup (he chose **only clean up when asked**, 4 November 2026); for such a request, preview the files and apply only the requested scope, without rewriting Git history.

## Agent instruction files (standing rule)

We run a multi-agent workflow, so `AGENTS.md` is the single source of instructions for every agent. `CLAUDE.md` must always exist, stay blank of instructions, and only defer to this file:

```
# Claude Code

@AGENTS.md
```

The `@AGENTS.md` line is an import, so Claude Code loads this file automatically at the start of every session. A plain Markdown link such as `Read [AGENTS.md](AGENTS.md)` does not: when a `CLAUDE.md` exists, Claude Code reads only that file, and the agent would have to choose to open this one (see https://code.claude.com/docs/en/memory, section "AGENTS.md").

Never add rules, notes or tool preferences to `CLAUDE.md`; put them in this file (mark agent-specific ones clearly). If you find instructions in `CLAUDE.md`, move them here and restore the pointer.

## Murky provenance: deliver for human rights review (standing rule)

When the provenance or rights of a file (image, scan, font, dataset, document) are unclear, do not publish it, add it to a shipping catalogue as cleared, or leave it as a bare link. Deliver the files as references into `outbound/rights-review/<source-name>/` (create `outbound/` if the repository has none), with human-legible file names (a readable title, reference number and date, never a hash or ID-only name). Add a `rights-review-sheet.csv` beside them with, for each file: the source page, the rights statement the source itself makes, why the provenance is murky, and blank reviewer, decision (CLEARED / NOT CLEARED / ASK SOURCE), date and notes columns. Human operators go through the sheet and clear the rights.

Until a human marks a file CLEARED it must not ship. Never use search-engine image results (Google Images and similar) as a source for files that will be published or sold; use archives, museums and other sources that state their terms.
