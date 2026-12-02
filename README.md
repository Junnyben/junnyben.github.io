# Kenneth Mutauge Portfolio

Responsive static portfolio for GitHub Pages.

## Publish / update
1. Open the `junnyben.github.io` repository.
2. Upload and replace the files in this package at the repository root.
3. Keep the `assets` folder and its contents together. The five featured project images are mapped to the filenames used by `index.html`.
4. Commit the changes to `main`. GitHub Pages will redeploy automatically.

## Add motion videos later
The Motion Design section now has three project cards. When you are ready to add videos, place the MP4 files in `assets/videos/` and replace the placeholder cards in the `#motion` section with video elements, for example:

```html
<video controls playsinline preload="metadata" poster="assets/video-cover.jpg">
  <source src="assets/videos/project-one.mp4" type="video/mp4">
</video>
```

Housecoin and NUTSACK are intentionally not included yet.
