## Welcome

Hello world ! Here is the space for getting the documentation, SDK/libs, examples and software sources. 

Some useful links :

Website : [www.augmenta-tech.com](https://www.augmenta-tech.com)

Forum : [forum.augmenta-tech.com](https://forum.augmenta-tech.com)

FAQ : [https://forum.augmenta-tech.com/d/3-faq](https://forum.augmenta-tech.com/d/3-faq)

## Documentation

[General presentation](https://github.com/Theoriz/Augmenta/raw/gh-pages/Augmenta%20-%20General%20Presentation_en.pdf)

[Node specification sheet](https://github.com/Theoriz/Augmenta/raw/gh-pages/Augmenta%20-%20Specification%20sheet.pdf)

### Data

```
# Augmenta OSC Protocol v2.0

        /object/enter   arg0 arg1 ... argN
        /object/update  arg0 arg1 ... argN
        /object/leave   arg0 arg1 ... argN

        where args are : 
        0: frame (int)                           // Frame number
        1: id (int)                              // id ex : 42th object to enter stage has id=42
        2: oid (int)                             // Ordered id ex : if 3 objects on stage, 43th object might have oid=2 
        3: age (float)                           // Alive time (in s)
        4: centroid.x (float 0:1)                // Position projected to the ground (normalized)
        5: centroid.y (float 0:1)               
        6: velocity.x (float)                    // Speed and direction vector (in unit.s-1) (normalized)
        7: velocity.y (float)
        8: orientation (float 0:360)             // With respect to horizontal axis right (0° = (1,0)), rotate counterclockwise
				                    Estimation of the object orientation from its rotation and velocity
        9: boundingRect.x (float 0:1)            // Bounding box center coord (normalized)	
        10: boundingRect.y (float 0:1)       
        11: boundingRect.width (float 0:1)       // Bounding box width (normalized)
        12: boundingRect.height (float 0:1)
        13: boundingRect.rotation (float 0:360)  // With respect to horizontal axis right counterclockwise
        14: height (float)                       // Height of the object (in m) (absolute)

        /scene   arg0 arg1 ... argN

        0: frame (int)                           // Frame number
        1: objectCount (int)                     // Number of objects
        2: scene.width (float)                   // Scene width in 
        3: scene.height (float)
       
        /fusion   arg0 arg1 ... argN

        0: videoOut.PixelWidth (int)            // VideoOut width in fusion
        1: videoOut.PixelHeight (int)
        2: videoOut.coord.x (int)               // Top left coord in fusion
        3: videoOut.coord.y (int)
        4: scene.coord.x (float)                // Scene top left coord (0 for node by default)
        5: scene.coord.y (float)

        /object/enter/extra   arg0 arg1 ... argN
        /object/update/extra  arg0 arg1 ... argN
        /object/leave/extra   arg0 arg1 ... argN
 
        0: frame (int)                          // Frame number        
        1: id (int)                             // id ex : 42th object to enter scene has pid=42
        2: oid (int)                            // Ordered id ex : if 3 object on stage, 43th object might have oid=2
        3: highest.x (float 0:1)                // Highest point placement (normalised)
        4: highest.y (float 0:1)
        5: distance (float)                     // sensor distance (in m)
        6: reflectivity (float)                 // reflection value from Lidar sensor
        
        /object/enter/shape   arg0 arg1 ... argN
        /object/update/shape  arg0 arg1 ... argN
        /object/leave/shape   arg0 arg1 ... argN
       
        0: frame (int)                          // Frame number        
        1: id (int)                             // id ex : 42th object to enter scene has pid=42
        2: oid (int)                            // Ordered id ex : if 3 object on stage, 43th object might have oid=2
        3: [...] oscBlob                        // Description of the convex hull of a blob shape
```

```
    * Augmenta OSC Protocol V1.0

        /au/personEntered   args0 arg1 ... argn
        /au/personWillLeave args0 arg1 ... argn
        /au/personUpdated   args0 arg1 ... argn

        where args are :        
        0: pid (int)                        // Personal ID ex : 42th person to enter stage has pid=42
        1: oid (int)                        // Ordered ID ex : if 3 person on stage, 43th person might have oid=2
        2: age (int)                        // Time on stage (in frame number)
        3: centroid.x (float 0:1)           // Position projected to the ground
        4: centroid.y (float 0:1)               
        5: velocity.x (float -1:1)           // Speed and direction vector
        6: velocity.y (float -1:1)
        7: depth (float 0:1)                // Distance to sensor (in m) (not implemented)
        8: boundingRect.x (float 0:1)       // Top view bounding box
        9: boundingRect.y (float 0:1)
        10: boundingRect.width (float 0:1)
        11: boundingRect.height (float 0:1)
        12: highest.x (float 0:1)           // Highest point placement
        13: highest.y (float 0:1)
        14: highest.z (float 0:1)           // Height of the person

        /au/scene   args0 arg1 ... argn

        0: currentTime (int)                // Time (in frame number)
        1: percentCovered (float 0:1)       // Percent covered
        2: numPeople (int)                  // Number of person
        3: averageMotion.x (float 0:1)          // Average motion
        4: averageMotion.y (float 0:1)
        5: scene.width (int)                // Scene size
        6: scene.height (int)
        7: scene.depth (int)
```

## SDK/Libs and examples

Please note that these libs and examples are community driven, they might not be all at the same advanced state.

[Unity](https://unity.com/) : [Examples](https://github.com/Theoriz/AugmentaUnity-Demo) and [Unity lib](https://github.com/Theoriz/AugmentaUnity)

[Unreal](https://www.unrealengine.com/) : [Examples](https://github.com/Theoriz/AugmentaUnreal-Demo) and [Unreal lib](https://github.com/Theoriz/AugmentaUnreal)

[Touch designer](https://derivative.ca/) : [Examples and Tox](https://github.com/Theoriz/Augmenta-TouchDesigner-Demo)

[Processing](https://processing.org/) : [Examples and lib](https://github.com/Theoriz/AugmentaP5)

[Openframeworks](https://openframeworks.cc/) : [Examples and lib](https://github.com/Theoriz/ofxAugmenta)

[AS3](https://get.adobe.com/air/) : [Example](https://github.com/Theoriz/AugmentaAS3)

[Max MSP](https://cycling74.com/) : [Example](https://github.com/Theoriz/Augmenta4Max)

## Native support

[SMODE](https://smode.fr/) : Available in pro version.

[Chataigne](https://benjamin.kuperberg.fr/chataigne/) : Use "Get more modules" in the software. [Source](https://github.com/Theoriz/Augmenta-chataigne-module)

## Software : Simulator

Simulate moving people to test your content

download : https://github.com/Theoriz/Augmenta-Simulator/releases

source : https://github.com/Theoriz/Augmenta-Simulator

[[https://github.com/Theoriz/Augmenta/blob/gh-pages/res/gif/simulator2.gif|alt=simulator]]

## Tool : Augmenta Area2Osc

download : https://github.com/Theoriz/Augmenta-Area2Osc/releases

source : https://github.com/Theoriz/Augmenta-Area2Osc

Optional app to trigger OSC messages depending of the people’s position in the scene

[[https://github.com/Theoriz/Augmenta/blob/gh-pages/res/gif/area2osc.gif|alt=area2osc]]

# Debug

You might need to check and see the data that you are receiving.

### Syphon / Spout

(Mac) [Syphon client/server](https://github.com/Syphon/Simple/releases)

(Win) [Spout Controls](http://spout.zeal.co/download-spoutcontrols/)

### OSC

We recommend using [Chataigne](http://benjamin.kuperberg.fr/chataigne/#download), an opensource software that you can use (among other things) to send, receive and record OSC data

Inside the software, (Click on Modules -> get more modules) you will find an [Augmenta](https://github.com/Theoriz/Augmenta-chataigne-module) module.

# Tools

To go further, some useful [tools](https://github.com/Theoriz/Augmenta/wiki/Tools)

Workshop [download links](https://github.com/Theoriz/Augmenta/wiki/Workshop-Tools)

# Contribute

You can contribute ! 
Join the community forum : [forum.augmenta-tech.com](https://forum.augmenta-tech.com)

Help with the code !  [Contribution guide](http://fr.slideshare.net/DavidAlexandreCHANEL/augmenta-contribution-guide)
