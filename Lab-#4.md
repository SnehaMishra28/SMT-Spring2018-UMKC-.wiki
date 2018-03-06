Name: Sneha Mishra   
Email: smccr@mail.umkc.edu  
Professor: Yongjie Zheng  
[MyGitHub](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/wiki/Lab-%234) 

# Objective  
Create an Eclipse plug-in project. 

# Features
1.   The project is a plug-in project.
1.   The project uses the existing Hello World template.
1.   The project welcomes the user in different languages.

# Steps
## Step 1: Create a plug-in project in Eclipse and use Hello World Template as shown.
![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/createPluginProject.png)
  
![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/createNewPluginProject.png)

![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/createPluginID.png)  

![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/selectHelloWorldTemplate.png)

## Step 2: Update the manifest file of the plug-in project  
![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/pluginManifestOverview.png)  

### Extension Points :- 
![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/extensionPointToPlugin.png)

### Extension Points Definition :-  
![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/addElementToExtensionPoint.png)  

![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/addClassToFriendElement.png)  

![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/extensionPointCodeSnippet.png)  

![](https://github.com/SnehaMishra28/SMT-Spring2018-
UMKC-/blob/master/Labs/Lab4/Documents/addNewChoicesToExtensionPoints.png)

![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/addFriendClassToChoices.png)

![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/addFriendToChoices.png)

### Runtime for the project :-  
![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/addRuntimeForPlugin.png)  

![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/addPluginPackage.png)

## Step 3: Create an Eclipse extension (headless project). 
### Create another plug-in project, with similar steps as mentioned above. This plug-in project is headless, so does not contribute to the UI, and should not use any template provided.  
![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/createExtensionPluginProject.png)  

![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/updateExtensionID.png)

## Step 4: Update the manifest file of the extension plugin project  
### Dependencies :- 
![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/addDependenciesToExtensionPlugin.png)

### Extensions :- 
![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/addFriendToExtension.png)  

![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/addGreeterFriendClass.png)  

![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/greeterClassCodeSnippet.png)  

![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/addMultipleFriendClasses.png)

### Update the Extensions points for each added Extensions :-  
![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/addExtensionPointToExtension.png)

## Step 4: Update the SampleHandler.java file
![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/sampleHandlerCodeSnippet.png)

# Results  
### Output 1: Plug-in Launcher
![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/launchPlugin_Output1.png)  

### Output 2: Plug-in Output
![](https://github.com/SnehaMishra28/SMT-Spring2018-UMKC-/blob/master/Labs/Lab4/Documents/Output2.png)  

# References 
1. https://stackoverflow.com/questions/3924229/adding-existing-project-folders-to-the-project-explorer-in-eclipse
1. http://www.vogella.com/articles/EclipseExtensionPoint/article.html