We take compatibility seriously. In order to help clarify our approach, we have a few categories that breaking changes may fall into.

## Obvious

Public contract changes that fall into this category are things like:
* Changing the name or signature of a type/method/property/parameter
* Throwing a new exception in an existing scenario
* Changing the value of a constant or enum

These should never happen without an extremely good reason and talking it through with the owner.

## Subtle 

Changes in this category are things like:
* Causing values returned for a given input to change
* Changing the order of operations

These should be talked through with the owner but are more likely to be okay.

## Unlikely

Changes in this category are things like:
* Changing log output or logging additional information
* Changing timing of operations
* Changing error message text

These are changes that, although public, are unlikely to be depended upon or have no inherent guarantee of stability.

**Changes that are not public and do not fall into the categories above are fine to make at will.
We do not offer any guarantees of stability of these things. Breaking private reflection is completely acceptable.**


