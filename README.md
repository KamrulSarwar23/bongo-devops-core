# Task 01: Setup
git config --global user.name "Raihan Islam"
git config --global user.email "raihanroo21@gmail.com"
git init
git add README.md
git commit -m "chore: initial repository setup"

# Task 02: .gitignore
echo ".env" > .gitignore
git add .gitignore
git commit -m "feat: add gitignore to protect sensitive files"

# Task 03: Branching
git checkout -b feature/system-optimization
git add kernel_tuning.txt
git commit -m "feat: add kernel tuning configuration"

# Task 04: Selective Staging
git add web_fix.conf
git commit -m "fix: resolve web server configuration issue"
git add db_fix.conf
git commit -m "fix: resolve database configuration issue"

# Task 05: Remote Connection
git remote add origin https://github.com/Raihanroo/bongo-devops-core.git
git push -u origin main
git push origin feature/system-optimization
