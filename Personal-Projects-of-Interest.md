## Personal Projects of Interest

Here are some personal projects of interest. Most of them are large and complex and it would take too much time for me to them all on my own. Over the course of developing Code Bank and collecting code, I'd like to learn more about their progress and collect useful code along the way so I can eventually end up with reasonable solutions for each. 

Includes:
  - Music Processing
  - (Python) Code Manipulation
  - Game Code Reconstruction
  - Video Game Graphics Reconstruction
  - Game Bot
  - Common Sense Oracle
  - Program Induction
  - Association Rule Learning and Automated Feature Engineering

### Music Processing

This project is about collecting processing functions based in music theory. To make a real attempt at music composition, I believe it would be easiest (for the computer) if there were helper libraries which used music theory to analyze and parse music files (as opposed to solely relying on deep learning). For example, there could be a ""music parser"", which is supposed to take an input midi file (or something similar) then do the following.

- parse the general structure  (e.g. verse, chorus, etc)
- parse the finer structure (e.g. motifs)
- determine a suitable chord progression for the song
- possibly extract certain relevant patterns (e.g. LH piano patterns)

By the end of the parsing, the song could be represented by a collection of fundamental ideas for the song (core motifs, general structure, etc) as well as the methodology for the changing the motifs; the AI can take this parsed song as input and train sub-modules to do each task separately. That way, the sub-modules can generate content which can then be combined into a full piece.
Furthermore, these parsing algorithms can be used to build collections of music structures such as chord progressions, LH piano patterns, etc Collecting hand-crafted (theory-based) features for music could also help with generating good melodies (along with suitable chord progressions)."

### (Python) Code Manipulation

This project is about collecting various helper functions which can automatically read/modify python code. As an example, given python source code as text, determine what dependencies are missing. These helper functions can allow for programmers to write simple scripts for productivity if such situations arise. This also opens up possibility for improving search of collected Code Bank code and automatically refactoring and adapting new code into unified interfaces.

### Game Code Reconstruction

Given a POMDP, reconstruct a suitable state space and transition function in discrete form. While this is a general and challenging problem, I haven't seen much work on this kind of problem (even for simple examples).

### Video Game Graphics Reconstruction

Be able to play a role-playing game with 3D graphics, and reconstruct the 3D graphics (for simplicity, this can start with characters). This includes details like skeletons, 3D shape, textures, etc. It does not necessarily need to capture animation patterns such as walking (just the skeleton). One advantage with this formulation is that the agent has the ability to walk around and get as many views on a particular object as it needs (why I chose video game over video).

# Game Bot

On a tangent to general game playing, the goal with this project is to have an agent whose sole purpose is to effectively play as many games as it can. Whether it relies on hand-crafted heuristics or pure RL doesn't matter. I find this interesting because it can serve as an "expert player" for imitation learning and demonstrate the limits of what is possible today in computer game-playing.

# Common Sense Oracle

An agent whose sole purpose is to be the state-of-the-art in answering common sense questions (e.g. "What colour is the sky?").

# Program Induction

Inductive logic programming has a setup similar to machine learning with positive examples + negative examples + background knowledge being given and the machine must determine hypothesis as a logical program which satisfies the conditions. I'm particularly interested in this because the area isn't well known, yet the idea behind constructing logic program solutions attempts to determine the correct hypothesis, as opposed to a NN approximation, for a subset of problems where that can reasonably be done by a computer. I haven't seen much progress in terms of applications of ILP beyond Microsoft Excel cell completion. There are many different interesting problems I thought of for this including generating a compiler given [code, parse tree] examples as well as generating a simple algebra solver given example math problem steps. It is also directly related to video game code reconstruction.

# Association Rule Learning and Automated Feature Engineering

Given an arbitrary dataset, automatically propose useful features or patterns in the data. For example, the apriori algorithm is an association rule learning method to highlight general trends in a database (e.g. buying cereal => buying milk). This can also include recognizing patterns like feature 1 being equal to feature2 * feature3. A useful proposed feature could be the predicate (feature1 == 1 or feature2 == 4) if, for 60% of the data, this feature is sufficient to achieve 100% accuracy.