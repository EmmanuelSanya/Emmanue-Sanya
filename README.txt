Emmanuel Sanya Portfolio Website
=================================

How to open the website
1. Go to C:\Users\emman\Pictures\webdesins\web1
2. Double-click index.html

Files
- index.html: Main website structure.
- style.css: All colors, spacing, responsive layouts, cards, and visual styling.
- script.js: Portfolio data, section switching, mobile category views, profile image cycling, and video modal.

How to add your profile picture
1. Put your photo in:
   C:\Users\emman\Pictures\webdesins\web1\assets\profile\
2. Rename it to:
   dp.jpg

An emoji-style placeholder dp.jpg is already included. Replace it with your real photo whenever you are ready.

How to add your logo
1. Put your logo in:
   C:\Users\emman\Pictures\webdesins\web1\assets\profile\
2. Rename it to:
   logo.png

An emoji-style placeholder logo.png is already included.

How to add character images
Put these files inside:
C:\Users\emman\Pictures\webdesins\web1\assets\profile\

Use these exact names:
- character1.png
- character2.png

Emoji-style placeholder character images are already included.

The circular profile image cycles through:
1. assets/profile/dp.jpg
2. assets/profile/logo.png
3. assets/profile/character1.png
4. assets/profile/character2.png

How to add videos
Put your videos in these folders:
- Animation videos:
  C:\Users\emman\Pictures\webdesins\web1\assets\videos\animation\
- Video edits:
  C:\Users\emman\Pictures\webdesins\web1\assets\videos\edits\
- Videography videos:
  C:\Users\emman\Pictures\webdesins\web1\assets\videos\videography\
- VFX videos:
  C:\Users\emman\Pictures\webdesins\web1\assets\videos\vfx\
- Other Works local videos:
  C:\Users\emman\Pictures\webdesins\web1\assets\videos\other-works\

Use these exact video names:
- assets/videos/animation/animation-1.mp4
- assets/videos/animation/animation-2.mp4
- assets/videos/animation/animation-3.mp4
- assets/videos/animation/animation-4.mp4
- assets/videos/edits/edit-1.mp4
- assets/videos/edits/edit-2.mp4
- assets/videos/edits/edit-3.mp4
- assets/videos/edits/edit-4.mp4
- assets/videos/videography/videography-1.mp4
- assets/videos/videography/videography-2.mp4
- assets/videos/videography/videography-3.mp4
- assets/videos/videography/videography-4.mp4
- assets/videos/vfx/vfx-1.mp4
- assets/videos/vfx/vfx-2.mp4
- assets/videos/vfx/vfx-3.mp4
- assets/videos/vfx/vfx-4.mp4
- assets/videos/other-works/other-work-6.mp4
- assets/videos/other-works/other-work-7.mp4
- assets/videos/other-works/other-work-8.mp4
- assets/videos/other-works/other-work-9.mp4
- assets/videos/other-works/other-work-10.mp4
- assets/videos/other-works/other-work-11.mp4
- assets/videos/other-works/other-work-12.mp4
- assets/videos/other-works/other-work-13.mp4
- assets/videos/other-works/other-work-14.mp4
- assets/videos/other-works/other-work-15.mp4

My Other Works YouTube slots
- The first five cards in My Other Works are YouTube embed slots.
- Open script.js and find:
  otherWorks
- For cards 1 to 5, paste a real YouTube video link into the youtube field.
- You can paste normal YouTube links, youtu.be links, Shorts links, or embed links.
- Example:
  youtube: "https://www.youtube.com/watch?v=YOUR_VIDEO_ID"
- For embedded playback, open the website through the local server URL, for example:
  http://127.0.0.1:8765/index.html
- If you open index.html directly as a file, YouTube may block the iframe. The site will show a Watch on YouTube button instead.
- Cards 11 to 15 are vertical 9:16 local video placeholders for reels or phone videos.

If a video file is missing, the website will show a clean placeholder message in the video modal.

Playable placeholder videos are already included in every video folder. Normal video placeholders are 16:9. Reel placeholders are vertical 9:16 videos.

Current vertical reel files:
- assets/videos/animation/animation-2.mp4
- assets/videos/edits/edit-2.mp4
- assets/videos/videography/videography-1.mp4
- assets/videos/videography/videography-2.mp4

How to add thumbnails
Put thumbnail images inside these folders:
- assets/thumbnails/animation/
- assets/thumbnails/edits/
- assets/thumbnails/videography/
- assets/thumbnails/vfx/
- assets/thumbnails/other-works/

Use the paths listed in script.js. The current thumbnail names are:
- assets/thumbnails/animation/animation-1.jpg
- assets/thumbnails/animation/animation-2.jpg
- assets/thumbnails/animation/animation-3.jpg
- assets/thumbnails/animation/animation-4.jpg
- assets/thumbnails/edits/edit-1.jpg
- assets/thumbnails/edits/edit-2.jpg
- assets/thumbnails/edits/edit-3.jpg
- assets/thumbnails/edits/edit-4.jpg
- assets/thumbnails/videography/videography-1.jpg
- assets/thumbnails/videography/videography-2.jpg
- assets/thumbnails/videography/videography-3.jpg
- assets/thumbnails/videography/videography-4.jpg
- assets/thumbnails/vfx/vfx-1.jpg
- assets/thumbnails/vfx/vfx-2.jpg
- assets/thumbnails/vfx/vfx-3.jpg
- assets/thumbnails/vfx/vfx-4.jpg
- assets/thumbnails/other-works/other-work-1.jpg
- assets/thumbnails/other-works/other-work-2.jpg
- assets/thumbnails/other-works/other-work-3.jpg
- assets/thumbnails/other-works/other-work-4.jpg
- assets/thumbnails/other-works/other-work-5.jpg
- assets/thumbnails/other-works/other-work-6.jpg
- assets/thumbnails/other-works/other-work-7.jpg
- assets/thumbnails/other-works/other-work-8.jpg
- assets/thumbnails/other-works/other-work-9.jpg
- assets/thumbnails/other-works/other-work-10.jpg
- assets/thumbnails/other-works/other-work-11.jpg
- assets/thumbnails/other-works/other-work-12.jpg
- assets/thumbnails/other-works/other-work-13.jpg
- assets/thumbnails/other-works/other-work-14.jpg
- assets/thumbnails/other-works/other-work-15.jpg

If a thumbnail is missing, the website uses a clean blue gradient placeholder card.

Placeholder thumbnails are already included and match the placeholder videos.

How to change titles, descriptions, durations, thumbnails, and video paths
1. Open script.js
2. Find the portfolioData object at the top of the file.
3. Change any section title, video title, description, duration, thumbnail path, or video path there.

How to change colors
1. Open style.css
2. Find the :root section at the top.
3. Edit the color variables, especially:
   --bg-start
   --bg-mid
   --bg-end
   --accent
   --accent-strong
   --navy
   --card

Dark mode
- The moon/sun button switches between light mode and dark mode.
- The browser remembers the last selected mode.
- Dark mode colors are controlled by the body.theme-dark styles in style.css.

Cursor word effect
- On desktop, the background contains hidden note-style fact sentences.
- Moving the mouse reveals only a small soft area of those notes, like a flashlight over the page.
- The note sentences change depending on the active section.
- To edit the notes, open script.js and find the cursorWords object.

Footer, map, and social links
- The bottom footer is in index.html.
- It includes contact links, Donholm Nairobi location, a Google Maps embed, and social profile buttons.
- To change the social links, open index.html and find:
  footer-socials
- To change the map location, open index.html and edit the Google Maps iframe src.

How to deploy later
You can upload the whole web1 folder to Netlify, Vercel, GitHub Pages, or any normal web host.

Notes
- This website uses only HTML, CSS, and JavaScript.
- It does not need a backend.
- It can run by opening index.html directly in a browser.
- The design reference images are not used as backgrounds; the website is built from real HTML elements, buttons, cards, text, links, and responsive layouts.
- On large screens, the sections are one long scrolling page. Use the right-side buttons to jump to any section.
- Clicking any play button opens a large blurred-edge video player and starts playback automatically.
- The video player has no extra border frame; the video edge itself is the visible edge.
- If the video file is missing, the player shows the exact path where the video should be added.
