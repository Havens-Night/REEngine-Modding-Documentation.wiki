### Table of Contents

[1. Creating the Library](https://github.com/Havens-Night/REEngine-Modding-Documentation/wiki/How-to-create-a-new-RE-Asset-Library#1-creating-the-library)

[2. Extracting Files](https://github.com/Havens-Night/REEngine-Modding-Documentation/wiki/How-to-create-a-new-RE-Asset-Library#2-extracting-files)

[3. Rendering Thumbnails](https://github.com/Havens-Night/REEngine-Modding-Documentation/wiki/How-to-create-a-new-RE-Asset-Library#3-rendering-thumbnails)

[4. Labeling Assets](https://github.com/Havens-Night/REEngine-Modding-Documentation/wiki/How-to-create-a-new-RE-Asset-Library#4-labeling-assets)

[5. Automating Asset Labeling](https://github.com/Havens-Night/REEngine-Modding-Documentation/wiki/How-to-create-a-new-RE-Asset-Library#5-automating-asset-labeling)

[6. Packaging](https://github.com/Havens-Night/REEngine-Modding-Documentation/wiki/How-to-create-a-new-RE-Asset-Library#6-packaging)

[7. Creating a Diff (Optional)](https://github.com/Havens-Night/REEngine-Modding-Documentation/wiki/How-to-create-a-new-RE-Asset-Library#7-creating-a-diff-optional)
## Requirements

To start, make sure you're using [Blender 4.3.2](https://download.blender.org/release/Blender4.3/) and the latest versions of [RE Asset Library](https://github.com/NSACloud/RE-Asset-Library) (and other RE Addons).

Blender 4.3.2 specifically is recommended because newer versions tend to crash while rendering. (As of writing this at least.)

> [!NOTE]
> If you only want to edit an existing asset library, see steps [4](https://github.com/Havens-Night/REEngine-Modding-Documentation/wiki/How-to-create-a-new-RE-Asset-Library#4-labeling-assets),[5](https://github.com/Havens-Night/REEngine-Modding-Documentation/wiki/How-to-create-a-new-RE-Asset-Library#5-automating-asset-labeling) and [7](https://github.com/Havens-Night/REEngine-Modding-Documentation/wiki/How-to-create-a-new-RE-Asset-Library#7-creating-a-diff-optional).

## 1. Creating the Library

Go to the RE Asset Library addon preferences. (Edit > Preferences > Addons > RE Asset Library)

Click **Create New RE Asset Library**. Choose which game you want to make it for.

Download the list file for your game if you don't already have it. You can see lists for most games by clicking the "Download List Files" button.

Then browse to the list file you downloaded and press OK.

<img width="724" height="460" alt="image" src="https://github.com/user-attachments/assets/3de8b715-272d-480a-82ff-e15f20df252b" />

Wait for set up to finish and the new window to close, then proceed to the next step.

## 2. Extracting Files

Press the **Open RE Asset Library Folder** button in the addon preferences and navigate to the newly created folder for your game.

Open the REAssetLibrary_XXX.blend file, make sure that you're using Blender 4.3.2 to open it.

In the top right in the RE Asset tab (press N if you don't see it), press **Set Game Extract Paths**.
> [!NOTE]
> **You wont see the RE Asset tab unless you have the REAssetLibrary_XXX blend file open.**

Pick the .exe file for your game. It's recommended to change the Extract Path to something like `C:\EXTRACT` so that file paths don't become too long and fail to extract.

Make sure that wherever you're extracting to will have enough space to unpack all files and press OK. (Roughly double the size of the installed game is required)

<img width="965" height="276" alt="image" src="https://github.com/user-attachments/assets/de3b7964-a79b-448e-8061-e0b5c505f223" />

Next, click the **Extract Game Files** button. Leave all options at default and click Extract.

<img width="1086" height="383" alt="image" src="https://github.com/user-attachments/assets/8ac72da0-b5d9-4fd6-b049-9e26d965385e" />

Depending if you're on an HDD or SSD, it may take a while. Just wait until it finishes and the window goes away.

<img width="681" height="390" alt="image" src="https://github.com/user-attachments/assets/7bdc3008-c6d9-406f-8b5a-b081a5ab7112" />

## 3. Rendering Thumbnails

Once everything finishes extracting, click **Render RE Asset Thumbnails**. This may take a long time (around 5-20 minutes) depending on how many assets there are.

> [!NOTE]
> If you close Blender or it crashes, you can click the Render Thumbnails button again and it'll pick up from where ever it left off.

<img width="1311" height="592" alt="image" src="https://github.com/user-attachments/assets/8449d4e3-ec75-4a1a-b40d-aad4ef27f3f2" />

Once it finishing rendering, press the **Fetch RE Asset Thumbnails** button and press OK. This again will take a while, Blender is slow at assigning thumbnails.

<img width="644" height="158" alt="image" src="https://github.com/user-attachments/assets/a88748a9-c753-48a7-91ec-fcc16d2f86cc" />


Finally once that's done, save the blend file with File > Save.

Additionally you may want to clear the RE Mesh Editor texture cache folder.

All textures need to be converted to .dds to be usable by Blender and therefore take additional space.

You can use the **Clear Texture Cache** button in the RE Mesh Editor addon preferences to clear them.

<img width="743" height="539" alt="image" src="https://github.com/user-attachments/assets/32be2912-8ffc-4232-98cb-b9c461910d92" />


## 4. Labeling Assets
Now time for the "fun" part. Labeling everything.

Expand the asset browser window in the bottom right of the asset blend file.

First I'll show the manual way of labeling files.

Press **N** with an asset selected to bring up the asset property panel.
You can set the name here, as well as tags to make an asset searchable by other names.

<img width="1000" height="520" alt="image" src="https://github.com/user-attachments/assets/f5e3b508-81bd-433a-bdee-3c673de0028b" />

To create new categories, press the **+** icon and double click to rename them.

You can assign an asset to a category by clicking and dragging it onto the category.

<img width="762" height="354" alt="image" src="https://github.com/user-attachments/assets/bc6e3935-8bd8-4951-8b0a-7ed63130db23" />

Be sure to save the blend file often as you make changes, as Blender can be unstable sometimes when assigning assets.

Also, be sure to use the "Save Changes To Catalog" button before attempting any scripting in the next section.

<img width="654" height="280" alt="image" src="https://github.com/user-attachments/assets/91f5f25a-73e2-4070-b094-4b8b7c3b9647" />

> [!NOTE]
> You can view the path to a file by hovering over it or by pressing the **Open Asset Location** button. 

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/dd652d59-0903-4293-ab4a-9ad0ad2673f1" />

## 5. Automating Asset Labeling
There's nothing stopping you from labeling everything manually, however the use of scripting can make it easier to label many assets at once.

First off, before doing anything here, press the **Save Changes To Catalog** button (shown above).

This will prevent you from losing any changes you manually entered.

Now open up the asset library folder where the blend file is located. You can also press the **Open Library Folder** button in the RE Asset tab to get there.

Now create a copy of **REAssetCatalog_XXX.tsv** by selecting it and pressing CTRL + C and then CTRL + V.

This will serve as a backup you can revert to in case you break things.

If you're proficient at Excel or Google Sheets, you can open the Asset Catalog TSV files to make changes that way. Just be sure to set the separator type as Tabs when you import and save/download as .tsv when done.

However, I'm not going to cover making changes that way here. Instead I'll be covering scripting changes to the asset catalog via Python.

There's many ways you can do this, you can even do it directly in Blender's text editor. Though I wouldn't recommend that since you can easily undo and lose big parts of your script by mistake.

**Install [Python](https://www.python.org/downloads/) if you don't already have it installed. Make sure to check the box that mentions adding to PATH when installing.**

The [RE Asset Library Collection](https://github.com/NSACloud/RE-Asset-Library-Collection) repo on GitHub has some example scripts that can be used for reference. Click Code > Download Zip.

<img width="748" height="391" alt="image" src="https://github.com/user-attachments/assets/34f7e56c-0c4b-4f0f-9d84-c722852c225c" />

Extract the downloaded zip file where ever you want.

Open the ExtraUtils\Scripts folder. These are scripts I used to make the other asset libraries.

To be entirely honest, they're very janky and cobbled together to get things done quickly.

For that reason, I've made an example script that's a bit easier to follow.

Start by creating a copy of the **EXAMPLEGAME** folder (CTRL C + V) and renaming it to whatever the name of your asset library is.

<img width="497" height="188" alt="image" src="https://github.com/user-attachments/assets/d62b3978-16de-4311-9fbf-372f351cd790" />

Open the new folder and rename the **EXMPL** part of the **generateCatalogOverrides** file to whatever your asset library is.

Now open the renamed catalogOverrides_XXX.py file in Notepad++ or any other text editor.

I've put comments in the file to hopefully explain everything going on.

Start by changing the file paths near the top of the file to where your new asset library is.

<img width="835" height="105" alt="image" src="https://github.com/user-attachments/assets/2d482f91-c858-4e58-bdc2-21ceb5fbb291" />

Next, scroll down to the category list. This assigns assets under certain paths to certain categories.

Add as many entries as you want here to categorize assets. These are categories I used for RE3.

<img width="790" height="340" alt="image" src="https://github.com/user-attachments/assets/36f111d3-13d2-434c-ac48-ab097ec6debf" />

That's all I'm going to cover in this guide in terms of scripting. You can use your brain or look at the other examples to figure out how to do more advanced things.

Now save the file. Hold shift and right click an empty space in File Explorer and choose **Open Powershell Window here**.
<img width="535" height="395" alt="image" src="https://github.com/user-attachments/assets/f795ffce-4e5b-4a1f-8dc1-6fa2b55037fb" />

In the terminal that opens, type `cmd` and press enter.

Then type `ge` and **press tab** to autocomplete the rest of the file name then press enter.

If you did everything correctly, the script should run and say "Generated new catalog:...".

<img width="928" height="359" alt="image" src="https://github.com/user-attachments/assets/1267e13a-4cb0-445f-b79a-03698df2659b" />

Now you can either edit the output path in the script at the top to replace the original catalog file or you can just manually delete the original and rename the edited one.

<img width="291" height="183" alt="image" src="https://github.com/user-attachments/assets/f17d97a1-806f-40e0-9d33-3b3ec3165e7b" />


After replacing the REAssetCatalog_XXX.tsv file, go back into Blender and press the **Reload RE Asset Catalog File** button.

<img width="628" height="268" alt="image" src="https://github.com/user-attachments/assets/58769de2-6fa5-433d-913e-8fe6066c451b" />

If your directory paths were set correctly in the script, you should now see your new categories added.

<img width="1249" height="511" alt="image" src="https://github.com/user-attachments/assets/99937ac1-c321-44c9-b0a9-21b66fcec4c5" />

Continue to add categories to the script and repeat until the **Unassigned** category is almost empty.

## 6. Packaging
Once you've got everything labeled and you're satisfied, you can create an installable package by using the **Package RE Asset Library** button.

This will create a .reassetlib file which you can share. Please submit it to me as an issue on the asset library collection GitHub (or any other way) if you would like them added to the addon.

<img width="330" height="192" alt="image" src="https://github.com/user-attachments/assets/c6e00419-9d8d-4091-b153-bc258c220bc5" />

## 7. Creating a Diff (Optional)
If you're editing an existing asset library already available on the repo, you can log whatever changes you make compared to the original using the "Generate Library Diff" button.

This will generate a file containing all changes which you can send to me as an issue on GitHub.
<img width="829" height="475" alt="image" src="https://github.com/user-attachments/assets/feb9005d-af20-4588-b2e5-e9d546d2e8a3" />
