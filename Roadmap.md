This is an overview of the hoped scope of the project. Here goes nothing.

## What is it and what are the basic goals ?

It's a virtual Rubik's Cube as well as a Rubik's Cube supplement. At the most basic level, we want to display a 3x3 Rubik's cube in the browser and make it interactive using:

- ✅ Click / Touch
- Drag / Swipe / Gesture
- ✅ Keyboard
- ✅ Bluetooth devices
  - ✅ Giiker

At the more advanced level, the app is here to help users:

- Learn and master new skills/techniques for their Rubik's Cube
- Test and record their progress on these techniques
- Play against other players competitively
- Engage in non-traditional Rubik's Cube games

## Planned Features

While things are just getting started, the following checklists serve as a kind of road map and or mind map and or brain dump. I just need a place to get my ideas out about the future of this project

### Presentational / Interaction

- ✅ A 3x3 Rubik's cube is displayed
- ⌛️ Users can engage with the cube through
  - ✅ Click / Touch
    - ✅ On the cube
    - ✅ On additional buttons
  - Drag / Swipe / Gesture
  - ✅ Keyboard
  - ✅ Bluetooth devices
    - ✅ Giiker
- A series of menus allows a user to:
  - Manage their connection to the bluetooth cube
    - Connect/disconnect to the cube
    - Reset cube state
    - Change whether to force update from read cube-state
  - Change their preferences
    - Keyboard key bindings
    - Color
    - Show / hide controls
  - View their statistics
   - Overall
     - Turns per second
     - Fluidity
     - Solve time
     - Progress chart
     - Cubes solved
     - etc.
   - Mission-based statistics
     - Turns per second
     - Fluidity
     - Solve time
     - Objective solve time
     - Progress Chart
  - Login or use localstorage
  - Select Mission, Game, or Battle other players  
- Different presentational components should be functional, distinct, clean, and *gasp* even beautiful (hiiiiighly unlikely, but at least not fugly)

### Missions

For me, the missions are the cornerstone of this app. They represent a user's way to interact with the cube: they will be given objectives to accomplish, their progress throughout the mission will be tracked, along with their key statistics.

An example of a mission might be: `Solve the cube` or `Practice OLL algorithms` or `Practice common triggers` or `Practice solving the white cross`.

TO BE CONTINUED ON OWN PAGE

### Battle

To be determined. Medium priority.

Concepts:

- A player can battle another player. First to solve the cube, or some other, agreed upon mission
- This can happen through matching, or invite only (Alice hosts and is given a hash, Bob connects and enters the hash to start battle)
- Users should be able to add friends and send their currently connected friends invitations to battle. (low priority)

### Games

To be determined. Low priority.