# InAmigos Foundation — Awareness Page

A simple, responsive awareness page for **InAmigos Foundation**, a registered non-profit based in Bilaspur, Chhattisgarh. The page introduces the foundation, its six causes, some key numbers, field photos, and ways to volunteer, intern or donate.

Built as **Web Development Task 1** by **Hitesh**.

## Sections

- Hero with a stacked photo gallery
- Scrolling strip of the six causes
- The Idea — how the foundation started
- Six expandable causes: Sewa, BachpanShala, Jeev, Udaan, Prakriti and Vikas
- Key numbers
- Moments — photos from the field
- Lend a Hand — volunteer, intern or donate
- Footer with contact details and social links

## Files

```
index.html    Page markup
style.css     All styles
favicon.svg   Browser tab icon
```

There is no build step and no package manager needed. Open `index.html` in a browser and the page works.

## Run locally

1. Open the folder in VS Code.
2. Start Live Server (port 5501 is already set in `.vscode/settings.json`), or just double-click `index.html`.
3. Visit `http://127.0.0.1:5501`.

## Built with

- Semantic HTML5
- Plain CSS — custom properties, grid, flexbox and media queries
- A few lines of vanilla JavaScript to close the mobile menu on link click or Escape
- Google Fonts: Bricolage Grotesque, Source Sans 3 and Caveat

## Responsive layout

- **Desktop:** three-column gallery and help cards
- **≤ 980px:** stacked hero/about sections, two-column gallery
- **≤ 820px:** burger menu
- **≤ 600px:** single-column layout

## Performance and accessibility

- Responsive images with `srcset`, `sizes`, `width`/`height`, lazy loading and async decoding
- High fetch priority for the first hero image
- Preconnect hints for Google Fonts and the image hosts
- Skip-to-content link, visible focus styles and a keyboard-operable menu
- Alt text on every image
- Honours `prefers-reduced-motion`

## Social links

- Instagram: <https://www.instagram.com/inamigosiaf>
- Facebook: <https://www.facebook.com/109800320841732/posts/289306342891128/>
- LinkedIn: <https://www.linkedin.com/company/inamigos-foundation>
- X (Twitter): <https://twitter.com/InamigosF>
- YouTube: <https://youtube.com/@inamigosfoundation4296>

## Credits

- Photos: InAmigos Foundation and Unsplash
- Fonts: Google Fonts
- Content and code: Hitesh

This is an educational awareness project and is not the official website of InAmigos Foundation.
