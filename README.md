# English-TV

230 popular US channels (tested working), grouped and ranked, with a TV guide (EPG).

- Playlist: https://blaezroid.github.io/English-TV/us-top-channels.m3u
- Guide: https://blaezroid.github.io/TV-Guide/guide.xml.gz (combined English + Malayalam guide, refreshed every 6 hours)

The guide is downloaded every 12 hours by a GitHub Action using [iptv-org/epg](https://github.com/iptv-org/epg),
for the channels listed in `channels.xml`. Channels marked `[US VPN]` only play from a US connection.
Streams come from [iptv-org/iptv](https://github.com/iptv-org/iptv) and can stop working at any time.

To rebuild `channels.xml` after changing the playlist:
`python3 tools/make_channels_xml.py <path-to-iptv-org-epg>/sites us-top-channels.m3u channels.xml`
