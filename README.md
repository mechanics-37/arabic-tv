# arabic-tv

Auto-updated M3U playlists of free, legal Arabic TV channels (news, general, sports, kids, music, documentary).

- Main playlist (probe-verified live): `arabic.m3u` — https://raw.githubusercontent.com/mechanics-37/arabic-tv/main/arabic.m3u
- Geo-blocked / part-time channels (may not open everywhere): `arabic-geo.m3u` — https://raw.githubusercontent.com/mechanics-37/arabic-tv/main/arabic-geo.m3u

Load the main playlist URL in Kodi IPTV Simple Client. Entries marked `[Geo]` are geo-restricted by the broadcaster and can fail depending on your country; `[Not 24/7]` channels go off-air at times.

Sources (free/legal public lists): iptv-org (languages/ara, regions/arab, regions/mena, all Arab country lists and streams, full index filtered to Arab countries) and Free-TV/IPTV (Arab country sections).
Clearly pirated restreams (bare-IP hosts, vavoo, pay-TV restreams such as beIN/OSN/Shahid) and Christian channels are excluded.
Every stream is probe-tested with ffprobe on each rebuild; streams that fail and are not geo-blocked or part-time are dropped.
Rebuilt automatically every 12 hours by GitHub Actions.
