## Important Notes:

Some interfaces can be diverse and complicated (ie models, data loaders) and one of the main goals of this repository is to gather code in a general way that makes future refactoring easier. It is hard to propose a single interface that works for every use case, and the final interface decisions also depend on who will end up using this repository. For now, one can use "guideline interfaces". 

Guideline interfaces are stub classes you can imitate and do not make restrictions on how your class should work. Since the interface does not restrict, you can inherit from another class at the same time and there wouldn't be any conflicts. In fact, it is recommended to inherit from a popular interface to be compatible with more code (e.g. allennlp model, torch.data.IterableDataset).

```python
class PytorchModelGuideline:
    disk_size = None

    def __init__(self) -> None: pass
    def save(self, model_dir): pass
    def load(self, model_dir): pass
    def learn(self, data_loader, **kwargs): pass
    # optional
    def download_pretrained_weights(self): pass
    def setup_finetune(self): pass
```

Pros

- implementing the recommended functions makes it easy to refactor in the future (e.g. convert into other formats such as the tensor2tensor model, allennlp model, etc.)
- built-in sanity_check function which can test whether all recommended functionality works and the class can be converted into other formats

Cons

- interface is too flexible, though this should be made up for with the sanity_check functions

## Dataset and Data Loader (Guidelines)

To implement a data loader for a new dataset, implement the following:

- abstract class following the same style as DatasetProblemGuideline which implements the downloader
  - inherit from torch.data.IterableDataset or torch.data.Dataset
- class(es) inherited from the above abstract class
- use as_pytorch_dataset and torch.data.DataLoader

Consider the following.

```python
from codebank.common.guidelines import AbstractDatasetProblemGuideline, DatasetProblemGuideline

class MyAbstractDatasetProblem:  # follows AbstractDatasetProblemGuideline
  urls = {} # dict mapping file_name to url
  disk_size = None
  description = None
  citation = None

  def __init__(self, transformer=None):
    self.transformer = transformer

  def download_and_prepare(self, dir_path):
    raise NotImplementedError()

  def iter_raw_examples(self):
    # read directly from the files
    # yields an example (tuple of python variables) (e.g. (question, answer, background))
    raise NotImplementedError()

@pytorch_registry.register_problem('my_problem1')
class MyDatasetProblem1(MyAbstractDatasetProblem):  # follows DatasetProblemGuideline
  n_examples = None
  n_train_examples = None
  n_val_examples = None
  n_test_examples = None

  # recommended
  def __getitem__(self, i):
    # get ith example (should be implemented if possible)
    raise NotImplementedError()
  def __iter__(self): raise NotImplementedError()
  @property
  def shape(self): raise NotImplementedError()
  
  # recommended numpy logic
  def preprocess_example_numpy(self, example, split):  raise NotImplementedError()
  def iter_numpy_examples(self, split): raise NotImplementedError()

  # specific to pytorch
  def preprocess_example_pytorch(self, example, split=TRAIN): raise NotImplementedError()
  def as_pytorch_dataset(self, split=TRAIN): raise NotImplementedError()
  def as_pytorch_dataloader(self, split=TRAIN, **kwargs): raise NotImplementedError()

```

Pros:

- separates preparing data loader logic into a separate class
- separates dataset downloading logic from dataset problem
  - allows for multiple dataset problems using the downloader
  - allows being able to reuse the builder if there needs to be a new problem formulation
- separates preprocessing logic from reading raw examples
- includes meta data that can be added (running sanity_check_problem should automatically determine these values for you)
- compatible with existing pytorch interface
- numpy logic allows for easy conversion for use in either tensorflow or pytorch (at the cost of performance)
- separating the logic into several functions allows for easy extension and integration

Cons:

- less compact due to having many functions
  - this is a trade-off due to the focus on research and the emphasis being easy of refactoring in the future (as opposed to looking the best)


## Model and Trainer (Guidelines)

Similar to data loading, the interfaces for models can be diverse and complicated. For now, to implement models, implement the following.

- layers that inherit pytorch's nn.Module and implement the constructor and forward function
- final model in the same format mentioned for the layers
- write a model class which implements functions from the PytorchModelGuideline
- write a trainer class which implements functions from the PytorchTrainerGuideline
  - you can set a default trainer for the model and a learn implementation that uses it

Consider the following:

```python
from codebank.common.guidelines import PytorchModelGuideline, PytorchTrainerGuideline
from codebank.common.compatibility import model_sanity_check, trainer_sanity_check
from codebank.common import pytorch_registry
from torch import nn

class MyNet(nn.Module):
    def __init__(self, ...)
        ...
    def forward(self, *inputs):
        ...

@pytorch_registry.register_model('my_model')
class MyModel:  # follows PytorchModelGuideline
  disk_size = None  # optional
  def __init__(self) -> None: pass
  def save(self, model_dir): pass
  def load(self, model_dir): pass
  def learn(self, data_loader): pass
  # optional
  def download_pretrained_weights(self): pass
  def setup_finetune(self): pass

@pytorch_registry.register_trainer('my_model/my_trainer')
class MyTrainer: # follows PytorchTrainerGuideline
  def __init__(self, model, optimizer, loss, data_loader, config, callbacks):
    self._model = model
    self._loss = loss
    self._optimizer = optimizer
    self._data_loader = data_loader
    self._config = config
    self._callbacks = callbacks

  def train_step(self): pass
  def train_epoch(self): pass
  def learn(self): pass

model = MyModel()
model_sanity_check(model)
trainer = MyTrainer(model=model, data_loader)
trainer_sanity_check(trainer)
trainer.train()
```

You can run `model_sanity_check(model)` to automatically check if the model is in the ideal format (e.g. are there any missing methods or maybe the model cannot be converted properly to other formats such as the allennlp model).

pros:

- separating the model as a pytorch module makes the code easier to refactor if needed
- separating the model and trainer allows multiple training procedures integrated per model, as well as reusing existing training procedures
- a trainer should be able to train using a pure pytorch nn.Module (easy integration)
- callbacks is a generalization, which can be used for logging, checkpoint saving, etc

cons:


## Loss Functions

Write a class that inherits from the nn.Module like the following (implement the constructor and forward function).

```python
from torch import nn
from codebank.common import pytorch_registry
@pytorch_registry.register_loss('custom_loss')
class CustomLoss(nn.Module):
  def __init__(self):
    super(CustomLoss,self).__init__()
      
  def forward(self, input, target, weights=None):
    loss = torch.mean((input - target)**2)
    return loss
```

pros: follows the pytorch repo's convention

## Metrics

Write a class that inherits from the codebank base class like the following (implement the call, get_metric, and reset function). To use it, it is called after each batch when iterating over a dataset and it aggregates values. To get the final metric value, call the get_metric function. A dictionary is returned in case the metric aggregates more than one value.

```python
from codebank.common.base_class import PytorchMetric
from codebank.common import pytorch_registry
@pytorch_registry.register_loss('my_metric')
class MyMetric(PytorchMetric):
  def __call__(self,
               batch_preds: torch.Tensor,
               batch_targets: torch.Tensor,
               batch_masks: Optional[torch.Tensor]): pass
  def get_metric(self, reset: bool) -> Dict[str, Any]: pass
  def reset(self) -> None:
```
pros:
- follows same metric convention as allennlp
- handles arbitrary dataset size


## Environment

Inherit from the [Env class](https://github.com/openai/gym/blob/master/gym/core.py) from the gym library. Here's a stub outlining the methods you may need to implement.

```python
import gym
from codebank.common import registry
@registry.register_env('my_env')
class MyEnv(gym.core.Env):
  def __init__(self): pass
  def seed(self, seed=None): pass
  def step(self, action): pass
  def reset(self): pass
  def render(self, mode='human'): pass
  def close(self): pass
```

pros: used by OpenAI and tensor2tensor

## Traditional ML Features, Helper Functions, Dataset Baselines

To Do