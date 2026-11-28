# AIOMetadata: what this server changes

Everything that differs from stock AIOMetadata, so it can be done again after
an update. Written 2026-09-27.

- **Fork:** `github.com/aRamadi/aiometadata`, branch `claude/cool-curie-t5fpt7`
- **Based on:** upstream `cedya77/aiometadata` release **v4.2.1** (tag
  `v4.2.1`, commit `bf7f520c`, 2026-11-28; rebased 2026-11-28). Earlier bases:
  v3.9.0 (2026-11-16), v3.4.1 (2026-10-03), v3.3.2 (2026-10-02),
  3.0.0 (upstream `dev` merge `932d4d7c`, 2026-09-21).
- **Rollback:** the previous versions of the branch are kept on GitHub as
  `fork-3.9.0-backup`, `fork-3.4.1-backup`, `fork-3.3.2-backup` and `fork-3.0.0-backup`; the
  database from just before each update is
  `data/addon/db.sqlite.bak-before-4.2.1` (and `-3.9.0`, `-3.4.1`, `-3.3.2`).
- **Built by:** `~/aiometadata/compose.yaml` (`build.context` points at the
  fork branch), so `docker compose up -d --build` in `~/aiometadata` deploys
  whatever is on that branch.
- **Patches:** on the server, `~/aiometadata/fork-changes/` holds this guide
  and the thirteen code changes as `000N-*.patch` files, one per commit, oldest
  first. On GitHub the branch itself has them, plus this file in `docs: ...`
  commits, which a rebase simply carries along.

## 1. Code changes (13 commits)

| # | Change | What you get | Files |
|---|--------|--------------|-------|
| 1 | **Dockerfile: `npm ci` → `npm install`** | The image builds even when `package-lock.json` is out of step with `package.json` | `Dockerfile` |
| 2 | **"Original Title" display language** | A new entry in **Display Language**. Every title shows in its own original language; overview, genres, certifications and art stay in a real fallback language (English). The sentinel value `original` is turned into a real language code before any TMDB/TVDB call, so no API ever sees `language=original` | `addon/utils/resolveApiLanguage.ts` (new), `parseProps.js`, `getMeta.js`, `getTmdb.ts`, `getSearch.ts`, `warmupTargets.js`, `fanart.ts`, `addon/index.ts`, `configure/src/data/languages.ts` |
| 3 | **"Original Title Languages" list** | Under **General settings**, a list of languages (e.g. Arabic) whose titles always show their original title, while Display Language stays English for everything else. Stored as `originalTitleLanguages` in the config | `resolveApiLanguage.ts`, `parseProps.js`, `getMeta.js`, `addon/types/index.ts`, `configure/.../GeneralSettings.tsx`, `configure/src/contexts/config.ts` |
| 4 | **"AER 1.0" version badge** | The header reads `v4.2.1 · AER 1.0`, so you can tell your build from stock. The real addon version is untouched (the config import/export check still uses it) | `scripts/generate-build-info.js`, `addon/index.ts`, `configure/.../Header.tsx`, `configure/src/contexts/ConfigContext.tsx` |
| 5 | **Cache follows the Original Title Languages list** | Editing the list takes effect at once instead of serving titles cached under the old list | `addon/lib/getCache.ts` |
| 6 | **Worldwide release region** (2026-09-27) | **Release Region → "Worldwide (release in any country)"** in the Discover builder. Stops a release-type filter (digital, physical…) from being narrowed to your language's country (US). Stored as `region: "any"` | `addon/lib/getCatalog.ts`, `configure/.../DiscoverBuilderDialog.tsx` |
| 7 | **Catalogs carry their collection folder** (2026-09-27) | Each catalog in the manifest gets a `folder` field with the title of the collection folder it sits in. Relay uses it to label repeated names ("Popular Movies · Netflix"). Stremio and AIOStreams ignore it | `addon/lib/getManifest.ts` |
| 8 | **Trending by original language** (2026-10-02) | TMDB Trending Movies / Series keep only titles originally in the languages listed in `TMDB_TRENDING_ORIGINAL_LANGUAGES` (`en` here: no Korean, Hindi, Japanese...), in TMDB's own trending order. Each page stays 20 titles (page n is that slice of the filtered chart, read from TMDB page 1 on; chart pages kept 10 minutes). Unset: the worldwide chart, unchanged. TMDB's chart has no language filter, and a Discover catalog sorted by popularity matched only about half of it for movies and a quarter for shows | `addon/lib/getTrending.ts` |
| 9 | **Trailers in the Original Title Languages** (2026-10-03) | TMDB is also asked for videos in the Original Title Languages (Arabic here). A title made in one of them shows its own trailers first, then English; anything else keeps the old choice (display language, else English, else any) but never takes an Arabic-tagged trailer. Most Arabic series' trailers on TMDB are tagged Arabic only, so before this they had none. No list set: unchanged | `addon/utils/resolveApiLanguage.ts` (`videoLanguagesFor`, `pickTrailers`), `addon/lib/getMeta.js` |
| 10 | **TMDB show mapped to a bigger IMDb series** (2026-10-04) | TMDB's Monster: The Lizzie Borden Story maps (through TVDB) to IMDb's Monster, which has it as season 4. Built from TMDB, it took Monster's IMDb id with its own season-1 numbering (Dahmer's episode ids) and replaced Monster's cached meta. Now, when TMDB doesn't list that IMDb id for the show and the IMDb series has more seasons, it answers with the IMDb series' own meta (Monster (2022), all seasons): the same as before, but reliable | `addon/lib/getMeta.js` (`borrowedImdbSeriesMeta`) |
| 11 | **Newest TVDB backdrop on a tie** (2026-10-04) | TVDB backgrounds often share the top score, and the first listed (usually the oldest) won. Now the newest of the equally rated backgrounds wins (Monster: the 2026 backdrop with all four stories instead of 2024's Menendez one). Applies to every TVDB series and movie backdrop; posters and logos unchanged | `addon/utils/tvdbLanguage.ts` (`artworkBeats`, `newestBackgroundsFirst`), `addon/lib/tvdbCacheNormalizers.ts`, `tvdb.ts`, `getMeta.js`, `getSearch.ts` (each `findArtwork`) |
| 12 | **New season IMDb hasn't listed yet** (2026-11-15) | Love Is Blind, Habibi's season 2 (Nov 2026) isn't on Cinemeta yet, and both seasons have 10 episodes, so upstream's 1:1 fallback gave season 2 season 1's ids (`tt31408266:1:1`...). Relay keys episodes by id, so season 1 showed no episodes and season 2 played season 1's sources. Now a TMDB season that starts after IMDb's last episode keeps its own number (`tt31408266:2:1`), which is what the stream addons search for | `addon/lib/getMeta.js` (`isNewImdbSeason`) |
| 13 | **Title cards keep the Original Title Languages** (2026-11-16) | Upstream's v3.9.0 builds Simkl title cards with a new `tmdbLocalizedText` helper that didn't pass the Original Title Languages; now it does, so an Arabic title there keeps its Arabic name like everywhere else (part of change 3's behaviour) | `addon/lib/getMeta.js` (`tmdbLocalizedText`), `addon/lib/titleCards.ts` |

Tried and dropped (2026-10-04): anthology stories (Monster: The Lizzie
Borden Story) as their own entry with the series' season-4 episode ids.
Strand always asked that entry for season 1 and dropped S04-named files,
so it never played there. The code is on the branch
`anthology-attempt-backup`; change 10 is what was kept.

Commits 2, 3 and 5 are one feature (original titles) and depend on each
other, in that order.

## 2. Settings in `~/aiometadata/.env`

These live in `.env`, not the code, so an update keeps them. Listed here in
case `.env` is ever rebuilt from `.env.example`:

| Setting | Value | Why |
|---------|-------|-----|
| `CACHE_WARMUP_MODE` | `essential` | Chosen over comprehensive: lighter background warming |
| `MAL_WARMUP_ENABLED` | `false` | No MyAnimeList warming |
| `META_COLD_STORE_ENABLED` / `META_COLD_STORE_MAX_BYTES` | `true` / `2gb` | Keeps looked-up metadata on disk |
| `PREFER_SMALLER_LOGOS_TMDB` | `true` | |
| `NODE_OPTIONS` | `--max-old-space-size=1024` | |
| `TZ` | `America/New_York` | |
| `POSTER_CACHE_ALLOWED_HOSTS` | `postersplus,postersplus-test` | Lets the poster proxy reach the PostersPlus containers. The proxy only fetches from private-network hosts listed here; `postersplus-test` (the AER test build, ~/postersplus-test) was added 2026-10-03 |
| `POSTER_CACHE_PROVIDER_POLICIES` | `[{"domain":"postersplus",...,"ttl":"12h"},{"domain":"postersplus-test",...}]` | Added 2026-09-27: players re-fetch PostersPlus posters twice a day, so the "#N Today" trending badges stay current |
| `TMDB_TRENDING_ORIGINAL_LANGUAGES` | `en,ar` | Added 2026-10-02 (**needs change 8**): Trending catalogs keep only English- and Arabic-language titles (Arabic added the same day). Comma-separated ISO 639-1 codes (`en,fr`); empty or missing shows the full worldwide chart |

## 3. Your catalog setup (stored in AIOMetadata's database)

Made in the database on 2026-09-27. It survives code updates, but two of
these only work with the fork's code changes:

- **Latest Movies** (`tmdb.discover.movie.latest_movies.vx0fe6`): English,
  released (digital/physical/TV) up to today, at least 25 votes, newest
  first, region **Worldwide** (**needs change 6**; without it the region
  falls back to US and the list is US digital releases only).
- **Latest Series** (`tmdb.discover.series.latest_series.g26xit`): English,
  premiered up to today, at least 5 votes, newest first.
- Both sit right after TMDB Trending/Popular and show on home.
- **Deleted:** `tmdb.discover.movie.trending_movies.1iws4f9` (the Discover
  collection's all-genres "Trending Movies", which was really "most popular"
  and clashed with the real TMDB Trending).
- **PostersPlus poster URL** (Settings → custom poster URL): starts
  `http://postersplus:8000/poster?…` — the container's own address, which the
  poster proxy fetches from inside Docker (`POSTER_CACHE_ALLOWED_HOSTS`),
  instead of going out through the public domain. It has no `mdblist_key`
  (AIOMetadata has no MDBList key, and an empty placeholder drops the URL;
  PostersPlus uses its own) and no
  `imdb_id={imdb_id}` since 2026-09-28. AIOMetadata drops the whole URL when
  a placeholder is empty, so titles with no IMDb id (web series) got no
  PostersPlus poster; PostersPlus 1.2.0+ needs only `tmdb_id`. Keep it out if
  the URL is ever regenerated in PostersPlus's configurator.
- **PostersPlus landscape URL** (Settings → custom landscape URL, added
  2026-09-29): `http://postersplus:8000/poster?…&shape=landscape&…`, ending in
  `&landscape_score_out_of_10=true` (added 2026-09-30) so the card reads
  "★ 4.4" like the portrait posters, not "★ 44". Relay serves it to apps as
  each title's Thumb image (Relay 5.38.0+).
- Relay's folder labels (**need change 7**): without it, Relay shows 50
  identical "Popular Movies" rows again.

### Changing the Trending languages

- After changing `TMDB_TRENDING_ORIGINAL_LANGUAGES`, recreate the container
  (`docker compose up -d` in `~/aiometadata`) and clear the saved Trending
  pages, or they're served until they expire (a day):
  `docker exec aiometadata_redis redis-cli EVAL "local n=0 for _,k in ipairs(redis.call('KEYS', ARGV[1])) do if not string.find(k,'discover',1,true) then redis.call('DEL',k) n=n+1 end end return n" 0 '*tmdb.trending*'`
  (piping `--scan` into `xargs` doesn't work: the key names contain quotes).

## 4. On the host

- **Nightly cache clear** (2026-09-27): `~/aiometadata/flush-catalog-cache.sh`,
  run by the `ubuntu` user's crontab at 06:55 and 07:55 UTC; it only acts at
  2:55 AM New York time. Deletes AIOMetadata's cached catalog pages (redis
  `e2:catalog:*`) just before Relay's 3:00 AM full warm-up, so rebuilding
  happens at night. Log: `~/aiometadata/flush-catalog-cache.log`. Upstream
  changing its redis key names would make it a silent no-op: check the log
  shows a count above 0 after an update.

## 5. Updating to a newer AIOMetadata

The changes live on the fork branch, so an update means moving that branch
onto the new upstream and redeploying. From a clone of the fork:

```bash
git remote add upstream https://github.com/cedya77/aiometadata.git  # once
git fetch upstream
git checkout claude/cool-curie-t5fpt7
git fetch upstream --tags
git branch fork-<old version>-backup   # and push it, to roll back to
git rebase vX.Y.Z              # the release tag; replays the 13 commits on it
# fix any conflicts, `git add` them, `git rebase --continue`
git push --force-with-lease origin claude/cool-curie-t5fpt7
cd ~/aiometadata
sqlite3 data/addon/db.sqlite "VACUUM INTO 'data/addon/db.sqlite.bak-before-X.Y.Z'"
docker compose up -d --build
```

Use the release tag, not `upstream/dev`: `dev` carries unreleased work past
the latest release.

Or from these patch files, on a fresh branch off the new upstream:
`git am -3 ~/aiometadata/fork-changes/000*.patch`.

Since v4.0.0 upstream is AGPL-3.0-or-later plus FSL-1.1-ALv2 (was GPL-3.0)
and every source file starts with two `// SPDX-License-Identifier` /
`// Copyright` lines. A change whose first line is a `require` conflicts with
them: keep upstream's two header lines, then the fork's line.

v4.1.0 fetches addon, catalog and manifest links only from public hosts unless
`OUTBOUND_ALLOWED_PRIVATE_HOSTS` lists them. Every link in this config is
public, and the PostersPlus poster URL goes through the poster proxy
(`POSTER_CACHE_ALLOWED_HOSTS`), so nothing was needed; set it if a catalog or
addon on the Docker network is ever added.

**Where conflicts are expected** (3.9.0 → 4.2.1, 2026-11-28: changes 2, 3, 4
and 11; earlier notes from the 3.4.1 → 3.9.0 rebase, 2026-11-16;
`git rerere` is on in the scratch clone, but a fresh clone starts without it):

| Change | Applied cleanly? |
|--------|------------------|
| 1 Dockerfile | Yes |
| 2 Original Title | **No**, `addon/lib/getMeta.js` and `addon/utils/parseProps.js`. Since v3.9.0 the movie and series TMDB detail calls go through upstream's `fetchTmdbDetails()`: take upstream's one-line call everywhere and resolve inside that helper (`const apiLanguage = resolveApiLanguage(language)`, `language: apiLanguage`). Take upstream's certification code (`buildCertificationMap`) too. In parseProps.js keep upstream's `require` lines and add the `resolveApiLanguage` one; keep upstream's `processOverviewTranslations` and add `language = resolveApiLanguage(language);` as its first line. Calls still passing `language` as is are fine: `getTmdb.ts` resolves "original" before any request. On 4.2.1 only `processOverviewTranslations` (upstream reworded its Portuguese comment): keep upstream's lines after the added one |
| 3 Original Title Languages | **No**, only the parseProps.js `require` line: add `shouldUseOriginalTitle` to it. On 4.2.1 instead: the `GeneralSettings.tsx` imports (license header; keep both) |
| 4 AER badge | **No**, `configure/src/contexts/ConfigContext.tsx`: upstream adds fields to the `ConfigContext.Provider value={{...}}` line every release. Keep upstream's line and add `aerVersion` after `addonVersion`. On 4.2.1 also `addon/index.ts` (keep upstream's `sourceCodeUrl` and add `aerVersion`) and `Header.tsx` (the version is now an About button: keep upstream's button, append `{aerVersion ? ` · ${aerVersion}` : ''}` to its text and title) |
| 5 Cache key | Yes |
| 6 Worldwide region | Yes |
| 7 Catalog folder | Yes |
| 8 Trending languages | Yes |
| 9 Trailer languages | **No**, `addon/lib/getMeta.js`, the same calls as 2: keep upstream's `fetchTmdbDetails()` call, and in the helper send `include_video_language: videoLanguagesFor(langCode, config.originalTitleLanguages)` |
| 10 IMDb series guard | Yes; one call in `getMeta()`'s `case 'series'` and a function before `handleTvdbCollection` |
| 11 Newest backdrop | On 4.2.1 **no**, only the license header above the `require` lines of `getSearch.ts`, `tvdb.ts` and `tvdbCacheNormalizers.ts`; a line at the top of each `findArtwork` and the tie rule in `deduplicateArtworks` |
| 12 New IMDb season | New on v3.4.1, clean on v3.9.0 and v4.2.1; one condition in the IMDb branch of the episode id builder and `isNewImdbSeason` just before `videosPromises` |
| 13 Title cards | New on v3.9.0, clean on v4.2.1 |

After updating, check:

1. **Display Language** offers *Original Title*, and **General settings**
   has *Original Title Languages*; an Arabic title shows its Arabic name.
2. The header shows `· AER 1.0`.
3. The Discover builder's **Release Region** offers *Worldwide*, and Latest
   Movies still lists recent digital releases from any country.
4. `curl -s localhost:3232/stremio/<uuid>/manifest.json` has `"folder":`
   entries, then press ↻ on the MD addon in Relay: repeated names read
   "Popular Movies · Netflix".
5. The next morning, `~/aiometadata/flush-catalog-cache.log` shows pages
   cleared.
6. Trending Movies / Series list only English and Arabic titles (with
   `TMDB_TRENDING_ORIGINAL_LANGUAGES=en,ar` in `.env`).
7. An Arabic series whose only TMDB trailer is Arabic-tagged has one:
   `curl -s localhost:3232/stremio/<uuid>/meta/series/tmdb:293993.json` has a
   non-empty `trailers` (بنج كلي).
