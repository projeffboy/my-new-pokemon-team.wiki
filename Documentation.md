## Site Tags
React, Vite, TS, MobX, JS Prettier styleguide, ES6+ syntax, single-page application, responsive web design

## Directory Info
```
├── src
    ├── components/: React components. Subfolders are for nested components. For example, `footer/` contains all the components that would be found in footer. However, a component that is used in multiple components should be put a `common/` in the appropriate location.
    ├── data/: data about pokemon, abilities, items, etc.
    └── store.js: contains all the state
```

## React Component Hierarchy Tree
<img width="770" alt="image" src="https://github.com/user-attachments/assets/3711fcf7-5750-4858-8c9c-ee8594bbafc6">
Still a work in progress. Generated with ReacTree.

## State
`src/state.js` contains all of the state:
- 6 pokemon
  - pokemon name
  - item
  - 4 moves
  - ability

## Pokemon-related Terminology
* learnset: all of the moves a Pokemon can learn, either through leveling up, inheriting, TM/HM, move tutor, etc.

## VS Code Debugging
`.vscode/launch.json`, where `5173` is the port of the development website:
```json
{
  // Use IntelliSense to learn about possible attributes.
  // Hover to view descriptions of existing attributes.
  // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
  "version": "0.2.0",
  "configurations": [
    {
      "type": "msedge",
      "request": "launch",
      "name": "Launch Edge against localhost",
      "url": "http://localhost:5173",
      "webRoot": "${workspaceFolder}"
    }
  ]
}
```