
# Progress from September 8 to September 15

## Progress/Challenges:
- Read the tutorials related to the take-home assessment.
- Discussed some details with Jonathan.
- Ran data pre-processing (exploration, visualization, cleaning).
- Chosen models to be tested: Random forest, CatBoost classifier, pre-trained Roberta (Chemberta)


## Dataset pre-processing
### Data cleaning
The dataset yields tabular data which consists in 10 columns. We get rid of the following columns for the sake of training:
- molecule_chembl_id: Ids of the molecules.
- IC50: related to *pIC50*, which we are trying to predict.
- units: useless in terms of training.
- ro5_fulfilled: same value (True) for all samples.

We hence kept the following features for the rest of the experiment:
- smiles: text data.
- pIC50: continuous data.
- molecular_weight: continuous data.
- n_hba: discrete data.
- n_hbd: discrete data.
- logp: continuous data.

### Data augmentation
To better make use of features and allow for performing classification tasks, we augment the data as follows:
- smiles_fp: embedding for *smiles* data. Calculated using functions provided by [this tutorial](https://projects.volkamerlab.org/teachopencadd/talktorials/T007_compound_activity_machine_learning.html).
- labels: True when *pIC50* > 8, false otherwise.

### Data visualization
We vizualise the data by plotting box-plots to better assess the spread of values. Below is the figure showing categorical data *n_hba* and *n_hbd*:

![n_hba_n_hbd](https://github.com/EmYassir/pIC50_predictor/assets/20977650/0f8d8b7a-0637-4c70-aec5-ebea4f0bed6c)

Molecular weights' values are far greater than those of the remaining continuous values, so we plot them separately:

![molecular_weight](https://github.com/EmYassir/pIC50_predictor/assets/20977650/ec49262e-dc64-458b-b6ef-04256e7131c1)

Finally, the box plots of *logp* and *pIC50*:

![logp_pIC50](https://github.com/EmYassir/pIC50_predictor/assets/20977650/f69f6b79-84e8-482b-8e52-deb58f54d205)

As we can see below, the values of *pIC50* are concentrated around the critical threshold (8) that we are using to classify our samples: 

![pIC50](https://github.com/EmYassir/pIC50_predictor/assets/20977650/2dc76ec3-2c54-42f2-8949-b2f7bde76d85)

Going with regression might not be ideal, as we can achieve good regression performance and yet get bad classification score: the regressor can approach the threshold (8) from both sides (from under or above), which means it can classify correctly or incorrectly depending on which side of the threshold the prediction falls. Therefore, we are moving forward with **treating the problem as a classification task**.

### Data split
We split the dataset into two shards:
* Training set (80% of the data, or 3708 samples).
* Validation set (20% of the data, or 927 samples).

## Models
We run experiments on one baseline and two models. The baseline we chose is the random forest ([Scikit-learn implementation](https://scikit-learn.org/stable/)) as it is suggested by [this article](https://projects.volkamerlab.org/teachopencadd/talktorials/T007_compound_activity_machine_learning.html). The two other models we chose are [CatBoostClassifier](https://catboost.ai/en/docs/concepts/python-reference_catboostclassifier) and [ChemBertA (seyonec/PubChem10M_SMILES_BPE_396_250)](https://arxiv.org/abs/2010.09885). For the latter, we are using [simpletransformers implementation](https://github.com/ThilinaRajapakse/simpletransformers). 

