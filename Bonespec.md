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

- `folderName`: A `String` optional template value (resolvable against current context) used to name final subfolder of current bone when `createSubfolder` is `true`. If null or not specified, internally defaults to `{{ name }}`

- `folderPath`: Destination folder path where resolved templates will be installed. If a `destinationBaseFolder` has been specified in main `Bonespec.json`, it will be prepended.

-  `pluginData`: A generic object containing plugin-specific data

- `description`: A descriptive text that will be printed out with `murray bone list`

- `isPrivate`: A boolean value that prevents current bone to be listed in `murray bone list`. This is useful for those bones used as subBones by other templates that wouldn't have a significant meaning if used independently.  

- `subBones`: A list of bone names that will be included in current resolution

- `files`: A list of file paths (relative to Bonespec.json) with every file template that needs to be copied and resolved.

- `otherFilesRules`: an array of `ReplacingRules` (see below)

## ReplacingRules

Sometimes, after adding a new bone to your project, it's necessary to update other files that have to "recognize" the new entries.
For instance, on Android, when an `Activity` is added through a Bone, the `manifest.xml` of the entire app needs to be updated with the xml declaration of the activity itself.

This behavior can be achieved with a Replacing Rule, a JSON object made of:
- `filePath`: full path, relative to current execution directory, containing a single file that needs to be updated with a text resolution

- `placeholder`: a string in target file that will be replaced by current text resolution and then re-added again. This can be a comment or anything your programming language can accept without breaking compilation (e.g: `//MURRAY PLACEHOLDER`), or simply a part of your file that will never change (on an Android manifest, that could be the closing tag of the application object, `</application>` 

- `text`: the text (involving *Stencil* text resolution) that will be replaced inside target file. This value is required but is ignored if `fileTemplate` is used (it this case, leave it blank `""`).

- `fileTemplate` : a path (relative to Bonespec.json file) to a file with contents to use instead of `text`. This is useful if replacements is multiline or too complex to be escaped inside a JSON file. If `fileTemplate` has a value, `text` is ignored.
