## Overview
In order to use MonoGame.Aseprite in your project, you'll need to have a reference to **MonoGame.Aseprite.dll** in your project and a refrence to **MonoGame.Aseprite.ContentPipeline.dll** in your Content Pipeline Tool.  

The following instructions show the steps to take when adding MonoGame.Aseprite to your project using Nuget in Visual Studio.  

## Files needed
You can obtain the files needed from Nuget.  If using Visual Studio, you can use the Nuget Package Manager for the project, or using the commands below

**Package Manager**  
```PM> Install-Package MonoGame.Aseprite -Version 1.2.2 ```

**.Net CLI**  
```> dotnet add package MonoGame.Aseprite --version 1.2.2 ```  

[MonoGame.Aseprite Nuget Page](https://www.nuget.org/packages/MonoGame.Aseprite/)  

When the package has finished installing, you should now have a reference to **MonoGame.Aseprite.dll** in your project references.  Next you'll need to add the reference for your Content Pipeline tool.

## Add Content Pipeline Tool Reference  
Depending on which version of MonoGame you are using, you'll need to follow instructions for that version.  Below you can find the instructions for MonoGame 3.7 and MonoGame 3.8

### MonoGame 3.7
After adding the Nuget package, the **MonoGame.Aseprite.ContentPipeline.dll** file is copied to the "\packages\MonoGame.Aseprite.1.2.2\contentFiles\cs\net45\MonoGame.Aseprite.ContentPipeline.References\ folder.  **The "packages" folder can be found in the root of your project folder after you add the NuGet package**. 

In Visual Studio, open the MonoGame Pipeline Tool for your project by double clicking the **Content.mgbc** located in the content folder in the Solution Explorer.  

![open-pipeline-tool](https://github.com/manbeardgames/repository-images/blob/master/monogame-aseprite/wiki/downloading-and-adding-references/open-pipeline-tool.png)  

This will open the MonoGame Pipeline Tool for your project. 

![pipeline-tool](https://github.com/manbeardgames/repository-images/blob/master/monogame-aseprite/wiki/downloading-and-adding-references/pipeline-tool.png)  

Now, you need to add the reference to the **MonoGame.Aseprite.ContentPipeline.dll** to the pipeline tool.  To do so, complete the following steps.

* Click **Content** in the Project box on the top left
* Find **References** in the Properties box located in the bottom left of the window.  You may have to scroll down to find it if your window isn't maximized.
* Click the box to the right of **References**.  If you have no references already added, it should say "None".  This should open the Reference Editor Dialog
* Click the **Add** button at the top right of the Reference Editor Window
* Navigate to the "\packages\MonoGame.Aseprite.1.2.2\contentFiles\cs\net45\MonoGame.Aseprite.ContentPipeline.References\" directory mentioned above.
* Select the **MonoGame.Aseprite.ContentPipeline.dll** and click the **Open** button. This will add it to the list of references in the Reference Editor Window.
* Click the **Ok** button to close the Reference Editor Window
* Close the MonoGame Pipeline Tool window.  If you are asked to save first, choose **Yes** to save.  

### MonoGame 3.8
After adding the NuGet package, you will now have a directory in your solution explorer called **Monogame.Aseprite.ContentPipeline.References**.  This folder is not added to your project folder, instead what is shown in the Solution Explorer is the link to that folder.  Expand the folder, and right click the **Monogame.Aseprite.ContentPipeline.dll** file and select "Open Containing Folder".  The folder that opens, copy the directory path as we'll need this in a moment.  For example, for me the path is "C:\Users\Dart\.nuget\packages\monogame.aseprite\1.2.2\contentFiles\cs\netstandard2.0\MonoGame.Aseprite.ContentPipeline.References", however yours will be different depending on where nuget installs your packages.

Next open the Monogame Pipeline Tool for your project. Now you'll need to add the reference to the **MonoGame.Aseprite.ContentPipeline.dll** to the pipeline tool.  To do so, complete the following steps.

* Click **Content** in the Project box on the top left
* Find **References** in the Properties box located in the bottom left of the window.  You may have to scroll down to find it if your window isn't maximized.
* Click the box to the right of **References**.  If you have no references already added, it should say "None".  This should open the Reference Editor Dialog
* Click the **Add** button at the top right of the Reference Editor Window
* Navigate to the directory we copied above where NuGet installed the packages.
* Select the **MonoGame.Aseprite.ContentPipeline.dll** and click the **Open** button. This will add it to the list of references in the Reference Editor Window.
* Click the **Ok** button to close the Reference Editor Window
* Close the MonoGame Pipeline Tool window.  If you are asked to save first, choose **Yes** to save. 


That's it, if you completed the above steps, you're not good to go.

[Return to home](home)