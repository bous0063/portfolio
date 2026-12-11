# portfolio# Jonas Boussanzi | Interactive Media Portfolio

A responsive four-page portfolio featuring four live website builds and three coursework projects. Open `index.html` in a browser or run `python3 -m http.server 8000` from this folder and open `http://localhost:8000`. The framework and animation stylesheet load over the internet.

## Process

I built separate Home, Websites, Coursework, and About pages. Home introduces my work. Websites highlights four site builds with live links. Coursework shows screenshots from Northline Basics, BoussEmpire, and Mwanaboka. About explains my background in interactive media and digital marketing.

## Challenges and solutions

- **Keeping navigation consistent across pages.** Each page uses the same menu, a keyboard skip link, and a current-page indicator. Relative paths work when I preview the site locally and when it is published under the GitHub Pages repository path.
- **Making wide screenshots usable on smaller screens.** I kept the original screenshot proportions and included short descriptions and captions as page text. The website project grid stacks on small screens.
- **Balancing image quality and file size.** Each visual has two WebP widths. The browser uses the picture element and width descriptors to pick a file for the available space.
- **Customizing Bootstrap colours consistently.** A small set of CSS variables drives the palette. The primary button sets its own Bootstrap component variables for hover and active states.

## What I learned

A portfolio preview is more informative when it shows the delivered page and explains my contribution. I also learned to organize distinct kinds of work across separate pages without changing the navigation, and to keep image descriptions, focus indicators, and reduced-motion styles consistent across the site.

## Resources and credits

- [Bootstrap 5.3.3](https://getbootstrap.com/) for the responsive grid, utility classes, and button styling. MIT licence.
- [Animate.css 4.1.1](https://animate.style/) for the short introduction fade. Hippocratic License.
- [jsDelivr](https://www.jsdelivr.com/) serves both stylesheets.
- Site typography uses system fonts.
- Northline Basics, BoussEmpire, and Mwanaboka use screenshots supplied by Jonas Boussanzi. The Northline storefront screenshot includes the AI-generated apparel artwork used in the Shopify coursework.
- [Braids by Sonia](https://www.braidsbysonia.com/) supplied the braiding service photo shown in its homepage services section.
- [Moyi Arts Concept](https://www.moyiarts.com/) supplied the source homepage banner.
- [Mwana Foundation](https://www.mwanafoundation.org/) supplied its logo.
- [Bousstech](https://www.bousstech.com/) supplied its logo.
- The live website imagery and logos are credited to their source sites. They illustrate the respective web development projects.
- The project descriptions draw on Jonas Boussanzi’s coursework and campaign work.

## GitHub Pages deployment

Create a public repository named `portfolio` on GitHub and push the files in this folder directly to its `main` branch. In **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/(root)**, then save. When Pages shows the deployment URL, open it and test the links and images before submitting it.
