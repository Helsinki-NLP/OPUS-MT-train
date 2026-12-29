# opus+bt-2020-05-23.zip

* dataset: opus+bt
* model: transformer-align
* source language(s): en
* target language(s): syr
* model: transformer-align
* pre-processing: normalization + SentencePiece (spm1k,spm1k)
* download: [opus+bt-2020-05-23.zip](https://object.pouta.csc.fi/OPUS-MT-models/en-syr/opus+bt-2020-05-23.zip)
* test set translations: [opus+bt-2020-05-23.test.txt](https://object.pouta.csc.fi/OPUS-MT-models/en-syr/opus+bt-2020-05-23.test.txt)
* test set scores: [opus+bt-2020-05-23.eval.txt](https://object.pouta.csc.fi/OPUS-MT-models/en-syr/opus+bt-2020-05-23.eval.txt)

## Training data:  opus+bt

* en-syr: Ubuntu (70) 
* en-syr: total size = 70
* unused dev/test data is added to training data
* total size (opus+bt): 10970


## Validation data

* en-syr: bible-uedin, 15899
* total size of shuffled dev data: 15899

* devset = top 2500  lines of bible-uedin.src.shuffled!
* testset = next 2500  lines of bible-uedin.src.shuffled!
* remaining lines are added to traindata

## Benchmarks

| testset               | BLEU  | chr-F |
|-----------------------|-------|-------|
| bible-uedin.en.syr 	| 49.6 	| 0.681 |

## License

<!-- opus-mt-license -->
The models are released under the
[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) (primary license).
They were first released under the
[Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/)
(CC-BY 4.0) and remain available under that license as well.
You may use them under the terms of either license.

SPDX-License-Identifier: Apache-2.0 OR CC-BY-4.0
