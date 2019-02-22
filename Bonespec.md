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


