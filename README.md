# BellaLily Kid Shoes website

Static wholesale catalog site for [bellalilykidshoes.com](https://bellalilykidshoes.com). There is no build step: everything in `public/` is published as it is.

## Deployment

The live site is served by Cloudflare from `public/`, as configured in `wrangler.jsonc`. To deploy manually, run `npx wrangler deploy` while signed in to the Cloudflare account. The root `CNAME` file belongs to GitHub Pages, which redirects the old `github.io` address to the domain.

To preview locally, run `python3 -m http.server 8000 --directory public` and open `http://localhost:8000`. Opening `index.html` directly does not work because the catalog is loaded with `fetch`.

## Shoe catalog

The featured hero image on the homepage is `public/new-model.jpg`. Replace this file with the new model picture when updating the featured model; keep the same filename so the homepage image path does not need to change. Use a real JPEG (not a renamed PNG), ideally 1920×900 and under 200 KB; the homepage shows the centre square, and link previews on WhatsApp and social media use the same picture. If the dimensions change, update the `og:image:width` and `og:image:height` tags in the HTML files.

The homepage has separate `Yazlık`, `Kışlık`, and `Okulluk` catalogs. Add models to the matching season in `public/katalog/catalog.json`. Each model can have any number of color options; the carousel builds a selector from that model's options and shows the matching photo and color name. A single option can also list multiple colors for a mixed-color combination. Below the selectors, the catalog displays a code made from the model name and selected color code(s), separated by hyphens, for example `2010-016-32-15`.

1. Add each shoe photo (`.jpg`, `.jpeg`, `.png`, `.webp`, or `.avif`) to `public/katalog/fotograflar/`, or use an HTTPS image URL.
2. Add a model object to the relevant season list:

   ```json
   {
     "name": "Bella-01",
     "options": [
       { "color": ["04", "02"], "image": "Bella-01-04-02.jpg" },
       { "color": "01", "image": "Bella-01-01.jpg" },
       { "color": "08", "image": "https://example.com/bella-01-08.jpg" }
     ]
   }
   ```

Each option needs an `image`; `color` is optional and can be a string or an array of strings for mixed colors. Each option creates one selector entry, so use separate options and photos when colors have different images, or one color array when a single photo shows a mixed-color combination. The selector count updates automatically for each model. For a model with only one image, the existing `{ "name": "Bella-02", "color": "04", "image": "Bella-02.jpg" }` format is also supported. Filename-only entries such as `"Bella-03.jpg"` remain supported. The older top-level JSON array format is still accepted and is treated as the `Yazlık` catalog.

For Google Drive, allow anyone with the link to view the image. Standard file links such as `https://drive.google.com/file/d/FILE_ID/view` are converted to a 1200-pixel thumbnail URL so the photo loads as an image rather than as a Drive preview page. For other hosts, use a direct/embed image URL that displays the image itself; a normal sharing link may open a preview page instead. Include `name` because hosted image URLs do not always contain the original filename. Deploy the site after updating the catalog; externally hosted images remain on their host.

### Color names

Color codes are translated using `public/katalog/renkler.tsv`. Despite its extension, it is a table separated by `|`, with the columns `Kod`, `Turkce`, `English`, `Русский`, and `العربية`. Add one row for each new code. Codes must match exactly, including leading zeros: `16` and `016` are different codes. A code without a row is shown to visitors as the raw code.

## Languages

The site defaults to Turkish and offers English, Russian, and Arabic from the language selector in the header. The selected language is saved in the browser and reused on the information pages; Arabic uses right-to-left layout.

Translations for homepage interface text and all eight information pages are stored in `public/languages/en.json`, `public/languages/ru.json`, and `public/languages/ar.json`. When adding or changing Turkish homepage copy, update its matching `data-i18n` key in each language file. When changing an information page, update that page's `content`, `title`, and `kicker` entry in each file. Turkish remains the source text; legal and privacy translations are provided for convenience and should be reviewed before publication.

## Information pages

The information pages are published as HTML files in `public/sayfalar/`; their Markdown content is stored alongside them and rendered with shared styling and navigation. Do not delete the `.md` files: the Turkish pages load their text from them. Two pages have HTML names that differ from their content:

| Page | HTML | Markdown |
| --- | --- | --- |
| Toptan Sipariş Süreci | `on-bilgilendirme-formu.html` | `toptan-siparis-sureci.md` |
| B2B Satış Koşulları | `sartlar-ve-kosullar.html` | `b2b-satis-kosullari.md` |

When adding a page, also add it to `public/sayfalar/sayfa.js` and `public/sitemap.xml`. Unnumbered section titles must be listed in `sectionHeadings` in `sayfa.js`, in every language, to appear as headings.

The site is intended for wholesale inquiries from stores, resellers, and distributors, not individual retail purchases. Current terms state a 96-pair minimum order and a typical 15–20-business-day preparation period after payment confirmation; final order, payment, and shipping details belong in the written quote/order confirmation.

Review the wholesale terms and no-general-returns policy against the business's actual practices and applicable law before publishing. Privacy, KVKK, and cookie notices should likewise match the data and technologies actually used.
