# kulbir-singh-ahluwalia.com

Source for the personal academic website of Kulbir Singh Ahluwalia (Ph.D. student in Computer Science, UIUC), served at https://kulbir-singh-ahluwalia.com/.

It also hosts the archived course website for CS 498 GC Mobile Robotics, Fall 2025, under `cs498gc/fa25/`.

## Build locally

```bash
bundle install
bundle exec jekyll serve
```

GitHub Pages builds and serves the site directly from the `main` branch (legacy Jekyll build with the `github-pages` gem).

The `.github/workflows/cache_control.yml` workflow maintains a separate, generated `gh-pages` mirror. It serializes writes, skips builds whose source commit has fallen behind `main`, and uses normal fast-forward pushes. The mirror's `_headers` file does not set HTTP headers on the live site. Check the public response with `curl -sSI https://kulbir-singh-ahluwalia.com/cs498gc/fa25/slaming_mars.html`.
