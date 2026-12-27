
# Context

## Operations

## Create

- Create a new context node with the user request, the called tools and the AI response.

- Inject context directly without user request or AI response.

- Create brances from existing nodes, so later on user can choose to discard, compact or merge it with other branches.

## Navigate and Inspect

- Move between branches and nodes, so user can choose which context to use for the next AI call.

- Mark important nodes so when user decides to compact a branch the important details are not lost. Also there is plan on improving the model attention but that requires further research.

## Eliminate

- Discard branches

## Merge

- Fast-forward: Move the head to the top of branch in case user decide to save the result from the entire branch without compacting it.

- Compact: Merge the branch into a single node, so user can keep the important details and discard the rest. Here is where marked nodes get involved.