# Installation
These instructions are for setting up the Spandex particle detection plugins and/or particle counting scripts on your computer. 

## Requirements:
* Install [ImageJ](http://imagej.net/Downloads) (I don't recommend FIJI since it doesn't support the JAVA compiler).
* Install the [Fast Filters](http://imagejdocu.tudor.lu/doku.php?id=plugin:filter:fast_filters:start) plugin ([Download](http://imagejdocu.tudor.lu/doku.php?id=plugin:filter:fast_filters:start#usage) and follow installation instructions under 'Usage')
* Download a copy of the most recent Spandex project files (you can download it as a zip file from [here](https://github.com/derinsevenler/Spandex). Unpack it wherever you like.

## Particle Detection Plugins
The particle detection plugins are used to count particles in images, using ImageJ. There are three: 'Spandex Stack' (for z-stack images), 'Spandex Single' (for single images) and 'Spandex Flicker' (for time-series images of nanorods that are flickering).

To install or update any of these:
1. Open ImageJ, and select 'Plugins' > 'Compile and Run...' in the dropdown menu.
2. Select the `.java` file of the plugin you wish to install or update (e.g. '/Path/To/Spandex-master/Particle detection Plugins/'). This will generate a compiled `.class` file in the same directory.
3. Copy the `.class` file into the plugins directory of your ImageJ installation (e.g. '~/ImageJ/plugins/'), 
4. In ImageJ, select 'Help' > 'Refresh Menus'. The plugin should now be visible the 'Plugins' dropdown menu.