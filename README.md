# wardat.github.io

Personal academic site of Mohammad Wardat, built with Jekyll and the AcademicPages theme and hosted on GitHub Pages.

## Where to edit

| To change | Edit |
|---|---|
| Sidebar name, title, email, links | `_config.yml`, under `author` |
| Home page | `_pages/about.md` |
| Courses | `_pages/teaching.md` |
| Services | `_pages/services.md` |
| Colors, light and dark | `_sass/_theme.scss`, at the top |
| Handwritten recruiting note | `_pages/about.md`, in the lab card |
| Top menu | `_data/navigation.yml` |

## Add a publication

Copy a file in `_publications/`, rename it, and change `title`, `permalink`, `authors`, `date`, `venue` and `citation`.
Links are optional: `paperurl` (a PDF in `files/`, such as `/files/Paper.pdf`), `doi` (such as `10.1145/3708473`) and `arxiv` (a full address).
