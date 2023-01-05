This is a partial class that represents a form with a user interface for rolling a die. It has the following fields:

* `die`: an instance of the `Die` class.

It has the following event handlers:

* `bnInstantiate_Click(object sender, EventArgs e)`: handles the `Click` event of a button that instantiates a new `Die` object using the values of the `nudSides` and `nudSeed` numeric up/down controls and the `cbIZI` checkbox. It also sets the `tbCPS` text box to the `ChancePerSide` property of the `die` object.
* `bnRoll_Click(object sender, EventArgs e)`: handles the `Click` event of a button that calls the `Roll()` method to roll the die a number of times specified by the `nudCount` numeric up/down control.
* `ResChange(object sender, EventArgs e)`: handles the `ValueChanged` event of the `nudResult` numeric up/down control and the `TextChanged` event of the `tbResSca` text box. It scales the value of the `nudResult` control by the value of the `tbResSca` text box and displays the result in the `tbScaRes` text box.
* `ScaResChanged(object sender, EventArgs e)`: handles the `TextChanged` event of the `tbScaRes` and `tbAdditiveModifier` text boxes. It adds the value of the `tbAdditiveModifier` text box to the value of the `tbScaRes` text box and displays the result in the `tbModifiedResult` text box.

It has the following private method:

* `Roll()`: rolls the `die` a number of times specified by the `nudCount` control and performs an arithmetic operation on the results based on the selected radio button. The resulting value is then displayed in the `nudResult` control.