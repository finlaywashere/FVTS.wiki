# Development

In order to make changes to this source code there are a few things that must be done to setup your IDE for vision development.

Step #1: Build FVTS according to the [build instructions](https://github.com/FRC2706/FVTS/wiki/Building)

Step #2: Add `build/libs/FVTS-lib.jar` to the build path of your IDE and set its native library location to `output/`

Step #3: Add `src/main/java` and `src/test/java` as source folders in your IDE

Step #4: Configure the run profile for `Main.java` to pass `--development` as an argument to enable development mode

Note: Do not pass `--development` to the program when attempting to benchmark it, the UI updating is on the main thread and makes the FPS 10x worse

Also note: You do not need to build with Gradle when you make most code changes to apply them in Eclipse, because the library jar is the only one in use by Eclipse and not the entire output jar

# Class Explanation

This is a brief explanation of why each class exists and what they do.

## `Target.java`

This class stores a bunch of data in a `HashMap` that relates to targets found in images, what is stored depends on what pipeline was used.

## `VisionData.java`

This class stores a list of targets found in an image as well as the preffered target, information like the fps and the vision parameters for logging and intermediate/after images for logging/displaying.

## `AbstractImagePreprocessor.java`

This class is an abstract class that represents a class that modifies an image before it is processed by the selected pipeline, it is also used to store a list of image processors so that they can be gotten by name. There is a list containing all of the registered image preprocessors within this class and it must have entries added for it to recognize more preprocessors.

## `ImageCropPreprocessor.java`

This class crops an input image before being sent to the selected pipeline to reduce processing time by only using important parts of an image.

## `ImageResizingPreprocessor.java`

This class resizes an image to speed up the pipeline's processing.

## `AbstractInputDevice.java`

This class is an abstract class that represents an input device which an image can be grabbed from, it also is used to store a list of registered input devices so they can be gotten by name. There is a list containing all of the registered input devices within this class and it must have entries added for it to recognize more types of input devices.

## `DummyInputDevice.java`

This class is a dummy input device that returns a blank image.

## `ImageDummyInputDevice.java`

This class is a dummy input device that returns a selected image.

## `USBCameraInputDevice.java`

This class is used to grab images from USB cameras.

## `VideoDummyInputDevice.java`

This class is a dummy input device that returns frames from a video file.

## `AbstractInterface.java`

This class is an abstract class representing an output interface where data can be saved/sent off, it also contains a list of all the registered output interfaces so they can be gotten by name. The list of registered output interfaces within this class must be appended to add more output interfaces.

## `CSVLogInterface.java`

This output interface logs all the data it is given to a CSV file for further analysis with a specified interval.

## `DummyInterface.java`

This interface is a dummy interface that stores anything it is given temporarily in memory for automated tests.

## `ImageDumpInterface.java`

This interface writes the processed images it is given to a folder for further analysis with a specified interval.

## `NetworkTablesInterface.java`

This interface sends all the data it is given to the robot (or whatever device is specified in `Main.serverIp`, with a backup of `localhost`, if its not running on an ARM device).

## `AbstractMathProcessor.java`

This is an abstract class representing a function that is applied to the data coming out of the pipeline, it also holds a list of registered math processors to be able to get them by name. The list of math processors stored in this class must be appended with new math processors in order for them to work.

## `AngleOffsetProcessor.java`

This function uses a quadratic curve and literal wizardry to take into account the horizontal angle of the camera and the target in the distance calculations, I have no clue why it works but it does and it uses a magic number that is computed from the normalized x centre and the normalized area of the target and just like does stuff.

## `DistanceProcessor.java`

This function calculates the distance to targets using some basic tuning to a `y=mx+b` equation where x is the distance and y is the height or the object (because for any object at ground level the height is constant no matter where the camera is horizontally relative to it).

## `GroupProcessor.java`

This function pairs objects into groups based on their angles, ex: a rectangle tilted 45 degrees would be paired with a rectangle tilted -45 degrees next to it to make a large target box.

## `PrefferedTargetProcessor.java`

This function picks a preffered target based on some wizardry that Matt did where it takes an input between 0 and 1 of how important the distance to the centre of the image the object is vs how important the size of it is and it just like weighs them and picks one.

## `Attribute.java`

This class stores a config attribute with a name and value as well as other metadata to construct a UI to edit it.

## `AttributeOptions.java`

This class stores metadata about attributes, it is usually used before the attributes are loaded and defines if an attribute is required, and other things like its scale or type in the UI.

## `VisionParams.java`

This class stores a list of `VisionParamsOptions` that represents all of the configuration options and then checks them to make sure the config is valid.

## `VisionParamsOptions.java`

This class stores a list of config options and their respective metadata, checks the validity of everything and makes sure none of the options are missing, then copies the metadata of config options to the `Attribute` for each of them so that the data about them is easily accessable.

## `AbstractPipeline.java`

This class represents an abstract class that takes in an image (in the form of an OpenCV Mat) and returns a bunch of data about targets in the image, it also stores a list of all of the registered pipelines so that they can be gotten by name. The list of pipelines stored within this class must be appended in order for new pipelines to work.

## `BlobDetectPipeline.java`

This pipeline takes in an image and finds the blobs of a certain colour (specified in the config) and then (optionally) smooths them out, then returns the data about them.

## `DummyPipeline.java`

This pipeline takes in an image and return no data other than the original image.

## `Bundle.java`

This class stores images, timestamps, output files, and file suffixes for images that are in the queue to be written to disk by the `ImageDumpScheduler`.

## `ConfigParser.java`

This class parses the configs in `visionParams.properties` and `master.cf` into a `HashMap` of values.

## `Constants.java`

This class stores constant information about the program (usually outdated) like the author, name, major and minor version, some numerical constants like nanoseconds per second, and constant file paths.

## `DisplayGui.java`

This class was one of the first written in the FVTS and just opens a window and displays a dynamically updating image to the screen.

## `ImageDumpScheduler.java`

This class starts a thread that reads `Bundle`s from a queue and writes them to disk so that the main thread does not block on them and so that it can prevent an OOM by clearing the queue if it grows too fast.

## `LibraryLoader.java`

This class loads required native libraries for FVTS to function properly.

## `Log.java`

This class is the built in logger for the FVTS and logs data to the console, log files, and the remote CLI.

## `MainThread.java`

This class actually puts everything together and grabs images from input devices, calls the preprocessors with it, calls the pipeline with it, calls the math processors with it, then outputs it to the output interfaces. It is also threaded so there is one instance of `MainThread` running per config all on separate threads.

## `NetworkTablesManager.java`

This class (if enabled in `master.cf`) monitors NetworkTables for updates to the vision parameters and applies them.

## `NormalizedPoint.java`

This class stores the x and y of a point.

## `OrderedPoint.java`

This class stores a point and a type, but it is comparable so it is used for sorting points using the built in Java sorting code.

## `ParamsSelector.java`

This class is my favourite part of the FVTS, it dynamically creates a UI based on the contents of the config file / the required values in a new config file and lets you graphically edit them and test the parameters so that you can easily tune things like the colour detection for the `BlobDetectPipeline`

## `Utils.java`

This class contains general utilities such as functions to convert between OpenCV's `Mat` and `BufferedImage`, a function to write images to the disk, a function to find the latest run id, and several functions for loading/saving vision parameters.

## `VisionCameraServer.java`

This class is the built in local camera server for FVTS that automatically continuously queries input devices on a separate thread and stores the result so that multiple threads can use the same input device at the same time.

## `CameraViewer.java`

This class takes a USB camera number as either the first cli argument or interactively and displays the feed from that camera to the screen.

## `CLI.java`

This class is used both as a server (on the robot) and as a client for the FVTS remote CLI that is used to remotely view logs, turn off the FVTS, and restart the program.

## `ConfigTester.java`

This class checks basic values (outdated) in the config files and verifies that they look correct for a competition configuration.

## `CSVGrapher.java`

This class takes in a CSV file path and displays a graphical chart of various data points that can be interactively enabled/disabled.

## `DataViewer.java`

This class runs the FVTS and either constantly logs all the vision data to the console or allows you to trigger printing current vision data to the console.

## `DataVisualizer.java`

This class draws input data points (centre x, colour, area, etc) onto an image to visualize what the vision data is saying.

## `DeNormalizer.java`

This class is a tool to convert normalized data to normal data and vice versa.

## `Main.java`

This class is the main class for the FVTS and takes in CLI parameters to configure things like file locations, the network tables server ip, and whether or not the program is in development mode (shows current info in new windows), then parses the configs, initializes core classes, then starts up the enabled parameters in new `MainThread`s

## `NewWindow.java`

This class allows you to trigger creating a new params file.

## Extra stuff

Anything in the `src/test/java/` folder tests its equivelent class (literally the same file name minus the `Test` suffix) in the `src/main/java/` folder.