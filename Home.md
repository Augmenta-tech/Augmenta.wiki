# Data

Augmenta uses the OSC protocol as a way of communication.

Here is the protocol we use, we strongly advise to print and keep this sheet close to you :)


```
    * Augmenta OSC Protocol :

        /au/personEntered   args0 arg1 ... argn
        /au/personWillLeave args0 arg1 ... argn
        /au/personUpdated   args0 arg1 ... argn

        where args are :

        
        0: pid (int)                        // Personal ID ex : 42th person to enter stage has pid=42
        1: oid (int)                        // Ordered ID ex : if 3 person on stage, 43th person might have oid=2
        2: age (int)                        // Time on stage (in frame number)
        3: centroid.x (float 0-1)           // Position projected to the ground
        4: centroid.y (float 0-1)               
        5: velocity.x (float 0-1)           // Speed and direction vector
        6: velocity.y (float 0-1)
        7: depth (float 0-1)                // Distance to sensor (in m) (not implemented)
        8: boundingRect.x (float 0-1)       // Top view bounding box
        9: boundingRect.y (float 0-1)
        10: boundingRect.width (float 0-1)
        11: boundingRect.height (float 0-1)
        12: highest.x (float 0-1)           // Highest point placement
        13: highest.y (float 0-1)
        14: highest.z (float 0-1)           // Height of the person

        /au/scene   args0 arg1 ... argn

        0: currentTime (int)                // Time (in frame number)
        1: percentCovered (float 0-1)       // Percent covered
        2: numPeople (int)                  // Number of person
        3: averageMotion.x (float 0-1)          // Average motion
        4: averageMotion.y (float 0-1)
        5: scene.width (int)                // Scene size
        6: scene.height (int)
        7: scene.depth (int)

```

# Tools

With some simple tools, you can test and work without having the hardware.

## See the data

You need to check and see the data that you are receiving ! Any Osc tool will do the job.

**Osculator** (Mac only) is a nice tool that can do graphs : http://www.osculator.net/

**OSCTestApp** (Mac only) is simple and useful : http://vidvox.com/rays_oddsnends/vvopensource_downloads/OSCTestApp_0.2.4.zip

**OSC Data monitor** (Mac / Windows / Linux) is opensource and good : https://code.google.com/p/osc-tools/

## Record / Play / route data

**ReOsc** is an opensource (mac only) app that enables you to record / play / route / broadcast osc flux

/!\ It's still beta : https://bitbucket.org/tezcatlipoca/reosc/downloads/ReOSC_v1.1.zip

source : https://bitbucket.org/tezcatlipoca/reosc/src

You can use this app to record people and then play their position to your application.
You can also broadcast this data to other people and act as man-in-the-middle.

**Vezér** (1.4.3+) (mac only) can also record and play osc data (and do many more things)

You can try it here : http://www.vezerapp.hu/

/!\ OSC data recording with multiple args is still beta at the moment. (not recommended for now)

## Simulate people

Probably the most useful tool to work with Augmenta.

**AugmentaSimulator** Mac and Windows (opensource) application

https://github.com/Theoriz/Augmenta-Simulator/releases

source : https://github.com/Theoriz/Augmenta-Simulator

Simulate with your mouse people moving in space to test your application.

Hint : On mac, with some term tricks, you can launch several instances of the simulator.

## Need more tools ?

Contribute or ask contact@theoriz.com :)
