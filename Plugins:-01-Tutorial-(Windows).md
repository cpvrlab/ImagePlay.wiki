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

For details on how to implement those methods see:
* [Plugins: Init](https://github.com/cpvrlab/ImagePlay/wiki/Plugins:-02-Init)
* [Plugins: Destroy](https://github.com/cpvrlab/ImagePlay/wiki/Plugins:-03-Destroy)
* [Plugins: Process Input Data](https://github.com/cpvrlab/ImagePlay/wiki/Plugins:-04-Process-Input-Data)
* [Plugins: Get Result Data](https://github.com/cpvrlab/ImagePlay/wiki/Plugins:-05-Get-Result-Data)

************************************************************************

#### 3. Use your plugin in ImagePlay
When compiling, your plugin is automatically copied as '''PluginName.dll``` in the ```/plugins/``` folder.

ImagePlay loads your plugin upon starting and adds it to the Process Library. You can find it either in its assigned category (```setCategory()```) or inside the Plugins tab.

![](https://github.com/cpvrlab/ImagePlay/blob/gh-pages/wiki/Plugin_Tutorial_04.png)

**Warning: dynamic reloading of plugins currently does not work properly. Please close and reopen ImagePlay after recompiling your plugin as of now...**