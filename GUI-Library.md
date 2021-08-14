`setColors(primary, accent, border)`

`bigButton(x, y, text, onClick, args, width)`

Creates a bounded 3-tall button.

`smallButton(x, y, text, onClick, args, width, color)`

Creates a small, 1-tall button.

`listFrame(x, y, width, height, title)`

Creates a rectangular frame, starting from x, y and going to x+width, y+height

`multiButtonList(x, y, buttons, width, height, title)`

Creates a list of multiple small buttons at x, y, with borders.
Buttons are passed as a table of tables:
Each button is of the form `{name = "Name", func = functionToCall, args = argsToPass}`

`textInput(x, y, maxWidth, startValue)`

Creates an undecorated text input box at x, y, with optional max width.

`numberInput(x, y, maxWidth, startValue, startLeft, delim, minValue, maxValue)`

Creates an undecorated number input box at x, y, with optional max width.

`colorSelection(x, y, colorList)`

Color selection return the color value that was selected, or nil if click was not in the box.

`wrappedTextBox(x, y, width, height, text, title)`

Creates a bounded text box that wraps the text.

`multiAttributeList(x, y, page, pageTable, attributeData, dataTable, dataValue)`

Creates a named list of attributes to change, given in attributeData in the format `{name="Name", attribute="attr", type="string|number"}`


`selectionBox(x, y, choices)`

Arbitrary list returns the value of the object that was clicked, or calls the function assigned with predeteremined arguments.
To use the arbitrary list, you need to provide it with objects in the following format:
`dropDownChoices = {
        {
            displayName = "Name on the dropdown menu"),
            value = theFunctionToCall or "Value to return"
            args = {arg1, arg2, arg3, ...} or nil
        }, ...
}`