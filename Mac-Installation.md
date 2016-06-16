
# Mac Installation

So Spotify doesn't really give you anyway to know what song you're currently playing... 

In fact you can see [in this issue](https://github.com/spotify/web-api/issues/12) that tons of people want this feature but they're being incredibly slow to create it.

**But there is a solution** ... it's just not very pretty. Spotify changes the title of the Spotify Window to the current playing song. So we're going to grab that.

**I don't own a Mac** so I haven't built this functionality *for Mac*, but it should just be a simple bash script. Then someone needs to add it to [current_song.js](https://github.com/JBarna/SpotifySaveHotkey/blob/master/lib/current_song.js), and the entire thing should work fine on a Mac!

## Download
To get started [download the release zip](https://github.com/JBarna/SpotifySaveHotkey/archive/v1.0.zip) and in the main directory, type `node index`. 

## Dependencies
You need
* Node.js
* Java

For this application to work.

If anyone is interested in doing this just let me know and I can help as well.

Best,
JBarna

