# Security policy

DynaWall is a local wallpaper: the page loads no remote script, no feed and no
forecast, and every app it launches is a link handed to the OS browser. The one
outbound request a browser host can make is a site's favicon when an app outside
the bundled catalogue is added.

## Reporting a vulnerability

Please report suspected vulnerabilities privately through GitHub's
[private vulnerability reporting](../../security/advisories/new) for this
repository — do not open a public issue for anything exploitable.

Include:

- the version or commit you are running, and the host (macOS app, Windows app,
  Lively Wallpaper or Wallpaper Engine);
- the smallest reproduction you can manage (settings, an imported photo or font,
  a crafted app entry, …);
- what you expected instead.

You can expect an acknowledgement within a few days. This is a small,
single-maintainer project, so fixes ship as a normal commit on `main` and in the
next `nightly` build (or a `v*` release, if one is warranted).
