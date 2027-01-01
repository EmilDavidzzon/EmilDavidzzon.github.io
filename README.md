# emildavidzzon.github.io

My portfolio site: projects, experience and CV. Live at https://emildavidzzon.github.io

Plain HTML and CSS in `index.html`, served by GitHub Pages. No framework and no build step: edit the file and push.

- `router.js` is the trained router from [Emil.ai](https://github.com/EmilDavidzzon/emil-ai) (feature extraction, classifier and weights), bundled for the browser. The demo at the top of the page runs it locally; nothing typed there is sent anywhere. To update it after retraining, bundle the Emil.ai router again with esbuild (`--format=iife --global-name=EmilRouter`) exposing `routeMessage(text)`.
- `Emil_Fekete_Davidsson_CV.pdf` is the public copy of my CV, without my phone number. Replace it to update the CV.
- `og.png` is the preview image shown when the link is shared.
- Fonts (Schibsted Grotesk, Newsreader) are self-hosted under the SIL Open Font License; see `fonts/`.
