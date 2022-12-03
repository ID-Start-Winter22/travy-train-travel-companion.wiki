# ⬇️ Installation

Follow the installation steps on [this](https://github.com/ID-Start-Winter22/chat-team-11/wiki/%F0%9F%91%A8%E2%80%8D%F0%9F%92%BB-Install-and-run) Wiki page.

# 🔧 Making changes:

### 1. make sure you have the newest version of the [develop](https://github.com/ID-Start-Winter22/chat-team-11/tree/develop) branch:
```bash
git checkout develop
git pull origin develop
```

### 2. create new branch from develop or set exisiting branch to the newest state of develop:
creating new branch from develop:
```
git checkout develop
git checkout -b {your-branch}
git merge develop
```

or settting existing branch to the newest state of develop:
```
git checkout {your-branch}
git merge develop
```

### 3. adding new features or changes:
```
git add path/to/changed/file/or/filder
git commit -m "{a message explaning the changes}"
git push origin {your-branch}
```

# 📬 Making a Pull Request:
- go to the main page of this repository, and click on ``Pull requests`` >> ``New pull request``
- for the ``base`` branch select ``develop`` and for the ``compare`` branch select ``{your-branch}, then click on ``Create pull request``
- in the description add an explanation what you changed/added
- assign another contributor to review your pull request