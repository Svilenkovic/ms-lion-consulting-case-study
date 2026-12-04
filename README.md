<a href="https://mslionconsulting.com/"><img src="media/cover.jpg" alt="MS Lion Consulting, home page on a laptop and a phone" width="100%"></a>

# MS Lion Consulting

A Serbian and English website for a Belgrade importer of canned tuna, sardines and mackerel, with 15 products and one inquiry for the whole list.

**[mslionconsulting.com](https://mslionconsulting.com/)** · [Case study](https://svilenkovic.com/portfolio/ms-lion-consulting) · [Srpski](README.sr.md)

> [!NOTE]
> Client project. The source code belongs to the client and stays in a private repository. This page describes what I built and how.

<table>
  <tr><td><b>Client</b></td><td>MS Lion Consulting</td></tr>
  <tr><td><b>Industry</b></td><td>Import and distribution of canned fish</td></tr>
  <tr><td><b>Location</b></td><td>Belgrade, Serbia</td></tr>
  <tr><td><b>Type</b></td><td>Bilingual catalog with a quote request</td></tr>
  <tr><td><b>My role</b></td><td>Design, development and SEO</td></tr>
  <tr><td><b>Stack</b></td><td>Node.js generator, Static HTML, PHP, WebP, JSON-LD</td></tr>
</table>

## About the project

MS Lion Consulting has imported canned tuna, sardines and mackerel since 1994 and sells them to retail chains and wholesalers under the MALIBU and MEDITERRANEO brands. The old site did not show the range the way a wholesale buyer looks for it, with net weight and packaging. The new site is in Serbian and English and leads the buyer to a single inquiry.

Each of the 15 product cards shows net weight, packaging, ingredients and whether the can has an easy-open lid, and a buyer ticks the products they want and sends the whole list at once, without an account. A section on the home page shows how many cans fit in a carton, because wholesale is counted in cartons. The client's hosting runs an old PHP version, so the form there only forwards the inquiry to our form service, which checks it and sends it to the company with a confirmation to the sender.

## What I built

- A product page with 15 items under two brands and a brand filter
- An inquiry list that collects the chosen products into one request
- A section that shows the transport packaging for the chosen product
- A private label section where a buyer types a name and sees it on the can
- A map of the eight countries where the products are made, with arcs to Belgrade
- The HACCP certificate on the About page, with a PDF in the page's language

## Results

| | Performance | Accessibility | Best practices | SEO |
| :-- | :-: | :-: | :-: | :-: |
| Mobile | 95 | 100 | 100 | 100 |
| Desktop | 100 | 100 | 100 | 100 |

PageSpeed Insights, lab test of the live site, December 2026. HTML validator: no errors. axe accessibility check: no violations. Structured data: `Organization`.

## Screenshots

<table>
  <tr>
    <td width="68%" valign="top"><img src="media/desktop.webp" alt="MS Lion Consulting, home page on a 1440 px screen"></td>
    <td width="32%" valign="top"><img src="media/mobile.webp" alt="MS Lion Consulting, home page on a phone"></td>
  </tr>
</table>

---

<sub>Built by [D. Svilenković](https://svilenkovic.com).</sub>
