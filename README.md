# PMCA community sources

A source for [PMCA-RE RELOADED](https://github.com/masterflai/pmca-re-reloaded) for camera
apps whose authors agreed to be listed but don't publish a source of their own. Most authors
do; the program finds their sources through *Search*.

This repository hosts no apps. Every entry in `pmca-source.yaml` points to the **author's
official release location** (their GitHub releases or their own server): the APK you install
is the one the author published, signed by the author, and downloaded from the author.
Nothing here is modified or rebuilt.

## Apps

| App | Author | What it does | Project |
|---|---|---|---|
| JPEGCAM | James (jbuch1984) | Film looks straight out of the camera: pick a recipe, the camera saves the finished JPEG | [jpeg.cam](https://jpeg.cam) |

JPEGCAM is free to use in its Light edition;
the optional Pro license is sold by its author at [jpeg.cam](https://jpeg.cam). It is listed
with its author's permission: the APK is always downloaded from his servers, and the program
installs it only if it is signed with his certificate (`cert_sha256` in the entry), the first
install included. All credit belongs to the authors; read their pages for which cameras the
apps were made for and tested on.

Recipe Lab, listed here until December 2026, has its own source: add
`voxivoid/recipe-lab-sony-pmca`. It installs the same file from the same releases, and an
installed copy is updated as before.

## Use it

In PMCA-RE RELOADED: *Settings → App and plugin sources* → add `masterflai/pmca-community-sources`.
On the command line:

```
pmca-console sources add masterflai/pmca-community-sources
pmca-console apps
```

Many authors publish their own source. Find them with *Search* on the sources page, or
`pmca-console sources search`.

## For authors

The easiest way to reach users is your own source; you don't need this list for it.
Put a `pmca-source.yaml` ([format](https://github.com/masterflai/pmca-re-reloaded/blob/main/docs/app-sources.md))
at the root of the default branch of a public repository, your project itself or a small
separate one, and give that repository the topic `pmca-source`. Users then find it through
*Search* in the program and install straight from your releases.

This list is for apps whose authors can't or would rather not publish a source of their own.
If that's you, open an issue. If you are the author of an app listed here and would rather it
were not, or you now publish your own source, open an issue or mention @masterflai, and the
entry will be removed right away.
