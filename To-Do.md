### To Do

- [ ] sanity check model/dataset (3h)
- [ ] first draft data and model interfaces (20m)
- [ ] update documentation
  - [ ] update model interfaces (1h)
  - [ ] tensorflow contribution doc (1h)
  - general contribution docs
    - [ ] how to incorporate existing code (1h)
    - [ ] preprocessing
    - [ ] problem solutions

not necessary

- interface conversion (models and data readers)
  - [ ] allennlp
  - [ ] tensor2tensor

done

- [x] try adapting existing repos docs
```python
class TorchvisionWrapper:
  def __init__(self):
    try:
      import torchvision
    except Exception as ex:
      raise ValueError('missing torchvision: try pip install ...')
```