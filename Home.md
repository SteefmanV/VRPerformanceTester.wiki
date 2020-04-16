# Virtual Reality Performance 


![Test with 10.000 spheres, 1000 triangles per sphere (10M tris total))](https://user-images.githubusercontent.com/53154762/79421708-a90c7800-7fbb-11ea-9dc7-d414d2f4754d.PNG)
## Description

Virtual Reality has been upcoming for the last few years and a lot of different VR-headsets have been released like the Oculus Rift, HTC Vive and the PlayStation VR. A VR-headset contains two displays, one for each eye. This means that every object is rendered twice. To get a smoothly running game a lot of optimization is required.
 The oculus rift display refreshes at 90 frames per second. The high refresh rate is needed to prevent users from getting motion-sick (Eassa Kidwell, 27 April 2018). 

The two biggest performance reducers of VR are:
* The number of draw calls
* The number of triangles in a scene

The implementation of the Oculus integration is done by [this tutorial](https://developer.oculus.com/documentation/unity/unity-import/) and the implementation of SteamVR by [the documentation](https://valvesoftware.github.io/steamvr_unity_plugin/articles/intro.html)

**Evaluation Proposal:** Compare in VR (Oculus Rift) the game performance of different objects and scene setups. 

**Relevance:** With VR, every frame must be typically drawn twice, once for each eye. That typically means that every draw call is issued twice, every mesh is drawn twice, and every texture is bound twice. There is also a small amount of overhead that is required to apply distortion and TimeWarp to the final output frame (approximately 2 ms per frame). Since the Rift refreshes frames at 90 Hz, it can be challenging to hit the frame rate consistently (Oculus Developers, n.d)

* Oculus Developers - Guidelines for VR Performance Optimization
https://developer.oculus.com/documentation/native/pc/dg-performance-guidelines/
* Eassa Kidwell (27 April 2018) - How to avoid motion sickness caused by VR headsets while gaming. Retrieved from
https://www.windowscentral.com/how-avoid-motion-sickness-caused-by-vr-headsets-while-gaming
* Frontiers in Psychology (6 November 2018). Retrieved from:
https://doi.org/10.3389/fpsyg.2018.02086
* Unity 3D - Olly’s seven stages of optimizations for mobile VR. Retrieved from
https://unity3d.com/how-to/optimize-mobile-VR-games

## Performing the tests
To make the testing a lot easier and to get more reliable results the testing is automated. Inside the project, there's a Test Runner with a queue that runs multiple tests in a sequence and exports the test results to Excel sheets ([read more about the automated test process](https://github.com/SteefmanV/VRPerformanceTester/blob/master/README.md)). 

The headset that's being used in the tests is the [Oculus Rift](https://www.oculus.com/rift/).


For the test, the following setup is used:
* CPU: [Intel Core i7-7820X](https://tweakers.net/pricewatch/822363/intel-core-i7-7820x-boxed.html)
* GPU: [Asus ROG STRIX-GTX1080-A8G-GAMING](https://tweakers.net/pricewatch/564833/asus-rog-strix-gtx1080-a8g-gaming.html)
* RAM: [32GB (4 x 8)  3000mhz Corsair](https://tweakers.net/pricewatch/1183775/corsair-vengeance-rgb-pro-cmw16gx4m2c3000c15w.html)
* MOBO: [Asus ROG Strix X299-E Gaming](https://tweakers.net/pricewatch/851849/asus-rog-strix-x299-e-gaming.html)

The system is water-cooled by an NZXT Kraken X62 but all overclocking settings are turned off to factory defaults for the tests. 


## Comparing
In total 130 different setups have been tested. The tests can be separated into 3 categories: test with 10k tris/mesh, 10k tris/mesh and 100k tris/mesh. In each category, we first start testing with a low number of total triangles and keep scaling up the amount until the FPS is dropped drastically. 
![Test results 3 setups](https://user-images.githubusercontent.com/53154762/79422975-191bfd80-7fbe-11ea-8336-4c6827fb39c8.PNG)

![All test results in a table](https://user-images.githubusercontent.com/53154762/79424314-3d78d980-7fc0-11ea-929f-8253b8e5df44.PNG)
The image above shows all the results but displayed in a table. 

![Test result 3 setups zoomed in](https://user-images.githubusercontent.com/53154762/79423753-6fd60700-7fbf-11ea-9143-317327eb6a24.png)

