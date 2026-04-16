# GoodStartup Taiwan Construction Pulse - GitHub Pages Package

This package is prepared for direct deployment to GitHub Pages.

## Included files
- `index.html` - deploy-ready entry file
- `.nojekyll` - prevents GitHub Pages from running Jekyll processing

## Security status
- No API keys, access tokens, or secret strings are embedded in this package.
- The basemaps were converted to token-free public tile services so the site can be published without exposing credentials.
- If you later switch to any provider that requires authentication, do **not** commit secret tokens to the repository.

## Fastest deployment
1. Create a new GitHub repository.
2. Upload `index.html` and `.nojekyll` to the repository root.
3. In GitHub, open **Settings -> Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select your branch (usually `main`) and folder **/(root)**, then save.
6. Wait for the deployment to finish, then open the published URL.

## Notes
- The page is a static HTML dashboard and does not require a build step.
- The site loads external JavaScript, CSS, glyph, and public basemap tile services.
- If you later want a custom domain, configure it in **Settings -> Pages** after the first successful deployment.
