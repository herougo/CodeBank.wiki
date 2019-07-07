## Data Loader
## Model
## Trainer
## Loss Functions

(follow tensor2tensor style)

## Metrics
## Environment

Inherit from the [Env class](https://github.com/openai/gym/blob/master/gym/core.py) from the gym library. Here's a stub outlining the methods you may need to implement.
```python
class MyEnv(gym.core.Env):
    def __init__(self):
    def seed(self, seed=None):
    def step(self, action):
    def reset(self):
    def render(self, mode='human'):
    def close(self):
```