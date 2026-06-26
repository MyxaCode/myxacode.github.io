# Bio Page

An animated bio page that keeps all your links in one place. It has a video background, an intro screen, music, live view and click counters, an avatar, two corner characters and a purple theme.

Plain HTML, CSS and JS. No build step and no dependencies. You can set up your own in a couple of minutes.

## Make your own

1. Click Code, then Download ZIP (or fork the repo), and unzip it.
2. Replace the files inside the `assets` folder:
   * `avatar.png` is your avatar. It gets cropped into a circle, so you do not need to remove the background.
   * `pet1.png` and `pet2.png` are the two corner pictures. They need a transparent background (you can clear it on remove.bg or Photoroom).
   * `background.mp4` is the background video.
3. Open `index.html` in any text editor and change:
   * the nickname in the `<h1 class="name">` line
   * the four links in the `href` of each `<a class="link">` block (SoundCloud, Steam, GitHub, Telegram)
4. The counters need no setup. They are automatically separate for every domain.

## Put it online (GitHub Pages, free)

1. Create a repository named `YOURNAME.github.io`, using your own GitHub username, so the address stays clean: `https://yourname.github.io`.
2. Upload `index.html`, `background.mp4` and the `assets` folder.
3. Open Settings, then Pages, set Branch to `main` and the folder to `/ (root)`, then Save.
4. After about a minute the site is live at `https://yourname.github.io`.

## Stack

* Counters use the free Abacus service (no account, no backend).
* The equalizer uses the Web Audio API and reacts to the video sound.
* Fonts come from Google Fonts (Poppins, Inter).

Character art belongs to its respective artists.
