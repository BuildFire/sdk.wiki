#`buildfire.services.media.audioPlayer`

This is a service that lives on the app user level. It is meant to allow plugins to play audio on the app without interruption from user navigation. It facilitates common audio controls listed below. Also maintains a playlist for the user to access independent of a single plugin. 

## audioPlayer
Typically used on the Widget side to but can also be used on the Control if needed.

### Requirements
From the Widget
`<script src="../../../scripts/buildfire/services/media/audioPlayer.js"></script>`

From the Control
`<script src="../../../../scripts/buildfire/services/media/audioPlayer.js"></script>`

### Example
https://github.com/BuildFire/sdk/tree/master/plugins/audioPlayerExample

### Constructor
none. The audio player is a singleton

### Methods
* `play(track)`: this method is used to begin playing a track
** 'track' is an optional argument
*** if `null' or `undefined` it will try to resume the paused track if any
*** if `string` then it assumes its the url of an audio file you want to play
*** if 'number' then it tries to find that track index from the playlist
*** if 'object' then it assumes its of type `Track` see below

### Handlers

### Helper Classes
#### `Track`
```
function Track(title, url, image, album,artist) {
    this.title = title;
    this.url = url;
    this.image = image;
    this.album = album;
    this.artist=artist;
    this.startAt = 0; // where to begin playing
    this.lastPosition = 0; // last played to
}
```

#### 'AudioSettings'
```
function AudioSettings(){
    this.autoPlayNext = false; // once a track is finished playing go to the next track in the play list and play it
    this.loop = false; // once the end of the playlist has been reached start over again
    this.autoJumpToLastPosition= false; //If a track has [lastPosition] use it to start playing the audio from there
    this.shufflePlaylist =false;// shuffle the playlist
}

```