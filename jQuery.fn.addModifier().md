# Overloads
* [jQuery.fn.addModifier(modifier)](#jqueryfnaddmodifiermodifier)
* [jQuery.fn.addModifier(modifierName, modifierValue)](#jqueryfnaddmodifiermodifiername-modifiervalue)
* [jQuery.fn.addModifier(modifiers)](#jqueryfnaddmodifiermodifiers)

# jQuery.fn.addModifier(modifier)  
Version added: 1.0.0

## Summary
Adds the modifier(s) to each block or element of the current set of jQuery objects. This method retains chaining.

## Returns

The current set of jQuery objects.

Type: `jQuery object`

## Parameters
**`modifier`**

One or more modifiers, separated by a space.

Type: `String`

## Examples
**Adds modifiers defined as a string to a set of blocks**:

HTML:

    <html>
    <body>
        <div class="product"></div>
        <div class="product"></div>
    </body>
    </html>

Code:

    $('.product').addModifier('is-selected size_xs');

Result:

    <html>
    <body>
        <div class="product product_is-selected product_size_xs"></div>
        <div class="product product_is-selected product_size_xs"></div>
    </body>
    </html>

**Adds modifiers defined as a string to a set of elements**:

HTML:

    <html>
    <body>
        <div class="product__name"></div>
        <div class="product__name"></div>
    </body>
    </html>

Code:

    $('.product__name').addModifier('is-selected size_xs');

Result:

    <html>
    <body>
        <div class="product__name product__name_is-selected product__name_size_xs"></div>
        <div class="product__name product__name_is-selected product__name_size_xs"></div>
    </body>
    </html>

# jQuery.fn.addModifier(modifierName, modifierValue)  
Version added: 1.0.0

## Summary
Adds the modifier to each block or element of the current set of jQuery objects. This method retains chaining.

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
**Adds the modifier with name and value to a set of blocks**:

HTML:

    <html>
    <body>
        <div class="product"></div>
        <div class="product"></div>
    </body>
    </html>

Code:

    $('.product').addModifier('size', 'xs');

Result:

    <html>
    <body>
        <div class="product product_size_xs"></div>
        <div class="product product_size_xs"></div>
    </body>
    </html>

**Adds the modifier with name and value to a set of elements**:

HTML:

    <html>
    <body>
        <div class="product__name"></div>
        <div class="product__name"></div>
    </body>
    </html>

Code:

    $('.product__name').addModifier('size', 'xs');

Result:

    <html>
    <body>
        <div class="product__name product__name_size_xs"></div>
        <div class="product__name product__name_size_xs"></div>
    </body>
    </html>

# jQuery.fn.addModifier(modifiers)  
Version added: 1.0.0

## Summary
Adds the modifier(s) to each block or element of the current set of jQuery objects. This method retains chaining.

## Returns
The current set of jQuery objects.

Type: `jQuery object`

## Parameters
**`modifiers`**

A list of modifiers.

Type: `Array`

## Examples
**Adds modifiers defined as a list to a set of blocks**:

HTML:

    <html>
    <body>
        <div class="product"></div>
        <div class="product"></div>
    </body>
    </html>

Code:

    $('.product').addModifier([{ name: 'is-selected' }, { name: 'size', value: 'xs' }]);

Result:

    <html>
    <body>
        <div class="product product_is-selected product_size_xs"></div>
        <div class="product product_is-selected product_size_xs"></div>
    </body>
    </html>

**Adds modifiers defined as a list to a set of elements**:

HTML:

    <html>
    <body>
        <div class="product__name"></div>
        <div class="product__name"></div>
    </body>
    </html>

Code:

    $('.product__name').addModifier([{ name: 'is-selected' }, { name: 'size', value: 'xs' }]);

Result:

    <html>
    <body>
        <div class="product__name product__name_is-selected product__name_size_xs"></div>
        <div class="product__name product__name_is-selected product__name_size_xs"></div>
    </body>
    </html>