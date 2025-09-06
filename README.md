# 3D Terrain Visualization

This project is a simple, browser-based 3D terrain visualization tool. It uses the powerful `three.js` library to render a 3D mesh from a CSV file containing Digital Elevation Model (DEM) data. The color of the terrain is determined by the slope values in the data, providing an intuitive visualization of the terrain's steepness.

## Features

- **CSV Data Input**: Easily load your own DEM data in CSV format.
- **3D Visualization**: View your terrain in a 3D space with orbit controls.
- **Slope-based Coloring**: The terrain is colored based on slope values, with steeper slopes appearing in red and flatter areas in green.
- **Responsive Canvas**: The visualization canvas automatically resizes to fit your browser window.

## How to Use

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Osman-bin-nasir/3D-Terrain-Visualization.git
    ```
2.  **Open the HTML file:**
    Open the `3d-terrain-visualization.html` file in your web browser.
3.  **Load your data:**
    Click the "Choose File" button to select a CSV file with your DEM data. The CSV file should have the following columns: `x`, `y`, `elevation`, and `slope`. A sample `dem_data.csv` file is included in the repository.

## CSV File Format

The CSV file should be a comma-separated file with the following header:

`x,y,elevation,slope`

Each row should contain the x and y coordinates, the elevation at that point, and the slope at that point.

## Dependencies

- [three.js](https://threejs.org/)
