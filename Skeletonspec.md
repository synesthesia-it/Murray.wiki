# Skeletonspec

The `Skeletonspec.json` defines the structure of a *Skeleton* project and has to be included in the root folder of remote project.

It also includes default placeholders for bone replacements and the definitions of bones remotes.

## Options:
- `filePlaceholder`: `String` that will searched in Skeleton's files and folders and replaced with the `name` parameter
- `filesToRename`: array of paths of files that needs to be renamed right after cloning from remote repository
- `foldersToRename`: array of paths of folders that needs to be renamed right after cloning from remote repository
- `initGit`: automatically init an (empty) git repository. Skeleton's git history (`.git` folder) is always deleted right after cloning.
- `scripts`: array of strings representing bash scripts that will be executed at the end of the whole process (cloning + renaming). Scripts are executed on project's root folder.
- `remoteBones`: array of `Repository` urls (with optional branch/version tag) that will be used by `murray bone setup` during project's development. 
- `environmentPlaceholders`: a JSON object containing string key-values, where key is a placeholder in bones text files that always needs to be replaced with its value

### Full example (XCode project): 

```javascript
{
  "filePlaceholder" : "Skeleton",
  "filesToRename" : ["Skeleton.txt"],
  "foldersToRename" : ["SkeletonProject.xcodeproj"],
  "scripts": ["sh install.sh"],
  "initGit" : true,
  "remoteBones" : [ "https://github.com/synesthesia-it/Bones@develop"],
  "environmentPlaceholders": {
     "defaultName": "Synesthesia"
   }
}
```
Example command: `murray skeleton new Synesthesia --git "somegiturl"`
According to this `Skeletonspec.json` file, murray will clone the Skeleton and: 
- Look for a `Skeleton.txt` file and rename it `Synesthesia.txt`
- Look for a `SkeletonProject.xcodeproj` folder and rename it `SynesthesiaProject.xcodeproj`
- Run `sh install.sh` script
- Initialize an empty local git repository.

Later on, when development starts, `murray bones setup` will clone a single bone repository from https://github.com/synesthesia-it/Bones (develop branch)

`murray bone new someBone SomeName` will also look in bone templates for a `{{ defaultName }}` and replace it with `Synesthesia`


