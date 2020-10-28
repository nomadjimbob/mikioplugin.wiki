Common Attributes are available on most elements across the Mikio Plugin range.


## Alignment
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/alert_alignment.png)

Aligns an element on the page

### Example Syntax
```
<alert dark align-left width=20em>This is a dark alert aligned left</alert>
<alert dark align-center width=20em>This is a dark alert aligned center</alert>
<alert dark align-right width=20em>This is a dark alert aligned right</alert>
```

## Border
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/box_border.png)

Applies a border to the element.

**border-color**: sets the borders color. Supports CSS based values such as `HEX` and `RGBA`.\
**border-width**: sets the borders width. Supports `px`, `em`, `rem` and `%`. Can also be formatted to support different widths for each side.
**round**: sets the border radius. Supports `px`, `em`, `rem` and `%`.

### Example Syntax
```
<box width=10em text-center border-color=#ffff00>This is some text</box>
<box width=10em text-center border-color=green border-width=10px>This is some text</box>
<box width=10em text-center border-color=green border-width="10px 0 10px 0">This is some text</box>
<box width=10em text-center border-color=rgba(0,0,0,.5) border-width=4px>This is some text</box>
</row>
```

## Border
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/box_border.png)

Applies a border to the element.

**border-color**: sets the borders color. Supports CSS based values such as `HEX` and `RGBA`.\
**border-width**: sets the borders width. Supports `px`, `em`, `rem` and `%`. Can also be formatted to support different widths for each side.

### Example Syntax
```
<box width=10em text-center border-color=#ffff00>This is some text</box>
<box width=10em text-center border-color=green border-width=10px>This is some text</box>
<box width=10em text-center border-color=green border-width="10px 0 10px 0">This is some text</box>
<box width=10em text-center border-color=rgba(0,0,0,.5) border-width=4px>This is some text</box>
</row>
```

## Rounded Corners
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/box_rounded_corner.png)

Adds rounded corners (or border radius) to an element. Supports `px`, `em`, `rem` and `%`.

### Example Syntax
```
<box width=10em round=.25em>{{:badgeduino_002b.jpg?nolink|}}</box>
<box width=10em round=.5em>{{:badgeduino_002b.jpg?nolink|}}</box>
<box width=10em round=40px>{{:badgeduino_002b.jpg?nolink|}}</box>
<box width=10em round=100%>{{:badgeduino_002b.jpg?nolink|}}</box>
```

## Styles
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/alerts.png)

Styles elements using the standard Bootstrap colors. Supports the styles:
  * primary
  * secondary
  * success
  * danger
  * warning
  * info
  * light
  * dark

### Example Syntax
```
<alert>A simple primary alert - check it out!</alert>
<alert secondary>A simple secondary alert - check it out!</alert>
<alert success>A simple success alert - check it out!</alert>
<alert danger>A simple danger alert - check it out!</alert>
<alert warning>A simple warning alert - check it out!</alert>
<alert info>A simple info alert - check it out!</alert>
<alert light>A simple light alert - check it out!</alert>
<alert dark>A simple dark alert - check it out!</alert>
```

## Text Alignment
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/card_text_alignment.png)

Aligns text within an element

### Example Syntax
```
<card title="Special title treatment" width=18em text-left>
With supporting text below as a natural lead-in to additional content.
<button>Go somewhere</button>
</card>

<card title="Special title treatment" width=18em text-center>
With supporting text below as a natural lead-in to additional content.
<button>Go somewhere</button>
</card>

<card title="Special title treatment" width=18em text-right>
With supporting text below as a natural lead-in to additional content.
<button>Go somewhere</button>
</card>
```

## URL
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/button.png)

Some elements support a URL attribute that opens a page when the user clicks.

  * External web pages are required to begin with http:// or https://
  * Wiki pages can be written as the direct namespace
  * Anchors must begin with #

### Example Syntax
```
<button url="http://www.my_anchor.com/">Go to my_anchor</button>
```


## Vertical Alignment
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/vertical_align.png)

Sets the elements vertical alignment

### Example Syntax
```
<box width=10em height=10em border-color=black vertical-align=middle>My text</box>
```

## Width
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/alert_width_shadow.png)

Sets the width of the element. Sizes can be in `%`, `px`, `rem` or `em`.

### Example Syntax
```
<alert danger width=20em shadow>
  <mikio-icon fa exclamation-triangle>This is a danger alert with a set width and shadow
</alert>
```