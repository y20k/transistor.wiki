# Places to look for radio stations
* [Community Radio Browser (radio-browser.info)](http://www.radio-browser.info)
* [Google Search for station and pls](https://www.google.com/search?q=kcrw+radio+pls)
* [Google Search for station and m3u](https://www.google.com/search?q=sveriges+radio+m3u)

# Useful ADB commands

## Start last used station
`adb shell am start -n "org.y20k.transistor/org.y20k.transistor.MainActivity" -a "org.y20k.transistor.action.SHOW_PLAYER" --ez "LAST_STATION" true --ez "PLAYBACK_STATE" true`

## Start a station that is in the current list of stations
`adb shell am start -n "org.y20k.transistor/org.y20k.transistor.MainActivity" -a "org.y20k.transistor.action.SHOW_PLAYER" --es "STREAM_URI" "http://live.kcsb.org:80/KCSB_128" --ez "PLAYBACK_STATE" true`

# Useful Java code

## Start a station that is in the current list of stations
`public void launchKCSB(){`  
&nbsp;&nbsp;&nbsp;&nbsp;'Intent launchTransistor = getPackageManager().getLaunchIntentForPackage("org.y20k.transistor");`  
`&nbsp&nbsp&nbsp&nbsplaunchTransistor.setAction("org.y20k.transistor.action.SHOW_PLAYER");`  
`&nbsp&nbsp&nbsp&nbsplaunchTransistor.putExtra("PLAYBACK_STATE", "true");`  
`&nbsp&nbsp&nbsp&nbsplaunchTransistor.putExtra("STREAM_URI", "http://live.kcsb.org:80/KCSB_128");`  
`&nbsp&nbsp&nbsp&nbspstartActivity(launchTransistor);`  
`}` 

## Start last used station
`public void launchLast(){`  
`     Intent launchTransistor = getPackageManager().getLaunchIntentForPackage("org.y20k.transistor");`  
`     launchTransistor.setAction("org.y20k.transistor.action.SHOW_PLAYER");`  
`     launchTransistor.putExtra("LAST_STATION", "true");`  
`     launchTransistor.putExtra("STREAM_URI", "http://live.kcsb.org:80/KCSB_128");`  
`     startActivity(launchTransistor);`  
`     }` 