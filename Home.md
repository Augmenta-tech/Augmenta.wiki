## Welcome

Hello world ! Here is the space for getting the documentation, SDK/libs, examples and software sources. 

Some useful links :

Website : [www.augmenta-tech.com](https://www.augmenta-tech.com)

Forum : [forum.augmenta-tech.com](https://forum.augmenta-tech.com)

FAQ : [https://forum.augmenta-tech.com/d/3-faq](https://forum.augmenta-tech.com/d/3-faq)

## Documentation

[General presentation](https://github.com/Theoriz/Augmenta/raw/gh-pages/Augmenta%20-%20General%20Presentation_en.pdf)

[Node specification sheet](https://github.com/Theoriz/Augmenta/raw/gh-pages/Augmenta%20-%20Specification%20sheet.pdf)

[Hardware distibutor link](https://www.integral-system.fr/products/augmenta-node)

### Data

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

Simulate moving people to test your app

download : https://github.com/Theoriz/Augmenta-Simulator/releases

source : https://github.com/Theoriz/Augmenta-Simulator

[[https://github.com/Theoriz/Augmenta/blob/gh-pages/res/gif/simulator2.gif|alt=simulator]]

## Tool : Augmenta Area2Osc

Optional app to trigger OSC messages depending of the people’s position in the scene

[[https://github.com/Theoriz/Augmenta/blob/gh-pages/res/gif/area2osc.gif|alt=area2osc]]

download : https://github.com/Theoriz/Augmenta-Area2Osc/releases

source : https://github.com/Theoriz/Augmenta-Area2Osc

# Debug

You might need to check and see the data that you are receiving.

### OSC

We recommend using [Chataigne](http://benjamin.kuperberg.fr/chataigne/#download), an opensource software that you can use (among other things) to send, receive and record OSC data

Inside the software, (Click on Modules -> get more modules) you will find an [Augmenta](https://github.com/Theoriz/Augmenta-chataigne-module) module.

Other simple osc softwares :

**Osculator** (Mac only) is a nice tool that can do graphs : http://www.osculator.net/

**OSCTestApp** (Mac only) is simple and useful : http://vidvox.com/rays_oddsnends/vvopensource_downloads

**OSC Data monitor** (Mac / Windows / Linux) is opensource and good : https://code.google.com/p/osc-tools/

### Syphon / Spout

(Mac) [Syphon client/server](https://github.com/Syphon/Simple/releases)

(Win) [Spout Controls](http://spout.zeal.co/download-spoutcontrols/)

# Tools

To go further, some useful [tools](https://github.com/Theoriz/Augmenta/wiki/Tools)

Workshop [download links](https://github.com/Theoriz/Augmenta/wiki/Workshop-Tools)

# Contribute

You can contribute ! 
Join the community forum : [forum.augmenta-tech.com](https://forum.augmenta-tech.com)

Help with the code !  [Contribution guide](http://fr.slideshare.net/DavidAlexandreCHANEL/augmenta-contribution-guide)
