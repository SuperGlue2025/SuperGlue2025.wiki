# **What to Do**
- Calculate/predict physiochemical properties and properties essential to drug discovery (ADMET)
  - **A**bsorption: how the drug enters the body
  - **D**istribution: how the drug goes through the body
  - **M**etabolism: how the drug is processed by the body
  - **E**xcretion: how the drug exits the body
  - **T**oxicity: how dangerous is the drug to the body
  - Physiochemical properties include molecular weight, logP (lipophilicity or the drug's tendency to dissolve in lipids over water), QED (quantitative estimation of drug-likeliness, a holistic metric taking other physiochemical properties into account), etc.
- Compare your molecules to the DrugBank database containing 2579 drugs in a density distribution plot for each of the properties
  - See where your molecule lies along the distribution plots to compare to other molecules in the dataset as well as the drugs int he DrugBank
- Step-by-step guide:
1. Select a compound from the **Summary Page**.
2. Click on the **Properties** on the left sidebar.
3. Click the **Calculate Properties** button in the **Calculated Properties** box in the bottom right.
   - This takes you to the **Predict ADMET Properties** page, where you can look through the predicted properties for the selected molecule that are separated into tables by property type
4. Click on the eye icon next to a property value to view the density distribution plot 
   - *Note: Currently can only compare selected molecule to the DrugBank and are still working on getting both the DrugBank and the user-uploaded dataset on one density plot* 

https://github.com/user-attachments/assets/e07959f1-d8dd-4917-97cf-7fc477c9df16

# **How it Works**
- Utilizes ADMET-ai, an open-source machine learning ADMET prediction platform
  - ADMET-ai is trained on ADMET datasets from the Therapeutics Data Commons
- The `admet_model.predict()` function requires only a molecule's SMILES string and returns 49 properties and the properties' respective DrugBank percentiles

### Resource
https://github.com/swansonk14/admet_ai
