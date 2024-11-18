# sceneManager.js Documentation

## Overview

`sceneManager.js` is a module that manages the loading and unloading of scenes. It handles scene transitions, loads associated HTML, CSS, and JavaScript files, and maintains the current scene state. The `SceneManager` class provides methods to load new scenes, retrieve data from the current scene, and clean up resources from the previous scenes.

## Class: `SceneManager`

### Properties

- **currentScene**: 
  - **Type**: `string`
  - **Description**: The name of the currently loaded scene.

- **sceneData**: 
  - **Type**: `Object`
  - **Description**: An object that holds the data for the currently loaded scene.

### Methods

#### `constructor()`

- **Description**: Initializes a new instance of the `SceneManager` class, setting the initial values for `currentScene` and `sceneData`.

#### `async loadScene(sceneName, data = {})`

- **Description**: Loads a new scene by its name. It prevents loading the same scene multiple times and clears the previous scene's content.
  
- **Parameters**:
  - `sceneName` (string): The name of the scene to load.
  - `data` (Object, optional): Data to pass to the new scene (default is an empty object).

- **Returns**: None.

#### `async loadSceneDepends(sceneName)`

- **Description**: Loads the HTML, CSS, and JavaScript dependencies for the specified scene.
  
- **Parameters**:
  - `sceneName` (string): The name of the scene whose dependencies are to be loaded.

- **Returns**: None.

#### `getSceneData()`

- **Description**: Retrieves the data associated with the currently loaded scene.
  
- **Returns**: 
  - `Object`: The data for the current scene.

#### `removeSceneDepends()`

- **Description**: Cleans up the resources associated with the current scene by removing its JavaScript and CSS dependencies from the document.

- **Returns**: None.

## Usage Example

Here’s an example of how to use the `SceneManager` class:

```javascript
// Create an instance of SceneManager
const sceneManager = new SceneManager();

// Load the main menu scene with optional data
sceneManager.loadScene('lobby', { roomCode });

// Later, to get the data from the currently loaded scene
const currentSceneData = sceneManager.getSceneData();
console.log("Current Scene Data:", currentSceneData);

// Load another scene
sceneManager.loadScene('gameScene', { level: 1 });