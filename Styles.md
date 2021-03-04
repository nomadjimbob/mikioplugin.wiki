You can customise elements in the plugin using seperate `.less` stylesheets in the `styles` directory.

Due to the way that the less compiler works, all the less stylesheets are merged into a single document, starting with any files named `variables.less`, followed by any other files. This allows you to override all the variables within the plugin, while overriding CSS styling.

This means that you may need to use 2 seperate stylesheets in the styles directory, one named `variables.less` and a second named `mystyles.less` in order for the compiled output to be correct for less and CSS overriding.

The custom stylesheet loader also supports searching subdirectories within the `styles` directory.