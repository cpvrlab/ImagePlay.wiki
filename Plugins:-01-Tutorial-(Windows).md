#### 1. Generate plugin files
Before starting, make sure that the paths to `/plugin_development/` and `/plugins/` are set correctly and are writable (File -> Settings)

Then select Tools -> Generate Plugin Code

![](https://github.com/cpvrlab/ImagePlay/blob/gh-pages/wiki/Plugin_Tutorial_01.png)
************************************************************************

Fill out the form and click [Generate]

![](https://github.com/cpvrlab/ImagePlay/blob/gh-pages/wiki/Plugin_Tutorial_02.png)
************************************************************************

Your freshly genereted plugin will automatically open in Windows Explorer

![](https://github.com/cpvrlab/ImagePlay/blob/gh-pages/wiki/Plugin_Tutorial_03.png)
************************************************************************

#### 2. Write your plugin

Open either the .pro (QtCreator) or .vcjproj (Visual Studio) project file. A plugin project contains the following files:
* **plugin.cpp** registers your algorithm to the plugin
* **PluginName.h** header and meta information of your algorithm
* **PluginName.cpp** implementation of your algorithm

The structure of your plugin implementation file is as follows:

```cpp
#include "PluginName.h"

void PluginName::init()
{
	<CODE FOR INITIALIZING THE PLUGIN PROCESS>
}

void PluginName::destroy()
{
	<CODE FOR DEINITIALIZING THE PLUGIN PROCESS>
}

bool PluginName::processInputData(IPLImage*, int, bool)
{
	<YOUR IMAGE PROCESSING ALGORITHM>
}

IPLData* PluginName::getResultData(int)
{
	<RETURNING YOUR RESULT>
}
```

For details on how to implement those methods see:
* [Plugins: Init](https://github.com/cpvrlab/ImagePlay/wiki/Plugins:-02-Init)
* [Plugins: Destroy](https://github.com/cpvrlab/ImagePlay/wiki/Plugins:-03-Destroy)
* [Plugins: Process Input Data](https://github.com/cpvrlab/ImagePlay/wiki/Plugins:-04-Process-Input-Data)
* [Plugins: Get Result Data](https://github.com/cpvrlab/ImagePlay/wiki/Plugins:-05-Get-Result-Data)

************************************************************************

#### 3. Use your plugin in ImagePlay
When compiling, your plugin is automatically copied to ```/plugins/PluginName.dll```.

In the "Plugin" category of the process library, choose [Reload Plugins].
![](https://github.com/cpvrlab/ImagePlay/blob/gh-pages/wiki/Plugin_Tutorial_04.png)

**Warning: reloading of plugins can still be unstable, make sure to save your progress regularly...**