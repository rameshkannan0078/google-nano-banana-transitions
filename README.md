# Gemini Card Animation — "Start with an idea or photo"

A recreation of the animated **Nano Banana** card shown in Google Gemini before an image is generated, packed into one self-contained HTML file.

The card plays a looping video background with a centered title and subtitle on top. It is set in DM Sans and scales to any screen size.

## Preview

Open `gemini-card-before-generation.html` in any modern browser. You don't need a server, a build step or an internet connection.

> **Tip:** To show the animation in this README, record a short GIF of the card, save it as `preview.gif` and uncomment the line below.

<!-- ![Gemini card animation preview](preview.gif) -->

## Features

- **One file:** the font (WOFF2), the video (MP4) and the poster image (JPEG) are embedded as base64 data URIs.
- **Responsive:** the card uses `aspect-ratio` and CSS container query units (`cqw`), so the text keeps its proportions at every size.
- **Looping video:** the background autoplays muted and inline, so it also works on mobile Safari.
- **Reduced motion:** if the user's system asks for reduced motion, the video stops on a still frame instead of playing.
- **Dark theme:** it uses `color-scheme: dark` and the colors of Gemini's dark UI.

## Project structure

```
.
├── gemini-card-before-generation.html   # The whole card (~8.9 MB, all assets embedded)
└── README.md
```

## How it works

| Layer    | Implementation                                                         |
|----------|-------------------------------------------------------------------------|
| Card     | `.card`: 604 × 806 aspect ratio, rounded corners, drop shadow            |
| Video    | `<video autoplay muted loop playsinline>` with `object-fit: cover`       |
| Title    | `h2.title`: DM Sans 500, `#e2e5f2`, positioned with `cqw` units          |
| Subtitle | `p.sub`: DM Sans 400, `#acb2c4`                                          |
| A11y     | The video is `aria-hidden`; a `prefers-reduced-motion` check pauses it at 6.1 s |

## Customization

- **Text:** edit the `<h2 class="title">` and `<p class="sub">` elements near the bottom of the file.
- **Size:** change `width: min(604px, 86vw)` on `.card`.
- **Colors:** change `background` on `body` and `.card`, or `color` on `.title` and `.sub`.
- **Still frame:** change `v.currentTime = 6.1` in the script.

> The file is large because of the embedded data, so search for the element names instead of scrolling.

## Browser support

Works in current versions of Chrome, Edge, Firefox and Safari. These browsers support CSS container queries (`cqw`), which the layout needs.

## Credits

- Design inspired by the **Google Gemini** "Nano Banana" image generation UI.
- Font: [DM Sans](https://fonts.google.com/specimen/DM+Sans) (SIL Open Font License).

## Disclaimer

This is an unofficial fan recreation made for learning and showcase purposes. It is not affiliated with or endorsed by Google. "Gemini" and related marks are trademarks of Google LLC.
