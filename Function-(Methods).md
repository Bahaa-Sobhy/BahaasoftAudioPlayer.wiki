
<br>
<br>


> ### **Note:**<br>
>- ### Any function listed below, can be used **ONLY after initializing the plugin**.<br><br>
>
<br>
<br>

Currently **Bahaasoft Audio Player** plugin has the following functions/methods:

- **``SetCurrent(mode, link, title, cover);``**
	- This function changes the settings of the player, and plays the new track/live audio stream with new title and cover.
		- **`mode`** is the mode of the player, can be set to either `'live'` or `'files'`.
		- **`link`** represents a link to the live audio stream [when `mode` is set to `'live'`] or a link to a track file [when `mode` is set to `'files'`].
		- **`title`** represents the title string of the `link`.
		- **`cover`** represents a link to the cover image to be displayed.

	- This function should be used at any time you want to change the current playing live audio stream or audio track to new one.<br>
	
	An example:

	```
	<body>
		<h3>Bahaasoft Audio Player Plugin page title</h3>

		<div class="Bahaasoft-AudioPlayer"></div>
		<button class="btn">Change Source</button>

		<script src="/dist/Bahaasoft-AudioPlayer/BahaasoftAudioPlayer.min.js"></script>

		<script>
			let bahaasoftAudioPlayer;

			document.addEventListener('DOMContentLoaded', (e)=>{

				bahaasoftAudioPlayer = new BahaasoftAudioPlayer({
					mode:'live',
					title:'Bahaasoft Modern Radio',
					liveSource:`http://node-35.zeno.fm/ffashdk4czzuv`,
					liveCover:'/images/Radios_Modern.png',
				});

				document.querySelector('.btn').addEventListener('click', (e)=>{

					bahaasoftAudioPlayer.SetCurrent(
						'files',
						'My Favorite Song!',
						`fav_song.mp3`,
						'/images/newLogo.png'
					);

				});
			});
		</script>
	</body>
	```
	<br>


- **``GetSettings('settingKey');``**
	- This function returns the value of a specific setting of **Bahaasoft Audio Player**, you can use it to make your logics upon these values;
	- **`settingKey`** must be one of the settings listed in the above settings table.
	<br>
	<br>

	Example:

	```
	<body>
		<h3>Bahaasoft Audio Player Plugin page title</h3>

		<div class="Bahaasoft-AudioPlayer"></div>
		<button class="btn">Get Stream Title</button>

		<script src="/dist/Bahaasoft-AudioPlayer/BahaasoftAudioPlayer.min.js"></script>

		<script>
			let bahaasoftAudioPlayer;

			document.addEventListener('DOMContentLoaded', (e)=>{

				bahaasoftAudioPlayer = new BahaasoftAudioPlayer({
					mode:'live',
					title:'Bahaasoft Modern Radio',
					liveSource:`http://node-35.zeno.fm/ffashdk4czzuv`,
					liveCover:'/images/Radios_Modern.png',
				});

				document.querySelector('.btn').addEventListener('click', (e)=>{

					let streamTitle = bahaasoftAudioPlayer.GetSettings('title');
					console.log(streamTitle);
					// outputs: Bahaasoft Modern Radio
				});
			});
		</script>
	</body>
	```
	<br>

- **``NextTrack();``**
	- This function Forces **Bahaasoft Audio Player** to play the next audio track set in the option `tracksFiles` array.
	<br>

- **``PreviousTrack();``**
	- This function Forces **Bahaasoft Audio Player** to play the previous audio track set in the option `tracksFiles` array.
	<br>
- **``Pause();``**
	- This function pauses the current audio track, this is more functional when the `mode` option is set to `'files'`.
	<br>
- **``Play();``**
	- This function plays the current live audio stream or audio track.
- **``Stop();``**
	- This function stops the current live audio stream or audio track.
<br>
<br>

- **``GetShuffle()``**
	- Returns `Boolean` value - the current `shuffleTracks` status. `true` means `shuffleTracks` is enabled, otherwise it's disabled.
- **``SetShuffle(Boolean)``**
	- Enables/Disables `shuffleTracks` setting.
	- The argument here must be `Boolean` value, where `true` will enables `shuffleTracks` option and `false` disables it.
- **``ToggleShuffle()``**
	- Switches between enabling/disabling the `shuffleTracks` setting.
<br>
<br>

- **``GetLoop()``**
	- Returns `Boolean` value - the current `loopTracks`status. `true` means `loopTracks` is enabled, otherwise it's disabled.
- **``SetLoop(Boolean)``**
	- Enables/Disables `loopTracks` setting.
	- The argument here must be `Boolean` value, where `true` will enables `loopTracks` option and `false` disables it.
- **``ToggleLoop()``**
	- Switches between enabling/disabling the `loopTracks` setting.v
<br>
<br>

- **`Mute()`**
	- Mutes the sound totally;

- **`Unmute()`**
	- Unmute the sound.

- **`ToggleMute()`**
	- Switches between mute/unmute the sound.


	<br>
	<br>
	
	Example:

	```
	<body>
		<h3>Bahaasoft Audio Player Plugin page title</h3>

		<div class="Bahaasoft-AudioPlayer"></div>

		<button class="prevTrack">Prev</button>
		<button class="stopTrack">Stop</button>
		<button class="pauseTrack">Pause</button>
		<button class="playTrack">Play</button>
		<button class="nextTrack">Next</button>

		<script src="/dist/Bahaasoft-AudioPlayer/BahaasoftAudioPlayer.min.js"></script>

		<script>
			let bahaasoftAudioPlayer;

			document.addEventListener('DOMContentLoaded', (e)=>{

				bahaasoftAudioPlayer = new BahaasoftAudioPlayer({
					mode:'files',
					trackBase:'hosted_files',
					tracksFiles: ['track_01.mp3', 'track_02.mp3', 'track_03.ogg', 'track_04.wav'],
					tracksTitles: ['Track One Title', 'Track Two Title', 'Track Three Title', 'Track Four Title'],
					tracksCovers: ['TrackOneCover.png', 'TrackTwoCover.png', 'TrackThreeCover.jpg', 'TrackFourCover.gif']
				});

				document.querySelector('.prevTrack').addEventListener('click', (e)=>{
					bahaasoftAudioPlayer.PreviousTrack();
				});
				document.querySelector('.nextTrack').addEventListener('click', (e)=>{
					bahaasoftAudioPlayer.NextTrack();
				});
				document.querySelector('.stopTrack').addEventListener('click', (e)=>{
					bahaasoftAudioPlayer.Stop();
				});
				document.querySelector('.pauseTrack').addEventListener('click', (e)=>{
					bahaasoftAudioPlayer.Pause();
				});
				document.querySelector('.playTrack').addEventListener('click', (e)=>{
					bahaasoftAudioPlayer.Play();
				});
				document.querySelector('.loopTracks').addEventListener('click', (e)=>{
					bahaasoftAudioPlayer.ToggleLoop();
				});
				document.querySelector('.shuffleTracks').addEventListener('click', (e)=>{
					bahaasoftAudioPlayer.ToggleShuffle();
				});

			});
		</script>
	</body>
	```
	<br>

---

### Contents

01. [Main Features and Technical Details](https://github.com/Bahaa-Sobhy/BahaasoftAudioPlayer/wiki/Main-Features-and-Technical-Details).
02. [How to install **Bahaasoft Audio Player** plugin](https://github.com/Bahaa-Sobhy/BahaasoftAudioPlayer/wiki/How-to-install-Bahaasoft-Audio-Player-plugin).
03. [How to use **Bahaasoft Audio Player** plugin](https://github.com/Bahaa-Sobhy/BahaasoftAudioPlayer/wiki/How-to-use-Bahaasoft-Audio-Player-plugin).
04. [Settings table](https://github.com/Bahaa-Sobhy/BahaasoftAudioPlayer/wiki/Settings).
05. Functions (Methods).