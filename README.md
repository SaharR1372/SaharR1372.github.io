# saharr1372.github.io

Personal site of Sahar Rahimi Malakshan, published at <https://saharr1372.github.io>.
It is a small Jekyll site with no theme: GitHub Pages rebuilds it on every push to `master`.

## Where to change things

| To change | Edit |
| --- | --- |
| News items | `_data/news.yml` (newest first; the home page shows the first four) |
| Publications | `_data/publications.yml` (`selected: true` puts a paper on the home page and CV) |
| Experience | `_data/experience.yml` |
| Education | `_data/education.yml` |
| Skills on the CV page | `_data/skills.yml` |
| Projects and their screenshots | `_data/projects.yml`, images in `images/` (1280x720) |
| Home page introduction | `index.html` |
| Name, tagline, emails, links, "open to roles" badge | `_config.yml` |
| Resume PDF | replace `files/Sahar-Rahimi-resume.pdf` (keep the file name) |
| Profile photo | replace `images/profile.jpg` (square) |
| Colours and fonts | the variables at the top of `assets/css/site.css` |
| Menu | `_data/navigation.yml` |

## Preview locally

```sh
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000>. This needs Ruby 2.7 or newer.
