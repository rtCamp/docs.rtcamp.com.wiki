Welcome to the docs.rtcamp.com wiki!


Random commands

```bash
find content -name "*.markdown" -type f -exec sed -i -e $'s/author:\ /author:\\\n- /g' '{}' \;

git diff -U0 | grep '^[+-]' | grep -Ev '^(--- a/|\+\+\+ b/)'

grep -lr "http://" . | xargs sed -i -e 's/http:\/\//https:\/\//g'
```