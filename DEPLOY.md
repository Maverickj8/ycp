# Deploying YCP Website to Vercel

## Method 1: Using Vercel CLI (Recommended)

1. **Login to Vercel:**
   ```bash
   npx vercel login
   ```
   This will open your browser to authenticate with Vercel.

2. **Deploy the website:**
   ```bash
   npx vercel
   ```
   
   When prompted:
   - **Set up and deploy?** → Type `Y` and press Enter
   - **Which scope?** → Select your account
   - **Link to existing project?** → Type `N` (for new project)
   - **Project name?** → Press Enter for default or type a custom name (e.g., `ycp-website`)
   - **Directory?** → Press Enter (current directory is fine)
   - **Override settings?** → Press Enter (use defaults)

3. **Your website will be deployed!** You'll get a URL like:
   - `https://ycp-website.vercel.app`
   - `https://ycp-website-[your-username].vercel.app`

4. **For production deployment:**
   ```bash
   npx vercel --prod
   ```

## Method 2: Using Vercel Web Interface (Easiest)

1. **Go to [vercel.com](https://vercel.com)** and sign up/login

2. **Click "Add New Project"**

3. **Import your project:**
   - Option A: Connect to GitHub (if you push your code to GitHub)
   - Option B: Use Vercel CLI (see Method 1)

4. **Or use Drag & Drop:**
   - Go to [vercel.com/new](https://vercel.com/new)
   - Drag and drop your entire `YCP` folder
   - Vercel will automatically deploy it

## Method 3: Using GitHub (Best for Collaboration)

1. **Create a GitHub repository:**
   - Go to [github.com](https://github.com) and create a new repository
   - Name it `ycp-website` or similar

2. **Push your code to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/ycp-website.git
   git push -u origin main
   ```

3. **Connect to Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Click "Add New Project"
   - Import your GitHub repository
   - Vercel will auto-deploy on every push

## Sharing with Your Client

Once deployed, you'll get:
- **Production URL**: `https://your-project.vercel.app`
- **Preview URLs**: For each deployment

You can share these URLs directly with your client!

## Custom Domain (Optional)

1. Go to your project on Vercel dashboard
2. Click "Settings" → "Domains"
3. Add your custom domain (e.g., `ycp.org`)
4. Follow the DNS configuration instructions

## Notes

- Vercel is **free** for personal projects
- Automatic HTTPS
- Global CDN
- Automatic deployments on git push (if using GitHub)
- Preview deployments for every commit

