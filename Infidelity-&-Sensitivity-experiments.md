
## Measure metrics for models

Calculate Infidelity and Sensitivity values for given model and dataset. Measures are calculated for every method available. All experiments are stored in: `experiments/{dataset}/{model_version}-{train_skip}/{metohod}/...`

```shell
python measure_model.py --model_version=resnet18 --dataset=edible-plants --train_skip=100%
```

You can also paste multiple options:
```shell
python measure_model.py --model_version=resnet18 --dataset=edible-plants --dataset=marvel --train_skip=100% --train_skip=80% --method=gradcam
```

This way you're going to measure results for `resnet18` base models, trained on `80%` and `100%` of `ediable-plants` and `marvel` datasets. Measurmenets will be done using `Integrated Gradiens` and `GradCAM` methods. At the end you'll run `1 x 2 x 2 x 2 = 8 processes`.

### WARNING!!!

If you want to calculate results for `Integrated Gradients`, make sure you have __enough memory on your GPU__. Test were run on __GTX 1080 Ti__ with 11GB memory available. That's not enough to calculate metrics for IG with the same number of perturbations as for other methods.

If you don't have enough memory run experiments without `ig` flag:
```shell
python measure_model.py --model_version=efficientnet --method=saliency --method=gradcam --method=deconv --method=gbp
```

##### Parameters:
- `model_version`: version of the model [`resnet18`, `resnet50`, `efficientnet`, `densenet`]
- `dataset`: (optional) version of the dataset [`edible-plants`, `food101`, `marvel`, `plant-data`, `stanford-dogs`] if `None` then all versions are tested (`--weights` parameter is ignored)
- `train_skip`: (optional, default `None`) version of the train dataset size [`100%`, `80%`, `60%`, `40%`, `20%`], if `None` then all versions are tested (`--weights` parameter is ignored)
  - `method`: method to test [`ig`, `saliency`, `gradcam`, `deconv`, `gradshap`, `gbp`]
- `method`: method to test [`ig`, `saliency`, `gradcam`, `deconv`, `gradshap`, `gbp`]
- `weights`: (optional) path to `.pth` file with saved model, if none pasted then default one is used (`models/saved_models/{model_version}-{dataset}-{train_skip}.pth`)
