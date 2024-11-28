## SequantAPI

API for getting embeddings based on Sequant autoencoder.

## Endpoint **encode_sequence**

Returns latent representations of sequences with specified parameters.
POST request.
<br>
* Parameters:
  * sequences: string - string consisting of input sequences with a delimiter ", ".
  * polymer_type: string - sequence type. Possible values: `protein`, `protein_for_aptamer`, `DNA`, `RNA`.
  * encoding_strategy: string - type of autoencoder for encoding. Possible values: `protein`, `aptamer`. 
  * skip_unprocessable: string  - pseudo boolean, signals ignoring sequences that cannot be processed. If the value is false and there are unprocessable sequencesin the set, will return an error. Possible values: `true`, `false`.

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

headers = {
    'accept': 'application/json',
    'Content-Type': 'application/json',
}

sequences = ["CTAG", "ATGC", "AXRT"]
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

WARNING: The aptamer model (encoding_strategy='aptamer') is currently available, but it is in the early stages of development. Our team strongly discourages its use.

## Endpoint **monomers/{polymer_type}**

Returns the current set of monomers that were used during Sequant training.
GET request.
<br>
* Possible paths: `protein`, `protein_for_aptamer`, `DNA`, `RNA`.

Usage example

Bash
```
curl -X 'GET' \
  'http://77.234.216.102:5899/monomers/protein' \
  -H 'accept: application/json'
```

Python
```
import requests
import json

headers = {
    'accept': 'application/json'
}

response = requests.get('http://77.234.216.102:5899/monomers/protein', headers=headers)
assert response.status_code == 200
result = json.loads(response.content)
print(result)
```

