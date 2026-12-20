# Birthday Surprise for Humaira

A self-contained responsive birthday page built with HTML, CSS, and vanilla JavaScript. Open `index.html` in a browser; there is no build step. The Google Fonts connection is optional; system serif/sans fallbacks are included.

## Personalize the gallery

The gallery currently uses original CSS illustrations, so it works without image files. When you have photos, put them in `assets/photos/` and replace each `.photo-scene` illustration in `index.html` with an image, for example:

```html
<div class="photo-scene"><img src="assets/photos/memory-1.jpg" alt="A favorite memory together"></div>
```

Add this rule in `styles.css` so the photo fills the frame:

```css
.photo-scene img { width:100%; height:100%; object-fit:cover; display:block; }
```

Edit the letter text directly in `index.html`. The music control generates a soft tone through Web Audio, so it needs a user click and does not rely on a missing audio file. Swap it for a licensed audio file if you prefer a song.
