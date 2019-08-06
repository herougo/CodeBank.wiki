## Rough Notes

### victoresque/pytorch-template

- torch.backends.cudnn.benchmark = True
  - faster for static shapes
  - can result in OOM though
- virtual gradients
pytorch detach??

cons
- train.py only handles 1 pipeline
- train.py is very large
- config loading is sequential
  - also uses magic variables
- logging is not a callback

minor cons
- checkpoint resume path of what?

pros
- has config files for experiments

### allennlp

- pros
- high quality code
- lots functionality
- tons of unittests

cons
- mainly for nlp
- highly coupled, complex architecture (ie steep learning curve to understand the whole thing)

### moemen95/Pytorch-Project-Template

seems pretty good (recommended)

minor cons

- training logic is part of the agent class
- why is the env in DQNAgent just CartPole?
