# internship-git-practice
set -e
read -r -p "vivek4848: " name
read -r -p "Your role: " role

gh repo create ase-internship-git-practice --private --clone
cd ase-internship-git-practice

printf '.env\nnode_modules/\n__pycache__/\n*.log\n' > .gitignore
echo 'API_KEY=secret123' > .env
printf '# ase-internship-git-practice\n\n- **vivek4848:** %s\n- **Role:** %s\n' "$name" "$role" > README.md

git add .gitignore README.md
git commit -m "Add README and .gitignore"
git push -u origin HEAD
git status --ignored
