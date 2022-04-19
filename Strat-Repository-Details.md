The strat repository consists of three components:

1. Routing metadata - contains data for chapters/checkpoints/rooms and allows them to be tied together into routes
1. Strats - the strats
1. Room completions - demonstrates using one or more strats to complete a room fast

## Routing metadata

Each room should have:

- Debug ID
- Checkpoint + room number in that checkpoint
  - Depends on category
  - Some rooms require multiple visits
  - In some cases, the order rooms are visited in can depend on the route, e.g. shrine arb, depths arb
- Common nicknames for the room
- Image of the room
- Linked rooms
  - List of the debug IDs

Unclear what the best way to build routes is, so this is very open to further input.

## Strats

Each strat should have:

- Strat name (or some other unique identifier?)
- Start and end points
  - These should each consist of a room debug ID, followed optionally by a short descriptor of where/how the strat must begin (for start), or how it ends (for end)
- Categories (any, arb, full clear, etc.)
- Recommended use times (will need to be established by some level of analysis)
- Detailed description
  - Any images in the description should be wrapped in [img]tags[/img]

Maybe we can scrape #strats and automatically sort by existing tags– these would then need to be further sorted by humans and have someone verify strats that are not outdated or bad.

## Room Completions

Each room completion should have:

- Categories (any, arb, full clear, etc.)
- Room debug code
- Room time achieved (should be pretty clean, but no need to be perfect)
- Link to a clip of the room completion (i.e. gfycat)
- Strats used (list of strat IDs in order)

### Clip creation guidelines

All clips should preferably:

- Have input display visible
  - Text should be readable
  - Analog, if used, should light up the cardinal direction being input
  - If your input display uses any unusual binds, make sure to note this
- Be at 60 fps
- Show time using next room timer in Speedrun Tool (excluding obvious edge cases where current room should be used instead)

Clips that don't meet these criteria are acceptable, but a clip missing one or more of these can and should be replaced by a clip meeting these guidelines.
