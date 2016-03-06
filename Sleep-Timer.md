### General description of the feature

The user should be able to tell Transistor to stop Playback after a set period of time.

### How is this feature supposed to work

* the user taps on the Sleep Timer icon in the detail view
* Sleep timer starts immediately with a fixed duration of 15 minutes
* repeated tapping on the Sleep Timer icon increases the timer duration by 15 minutes
* a detailed notification is shown in the detail view of the station that the Sleep timer has been set for.
* an indicator in the list view indicates that the Sleep Timer is running

### How should a tap on the Sleep Timer icon behave
**No station is playing, No timer is running**
* start playback
* start Sleep Timer
* notify user

**This station is playing, No sleep timer is running**
* start Sleep Timer
* notify user

**This station is playing, Sleep timer is running**
* increase duration
* notify user

**Another station is playing, No sleep timer is running**
* stop playback (other station)
* start playback (this station)
* start Sleep Timer
* notify user

**Another station is playing, Sleep timer is running**
* stop playback (other station)
* start playback (this station)
* stop Sleep Timer
* start Sleep Timer
* notify user


### How should a tap on the Playback Button behave
**No Station is playing, Sleep Timer is not running**
* start playback

**No Station is playing, Sleep Timer is running**
* start playback

**This Station is playing, Sleep Timer is running**
* stop playback
* **stop timer**
* **notify user**

**This Station is playing, Sleep Timer is not running**
* stop playback

**Another Station is playing, Sleep Timer is not running**
* stop playback (other station)
* start playback (this station)

**Another Station is playing, Sleep Timer is running**
* stop playback (other station)
* start playback (this station)
* **stop timer**
* **notify user**

### Related discussion in issue tracker
[Issue 43: Sleep timer button in Playback screen](https://github.com/y20k/transistor/issues/43)

### Prototype Screenshots
![2016-03-06 12 50 52](https://cloud.githubusercontent.com/assets/9103935/13554227/ae1ca040-e3a2-11e5-9104-2d131f20e8e1.png)
![2016-03-06 12 51 21](https://cloud.githubusercontent.com/assets/9103935/13554228/ae20e038-e3a2-11e5-9432-a414e5931975.png)