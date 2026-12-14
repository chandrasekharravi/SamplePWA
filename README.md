# Black PWA Demo

A minimal, offline-capable PWA with a black background, three illustrations, and two pages. Clicking **Go to Page 2** displays a JavaScript alert, then navigates to page 2.

## Deploy to GitHub Pages

1. Create a public GitHub repository.
2. Upload all files and the `images` folder to the repository root.
3. Go to **Settings > Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**; select `main` and `/ (root)`, then save.
5. Visit `https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/` after deployment.

The relative asset paths and service-worker scope work under GitHub Pages project URLs. To test locally, serve the folder with `python3 -m http.server 8000` and open `http://localhost:8000`.

Note: SVG app icons are supported by some browsers, but for broad installability (especially iOS), add 192x192 and 512x512 PNG icons and an `apple-touch-icon` PNG.
