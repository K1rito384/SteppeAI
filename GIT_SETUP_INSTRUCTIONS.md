# Git Setup Instructions for SteppeAI

I've created a `.gitignore` file for you. Now follow these steps to commit and push all your files to GitHub:

## Steps to Commit and Push:

1. **Open PowerShell or Command Prompt** and navigate to your SteppeAI directory:
   ```powershell
   cd "C:\Users\koish\OneDrive\Рабочий стол\SteppeAI"
   ```

2. **Initialize Git** (if not already done):
   ```bash
   git init
   ```

3. **Add the remote repository**:
   ```bash
   git remote add origin https://github.com/K1rito384/SteppeAI.git
   ```
   (If remote already exists, update it with: `git remote set-url origin https://github.com/K1rito384/SteppeAI.git`)

4. **Add all files**:
   ```bash
   git add .
   ```

5. **Commit the files**:
   ```bash
   git commit -m "Initial commit: Add all SteppeAI project files"
   ```

6. **Set the branch to main**:
   ```bash
   git branch -M main
   ```

7. **Push to GitHub**:
   ```bash
   git push -u origin main
   ```

   You may be prompted for your GitHub username and password/token. If you have 2FA enabled, use a Personal Access Token instead of your password.

## Alternative: Use the Batch Script

I've also created `setup-git.bat` in your workspace. You can simply double-click it or run it from the command line - it will do all the above steps automatically.

## Note

The `.gitignore` file I created will exclude:
- `desktop.ini` (Windows system file)
- IDE files (`.vscode/`, `.idea/`)
- Temporary files
- Other system files

All your project folders (administration, business, custdev, marketing, product, sells, team) will be included in the commit.

