# Releasing a firmware build (this fork)

This fork (`menachemshapiro/digital-sharpening-guide`) is where our own firmware changes live.

## Branches

- **`sharpguide`**: our firmware. All changes go here (pull requests into `sharpguide`).
- **`main`**: an untouched copy of the original project ([redrob2/digital-sharpening-guide](https://github.com/redrob2/digital-sharpening-guide)). Use GitHub's **Sync fork** on `main` to pick up their updates, then merge `main` into `sharpguide` when you want them.

## Making a release

1. In `src/version.h`, set the new version, e.g. `#define SG_FW_VERSION "1.2.2"`. **Every build gets a new number**, so the stick, the web page and you can always tell builds apart.
2. Merge that into `sharpguide`.
3. That's it: changing the version on `sharpguide` starts the **Release firmware** workflow, which creates the tag `v1.2.2` and the Release by itself.
   (You can also publish a Release on github.com yourself: **Releases → Draft a new release → Choose a tag** `v1.2.2` → **Create new tag**, target `sharpguide` → **Publish release**. The tag must be `v` plus exactly the version from step 1.)
4. Wait about 5 minutes. The workflow (Actions tab) then:
   - runs the unit tests and builds the StickS3, StickC Plus and StickC Plus2 firmware;
   - checks each file (merged image layout, chip, `SG-BOARD:` and `SG-FW:` tags);
   - creates the Release (if you didn't) and attaches `sharpening-guide-<board>-v<version>.bin` to it (for USB installs and recovery);
   - copies the same files into the [`ota/`](https://github.com/menachemshapiro/digital-sharpening-guide/tree/sharpguide/ota) folder on `sharpguide`.
5. On the phone: SharpGuide page → Settings → **Update firmware…** → **From GitHub** → **Refresh**. The new build is listed under *Releases from your firmware repo*.

If the tag doesn't match `src/version.h`, the workflow stops with an error and nothing is published; fix one of them, delete the Release and its tag, and release again. To rebuild an existing Release, run the workflow by hand (Actions → Release firmware → Run workflow → enter the tag; GitHub only shows that button once `sharpguide` is the default branch: Settings → General → Default branch).

## What each build reports

Over Bluetooth, the stick's INFO says e.g. `fw=1.2.2;board=S3;proto=1;slot=app1;build=1a2b3c4`:

- `fw`: the version from `src/version.h`;
- `slot`: which of the two app slots it runs from (a successful Bluetooth update always switches it);
- `build`: the git commit the release was built from (`dev` for a build made on your own computer).

## Recovery

Every Release has the full USB-installer file for each board. If a build won't start, put the last good one back over USB as described in the web page's [RECOVERY.md](https://github.com/menachemshapiro/sharpguide-web/blob/main/RECOVERY.md) (full file at address `0x0`).
