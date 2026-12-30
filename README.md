# CHIM Migration Assistant

[Download Windows ZIP](https://github.com/Tonycubed2/CHIM-Migration-Assistant/releases/download/v0.5-beta.1/CHIM-Migration-Assistant-0.5-beta.1-Windows.zip) · [Source ZIP](https://github.com/Tonycubed2/CHIM-Migration-Assistant/releases/download/v0.5-beta.1/CHIM-Migration-Assistant-0.5-beta.1-Source.zip) · [SHA-256 checksums](https://github.com/Tonycubed2/CHIM-Migration-Assistant/releases/download/v0.5-beta.1/SHA256SUMS.txt)

# CHIM Migration Assistant 0.5 Beta 1

**Windows x64 • Skyrim SE 1.6.1170 • Mod Organizer 2 • WSL 2**

Start on **Install** to go from CHIM Legacy 3.5.3 to CHIM 4.0.3-beta.1. You do not need CHIM 4 installed first. The separate Backup only tab is for people who already have a matching CHIM 4 server and want to manage the restore themselves.

## Read before using

**Experimental, unofficial and provided as is, without warranty.** The upstream CHIM team recommends a new game and does not support Legacy saves. This tool attempts to keep an existing playthrough. Incorrect actor links, lost memories or progress, broken saves, downtime, API charges and disclosure of private data are possible. You accept these risks if you proceed. A verified database restore cannot guarantee a compatible game. Do not try this on the only copy of a playthrough.

Make separate offline backups of Legacy, your MO2 setup, saves and matching SKSE co-saves before starting. Keep them outside the assistant folder. Use only trusted dumps. Database backups can contain executable database code, keys and private dialogue. Do not share your backups or the guest disk.

## Requirements

- Windows x64 with WSL 2 working, internet for first setup and at least 10 GB free. Large databases and repeated attempts require more space. Use a new private writable local folder outside MO2, Skyrim, Downloads and sync folders. The executables are unsigned. Follow your device security rules.
- A working Skyrim SE 1.6.1170 MO2 setup with the correct SKSE64, Address Library, SkyUI, and Magelight UI 1.9.2+ or PrismaUI. These are prerequisites you supply. This build uses the Classic client layout. It does not install optional mods, voice engines, model services, MiniMe or provider accounts.
- Use a single MO2 instance with sibling profiles and mods directories. Make that instance the last used one. Select an existing .ess with a same-name .skse file. Do not rename the files. Close MO2 and Skyrim before starting. Resolve conflicting CHIM files in Overwrite first.
- Use a PostgreSQL 17 Legacy custom-format dump from pg_dump -Fc, or enter the Legacy WSL distribution with the cluster and database, such as 17/dwemer dwemer. The WSL option starts the selected distro if necessary and uses a read-only pg_dump as postgres. It needs an available local Debian PostgreSQL cluster. A selected file takes priority.

## Install and migrate

1. **Manual download.** Extract the full Windows ZIP. Keep its files together permanently. Run CHIM Migration Assistant.exe. Do not install this ZIP as an MO2 mod.
2. Fill in the Install tab. Choose your source, ModOrganizer.exe, original profile folder, mods folder, save, exact character name and a private output folder. Enter the exact MO2 executable title, for example SKSE (1).
3. Enter the exact enabled Legacy mod folder names separated by semicolons. Include incompatible patches that should be disabled in the copy. Check for missing masters. The assistant creates a new CHIM 4 CMA profile, a matching new mod folder and local copies of the selected save pair. It leaves the original mod list and save files in place.
4. Confirm unchanged plugin indices only if the old and new load orders truly match. Otherwise use Edit old indices to enter the old hexadecimal Mod Index for each plugin, one per line. Examples are 01=Update.esm and FE012=LightExample.esl. Skyrim.esm at 00 is built in. Do not use row numbers or mod priority. Incorrect indices can link memories to the wrong NPC.
5. Copy Legacy API keys is optional and off by default. Nonempty key conflicts stop import. Turning this off does not redact keys in source backups, destination data, connector URLs or metadata.
6. Select **Install and migrate** and read the risk notice. The app downloads verified Debian and CHIM archives, installs server dependencies in a new CMA-Beta WSL guest and starts local services. It prepares the Classic client in the new profile and asks MO2 to launch SKSE. Check that MO2 is using the new profile. If it is not, quit without loading.
7. **Load the copied save once.** Wait for the assistant to report that the character is registered. Exit Skyrim without saving. This allows the CHIM client to supply the actual playthrough ID and plugin order. Do not load another character. Keep Skyrim closed until the assistant reports completion.
8. The assistant takes a native snapshot, converts the Legacy copy, verifies the native CHIM archive, restores into another database and activates it. Partial mappings can be activated. Review Review.txt and Unlinked-profiles.json before continuing. Start SKSE again with the new profile and load the same copied save. Check familiar NPCs, memories, model routes and voices before making a new save.

## Daily use and recovery

After a reboot choose Start server in the same assistant folder, then run SKSE in the new profile. The managed panel is http://127.0.0.1:28170/chim/ui/ . The guest reserves loopback ports 28170–28173. If voice or AI services are missing, configure the required endpoints in CHIM and review its status page. Localhost inside WSL can differ from Windows localhost.

- Use Pause wait if registration takes too long. After a timeout or interrupted run, keep the same folder and choose Resume. If needed launch the copied profile, load the correct save, exit and Resume. Do not reinstall over an incomplete setup.
- If you need to undo activation, quit Skyrim. Choose **Roll back** on Install. This switches the managed CHIM 4 server back to its pre-import database. The migrated database stays on disk. Later progress is not copied back. To play Legacy again, stop this server and return to your original server, original MO2 profile and original save pair. Rollback does not remove the guest or client files.
- Backup only creates an archive for manual restore on a separate compatible installation. Use that server's own active-playthrough .chim-backup as input and its Database screen to upload and restore the result. Rehearsal, PostgreSQL and File rollback are independent synthetic tools. Recover-Beta.cmd and Emergency-Rollback.cmd are for those test labs only.
- Never move or delete the assistant folder or unregister its WSL guest while in use. Keep BetaLab, the output folder and the registered guest private. Each attempt retains additional copies. AI help is optional. Never paste credentials, raw logs or private dialogue into AI or support posts.

## Data coverage

Supports compatible NPC fields, voice assignments, LLM, voice and image connector records, profile routes, optional API badge keys and up to 30 recent Legacy revisions per NPC. All older history stays in the full Legacy backup. Text relationships and skills remain metadata. Existing matched profiles may have values replaced. The importer handles single-owner diaries, fully identified shared summaries and dialogue with identified speakers and listeners. Dynamic or ambiguous actors, unsupported records and incomplete mappings may remain unlinked, be skipped or block conversion. Use one character's Legacy data. The assistant cannot separate mixed playthroughs, clean save scripts or port third-party patches.

## Test scope and credits

Tested with disposable WSL servers, synthetic database records, simulated CHIM client events and a mock MO2 file layout. Real Skyrim gameplay, MO2 execution and Windows localhost forwarding were not validated end to end. The application is unofficial and independent of Dwemer Dynamics. CHIM is fetched separately from https://github.com/Dwemer-Dynamics/CHIM . Legacy server sources come from https://github.com/Dwemer-Dynamics/HerikaServer . OpenAI Codex generated the assistant code, UI, tests and release documentation with the project owner's direction. See beta-run.json for the test results. Some reports for unchanged components are from previous builds.

