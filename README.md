# anthonyhle.com

Personal academic website. GitHub Pages builds it with Jekyll on every push to `main`; there is no local build step.

## Updating content

| To change | Edit |
| --- | --- |
| Bio and home page | `index.md` |
| Publications | `_data/publications.yml`, with the PDF in `assets/papers/` and a thumbnail in `assets/img/publications/` |
| Projects | `_data/projects.yml`, with an image in `assets/img/projects/` |
| CV page | `_data/cv.yml` |
| CV PDF | Replace `assets/cv/Le_CV.pdf`, keeping the same name so links never change |
| Navigation, social links | `_config.yml` |
| Styling | `assets/css/style.css` |

Files are named `year-firstauthor-topic`. Keep images around 500 to 700 px wide, for example:

    magick figure.png -resize "720x>" -quality 84 figure.webp

`_src/cv.tex` is the LaTeX CV source; it is not published on the site.

## Previewing locally (optional)

With Ruby installed: `gem install jekyll`, then `jekyll serve` and open http://localhost:4000.
