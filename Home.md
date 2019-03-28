Welcome to the CodeBank wiki!

# Rough Notes

[https://github.com/herougo/RomelCaultProject/wiki/Possible-Things-To-Do](https://github.com/herougo/RomelCaultProject/wiki/Possible-Things-To-Do)

Possible Projects/Contributions
- allow code to automatically match-up datasets / environments with algorithms
- Google Colab queue system
  - allow code to create a queue of experiments you would like to run
  - keep track of weights so that you can train systems over multiple instances
- vision
  - imagenet
  - VGGNet
  - face dataset
  - gym
  - instance segmentation
- video understanding?
  - sota pose estimation
  - facial keypoints
  - instance segmentation and localization
  - activity recognition
  - scene understanding
- common sense
  - reading comprehension
  - text dependency parsing, named entity recognition
  - inference engine
- graphics environment
  - functionality: 
    - labeled normal vectors, distance, segmentations with labels
    - add 3D objects
    - stereo view
  - 3D reconstruction
    - regular
    - complex functionality: fur, hair dynamics
  - depth from stereo images
- game bot
  - computer usage (e.g. website UI, etc)
  - OCR
  - entity recognition
  - human-like clicking
  - game code reconstruction examples: Hearthstone (including deck-building), King of Tokyo, Other Card Games
    - meta-learning for heuristics to discover heuristics
    - discover state structure game rules from event log (or raw pixels)
    - reconstruct raw pixels (and animations)
- scraping data
  - examples: job sites, reddit, imgur, Google/Bing
- code maintenance?
  - extract functions, global variables, and classes from .py file
  - extract function, class calls, and global variable uses from .py file
  - convert "from codebank import *" into "from codebank.streams import DataStream; from codebank.preprocessing import Tokenizer"
  - take code and move it to the appropriate file (e.g. subclass of preprocessor)?????
  - given a repo folder and a class/function name, determine the import statement
  - migrate all used CodeBank code to the local repository (copy paste)??
- basic ML
  - ensemble
  - k-fold cross validation
- integrating projects with different environments (e.g. Docker containers)
  (maybe there are better ways of doing this)
  - managing experiments
  - matching up data feeding
- personal projects
  - automating job search, networking, etc
- other unsorted
  - CUDA implementations
  - search algorithms
  - GPU-compatible
  - convert prediction into human-readable format (e.g. class, dependency parse, image, text) (should probably be part of the data loader)
  - email automation
- making it interactive
  - webcam input stream
  - template/instruction set to easily deploy to a website
  - screen capture input stream
- common sense oracle
  - handle inputs like "do cows eat hamburgers?", "can a fish walk?", "are sidewalks inside houses?"
  

Code Bank
- use Tensorflow best practices
folders
- features
- datasets
  - download
  - DataTuple
  - data generator
  - data generator
- models
  (also separate Keras vs Pytorch)
  - (Keras models)
  - (Task models)
  - (RL algorithms)
- environments (RL)
- preprocessing
  - image_augmentation
  - text_preprocessing
  - image_preprocessing
  - data_stream
  - batcher
- visualize
- training
  - RL helpers
  - (fit_generator?)
  - logging
  - experiments (management)
- utils
  - debugging
    - (basic checking)
- unsorted
- templates (more for me)
  - functionality_examples (e.g. LabelEncoding)
  - basic project
    - config
- projects
  - (contains projects which may or may not agree with latest library updates)
  - (should have scripts which allow you to run the functionality in separate environments)

### Questions

- Should early stopping functionality be wrapped around pytorch
  - class Model, which should wrap around all functionality I think
    - yes: can easily be converted, can adapt to API changes, can support multiple frameworks
    - no: may get complicated in the future, can't capture all functionality (e.g. TensorBoard configurations), less integration with other code bases which don't use it
- Reused code
  - datasets, models
  - tensorflow logging and training loop
  - templates: base config
  - losses
- use cases
  - basic coding
  - implement "pose estimation on the MS COCO dataset"
  - implement an arbitrary research paper

# Game Reconstruction Rule Notes

- select
  - randomly sample: selection/zone, n
  - top card: zone, n
  - condition:
    - attribute matching, 
    - connectives: and, or
  - give human choice: select, n
- location
  - deck
- effects
  - type: continuous, trigger
  - conditions
  - cost
  - effect
- objects
  - entities
    - (abilities: continuous, trigger, quick-play)
      - requirements, cost, effect
    - (types and attributes)
  - zones
- action
  - move: location/entity, location/entity
  - copy: location/entity/effect?, location/entity
    - (this could try to handle chains by having a chain zone)
  - target: location/entity, location/entity
  - update-attribute: entity/location, attribute, old value, new value
  - add-attribute: zone/entity/location, attribute, value
  - remove-attribute: zone/entity/location, attribute, value
  - shuffle: zone
- game-mechanics (list of effects)
  - e.g. HS: minion dies when health is <= 0, card limit
  - (handling game-specific actions (e.g. attack, draw, hero power))
  - (phases)