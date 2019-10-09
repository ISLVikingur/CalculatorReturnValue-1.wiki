**Welcome to the CalculatorReturnValue-1 wiki!**

**Updates to CalculatorReturnValue-1**
**Version 0.11**

Bugs:

The below logic errors were identified in the calculateAnswer method:
-For case "Add" a subtraction operation executes
-For case "Subtract" an addition operation executes
-For case "Multiply" a division operation executes
-For case "Divide" a multiplication operation executes

The below amendments were made to the calculateAnswer method
-For case "Add" an add operation is now set to execute
-For case "Subtract" a subtraction operation is now set to execute
-For case "Multiply" a multiplication operation is now set to execute
-For case "Divide" a division operation is now set to execute

Operations were tested following debug to ensure correct functionality.

Additional changes:
- Layout modified to improve alignment of controls and reduce unused space
- Added form title / text
- Changed Answer textbox to ReadOnly