# Bonespec

A `Bonespec` defines a list of bones and their relationships.

Main properties are
- `name`: The name of current bone repository, used as prefix in each of its bones
- `sourcesBaseFolder`: Base folder path (relative to Bonespec.json location) containing Bone files. 
- `destinationBaseFolder`: Folder path (relative to project's root) common to each bone. 
- `bones`: List of `Bone` objects (see below)

Simple use-case scenario: 
- A remote repository with a `Bones` folder next to `Bonespec.json` containing all bones 
- A project with every source file contained in `Sources` folder

`Bonespec.json` would be something like

```javascript
{
  "name": "myBones",
  "sourcesBaseFolder": "Bones",
  "destinationBaseFolder": "Sources",
  "bones":[]
}
```

## Bone

A single bone defines a "template" made of one or more files that needs to be copied to destination project's folder and *resolved* according to parameters.

Each bone can either have its template files or some `subBones`, allowing to create recursive-like structure and avoiding template duplication.

When `murray bone new` command is executed, it will ask for (at least) two parameters:
- a `boneName`, to uniquely identify a bone
- a `name` string, that will be used to replace placeholders. 


Main properties are:
- `name`: The `boneName` of current bone.
- `placeholder`: A `String` in template filenames that will be replaced by `name`
- `createSubfolder`: A `bool` value that, if true, will enclose generated files in a folder named exactly `name`
- `folderPath`: Destination folder path where resolved templates will be installed. If a `destinationBaseFolder` has been specified in main `Bonespec.json`, it will be prepended.
-  `targets`: XCode specific targets that will included installed files. This will probably be removed when Plugins will be implemented
- `description`: A descriptive text that will be printed out with `murray bone list`
- `subBones`: A list of bone names that will be included in current resolution
- `files`: A list of file paths (relative to Bonespec.json) with every file template that needs to be copied and resolved.
- `otherFilesRules`: an array of `ReplacingRules` (see below)