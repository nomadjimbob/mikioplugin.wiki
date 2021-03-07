![](https://raw.githubusercontent.com/nomadjimbob/nomadjimbob/master/wiki/mikioplugin/images/carousel.png)

The accordion element allows you to group information for the user, allowing to show and hide the contents of each accordion item.

By default, accordion items are collapsed. You can use the `show` attribute to default the accordion item to be expanded.

## Example Syntax
```
<carousel>
<carousel-item image=":wiki:pexels-photo-1103970.jpeg" title="Slide 1 title" text="this is some text" url="http://github.com">
<carousel-item image=":wiki:pexels-photo-1453423.jpeg" title="Slide 2 title" text="the text">
</carousel>
```

## Attributes (Carousel)
**controls**: True or false to show the left/right controls (default is true)\
**indicators**: True or false to show the slide indicators (default is true)\
**start**: Automatically start the carousel transitions\
**slide**: Use the sliding effect when transitioning between slides\
**fade**: Use the fade effect when transitioning between slides

## Attributes (Carousel Item)
**background-color**: The slides background color. Can be in the format of `HEX` or `RGBA`\
**delay**: Seconds before automatically transitioning to the next slide (default is 5 seconds)\
**image**: The slides background image\
**placeholder-text**: The text to display on the slides background. This is ignored when the `image` attribute is used\
**title**: Title text displayed on the slide\
**text**: Slide text displayed on the slide\
**url**: The URL to open when the user clicks on the slide
