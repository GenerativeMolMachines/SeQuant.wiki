## SequantAPI

API for getting embeddings based on Sequant autoencoder.

Usage example

Bash
```
curl -X 'POST' \
  'https://ai-chemistry.itmo.ru/api/encode_sequence?sequences=ATGC&polymer_type=protein&encoding_strategy=protein&skip_unprocessable=true' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d ''
```

Python
```
import requests
import json
import pandas as pd

headers = {
    'accept': 'application/json',
    'Content-Type': 'application/json',
}

sequences = ["CTAG", "ATGC", "AXRT"]
dna_fin_data = pd.DataFrame()
params = {
    'sequences': ', '.join(sequences),
    'polymer_type': 'protein',
    'encoding_strategy': 'protein',
    'skip_unprocessable': 'true',
}

response = requests.post('https://ai-chemistry.itmo.ru/api/encode_sequence', params=params, headers=headers)
assert response.status_code == 200
result = json.loads(response.content)
print(result)
```

## Endpoint **encode_sequence**

Returns generated embeddings of sequences with specified parameters.
<br>
* Parameters:
  * sequences: string - string consisting of input sequences with a delimiter ", ".
  * polymer_type: string - sequence type. Possible values: `protein`, `protein_for_aptamer`, `DNA`, `RNA`.
  * encoding_strategy: string - type of autoencoder for encoding. Possible values: `protein`, `aptamer`. 

* Operating logic:
  
  * First, a list of available descriptor names is determined using **Chem.rdMolDescriptors.Properties.GetAvailableProperties()**;
    
  * Next, an empty array descriptors_set of size (0, num_descriptors) is created, where num_descriptors is the number of descriptors;
    
  * Then for each value in the dictionary **self.monomer_smiles_info**:
    - A “molecule” is created from a SMILES string using **Chem.MolFromSmiles()**;
    - Descriptors for a given molecule are calculated using **get_descriptors.ComputeProperties()**;
    - The resulting descriptors are added to **descriptors_set**.
  
  * If **self.normalize** is True (the default value is True), then descriptors are normalized using **self.scaler.fit_transform(descriptors_set)**.
    - Used **MinMaxScaler** from sklearn package 
(self.scaler = MinMaxScaler(feature_range=self.feature_range), feature_range: tuple[int, int] = (-1;1));

  * Subsequently, data is extracted from the file **energy_data.csv**, which contains DFT descriptors for each amino acid in **self.monomer_smiles_info**;

* Then, using the “Aminoacid” column, indexes are set for the rows of the **energy_data** dataset;

* If **self.normalize** is True (the default value is True), then descriptors are normalized using **self.scaler.fit_transform(descriptors_set)**.
    - Used **MinMaxScaler** from sklearn package 
(self.scaler = MinMaxScaler(feature_range=self.feature_range), feature_range: tuple[int, int] = (-1;1));

* The resulting **scaled_energy_set** is concatenated with **descriptors_set**. The obtained results are stored as a DataFrame **self.descriptors** with columns descriptor_names and indexes from the **self.monomer_smiles_info** dictionary keys.
<br>

## Class method **filter_sequences**

The method filters the sequences **self.sequences** fitted during class initialization based on the maximum sequence length **self.max_length** (default value int = 96) and the presence of sequence monomers in the dictionary **self.monomer_smiles_info**.
<br>
* Input data:
  * self - class instance; 
  * shuffle - bool, default value True: flag to shuffle the list.

* Operating logic:
  * A list of **all_sequences** is created containing unique upper case sequences from **self.sequences** where the sequence length does not exceed **self.max_length**;
  * Further filtering is done by checking that each sequence from **all_sequences** contains only monomers from **self.monomer_smiles_info.keys()**. The filtered sequences are added to the list of **self.filtered_sequences**;
  * If the **ignore_unknown_monomer** parameter is False, and the lengths of the initial and final list are not equal, an error is output;
  * If the **shuffle** parameter is True, the filtered list is randomly shuffled using **random.sample**.
<br>

## Class method **define_prefix**

The method determines the prefix for sequence monomers based on the polymer type specified in **self.polymer_type**. In the current version the only polymer type available is **protein**.
<br>
* Input data:
  * self - class instance.

* Operating logic:
  * It is checked that self.polymer_type is in the ['protein', 'DNA', 'RNA'] list. If not, an exception is raised with a message about possible values.
  * A value is assigned to the **self.prefix** attribute according to the polymer type:
    * For type 'protein' - the prefix is left empty.
    * For 'DNA' type - prefix is set as 'd'.
    * For 'RNA' type - prefix is set as 'r'.
<br>

## Class method **model_import**

Method initializes the pre-trained convolutional autoencoder model. In the current version, only the model for proteins is available.
<br>
* Input data:
  * self - class instance.

* Operating logic:
  * The method loads the pre-trained model from the specified **self.model_folder_path**;
  * The name of the layer that will be used to extract the model output is set to 'Latent';
  * A new model **self.model** is created, which takes as inputs the inputs of the pre-trained model and outputs an output layer named 'Latent'.
<br>

## Class method **sequence_to_descriptor_matrix**

The method converts a single sequence into a matrix of descriptors.
<br>
* Input data:
  * self - Class instance;
  * sequence (str) - letter string of sequence monomers.

* Operating logic:
  * A rows variable equal to the number of columns in **self.descriptors** is initialized;
  * An empty **sequence_matrix** with the form (0, rows) is created;
  * For each monomer in the sequence:
    - Descriptors for the monomer from **self.descriptors** are obtained;
    - The descriptors are converted to a tensor and added to the **sequence_matrix**. (column names are descriptor names, rows are monomers);
  * The **sequence_matrix** is transposed (column names contain monomials, row names contain descriptor names);
  * If the number of columns in **sequence_matrix** is less than 96, -1 values are added to the matrix until the matrix is filled to 96.

* Return value:
  * Tensor with form (max_sequence_length, num_of_descriptors).
<br>

## Class method **encoding**

Converts a sequence list into a descriptor tensor.
<br>
* Input data:
  * self - class instance.

* Operating logic:
  * An empty **container** list is initialized;
  * For each sequence in the list **self.filtered_sequences**.
a matrix of descriptors is created using the **sequence_to_descriptor_matrix()** method.
the resulting matrix is added to the **container** list;
  * The attribute self.encoded_sequences is assigned the total value of the container list;   

* Return value:
  * The method returns the **encoded_sequences** attribute.
<br>

## Class method **generate_latent_representations**

The method creates latent representations for each sequence.
<br>
* Input data:
  * self - class instance.

* Operating logic:
  * The **encoding()** method is used to create a list of descriptor matrices for each sequence (each sequence has its own matrix, where columns are monomer names and rows are descriptor names);
  * Using the **predict()** method of the **self.model** attribute (the model created by the **model_import()** method), latent representations (output layer values - “Latent”, of the model) are predicted;
  * If **self.add_peptide_descriptors** takes the value True (default value is False): peptide descriptors generated by the **define_peptide_generated_descriptors()** method are added to the latent representations.

* Return value:
  * Latent representations.
<br>

## Class method **define_peptide_generated_descriptors**

Creates peptide descriptors using the Peptides package.
<br>
* Input data:
  * self - class instance.

* Operating logic:
  * DataFrame **peptide_descriptors** is created;
  * For each **seq** sequence in **self.filtered_sequences**:
    - Descriptors are generated for the peptide represented by the **seq** sequence using **peptides.Peptide(seq).descriptors()**;
    - The result is added to **peptide_descriptors**;
  * DataFrame column names are stored in **self.peptide_descriptor_names**;
  * The DataFrame is converted to a numpy array and stored in **self.peptide_descriptors**;
  * If the **normalize** parameter is True:
    - Descriptors are normalized using **self.scaler**.

* Return value:
   numpy array of generated peptide descriptors - **self.peptide_descriptors**.
<br>

## Class method **add_monomers**

Allows new monomers to be added to the dictionary of standard monomers. Possible error due to missing information in the **energy_data** dataset. To apply the function, it is necessary to complete the dataset or manually remove DFT descriptors from the **generate_rdkit_descriptors** method.
<br>
* Input data:
  * self - class instance;

* Required data when initializing the class:
  * self.new_monomers: list[dict] = [] - list of dictionaries with new monomers in format 
  {'name': 'str', 'class': 'protein/DNA/RNA', 'smiles': 'str'};
  * self.ignore_unknown_monomer: bool = False - flag to ignore unknown monomers;

* Operating logic:
  * If ignore_unknown_monomer flag is False:
    * For each item in the **self.new_monomers** list:
      * The monomer name **name** and class **class** are retrieved;
      * The prefix 'r' for the class 'RNA' and 'd' for the class 'DNA' is set;
      * A prefixed name is formed;
      * If the name does not exist in the self.monomer_smiles_info dictionary:
        * An entry is added to the dictionary: self.monomer_smiles_info[name] = item['smiles'].
<br>

## An example of using the **generate_latent_representations()** method.

```python
import pandas as pd
from app.sequant_tools import SequantTools

max_peptide_length = 96
polymer_type = 'protein'
seq_list = ['Atgc', 'GC', 'YYGT']
seq_df = pd.DataFrame()

mon1 = {'name': 'A', 'class': 'protein', 'smiles': ''}
mon2 = {'name': 'Y', 'class': 'DNA', 'smiles': 'CCC(C(=O)O)'}
mon3 = {'name': 'I', 'class': 'protein', 'smiles': 'C'}

new_monomers = [mon1, mon2, mon3]

sqt = SequantTools(
   sequences=seq_list,
   polymer_type=polymer_type,
   max_sequence_length=max_peptide_length,
   model_folder_path=r'../app/utils/models/nucleic_acids',
   new_monomers=new_monomers
)

X = sqt.generate_latent_representations()
print(X)
```

Result:

```python
[[ 0.01442203, ..., 0.05054794]
 [-0.01018154, ..., 0.07343792]
 [ 0.01396738, ..., 0.0524387 ]]
```
<br>

## Example of using a class to solve a classification problem (dividing peptides into the antibacterial and non-antibacterial):

```python
import pandas as pd
import numpy as np

from sklearn.metrics import accuracy_score
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from app.sequant_tools import SequantTools

max_peptide_length = 96
polymer_type = 'protein'

labeled_data = pd.read_csv('../Data/AMP_ADAM2.txt', on_bad_lines='skip')
labeled_data_seqs = labeled_data['SEQ'].to_list()
sqt = SequantTools(
   sequences=labeled_data_seqs,
   polymer_type=polymer_type,
   max_sequence_length=max_peptide_length,
   model_folder_path=r'../app/utils/models/proteins'
)

features = sqt.generate_latent_representations()
labels = np.array(labeled_data['Antibacterial'])

x = features
y = labels

X_train, X_test, y_train, y_test = train_test_split(x, y, test_size=0.2, random_state=42)

model_rfc = RandomForestClassifier(n_estimators=1000, random_state=0)
model_rfc.fit(X_train, y_train)

y_pred = model_rfc.predict(X_test)

print(accuracy_score(y_test, y_pred))
```
