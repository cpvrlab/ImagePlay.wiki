ImagePlay supports loading of additional processes using plugins. Plugins are developed in C++ using the Image Play Library (IPL) and all resources needed are bundled inside the folder /plugin_development/

### Tutorial (Windows)
#### 1. Generate plugin files
1. Start ImagePlay and select Tools -> Generate Plugin Code

![](https://github.com/cpvrlab/ImagePlay/blob/gh-pages/wiki/Plugin_Tutorial_01.png)

2. Fill out the form and click [Generate]

![](https://github.com/cpvrlab/ImagePlay/blob/gh-pages/wiki/Plugin_Tutorial_02.png)

3. Your freshly genereted plugin will automatically open in Windows Explorer

![](https://github.com/cpvrlab/ImagePlay/blob/gh-pages/wiki/Plugin_Tutorial_03.png)

#### 2. Write your first plugin

1. Open either the .pro (QtCreator) or the .vcxproj (Visual Studio) project file. A plugin project only contains one header file which will hold your whole plugin implementation.

#### 3. Use your plugin in ImagePlay