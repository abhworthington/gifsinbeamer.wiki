**If you'd like to see a presentation with all the steps (as well as some demonstration), [click here] (https://github.com/abhworthington/gifsinbeamer/blob/master/gifsinbeamer.pdf). (It's more conversational, but may be helpful. [The TeX code](https://github.com/abhworthington/gifsinbeamer/blob/master/gifsinbeamer.tex) and all resources are also available [in the repo](https://github.com/abhworthington/gifsinbeamer).) If you want to add GIFs to a beamer presentation (or a LaTeX document), this repository should be some help. Everything you need is in the "code" tab!**

If you are in a rush, here's the short version: You must convert the GIF to images, then animate them in LaTeX.

To convert your GIF:

In Windows:  
1. [Install ImageMagick](https://www.imagemagick.org/script/binary-releases.php#windows)  
2. Copy your GIF and a premade batch file - [giftopng.bat](https://raw.githubusercontent.com/abhworthington/gifsinbeamer/master/ImageMagickscripts/Windows/giftopng.bat) (right-click and "save as...") - to a working folder  
3. Double-click the .bat file (and move the output as necessary)  
4. Include the images in your LaTeX file using the \animategraphics command.

In OSX, the process is a bit more complex:  
1. [Follow the instructions here](https://github.com/abhworthington/gifsinbeamer/blob/master/ImageMagickscripts/OSX/OSXfirsttime.txt) to install ImageMagick and set the command script for execution.  The .command file referenced in the instructions [can be found here.](https://raw.githubusercontent.com/abhworthington/gifsinbeamer/master/ImageMagickscripts/OSX/giftopng.command) (right-click and "save as...")  
2. Once you've "chmod"-ed the .command file, you can move it (and your GIF) to a working folder.  
3. Double-click the .command file (and move the output as necessary)  
4. Include the images in your LaTeX file using the \animategraphics command.

Once you've converted your GIF, you can animate it. To animate the images (remaking a GIF) in LaTeX/beamer:

* Put \usepackage{animate} in the preamble  
* Use \animategraphics[options]{frames per second}{file name w/o image numbers or suffix}{first frame #}{last frame #} as you would any included image
