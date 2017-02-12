The wiki needs to be written in a certain format in order to convert cleanly to the pretty static pages with mkdocs. The reason for this is mkdocs uses python markdown and github uses github flavoured markdown, so there are some minor issues of formatting that will need to be addressed.

### Headings

The headings (defined by `#`) should follow a natural progression of the hierarchy of the page contents. You cannot have two title headings otherwise they won't show up on the table of contents on the right side of the page

E.G.
```
# Title
## Main heading one
### Sub Heading one
### Sub heading two
## Main heading two
```
etc.

### Links

Links should follow this syntax

```
[Link](path to link)
```
If it is a link to another wiki page it should be a relative path:
```
[First Installation](First-Installation)
```
NOT
```
[First Installation](https://github.com/retropie/retropie-setup/wiki/First-Installation)
```

### Bullets

If you are doing subnests on bullet points you need 4 spaces on the sub bullet, not two more explanation [HERE](https://pythonhosted.org/Markdown/#differences):

```
- Bullet one
    - Bullet sub
````
It should render like this:

- Bullet one
    - Bullet sub

This is a comment:

[I CAN WRITE WHATEVER I WANT HERE!]: #
