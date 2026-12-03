# Power Budget: UI (User Interface) Board


## Overview
The power budget includes the Curiosity Nano, the MCP6004 audio circuit and speaker load, and auxiliary loads such as LEDs, buttons, the volume potentiometer, and the bias circuit. The 9V adapter provides a single + 5V power supply to the circuit board through the L7805ABV-DG regulator. The main components adopt the maximum current value in the data sheet, and the auxiliary load adopts the upper limit of the calculated current, with an additional 25% safety margin. The absolute maximum rated value of the pin has been clearly distinguished from the normal operating current.


![budget1](budgetPg1.png){style width:"350" height:"300;"}

![budget2](budgetPg2.png){style width:"350" height:"300;"}



## Conclusions

## Conclusions

The estimated load on the final UI board's +5 V rail is 393.25 mA. Applying a 25% design margin brings the required current to 491.56 mA, leaving 1008.44 mA of nominal capacity against the L7805ABV-DG regulator's 1.5 A rating. The selected 9 V, 3 A wall adapter also meets the current budget. Assuming 9 V at the regulator input and a 6 mA ground-current allowance, the estimated regulator dissipation is 2.02 W at the design current. The regulator temperature should be checked under load to verify that the heatsink provides adequate cooling.

## Resources

The power budget as a PDF download is available [*here*](Duotao_Gao_Power_Budget.pdf), and a Microsoft Excel Sheet [*here*](Duotao_Gao_Power_Budget.xlsx).
