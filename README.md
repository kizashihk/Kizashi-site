# Kizashi — kizashi.co (revision of 2026-12-28)

Revised copy of the Kizashi launch page, brought in line with the December
2026 brand guideline. The previous version is untouched in `Kizashi-Site/`
and is what is currently live.

    site/index.html        -> served at kizashi.co/
    site/kizashi-assets/   -> plates, fonts, favicons
    site/_redirects        -> Netlify rule: kizashi.co/kizashi -> kizashi.co/
    netlify.toml           -> tells Netlify to publish site/ only

Only the `site/` folder is published. This README is not.

## What changed from `Kizashi-Site/`

- **Order.** 01 Sign, 02 The garment (was chapter 06, now the summary),
  a "Read further" contents strip, 03 Ichinomiya, 04 The mill, 05 The cotton,
  06 The knit, 07 Specs, 08 First run (was Reserve), 09 Colophon.
- **CTA.** Reservation replaced by an email sign-up, "Be first to know".
  Email only: the name field and the size picker are gone. Instagram
  (@kizashi.co) is linked from the sign-up confirmation, the colophon and
  the footer.
- **Naming.** KZ-01 removed from everything a visitor sees. It remains only
  as the internal analytics `content_name`.
- **Price.** $98 removed from the page and the share preview.
- **Claims.** Unmeasured durability claims cut. "Woven" corrected to
  "knitted". The Ichinomiya history line no longer ranks the region. The
  chain is three steps (grown, held, knitted).
- **Plates.** Renumbered in reading order. Pl. 5-7 are real photographs from
  Imaeda Meriyasu. All other plates are placeholders: their captions make no
  claim about what the picture shows, and the colophon says so.

## Before sending traffic

`window.KIZASHI` at the top of site/index.html is still blank: Meta Pixel ID,
GA4 ID and the Mailchimp form URL.

Until `mailchimpUrl` is filled in, the form does NOT show "You are on the
list". It tells the visitor sign-ups are not open yet and points to
Instagram, because nothing is being saved. Once the URL is in, the form
sends EMAIL and REF (the `?ref=` tag from an ad link) and shows the
confirmation panel. The Mailchimp audience needs one merge tag, REF.


## Working in this repository

This repository holds the site exactly as deployed to kizashi.co on
2026-12-28. There is no build step: `site/index.html` is the page, and
`site/kizashi-assets/` holds its images, fonts and icons.

Analytics and the mailing list are switched on by filling in the three
values in `window.KIZASHI` near the top of `site/index.html`. The tracking code
that reads them is already in the page (search for `fbq(` and `gtag(`).
`KZ-01` survives only as the internal analytics `content_name`; it must not
appear in anything a visitor sees.

The Netlify project is linked to this repository: a push to `main` deploys
to kizashi.co.
