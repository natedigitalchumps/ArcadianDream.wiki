
# *INFO DUMP* 

(Dump any info, clean up later, but dump all info, no matter how small)

## Prerequisites:

Before you make or build everything you have to install a bunch of IDEs.

1. If you are on a Mac you must install [XCode](https://itunes.apple.com/us/app/xcode/id497799835?mt=12) first.
2. Whether you are on Mac or PC you then must install [Visual Studio](https://code.visualstudio.com)
3. Since we are Building for Samsung Gear VR which is Android Based you then must install [Android Studio](https://developer.android.com/studio/index.html).
4. Finally, Install [Unity3D](https://unity3d.com)

## Tutorial Guide.

Now at this point, you might be wondering where to look for information on how to get started developing.  There is the Unity3D Tutorials, the Samsung Gear VR Tutorials, and finally the Oculus Tutorials.  In general, you want to use the [Oculus Tutorials](https://developer.oculus.com/develop/), with the [Unity3D Tutorials](https://unity3d.com/learn), the the full truth is you need select information from the Oculus site to compliment the Unity3D guides.

### Oculus Specific Pages

You need information on these pages, look over the pages and I am going to list the information you need to watch for before.

[Oculus - Preparing for Mobile Development](https://developer.oculus.com/documentation/unity/latest/concepts/unity-mobileprep/)

[Occulus Gear VR Setup](https://support.oculus.com/guides/gear-vr/latest/concepts/gsg-b-sw-software-setup/)

[Oculus - Adding Gear VR Controller Support to Unity's UI](https://developer.oculus.com/blog/adding-gear-vr-controller-support-to-unitys-ui/)

[Oculus - Unity's UI System in VR](https://developer.oculus.com/blog/unitys-ui-system-in-vr/)

[Oculus - Utilities for Unity](https://developer.oculus.com/documentation/unity/latest/concepts/unity-utilities-overview/#unity-utilities-overview) *(More on this one below)

[Oculus - Unity Getting Started Guide](https://developer.oculus.com/documentation/unity/latest/concepts/book-unity-gsg/) *This page is good for reference but not core.

#### The Important things to note from the above links.

1. For your own sanity, do not download the Oculus Utilities from Oculus, use the one on the Unity store. They are free and update the libraries for you.  The specific asset in the store you need is the [Oculus Integration](https://assetstore.unity.com/packages/tools/integration/oculus-integration-82022) asset.  Use that link to get 'em.  (There is a Oculus Sample Framework, you can study if you want, but I strongly suggest just sticking to the Unity3D VR Samples, with the Oculus modification instructions from above.)

2. You must have a 'OCULUS SIGNATURE FILES (osig)' in the Assets->Plugins->Android->Assets folder in order to use the Oculus SDK with Android and everything.  There is a osig file in the depot in the 'Oculus Signature File' folder but if you need to generate a new one go [here](https://dashboard.oculus.com/tools/osig-generator/).

3. In terms of Scripting the biggest changes you need to make are two things.

    1. In building a VR World for Gear VR, if you need to replace Unity's default 'Standalone Input Module' and 'Touch Input Module' scripts with the Oculus 'OVR Input Module' Script to use the Gear VR controller with a world.

    2. Follow the instructions in the links above to modify the headset's view camera for trackspace  for the Oculus SDK.






## Project Setups:

* [Google's Getting Started with Unity Cardboard](https://developers.google.com/vr/develop/unity/get-started)

* [Getting Started Video](https://www.youtube.com/watch?v=Br88TOLSmgI)

* [Getting Started with Unity, Google Cardboard, and iOS](https://www.raywenderlich.com/116805/make-vr-game-unity-google-cardboard)

## Workflow dependencies:

* [GitHub and Unity Info](http://www.studica.com/blog/how-to-setup-github-with-unity-step-by-step-instructions)

* [Check for Unity Plugins](https://github.com/ForeverTangent/ArcadianDream/wiki/Unity-Plugin-Reference.)

(This is probably no needed, as Plugins are bundled with Unity Projects, But referencing here just in case.)

## IMPORTANT STUFF

* [Regarding Gear VR Input and whatever](https://developer.oculus.com/blog/unitys-ui-system-in-vr/)