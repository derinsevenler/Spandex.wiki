O_o WELCOME TO SPANDEX >.>  

The goal of the this document is to get you set up with the development environment, so you can use and make changes to the SPANDEX code. Hooray!

1. Install ImageJ 1.46 on your computer. This is the version of ImageJ that we use with MicroManager2.0, so you should install this version also, for testing and compiling. Download the appropriate version [for Windows (32-bit)](http://imagej.net/download/win32/ij146-jdk6-setup.exe), [for Windows (64-bit)](http://imagej.net/download/win32/ij146-jdk6-64bit-setup.exe) (let me know if these links don't work).

2. Get the repository on your computer. You should use Github Desktop unless you are a Git genius. Go to the [project homepage](https://github.com/derinsevenler/spandex) - click the big green button on the right 'Clone or Download' and click 'Open in Desktop'.

3. Try compiling the Java plugins using ImageJ's built-in compiler. Open ImageJ, go to Plugins > 'Compile and Run' and select one of the .java files in the '/Spandex/Particle detection plugins'. If it works, it will create a .class file in that directory. ImageJ might give you an error because it wants to run the plugin, but it might not have automatically copied the .class file into it's 'plugins' directory. So, copy the .class file over manually (e.g. into C:\Program Files\ImageJ\plugins, or wherever you've installed it) and refresh ImageJ with 'Help' > 'Refresh Menus'. Now, the plugin (e.g. Spandex Stack or Spandex Flicker or whatever) will be available in the 'Plugins' dropdown menu.

4. Congrats! You compiled the plugin! Try using it on some image data and see how it does.

