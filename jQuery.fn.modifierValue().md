# Overloads
* [jQuery.fn.modifierValue(modifierName)](#jqueryfnmodifiervaluemodifiername))
* [jQuery.fn.modifierValue(modifierName, modifierValue)](#jqueryfnmodifiervaluemodifiername-modifiervalue))

# jQuery.fn.modifierValue(modifierName)  
Version added: 1.0.0

## Summary
Returns the value of the modifier of the first block or element of the current set of jQuery objects.

## Returns

The value of the modifier if the block or element has the modifier; otherwise - an empty string.

Type: `String`

## Parameters
**`modifierName`**

The name of the modifier.

Type: `String`

## Examples
**Gets the value of the block's modifier**:

HTML:

    <html>
    <body>
        <div class="product product_size_xs"></div>
        <div class="product product_size_m"></div>
        <div class="product"></div>
    </body>
    </html>

Code:

    var modifierValue = $('.product').modifierValue('size');

Result:

    'xs'

**Gets the value of the element's modifier**:

HTML:

    <html>
    <body>
        <div class="product__name product__name_size_xs"></div>
        <div class="product__name product__name_size_m"></div>
        <div class="product__name"></div>
    </body>
    </html>

Code:

    var modifierValue = $('.product__name').modifierValue('size');

Result:

    'xs'

# jQuery.fn.modifierValue(modifierName, modifierValue)  
Version added: 1.0.0

## Summary
Sets the value of the modifier of each block or element of the current set of jQuery objects. The value of the modifier is set only if the modifier exists. This method retains chaining.

## Returns

The current set of jQuery objects.

Type: `jQuery object`

## Parameters
**`modifierName`**

The name of the modifier.

Type: `String`

**`modifierValue`**

The value of the modifier.

Type: `String`

## Examples
**Sets the value of the modifier of a set of blocks**:

HTML:

    <html>
    <body>
        <div class="product"></div>
        <div class="product product_size_xs"></div>
        <div class="product product_size_xs"></div>
    </body>
    </html>

Code:

    $('.product').modifierValue('size', 'm');

Result:

    <html>
    <body>
        <div class="product"></div>
        <div class="product product_size_m"></div>
        <div class="product product_size_m"></div>
    </body>
    </html>

**Sets the value of the modifier of a set of elements**:

HTML:

    <html>
    <body>
        <div class="product_name"></div>
        <div class="product_name product_name_size_xs"></div>
        <div class="product_name product_name_size_xs"></div>
    </body>
    </html>

Code:

    $('.product_name').modifierValue('size', 'm');

Result:

    <html>
    <body>
        <div class="product_name"></div>
        <div class="product_name product_name_size_m"></div>
        <div class="product_name product_name_size_m"></div>
    </body>
    </html>