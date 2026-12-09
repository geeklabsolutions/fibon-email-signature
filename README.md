# Fibon email signature

A page for the Fibon team to build, copy and install their email signature, with an optional office closure or leave notice and image banner.

Live page: https://geeklabsolutions.github.io/fibon-email-signature/

- `index.html`: the signature builder. Under **Your details**, pick the Animated or Still logo and fill in sign-off, name, job title and numbers. Under **Banners**, add a notice (the office closure, or your own leave, with dates and who to contact) and/or an image banner. Then copy the signature and follow the install steps for Outlook, Gmail, Apple Mail or phones.
- `signature.html`: the signature with placeholder details (animated logo, no banners) as a standalone HTML file.
- `images/`: the animated and still Fibon O, the contact icons, the full logo for the top of the page, and the page's tab icon.

## The design

A redesign of the image signature Fibon has been sending (Canva design "Fibon Team Email Signatures"), built in HTML and kept within the Fibon 2024 brand guideline:

- A Carbon Blue `#0A2740` card. On the left, the Fibon O turns on a loop. On the right: the name in white, the job title as a small Power Blue `#55B2C7` label after a short Energy Green `#BFEB85` line (the label style of Fibon's social media templates), and the numbers and address with small Energy Green labels (T, M, A).
- A deeper Carbon Blue `#081627` footer with the full FIBON logo and a www.fibon.co.za pill, as in Fibon's social templates. Because the full logo appears, the O can stand on its own, as the brand guide allows.
- The name is written in normal case, following the brand guide's sentence-case rule. The old image signature used capitals.
- Small text labels instead of icons, so everything still reads when an email app blocks images. Only the O and the footer logo are images.
- Fibon's own disclaimer under the card, unchanged, in Trading Grey `#5B6666`.
- The text uses the closest installed font to Inter, the brand font, because email apps can't download fonts: Segoe UI on Windows, Inter where it's installed, Roboto on Android and Helvetica Neue on Apple devices, then Arial. Segoe UI comes first because classic Outlook only reads the first font in the list and shows Times New Roman if that font isn't installed. The page itself loads Inter.
- The pill shows www.fibon.co.za and links straight to https://fibon.co.za/ (the www address redirects there). The address reads "Thornhill Office Park, Johannesburg" and links to 94 Bekker Road, Vorna Valley, Midrand, as listed on fibon.co.za.

## The animated O

`fibon-signature-o.gif` (280 × 280 px, shown at 140 × 140 px, about 170 KB) is built from the SVG icon on fibon.co.za. The O holds still for 2 seconds, then makes an eased quarter turn (0.9 s) clockwise and lands back on the same frame, on a loop. It's compressed with gifsicle (160 colours, lossy 30), which keeps it small without visible loss at signature size.

- The O's outline repeats every quarter turn but its shading only repeats after a full turn, so the shading cross-fades while the O turns. The last frame matches the first and the loop has no jump.
- The first frame is the complete O, so email apps that show only the first frame (older classic Outlook) still show the right logo.
- `fibon-signature-o.png` is that first frame, uncompressed, for the Still option.
- Both images include the Carbon Blue background, so they blend into the panel and keep their own background in dark mode.

## On phones

The signature is built to fit phone screens without media queries (signature editors strip them):

- The O and the details are two `align="left"` tables. On a computer they sit side by side. On a phone the details drop under the O.
- The details are at most 330 px wide (`width="330"` kept for Outlook), so long names and job titles wrap inside the panel instead of pushing the details under the logo on a computer.
- The phone line breaks between the office and mobile numbers, never inside a number. In the footer the logo sits left and the pill right; on a very narrow phone the pill moves under the logo. The card, notice, image banner and disclaimer shrink to fit (`width:100%; max-width:600px`, with `width="600"` kept for Outlook).
- On the page, the preview has a **Computer / Phone** switch.

## Images

The animated and still O load from Fibon's website media library, set in `HOSTED` in `index.html`:

- https://fibon.co.za/wp-content/uploads/2026/12/fibon-signature-o.gif
- https://fibon.co.za/wp-content/uploads/2026/12/fibon-signature-o.png

Keep both in the media library. Deleting or replacing them breaks every signature already in use.

Everything else loads from this repository through GitHub Pages, at `https://geeklabsolutions.github.io/fibon-email-signature/images/`. The copies of the O here are the originals:

- `fibon-signature-o.gif`: the animated O
- `fibon-signature-o.png`: the still O (the first frame of the animated one)
- `fibon-wordmark-white.png`: the full FIBON logo with white letters for the footer, 192 × 52 px shown at 96 × 26 px
- `icon-phone.png`, `icon-web.png`, `icon-location.png`: contact icons from the first version of the signature (Material Icons shapes, Apache License 2.0). The current design doesn't use them, but keep them for any signature already installed.
- `fibon-signature-logo.gif`, `fibon-signature-logo.png`: the full FIBON logo with the O turning, used at the top of this page. The first version of the signature used them, so keep these files too.
- `fibon-o-icon.png`: the page's browser tab icon, not used in the signature

To move another file to the website, upload it to the media library and add its address to `HOSTED` in `index.html`, using its key from `FILES` (`mark` for the footer logo). The page then copies signatures with that address.

Keep this repository public and GitHub Pages switched on (Settings > Pages > Deploy from a branch > `main` / root). Renaming, moving or deleting these files breaks every signature already in use.

## Banners

- **Notice:** a short message inside the card, under the details and above the footer, separated by a thin line. It replaces the festive closure image Fibon sent in December 2025, so each person can set the dates and wording. **Office closure** reads "Fibon's offices will be closed from … and will re-open on …", with the closing line "We wish you a wonderful festive season and look forward to assisting you in the new year." **I'm on leave** reads "I'm away from … and back on …". Both can add who to contact for anything urgent and an optional heading in Energy Green. No image needed.
- **Image banner:** staff paste the web address of an image that's already online (https only). The page reads its size and shows it up to 600 px wide. To offer a banner to everyone, add the image to `images/` and share its address, for example `https://geeklabsolutions.github.io/fibon-email-signature/images/your-banner.png`.

## Editing

- **On the page:** change the details or banners, then copy again. Each browser remembers what was typed. Empty fields show as greyed-out placeholders in the preview (Your name, YOUR JOB TITLE) so the whole layout is visible; copies and the HTML code never include them. **Clear my details** puts back the defaults (sign-off "Kind regards" and the office number 010 590 3069) and leaves the banners alone.
- **In `signature.html`:** the sign-off, name, job title, office number and mobile sit straight after the `<!-- SIGN-OFF -->`, `<!-- NAME -->`, `<!-- TITLE -->`, `<!-- PHONE -->` and `<!-- MOBILE -->` markers. Lines left empty on the page are left out of the file. The job title is shown in capitals, so type it in capitals when editing the file. Every link is an `href` value. Phone links are written `tel:+27105903069`, with no spaces.
- **Notice and banner:** they sit between `<!-- NOTICE START -->` / `<!-- NOTICE END -->` and `<!-- BANNER START -->` / `<!-- BANNER END -->`. Delete a block, markers included, to remove it.
- **Still logo:** switch to Still on the page and copy again, or in `signature.html` change `fibon-signature-o.gif` to `fibon-signature-o.png`.
- **Company details** (website, address, map link, disclaimer and colours) are set in `index.html`: `SITE`, `MAP`, `DISCLAIMER`, the colour constants and the `SIG` template. The defaults are in `DETAILS`, and the notice wording in `NOTICE_TEXT`.
