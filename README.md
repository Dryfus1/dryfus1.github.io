# Static pages

Each folder is an independent page, served by GitHub Pages at
`https://dryfus1.github.io/<folder>/`. There is no build step and no home page.

Everything in this repository is public.

## Update a page

Edit `<folder>/index.html`, then:

```sh
git add <folder>
git commit -m "Update <folder>"
git push
```

## Add a page

Create a new folder containing an `index.html`, then:

```sh
git add <folder>
git commit -m "Add <folder>"
git push
```

Use lowercase folder names without spaces. Changes are usually live within a few minutes.
