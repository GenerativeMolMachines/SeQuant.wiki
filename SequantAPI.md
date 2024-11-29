API for getting embeddings based on Sequant autoencoder.
<br>
Inquiry address: 
```
https://ai-chemistry.itmo.ru/api
```

## Endpoint **encode_sequence** (POST)

Returns latent representations of sequences with specified parameters.
<br>
* Parameters:
  * sequences: string - string consisting of input sequences with a delimiter ", ".
  * polymer_type: string - sequence type. Possible values: `protein`, `protein_for_aptamer`, `DNA`, `RNA`.
  * encoding_strategy: string - type of autoencoder for encoding. Possible values: `protein`, `aptamer`. 
  * skip_unprocessable: string  - pseudo boolean, signals ignoring sequences that cannot be processed. If the value is false and there are unprocessable sequencesin the set, will return an error and you should to dp+rop them by ourself. Possible values: `true`, `false`.

* Returns:
  - json:
     * keys: string - processed sequence
     * values: list[float] - encoded vector of latent space whitch consists 46 float values in protein case and 43 in aptamer case.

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
    'Content-Type': 'application/json'
}

sequences = ["CTAG", "ATGC", "AXRT"]
params = {
    'sequences': ', '.join(sequences),
    'polymer_type': 'protein',
    'encoding_strategy': 'protein',
    'skip_unprocessable': 'true',
}

response = requests.post('https://ai-chemistry.itmo.ru/api/encode_sequence', params=params, headers=headers)
result = json.loads(response.content)
print(result)
```
Example output
```
{"ATGC":[-1.6649129390716553,0.023376762866973877,-1.9403706789016724,-21.140609741210938,-2.1114792823791504,-0.10000187903642654,2.9183051586151123,0.16560769081115723,1.1264548301696777,-1.673630714416504,-13.697333335876465,-0.18877822160720825,0.12331342697143555,-0.07901881635189056,-13.201496124267578,0.07942366600036621,0.0659303292632103,27.347652435302734,-2.7983040809631348,-11.18371868133545,0.29436081647872925,9.14220905303955,5.8303117752075195,-3.4023470878601074,-5.881327152252197,0.30283838510513306,-28.45688819885254,6.094910144805908,-0.21218377351760864,-0.1605391800403595,2.1153833866119385,-0.005969226360321045,5.2698163986206055,-17.36748695373535,0.06887106597423553,0.1689569503068924,3.775139808654785,-22.596939086914062,-5.592698574066162,0.0831654965877533,-0.19025751948356628,-0.2272963970899582,-7.42563009262085,8.159278869628906,-0.6660435795783997,-0.6653663516044617]}
```
**WARNING**: The aptamer model (encoding_strategy='aptamer') is currently available, but it is in the early stages of development. Our team strongly discourages its use.

## Endpoint **monomers/{polymer_type}** (GET)

Returns the current set of monomers that were used during Sequant training.
<br>
* Possible values of polymer_type: `protein`, `protein_for_aptamer`, `DNA`, `RNA`.

* Returns:
  - json:
     - list - set of monomers names.

Usage example

Bash
```
curl -X 'GET' \
  'https://ai-chemistry.itmo.ru/api/monomers/protein' \
  -H 'accept: application/json'
```

Python
```
import requests
import json

headers = {
    'accept': 'application/json'
}

response = requests.get('https://ai-chemistry.itmo.ru/api/monomers/protein', headers=headers)
result = json.loads(response.content)
print(result)
```
Example output
```
['K', 'U', 'D', 'H', 'F', 'P', 'O', 'G', 'I', 'Y', 'L', 'C', 'Q', 'W', 'V', 'N', 'T', 'S', 'E', 'R', 'M', 'A']
```

## Endpoint **kernel_info/{polymer_type}** (POST)

Returns the processing parametres of certain polymer_type that were used during Sequant training.
<br>
* Possible values of polymer_type: `protein`, `protein_for_aptamer`, `DNA`, `RNA`.

* Returns:
  - json:
     - max_sequence_length - maximum length value of sequense that can be processed. While setting skip_unprocessable=true in encode_sequence endpoint, all sequences bigger then this value will be ignored.
       - keys: string - `max_sequence_length`
       - values: int - 96 for all models.
     - num_of_descriptors - encoded vector length.
       - keys: string - `num_of_descriptors`
       - values: int - 46 for protein model, 43 for aptamer model.
     - known_monomers - the current set of monomers that were used during Sequant training matches the value returned from monomers/{polymer_type} endpoin.
       - keys: string - `known_monomers`
       - values: list - set of monomers names.
     - polymer_type - polymer type, matches the value passed to the query.
       -- keys: string - `polymer_type`
       - values: string - passed value.


Bash
```
curl -X 'POST' \
  'https://ai-chemistry.itmo.ru/api/kernel_info/protein' \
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
    'Content-Type': 'application/json'
}

response = requests.post('https://ai-chemistry.itmo.ru/api/kernel_info/protein', headers=headers)
result = json.loads(response.content)
print(result)
```
Example output
```
{'max_sequence_length': 96, 'num_of_descriptors': 46, 'known_monomers': ['K', 'U', 'D', 'H', 'F', 'P', 'O', 'G', 'I', 'Y', 'L', 'C', 'Q', 'W', 'V', 'N', 'T', 'S', 'E', 'R', 'M', 'A'], 'polymer_type': 'protein'}
```