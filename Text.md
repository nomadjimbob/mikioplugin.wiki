![](https://raw.githubusercontent.com/nomadjimbob/nomadjimbob/master/wiki/mikioplugin/images/text.png)

Adds customised text to your DokuWiki page.

## Example Syntax
```
<text>The colorful flowers bloomed vibrantly in the lush garden under the warm, golden sun.</text>
```

### Color
![](https://raw.githubusercontent.com/nomadjimbob/nomadjimbob/master/wiki/mikioplugin/images/text_color.png)

```
The colorful flowers bloomed <text color="red">vibrantly in the lush garden</text> under the warm, golden sun.
The colorful flowers bloomed <text color="blue">vibrantly in the lush garden</text> under the warm, golden sun.
The colorful flowers bloomed <text color="#ff0">vibrantly in the lush garden</text> under the warm, golden sun.
The colorful flowers bloomed <text color="#e59c09">vibrantly in the lush garden</text> under the warm, golden sun.
```

### Size
![](https://raw.githubusercontent.com/nomadjimbob/nomadjimbob/master/wiki/mikioplugin/images/text_size.png)

```
<text size=2>The colorful flowers bloomed vibrantly in the lush garden under the warm, golden sun.</text>
<text size=1.5rem>The colorful flowers bloomed vibrantly in the lush garden under the warm, golden sun.</text>
<text size=14px>The colorful flowers bloomed vibrantly in the lush garden under the warm, golden sun.</text>
```

### Weight
![](https://raw.githubusercontent.com/nomadjimbob/nomadjimbob/master/wiki/mikioplugin/images/text_weight.png)

```
<text weight=normal>The colorful flowers bloomed vibrantly in the lush garden under the warm, golden sun.</text>
<text weight=bold>The colorful flowers bloomed vibrantly in the lush garden under the warm, golden sun.</text>
<text weight=bolder>The colorful flowers bloomed vibrantly in the lush garden under the warm, golden sun.</text>
<text weight=500>The colorful flowers bloomed vibrantly in the lush garden under the warm, golden sun.</text>
```

### Line Height
![](https://raw.githubusercontent.com/nomadjimbob/nomadjimbob/master/wiki/mikioplugin/images/text_line_height.png)

```
<text line-height=1>The colorful flowers bloomed vibrantly in the lush garden under the warm, golden sun.</text>
<text line-height=2>The colorful flowers bloomed vibrantly in the lush garden under the warm, golden sun.</text>
```

### Background Color
![](https://raw.githubusercontent.com/nomadjimbob/nomadjimbob/master/wiki/mikioplugin/images/text_background_color.png)

```
The colorful flowers bloomed <text background-color=orange>vibrantly</text> in the lush garden under the warm, golden sun.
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
![](https://raw.githubusercontent.com/nomadjimbob/nomadjimbob/master/wiki/mikioplugin/images/button_group.png)
![](https://raw.githubusercontent.com/nomadjimbob/nomadjimbob/master/wiki/mikioplugin/images/button_group_vertical.png)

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
