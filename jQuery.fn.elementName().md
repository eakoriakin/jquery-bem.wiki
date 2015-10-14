Version added: 1.0.0

## Summary
Returns the name of the first element of the current set of jQuery objects. The name of the element is taken from the first CSS class.

## Returns

The name of the element if there are any elements in the current set of jQuery objects; otherwise - an empty string.

Type: `String`

## Examples
**Gets the name of the element**:

HTML:

    <html>
    <body>
        <div class="product__name"></div>
    </body>
    </html>

Code:

    var elementName = $('.product__name').elementName();

Result:

    'name'