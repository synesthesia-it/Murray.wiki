#Skeletonspec

The `Skeletonspec.json` defines the structure of a *Skeleton* project and has to be included in the root folder of remote project.

It also includes default placeholders for bone replacements and the definitions of bones remotes.

Full example: 

```javascript
{
  "filesToRename" : ["Skeleton.txt"],
  "remoteBones" : [ "https://github.com/synesthesia-it/Bones"],
  "environmentPlaceholders": {
     "mainPlaceholder": "PLACEHOLDER"
   },
  "foldersToRename" : ["Skeleton.xcodeproj"],
  "filePlaceholder" : "Skeleton",
  "scripts": ["sh install.sh"],
  "initGit" : true
}
```

