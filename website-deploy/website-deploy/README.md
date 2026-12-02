# Automated Website Deployment with GitHub Actions

Every push to `main` automatically deploys the contents of `site/` to GitHub Pages.

## Setup (one time)

1. Create a new GitHub repo and push this folder to it:
   ```bash
   git init && git add . && git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
2. In the repo go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
3. Open the **Actions** tab, watch the workflow run. Your site will be live at
   `https://<you>.github.io/<repo>/`.

## How it works

| Step | What happens |
|------|--------------|
| Trigger | Push to `main` (or manual "Run workflow") |
| `build` job | Checks out code, sanity-checks files, uploads `site/` as a Pages artifact |
| `deploy` job | Publishes the artifact to GitHub Pages and prints the live URL |

## Customising

- **Build step (React/Vite/Next export):** uncomment the Node block in `deploy.yml` and change `path: ./site` to `./dist` (or `./out`).
- **Custom domain:** add a `CNAME` file inside `site/` and set the domain under Settings → Pages.

## Alternative: deploy to your own server via SSH

Add repo secrets `SSH_HOST`, `SSH_USER`, `SSH_KEY`, then use a job like:

```yaml
  deploy-ssh:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Rsync to server
        run: |
          mkdir -p ~/.ssh
          echo "${{ secrets.SSH_KEY }}" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519
          ssh-keyscan -H "${{ secrets.SSH_HOST }}" >> ~/.ssh/known_hosts
          rsync -avz --delete site/ ${{ secrets.SSH_USER }}@${{ secrets.SSH_HOST }}:/var/www/html/
```
