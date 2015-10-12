# Overloads
* [bem.block(blockName, modifier)  ](#bemblockblockname-modifier)
* [[my internal link|bem.block()#bemblockblockname-modifier]]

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