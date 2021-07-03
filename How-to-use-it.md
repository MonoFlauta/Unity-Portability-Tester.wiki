## Set Up

1. Download [this folder](https://github.com/MonoFlauta/Unity-Portability-Tester/tree/main/Assets/UnityPortabilityTester) and add it to your project.
2. Run the tests for the first time having this folder.
![](https://monoflauta.com/wp-content/uploads/2021/06/UnityPortabilityTesterRunTests.png)

## Check Portability On Prefabs

1. Create a "PrefabsToTestPortabilityData" by doing right click on the Project Window and selecting Create>Unity Portability Tester>Create PrefabsToTestPortability. (You can have multiple of these in the project, the tool will search for all of them).
2. Set up the prefabs you want to test
![](https://monoflauta.com/wp-content/uploads/2021/06/UnityPortabilityTesterPrefabsToPortability.png)
3. Run the tests!

## Check Portability On Prefabs By Folder

1. Create a "FoldersOfPrefabsToTestPortabilityData" by doing right click on the Project Window and selecting Create>Unity Portability Tester>Create FoldersOfPrefabsToTestPortability. (You can have multiple of these in the project, the tool will search for all of them).
2. Set up the paths you want to test
3. Run the tests!

## Set Constraint Path

The constraint path is the max route you can set the assets this one use. For example, you could put:
Assets/MyFeature/
And every asset the prefab uses should be inside that folder.

## Set External Resources Path

In the Settings Scriptable Object you will be able to set all the extra paths you want to include. For example, you can use this if you have a shared folder.