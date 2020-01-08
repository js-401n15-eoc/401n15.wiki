# Functional Programming Tenets
- pure functions
- higher order functions (map, filter, reduce)
- immutable state (cannot modify after creation)

## Pure Functions
- returns result based on what was passed into it
- avoids modifying something outside of its scope (no console logs allowed either)

## Higher Order Functions
- functions that operate on other functions
- ex: squaring nums without (arr2.push(arr1[i] * arr1[i]);) vs. with (map)

## Inheritance
- Example:

``
class Animal {
  constructor(name) {
    this.name  = name;
  }

  walk() {}
}

// Thanks to 'extends', all birds can now do all things animals can
class Bird extends Animal {
  // Birds can also do their own thing.
  fly() {}
}
``

## Error Cheat Sheet
``
Type 	Reason
Error 	generic error
ReferenceError 	an attempt was made to access a variable that is not defined
SyntaxError 	the javascript is not valid
TypeError 	a provided argument was no the allowable type
SystemError 	a NodeJS error that occurs when a system error has occurred
``