This wiki provides guidelines on how to contribute ArcGIS Pro Add-in Samples that can be added to the [arcgis-pro-sdk-community-samples](../) repository. 

To contribute samples, it is recommended to have some background on Git and GitHub. 

```
Language:      C# and Visual Basic
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          11/4/2014
ArcGIS Pro:    1.0
Visual Studio: 2013
```
### Submission Process

If you wish to contribute to this website, please fork it on GitHub, push your sample to a named branch, then send a pull request. Please ensure all class files have triple slash comments and you have added the copyright header. Step by step instructions can be found below.

##### Resources
* Download the ArcGIS Pro SDK from [here](../../arcgis-pro-sdk/wiki/Download-ArcGIS-Pro-SDK)
* If you do not have one already, create an account on https://github.com/
* Download and install Git SCM from http://git-scm.com/. (Note: Command line examples explained below use the Git Bash shell included with Git SCM.)

####Step 1 <br>
```Fork``` [this repository](../) to make a copy of it in your account on GitHub. <br>

From [this repo](../), click the ![Fork.PNG](images/ProGuideContributeSamples/Fork.PNG) button at the top right corner. If prompted, select the location where you want to Fork to.

####Step 2 <br>
```Clone``` your fork. This copies the contents of your fork to a location on your machine. <br>

![GitBash](images/ProGuideContributeSamples/git-bash.png)

```
$ cd <local-path>
$ git clone <Git SSH URL for the contributing-to-pro repo your forked>
```

![GenericInformation32.png](images/ProGuideContributeSamples/GenericInformation32.png) Copy the URL to your clipboard using the copy button located in the bottom right of [this repo](../).<br><br>
![GitsshUrl.PNG](images/ProGuideContributeSamples/GitsshUrl.PNG)<br>

####Step 3 <br>
Create a ```Branch```. <br>

![Git Bash](images/ProGuideContributeSamples/git-bash.png)

```
$cd arcgis-pro-sdk-community-samples
$git branch <username>/<add-in-name>
```

Recommended naming convention for the branch is &lt;username&gt;/&lt;add-in-name&gt;. Avoid using spaces or other special characters. / is allowed to differentiate between parts of the branch name.<br>

####Step 4 <br>
```Checkout``` your branch.

![Git Bash](images/ProGuideContributeSamples/git-bash.png)

```
$git checkout <username>/<add-in-name>
```

![GenericInformation32.png](images/ProGuideContributeSamples/GenericInformation32.png) You can accomplish both creating and checking out your branch with a single step in git:

```
$git checkout -b <username>/<add-in-name>
```

####Step 5 <br>
**a.** Open Visual Studio. Create a new ArcGIS Pro Module Add-in Project using the [ArcGIS Pro SDK for .NET Project Template](ArcGIS-Pro-SDK-Sample-Helper#create-a-sample). The project should reside in the appropriate  [ArcGIS Pro Topic folder](ProConcepts-ArcGIS-Pro-Add-in-Samples#arcgis-pro-samples-topics) in the  cloned folder created in step 2.

If you already have an ArcGIS Pro Add-In, then open this project in Visual Studio.

**b.** Turn on the XML Documentation for your sample. You can do that here in the project properties: <br>

![XML-doc.png](images/ProGuideContributeSamples/XML-doc.png)

![GenericInformation32.png](images/ProGuideContributeSamples/GenericInformation32.png)Right click the project node and select ```Properties``` from the context menu choices. In the project Properties dialog, select the ```Build``` tab and turn on ```XML Documentation File``` checkbox. <br>


####Step 6 **(Optional)**<br>
Code your Sample. An [ArcGIS Pro SDK common code assembly](ProConcepts-ArcGIS-Pro-Add-in-Samples#arcgis-pro-sdk-common-code-assembly) is available to use.

If you are using an existing sample, confirm that it is compiles and runs.

####Step 7<br>
Add triple slash comments for the Module class in your sample. At a minimum, the ```Summary``` tag should explain the purpose of the sample. Additionally, the ```Remarks``` tag can be filled with some extra information that you want to share about the sample. To learn more about why this information is needed, refer to the [Elements of an ArcGIS Pro Sample](#elements-of-an-arcgis-pro-sample) wiki.

```csharp
/// <summary>
/// This sample provides a new tab and controls that allow you to set the 
///time in the map view, step through time, and navigate between time 
///enabled bookmarks in the map.
/// </summary>
/// <remarks>
///1. In Visual Studio click the Build menu. Then select Build Solution.
///2. Click Start button to open ArcGIS Pro.
///3. ArcGIS Pro will open. 
///4. Open a map view that contains time aware data. Click on the new 
///Navigation tab within the 
///Time tab group on the ribbon.
///![UI](screenshots/UICommands.png)
///6. Within this tab there are 3 groups that provide functionality to 
///navigate through time.
///7. The Map Time group provides two date picker controls to set the 
///start and end time in the map.
///8. The Time Step group provides two combo boxes to set the time step 
///interval. The previous and next 
///button can be used to offset the map time forward or back by the 
///specified time step interval.
///9.. The Bookmarks group provides a gallery of time enabled bookmarks 
///for the map. Clicking a bookmark in the 
///gallery will zoom the map to that location and time. 
///It also provides play, previous and next buttons that can be used to 
///navigate between the time enabled bookmarks. 
///These commands are only enabled when there are at least 2 bookmarks 
///in the map. Finally it provides a 
///slider that can be used to set how quickly to move between 
///bookmarks during playback.
/// </remarks>
internal class TimeModule : Module
{..
```

####Step 8<br>
Provide a triple slash header for all the classes in your sample. This will help others understand your sample better.

Ideally, you should triple slash comment everything. Remember, others will be reading your comments to understand the purpose of your code.

####Step 9<br>
Open the Config.daml file. Complete the metadata section at the top of this file.  

```xml
<AddInInfo id="{57f1bfc8-4ec8-4178-9000-2a7d2b956cea}" version="1.0" 
		desktopVersion="1.0.1387">
	<Name>Time Navigation</Name>
	<Subject>Map Exploration</Subject>
	<Description>Adds additional controls to navigate through time.</Description>
	<Image>Images\AddinDesktop32.png</Image>
	<Author>ArcGIS Pro SDK Team</Author>
	<Company>Esri</Company>
	<Date>9/3/2014 4:45:39 PM, 2014</Date>
</AddInInfo>
```

To learn more about why this information is needed, refer to the [Elements of an ArcGIS Pro Sample](#elements-of-an-arcgis-pro-sample) wiki.

####Step 10<br>
Add this exact Copyright header to the top of every source file:

###### C&#35;
```csharp
//   Copyright 2015 Esri
//   Licensed under the Apache License, Version 2.0 (the "License");
//   you may not use this file except in compliance with the License.
//   You may obtain a copy of the License at

//       http://www.apache.org/licenses/LICENSE-2.0

//   Unless required by applicable law or agreed to in writing, software
//   distributed under the License is distributed on an "AS IS" BASIS,
//   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//   See the License for the specific language governing permissions and
//   limitations under the License. 
```

###### Visual Basic
```vb
'   Copyright 2015 Esri
'   Licensed under the Apache License, Version 2.0 (the "License");
'   you may not use this file except in compliance with the License.
'   You may obtain a copy of the License at

'       http://www.apache.org/licenses/LICENSE-2.0

'   Unless required by applicable law or agreed to in writing, software
'   distributed under the License is distributed on an "AS IS" BASIS,
'   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
'   See the License for the specific language governing permissions and
'   limitations under the License. 
```

####Step 11 <br>
Compile and run your sample to test it with ArcGIS Pro.

####Step 12 <br>
``Stage`` and ``Commit`` your changes to your local branch.

![Git Bash](images/ProGuideContributeSamples/git-bash.png)

```
$git add --all
$git commit -m "Comment describing change"
```

####Step 13 <br>
``Push`` your branch to your remote repository on GitHub.

![Git Bash](images/ProGuideContributeSamples/git-bash.png)

```
git push origin <username>/<add-in-name>
```

####Step 14 <br>

Submit a pull request. The ArcGIS Pro SDK team will process the pull request.

In your repository on GitHub.com, select your branch. Click the ![Pull Request](images/ProGuideContributeSamples/PullRequest.PNG) link to make a pull request to allow the ArcGIS Pro SDK Team aware of your contribution.  We will collaborate on the pull request.