### **How to Use it**

- Click **Upload CSV** to select a CSV file from your computer.
- Your CSV file should include at least:  
  - A `cmpd_id` column (Compound ID)
  - A `SMILES` column (Simplified Molecular Input Line Entry System)
- Optional: Any number of property columns (e.g., activity, solubility)

### **How it Works**

- Uploaded CSV files are parsed and linked by a shared compound ID and dataset ID.
- SMILES and properties are stored as plain text fields in the database
- The uploaded structures are accessible across all downstream functions
