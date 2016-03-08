## System overview

First, please read the [presentation](http://fr.slideshare.net/DavidAlexandreCHANEL/augmenta)

(You can download the PDF from the website if needed)

## Libs and examples

https://github.com/Theoriz

## Simulate people

Simulate moving people to test your app

[[https://github.com/Theoriz/Augmenta/blob/gh-pages/res/gif/simulator.gif|alt=simulator]]

download : https://github.com/Theoriz/Augmenta-Simulator/releases

source : https://github.com/Theoriz/Augmenta-Simulator

## Augmenta Area2Osc

Optional app to trigger OSC messages depending of the people’s position in the scene

[[https://github.com/Theoriz/Augmenta/blob/gh-pages/res/gif/area2osc.gif|alt=area2osc]]

download : https://github.com/Theoriz/Augmenta/releases

# Data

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

# Debug

You might need to check and see the data that you are receiving.

## OSC

**Osculator** (Mac only) is a nice tool that can do graphs : http://www.osculator.net/

**OSCTestApp** (Mac only) is simple and useful : http://vidvox.com/rays_oddsnends/vvopensource_downloads/OSCTestApp_0.2.4.zip

**OSC Data monitor** (Mac / Windows / Linux) is opensource and good : https://code.google.com/p/osc-tools/

## Syphon / Spout

(Mac) [Syphon client/server](https://github.com/Syphon/Simple/releases/download/public-beta-2/Syphon.Demo.Apps.Public.Beta.2.dmg)

(Win)

# Tools

To go further, some useful tools

## OSC

**ReOsc** is an opensource (mac only) app that enables you to record / play / route / broadcast osc flux

(mac) download : /!\ [Reosc BETA](https://bitbucket.org/tezcatlipoca/reosc/downloads/ReOSC_v1.1.zip) /!\ 

(mac) source : https://bitbucket.org/tezcatlipoca/reosc/src

You can use this app to record people and then play their position to your application.
You can also broadcast this data to other people and act as man-in-the-middle.

## Send Syphon/Spout over the network
 
(mac) download : [TCPSyphon](https://mypage.techlife.sg/products/TCPSyphon.zip)

(mac) download : [UDPSyphon](https://mypage.techlife.sg/products/UDPSyphon.zip)

For Windows, if you don't have itunes installed, you must install Apple's Bonjour : [Bonjour for Windows installer](https://developer.apple.com/softwarelicensing/agreements/bonjour.php#bonjourwin) or [Here](http://www.softpedia.com/get/Office-tools/Other-Office-Tools/Bonjour.shtml) by SOFTPEDIA

(win) download : [TCPSpout](https://mypage.techlife.sg/products/TCPSpout.zip)

## Videomapping

**Resolume**

download Arena : [Resolume](http://resolume.com/download/)

**MadMapper**

(mac) download : [demo](http://www.madmapper.com/download/MadMapper_demo.dmg)



