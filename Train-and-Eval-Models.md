## Training specific model and dataset

```shell
python train_model.py --model_version=resnet18 --dataset=edible-plants
```

If you want to train more than one model or use more than one dataset use the Multi-parameter option
```shell
python train_model.py --model_version=resnet18 --dataset=edible-plants --dataset=marvel
```
This way you'll train two resnet18 models (one for each dataset). Each model is saved in 5 versions:
- 100% (trained on 100% of train dataset)
- 80% (trained on 80% of train dataset)
- 60% (trained on 60% of train dataset)
- 40% (trained on 40% of train dataset)
- 20% (trained on 20% of train dataset)
**Model validation is always done on full test dataset**

##### Parameters:
- `model_version`: version of the model [`resnet18`, `efficientnet`, `densenet`]
- `dataset`: version of the dataset [`edible-plants`, `food101`, `marvel`, `plant-data`, `stanford-dogs`]

#### Saved Model output:
`models/saved_models/{model_version}-{dataset}-{train_skip}.pth`

## Test specific model and dataset

```shell
python test_model.py --model_version=resnet18 --dataset=edible-plants
```

If you want to test more than one model or use more than one dataset use the Multi-parameter option
```shell
python test_model.py --model_version=resnet18 --dataset=edible-plants --dataset=marvel
```

##### Parameters:
- `model_version`: version of the model [`resnet18`, `efficientnet`, `densenet`]
- `dataset`: version of the dataset [`edible-plants`, `food101`, `marvel`, `plant-data`, `stanford-dogs`]
- `weights`: (optional) path to `.pth` file with saved model, if none pasted then default one is used (`models/evals/{model_version}-{dataset}-{train_skip}.pth`) (this option doesn't work if multiple datasets are selected)

Each test is going to produce **3 files** in `models/evals`:
- `{model_version}-{dataset}-{version}.csv` - `.csv` file with F1 and Acc value
- `{model_version}-{dataset}-{version}.txt` - text file with full classification report, saved as latex
- `{model_version}-{dataset}-{version}.png` - confussion matrix