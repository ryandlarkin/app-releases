# ClassEngage release channel

This directory is the public GitHub Pages distribution channel for ClassEngage. The release feed is `https://ryandlarkin.github.io/app-releases/classengage/latest.json`.

## Publishing policy

For each completed ClassEngage release, publish the tested, versioned dedicated Upgrade ZIP and its matching `latest.json` together in one non-forced commit to the current `main` branch. Verify the SHA-256, byte count, package version, schema, archive manifest and package URL before publication; verify the committed files and Pages deployment afterwards. Keep previous versioned packages available for recovery, and never publish private configuration, credentials, data or backups. Do not modify the Trail or Gather release directories. The project owner's standing request is to publish future ClassEngage updates as part of the release process, without a separate publishing request. Installation remains a separate, administrator-approved action inside ClassEngage to protect active classrooms.
