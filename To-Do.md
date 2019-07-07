### To Do

- [ ] tensorflow contribution doc
- general contribution docs
  - [ ] preprocessing
  - [ ] problem solutions
- [ ] adapting existing repos docs
```python
class TorchvisionWrapper:
  def __init__(self):
    try:
      import torchvision
    except Exception as ex:
      raise ValueError('missing torchvision: try pip install ...')
```
- interface conversion (models and data readers)
  - [ ] allennlp
  - [ ] tensor2tensor