Version added: 1.0.0

## Summary
Determines whether the first jQuery object of the set of jQuery objects is a block.

## Returns

True if the first jQuery object is a block; otherwise - false.

Type: `Boolean`

## Examples
**Determines whether the first jQuery object of the set of jQuery objects is a block**:

HTML:

    <html>
    <body>
        <div class="product"></div>
    </body>
    </html>

Code:

    var isBlock = $('.product').isBlock();

Result:

    true