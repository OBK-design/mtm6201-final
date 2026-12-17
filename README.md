# mtm6201-final

**Live site:** https://OBK-design.github.io/mtm6201-final
**Figma (wireframes & prototype):** https://www.figma.com/design/BhztKHKuNbxEgmi1RxpFpA/Pawsitive-FUTURES---OBK?node-id=292-10176&t=RuQWgPdi7dSr7aOL-1

## Pages

- Home — `index.html`
- Find a Pet — `adopt.html`
- Pet Profile (Max) — `profile.html`

## My process

- The first thing I built was the nav and footer, since they're the same on every page. Then I worked on the home page and its CSS, with a :root setup that I reused in the other sections.
- I built the breakpoints and pet cards, and asked AI to help me with the filters to make them work. Then I finished the content on each page (adopt and profile) and went back to the CSS to fix the styles for each page and the nav.

## Challenges and how I fixed them

- At one point I had a duplicate header in adopt.html and a missing <body> in profile.html. I found both with the HTML validator.
- Making the pet photos into circles with an SVG clipPath: after discussing it in class with Adam, I used his SVG idea to make my design work.

## How I used past feedback
Max width on the site
Matching opening and closing tags / using the HTML validator
More than one skip link, and styling them with a background
All media queries together after the mobile styles, using min-width
<picture> with min-width media and the smallest image on the <img>

## Use of AI

What it did: checked the code against my past feedback, ran the W3C validator, listed where comments were missing, and gave me this README structure with the asset and build facts filled in. I wrote the comments and the process, challenges and learning sections myself.

## Assets and resources

- **Font:** Inter — Google Fonts (SIL Open Font License)
- **Logo and icons** (bones, paws, heart, search, arrows, check, share, menu): Pexels, exported from my Figma file
- **Close icon:** simple SVG made for this project -
- **Photos:** Unsplash / Pexels + photographer if required
- **Frameworks / libraries:** none (plain HTML and CSS, no JavaScript)
- **Tools:** VS Code, Figma, GitHub, axe-core (accessibility check)
