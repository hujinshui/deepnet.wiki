A deepnet model can be trained by creating the following three files and passing them as arguments to deepnet/trainer.py

1.  Model : Specifies the model's structure and hyperparameters.
2.  Trainer : Specifies the training algorithm and stopping conditions.
3.  Evaluation : Specifies the evaluation method (to be used while training).

For example, 
```bash
cd deepnet
python trainer.py examples/ff/model.pbtxt examples/ff/train.pbtxt examples/ff/eval.pbtxt
```