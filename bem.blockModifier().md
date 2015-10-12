# Overloads
* [bem.blockModifier(blockName, modifier)](#bemblockmodifierblockname-modifier)
* [bem.blockModifier(blockName, modifierName, modifierValue)](#bemblockmodifierblockname-modifiername-modifiervalue)
* [bem.blockModifier(blockName, modifiers)](#bemblockmodifierblockname-modifiers)

# bem.blockModifier(blockName, modifier)  
Version added: 1.0.0

## Summary
Creates a CSS class of the block's modifier.

## Returns
A CSS class of the block's modifier.

Type: `String`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`modifier`**

One or more modifiers, separated by a space.

Type: String

## Examples
**Creates a CSS class of the block's modifier using the name of the block and a string of modifiers**:

Code:

    var blockModifierCssClass = bem.blockModifier('product', 'is-selected is-focused size_xs');

Result:

    'product_is-selected product_is-focused product_size_xs'

# bem.blockModifier(blockName, modifierName, modifierValue)  
Version added: 1.0.0

## Summary
Creates a CSS class of the block's modifier.

## Returns
A CSS class of the block's modifier.

Type: `String`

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
**Creates a CSS class of the block's modifier using the name of the block, the name of the modifier and the value of the modifier**:

Code:

    var blockModifierCssClass = bem.blockModifier('product', 'size', 'xs');

Result:

    'product_size_xs'

# bem.blockModifier(blockName, modifiers)  
Version added: 1.0.0

## Summary
Creates a CSS class of the block's modifier.

## Returns
A CSS class of the block's modifier.

Type: `String`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`modifiers`**

A list of modifiers.

Type: `Array`

## Examples
**Creates a CSS class of the block's modifier using the name of the block and a list of modifiers**:

Code:

    var blockModifierCssClass = bem.blockModifier(
        'product',
        [{ name: 'is-selected' }, { name: 'is-focused' }, { name: 'size', value: 'xs' }]
    );

Result:

    'product_is-selected product_is-focused product_size_xs'