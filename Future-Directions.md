### General Future Directions

- **expand to more users**
- **extending interfaces to wrap around externally defined interfaces** (e.g. for dataset, consider each datareader implemented in allennlp and be able to convert it into an instance of the standardized Code Bank interface); this allows the collection of datasets across many repos to reuse existing implementations
  - this can also work for environments, models, and algorithms

### Once a Decent Amount of Code Pointers are Collected

- **guideline for recommended ML code style**
- **ML Cheatsheet for various ML functionality**

### Once Code Collection is Large Enough and There is Reasonable Demand

- **search engine for code**
- **maintaining a large ML repo** (like allennlp) with its own internal implementations of vectorizers and other modules
- **easier code submission UI** (e.g. be able to submit code with a link to the problem it solves)

### Complex Future Directions

- **automatically setting up pipelines**
```python
  model = setup_model('deepqlearning', 'cartpole', framework='pytorch', pretrained=False)
  model.train(n_episodes=1_000)
  for envs in env_registry:
      for rl_alg in rl_alg_registry:
          trainer.train()
```