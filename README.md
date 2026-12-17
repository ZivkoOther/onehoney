# Deacon Griffiths — Photography Portfolio

A clean, single-page portfolio site for events, weddings, and portraiture.

## Structure

```
portfolio/
├── index.html
├── styles.css
├── images/          ← put your photographs here
└── README.md
```

## Adding photographs

1. Drop your image files into the `images/` folder  
   (`.jpg`, `.jpeg`, `.png`, or `.webp`)

2. Open `index.html` and find the `imageFiles` array near the bottom:

```js
const imageFiles = [
  // "wedding-01.jpg",
  // "event-reception.jpg",
  // "portrait-studio.jpg",
];
```

3. Add the exact filenames of your photos:

```js
const imageFiles = [
  "wedding-01.jpg",
  "event-reception.jpg",
  "portrait-studio.jpg",
];
```

4. Save and open `index.html` in a browser.

The gallery will display them in a responsive grid. Clicking an image opens a simple lightbox with keyboard navigation (← → Esc).

## Notes

- No build step required — pure HTML, CSS, and a little JavaScript.
- The design is intentionally restrained: warm off-white background, serif headings, minimal chrome.
- Update the contact email in the Contact section if needed.
