# aenUtils.js Documentation

## Overview

`aenUtils.js` is a utility module designed for encoding and saving campaign data into a custom binary file format with the `.aen` extension. It includes functions to handle campaign metadata, scenes, and resource optimization.

## Constants

### `AEN_MAGIC`

- **Type**: `number`
- **Value**: `0x41454e01`
- **Description**: A constant representing the magic number used to identify the `.aen` file format. It encodes the string "AEN1".

## Functions

### `saveToFile(campaignData)`

- **Description**: Saves a campaign object to a `.aen` file. The function takes a campaign object, deduplicates its resources, and calculates the size of the binary file before encoding the data into an `ArrayBuffer`.
  
- **Parameters**:
  - `campaignData` (Object): The campaign object containing metadata, notes, and scenes to be saved.
    - `metadata` (Object): Contains information about the campaign.
      - `name` (string): The name of the campaign.
      - `createdOn` (Date): The date the campaign was created.
    - `notes` (string): Additional notes about the campaign.
    - `scenes` (Array): An array of scene objects that contain:
      - `name` (string): The name of the scene.
      - `description` (string): A description of the scene.
      - `tileset` (Array): An array of tile references.
      - `spriteset` (Array): An array of sprite references.
      - `tilemap` (Array): A 2D array representing the tile layout.
      - `npcs` (Array): An array of NPC objects where each object contains:
        - `name` (string): The NPC's name.
        - `role` (string): The NPC's role.

- **Returns**: None (saves the campaign data to a file).

### `loadFromFile(file)`


- **Description**: Loads a `.aen` file into a campaign object. This asynchronous function reads the file and reconstructs the campaign data from its binary representation.

  

- **Parameters**:

  - `file` (File): The `.aen` file to load.


- **Returns**: 

  - A `Promise<Object>`: Resolves to the campaign object with the following structure:

    - `metadata` (Object):

      - `name` (string): The name of the campaign.

      - `createdOn` (Date): The date the campaign was created.

    - `scenes` (Array): An array of scene objects reconstructed from the file.

### Internal Functions

#### `deduplicateResources(scene)`

- **Description**: This function is expected to handle deduplication of resources within a scene. 
- **Parameters**:
  - `scene` (Object): The scene object to process.
- **Returns**: A scene object with deduplicated resources.

## Usage Example

```javascript
const campaignData = {
    metadata: {
        name: "Epic Adventure",
        createdOn: new Date()
    },
    notes: "This is a sample campaign.",
    scenes: [
        {
            name: "Forest",
            description: "A dense forest filled with mysteries.",
            tileset: [1, 2, 3],
            spriteset: [4, 5],
            tilemap: [[1, 2], [3, 4]],
            npcs: [
                { name: "Guardian", role: "Protector" },
                { name: "Trader", role: "Merchant" }
            ]
        }
    ]
};

aenUtils.saveToFile(campaignData);

// Save the campaign data to a file

aenUtils.saveToFile(campaignData);


// Load a campaign from a file input (assuming you have a file input element in your HTML)

const fileInput = document.querySelector('input[type="file"]');

fileInput.addEventListener('change', (event) => {

    const file = event.target.files[0];

    

    aenUtils.loadFromFile(file)

        .then(campaign => {

            console.log("Campaign Loaded:", campaign);

        })

        .catch(error => {

            console.error("Error loading campaign:", error);

        });

});
```