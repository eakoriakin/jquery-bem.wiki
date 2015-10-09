# What is Bem.JS?
Bem.JS is a small JavaScript library that helps to create CSS classes according to the BEM methodology and add, remove, modify CSS classes of DOM elements or select DOM elements by BEM-like CSS classes. More about the BEM methodology can be found here.

# Download
* [The compressed, production Bem.JS](https://github.com/eakoryakin/Bem.JS/blob/master/build/bem-js.min.js)
* [The uncompressed, development Bem.JS](https://github.com/eakoryakin/Bem.JS/blob/master/build/bem-js.js)
* [The npm module of Bem.JS](https://www.npmjs.org/package/bem-js)

# Npm
    npm install bem-js

# API
## Fields
### [bem.elementSeparator](/eakoryakin/Bem.JS/wiki/bem.elementSeparator)
The separator that is used for separating the name of the block from the name of the element.

### [bem.modifierSeparator](/eakoryakin/Bem.JS/wiki/bem.modifierSeparator)
The separator that is used for separating the name of the block or element from the name of the modifier.

### [bem.modifierValueSeparator](/eakoryakin/Bem.JS/wiki/bem.modifierValueSeparator)
The separator that is used for separating the name of the modifier from the value of the modifier.

## Methods
### [bem.block()](/eakoryakin/Bem.JS/wiki/bem.block())
Creates a CSS class of the block.

### [bem.blockModifier()](/eakoryakin/Bem.JS/wiki/bem.blockModifier())
Creates a CSS class of the block's modifier.

### [bem.element()](/eakoryakin/Bem.JS/wiki/bem.element())
Creates a CSS class of the element.

### [bem.elementModifier()](/eakoryakin/Bem.JS/wiki/bem.elementModifier())
Creates a CSS class of the element's modifier.

### [bem.getBlock()](/eakoryakin/Bem.JS/wiki/bem.getBlock())
Returns a list of matched blocks.

### [bem.getElement()](/eakoryakin/Bem.JS/wiki/bem.getElement())
Returns a list of matched elements.

## Methods (jQuery)
### [jQuery.fn.addModifier()](/eakoryakin/Bem.JS/wiki/jQuery.fn.addModifier())
Adds the modifier(s) to each block or element of the current set of jQuery objects. This method retains chaining.

### [jQuery.fn.blockName()](/eakoryakin/Bem.JS/wiki/jQuery.fn.blockName())
Returns the name of the first block of the current set of jQuery objects. The name of the block is taken from the first CSS class.

### [jQuery.fn.elementName()](/eakoryakin/Bem.JS/wiki/jQuery.fn.elementName())
Returns the name of the first element of the current set of jQuery objects. The name of the element is taken from the first CSS class.

### [jQuery.fn.getBlock()](/eakoryakin/Bem.JS/wiki/jQuery.fn.getBlock())
Returns a list of matched blocks, containing in the current set of jQuery objects.

### [jQuery.fn.getElement()](/eakoryakin/Bem.JS/wiki/jQuery.fn.getElement())
Returns a list of matched elements, containing in the current set of jQuery objects. The name of the block for the element is taken each time from the jQuery object in the current set of jQuery objects.

### [jQuery.fn.hasModifier()](/eakoryakin/Bem.JS/wiki/jQuery.fn.hasModifier())
Determines whether any of the set of jQuery objects has the modifier(s).

### [jQuery.fn.isBlock()](/eakoryakin/Bem.JS/wiki/jQuery.fn.isBlock())
Determines whether the first jQuery object of the set of jQuery objects is a block.

### [jQuery.fn.isElement()](/eakoryakin/Bem.JS/wiki/jQuery.fn.isElement())
Determines whether the first jQuery object of the set of jQuery objects is an element.

### [jQuery.fn.modifierValue()](/eakoryakin/Bem.JS/wiki/jQuery.fn.modifierValue())
Returns the value of the modifier of the first block or element of the current set of jQuery objects.

### [jQuery.fn.removeModifier()](/eakoryakin/Bem.JS/wiki/jQuery.fn.removeModifier())
Removes the modifier(s) from each block or element of the current set of jQuery objects. This method retains chaining.