# Cherry Blossom

An interactive 3D night garden developed as a final project for CS 512 – Computer Graphics. You plant cherry blossom trees and watch them grow. We made it with JavaScript and WebGL 2, without libraries.

Try it here: https://manjil007.github.io/Cherry_Blossom-/

## How to play

When the page opens, one tree starts growing behind the bench.

- Click on the ground to plant another tree. You can have up to 25.
- Click on a tree to select it. A white ring shows which one is selected.
- Move **Branch angle** to open or close the branches of that tree.
- Move **Depth** to give it more or fewer branches (1 to 5). The tree grows again.
- Move **Wind strength** to make the trees sway more or less.
- Drag to look around and scroll to zoom.
- **Top view** shows the garden from above.
- **Save card** downloads a picture of your garden.
- **Remove selected** and **Remove all** take trees away.

## Technical Implementation

**Recursive tree generation.** Every branch splits into two smaller branches until it reaches the depth you chose. Each new branch is 74% as long and 70% as thick as the one before it, and the last ones get the blossoms.

**Hierarchical modeling.** Each branch is attached to its parent, so when the parent moves, the branch moves too.

**Animation.** The trees grow branch by branch, sway in the wind and drop petals.

**Camera, picking and lighting.** You can orbit around the garden. A click sends a ray from the mouse to find a tree or the ground. The scene is lit like moonlight, and the blossoms glow.
