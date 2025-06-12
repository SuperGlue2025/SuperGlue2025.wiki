# **What to do**

- Select atoms or substructures to visually mark them of interest in the compound.
- Add comments to highlighted regions to describe reactions, hypotheses, or notes.
- View all highlights and annotations for the selected compound.
- Step-by-step guide:
  1. Select a compound from the **Summary Page**.
  2. Click on the **Annotate** on the left sidebar.
  3. Use the Ketcher **select tool** to select atoms or substructures.
  4. Click "**Capture**" to capture the selection.
  5. Add a comment in the text box to describe the highlight. *Note: User can either add a highlight or a text annotation, or both.*
  6. Click "**Save Annotation**" to save your highlight. *Note: Please do not use the Ketcher highlight function to highlight because it will not save the highlight.*
  7. View all saved highlights by clicking "**View Highlights**" on the left sidebar. *Note: For now this is a separate tab, but in the future they will be integrated into one for easier access.*
  8. All highlights associated with the compound will be displayed in a table. Select a highlight to view it on Ketcher. *Note: Text displayed in the table is the comment you added when saving the highlight. If you did not add a comment, it will display system-generated highlight_id with italic text.*
  9. *(Planned)* Edit or delete existing highlights.

https://github.com/user-attachments/assets/c2bbe5fc-dbf2-4ed1-beb3-d75d030af688

# **How it Works**

- Atom and bond selections are captured using Ketcher's API:
  - `ketcherInstance.editor.selection()` to get atom and bond orders
  - `ketcher.editor.highlights.create({atoms, bonds, color})` for highlights
- The selections are saved to a table in the backend database with the following column titles:
  - `id`
  - `dataset_id`
  - `molecule_id` (i.e. `cmpd_id`)
  - `smiles` 
  - `highlighted_atoms` (based on canonical ordering from `ketcherInstance.editor.selection()`)
  - `highlighted_bonds` (same as highlighted_atoms)
  - `highlight_smiles` (from atoms and bonds ordering matched up with original smiles string)
  - `highlight_smarts` (converted from smiles)
  - `annotation_text` 
  - `timestamp`
- Text-based annotations also saved into the table
  - Super-Glue supports storing multiple annotations per molecule, enabled by a separate table per annotation in the database
- Can select saved annotations to reconstruct the highlights in Ketcher and/or use the `highlighted_smiles` or `highlighted_smarts` patterns to find other molecules in your uploaded dataset with the same substructure (see [Substructure Matching](https://github.com/SuperGlue2025/SuperGlue2025/wiki/Substructure-Matching))