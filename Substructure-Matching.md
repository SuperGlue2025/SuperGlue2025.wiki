# **What to Do**

- Search for compounds that contain a specific substructure you highlighted
1. From **View Highlights** tab, select a highlight
2. Click on the **Substructure Matching** tool below on the right sidebar
3. Returns a list of compounds from your data set that also contain the selected substructure

https://github.com/user-attachments/assets/d074afcd-b865-4c61-9743-281d876cf400

# **How it Works**

- Utilizes RDKit's `HasSubstructMatch` function
1. SMILES or SMARTS string from the [Highlights and Text Annotations](https://github.com/SuperGlue2025/SuperGlue2025/wiki/Highlights-and-Text-Annotations) data table and is converted to MOL file
2. Converted all SMILES strings into MOL files from user-uploaded dataset
3. `HasSubstructMatch` function is applied - it uses the substructure MOL file and parses through the query molecules' MOL files and returns `True` if the substructure is found and `False` if it isn't
4. The molecules that return `True` will be presented in a list for the user to view


### Resource

https://www.rdkit.org/docs/source/rdkit.Chem.rdchem.html#rdkit.Chem.rdchem.Mol.HasSubstructMatch
