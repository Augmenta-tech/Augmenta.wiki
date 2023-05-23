## Data

### Augmenta [OSC](http://opensoundcontrol.org/) Protocol v2.0

Note : All coordinates are (otherwise specified) normalized [0-1] with a top left origin.

When an object enters, is updated or leaves the scene

```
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

Scene information

```
/scene   arg0 arg1 ... argN

    0: frame (int)                         // Scene frame number
    1: objectCount (int)                   // Number of objects
    2: scene.width (float)                 // Size (in m)
    3: scene.height (float)
```

Fusion software specific information

```
/fusion   arg0 arg1 ... argN

    0: videoOut.offset.x (float)           // Offset from scene top left (in m)
    1: videoOut.offset.y (float)
    2: videoOut.width (float)              // Size (in m)
    3: videoOut.height (float)
    4: videoOut.widthInPixels (int)        // Resolution (in pixels)
    5: videoOut.heightInPixels (int)

```
Legacy OSC protocols can be found [here](https://github.com/Theoriz/Augmenta/wiki/Legacy-protocols)

### Augmenta TUIO Protocol

Standard [TUIO 1.1](https://www.tuio.org/?specification) protocol plus /scene and /fusion messages from the OSC protocol.

Note : TUIO Protocol does not give access to the complete data collection from the Augmenta protocol. As the TUIO protocol doesn't support sending both the bounding box and the centroid position and orientation, only the bounding box information are sent with the blob descriptors mode. In the case of cursor and object descriptors mode, the centroid information is sent.

Here is the correspondence table between Augmenta data and TUIO data:

| TUIO      | Augmenta (cursor and object TUIO mode)    | Augmenta (blob TUIO mode)                          |
|-----------|-------------------------------------------|----------------------------------------------------|
| s         | id                                        | id                                                 |  
| i         | oid                                       | oid                                                |
| x, y, z   | centroid.x, centroid.y, height/20         | boundingRect.x, boundingRect.y, height/20          |
| a, b, c   | orientation, 0, 0                         | boundingRect.rotation, 0, 0                        |
| w, h, d   | -                                         | boundingRect.width, boundingRect.height, height/10 |
| f, v      | -                                         | w x h, w x h x d                                   |
| X, Y, Z   | velocity.x, velocity.y, 0                 | velocity.x, velocity.y, 0                          |
| A, B, C   | 0, 0, 0                                   | 0, 0, 0                                            |
| m         | 0                                         | 0                                                  |
| r         | 0                                         | 0                                                  |


Reminder of [TUIO 1.1](https://www.tuio.org/?specification) semantic types:

| TUIO Data | Description                                             | Type                     |
|-----------|---------------------------------------------------------|--------------------------|
| s         | Session ID (temporary objcet ID)                        | ```int32```              |
| i         | Class ID (e.g. marker ID)                               | ```int32```              |
| x, y, z   | Position                                                | ```float32``` [0,1]      |
| a, b, c   | Angle                                                   | ```float32``` [0,2PI]    |
| w, h, d   | Dimension                                               | ```float32``` [0,1]      |
| f, v      | Area, Volume                                            | ```float32``` [0,1]      |
| X, Y, Y   | Velocity vector (motion speed and direction)            | ```float32```            |
| A, B, C   | Rotation velocity vector (rotation speed and direction) | ```float32```            |
| m         | Motion acceleration                                     | ```float32```            |
| r         | Rotation acceleration                                   | ```float32```            |

Presets are implemented in fusion to help you choose the best TUIO format:

| Presets            | Supported descriptors | Supported dimensions  | Default   | Description                    |
|--------------------|-----------------------|-----------------------|-----------|--------------------------------|
| None               | Cursor, Blob, Object  | 2D, 2.5D, 3D          | -         | -                              |
| Minimal            | Cursor                | 2D                    | 2D Cursor | -                              |
| Best               | Blob                  | 2.5D, 3D              | 2.5D Blob | Best fit for Augmenta's data   |
| Notch              | Cursor, Object, Blob  | 2D                    | 2D Blob   | Supported formats in Notch     |
| Touch Designer     | Cursor, Object, Blob  | 2D, 2.5D, 3D          | 3D Blob   | Supported formats in Touch Designer |

Note : By default, OSC and TUIO are sent on the same port for Touch Designer's preset as you can receive both OSC messages and TUIO messages on the same connection. For Notch's preset they are sent on separate ports.

### Augmenta [JSON](https://www.json.org) Protocol v2.0  

Note : All coordinates are (otherwise specified) normalized [0-1] with a top left origin.

When an object enters the scene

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

When an object is updated (same format than enters)

```
{"object": 
     { "update": {

         ...

         }
     }
}  
```
  
When an object leaves the scene
  
```
{"object": 
     { "leave": {

         ...

         }
     }
}  
```
  
Scene information
  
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
  
Fusion software specific information
  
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

### Augmenta [OSC](http://opensoundcontrol.org/) Protocol v3.0

Each frame is sent as an udp osc bundle

#### Notations

- i : int
- f : float (if not specified, type is float)
- t : osc timestamp format

#### Coordinate system

_Note : This is the current internal coordinate system of Augmenta, the origin and axis are freely tunable when sending data._

![lefthandedrot_resized2](https://user-images.githubusercontent.com/5172593/175601963-8c18c72e-60c6-45f7-99ce-4acb6fbd42e5.png)
- Origin : Top-left of detected plane
- Axis   : left-handed, Z up
- System : metric

#### Notable improvements

- Better adapted to OSC support (simplicity of parsing in nodal software)
- Robust point deletion mechanism (no need to have a timeout to clear objects if no update is received)

#### Protocol

This protocol is designed for 2 types of use:

- protocol easy to exploit for nodal creation software
- protocol easy to understand and to support in software that allows scripting and that allows to be robust

We have two types of bundles. The first one is sent to each frame, it contains the information of all the objects in the scene and the frame number. The second one contains the information of the scene (its size, its position etc), it is sent at a frequency of 10 Hz. 

##### Objects information bundle

You can choose between absolute or relative arguments. You can also can check a case to have split coordinates, if it is unchecked you received one line information for x, y and z.
 
```
// Object updates must be packed into bundles. Each bundle must include a frame id as well as the list of the active objects for this frame. 
// You can choose to receive split bundles with a maximum size of 1432 bytes. 
// In this case, several bundles can have the same frame id and the list of all objects present in the scene is given at the end of each bundle.

# Bundle header 
/au/frame/id i                    // frame id (0 is reserved, resets at MAX_INT32)

# Objects updates (in same bundle)
## Mandatory args

### When split is unchecked
/au/N/uid i                       // unique ID ex : 42th object to enter stage has uid=41 (resets at MAX_INT32)
au//N/pos x y z                   // centroid position 3d coordinates

### if split is checked
/au/N/uid i                       // unique ID ex : 42th object to enter stage has uid=41 (resets at MAX_INT32)
/au/N/pos/x x                     // centroid X coordinate
/au/N/pos/y y                     // centroid Y coordinate
/au/N/pos/z z                     // centroid Z coordinate

## Optional args
/au/N/height f                    // height, altitude of highest point (alongside normal axis from detected plane)
/au/N/speed/dir x y z             // normalized velocity vector
/au/N/speed/val f                 // magnitude of the velocity vector in m/s
/au/N/presence w                  // 0 means the point just arrived or left, 1 means the point is fully in the scene
/au/N/state                       // state of the object (in, out, up)
/au/N/age f                       // time alive in seconds
/au/N/box/rot r                   // WARNING CoordSys ! rotation angle in deg (counterclockwise around normal axis from floor plane, 0° at top view horizontal axis)

### If split is unchecked
/au/N/box/pos x y z                // x y z : bounding box center coordinates
/au/N/box/size x y z               // x y z : length alongside x y z axis

### if split is checked
/au/N/box/pos/x x
/au/N/box/pos/y y
/au/N/box/pos/z z
/au/N/box/size/x x
/au/N/box/size/y y
/au/N/box/size/z z

## Bundle end
/au/frame/numObj i                // number of objects
/au/frame/objList i...            // list of objects slotID in the scene
```

where N is the object id (also called slot id), starting at index 1.
_// Insert page : More about the slot ID algorithm_

where ... is

##### Scene information bundle

```
# At least 10Hz
/au/scene/maxNumObj N             // 0 for unlimited, >1 for the number of slots available (the max number of slots)

// Absolute coordinates from centered scene position (in creative software coordinate system)
/au/scene/pos x y z               // scene center 3d coordinate
/au/scene/rot rx ry rz            // Eulerian rotation
/au/scene/size w h d              // scene size

# Optional scene infos also at least 10Hz
/au/scene/video/res w h           // resolution in pixels (square)

// keep out for now
/au/scene/zoneN/pos     x y z
/au/scene/zoneN/size    w l h
/au/scene/zoneN/relsize w l h
```

##### Event Bundle

```
# sent when installing the server and activating the Clean Scene trigger.
/au/scene/clear                   // reset signal -> clear all points

```

##### Example sequence

```
// clear signal sent on (re)connection
/au/scene/clear

// scene infos bundle @10Hz and when (re)connecting
{ 
/au/scene/pos     0 0 0           //scene info
/au/scene/size    10 15 3         //scene info
}

...   // a lot of frames are received

# another method to clear the scene
{
/au/scene/frame  1
/au/scene/numObj 0
/au/scene/objList
}

# objects update bundle
{
/au/frame/id    21375             // update frame nbr

/au/1/uid        13
/au/1/pos        0.21 0.08 0.4
/au/1/height     1.78
/au/1/speed/dir  0.8 0.72 0.0
/au/1/speed/val  1.114
/au/1/box/pos    0.7 0.45 1.78
/au/1/box/rot    50.3
/au/1/presence   0.8
/au/1/state      up

/au/2/uid        34
/au/2/pos        0.95 0.2 0.35
/au/2/height     1.6
/au/2/speed/dir  0.52 0.4 0.0
/au/2/speed/val  0.656
/au/2/box/pos    0.7 0.45 1.78
/au/2/box/rot    110
/au/2/presence   0.0
/au/2/state      out

/au/4/uid        512
/au/4/pos        0.53  0.29 0.4  
... // other infos
/au/4/presence   0.1
/au/4/state      in

/au/frame/numObj   4
/au/frame/objList  13 34 512 147 // objects list, so we can clear whatever is not in this list
}

# second bundle for this update
{
/au/frame/id   21375

/au/5/uid      147
/au/5/pos      0.5 0.5 0.5
...
/au/5/presence 1.0
/au/5/state    up

/au/frame/numObj   4
/au/frame/objList  13 34 512 147
}
```

#### Uses

When we can't script, we can use the weight value as an alpha value of an asset that would represent the user (1.0 when an object is correctly detected, 0.0 when it disappears, alpha value can vary [0,1] depending on the detection quality).

When we can script/program, we can use the /frame/objList message to remove all objects that are not part of this list. This is a global state of all currently active objects. This information is transmitted to each frame, so if we lose one of them we can have the information in the next frame.

It is possible to change the sending addresses. For example, you can change /au/N/pos to /au/N/position.

#### Limitations

The osc protocol is designed for quick and easy use. This comes at the expense of precision and performance. Here are some limitations.
- Only one angle of rotation for the bounding box is supported
- 0° rotation (bounding box) is defined around the horizontal axis, which has some limitations regarding to the potential position with an angle of the scene
- Scene does not have any rotation angle in space
- Height data is not defined mathematicaly, it's up to the user to use the correct side of the scene