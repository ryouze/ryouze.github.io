# ryouze.github.io

[![CD: Deploy website to GitHub Pages](https://github.com/ryouze/ryouze.github.io/actions/workflows/cd-deploy-website.yml/badge.svg)](https://github.com/ryouze/ryouze.github.io/actions/workflows/cd-deploy-website.yml)

A personal website built using [Hugo](https://gohugo.io/), available at [ryouze.net](https://ryouze.net/).

## Build

1. Clone the repository:

   ```sh
   git clone --recurse-submodules https://github.com/ryouze/ryouze.github.io
   ```

2. Change into the project directory:

   ```sh
   cd ryouze.github.io
   ```

3. Build the website:

   ```sh
   hugo --gc --minify
   ```

   - `--gc`: Remove unused cache files (e.g., resized images).
   - `--minify`: Minify HTML, CSS, and JavaScript files.

After a successful build, the generated static files are saved in the `public` directory.

## Development

To create a new post:

```sh
hugo new content posts/title.md
```

> [!NOTE]
> Hugo creates new content as drafts. Set `draft = false` before publishing to ensure the page is included in the CI build.

To start the local Hugo server and preview changes in real time:

```sh
hugo server --buildDrafts
```

## Credits

- [Hugo](https://gohugo.io/)
- [Gokarna](https://github.com/526avijitgupta/gokarna)
