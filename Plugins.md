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
All variables which can be changed by the user must be added as process property which then automatically generates GUI elements. Changing the GUI elements automatically requests the execution of your algorithm and presents the results to the user.

A process property is a combination of data type and widget type. Use the following methods to add different data types:
* addProcessPropertyInt
* addProcessPropertyUnsignedInt
* addProcessPropertyDouble
* addProcessPropertyFloat
* addProcessPropertyBool
* addProcessPropertyString
* addProcessPropertyVectorInt
* addProcessPropertyColor
* addProcessPropertyPoint
* getProcessPropertyInt
* getProcessPropertyUnsignedInt
* getProcessPropertyDouble
* getProcessPropertyFloat
* getProcessPropertyBool
* getProcessPropertyString
* getProcessPropertyVectorInt
* getProcessPropertyColor
* getProcessPropertyPoint

Use the following widget types to define how the property can be changed by the user:
* `IPL_WIDGET_HIDDEN`
* `IPL_WIDGET_CHECKBOXES`
* `IPL_WIDGET_RADIOBUTTONS`
* `IPL_WIDGET_COMBOBOX`
* `IPL_WIDGET_SLIDER`
* `IPL_WIDGET_SPINNER`
* `IPL_WIDGET_SLIDER_ODD`
* `IPL_WIDGET_SLIDER_EVEN`
* `IPL_WIDGET_TEXTFIELD`
* `IPL_WIDGET_LABEL`
* `IPL_WIDGET_TITLE`
* `IPL_WIDGET_FILE_OPEN`
* `IPL_WIDGET_FILE_SAVE`
* `IPL_WIDGET_FOLDER`
* `IPL_WIDGET_KERNEL`
* `IPL_WIDGET_BINARY_MORPHOLOGY`
* `IPL_WIDGET_BINARY_MORPHOLOGY_TRISTATE`
* `IPL_WIDGET_GRAYSCALE_MORPHOLOGY`
* `IPL_WIDGET_COLOR_RGB`
* `IPL_WIDGET_COLOR_HSL`
* `IPL_WIDGET_COLOR_HSV`
* `IPL_WIDGET_POINT`
* `IPL_WIDGET_BUTTON`

```cpp
// properties
addProcessPropertyDouble("threshold", "Threshold", "0.0 < threshold < 1.0", 0.5, IPL_WIDGET_SLIDER, 0.0, 1.0);
```

************************************************************************

`destroy()` is called once whenever the process is deleted or the application quits.
If you have private members which need to be deleted do it here.

```cpp
delete _result;
```

************************************************************************

`processInputData()` is called when either the process properties or the input data for your algorithm have changed by user interaction or any preceding process items. This is the place where you do the heavy lifting.

#### Basic concept for image processing algorithms

Delete the previous result data in order to prevent memory leaks and create a new instance for saving your algorithm's result.
```cpp
// delete previous result
delete _result;
_result = new IPLImage( image->type(), width, height );
```

Get the process properties which you have defined before in `init()`

```cpp
// get properties
float threshold = getProcessPropertyDouble("threshold");
```

Iterate over image planes (input channels). OpenMP can be used to distribute the processing of each plane to a different thread, which results in much faster processing on muticore CPUs.

```cpp
#pragma omp parallel for
for(int planeNr=0; planeNr < nrOfPlanes; planeNr++)
```

Iterate over pixel rows and columns

```cpp
for(int y=0; y<height; y++)
    for(int x=0; x<width; x++)
```

Access input pixels

```cpp
input->plane(planeNr)->p(x, y);  // fast, unchecked
input->plane(planeNr)->cp(x, y); // zero for invalid coordinates
input->plane(planeNr)->bp(x, y); // extend border mode
input->plane(planeNr)->wp(x, y); // wrap border mode
```

Write to output pixels

```cpp
_result->plane(planeNr)->p(x, y) = value;
```

Notify the GUI about your progress between 0 and 100%

```cpp
// progress
notifyProgressEventHandler(100*progress++/maxProgress);
```

************************************************************************
#### 3. Use your plugin in ImagePlay