# **What to Do**

- Visualize molecular structures in an interactive 3D viewer
- Rotate, zoom, and explore molecular geometries directly in your browser
- Future updates will include advanced rendering options and export capabilities
- Step-by-step guide:
1. Select a compound from the **Summary Page**
2. Click on the **3D Visualization** on the left sidebar, this will open the **3D Molecule Viewer**
3. At the bottom of the **3D Molecule Viewer**, there are three options to load in the 3D model of the selected molecule
   1. `SMILES to 3D` - convert the current 2D structure to 3D
   2. `Load SDF` - load and save 3D structure from SDF file (SDF file can include atomic coordinated, providing a more complete representation of the molecule than SMILES string alone; useful to see full stereochemical information)
   3. `Reload` - manually reload structure from database (for if you've already uploaded an SDF file)
4. Optional: select the model to view
  - Stick Model (default)
<img src="https://github.com/user-attachments/assets/8bd5086c-a9b5-4d87-847c-d920e918d6a5" width="30%">
  
  - Sphere Model
<img src="https://github.com/user-attachments/assets/e68d6026-4398-4fc6-85b2-cdfbd0cd6d80" width="30%">

  - Ball-and-Stick Model
<img src="https://github.com/user-attachments/assets/d1b2f00e-aece-4ec8-91e4-1a93977f34b3" width="30%">

  - Wireframe Model
<img src="https://github.com/user-attachments/assets/2f923832-64fa-4c36-9563-a03048a3adeb" width="30%">

5. Have fun! Rotate, zoom, explore, etc.

https://github.com/user-attachments/assets/70c52714-0b9d-47b3-893f-fd096560d004

# **How it Works**

- Utilizes 3Dmol.js
1. Molecule SMILES string is converted to MOL file
   1. OR SDF file of molecule is uploaded
2. 3Dmol.js reads MOL or SDF file and returns an interactive 3D model



### Resource

https://3dmol.csb.pitt.edu/doc/index.html
