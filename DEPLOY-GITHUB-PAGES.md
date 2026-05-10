# Deploy to GitHub Pages — Step-by-Step

Goal: get this preview site live at a public URL like `https://your-username.github.io/wholesale-bullet-slice-co/` so your parents can review it from any device.

**Total time:** ~5 minutes if you already have a GitHub account, ~10 minutes if you need to create one.

---

## Step 1 — Create a GitHub account (skip if you have one)

1. Go to [github.com](https://github.com) and click **Sign up**
2. Pick a username (this becomes part of your URL — pick something professional, e.g. `inmotiondma` or `tim-grooms`)
3. Verify your email

---

## Step 2 — Create a new repository

1. Click the **+** icon in the top-right of GitHub → **New repository**
2. Repository name: `wholesale-bullet-slice-co` (or anything — this becomes the URL slug)
3. Keep it **Public** (required for free GitHub Pages)
4. **Don't** check "Add a README" — we already have one
5. Click **Create repository**

---

## Step 3 — Upload the site files

Easiest path (no command line needed):

1. On the new empty repo page, click **uploading an existing file** (in the "Quick setup" section)
2. Open Finder, navigate to the `Wholesale Bullet Slice Co.` folder
3. **Select all files inside the folder** (Cmd+A) — including the `assets/` and `preview/` subfolders
4. Drag everything onto the GitHub upload page
5. Wait for uploads to finish (~30 seconds)
6. At the bottom of the page, type a commit message like "Initial site preview"
7. Click **Commit changes**

> **Note:** drag the contents of the folder, not the folder itself. The `index.html` needs to be at the repo root, not nested inside `Wholesale Bullet Slice Co./index.html`.

---

## Step 4 — Turn on GitHub Pages

1. In your repo, click **Settings** (top nav)
2. In the left sidebar, click **Pages**
3. Under "Build and deployment," set:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `(root)` → click **Save**
4. Wait ~1-2 minutes for the first deploy
5. Refresh the Pages settings page — you'll see a green box: **"Your site is live at `https://your-username.github.io/wholesale-bullet-slice-co/`"**

That's the URL you send to your parents.

---

## Step 5 — Test it

1. Open the URL on your phone
2. Test the navigation, click into a product, try the cart, try the wholesale form
3. Have your parents open it on their devices

If anything looks broken on a specific page, reload — sometimes GitHub Pages takes a minute on first deploys.

---

## How to update the site after feedback

Every time you change a file locally:

1. Open the repo on GitHub
2. Navigate to the file you changed (e.g., `index.html`)
3. Click the pencil icon (Edit)
4. Paste in the new content
5. Commit at the bottom

Or if you've installed [GitHub Desktop](https://desktop.github.com/) (recommended for easier updates):

1. Clone the repo to your local computer
2. Edit files in the cloned folder
3. Commit + push from GitHub Desktop
4. Site auto-redeploys in 1-2 minutes

---

## Custom domain (optional)

Once approved by parents, you can hook up a real domain like `wholesalebulletslice.co`:

1. Buy the domain from Namecheap, Cloudflare, or wherever
2. In GitHub repo Settings → Pages → **Custom domain**, enter the domain
3. In your domain registrar's DNS settings, add 4 A records pointing to GitHub:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
4. Wait ~1 hour for DNS to propagate
5. Check **Enforce HTTPS** in GitHub Pages settings

---

## Troubleshooting

**"My site isn't showing up"**
- Wait 2-3 minutes after first deploy. GitHub is slow to publish the first time.
- Check that `index.html` is at the repo root (not inside a subfolder).
- Confirm the Pages source is set to `main / (root)`.

**"Images aren't loading"**
- Most product images load from external URLs (cartridgecommander.com CDN). They should work fine. If you see broken images, your parents might need to refresh.
- The logo loads from `assets/logo.png` first, then falls back to a wsimg.com URL. Drop your logo file at `assets/logo.png` in the repo for the local copy.

**"The CSS looks broken"**
- Check that `styles.css` uploaded to the repo root.
- Hard refresh the browser (Cmd+Shift+R on Mac, Ctrl+F5 on Windows).

**"I want to delete the deployed site"**
- Repo Settings → scroll to the bottom → **Delete this repository**

---

## Alternatives to GitHub Pages

If GitHub feels like overkill:

- **Netlify Drop** ([app.netlify.com/drop](https://app.netlify.com/drop)) — drag the folder onto the page, get a public URL in 30 sec, no account needed
- **Cloudflare Pages** — similar, requires a Cloudflare account
- **Vercel** — similar, requires a Vercel account

GitHub Pages wins for free + custom domain support + version history. Netlify wins for sheer speed.
