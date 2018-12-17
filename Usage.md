# Usage
## General
Each component of Context Quickie can be enabled/disabled in the workspace settings via the Menu Window -> Preferences -> Context Quickie. All components are disabled by default and must be enabled on demand.

## Beyond Compare
The Beyond Compare component allows you to run Beyond Compare within the Project Explorer depending on the selected items:
* Supported items are files, folders and projects in Eclipse
* If one item is selected you can select it as the left side for comparision or compare it to an already selected left side
* If two items are selected, you can compare it which each other if the selected items are compatible
 * You can compare folders or projects with folders or projects
 * You can compare files which each other
* The left side for comparison is loaded/stored from/to the registry of the current user. You can switch between your Eclipse Workspace and any other file browser (e.g. Explorer) without loosing the left side information.

## Tortoise SVN
The Tortoise SVN component adds the Tortoise SVN entries to the Eclipse context menu of files, folders and projects. The behavior can be controlled via settings:
* You can enable a check to ensure that the currently selected item is included in a SVN working copy. If you run a Tortoise SVN command with an item which is not within a working copy, Tortoise SVN will display an error message.

![Settings: Show Tortoise SVN only if a working copy has been found](https://raw.githubusercontent.com/ContextQuickie/ContextQuickie/master/Images/Usage/ShowOnlyIfWorlingCopyFound.png)
* You can enable including linked resources when calling Tortoise SVN. By default, linked resources are not included.

![Settings: Include linked files and folders](https://raw.githubusercontent.com/ContextQuickie/ContextQuickie/master/Images/Usage/IncludeLinkedFilesAndFolders.png)

## Tortoise SVN Team Provider
This plugin provides a Tortiose SVN based team provider to eclise which forwards the following eclipse operations to the working copy:
* Adding new files
* Copying files
* Moving files

To use the Team Provider in a eclipse project, the project has to be part of a working copy and must be shared via the project context menu:

![Usage: Share project](https://raw.githubusercontent.com/ContextQuickie/ContextQuickie/master/Images/Usage/ShareProject.png)

If a working copy has been found for the project, the "Finish" button is enabed and sharing can be completed:

![Settings: Finish sharing of the project](https://raw.githubusercontent.com/ContextQuickie/ContextQuickie/master/Images/Usage/ShareProject2.png)

## Tortoise Git
The Tortoise Git works in the same way as the Tortoise SVN component but doesn't include a Team Provider plugin.

## Localization support
Localization is currently supported for Tortoise Git and Tortoise SVN with installed language packs. ContextQuickie reads the current language information from the registry and searches for the corresponding dll in the Tortoise Git "Languages" directory. If the required dll exists, ContextQuickie will extract the localized strings from it and display them in the menu.