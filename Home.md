## Welcome

Hello world ! Here is the space for getting the documentation, SDK/libs, examples and software ressources. 

Website : [www.augmenta-tech.com](https://www.augmenta-tech.com)

Discord :  [https://discord.gg/ErWESYXR9x](https://discord.gg/ErWESYXR9x)

Github : [https://github.com/Theoriz/Augmenta](https://github.com/Theoriz/Augmenta)

FAQ : [https://github.com/Theoriz/Augmenta/wiki/FAQ](https://github.com/Theoriz/Augmenta/wiki/FAQ)

## Documentation

[General presentation](https://github.com/Theoriz/Augmenta/raw/gh-pages/Augmenta%20-%20General%20Presentation_en.pdf)

[Node specification sheet](https://github.com/Theoriz/Augmenta/raw/gh-pages/Augmenta%20-%20Specification%20sheet.pdf)

## SDK/Libs and examples

Please note that these libs and examples are community driven, they might not be all at the same advanced state.

[Unity](https://unity.com/) : [Examples](https://github.com/Theoriz/AugmentaUnity-Demo) and [Unity lib](https://github.com/Theoriz/AugmentaUnity)

[Unreal](https://www.unrealengine.com/) : [Examples](https://github.com/Theoriz/AugmentaUnreal-Demo) and [Unreal lib](https://github.com/Theoriz/AugmentaUnreal)

[Touch designer](https://derivative.ca/) : [Examples and Tox](https://github.com/Theoriz/Augmenta-TouchDesigner-Demo)

[Notch](https://www.notch.one/) : [Example](https://github.com/Theoriz/Augmenta-notch-example)

[Processing](https://processing.org/) : [Examples and lib](https://github.com/Theoriz/AugmentaP5)

[Openframeworks](https://openframeworks.cc/) : [Examples and lib](https://github.com/Theoriz/ofxAugmenta)

[AS3](https://get.adobe.com/air/) : [Example](https://github.com/Theoriz/AugmentaAS3)

[Max MSP](https://cycling74.com/) : [Example](https://github.com/Theoriz/Augmenta4Max)

[Chataigne](https://benjamin.kuperberg.fr/chataigne/en) : [Example Augmenta to midi for audio production](https://github.com/Theoriz/chataigne-augmenta-to-midi-example)

[Ableton Live / Max4Live (M4L)](https://maxforlive.com/) : [Example plugin and source](https://github.com/Theoriz/Augmenta-Max4L-Example)

[Ableton Live (tool for creation)](https://www.ableton.com/) : [Augmenta spatializer M4L plugin](https://maxforlive.com/library/device/7356/augmenta-single-spatializer) and [Source + processing visualizer](https://github.com/Theoriz/Augmenta-Max4L-spatializer-plugin)

## Native support

[SMODE](https://smode.fr/) : Available in pro version.

[Chataigne](https://benjamin.kuperberg.fr/chataigne/) : Use "Get more modules" in the software. [Source](https://github.com/Theoriz/Augmenta-chataigne-module)

## Software : Simulator

Simulate moving people to test your content

download : https://github.com/Theoriz/Augmenta-Simulator/releases

source : https://github.com/Theoriz/Augmenta-Simulator

[[https://github.com/Theoriz/Augmenta/blob/gh-pages/res/gif/simulator2.gif|alt=simulator]]

## Tools

Creative people, workshoppers, advanced users, check those useful [tools](https://github.com/Theoriz/Augmenta/wiki/Tools)

## Data

```
# Augmenta OSC Protocol v2.0

        /object/enter   arg0 arg1 ... argN
        /object/update  arg0 arg1 ... argN
        /object/leave   arg0 arg1 ... argN

        where args are : 
        0: frame (int)                         // Scene frame number
        1: id (int)                            // id ex : 42th object to enter stage has id=42
        2: oid (int)                           // Ordered id ex : if 3 objects on stage, 43th object can have oid=2 
        3: age (float)                         // Alive time (in s)
        4: centroid.x (float 0:1)              // Position projected to the ground (normalized)
        5: centroid.y (float 0:1)               
        6: velocity.x (float)                  // Speed and direction vector (in unit.s-1) (normalized)
        7: velocity.y (float)
        8: orientation (float 0:360)           // With respect to horizontal axis right (0° = (1,0)), rotate counterclockwise
				                  Estimation of the object orientation from its rotation and velocity
        9: boundingRect.x (float 0:1)          // Bounding box center coord (normalized)	
        10: boundingRect.y (float 0:1)       
        11: boundingRect.width (float 0:1)     // Bounding box width (normalized)
        12: boundingRect.height (float 0:1)
        13: boundingRect.rotation (float 0:360)// With respect to horizontal axis right counterclockwise
        14: height (float)                     // Height of the object (in m) (absolute)

        /scene   arg0 arg1 ... argN

        0: frame (int)                         // Scene frame number
        1: objectCount (int)                   // Number of objects
        2: scene.width (float)                 // Size (in m)
        3: scene.height (float)
       
        /fusion   arg0 arg1 ... argN

        0: videoOut.offset.x (float)           // Offset from scene top left (in m)
        1: videoOut.offset.y (float)
        2: videoOut.width (float)              // Size (in m)
        3: videoOut.height (float)
        4: videoOut.widthInPixels (int)        // Resolution (in pixels)
        5: videoOut.heightInPixels (int)

        /object/enter/extra   arg0 arg1 ... argN
        /object/update/extra  arg0 arg1 ... argN
        /object/leave/extra   arg0 arg1 ... argN
 
        0: frame (int)                         // Scene frame number        
        1: id (int)                            // id ex : 42th object to enter scene has pid=42
        2: oid (int)                           // Ordered id ex : if 3 object on stage, 43th object might have oid=2
        3: highest.x (float 0:1)               // Highest point placement (normalized)
        4: highest.y (float 0:1)
        5: distance (float)                    // Sensor distance (in m)
        6: reflectivity (float)                // Reflection value from Lidar sensor

```

Augmenta Json Protocol v2.0  

The first category of messages is for informations related to augmenta objects, there's 3 very similar types of object messages:
  
- when an object enters the scene :  

```
{"object": 
     { "enter": {
          "frame": frame,
          "id": id,
          "oid": oid,
          "age": age,
          "centroid": {
               "x": centroid.x,
               "y": centroid.y
          },
          "velocity": {
               "x": velocity.x,
               "y": velocity.y
          },
          "orientation": orientation,
          "boundingRect": {
               "x": boundingRect.x,
               "y": boundinRect.y,
               "width": boundingRect.width,
               "height": boundingRect.height,
               "rotation": boundingRect.rotation
          },
          "height": height,
          "extra": {
               "frame": extra.frame,
               "id": extra.id,
               "oid": extra.oid,
               "highest": {                     
                    "x": extra.highest.x,
                    "y": extra.highest.y
               },
               "distance": extra.distance,
               "reflectivity": extra.reflectivity
          }
     }
}  
```

- when an object is updated :  

```
{"object": 
     { "update": {
          "frame": frame,
          "id": id,
          "oid": oid,
          "age": age,
          "centroid": {
               "x": centroid.x,
               "y": centroid.y
          },
          "velocity": {
               "x": velocity.x,
               "y": velocity.y
          },
          "orientation": orientation,
          "boundingRect": {
               "x": boundingRect.x,
               "y": boundinRect.y,
               "width": objboundingRect.width,
               "height": boundingRect.height,
               "rotation": boundingRect.rotation
          },
          "height": height,
          "extra": {
               "frame": extra.frame,
               "id": extra.id,
               "oid": extra.oid,
               "highest": {                     
                    "x": extra.highest.x,
                    "y": extra.highest.y
               },
               "distance": extra.distance,
               "reflectivity": extra.reflectivity
          }
     }
}  
```
  
- and when an object leaves the scene:  
  

```
{"object": 
     { "leave": {
          "frame": frame,
          "id": id,
          "oid": oid,
          "age": age,
          "centroid": {
               "x": centroid.x,
               "y": centroid.y
          },
          "velocity": {
               "x": velocity.x,
               "y": velocity.y
          },
          "orientation": orientation,
          "boundingRect": {
               "x": boundingRect.x,
               "y": boundinRect.y,
               "width": boundingRect.width,
               "height": boundingRect.height,
               "rotation": boundingRect.rotation
          },
          "height": height,
          "extra": {
               "frame": extra.frame,
               "id": extra.id,
               "oid": extra.oid,
               "highest": {                     
                    "x": extra.highest.x,
                    "y": extra.highest.y
               },
               "distance": extra.distance,
               "reflectivity": extra.reflectivity
          }
     }
}  
```
  
The second category of messages is for informations about the scene :   
  
```
{"scene": {
     "frame": frame,
     "objectCount": objectCount,
     "scene": {
          "width": scene.width,
          "height": scene.height
     }
}
```
  
The third and last category of messages is for informations about fusion :
  
```
{"fusion":
     "textureOffset": {
          "x": textureOffset.x,
          "y": textureOffset.y
     },
     "textureBounds": {
          "x": textureBounds.x,
          "y": textureBounds.y
     },
     "targetOutSize": {
          "x": targetOutSize.x,
          "y": targetOutSize.y
     }
}
```

Legacy protocols can be found [here](https://github.com/Theoriz/Augmenta/wiki/Legacy-protocols)

## Contribute

You can contribute !
 
Join the community : [https://discord.gg/ErWESYXR9x](https://discord.gg/ErWESYXR9x)

Help with the code !  [Contribution guide](https://github.com/Theoriz/Augmenta/wiki/Contribution-guide)
