## Useful ADB commands

### Start last used station
`adb shell am start -n "org.y20k.transistor/org.y20k.transistor.MainActivity" -a "org.y20k.transistor.action.SHOW_PLAYER" --ez "LAST_STATION" true --ez "PLAYBACK_STATE" true`

### Start a station that is in the current list of stations
`adb shell am start -n "org.y20k.transistor/org.y20k.transistor.MainActivity" -a "org.y20k.transistor.action.SHOW_PLAYER" --es "STREAM_URI" "http://live.kcsb.org:80/KCSB_128" --ez "PLAYBACK_STATE" true`

## Some radio stations to test out
* [BBC - Radio 4](http://bbcmedia.ic.llnwd.net/stream/bbcmedia_radio4fm_mf_p)
* [KCSB](http://live.kcsb.org/KCSB_128.m3u)
* [KEXP](http://live-mp3-128.kexp.org:80/kexp128.mp3)
* [TWIT live](http://twit.am:80/listen)