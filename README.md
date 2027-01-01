# My Beat of Life

This is a Jekyll site based on the Urban theme. The published site is at
https://ganeshhalthota.github.io/my-beat-of-life/.

## Run locally

Install Ruby, Bundler, and Python 3, then install the locked Ruby dependencies:

```sh
bundle install
```

Start the local site with:

```sh
./scripts/serve-local
```

Open http://127.0.0.1:8000/. Set `PORT` to use a different port. The script
builds the Jekyll site with a local root path so its styles and links resolve
correctly, then serves the generated `_site` directory.
