# internship-git-practice

Run the following commands in your terminal (Git Bash) to set up the repository locally:

```bash
set -e
name="Vivek"
role="Associate Software Engineer"

gh repo create internship-git-practice --private --clone
cd internship-git-practice

printf ".env\nnode_modules/\n__pycache__/\n*.log\n" > .gitignore
echo 'API_KEY=secret123' > .env
printf "# internship-git-practice\n\n- Name: %s\n- Role: %s\n" "$name" "$role" > README.md

git add .gitignore README.md
git commit -m "Add README and gitignore"
git push -u origin HEAD
git status --ignored
