# How to use the pycrate core objects:
- the Charpy object: a bit string handler and consumer
- the pack_val function: a bit string concatener
- Atom objects: Element representing a basic value
- the Envelope object: sequence of Elements
- the Array object: repeated list of an immutable Element
- the Sequence object: repeated list of a mutable Element

## Charpy
The Charpy class enables to deal with bit strings in Python ; more specifically, it provides a simple API to consume a given bytes buffer into signed or unsigned, big or little endian, integral values, or shorter bytes buffers, providing a length in bits.

## pack_val
The pack_val function allows to pack a list of composite values: signed or unsigned, big or little endian, integral values, or bytes buffers, specifying their length in bits. The function then returns the resulting bytes buffer after concatenating all those composite values. It is the revert part of the Charpy class.
