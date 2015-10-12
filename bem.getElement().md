# Overloads
* [bem.getElement(blockName, elementName)](#bemgetelementblockname-elementname)
* [bem.getElement(blockName, elementName, modifier)](#bemgetelementblockname-elementname-modifier)
* [bem.getElement(blockName, elementName, modifierName, modifierValue)](#bemgetelementblockname-elementname-modifiername-modifiervalue)
* [bem.getElement(blockName, elementName, context)](#bemgetelementblockname-elementname-context)
* [bem.getElement(blockName, elementName, modifier, context)](#bemgetelementblockname-elementname-modifier-context)
* [bem.getElement(blockName, elementName, modifierName, modifierValue, context)](#bemgetelementblockname-elementname-modifiername-modifiervalue-context)

# bem.getElement(blockName, elementName)  
Version added: 1.0.0

## Summary
Returns a list of matched elements.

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
**Gets elements by the name of the block and the name of the element**:

HTML:

    <html>
    <body>
        <div class="product">
            <div id="name1" class="product__name"></div>
            <div class="product__price"></div>
        </div>
        <div class="product">
            <div id="name2" class="product__name"></div>
            <div class="product__price"></div>
        </div>
    </body>
    </html>

Code:

    var $elements = bem.getElement('product', 'name');

Result:

The `$elements` variable will contain two elements with identifiers `name1` and `name2`.

# bem.getElement(blockName, elementName, modifier)  
Version added: 1.0.0

## Summary
Returns a list of matched elements.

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
**Gets elements by the name of the block, the name of the element and the modifier**:

HTML:

    <html>
    <body>
        <div class="product">
            <div id="name1" class="product__name"></div>
            <div id="name2" class="product__name product__name_is-selected"></div>
        </div>
        <div class="product">
            <div id="name3" class="product__name product__name_is-selected"></div>
            <div class="product__price"></div>
        </div>
    </body>
    </html>

Code:

    var $elements = bem.getElement('product', 'name', 'is-selected');

Result:

The `$elements` variable will contain two elements with identifiers `name2` and `name3`.

**Gets elements by the name of the block, the name of the element and a string of modifiers**:

HTML:

    <html>
    <body>
        <div class="product">
            <div id="name1" class="product__name"></div>
                <div id="name2" class="product__name product__name_is-selected product__name_size_xs"></div>
        </div>
        <div class="product">
            <div id="name3" class="product__name product__name_is-selected"></div>
            <div id="name4" class="product__name product__name_is-selected product__name_size_xs product__name_is-focused"></div>
            <div class="product__price"></div>
        </div>
    </body>
    </html>

Code:

    var $elements = bem.getElement('product', 'name', 'is-selected size_xs');

Result:

    The `$elements` variable will contain two elements with identifiers `name2` and `name4`.

# bem.getElement(blockName, elementName, modifierName, modifierValue)  
Version added: 1.0.0

## Summary
Returns a list of matched elements.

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
**Gets elements by the name of the block, the name of the element, the name of the modifier and the value of the modifier**

HTML:

    <html>
    <body>
        <div class="product">
            <div id="name1" class="product__name"></div>
            <div id="name2" class="product__name product__name_size_xs"></div>
        </div>
        <div class="product">
            <div id="name3" class="product__name product__name_size_xs"></div>
        </div>
        <div class="product">
            <div id="name4" class="product__name product__name_size"></div>
            <div class="product__price"></div>
        </div>
    </body>
    </html>

Code:

    var $elements = bem.getElement('product', 'name', 'size', 'xs');

Result:

The `$elements` variable will contain two elements with identifiers `name2` and `name3`.

# bem.getElement(blockName, elementName, context)  
Version added: 1.0.0

## Summary
Returns a list of matched elements.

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

**`context`**

A DOM-element or jQuery object to search in.

Type: `Element`

## Examples
**Gets elements by the name of the block, the name of the element and the context**:

HTML:

    <html>
    <body>
        <div class="product">
            <div id="name1" class="product__name"></div>
        </div>
        <div class="products">
            <div class="product">
                <div id="name2" class="product__name"></div>
            </div>
            <div class="product">
                <div id="name3" class="product__name"></div>
                <div class="product__price"></div>
            </div>
        </div>
        <div class="product">
            <div id="name4" class="product__name"></div>
        </div>
    </body>
    </html>

Code:

    var $elements = bem.getElement('product', 'name', $('.products'));

Result:

The `$elements` variable will contain two elements with identifiers `name2` and `name3`.

# bem.getElement(blockName, elementName, modifier, context)  
Version added: 1.0.0

## Summary
Returns a list of matched elements.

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

**`context`**

A DOM-element or jQuery object to search in.

Type: `Element`

## Examples
**Gets elements by the name of the block, the name of the element, the modifier and the context**:

HTML:

    <html>
    <body>
        <div class="product">
            <div id="name1" class="product__name"></div>
        </div>
        <div class="products">
            <div class="product">
                <div id="name2" class="product__name"></div>
                <div id="name3" class="product__name product__name_is-selected"></div>
            </div>
            <div class="product">
                <div id="name4" class="product__name product__name_is-selected"></div>
                <div class="product__price"></div>
            </div>
        </div>
        <div class="product">
            <div id="name5" class="product__name product__name_is-selected"></div>
        </div>
    </body>
    </html>

Code:

    var $elements = bem.getElement('product', 'name', 'is-selected', $('.products'));

Result:

The `$elements` variable will contain two elements with identifiers `name3` and `name4`.

**Gets elements by the name of the block, the name of the element, a string of modifiers and the context**:

HTML:

    <html>
    <body>
        <div class="product">
            <div id="name1" class="product__name"></div>
        </div>
        <div class="products">
            <div class="product">
                <div id="name2" class="product__name"></div>
                <div id="name3" class="product__name product__name_is-selected product__name_size_xs"></div>
            </div>
            <div class="product">
                <div id="name4" class="product__name product__name_is-selected"></div>
                <div id="name5" class="product__name product__name_is-selected product__name_size_xs product__name_is-focused"></div>
                <div class="product__price"></div>
            </div>
        </div>
        <div class="product">
            <div id="name6" class="product__name product__name_is-selected product__name_size_xs"></div>
        </div>
    </body>
    </html>

Code:

    var $elements = bem.getElement('product', 'name', 'is-selected size_xs', $('.products'));

Result:

The `$elements` variable will contain two elements with identifiers `name3` and `name5`.

# bem.getElement(blockName, elementName, modifierName, modifierValue, context)  
Version added: 1.0.0

## Summary
Returns a list of matched elements.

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

**`context`**

A DOM-element or jQuery object to search in.

Type: `Element`

## Examples
**Gets elements by the name of the block, the name of the element, the name of the modifier, the value of the modifier and the context**:

HTML:

    <html>
    <body>
        <div class="product">
            <div id="name1" class="product__name"></div>
        </div>
        <div class="products">
            <div class="product">
                <div id="name2" class="product__name"></div>
                <div id="name3" class="product__name product__name_size_xs"></div>
            </div>
            <div class="product">
                <div id="name4" class="product__name product__name_size_xs"></div>
            </div>
            <div class="product">
                <div id="name5" class="product__name product__name_size"></div>
            </div>
        </div>
        <div class="product">
            <div id="name6" class="product__name product__name_size_xs"></div>
        </div>
    </body>
    </html>

Code:

    var $elements = bem.getElement('product', 'name', 'size', 'xs', $('.products'));

Result:

The `$elements` variable will contain two elements with identifiers `name3` and `name4`.