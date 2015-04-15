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

`init()` is called once, when your plugin is created by the user. Use this method to initialize your class members, set basic process settings, add inputs and outputs and add process properties.

**Init members**

If you have private members which need to be initialized, do it here.

```cpp
// init
 _result     = NULL;
```

************************************************************************

**Basic settings**
* setClassName: is used to identify the process at runtime
* setTitle: is presented to the user in ImagePlay, for example in the Process Library
* setCategory: is used to assign your plugin to one of ImagePlay's categories in the Process Library
 * `CATEGORY_UNDEFINED`
 * `CATEGORY_IO`
 * `CATEGORY_CONVERSIONS`
 * `CATEGORY_ARITHMETIC`
 * `CATEGORY_GEOMETRY`
 * `CATEGORY_POINTOPERATIONS`
 * `CATEGORY_LOCALOPERATIONS`
 * `CATEGORY_MORPHOLOGY`
 * `CATEGORY_HISTOGRAM`
 * `CATEGORY_EDGES`
 * `CATEGORY_GRADIENTS`
 * `CATEGORY_FOURIER`
 * `CATEGORY_OBJECTS`
* setOpenCVSupport: define if your process uses OpenCV.
 * `OPENCV_NONE`: the process only provides an own implementation
 * `OPENCV_OPTIONAL`: the user can choose to use either OpenCV or your own implementation
 * `OPENCV_ONLY`: the process only provides a OpenCV implementation
* setDescription: a short description of your algorithm which will be displayed below the process settings
* setKeywords: additional keywords which will be used to find your process in the process library when the user types to filter.

```cpp
// basic settings
setClassName("TutorialAlgorithmPlugin::TutorialAlgorithm");
setTitle("TutorialAlgorithm");
setCategory(IPLProcess::CATEGORY_POINTOPERATIONS);
setOpenCVSupport(IPLOpenCVSupport::OPENCV_NONE);
setDescription("This algorithm shows how to create a simple plugin");
setKeywords("TutorialAlgorithm");
```
************************************************************************

**Inputs and outputs**
A process can have multiple inputs and outputs. Add them here to indicate to the user what type of data your algorithm will take and produce. The input name will be presented to the user.

* addInput: Define as many inputs as your algorithms takes. Inputs can only be connected once.
* addOutput: Define as many output as your algorithms produces. Outputs can only be connected indefinitely.

```cpp
// inputs and outputs
addInput("Image", IPLData::IMAGE_COLOR);
addOutput("Grayscale Image", IPLData::IMAGE_GRAYSCALE);
```

************************************************************************

**Process properties**

```cpp
// properties
addProcessPropertyDouble("factor", "Factor", "", IPL_DOUBLE_SLIDER, 0.2, 0.0, 1.0);
```

************************************************************************

#### 3. Use your plugin in ImagePlay