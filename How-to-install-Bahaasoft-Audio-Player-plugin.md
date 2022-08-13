## Installation

1. You can get **Bahaasft Audio Player** plugin in different ways:

	- Clone the repository:
	```
	clone https://github.com/Bahaa-Sobhy/BahaasoftAudioPlayer.git
	```

	- [Download the compressed plugin](https://github.com/Bahaa-Sobhy/BahaasoftAudioPlayer/archive/refs/heads/master.zip), and decompress it into any place you want into your website space.

		For example: `/dist/Bahaasoft-AudioPlayer`
	<br>
	<br>
2. Inside the `<head></head>` tag in the webpage you want, add the link to Bahaasoft-AudioPlayer.min.css file like so:

	```
	<head>
		...
		<link rel="stylesheet" href="/dist/Bahaasoft-AudioPlayer/BahaasoftAudioPlayer.min.css" />
		...
	</head>
	```
	<br>
	<br>

3. You can also add the link to BahaasoftAudioPlayer.min.js file in the `<head></head>` element, so the full code could be so:
	```
	<head>
		<link rel="stylesheet" href="/dist/Bahaasoft-AudioPlayer/BahaasoftAudioPlayer.min.css" />
		<script src="/dist/Bahaasoft-AudioPlayer/BahaasoftAudioPlayer.min.js"></script>
	</head>
	```
	<br>

	**However** and as a general rule, it's recommended to add BahaasoftAudioPlayer.min.js before closing the `<body>` tag, for better performance.

<br>

***
<br>

## Usage

>
> ## <br>[Click here](http://Bahaasoft.Bahaa-Sobhy.com/plugins/javascript/Bahaasoft_audio_player/) to see a live demo.<br><br>
>

After linking the required `css` and `js` files of **`Bahaasoft Audio Player`** plugin as described above, you should now be ready to use the plugin as described in the following steps:
<br>
<br>

1. Add an element into your `<body>` with the class name **`Bahaasoft-AudioPlayer`**

	```
	<body>
		...

		<div class="Bahaasoft-AudioPlayer"></div>

		...
	</body>
	```
<br>


2. Now initialize the plugin before closing the `<body>` tag as the following example:

	```
	<body>
		<h3>Bahaasoft Audio Player Plugin page title</h3>

		<div class="Bahaasoft-AudioPlayer"></div>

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

			});
		</script>
	</body>
	```
	<br>

	The above example shows the minimum options to start a live audio stream (Radio stream). Furthermore You can also add some audio tracks to the player to be played:

	```
	document.addEventListener('DOMContentLoaded',function(){
			bahaasoftAudioPlayer = new BahaasoftAudioPlayer({
				mode:'files',
				trackBase:'hosted_files',
				tracksFiles: ['track_01.mp3', 'track_02.mp3', 'track_03.ogg', 'track_04.wav'],
				tracksTitles: ['Track One Title', 'Track Two Title', 'Track Three Title', 'Track Four Title'],
				tracksCovers: ['TrackOneCover.png', 'TrackTwoCover.png', 'TrackThreeCover.jpg', 'TrackFourCover.gif']
			});
		});
	```
	<br>

	### There are alot of **``Settings``** you can use, that can help you decrease the time and efforts.<br><br><br>

<br><br>
---


### Contents

01. [Main Features and Technical Details](https://github.com/Bahaa-Sobhy/BahaasoftAudioPlayer/wiki/Main-Features-and-Technical-Details).
02. How to install **Bahaasoft Audio Player** plugin.
03. [How to use **Bahaasoft Audio Player** plugin](https://github.com/Bahaa-Sobhy/BahaasoftAudioPlayer/wiki/How-to-use-Bahaasoft-Audio-Player-plugin).
04. [Settings table](https://github.com/Bahaa-Sobhy/BahaasoftAudioPlayer/wiki/Settings).
05. [Functions (Methods)](https://github.com/Bahaa-Sobhy/BahaasoftAudioPlayer/wiki/Function-(Methods)).