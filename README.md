# Cherry Blossom

An interactive 3D night garden. Plant cherry trees and watch them grow.

**Live:** https://manjil007.github.io/Cherry_Blossom-/

**Built with:** JavaScript and WebGL 2.

## How to play

- **Plant a tree:** click the ground (maximum 25 trees).
- **Select a tree:** click it. A white ring marks the selection.
- **Look around:** drag. **Zoom:** scroll.
- **Branch angle:** sets how wide each branch spreads.
- **Depth (1–5):** sets how many levels of branches the tree has. Changing it regrows the tree.
- **Wind strength:** sets how strongly the trees sway.
- **Buttons:** Remove selected, Remove all, Top view, Save card.

## Technical Implementation

**Hierarchical modeling.** Each tree is a hierarchy of branches. A child branch is defined relative to its parent, so moving or swaying a parent carries its children with it.

**Recursive tree generation.** Each branch splits into two children, and each child is 74% of its parent's length and 70% of its thickness. This repeats until the selected depth is reached. Blossoms are placed on the terminal branches.

**Animation.** Trees grow branch by branch over time, sway in the wind, and shed petals. Moonlight lights the scene, and the blossoms glow.

**Picking.** Clicks cast a ray from the mouse into the scene to select a tree or place a new one.

