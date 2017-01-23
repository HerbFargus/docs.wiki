Update the retropie.wiki submodule with:

```
cd RetroPie-Docs/retropie.wiki
git submodule update
git pull
```
**Copy New Wiki to docs folder:**
```
rm docs/*.md
cp -r retropie.wiki/* docs/
mv Home.md index.md
```
**Commit sources to master (if you wish)**
```
git add .
git commit -m "submodule update"
```

### Deploy Latest Changes:
```
cd RetroPie-Docs
mkdocs gh-deploy
```