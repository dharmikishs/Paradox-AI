# Paradox AI - Deployment Guide

A next-generation AI assistant web application.

## 🚨 Important Security Note

**BEFORE DEPLOYING**: Your OpenAI API key is currently hardcoded in `index.html` (line 1378). This is a security risk!

### To Fix:
1. Remove the API key from `index.html`
2. Use Vercel Environment Variables instead
3. Set up a serverless function to handle API calls securely

## Deploy to Vercel

### Option 1: Deploy with Vercel CLI (Recommended)

1. **Install Vercel CLI** (if you haven't already):
   ```bash
   npm install -g vercel
   ```

2. **Navigate to your project directory**:
   ```bash
   cd "C:\Users\dharmik\Desktop\paradox"
   ```

3. **Deploy**:
   ```bash
   vercel
   ```
   
   Follow the prompts:
   - Set up and deploy? **Yes**
   - Which scope? Choose your account
   - Link to existing project? **No**
   - What's your project's name? `paradox-ai` (or your choice)
   - In which directory is your code located? `./`
   - Want to override settings? **No**

4. **Deploy to production**:
   ```bash
   vercel --prod
   ```

### Option 2: Deploy via GitHub

1. **Initialize Git** (if not done):
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. **Push to GitHub**:
   - Create a new repository on GitHub
   - Follow GitHub's instructions to push your code

3. **Connect to Vercel**:
   - Go to [vercel.com](https://vercel.com)
   - Click "Add New Project"
   - Import your GitHub repository
   - Click "Deploy"

## Environment Variables (Recommended for API Keys)

In Vercel Dashboard:
1. Go to your project settings
2. Navigate to "Environment Variables"
3. Add: `OPENAI_API_KEY` with your API key value
4. Update your code to use this environment variable securely

## After Deployment

Your app will be live at: `https://your-project-name.vercel.app`

## Features

- 🧠 AI Chat Interface
- 👁️ Vision Mode (Image Analysis)
- 🌐 Web Search
- 💻 Code Helper
- 🎨 Modern, Responsive UI

## Tech Stack

- HTML5
- CSS3 (Custom Properties, Animations)
- Vanilla JavaScript
- OpenAI API

---

**Made with 🔥 by Paradox AI**

