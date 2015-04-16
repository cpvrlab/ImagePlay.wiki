ImagePlay supports loading of additional processes using plugins. Plugins are developed in C++ using the Image Play Library (IPL) and all resources needed are bundled inside the folder `/plugin_development/`

### Tutorial (Windows)
#### 1. Generate plugin files
Start ImagePlay and select Tools -> Generate Plugin Code

![](https://github.com/cpvrlab/ImagePlay/blob/gh-pages/wiki/Plugin_Tutorial_01.png)
************************************************************************

Fill out the form and click [Generate]

![](https://github.com/cpvrlab/ImagePlay/blob/gh-pages/wiki/Plugin_Tutorial_02.png)
************************************************************************

Your freshly genereted plugin will automatically open in Windows Explorer

![](https://github.com/cpvrlab/ImagePlay/blob/gh-pages/wiki/Plugin_Tutorial_03.png)
************************************************************************

#### 2. Write your plugin

Open either the .pro (QtCreator) or the .vcxproj (Visual Studio) project file. A plugin project only contains one header file which will hold your whole plugin implementation.

The structure of your plugin file is as follows:

```cpp
<HEADER INCLUDES>
class TutorialAlgorithmPlugin : public QObject, PluginInterface
{
    <BASIC PLUGIN FUNCTIONALITY>
    class TutorialAlgorithm : public IPLClonableProcess<TutorialAlgorithm>
    {
        void init()
        {
            <CODE FOR INITIALIZING THE PLUGIN PROCESS>
        }

        void destroy()
        {
            <CODE FOR DEINITIALIZING THE PLUGIN PROCESS>
        }

        bool processInputData(IPLImage*, int, bool)
        {
            <YOUR IMAGE PROCESSING ALGORITHM>
        }

        IPLData* getResultData(int)
        {
            <RETURNING YOUR RESULT>
        }
    };
};
```

************************************************************************

`destroy()` is called once whenever the process is deleted or the application quits.
If you have private members which need to be deleted do it here.

```cpp
delete _result;
```

************************************************************************

#### 3. Use your plugin in ImagePlay