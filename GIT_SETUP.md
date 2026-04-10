# Git Repository Setup & Deployment Guide

## ✅ Local Repo Status
- **Repository**: Initialized at `F:\ML job\Explainable Machine Learning for...`
- **Branch**: master
- **Initial Commit**: ✅ Complete (5c8186f)
- **Files**: 9 tracked files
- **Status**: Clean working tree

## 📤 Push to Remote Repository

### Option 1: GitHub (Recommended)

#### Step 1: Create a GitHub Repository
1. Go to [github.com/new](https://github.com/new)
2. Enter repository name: `RUL-Prediction-XAI`
3. Add description: `Explainable Machine Learning for Predictive Maintenance`
4. Select "Public" or "Private"
5. Click "Create repository"

#### Step 2: Push to GitHub
```bash
cd "f:\ML job\Explainable Machine Learning for Predictive Maintenance Using Industrial Time-Series Sensor Data"

# Add remote repository
git remote add origin https://github.com/YOUR_USERNAME/RUL-Prediction-XAI.git

# Rename branch if needed (GitHub default is 'main')
git branch -M main

# Push to remote
git push -u origin main
```

#### Step 3: Verify Push
```bash
# Check remote url
git remote -v

# Output should show:
# origin  https://github.com/YOUR_USERNAME/RUL-Prediction-XAI.git (fetch)
# origin  https://github.com/YOUR_USERNAME/RUL-Prediction-XAI.git (push)
```

---

### Option 2: GitLab

#### Step 1: Create GitLab Repository
1. Go to [gitlab.com/projects/new](https://gitlab.com/projects/new)
2. Enter project name: `RUL-Prediction-XAI`
3. Configure visibility and settings
4. Click "Create project"

#### Step 2: Push to GitLab
```bash
cd "f:\ML job\Explainable Machine Learning for Predictive Maintenance Using Industrial Time-Series Sensor Data"

git remote add origin https://gitlab.com/YOUR_USERNAME/RUL-Prediction-XAI.git
git push -u origin master
```

---

### Option 3: Bitbucket

#### Example Command
```bash
git remote add origin https://bitbucket.org/YOUR_USERNAME/rul-prediction-xai.git
git push -u origin master
```

---

## 🔑 Authentication Setup

### Using HTTPS (Token-based)
```bash
# GitHub: Use Personal Access Token (PAT)
# When prompted for password, enter your PAT instead

# Create PAT at: https://github.com/settings/tokens
# Required scopes: repo (full), workflow
```

### Using SSH (Recommended for frequent pushes)
```bash
# 1. Generate SSH key (if not already done)
ssh-keygen -t ed25519 -C "your_email@example.com"

# 2. Add SSH key to GitHub Settings > SSH Keys

# 3. Update remote URL to SSH
git remote set-url origin git@github.com:YOUR_USERNAME/RUL-Prediction-XAI.git

# 4. Test SSH connection
ssh -T git@github.com
```

---

## 📋 Quick Command Reference

```bash
# View remote configuration
git remote -v

# Add new remote
git remote add origin <remote-url>

# Remove remote
git remote remove origin

# Change remote URL
git remote set-url origin <new-url>

# Push current branch
git push -u origin master

# Pull latest changes
git pull origin master

# View commit history
git log --oneline --all

# Create new branch for features
git checkout -b feature/new-feature
git push -u origin feature/new-feature
```

---

## 🗂️ Repository Contents

### Main Files
- **RUL_Prediction_XAI.ipynb** - Complete ML pipeline (40 cells)
- **README.md** - Full project documentation
- **.gitignore** - Ignore patterns (data, venv, etc.)

### Documentation
- **PROJECT_SUMMARY.md** - Technical overview
- **QUICK_START.md** - Getting started guide
- **DELIVERY_SUMMARY.md** - Deliverables checklist
- **ADVANCED_DEPLOYMENT.md** - Production deployment

### Data (Not in Repo)
```
drive-download-20260410T170056Z-3-001/
├── train_FD*.txt    # Training data (4 datasets)
├── test_FD*.txt     # Test data
└── RUL_FD*.txt      # RUL labels
```

---

## 🚀 Next Steps

### After First Push:
1. **Enable GitHub Pages** (if public)
   - Settings → Pages → Select main branch
   - Add documentation website

2. **Set up Continuous Integration** (Optional)
   - Add GitHub Actions workflow
   - Auto-test notebook execution on push

3. **Create Releases**
   ```bash
   git tag -a v1.0.0 -m "Initial release"
   git push origin v1.0.0
   ```

4. **Collaborate**
   - Create branches for new features
   - Submit pull requests for review
   - Use issues for tracking

---

## 📝 Commit Best Practices

### After Making Changes:
```bash
# Check status
git status

# View differences
git diff

# Stage specific files
git add filename.py

# Or stage all changes
git add .

# Commit with descriptive message
git commit -m "Add feature: XYZ functionality"

# Push to remote
git push
```

### Good Commit Messages:
```
✅ Good:
- "Add SHAP explainability analysis"
- "Fix data preprocessing pipeline"
- "Update model performance metrics"

❌ Avoid:
- "changes"
- "fixed bug"
- "update"
```

---

## 🔍 Troubleshooting

### Problem: "fatal: not a git repository"
```bash
# Solution: Initialize git first
cd "path/to/project"
git init
```

### Problem: "Permission denied (publickey)"
```bash
# Solution: Set up SSH correctly
ssh -T git@github.com
# If fails, generate new SSH key
```

### Problem: "Updates were rejected"
```bash
# Solution: Pull before pushing
git pull origin master
git push origin master
```

### Problem: "Large file error"
```bash
# Solution: Use Git LFS for files > 100MB
git lfs install
git lfs track "*.ipynb"
git add .gitattributes
```

---

## 📞 Support

For GitHub:
- Docs: https://docs.github.com/en/get-started
- Help: https://github.com/support

For GitLab:
- Docs: https://docs.gitlab.com/
- Help: https://about.gitlab.com/support/

---

**Status**: Repository ready for remote push
**Last Updated**: April 2026
