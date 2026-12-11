# ptahsohn.github.io

Personal site for Peterson Kamiri, served by GitHub Pages at https://ptahsohn.github.io.

## How it's built

Plain Jekyll, built by GitHub Pages on every push to `main`. No local build is required.

| File | What to edit |
|------|--------------|
| `index.html` | About text and page layout |
| `_data/projects.yml` | **Add a project here** (copy a block, newest first) |
| `_data/experience.yml` | Roles and highlights |
| `_data/credentials.yml` | Certifications, education, learning themes |
| `assets/css/style.css` | Styling (light and dark mode) |

## Adding a project

```yaml
- name: my-new-repo
  summary: One sentence on what it does and why it matters.
  repo: my-new-repo          # github.com/ptahsohn/my-new-repo
  link: https://...          # optional demo or write-up
  tags: [Python, RAG]
  status: In progress
```

Commit and push; the site updates in about a minute.

## Preview locally (optional)

```bash
gem install bundler jekyll
jekyll serve
# open http://localhost:4000
```
