This page details the process of building an extension from source and running it in the NetLogo desktop application. If you have not set up your development environment, refer to [[Environment Setup]] before continuing.

## Copying "Sample"

A good starting point for most extensions is the Sample extension, which can be found at [this link](https://github.com/NetLogo/Sample-Extension). If you are comfortable with Git, you can check out the extension using this link. Otherwise, open the link in your browser, click the green "Code" button, and click "Download ZIP" at the bottom of the popup. You can place the folder at any location of your choosing.

## Building

Once you have acquired the source code for the Sample extension, open a command line and navigate to the Sample extension directory. Run `sbt package`, and the code will be compiled into `sample.jar`, which is all you need to run the extension in NetLogo.

## Running

When authoring an extension, the most reliable way to test it in NetLogo is to place it in the same directory as the model you're using to test it. Extensions in the same directory as a model will always be used first, even if they have the same name as a previously installed or bundled extension. For example, if you have a model saved to your Documents folder, create a folder in Documents called `sample`, and place `sample.jar` inside of this folder. This will allow you to import the extension in that model's Code Tab using the standard notation of `extensions [ sample ]`.

Once you've done this, open the model and run `sample:first-n-integers 5` in the Command Center. If everything worked as expected, you should see `[0 1 2 3 4]` in the output area!