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