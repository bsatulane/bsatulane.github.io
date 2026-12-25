# BSATU website

Website of the Bangladeshi Students' Association at Tulane University.
It is plain HTML, so there is nothing to install or build. Open `index.html` through a web server or GitHub Pages.

## Common edits (all in `index.html`)

| To change | Search for |
|---|---|
| Member names | `const voting=` and `const associate=` |
| Committee | `const team=` |
| Past committees | `class="past"` |
| Upcoming event (types in Bangla, then English) | `cycle($('nextevent')` |
| Past events | `id="photos"` |
| Contact links | `<section id="contact">` |

## Show a hidden part

Announcements, Constitution and the photo boxes are hidden until there is content.
Find the part and delete the word `soon` from its class.

To add a photo, put the file in this folder and replace `Photo coming soon` and its `div` with
`<img src="photo.jpg" alt="What the photo shows" style="width:100%">`.

## July font for Bangla text

1. Put the file in `fonts/`, for example `fonts/July.ttf`.
2. In `index.html`, search for `JULY FONT`.
3. On the next line, add `,url(fonts/July.ttf)` right after `local("জুলাই")`.

## If the web address is not bsatu.github.io

Search `index.html` for `https://bsatu.github.io/` and replace it with the real address. It is used for link previews.

## Fonts

Anek Bangla and Hind Siliguri are used under the SIL Open Font License. See `fonts/`.
