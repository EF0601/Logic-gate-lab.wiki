# Starting off
A (hopefully) comprehensive guide on how to use LGL (Logic Gate Lab) and its applications.
## Applications
LGL, or Logic Gate Lab, was created to help with computer science (such as boolean algebra). It focuses on components that are used to build a computer, allowing users to create complex logic circuits. It has since then expanded to incorporate the decimal system, not just the binary system.
## Opening the app
There are two primary ways to access the app.
1. Use the latest version from the web [here](https://ef0601.github.io/Logic-gate-lab/)
2. Download it to run on your device from the [releases page](https://github.com/EF0601/Logic-gate-lab/releases)
## Basic controls
To add a block, open the menu (Window > menu) or press `m`. Click the name of the block you wish to add to add. 

To connect an output to an input, use the connector tool by holding `space`. _While holding `space`,_ press two inouts to connect them. Data will flow from the _input to output._ Alternatively, use the connect tool from the sidebar.

**Important**: In LGL, the inputs are _above_ the title of the block. The outputs are _below_ the title of the block. The binary-decimal and decimal-binary convertors are exceptions. See the picture below: (yellow are inputs, and blue are outputs)

<img width="334" height="229" alt="Inputs and outputs" src="https://github.com/user-attachments/assets/f09eefa3-6fd9-40bb-86ae-101d76cf3cce" />

To drag blocks around, switch to the move tool from the sidebar\*. 

<img width="67" height="133" alt="Sidebar" src="https://github.com/user-attachments/assets/47359fb8-a08d-4b15-bd51-16cca30df72c" />

The sidebar\*. The cursor <img width="15" height="15" alt="Cursor icon" src="https://github.com/user-attachments/assets/e08320ce-46a7-49dd-a9eb-f94cdffe6dc3" /> represents select mode. Use this mode to interact with the menus. The link <img width="15" height="15" alt="Connect tool icon" src="https://github.com/user-attachments/assets/35cf51f5-aa08-43a1-b9f4-fe5993291532" /> represents connect mode. This functions similarly to the connector tool. The 4 way arrows <img width="15" height="15" alt="Drag tool icon" src="https://github.com/user-attachments/assets/df36e2b1-3ca0-4e7c-ab41-0b54b9dfa58d" /> represents move mode. Use this mode to drag the blocks around.

## Example
Let's simulate an AND gate to try out LGL. We will use switches to change the inputs of the AND gate, and a lamp for the output.

1. Add two switches, one AND gate, and one lamp
2. Use move mode <img width="15" height="15" alt="Drag tool icon" src="https://github.com/user-attachments/assets/df36e2b1-3ca0-4e7c-ab41-0b54b9dfa58d" /> to drag them to organize
3. Hold `space` and connect the inputs and outputs OR use the connect tool <img width="15" height="15" alt="Connect tool icon" src="https://github.com/user-attachments/assets/35cf51f5-aa08-43a1-b9f4-fe5993291532" />.
4. Test. The lamp should only light up when the output of the AND gate is 1 (true). This only happens if both switches are on.

https://github.com/user-attachments/assets/334aff82-01d7-4221-a61c-aae8ae8e8b36

## Notes
\* Sidebar and its accompanying tools were introduced in version `v1.1.0`.


