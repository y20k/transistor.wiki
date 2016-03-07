### General description of the feature

The user should be able to tell Transistor to stop Playback after a set period of time.

### How is this feature supposed to work

* the user taps on the Sleep Timer icon in the list view
* Sleep timer starts immediately with a fixed duration of 15 minutes
* repeated tapping on the Sleep Timer icon increases the timer duration by 15 minutes
* a notification with a counter is shown in both the list view and the detail view.

### How should a tap on the Sleep Timer icon behave
**No station is playing, No timer is running**
* notify user that playback needs to be running for a sleep timer to be activated

**A station is playing, No sleep timer is running**
* start Sleep Timer
* notify user

**A station is playing, Sleep timer is running**
* increase duration
* notify user

### How should a tap on the Playback Button behave
**No Station is playing, Sleep Timer is not running**
* start playback

**This Station is playing, Sleep Timer is running**
* stop playback
* **stop timer**
* notify user

**This Station is playing, Sleep Timer is not running**
* stop playback

**Another Station is playing, Sleep Timer is not running / is not running**
* stop playback (other station)
* start playback (this station)

### Related discussion in issue tracker
[Issue 43: Sleep timer button in Playback screen](https://github.com/y20k/transistor/issues/43)

### Prototype Screenshots
![2016-03-07 08 07 58](https://cloud.githubusercontent.com/assets/9103935/13563781/f9a4f47a-e444-11e5-9639-eae64cf763d4.png)