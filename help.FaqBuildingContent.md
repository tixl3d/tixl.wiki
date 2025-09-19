# Building graphs

## Best practices for making "subpatches" 
❔ _(are they called that?) - e.g. what kind of stuff should i encapsulate in a subpatch? for example for 2d effects does it make sense to have each patch output a texture that i then switch with a picktexture? How about 3d stuff (like particles effects or other 3d objects?)_

This is an excellent question. This is basically a matter of personal taste and preferences. But there are some indicators that might help you making these decisions:

### When to create sub-graphs
- Whenever you see parts of your graph being repeated multiple times (e.g. more than 2) it's a strong indicator that something could be generalized here. This could be scenes (e.g. a 3d-element repeating), effects (e.g. some Combination of Point modifies), Typographical elements (e.g. Opening titles displaying names), math logo (some logic that computes the size of an element), etc.
- A single nested operator is probably too small. Most ops have between 2 and 30 ops. 
- Most operator have a primary output (which types define it's color).
- Very few have additional outputs (e.g. secondary image texture).
- Adding parameters (e.g. the "Names" of the before-mentioned titles) is fast an easy. You can always change, rearrange, or rename parameters.


## Variables. 

### How do they work? 

❔ _I would like to define a bunch of global variables that i can then use in any subpatch in the demo. Mostly this would be to have a bunch of variables telling the various subpatches which variant to pick based on midi or whatnot._ 

Variables are part of the _Evaluation Context_. There are stored in dictoraries by name for float, int and vector types.
This means you need to assign them using [SetFloat], [SetBool] etc early in the graph (I.e. on the right side, close to the final output) so they can be used further down the graph (on the left side).

Variables can be overridden in sub graphs (the previous value will be restored).

## Flow Control

### Conditional stuff. 
❔ _How do i do "if(time>=16.0 && time<18.0) {..." in tooll? I would like to enable/disable stuff based on this kind of setup as that's how i typically have done my demo designs. _

The

