# **What to Do**

- Search for similar compounds using different similarity metrics (Tanimoto, Russel, Dice, Sokal, Kulczynski, McConnaughey, Cosine)
- Return a list of similar compounds based on the selected metric
- Step-by-step guide:
  1. Select a compound from the **Summary Page**
  2. Click on the **Similarity Search** on the left sidebar
  3. Choose a **similarity metric** from the dropdown menu
  4. (Optional) Adjust the **threshold** for similarity
  5. Click "Search" to find similar compounds
  6. View results in the table below

https://github.com/user-attachments/assets/8c5e9c95-9082-4bf8-b0e2-86ecb9413b5e

# **How it Works**

- Utilizes RDKit's built-in functionality for generating molecular fingerprint to be used in calculating molecular similarity
1. SMILES strings from user-uploaded dataset have been converted into MOL files
2. MOL files used to generate molecular fingerprints
3. RDKit function, `DataStructs.<Similaritymetric>Similarity` applied, calculating the similarity between the selected molecule and all other molecules in the dataset
4. A table is returned with all molecules in the dataset in order of most to least similar

### Resource

**Resource**

https://www.rdkit.org/docs/GettingStartedInPython.html#fingerprinting-and-molecular-similarity