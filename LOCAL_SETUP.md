# Local Setup Guide - Ads Dashboard

This guide will help you run the Ads Dashboard codebase on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed:

### 1. Node.js and npm

**Check if installed:**
```bash
node --version
npm --version
```

**If not installed, download and install:**
- **Node.js**: Download from [https://nodejs.org/](https://nodejs.org/)
  - Recommended: LTS version (v18.x or v20.x)
  - This will also install npm automatically

**Verify installation:**
```bash
node --version  # Should show v18.x.x or higher
npm --version   # Should show 9.x.x or higher
```

### 2. Git (Optional - if cloning from repository)
```bash
git --version
```

---

## Step-by-Step Setup Instructions

### Step 1: Navigate to Project Directory

Open your terminal and navigate to the project directory:

```bash
cd /Users/divyanshsrivastava/Downloads/ads-dashboard-main/nextjs-admin
```

Or if you're in a different location:
```bash
cd path/to/ads-dashboard-main/nextjs-admin
```

### Step 2: Setup Assets (If Needed)

The assets folder should already be in `public/assets/`. If it's missing, run:

```bash
npm run setup
```

This script copies assets from the parent directory to `public/assets/`. 

**Note**: If you see an error about missing assets folder, the assets are already set up in `public/assets/` and you can skip this step.

### Step 3: Install Dependencies

Install all required npm packages:

```bash
npm install
```

This will:
- Install Next.js, React, and all other dependencies
- Create a `node_modules/` folder
- May take 1-3 minutes depending on your internet connection

**Expected output:**
```
added 500+ packages, and audited 501 packages in 30s
```

### Step 4: Run Development Server

Start the Next.js development server:

```bash
npm run dev
```

**Expected output:**
```
▲ Next.js 14.x.x
- Local:        http://localhost:3000
- ready started server on 0.0.0.0:3000, url: http://localhost:3000
```

### Step 5: Open in Browser

Open your web browser and navigate to:

```
http://localhost:3000
```

You should see the Ads Dashboard home page!

---

## Quick Start (All Commands at Once)

If you want to run everything in sequence:

```bash
# Navigate to project
cd /Users/divyanshsrivastava/Downloads/ads-dashboard-main/nextjs-admin

# Install dependencies
npm install

# Start development server
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Available Scripts

Once you're in the `nextjs-admin` directory, you can use these npm scripts:

| Command | Description |
|---------|-------------|
| `npm run setup` | Copy assets folder to public directory |
| `npm run dev` | Start development server (port 3000) |
| `npm run build` | Build production-ready application |
| `npm start` | Start production server (after build) |
| `npm run lint` | Run ESLint to check code quality |

---

## Troubleshooting

### Issue 1: "Command not found: node" or "Command not found: npm"

**Solution**: Node.js is not installed or not in your PATH.
- Install Node.js from [https://nodejs.org/](https://nodejs.org/)
- Restart your terminal after installation
- Verify with `node --version`

### Issue 2: "Port 3000 is already in use"

**Solution**: Another application is using port 3000.

**Option A**: Stop the other application
```bash
# Find what's using port 3000 (macOS/Linux)
lsof -ti:3000 | xargs kill -9

# Or use a different port
npm run dev -- -p 3001
```

**Option B**: Use a different port
```bash
PORT=3001 npm run dev
```

### Issue 3: "Module not found" or "Cannot find module"

**Solution**: Dependencies are not installed or corrupted.
```bash
# Remove node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall dependencies
npm install
```

### Issue 4: "MongoDB connection error" in browser console

**Solution**: The MongoDB connection string is hardcoded in API routes. The application should still work, but API calls may fail if:
- MongoDB Atlas cluster is down
- Network connectivity issues
- Credentials have changed

**Note**: The app will still load and display UI, but data operations may not work without a valid MongoDB connection.

### Issue 5: Assets not loading (CSS/JS/images missing)

**Solution**: Assets need to be set up.
```bash
# Run the setup script
npm run setup

# Or manually verify assets exist
ls public/assets/
```

### Issue 6: "EACCES: permission denied"

**Solution**: Permission issues (usually on Linux/macOS).
```bash
# Fix npm permissions (macOS/Linux)
sudo chown -R $(whoami) ~/.npm
sudo chown -R $(whoami) node_modules
```

---

## Development Workflow

### Making Changes

1. **Edit files** in your code editor
2. **Save changes** - Next.js will automatically reload
3. **View changes** in browser (hot reload enabled)

### File Structure to Edit

- **Pages**: `app/[route]/page.js`
- **Components**: `components/[ComponentName].js`
- **API Routes**: `app/api/[route]/route.js`
- **Styles**: `styles/[filename].css`

### Stopping the Server

Press `Ctrl + C` in the terminal to stop the development server.

---

## Production Build

To create a production build:

```bash
# Build the application
npm run build

# Start production server
npm start
```

The production build will be optimized and minified for better performance.

---

## Environment Variables (Optional)

Currently, MongoDB connection is hardcoded. For better security, you can create a `.env.local` file:

```bash
# Create .env.local file
touch .env.local
```

Add to `.env.local`:
```
MONGODB_URI=your_mongodb_connection_string
DB_NAME=dashboard
```

Then update API routes to use:
```javascript
const MONGODB_URI = process.env.MONGODB_URI || "fallback_uri";
```

**Note**: Add `.env.local` to `.gitignore` to avoid committing secrets.

---

## System Requirements

- **Node.js**: v18.x or higher (LTS recommended)
- **npm**: v9.x or higher (comes with Node.js)
- **Operating System**: macOS, Linux, or Windows
- **RAM**: Minimum 4GB (8GB recommended)
- **Disk Space**: ~500MB for node_modules

---

## Next Steps

After successfully running the application:

1. ✅ Explore the dashboard at http://localhost:3000
2. ✅ Check out different pages (Campaigns, Clients, etc.)
3. ✅ Review the [ARCHITECTURE.md](./ARCHITECTURE.md) for codebase structure
4. ✅ Read [README.md](./nextjs-admin/README.md) for project details

---

## Getting Help

If you encounter issues:

1. Check the **Troubleshooting** section above
2. Verify all prerequisites are installed
3. Check the browser console for errors (F12)
4. Check the terminal for error messages
5. Review Next.js documentation: [https://nextjs.org/docs](https://nextjs.org/docs)

---

## Summary

```bash
# Complete setup in 3 commands:
cd /Users/divyanshsrivastava/Downloads/ads-dashboard-main/nextjs-admin
npm install
npm run dev
```

Then open **http://localhost:3000** 🚀

---

**Last Updated**: Based on Next.js 14 and current codebase structure

