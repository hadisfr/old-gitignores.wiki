## How to create

```bash
git clone https://github.com/github/gitignore.git
git filter-branch -f --prune-empty --tree-filter 'mkdir -p old; mv Bancha.gitignore old; mv Global/Quartus2.gitignore old; mv Target3001.gitignore old; mv Tasm.gitignore old; mv webMethods.gitignore old; mv Global/webMethods.gitignore old; true' @ &> /dev/null
git filter-branch -f --prune-empty --subdirectory-filter old @ &> /dev/null
```
