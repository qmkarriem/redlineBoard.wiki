Dates: April 19th — 22nd


**Project Description / Current Iteration**

I started work on a multi-agent abstraction/simulation as a reflection on New Deal-era redlining practices. In the simulation (a randomized game board) a number of identical, autonomous agents attempt to move to the “best” available areas, with best following the Home Owner’s Loan Corporation’s investment guidelines. Green is most desirable, yellow is less so, and red is to be avoided. 

Currently, the play space and initial placement of agents is randomly generated, and the game board can be interacted with via mouse clicks. A user can change the colors of specific spaces to observe changes in the agents’ collective behavior. 

Currently, the agents move (simultaneously, in real time) according to the following simple logic.
If in a green space, stay put.
If in a yellow space, check all the immediately adjacent spaces.
If there is an adjacent green space, move toward it.
If there are no adjacent green spaces, but there are adjacent yellow spaces, move toward one of them at random.
If in a red space, check all the immediately adjacent spaces.
If there are adjacent yellow spaces, move toward one of them at random (no “intentional” motion directly from red to green)
The agents often collide while moving. Each has an acceleration value that they apply in a given direction (changing directions), but collisions with other agents change their trajectories (i.e. agents in green spaces can potentially be bumped into a red space). Due to some bugs that need to be worked out, agents sometimes get stuck together, and occasionally stay still even when better options are available. Additionally, the agents often cluster at the boundaries of spaces, causing erratic behaviors.

**Languages and Tools**

Visualization, Movement, Collisions & Interaction: Processing
AI Search Trees and Path Determination: Python
(Stretch Goal) Agent Training / Learning: Tensorflow

**Specifications / Proposed Changes**

Update the collision detection to reduce agent “stickiness” bug
Ensure that when objects/agents collide, they separate according to their relation momentum and direction
Consider multiplying the effect of a collision to:
Ensure agents don’t get “stuck” on one another
Increase the likelihood of collisions moving agents from one space to another
Dramatize the visual effect of a collision as a visual signifier of a network of affinities among individual agents (in support of stretch goal 1)
Update the space definition such that agents don’t cluster at edges
If a single agent occupies a space, it should move toward the center
With multiple agents in a space, the agents should move in such a way that they are equally distributed across the space at equilibrium 
This is a dynamic that could come into play for stretch goal 1 / affinities between agents occupying the same space.
Create a dynamic model for the absolute valuation of spaces, from the perspective of each agent (number of valuation models == # of agents)
The valuation should consider:
Nominal value of the space (green, yellow, red)
Proximity of the space to the agent
Population density of the space
(Stretch goal) Affinities for / aversions to the inhabitants of the space
Absolute valuation of the spaces between the agent and the space in question
Absolute valuation of the surrounding spaces
The agents will move toward the spaces with the highest value. 
To be considered:
How often should each agent’s valuation of the environment update?
Should each agent will have access to a model of the whole environment, or some subset based on proximity?
It will likely be necessary to reduce the number of agents to balance increased data complexity and frame rate of the visualization. 
Per above, a smaller field of consideration for each agent may save processor time
Some data representation of agents’ decisions and evaluation of their results should be exported for use in training a learning model
Stretch goal 1: Create a dynamic affinity network among agents
Each agent should start with a neutral (0) affinity to each other agent
The result of a collision can have a positive, negative or neutral effect on the affinity to an external agent from the perspective of each agent:
positive: the agent is bumped to a space with a higher value
negative: the agent is bumped to a space with a lower value
neutral: the collision does not result in a change in space, or the agent is bumped to a space of equal value
The affinities an agent has to external agents should have an effect on the absolute valuation of the spaces those agents occupy.
Stretch goal 2: Experiment with learning across simulations
The model should attempt to account for (or even pursue) collisions that will result in favorable positions for the agent
Training data will include starting value, some representation of the ‘decision’ made, and a delta value ascribed to that decision
The AI decisions in the grid-based valuation model above will provide the initial training data sets, but the machine learning approach should ideally approach its own methods

**Deliverables / Questions to Engage**

Commented / explained source code, identification of supporting libraries
Documentation/description of development process & difficulties encountered
Demonstration of the updated simulation & comparisons with previous version
Identify the training set. What’s the emergent logic?
How do I make the deltas clear (input and output feeds)?
Try to articulate changes in affect separately from space concerns by experimenting in a 'flat' space