# Home Inventory — publishing instructions

1. Review the privacy policy against the actual app before publishing. Exact OAuth scopes, Gmail operations, Drive operations, cloud provider, data sharing, encryption, token storage, retention periods and deletion mechanisms have not been verified. Edit privacy.html to accurately disclose each; do not publish inaccurate promises. The homepage is informational, not the actual application. The developer email is intentionally public.
2. Sign in at https://github.com/new and create a public repository called home-inventory. Do not upload OAuth secrets, tokens, app data or inventory records.
3. Extract the ZIP. Upload index.html, privacy.html, terms.html, style.css, logo.png and .nojekyll to the repository root on main. Commit changes. README.md is optional.
4. Go to repository Settings > Pages. Under Build and deployment choose Deploy from a branch, main, /(root), Save. Open the published URL when GitHub reports deployment complete.
5. In Google Auth Platform > Branding, enter the following (replace USERNAME with your actual GitHub username):
   Homepage: https://USERNAME.github.io/home-inventory/
   Privacy: https://USERNAME.github.io/home-inventory/privacy.html
   Terms: https://USERNAME.github.io/home-inventory/terms.html
   Logo: logo.png (400 x 400 pixels)
   Authorized domain: follow the console's accepted-domain requirements; if it rejects the GitHub Pages domain or requires ownership verification that cannot be completed, use your own verified custom domain or Google's personal-mode option.
6. In Audience, use personal mode if available for your project, or the appropriate external audience/publishing state for your own account. Personal-use apps may be exempt from verification. Testing refresh tokens for Drive/Gmail generally expire after seven days. Publishing does not automatically grant verification. Request only the scopes needed.

References:
https://support.google.com/cloud/answer/13464323
https://developers.google.com/identity/protocols/oauth2/policies
https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
