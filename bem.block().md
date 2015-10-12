# Overloads
* [bem.block(blockName, modifier)](#bemblockblockname-modifier)
* [bem.block(blockName, modifier, cssClass)](#bemblockblockname-modifier-cssclass)
* [bem.block(blockName, modifiers)](#bemblockblockname-modifiers)

# bem.block(blockName, modifier)  
Version added: 1.0.0

## Summary
Creates a CSS class of the block.

## Returns
A CSS class of the block.

Type: `String`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`modifier`**

One or more modifiers, separated by a space.

Type: `String`

## Examples
**Creating a CSS class of the block using the name of the block and a string of modifiers**

    var blockCssClass = bem.block('product', 'is-selected is-focused size_xs');

Result:

    'product product_is-selected product_is-focused product_size_xs'

# bem.block(blockName, modifier, cssClass)  
Version added: 1.0.0

## Summary
Creates a CSS class of the block.

## Returns
A CSS class of the block.

Type: `String`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`modifier`**

One or more modifiers, separated by a space.

Type: `String`

**`cssClass`**

One or more additional CSS classes, separated by a space.

Type: `String`

## Examples
**Creating a CSS class of the block using the name of the block, a string of modifiers and a string of CSS classes**

    var blockCssClass = bem.block('product', 'is-selected is-focused size_xs', 'clearfix');

Result:

    'product product_is-selected product_is-focused product_size_xs clearfix'

# bem.block(blockName, modifiers)  
Version added: 1.0.0

## Summary
Creates a CSS class of the block.

## Returns
A CSS class of the block.

Type: `String`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`modifiers`**

A list of modifiers.

Type: `Array`

## Examples
**Creating a CSS class of the block using the name of the block and a list of modifiers**

    var blockCssClass = bem.block(
        'product',
        [{ name: 'is-selected' }, { name: 'is-focused' }, { name: 'size', value: 'xs' }]
    );

Result:

    'product product_is-selected product_is-focused product_size_xs'