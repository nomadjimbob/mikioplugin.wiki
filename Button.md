![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/buttons.png)

Adds buttons to your DokuWiki pages that can also be links using the [URL common attribute](Common-Attributes#url).

## Example Syntax
```
<button primary>Primary</button>
<button secondary>Secondary</button>
<button success>Success</button>
<button danger>Danger</button>
<button warning>Warning</button>
<button info>Info</button>
<button light>Light</button>
<button dark>Dark</button>
<button link>Link</button>
```

### Outline
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/button_outline.png)

```
<button outline-primary>Primary</button>
<button outline-secondary>Secondary</button>
<button outline-success>Success</button>
<button outline-danger>Danger</button>
<button outline-warning>Warning</button>
<button outline-info>Info</button>
<button outline-light>Light</button>
<button outline-dark>Dark</button>
```

### Sizes
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/button_large.png)
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/button_small.png)

```
<button large primary>Large button</button>
<button large secondary>Large button</button>

<button small primary>Small button</button>
<button small secondary>Small button</button>
```

### Block
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/button_block.png)

```
<button block primary>Block level button</button>
<button block secondary>Block level button</button>
```

### States
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/button_active.png)
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/button_disabled.png)

```
<button active primary url="https://github.com/">Primary link</button>
<button active secondary url="https://github.com/">Link</button>

<button disabled primary url="https://github.com/">Primary link</button>
<button disabled secondary url="https://github.com/">Link</button>
```

## Attributes
**block**: Sets the button to be block level (full width)\
**small**: Applies a small size format to the button\
**large**: Applies a large size format to the button\
**active**: Applies the active format to the button\
**disabled**: Applies the disabled format to the button. Clicking the button will also be ignored\
\
**collapse-id**: The collapse element to toggle

# Button Groups
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/button_group.png)
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/button_group_vertical.png)

Combines buttons into a non-breaking group

## Example Syntax
```
<button-group>
<button>A button</button>
<button secondary>A button</button>
<button success>A button</button>
</button-group>
```

## Attributes (Button Group)
**small**: Applies a small size format to the button group and its containing buttons\
**large**: Applies a large size format to the button group and its containing buttons\
**vertical**: Displays the button group vertically
