# Model Scouting

## Deploy
1. On github.com, create a new repository named `model-scouting`.
2. Choose "uploading an existing file" and drag in everything from the unzipped folder, keeping the `api` folder.
3. On vercel.com, sign in with GitHub, choose Add New > Project, import the repository and click Deploy.
4. In the project, open Storage, create a **Blob** store with **Private** access and connect it to the project.
5. Redeploy from the Deployments tab, then send a test application.

## See applications
Vercel > Storage > your Blob store > `applications/`. Each folder holds the details and three photos.

## Domain
Project Settings > Domains. A free `something.vercel.app` address is included. A custom domain such as `.com` or `.in` must be bought.

## Before going live
- Replace hello@example.com in index.html with your email.
- Add a privacy policy.
- The form has no spam protection yet. Add a rate limit or CAPTCHA.
