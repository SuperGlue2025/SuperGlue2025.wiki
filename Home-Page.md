The Homepage is your starting point. Here, you can upload a dataset or select a recent one.
![Screenshot 2025-03-15 192827](https://github.com/user-attachments/assets/a00a4527-c4de-41ba-9eee-485a1cfa9a96)

## **Uploading Molecular Data**

### **What to do**

- Click **Upload CSV** to select a CSV file from your computer.
- Your CSV file should include at least:  
  - A `cmpd_id` column (Compound ID)
  - A `SMILES` column (Simplified Molecular Input Line Entry System)
- Optional: Any number of property columns (e.g., activity, solubility)

### **How it Works**

- Uploaded CSV files are parsed and linked by a shared compound ID and dataset ID.
- SMILES and properties are stored as plain text fields in the database
- The uploaded structures are accessible across all downstream functions