Assuming you have an ssh key for the retropie server:

### Generate Docs
```
cd RetroPie-Setup
sudo ./retropie_packages.sh wikidocs
```
### Deploy Docs to Server

```
sudo ./retropie_packages.sh wikidocs upload
```

### PyMarkdown Fix

There is a bug with the python markdown parser where it fails to render single tables. A way to roll back is with pip:

