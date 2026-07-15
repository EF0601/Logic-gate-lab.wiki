# Gate Creator
Gate Creator is a tool that allows users to create their own blocks in Logic Gate Lab. User created blocks can be imported into LGL. 
## Layout
The tool can be accessed in the menu: Window > Gate Creator. This will open the tool in a new tab.

<img width="440" height="420" alt="Gate Creator Layout" src="https://github.com/user-attachments/assets/1c3b90aa-35f4-43c3-8e24-8cfc740af3f7" />

The left panel is the design panel. Use the dropdown to switch between design and program mode.
* Design mode: change the appearance of the block. Use HTML to design the block.
* Program mode: change the logic of the block. Use Javascript to design the block.
The right panel is the preview panel. The completed block is previewed there, including its appearance and logic. Use the "refresh" button to refresh the preview.

The export button is used to export the finished block, including its design and logic.
## Example
This example takes you through the process of creating a custom block. We will attempt to create a block that will output the remainder of a division. This is called the _modulo operator._

### Design
We will base the block on a standard division operator block. You can find the blocks template [here](https://github.com/EF0601/Logic-gate-lab/blob/main/blocks.json).
```html
<div class="draggable gate modulo mo" style="cursor: grab;" id="draggable-default" data-last-input="0">
  <div class="inout decimal" id="draggable-default-input-1">0</div>
  <div class="inout decimal" id="draggable-default-input-2">0</div>
  <div class="inout title">Modulo</div>
  <div class="inout decimal" id="draggable-default-output-1">1</div>
  <div class="inout decimal" id="draggable-default-output-2" style="border-bottom: none;">1</div>
</div>
```
**Important:** Make sure you change the class list of the main block. The last two items should be the title and id, in that order. If you're not trying to make a gate, you can change the second class.

Your block should look like this:

<img width="185" height="324" alt="Modulo block design" src="https://github.com/user-attachments/assets/68e95337-de56-4fd8-8bf7-7b9c86429017" />

### Program
Now, let's add logic to the block. Switch to "program" mode. The code will go into the main loop when imported into the sandbox, so there is no need to worry about looping the code.
```javascript
let input1 = gate.querySelector(`#${gate.id}-input-1`);
let input2 = gate.querySelector(`#${gate.id}-input-2`);

let output1 = gate.querySelector(`#${gate.id}-output-1`);
let output2 = gate.querySelector(`#${gate.id}-output-2`);

output1.textContent = Number(input1.textContent) % Number(input2.textContent);
output2.textContent = Number(input1.textContent) % Number(input2.textContent);
```

_Note: `gate` is a variable provided by default. It represents the entire gate (the parent of the inouts)_

Let's test the program. Click on the input inouts to change their value: 

<img width="762" height="401" alt="Set the value of the inouts" src="https://github.com/user-attachments/assets/19e082d8-c90f-4d13-83d0-7c1b8aaf013b" />

The outputs should be the remainder of the inputs divided by each other.
### Export & Import to LGL
Let's export the block by pressing "export." Complete the prompts. A `.json` file should download automatically. Go to the sandbox to import. Go to File > Import Modification and choose a file.

<img width="281" height="571" alt="Import menu" src="https://github.com/user-attachments/assets/a337bb71-f5d2-4280-bc5d-f7f26ba64de1" />

If no error occured, the import was a success! You should be able to find your block in the menu. 

<img width="522" height="355" alt="Completed modulo block in the sandbox" src="https://github.com/user-attachments/assets/601b748e-e930-416d-ac47-cb305f58024f" />

## Limitations
As of `v1.0.0`, you can only create new blocks and logic for the blocks. You cannot modify the top menu bar (yet).

## Reference
| name         | description                                                                          |
|--------------|--------------------------------------------------------------------------------------|
| gate         | the parent of the inouts (the gate itself)                                           |
| displayAlert | (func) displays an alert. Usage: `displayAlert(allow-input?, header-text, body-text)`|
