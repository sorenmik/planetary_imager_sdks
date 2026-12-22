# planetary_imager_sdks

The camera makers' SDK libraries that [Planetary Imager](https://github.com/sorenmik/planetary_imager) uses,
kept out of the program's own git history.

## What is here

**Releases**, one per maker and SDK version: `zwo-1.42`, `playerone-3.11.0`, … Each has one zip per platform
(`windows-x64`, `linux-x64`, `linux-arm64`, `linux-armv7`) with the maker's libraries, unchanged, its licence
or a notice of its written permission (`LICENSE-*`), and on Linux its udev rules.

Nothing is committed here but this note: the files live only in the releases.

## Which makers' SDKs are here

Only those whose licence allows redistribution (ZWO's MIT licence) or whose maker has given written
permission to include them (Player One Astronomy, ToupTek, MallinCam). The permissions themselves are kept
privately by the maintainer; each release says whose permission it has and from when.

## How the program uses them

The program's `src/planetary_imager/sdk/manifest.json` pins, for every included SDK, its release and each
zip's SHA-256. `scripts/fetch_sdks.py` downloads the zips and checks the hashes, for running from source
and for the build; the program's downloads then include them, with `THIRD-PARTY-NOTICES.txt`.
`scripts/update_sdks.py` (in the program's repository) makes the zips from the maker's own download and
creates the release.
