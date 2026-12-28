# Saaz Ghar

A walk-in 3D shop of instruments to play, in one page. `index.html` is the page and `shop3d.js` is the shop.

## Publish

Vercel hosts this from the `live` branch. Work goes on `main`, which publishes nothing. To publish, merge `main` into `live` and push:

```
git switch live && git merge --no-ff main && git push && git switch main
```

Publishing costs nothing, up to 100 deployments a day on Vercel's free plan. While the repository is private, Vercel only deploys a commit whose author is the repository's owner, so make the merge commit as them. The build settings are in `vercel.json`. The old Netlify copy is frozen: `netlify.toml` skips every new build.
