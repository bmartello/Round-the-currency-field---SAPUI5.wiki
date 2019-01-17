
## Step 1: Changing type of Unit Price
The UnitPrice field is defined as a decimal number, with “scale” of 4 in the OData service

View of OData model
In JavaScript, the best way to round the number for display is to convert the string to a number, then use the toFixed(NUM) method to round to the specified number of decimal places. See the example below (there’s no need to copy the code).

javascriptCopy
product.UnitPrice = Number(product.UnitPrice).toFixed(NUM)
Now that you know how to round the number, the trick is to figure out where to use this approach.

## Step 2: Find where to make changes
To make the change so it affects the master and detail views, you want to make the change as far “upstream” as possible, which is in the _setModel function of Component.js.

Beginning of <code>_setModel</code> function
## Step 3: Create type conversion function
You will do this by adding an attachRequestCompleted() function near the top of the _setModel function as shown in the image below.

The code to insert:

javascriptCopy
// Reformat UnitPrice string to show only two decimal places
oModel.attachRequestCompleted(function()
{
    var NUM_DECIMAL_PLACES = 2;

    //Get all objects
    var products = this.getModel().mContexts;

    // loop through the objects and round to NUM_DECIMAL_PLACE
    for (var i in products)
    {
        var product = products[i].getObject();
        product.UnitPrice = Number(product.UnitPrice).toFixed(NUM_DECIMAL_PLACES);
    }
    this.getModel().updateBindings();
}, this);
Note that if you want to round to an integer, you can just change var NUM_DECIMAL_PLACES = 0; (and update the comment).

Inserted code
## Step 4: Save and run

### Tutorial:
[https://developers.sap.com/tutorials/hcp-webide-round-currency.html](https://developers.sap.com/tutorials/hcp-webide-round-currency.html)