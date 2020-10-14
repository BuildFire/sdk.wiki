# Notes
The NotesAPI allows users to create and manage notes for app content. Saved notes appear under the "notes" section of the side munu. 

# Usage
The BuildFire SDK provides the ability to add, delete, and fetch notes.
 * `buildfire.notes.openDialog`
 * `buildfire.notes.onSeekTo`


## Adding Notes
`buildfire.notes.openDialog(options, callback)`
### Options
 * `itemId {String|Number}`: unique identifier
 * `title {String}`: title of the item the note will belong to, will be displayed on the notes page
 * `imageUrl {String}`: icon for the item the note will belong to, will be displayed on the notes page
 * `timeIndex {Number}`: optional, if adding notes to a video this allows the video to skip to the time when the user added the note.

```javascript
const options = {
 itemId: '1b64df4b-fed5-4af8-a7b2-84c57adf3a36',
 title: 'example note',
 imageUrl: 'https://example.com/image.jpg',
 timeIndex: 20
};

buildfire.notes.openDialog(options, callback)
```
### Handling note opens
The app will navigate to the plugin to which the note belongs, and will pass note data through deeplinking.

This can be useful in cases where the plugin has internal navigation, which must be triggered when the note is opened. The following example shows how a plugin may use the payload to navigate to a specific YouTube video.

```javascript
buildfire.deeplink.getData(data => {
 if (data && data.link) {
  // use link to navigate to item
 }
});
```

### Consuming the timeIndex
If you have a video associated with an item, pass it's current time to `openDialog`. When the item is opened through the note, BuildFire will trigger an event used to seek to the specified time. 

> An example of using `onSeekTo` with the YouTube API
```javascript
buildfire.notes.onSeekTo(function(data) {
	window.player.seekTo(data.time);
});
```


## Editing and Deleting notes
The user manages their notes for an item through the notes dialog. Here, they can add, edit or remove notes. Simply pass the same data each time and the user will have access to that item's notes.
