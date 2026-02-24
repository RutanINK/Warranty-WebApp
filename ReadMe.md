# Polywood Warranty — Netlify Frontend

## Files
- `index.html` — merged Warranty + Rejection app (no Google Apps Script dependency)
- `netlify.toml` — grants camera/microphone permissions via HTTP headers
- `doPost-snippet.js` — paste this into your Apps Script Code.gs

## Setup (do these in order)

### 1. Update Apps Script — add doPost
1. Open your Apps Script project
2. Copy everything from `doPost-snippet.js`
3. Paste it into `Code.gs` right after your existing `doGet()` function
4. Click **Deploy → Manage deployments**
5. Click the pencil (edit) on your existing deployment
6. Change **Version** to "New version"
7. Click **Deploy**
8. Copy the deployment URL — it looks like:
   `https://script.google.com/macros/s/AKfycb.../exec`

### 2. Update index.html
Open `index.html` and find this line near the top of the `<script>` block:

```js
const GAS_URL = 'https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec';
```

Replace `YOUR_DEPLOYMENT_ID` with your actual deployment ID from step 1.

For the **RX campus**, duplicate `index.html` as `rx.html` and change:
```js
const CAMPUS = 'SY';
// to:
const CAMPUS = 'RX';
```

### 3. Push to GitHub
```bash
git init
git add .
git commit -m "Initial deploy"
git remote add origin https://github.com/YOUR_USERNAME/polywood-warranty.git
git push -u origin main
```

### 4. Deploy on Netlify
1. Go to https://netlify.com
2. Click **Add new site → Import an existing project**
3. Connect your GitHub repo
4. Build settings: leave blank (no build command, publish directory is `/`)
5. Click **Deploy site**
6. Your site will be live at e.g. `https://polywood-warranty.netlify.app`

### 5. Share the URL
Send users the Netlify URL directly. Camera will work because:
- The page loads as a top-level document (not inside an iframe)
- `netlify.toml` adds `Permissions-Policy: camera=*` headers

## Updating the app later
Edit files in VSCode → commit → push to GitHub → Netlify auto-deploys in ~30 seconds.

## Campus URLs
- SY: `https://your-site.netlify.app/` (index.html, CAMPUS = 'SY')
- RX: `https://your-site.netlify.app/rx.html` (CAMPUS = 'RX')