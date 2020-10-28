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

## Shadow
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/button_shadow.png)

Adds a shadow to an element

### Example Syntax
```
<button>No shadow</button>
<button shadow>Normal shadow</button>
<button shadow-lg>Large shadow</button>
<button shadow-sm>Small shadow</button>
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

## Width
![](https://github.com/nomadjimbob/nomadjimbob/raw/master/images/mikioplugin/alert_width_shadow.png)

Sets the width of the element. Sizes can be in `%`, `px`, `rem` or `em`.

### Example Syntax
```
<alert danger width=20em shadow>
  <mikio-icon fa exclamation-triangle>This is a danger alert with a set width and shadow
</alert>
```