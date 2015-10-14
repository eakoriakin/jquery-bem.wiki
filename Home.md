# What is jQuery.BEM?
jQuery.BEM is a small JavaScript library that helps to create CSS classes according to the BEM methodology and add, remove, modify CSS classes of DOM elements or select DOM elements by BEM-like CSS classes. More about the BEM methodology can be found here.

# Download
* [The compressed, production jQuery.BEM](https://github.com/eakoryakin/jquery-bem/blob/master/build/bem-js.min.js)
* [The uncompressed, development jQuery.BEM](https://github.com/eakoryakin/jquery-bem/blob/master/build/bem-js.js)
* [The npm module of jQuery.BEM](https://www.npmjs.org/package/bem-js)

# Npm
    npm install bem-js

# API
## Fields
### [bem.elementSeparator](/eakoryakin/jquery-bem/wiki/bem.elementSeparator)
The separator that is used for separating the name of the block from the name of the element.

### [bem.modifierSeparator](/eakoryakin/jquery-bem/wiki/bem.modifierSeparator)
The separator that is used for separating the name of the block or element from the name of the modifier.

### [bem.modifierValueSeparator](/eakoryakin/jquery-bem/wiki/bem.modifierValueSeparator)
The separator that is used for separating the name of the modifier from the value of the modifier.

## Methods
### [bem.block()](/eakoryakin/jquery-bem/wiki/bem.block())
Creates a CSS class of the block.

### [bem.blockModifier()](/eakoryakin/jquery-bem/wiki/bem.blockModifier())
Creates a CSS class of the block's modifier.

### [bem.element()](/eakoryakin/jquery-bem/wiki/bem.element())
Creates a CSS class of the element.

### [bem.elementModifier()](/eakoryakin/jquery-bem/wiki/bem.elementModifier())
Creates a CSS class of the element's modifier.

### [bem.getBlock()](/eakoryakin/jquery-bem/wiki/bem.getBlock())
Returns a list of matched blocks.

### [bem.getElement()](/eakoryakin/jquery-bem/wiki/bem.getElement())
Returns a list of matched elements.

## Methods (jQuery)
### [jQuery.fn.addModifier()](/eakoryakin/jquery-bem/wiki/jQuery.fn.addModifier())
Adds the modifier(s) to each block or element of the current set of jQuery objects. This method retains chaining.

### [jQuery.fn.blockName()](/eakoryakin/jquery-bem/wiki/jQuery.fn.blockName())
Returns the name of the first block of the current set of jQuery objects. The name of the block is taken from the first CSS class.

### [jQuery.fn.elementName()](/eakoryakin/jquery-bem/wiki/jQuery.fn.elementName())
Returns the name of the first element of the current set of jQuery objects. The name of the element is taken from the first CSS class.

### [jQuery.fn.getBlock()](/eakoryakin/jquery-bem/wiki/jQuery.fn.getBlock())
Returns a list of matched blocks, containing in the current set of jQuery objects.

### [jQuery.fn.getElement()](/eakoryakin/jquery-bem/wiki/jQuery.fn.getElement())
Returns a list of matched elements, containing in the current set of jQuery objects. The name of the block for the element is taken each time from the jQuery object in the current set of jQuery objects.

### [jQuery.fn.hasModifier()](/eakoryakin/jquery-bem/wiki/jQuery.fn.hasModifier())
Determines whether any of the set of jQuery objects has the modifier(s).

### [jQuery.fn.isBlock()](/eakoryakin/jquery-bem/wiki/jQuery.fn.isBlock())
Determines whether the first jQuery object of the set of jQuery objects is a block.

### [jQuery.fn.isElement()](/eakoryakin/jquery-bem/wiki/jQuery.fn.isElement())
Determines whether the first jQuery object of the set of jQuery objects is an element.

### [jQuery.fn.modifierValue()](/eakoryakin/jquery-bem/wiki/jQuery.fn.modifierValue())
Returns the value of the modifier of the first block or element of the current set of jQuery objects.

### [jQuery.fn.removeModifier()](/eakoryakin/jquery-bem/wiki/jQuery.fn.removeModifier())
Removes the modifier(s) from each block or element of the current set of jQuery objects. This method retains chaining.