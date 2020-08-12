# Inference package

## Pipeline

Draft of the updated pipeline:

1. Parse Python code into representation
2. Abstract interpretation on types
   * Resolve possible identities of all functions
   * Expand macros
   * Infer types
   * Infer whether a function is pure?
3. Monomorphization
4. **[Change]** Abstract interpretation on monomorphized graph to infer other properties
   * Shape
   * Computation cost?
   * Memory cost?
   * Mono again if we want to specialize on shapes
5. Rest of pipeline: optimization, backends

## Supporting mutation

Just an example to help me think:

```python
def inc0(x):
    x[0] += 1
    return None

def main(x, y):
    # None of these statements can be reordered
    inc0(x)
    z = x + y
    inc0(x)
    return z
```

Probably the only good solution is to assume that every single variable is in a cell/reference. Pure functions would return the universe it received as its argument, so it would be up to the optimizer to figure that out. We should be able to merge accesses when they have the same universe, and remove newly created cells, and ultimately handle pure programs properly.

## Annotations

User-provided type annotations should be supported. Note that the information may be insufficient to generate a `node.abstract`, for example `x: ndarray` does not tell us the type of elements in the ndarray, and annotations might also be generics.

## External functions

To each external function we will associate a type inferrer.

Currently, many external functions are "composite" meaning that they are expanded to graphs and inference is done on these graphs.

I propose to rethink this so that there is an inferrer for the whole function and the "composite" implementation is generated given the already inferred input and output types, such that the resulting graph is already typed. This will considerably ease pressure on the inferrer, which will not have to step into these graphs.

## Separate type/shape inference

If we can assume that the structure of the program does not depend on the values of the shapes, we can infer shapes in a second pass.

First we infer types and with them the structure of the program, so that we have a clean graph after monomorphization where all functions are identifiable.

Then we can use this graph to infer shapes, both for checking and also to specialize further (with a second monomorphization). We also have the option of generating an efficient shape calculator for the program that can be run on each invocation with little overhead. That way, we could infer the shape of the product of a list of matrices without having to unroll the loop: we just generate a program that loops through the shapes and performs the appropriate computation.

It is possible that the structure of the program might depend on the number of dimensions of the tensor, so the length of the shape. We may therefore keep the number of dimensions as part of the type, so the type inference would be shape-agnostic, but we would still know whether we are manipulating scalars, vectors, matrices, etc.

## Plan (partial)

1. Support user-provided type annotations (1 wk)
   * Modify parser to put the information into `node.annotation`
   * Modify inferrer to check that `node.annotation` is respected

2. Support composites that are expanded after inference (1 wk)
   * Design the interface
     * Implementation, written in Python
     * Inferrer
   * The inferrer considers them as primitives
   * An optimization pass expands them
     * Use a similar inference/mono trick as the gradient

3. Separate shape inference from type inference (2 wk)
   * Add the number of dimensions as part of the type
   * Split every inferrer in two functions
   * Avoid shape inference altogether when the information is absent

4. Make the Universe-based generation all-encompassing
   * This is in order to support systems with mutable references
   * Every variable now creates a key into the universe
   * Functions now take these keys as references
   * Primitives take dereferenced data

5. Add support for mutation statements
   * []=, .=, +=, etc.
   * Only for inference, add no support past monomorphize

6. Add support for normal classes
   * Dataclasses function as they do now
   * Figure out what the fields are
     * Occurrence of `self.xyz` means that xyz is a field
   * `self.xyz` would be pending until a statement like `self.xyz = ...` is resolved
