## Recommended Project Templates and Existing Interfaces

Tensorflow
- https://github.com/vahidk/TensorflowFramework/tree/30a33914c980d0e5828c1534490379c02140d845
- tensor2tensor
- https://github.com/MrGemy95/Tensorflow-Project-Template

Pytorch
- https://github.com/allenai/allennlp/
- https://github.com/IgorSusmelj/pytorch-styleguide
- https://github.com/moemen95/Pytorch-Project-Template

Other Conventions

- for documenting functions where parameters have tensor types, outline the expected shape and reference it when explaining functionality
- For documenting non-trivial utility functions/classes, give a simple example(s) of its use in the doc string; this makes it a lot easier to read for the first time.
```python
hyp = HyperparameterSearcher(
  hyp={
    'lr': [0.1, 0.001], # random sampling is equal probability of the 2 possible values (0.01 and 0.01)
                        # default value is the 0.1 (first element)
    'gamma': lambda: np.random.uniform(0, 1)}, 
  hyp_defaults={'gamma': 0.5}) # overrides default values
list_of_hyp_dict = hyp.default_search(n=1) # list_of_hyp_dict = [{'lr': 0.1, 'gamma': 0.5}]
list_of_hyp_dict2 = hyp.random_search(n=4)
```
