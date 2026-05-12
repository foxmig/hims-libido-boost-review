# Deploy to GitHub + Vercel

## Step 1: Create GitHub Repository

1. Go to https://github.com/new
2. Name it: `hims-affiliate-review` (or any name)
3. Make it Public
4. Click "Create repository"

## Step 2: Upload Files to GitHub

### Option A: Using Git Commands
```bash
cd /root/.openclaw/workspace/hims-affiliate-page

git init
git add .
git commit -m "Initial commit"

# Replace with your GitHub repo URL
git remote add origin https://github.com/YOUR_USERNAME/hims-affiliate-review.git
git branch -M main
git push -u origin main
```

### Option B: Manual Upload
1. Download the files from `/root/.openclaw/workspace/hims-affiliate-page/`
2. Go to your new GitHub repo
3. Click "Add file" → "Upload files"
4. Drag and drop all files
5. Click "Commit changes"

## Step 3: Deploy to Vercel

1. Go to https://vercel.com/new
2. Sign in with GitHub
3. Find and select your `hims-affiliate-review` repo
4. Click "Import"
5. Framework Preset: Select "Other"
6. Click "Deploy"

## Step 4: Get Your Live URL

After deployment, Vercel will give you a URL like:
`https://hims-affiliate-review.vercel.app`

Your page will be live at that URL!

## Step 5: Update Links (Important!)

Edit `index.html` and update these URLs:
- Line 13: `content="https://yoursite.com/images/hims-review-og.jpg"`
- Line 20: `content="https://yoursite.com/images/hims-review-og.jpg"`
- Line 28: `content="https://yoursite.com/images/logo.png"`
- Line 39: `"@id": "https://yoursite.com/libido-boost-for-men"`

Replace with your actual Vercel URL.

## Step 6: Add Your Affiliate Link

Find and replace:
- `https://www.hims.com/` with your actual Hims affiliate link

This appears in 2 places in the HTML.

---

**Done!** Your page will be live on the internet 🚀