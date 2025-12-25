Add a background photo to the site

- Place your image file in the `assets/` folder and name it `background.jpg` (recommended).
- The CSS in `style.css` uses `assets/background.jpg` by default.
- If you prefer a different filename, either rename your file to `background.jpg` or edit `style.css` and change the `url('assets/background.jpg')` to your filename.

Tips:
- Use a reasonably large image (at least 1600px wide) for good quality on large screens.
- If text is hard to read on your photo, you can:
  - Adjust the alpha values in the `linear-gradient(...)` overlay in `style.css` to make the overlay darker or lighter.
  - Add a semi-opaque background to the `.container` (e.g., `background: rgba(255,255,255,0.85); border-radius: 12px;`) for higher contrast.

Want me to: rename the existing file for you, change the path in `style.css`, or add a `.container` background for better contrast? Tell me which and I'll apply it.