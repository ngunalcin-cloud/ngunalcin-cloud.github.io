# Nisan Günalçın: website, how to edit

The site is plain HTML and one stylesheet. There is no build step, no CMS and no code to install. Open any `.html` file in a text editor (TextEdit in plain-text mode, VS Code, BBEdit, or directly on GitHub), change the words, save, upload. That's it.

To look at it on your own computer, just double-click `index.html`.

## What is where

```
index.html          home: short bio, the 4 most recent works
about.html          bio, mediums, CV
portfolio.html      all works
contact.html        email, Instagram
work/               one page per work
work/_template.html copy this to make a new work page
images/             photos, one folder per work (01.jpg, 02.jpg ... + thumb.jpg)
images/logo.png     the red nisan logo
css/style.css       all colours, fonts and spacing
fonts/              Barlow + Barlow Condensed (free font, SIL Open Font License)
```

## Change text

Find the sentence in the `.html` file and type over it. Keep the tags around it (`<p> ... </p>`, `<em> ... </em>` for italics).

## Add a new work

1. Copy `work/_template.html`, rename it (lowercase, dashes: `new-work.html`). The template has numbered notes for every part.
2. Make `images/new-work/` and put photos in as `01.jpg`, `02.jpg` ... plus `thumb.jpg` (the picture used on the grid; it is cropped to 4:3).
3. On `portfolio.html`, copy one `<li> ... </li>` tile and change the link, image, title and year. On `index.html` (Recent work) put the new tile at the top and delete the last one, so home always shows the 4 newest.
4. Update the previous/next links at the bottom of the neighbouring work pages.


## Photos

- About 2000 px on the long side, JPEG, is plenty. Bigger files only make the site slow.
- Phone photos can contain the GPS location of where they were taken. Export them (Preview: File > Export, or Lightroom with "remove location info") before uploading.
- The current photos were taken out of the portfolio PDF. Originals will look sharper: just replace the file with the same name.

## Videos

The site doesn't host video itself. Upload to a free video service and paste the player link:

- **Vimeo (free plan)**: clean player, no ads. Good for the short pieces. The free plan has a small storage limit, so check it fits.
- **YouTube, set to Unlisted**: free and unlimited. Use the `youtube-nocookie.com/embed/...` address (no tracking cookies until someone presses play).
- Dailymotion also works the same way.

On each work page with a video there is a grey "coming soon" band and a comment just above it showing exactly what to paste. Replace

```html
<div class="embed embed--pending">Video coming soon</div>
```

with

```html
<div class="embed"><iframe src="https://player.vimeo.com/video/123456789" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen title="Title of the work"></iframe></div>
```

If a work won't get a video online, delete the band.

## Colours and fonts

All in the top of `css/style.css`:

```css
--bg: #f4f2ee;   off-white page
--ink: #1a1a1a;  text
--grey: #77736c; years, captions
--red: #de1f26;  Nisan's red (from the logo)
```

## Putting it online (free)

Any static host works, because the site is just files:

- **GitHub Pages**: make a GitHub account and a repository, upload the contents of this folder, Settings > Pages > deploy from the main branch. You can then edit any page straight in the browser on github.com. A custom domain (nisangunalcin.com etc.) can be connected for free; only the domain itself costs money.
- **Netlify**: drag this folder onto app.netlify.com/drop. To update, drag it again.
