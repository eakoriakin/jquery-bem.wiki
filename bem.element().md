# Overloads
* [bem.element(blockName, elementName)](#bemelementblockname-elementname)
* [bem.element(blockName, elementName, modifier)](#bemelementblockname-elementname-modifier)
* [bem.element(blockName, elementName, modifier, cssClass)](#bemelementblockname-elementname-modifier-cssclass)
* [bem.element(blockName, elementName, modifiers)](#bemelementblockname-elementname-modifiers)
* [bem.element(blockName, elementName, modifiers, cssClasses)](#bemelementblockname-elementname-modifiers-cssclasses)

# bem.element(blockName, elementName)  
Version added: 1.0.0

## Summary
Creates a CSS class of the element.

## Returns
A CSS class of the element.

Type: `String`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`elementName`**

The name of the element.

Type: `String`

## Examples
**Creates a CSS class of the element using the name of the block and the name of the element**:

Code:

    var elementCssClass = bem.element('product', 'name');

Result:

    'product__name'

# bem.element(blockName, elementName, modifier)  
Version added: 1.0.0

## Summary
Creates a CSS class of the element.

## Returns

A CSS class of the element.

Type: `String`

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
**Creates a CSS class of the element using the name of the block, the name of the element and a string of modifiers**:

Code:

    var elementCssClass = bem.element('product', 'name', 'is-selected is-focused size_xs');

Result:

    'product__name product__name_is-selected product__name_is-focused product__name_size_xs'

# bem.element(blockName, elementName, modifier, cssClass)  
Version added: 1.0.0

## Summary
Creates a CSS class of the element.

## Returns
A CSS class of the element.

Type: `String`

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

**`cssClass`**

One or more additional CSS classes, separated by a space.

Type: `String`

## Examples
**Creates a CSS class of the element using the name of the block, the name of the element, a string of modifiers and a string of CSS classes**:

Code:

    var elementCssClass = bem.element('product', 'name', 'is-selected is-focused size_xs', 'clearfix');

Result:

    'product__name product__name_is-selected product__name_is-focused product__name_size_xs clearfix'

# bem.element(blockName, elementName, modifiers)  
Version added: 1.0.0

## Summary
Creates a CSS class of the element.

## Returns
A CSS class of the element.

Type: `String`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`elementName`**

The name of the element.

Type: `String`

**`modifiers`**

A list of modifiers.

Type: `Array`

## Examples
**Creates a CSS class of the element using the name of the block, the name of the element and a list of modifiers**:

Code:

    var elementCssClass = bem.element(
        'product',
        'name',
        [{ name: 'is-selected' }, { name: 'is-focused' }, { name: 'size', value: 'xs' }]
    );

Result:

    'product__name product__name_is-selected product__name_is-focused product__name_size_xs'

# bem.element(blockName, elementName, modifiers, cssClasses)  
Version added: 1.0.0

## Summary
Creates a CSS class of the element.

## Returns
A CSS class of the element.

Type: `String`

## Parameters
**`blockName`**

The name of the block.

Type: `String`

**`elementName`**

The name of the element.

Type: `String`

**`modifiers`**

A list of modifiers.

Type: `Array`

**`cssClasses`**

A list of CSS classes.

Type: `Array`

## Examples
**Creates a CSS class of the element using the name of the block, the name of the element, a list of modifiers and a list of CSS classes**:

Code:

    var elementCssClass = bem.element(
        'product',
        'name',
        [{ name: 'is-selected' }, { name: 'is-focused' }, { name: 'size', value: 'xs' }],
        ['clearfix']
    );

Result:

    'product__name product__name_is-selected product__name_is-focused product__name_size_xs clearfix'