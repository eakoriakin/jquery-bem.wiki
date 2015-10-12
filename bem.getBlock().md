# Overloads
* [bem.getBlock(blockName)](#bemgetblockblockname)
* [bem.getBlock(blockName, modifier)](#bemgetblockblockname-modifier)
* [bem.getBlock(blockName, modifierName, modifierValue)](#bemgetblockblockname-modifiername-modifiervalue)
* [bem.getBlock(blockName, context)](#bemgetblockblockname-context)
* [bem.getBlock(blockName, modifier, context)](#bemgetblockblockname-modifier-context)
* [bem.getBlock(blockName, modifierName, modifierValue, context)](#bemgetblockblockname-modifiername-modifiervalue-context)

# bem.getBlock(blockName)  
Version added: 1.0.0

## Summary
Returns a list of matched blocks.

## Returns
A list of matched blocks if there are any; otherwise - an empty list.

Type: `jQuery object`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

## Examples
**Gets blocks by the name of the block**:

HTML:

    <html>
    <body>
        <div id="product1" class="product"></div>
        <div class="offer"></div>
        <div id="product2" class="product"></div>
    </body>
    </html>

Code:
  
    var $blocks = bem.getBlock('product');

Result:

The `$blocks` variable will contain two blocks with identifiers `product1` and `product2`.

# bem.getBlock(blockName, modifier)  
Version added: 1.0.0

## Summary
Returns a list of matched blocks.

## Returns
A list of matched blocks if there are any; otherwise - an empty list.

Type: `jQuery object`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`modifier`**

One or more modifiers, separated by a space.

Type: `String`

## Examples
**Gets blocks by the name of the block and the modifier**:

HTML:

    <html>
    <body>
        <div id="product1" class="product"></div>
        <div id="product2" class="product product_is-selected"></div>
        <div class="offer"></div>
        <div id="product3" class="product product_is-selected"></div>
    </body>
    </html>

Code:

    var $blocks = bem.getBlock('product', 'is-selected');

Result:

The `$blocks` variable will contain two blocks with identifiers `product2` and `product3`.

**Gets blocks by the name of the block and a string of modifiers**:

HTML:

    <html>
    <body>
        <div id="product1" class="product"></div>
        <div id="product2" class="product product_is-selected product_size_xs"></div>
        <div class="offer"></div>
        <div id="product3" class="product product_is-selected"></div>
        <div id="product4" class="product product_is-selected product_size_xs product_is-focused"></div>
    </body>
    </html>

Code:

    var $blocks = bem.getBlock('product', 'is-selected size_xs');

Result:

The `$blocks` variable will contain two blocks with identifiers `product2` and `product4`.

# bem.getBlock(blockName, modifierName, modifierValue)  
Version added: 1.0.0

## Summary
Returns a list of matched blocks.

## Returns
A list of matched blocks if there are any; otherwise - an empty list.

Type: `jQuery object`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`modifierName`**

The name of the modifier.

Type: `String`

**`modifierValue`**

The value of the modifier.

Type: `String`

## Examples
**Gets blocks by the name of the block, the name of the modifier and the value of the modifier**:

HTML:

    <html>
    <body>
        <div id="product1" class="product"></div>
        <div class="offer"></div>
        <div id="product2" class="product product_size_xs"></div>
        <div id="product3" class="product product_size"></div>
        <div id="product4" class="product product_size_xs"></div>
    </body>
    </html>

Code:

    var $blocks = bem.getBlock('product', 'size', 'xs');

Result:

The `$blocks` variable will contain two blocks with identifiers `product2` and `product4`.

# bem.getBlock(blockName, context)  
Version added: 1.0.0

## Summary
Returns a list of matched blocks.

## Returns
A list of matched blocks if there are any; otherwise - an empty list.

Type: `jQuery object`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`context`**

A DOM-element or jQuery object to search in.

Type: `Element`

## Examples
**Gets blocks by the name of the block and the context**:

HTML:

    <html>
    <body>
        <div id="product1" class="product"></div>
        <div class="products">
            <div id="product2" class="product"></div>
            <div class="offer"></div>
            <div id="product3" class="product"></div>
        </div>
        <div id="product4" class="product"></div>
    </body>
    </html>

Code:

    var $blocks = bem.getBlock('product', $('.products'));

Result:

The `$blocks` variable will contain two blocks with identifiers `product2` and `product3`.

# bem.getBlock(blockName, modifier, context)  
Version added: 1.0.0

## Summary
Returns a list of matched blocks.

## Returns
A list of matched blocks if there are any; otherwise - an empty list.

Type: `jQuery object`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`modifier`**

One or more modifiers, separated by a space.

Type: `String`

**`context`**

A DOM-element or jQuery object to search in.

Type: `Element`

## Examples
**Gets blocks by the name of the block, the modifier and the context**:

HTML:

    <html>
    <body>
        <div id="product1" class="product"></div>
        <div class="products">
            <div id="product2" class="product"></div>
            <div id="product3" class="product product_is-selected"></div>
            <div class="offer"></div>
            <div id="product4" class="product product_is-selected"></div>
        </div>
        <div id="product5" class="product product_is-selected"></div>
    </body>
    </html>

Code:

    var $blocks = bem.getBlock('product', 'is-selected', $('.products'));

Result:

The `$blocks` variable will contain two blocks with identifiers `product3` and `product4`.

**Gets blocks by the name of the block, a string of modifiers and the context**:

HTML:

    <html>
    <body>
        <div id="product1" class="product"></div>
        <div class="products">
            <div id="product2" class="product"></div>
            <div id="product3" class="product product_is-selected product_size_xs"></div>
            <div class="offer"></div>
            <div id="product4" class="product product_is-selected"></div>
            <div id="product5" class="product product_is-selected product_size_xs product_is-focused"></div>
        </div>
        <div id="product5" class="product product_is-selected"></div>
    </body>
    </html>

Code:

    var $blocks = bem.getBlock('product', 'is-selected size_xs', $('.products'));

Result:

The `$blocks` variable will contain two blocks with identifiers `product3` and `product5`.

# bem.getBlock(blockName, modifierName, modifierValue, context)  
Version added: 1.0.0

## Summary
Returns a list of matched blocks.

## Returns

A list of matched blocks if there are any; otherwise - an empty list.

Type: `jQuery object`

## Parameters
**`blockName`**

The name of the block.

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

**Gets blocks by the name of the block, the name of the modifier, the value of the modifier and the context**:

HTML:

    <html>
    <body>
        <div id="product1" class="product"></div>
        <div class="products">
            <div id="product2" class="product"></div>
            <div id="product3" class="product product_size_xs"></div>
            <div id="product4" class="product product_size"></div>
            <div id="product5" class="product product_size_xs"></div>
            <div class="offer"></div>
        </div>
        <div id="product6" class="product product_size_xs"></div>
    </body>
    </html>

Code:

    var $blocks = bem.getBlock('product', 'size', 'xs', $('.products'));

Result:

The `$blocks` variable will contain two blocks with identifiers `product3` and `product5`.