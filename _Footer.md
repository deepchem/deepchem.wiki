from rdkit import Chem
from rdkit.Chem import AllChem, Descriptors
from rdkit.Chem.Draw import MolToImage

# Define the SMILES structures of Meloxicam and a model peptide for Serratiopeptidase
meloxicam_smiles = "CN1C(=O)C2=C(N=C(S2)C3=CC=C(C=C3)S(=O)(=O)N)C1=O"
serratiopeptidase_peptide_smiles = "CC(C)C(C(=O)O)NC(=O)C(CO)NC(=O)C(CS)NC(=O)CC(C)C"

# Convert SMILES to RDKit molecule objects
meloxicam = Chem.MolFromSmiles(meloxicam_smiles)
serratiopeptidase = Chem.MolFromSmiles(serratiopeptidase_peptide_smiles)

# Generate 3D conformers
AllChem.EmbedMolecule(meloxicam, AllChem.ETKDG())
AllChem.EmbedMolecule(serratiopeptidase, AllChem.ETKDG())

# Calculate basic molecular properties
meloxicam_mw = Descriptors.MolWt(meloxicam)
serratiopeptidase_mw = Descriptors.MolWt(serratiopeptidase)

print(f"Meloxicam Molecular Weight: {meloxicam_mw} g/mol")
print(f"Serratiopeptidase Model Peptide Molecular Weight: {serratiopeptidase_mw} g/mol")

# Generate molecular images
meloxicam_img = MolToImage(meloxicam, size=(300, 300))
serratiopeptidase_img = MolToImage(serratiopeptidase, size=(300, 300))

# Display images
meloxicam_img.show()
serratiopeptidase_img.show()