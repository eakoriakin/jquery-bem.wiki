# Overloads
* [jQuery.fn.getElement(blockName, elementName)](#jqueryfngetelementblockname-elementname)
* [jQuery.fn.getElement(blockName, elementName, modifier)](#jqueryfngetelementblockname-elementname-modifier)
* [jQuery.fn.getElement(blockName, elementName, modifierName, modifierValue)](#jqueryfngetelementblockname-elementname-modifiername-modifiervalue)

# jQuery.fn.getElement(blockName, elementName)  
Version added: 1.0.0

## Summary
Returns a list of matched elements, containing in the current set of jQuery objects. The name of the block for the element is taken each time from the jQuery object in the current set of jQuery objects.

## Returns

A list of matched elements if there are any; otherwise - an empty list.

Type: `jQuery object`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`elementName`**

The name of the element.

Type: `String`

## Examples
**Gets elements by the name of the element**:

HTML:

    <html>
    <body>
        <div id="name1" class="product__name"></div>
        <div class="product">
            <div id="name2" class="product__name"></div>
            <div class="product__price"></div>
        </div>
        <div class="product">
            <div id="name3" class="product__name"></div>
        </div>
        <div id="name4" class="product__name"></div>
    </body>
    </html>

Code:

    var $elements = $('.product').getElement('name');

Result:

The `$elements` variable will contain two elements with identifiers `name2` and `name3`.

# jQuery.fn.getElement(blockName, elementName, modifier)  
Version added: 1.0.0

## Summary
Returns a list of matched elements, containing in the current set of jQuery objects. The name of the block for the element is taken each time from the jQuery object in the current set of jQuery objects.

## Returns

A list of matched elements if there are any; otherwise - an empty list.

Type: `jQuery object`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`elementName`**

The name of the element.

Type: `String`

**`modifier`**

One or more modifiers, separated by a space.

Type: `String`

## Examples
**Gets elements by the name of the element and the modifier**:

HTML:

    <html>
    <body>
        <div id="name1" class="product__name"></div>
        <div class="product">
            <div id="name2" class="product__name"></div>
        </div>
        <div class="product">
            <div id="name3" class="product__name product__name_is-selected"></div>
            <div class="product__price"></div>
        </div>
        <div class="product">
            <div id="name4" class="product__name product__name_is-selected"></div>
        </div>
        <div id="name5" class="product__name product__name_is-selected"></div>
    </body>
    </html>

Code:

    var $elements = $('.product').getElement('name', 'is-selected');

Result:

The `$elements` variable will contain two elements with identifiers `name3` and `name4`.

**Gets elements by the name of the element and a string of modifiers**:

HTML:

    <html>
    <body>
        <div id="name1" class="product__name"></div>
        <div class="product">
            <div id="name2" class="product__name"></div>
        </div>
        <div class="product">
            <div id="name3" class="product__name product__name_is-selected product__name_size_xs"></div>
            <div class="product__price"></div>
        </div>
        <div class="product">
            <div id="name4" class="product__name product__name_is-selected"></div>
            <div id="name5" class="product__name product__name_is-selected product__name_size_xs product__name_is-focused"></div>
        </div>
        <div id="name6" class="product__name product__name_is-selected product__name_size_xs"></div>
    </body>
    </html>

Code:

    var $elements = $('.product').getElement('name', 'is-selected size_xs');

Result:

The `$elements` variable will contain two elements with identifiers `name3` and `name5`.

# jQuery.fn.getElement(blockName, elementName, modifierName, modifierValue)  
Version added: 1.0.0

## Summary
Returns a list of matched elements, containing in the current set of jQuery objects. The name of the block for the element is taken each time from the jQuery object in the current set of jQuery objects.

## Returns

A list of matched elements if there are any; otherwise - an empty list.

Type: `jQuery object`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`elementName`**

The name of the element.

Type: `String`

**`modifierName`**

The name of the modifier.

Type: `String`

**`modifierValue`**

The value of the modifier.

Type: `String`

## Examples
**Gets elements by the name of the element, the name of the modifier and the value of the modifier**:

HTML:

    <html>
    <body>
        <div id="name1" class="product__name"></div>
        <div class="product">
            <div id="name2" class="product__name"></div>
        </div>
        <div class="product">
            <div id="name3" class="product__name product__name_size_xs"></div>
            <div class="product__price"></div>
        </div>
        <div class="product">
            <div id="name4" class="product__name product__name_size_xs"></div>
            <div id="name5" class="product__name product__name_size"></div>
        </div>
        <div id="name6" class="product__name product__name_size_xs"></div>
    </body>
    </html>

Code:

    var $elements = $('.product').getElement('name', 'size', 'xs');

Result:

The `$elements` variable will contain two elements with identifiers `name3` and `name4`.