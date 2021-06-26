## Set Up

1. Download [this folder](https://github.com/MonoFlauta/Unity-Portability-Tester/tree/main/Assets/UnityPortabilityTester) and add it to your project.
2. Run the tests for the first time having this folder.
![](https://monoflauta.com/wp-content/uploads/2021/06/UnityPortabilityTesterRunTests.png)
3. Set the prefabs you want to calculate at the "PrefabsToTestPortabilityData" located at UnityPortabilityTesterData.
![](https://monoflauta.com/wp-content/uploads/2021/06/UnityPortabilityTesterPrefabsToPortability.png)
4. Run the tests!

## Set constraint path

The constraint path is the max route you can set the assets this one use. For example, you could put:
Assets/MyFeature/
And every asset the prefab uses should be inside that folder.

## Set External Resources Path

In the Settings Scriptable Object you will be able to set all the extra paths you want to include. For example, you can use this if you have a shared folder.