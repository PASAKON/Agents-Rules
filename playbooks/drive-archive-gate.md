<!-- Filed 2026-09-05 from ~/.claude/tools/drive-archive-gate.md per IRON-RULES §48 (CEO order). The copy next to the tool mirrors this page; edit here first. -->

# Drive archive gate (CEO 2026-09-05)

Rule for any agent asked to move data from the Mac to Google Drive. Nothing in
this file runs on its own: the daily disk watch only *reports* candidates, and
an agent moves them only after the CEO says go on a specific alert.

> **Amended 2026-10-01 (IRON §61, [ADR 0033](../decisions/0033-disk-lifecycle-owner-class-clock-ledger.md)).**
> These rows now run on a schedule, with no go per alert:
> - transcripts: daily, on every machine, after 7 days;
> - closed `Work/` folders: the janitor, at 72 h;
> - worktree bundles of ended tasks: the janitor, at 24 h;
> - session scratch with no Drive copy: archived first, 7 days after the session closed;
> - winbox hit frames beyond the 30-day local window: the steward's loop.
>
> The copy, verify, delete order below still binds every one of them. A new destination still needs a row the CEO
> approved first. On the Mac, a file whose Drive md5 has been read back is deleted, not moved to the Trash (decision 9).

## What may move (and where)

| Source on the Mac | Destination in Google Drive (`ไดรฟ์ของฉัน/`) | Note |
|---|---|---|
| `~/Backups/**` | `Archive/Backups/<same relative path>` | VPS backups; keep folder names and dates |
| `~/Projects/Agents/output/**` | `Archive/Agents-output/<same relative path>` | generated deliverables (b-roll, prompts) |
| Claude transcripts (every machine: `$CLAUDE_CONFIG_DIR/projects/<slug>/<uuid>.jsonl`) | `BACKUP/MoonieX HQ/Claude-Transcripts/<machine>/<project-slug>/<YYYY-MM-DD>.tar.gz` + `.manifest.json` (one tar per slug per day; the sessions inside as `<uuid>.jsonl` + their sub-agent dirs) | CEO 2026-09-24: keep ALL, forever; off the box after 7 days; never by hand — Mac: `claude-home/tools/prune_transcripts.py --archive`; Contabo/winbox: `tools/drive_leg.py transcripts` through winbox's rclone (`scripts/rclone_via_winbox.sh`); restore one session `tools/drive_leg.py restore-transcript <uuid>` (Mac: `prune_transcripts.py --restore <uuid>`). Per-day packing because Contabo alone holds ~5,900 session files, most a few KB. First real run 2026-09-24 18:2x UTC from Contabo (md5 read back by id, local copies deleted after verify, one ledger line per day tar). The old `BACKUP/Claude-Transcripts/` folder (112 Mac tar.gz, 1.27 GiB) was MOVED whole on the CEO's yes 2026-09-24 into `MoonieX HQ/Claude-Transcripts/mac/` by one server-side DirMove (folder id 1FqUUq9CdwL7AvMnPzlui3kgUtKTMU4ZP unchanged) (ADR 0031) |
| **Machine Contract family** — anything a machine keeps that is not in git: `$CLAUDE_CONFIG_DIR/uploads`, closed `Work/<task-id>/` output, Docker volumes `n8n_data` / `org-pgdata`, each machine's blueprint capture | `BACKUP/MoonieX HQ/{Claude-Uploads/<machine>/<date>.tar, Work-Archive/Agents-Work-<task>-<date>.tar, Docker-Volumes/<machine>/<volume>/<date>.tar|.sql.gz, Machine-Blueprints/<machine>/<date>/, State-DB/<machine>/tasks-<date>.sqlite.gz}` | CEO-approved 2026-09-24 ("ใส่ไว้ใน BACKUP/MoonieX HQ/{สิ่งที่จะเก็บ} ได้เลย เพิ่มนิยามให้ด้วย"); definitions in `gdrive-filing` § tree; which path goes where = Agents-Core `config/machine-contract.yaml` (ADR 0031, IRON §58). Tar/.gz + manifest, md5 read back from Drive BEFORE any local delete, one line in `~/.claude/logs/drive-archive.log`. Secrets NEVER here — another machine's HQ `Archive/` at 0600. **First objects 2026-09-24 (Contabo, `tools/drive_leg.py`):** `Machine-Blueprints/contabo/2026-09-24/contabo-blueprint-2026-09-24.tar` id `1ahZQMvGnKzh1xtyOTT4bp-d5wwVrWpi-` (25 files, md5 `45ca1274…`) · `Machine-Blueprints/winbox/2026-09-24/winbox-blueprint-2026-09-24.tar` `1H6fj6l77C7bJC3mkTV4HlpVU1L70CqUp` (67 files, md5 `591593f3…`) · `Claude-Uploads/contabo/2026-09-24.tar` `1C6q1Lz9l3XvDRvwLrEWXInBQgcKxwzs-` (14 files, 11.5 MB, md5 `c83e41c8…`) · `Docker-Volumes/contabo/n8n_data/2026-09-24.tar` `1vvQ9NAJ81giQJwxBNQ_AhF8ElG1EjsGl` (1,548,592,128 B, md5 `5ab511a9…`, the first backup of n8n's data ever; the n8n `config` file with the encryptionKey is EXCLUDED — it is a secret and lives in the secrets bundle) · `org-pgdata` as `pg_dumpall -U org` `.sql.gz` (role `org`, not `postgres`). Sources stay on the box for these four kinds (git / live volume / uploads); only transcripts are deleted after verify. **State-DB** (CEO "อนุมัติ" 2026-09-24, id `15xudjmiHK6MfSCxM48cqwjPOKOWgoNzO`): `state/tasks.db` via sqlite's online backup → `contabo/tasks-<date>.sqlite.gz` weekly (`tools/drive_leg.py state-db`) |
| `winbox: Documents/CookieRunScript/play_rec/<take>/` (CEO's recorded Cookie Run takes) | `BACKUP/CookieRun Backup/play_rec/<take>.tar` + `<take>.manifest.json` | CEO-approved 2026-09-06; one tar per take (never loose frames), sha256 manifest, uploaded from the box with rclone (`gdrive:` remote, scope drive.file), verified with `rclone check`; steward brief `cookierun-bot/docs/DATA-STEWARD.md` |
| `winbox: Documents/CookieRunScript/play_rec/bot_session-*/`, `playset/*` (bot recordings, training sets) | `BACKUP/CookieRun Backup/bot_sessions/`, `.../playsets/` | same rules; proposed 2026-09-06, file only after the CEO OKs each batch |
| `~/Projects/Agents/worktrees/<wt>/` — the unmerged commits + dirty/untracked files of task worktrees being removed to reclaim disk | `BACKUP/Agents-worktrees-<YYYY-MM-DD>.tar` + `.manifest.json` at the BACKUP root (a `BACKUP/Agents Backup/` sub-folder is PROPOSED, not yet approved — move the tar there server-side once the CEO names it) | CEO-approved in chat 2026-09-10 ("สำรองถ้าไม่มั่นใจ ใน Skill google drive filling"). Staged with `~/Backups/agents-worktrees-<date>/wt_backup.py`: per worktree a git bundle of `base..branch`, `dirty.patch`, `untracked.tar`, `TASK.md`, `manifest.json`; one outer tar + sha256/md5 manifest; uploaded from the Mac through the Drive REST resumable upload (`scripts/gdrive-bridge/ilag_sync.py` `upload()`), `md5Checksum` checked against Drive BEFORE any worktree was removed; dirty files were additionally `git stash`ed into the owning repo (`git stash list \| grep 'CTO disk reclaim'`). Branches are never deleted. First item 2026-09-10: 38 worktrees, 48.8 MB, ~13.5 GB reclaimed. |
| `~/MoonieXHQ/Work/<task-id>/` — the unfiled `in/` (no SOURCES line) and `out/` files of a task being closed (IRON §55, Work/RULES.md rule 6) | `BACKUP/Agents-Work-<task-id>-<YYYYMMDD>.tar` + `.manifest.json` at the BACKUP root (same precedent as `Agents-worktrees-*`) | CEO-approved in chat 2026-09-23 ("ส่งไฟล์ขึ้น Drive ครั้งแรก (workdir.py close --archive) … จัดการได้เลย"). Tool: `python tools/workdir.py close <task> --archive` → `tools/work_archive.py`: one tar + manifest (sha256/md5, source paths, restore line), Drive REST resumable upload in 8 MiB chunks from the Mac (never the Drive-for-Desktop mount — it keeps local copies), `md5Checksum` read back by file id and compared BEFORE the local files are deleted; one line in `~/.claude/logs/drive-archive.log` + `Work/_ledger.jsonl`. |
| `contabo: /root/mooniex-agents-pre*-20260807-*.tgz` — two self-backups of `/opt/mooniex-agents` taken 2026-08-07 before its git swap/sync (code + `.venv` + `mcp/`; not provably all on GitHub) | `BACKUP/Contabo-mooniex-agents-pre-20260807.tar` + `.manifest.json` at the BACKUP root (same precedent as `Agents-worktrees-*`) | CEO-approved in chat 2026-09-23 ("ลบได้ถ้า… ถ้าไม่ชัวร์ สำรองก่อน", answering the request that named both files). scp'd to the Mac, md5 checked against the box, one outer tar + MANIFEST.json (sha256/md5 per item, restore line), Drive REST resumable upload via `tools/work_archive.py`'s uploader, `md5Checksum` read back by file id BEFORE the box copies were deleted; one line in `~/.claude/logs/drive-archive.log`. |
| `winbox:` everything that is not Cookie Run, before the 2026-09-24 Windows reinstall — code not on GitHub, Downloads leftovers, `C:\mooniex` data folders, Desktop/Pictures | `BACKUP/Winbox Reinstall 2026-09-24/<group>.tar` + `.manifest.json` | CEO-approved in chat 2026-09-24 ("อณุมัติ", answering a request that named this folder). Streamed from winbox (`tar` → `rclone rcat`, no local temp), with md5 hashed on the way and compared with Drive's `md5Checksum` before anything is deleted. Files already on Drive (md5 match against the YT: ILAG index) were deleted without re-upload; one line each in `~/.claude/logs/drive-archive.log`. Cookie Run data goes to `BACKUP/CookieRun Backup/{play_rec,bot_sessions,jumpsweeps,modelplay,playsets,box-extras}/` (same approval, Cookie Run CTO). |
| `mac:` `~/.claude` (Claude Code sessions) and `~/MoonieXHQ` code-not-on-a-remote + gitignored data, before the 2026-09-24 Mac wipe | `BACKUP/Mac-Reinstall-2026-09-24-{claude-home,MoonieXHQ-code,MoonieXHQ-data}.tar` + `.manifest.json` at the BACKUP root (Agents-worktrees / Contabo precedent) | CEO in chat 2026-09-24 ("session ของ Claude และ MoonXHQ … ของ MAC สำรองให้เลย"). `scripts/stream_backup_to_drive.py` (freeze → tar → upload → size+md5 read back by id → manifest); route = winbox's rclone over ssh, or `tools/work_archive.py` REST when winbox is down. Thin git bundles (prerequisites on remotes), stash + dirty patches, SQLite via `.backup`. **Secrets never go to Drive**: `.env*`, certs, `~/.ssh`, `~/.config/mooniex`, `~/.claude.json`, launchd plists, shell history → `contabo:/opt/MoonieXHQ/Archive/mac-secrets-<date>/` (root 0600, sha256 both ends). Nothing deleted locally. |
| `mac:` `~/Library/Application Support/CloudDocs/session/i` — the orphaned iCloud Drive store (not in client.db, invisible in Finder), before the Mac wipe | `BACKUP/Mac-Reinstall-2026-09-25-iCloudLeftovers-p01…p08.tar` + `.manifest.json`, and `…-p09-f786.mov` (one 7.0 GB file uploaded raw) at the BACKUP root | CEO in chat 2026-09-25 ("สำรองด้วย ระหว่างสำรองลบ ข้อมูลที่ยืนยันได้ว่าสำรองแล้ว ออกให้เลยเป็นระยะ ๆ"). Only files whose md5 was not already on Drive were uploaded; size+md5 read back by id per part. Media proven by md5 moved to `~/.Trash` (the CEO emptied it); **documents backed up but never removed** — the CEO reviews them himself. Ids in `~/.claude/logs/drive-archive.log`. |
| `~/Projects/PARKED-*/` gitignored data only (the tracked code lives on GitHub `PASAKON/PARKED-*`, archived) | `BACKUP/PARKED-<repo>-ignored.tar.gz` + `.manifest.json` at the BACKUP root | same approval 2026-09-10. tar.gz of the ignored dirs only (moonx: `backtest/data`, `backtest/out_*`; video-engine: `output/`), md5 verified on Drive, then the local clone deleted. Restore: `git clone <origin>` + `tar xzf` (the manifest carries both). Copies also under `~/Backups/parked-repos-<date>/`. |
| `~/Projects/cookierun-bot/vision/from_pod/` — trained models that exist ONLY on the Mac (the rest of that directory is byte-identical to winbox and needs no backup) | `BACKUP/CookieRun Backup/from_pod-mac-only-<YYYY-MM-DD>.tar` + `.manifest.json` | CEO-approved in chat 2026-09-13 ("ถ้า เทรนแล้ว และ สำรองข้อมูลแล้ว ลบได้เลย ถ้ายังไม่สำรอง เอาไว้ใน Google drive"). Filed at the `CookieRun Backup` root, not a new sub-folder — a `models/` sub-folder is PROPOSED, not approved. **Decide what to back up by md5, not by name:** the first pass compared every file against winbox's own `from_pod` and found 29 identical, 2 identical under a different name, and 27 genuinely Mac-only (463.6 MB) — backing up all 58 would have uploaded 763 MB to save 464 MB of real content. The Mac cannot upload this itself: the rclone token lives only on winbox (`%APPDATA%\rclone\rclone.conf`) and `gdrive-filing` forbids copying it, so the tar is scp'd to the box and `rclone copy`'d from there, then `rclone check --one-way` before the Mac copy is deleted. |
| `~/Desktop/BL-voice-tests/**` — 60 TTS takes of one BL50 excerpt (30 Gemini 3.1 Thai voices + audition reel + Chirp 3 HD / Gemini 2.5 Pro / MiniMax comparisons + docs), 85.3 MB | `ALL DRAFT/ASSETS/Audio/Voice Library/` (flat, no sub-folders) | CEO named the path himself 2026-09-18 ("ALL DRAFT/ASSETS/Audio/Voice Library/ Drop file here") after being asked, because no audio folder existed anywhere under ASSETS. Loose files on purpose, same reason as the B-roll rows: the point is to open one file and listen. Uploaded with `ilag_sync.upload()`, **60/60 verified** by `md5Checksum` + size + parent, every one logged in `~/.claude/logs/drive-archive.log`. Local copies stay on the Desktop — they are small and they are the evidence behind the engine choice. |
| `Agents/prototypes/bl-model-bakeoff/out/BL-*-Wan*.mp4` — 5 Wan 3.0 clips from the 2026-09-18 Kling-vs-Wan bake-off (1080x1920, 5.00 s, ~52 MB total) | `ALL DRAFT/ASSETS/AI Assets/BLACK LIQUIDITY (9:16)/(purpose) (D-M-YYYY) (Wan 3.0).mp4` | CEO-approved in chat 2026-09-18 ("เก็บ B-roll Wan 3.0 ไว้ใช้ต่อได้เลย เอาเก็บไว้ใน Google Drive"). Same loose-file EXCEPTION and the same reason as the Seedance row below: a worker fetches one clip at a time by Drive id out of `bl-broll-catalog/CATALOG.md`. Uploaded with `ilag_sync.upload()`, each verified by `md5Checksum` + size + parent (5/5), logged in `~/.claude/logs/drive-archive.log`, and registered as catalogue rows 85-89 with a 4-frame `sheets/<drive_id>.jpg` each. **Three carry baked-in ENGLISH text** ('RETURN 35% / MONTH', 'NOTICE OF SEIZURE', 'TRANSFER FAILED') — their `caution` column says to use them only for that claim and to keep the frame tight, because the secondary labels are gibberish. Local copies stay: they are 52 MB and also the bake-off evidence. |
| `~/Desktop/archive/*.mp4` — 65 Seedance 2.0 B-roll clips (Higgsfield Unlimited, 3–7 Aug 2026, 1080x1920 8.08 s, 1.59 GB) | `ALL DRAFT/ASSETS/AI Assets/BLACK LIQUIDITY (9:16)/(purpose) (D-M-YYYY) (Seedance 2.0).mp4` | CEO-approved in chat 2026-09-18 ("ใช้ตามนี้ อัปขึ้น Drive ได้เลย" + "หลังจาก Up ลง Gdrive แล้วฝากลบในเครื่องด้วย เช็คให้ชัวร์ก่อนลบ"). **EXCEPTION to "one tar per item", deliberate:** loose files, because a video worker fetches clips one at a time by Drive id from the catalogue (`Agents/prototypes/bl-broll-catalog/CATALOG.md`, drive ids in `drive-manifest.json`). Uploaded from the Mac via `ilag_sync.upload()` (Drive REST resumable), `md5Checksum` + size + parent verified per file (`upload_broll.py`), then the local copy removed one file at a time only after a FRESH Drive md5 re-check (`delete_verified.py`, refuses unless all 65 verified). Every file logged in `~/.claude/logs/drive-archive.log`. |
| Night run 2026-10-01 — BL B-roll from the Mac CTO session scratchpad (`bl/hf_out/*.mp4` Higgsfield Seedance 2.5 1080x1920 5 s, `champa_out/*.mp4` champa.io Seedance 2.0 Unlimited 720x1280 15 s) | `ALL DRAFT/ASSETS/AI Assets/BLACK LIQUIDITY (9:16)/(purpose) (D-M-YYYY) (Seedance 2.5|2.0).mp4` | CEO in chat 2026-10-01 ("เอา B-Roll ที่จำเป็นและไม่ซ้ำของเดิมของ ช่อง Blackliquidity และตั้งชื่อ + เก็บไว้ใน Google Drive blackliquidity ได้เลย ตามกฎ"). Same loose-file EXCEPTION as the Seedance row above. Uploaded by folder id with `ilag_sync.upload()`, `md5Checksum` + size + parent read back per file, a mismatch renamed `BROKEN-` (rule 10), one line each in `~/.claude/logs/drive-archive.log`, ids in the run's `drive-manifest.json`. champa clips carry champa's top-left watermark until the CEO picks a removal method; a cleaned file goes up as `_v2` (rule 11). Local copies are kept. |
| Byte ledgers of every machine: the `lib/byte_ledger.py` output (ADR 0033 §7), plus until it ships `~/.claude/logs/drive-archive.log`, `Work/_ledger.jsonl`, `state/storage/reclaim.jsonl` and winbox `ledger/*.jsonl` | `BACKUP/MoonieX HQ/Ledgers/<machine>/<YYYY-WW>.jsonl.gz` | CEO-approved in chat 2026-10-01 ("ข้อ 2 อณุมัติ", answering the request that named this folder). IRON §61 rule 12. Weekly, by the `drive_leg` verb `ledgers`: one gzip per machine per ISO week, with the md5 read back by file id. The local ledger stays, because it is the live, IRREPLACEABLE source. Defined in the filing skill's tree the same turn the folder is created. |

Anything not in this table needs a new row approved by the CEO first. The
Drive folder is `/Users/gob/Library/CloudStorage/GoogleDrive-pass.gob1@gmail.com/ไดรฟ์ของฉัน`
(stream mode, 2 TB plan, ~1.8 TB free on 2026-09-05). The plan is now about 20 TB (CEO 2026-10-01: "มีราวๆ 20TB").

## Never touch

- `~/.claude/projects/*/memory/` (auto-memory), any live session's files
  (`~/.claude/sessions/*.json` lists them)
- `~/Library/Application Support/CloudDocs/session/i` — the iCloud store for
  the CEO's Desktop, not a cache (29 GB of .mov/.MP4 on 2026-09-10 — leave it)
- `~/Pictures/Photos Library.photoslibrary` — only the Photos app or Drive's
  own Photos backup may read it
- `~/Desktop`, `~/Downloads`, `~/Movies` — CEO is consolidating phone data
  there (2026-09); parked until he says otherwise
- any `.git` directory, any `.venv` / `node_modules`
- Dropbox, iCloud Drive, or any other cloud folder as a destination

## How to move (copy, verify, then delete — in that order)

1. Confirm the go covers exactly this source path and this alert date.
2. `rsync -a --info=progress2 "<source>/" "<drive-dest>/"` — copy, never `mv`.
   Without the stream-mode folder (or for anything bigger than a few files) use
   the Drive REST resumable upload from `scripts/gdrive-bridge/ilag_sync.py`
   (`upload(path, name, parent_id)`), then read back `size,md5Checksum` and
   compare with a local md5 — that is the verification (used 2026-09-10).
3. Wait until Drive has uploaded: the Drive menu-bar icon shows no pending
   items and every file in the destination opens. Do not proceed while
   "uploading" is still showing.
4. Verify: `cd <source> && find . -type f -exec shasum -a 256 {} + | sort -k2 > /tmp/src.sha`
   and the same in the destination; `diff` must be empty. Size alone is not
   verification.
5. Only now delete the source, and Empty Trash so the space actually returns.
   Since 2026-10-01 (ADR 0033, decision 9), a file whose Drive md5 has been read back is deleted outright, not moved to
   the Trash. Moving to the Trash frees nothing on APFS, and emptying it stays the CEO's decision.
6. Append one line per source to `~/.claude/logs/drive-archive.log`:
   date, source, destination, file count, bytes, sha-list checksum.
7. Tell the CEO over SomPong what moved, how much came back, and the
   destination path (`lib.telegram_out.send_to_ceo` from the Agents repo).

### When the data is on winbox, or the Mac lacks the credential

The rclone token is deliberately confined to winbox, so a Mac-side item that
needs Drive goes: **scp the tar to the box → `rclone copy` from the box →
`rclone check --one-way` → delete the Mac copy.** Two traps measured 2026-09-13
on that hop:

- **macOS `tar` writes AppleDouble `._*` companions.** A 15,825-file transfer
  arrived as 26,306 files; the 10,481 extras were pure metadata (1.7 MB) and made
  a manifest comparison fail for no real reason. Use `COPYFILE_DISABLE=1 tar …`,
  or strip `._*` and `.DS_Store` on the far side before verifying.
- **Verify with a manifest hash, not a byte count.** Walk both trees, md5 every
  file, sort `relpath\tmd5\tsize` and hash the joined list. One number on each
  side either matches or does not — and it names the difference when it does not.

## Restore

Copy the folder back from the same Drive path to the original Mac path.
Transcripts: `python3 ~/.claude/tools/prune_transcripts.py --restore <uuid>`.
Worktrees / PARKED repos: follow the `restore` line inside the tar's manifest.

## Alerting

`~/.claude/tools/prune_transcripts.py --notify` runs daily 09:00 via launchd
(`com.gob.claude-prune-transcripts`). It messages the CEO (SomPong) when free
space < 20 GB, transcripts ready to archive ≥ 2 GB, gate candidates ≥ 2 GB,
or every Monday. Thresholds live in `~/.claude/prune-transcripts.json`.
This job is replaced by `tools/disk_janitor.py --notify` once that tool ships (ADR 0033). Its bands will then be the Mac's
row in `gauge_by_machine`. Until then this job stays.

| winbox hit frames beyond 500 MB/day (`Documents/CookieRunScript/modelplay/session-*/run-*/hit_NN/`, tier A) | `BACKUP/CookieRun Backup/hits/hits-<YYYY-MM-DD>.tar` + `.manifest.json` (id `1e-TGFYiEecMKIu34dOhJeZMw1PREd2__`) | CEO 2026-09-24 (Machine Contract ruling: 500 MB/day stays on the box, the rest to Drive; folder "อนุมัติ" the same day). `tools/hits_plan.py --plan` picks an evenly spaced KEPT subset per past day; `archive_runner.py` queue item 5 tars the overflow (gate file `archive/hits_archive_enabled`); `archive_reclaim.py --apply` deletes only members of an ok, md5-verified manifest of kind `hits`; `rounds.jsonl` never leaves the box |
| Mac HQ `Assets/MoonieX/Bedrock/sky/**`: Lumina Skies test captures (`caps/`), game clips (`ship-*/skyclips*`, `clouds-*`), review and demo renders | `BACKUP/MoonieX HQ/Assets-Archive/Bedrock-sky/<name>.tar` + `.manifest.json` (id `1L4BTJ57HHtZBxsOus6PyxEAw89BHAU8-`) | CEO 2026-10-12: "ลบใน lane sky ได้: … สำรองขึ้น Drive ตรวจ md5 แล้วลบ caps/คลิป/basics/demo 17.8 GB", and "สร้างเลย" for the folder path. `scripts/stream_backup_to_drive.py --rclone scripts/drive_rest_rclone_shim.py --delete-after-verify`; the shipped mcaddon and the calendar sheet stay on disk. |
| Skill reference images that stay out of git (Agents-Core `.claude/skills/<skill>/{assets,reference,references}/`, Mac or Contabo) | `BACKUP/MoonieX HQ/skill-reference-images/<skill>/<same relative path>` | CEO 2026-12-23, card Q-20261222-2118-53c8. Copy only: local files stay, the skills read them. md5 checked by id on every upload. |
