# Saaz Ghar

A walk-in 3D shop of instruments to play, in one page. `index.html` is the page and `shop3d.js` is the shop.

## Publish

Netlify hosts this from the `live` branch. Work goes on `main`, which publishes nothing. To publish, merge `main` into `live` and push:

```
git switch live && git merge --no-ff main && git push && git switch main
```

Each publish uses 15 of the 300 free monthly Netlify credits shared by all the sites, so save up small changes. While the repository is private, Netlify only builds a commit whose author it recognises, so make the merge commit as the repository's owner.
