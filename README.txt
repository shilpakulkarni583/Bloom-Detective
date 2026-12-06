Bloom Detective: installable web app (PWA)

1. Upload ALL files and the icons folder, keeping this structure, to a free HTTPS host
   (Netlify Drop, GitHub Pages, or Cloudflare Pages). index.html must stay at the top level.
2. Open the live https:// address on a phone or computer.
3. Install it:
   - Android / Chrome / Edge: use the Install button or menu > Install app / Add to Home screen.
   - iPhone / Safari: Share > Add to Home Screen.
4. After the first visit it also works offline.

Notes: installing and offline use only work from an https:// address (or localhost), not by
double-clicking index.html. To publish an update, change CACHE='bloom-detective-v1' in sw.js
to v2, v3, etc. so installed copies refresh.
