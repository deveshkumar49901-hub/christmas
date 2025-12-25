Place your MP3 file here to enable background music for the site.

Options:

1) Default (recommended):
   - Name your file `bgm.mp3` and copy it into the `assets/` folder.
   - The existing `script.js` expects `assets/bgm.mp3` and will play it when you press the "Music" button.

2) Use a different filename:
   - Put your file in `assets/` and update the path in `script.js` (change `bgm.src = 'assets/bgm.mp3'` to your filename).

3) Use an explicit `<audio>` element:
   - If you prefer an in-page player, open `index.html` and add:
     <audio controls src="assets/your-file.mp3"></audio>
   - Remove or ignore the `#music-toggle` button if you don't need the custom toggle.

Notes:
- Many browsers block autoplay. Click the "Music" button to start playback.
- To adjust initial volume, edit `bgm.volume` in `script.js` (0.0 - 1.0).
- If you want the music to start automatically after a user gesture, set localStorage `bgmPlaying` to '1' (script already handles restoring this on click).

If you want, I can:
- Add a visible `<audio>` element to the page.
- Rename or wire the file path to a different filename.
- Help you pick an mp3 and test playback in the browser.
