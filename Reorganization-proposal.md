
# Myia reorganization


## Problem

Myia is too large and too ambitious a project. Its expected release date has been pushed ahead many times already because of missing features that were deemed essential for real world use.

This being said, the project is not totally monolithic. I believe certain parts could be taken apart and split off to separate projects which would still provide value to researchers. This has the following key benefits:

1. Value can be provided to researchers faster.
2. User feedback can spur improvements to these parts of the system. Some may become collaborators.
3. It mitigates the risk that similar libraries are created in parallel and released quicker by richer actors.


## Proposed split

As a first stage I propose to split the project as follows (placeholder names):

* `infr`
  * Graph and type representation.
  * Type and shape inference.
* `morsl`
  * Monomorphization? (could also be in `infr`)
  * (NEW) Morsel the graphs into parts that can be compiled to optimized representations, and parts that can't, according to customizable rules.
  * (NEW) Reconstruct Python functions as a mix of optimized and non-optimized parts.
  * (NEW) Diagnosis tool to show the user what chunks of their code we are able to optimize.
  * Graph optimization
* `backend-llvm`, `backend-relay`, ...
  * Implement custom morseling rules corresponding to backend limitations
  * Backends to compile the morsels to
* `frontend-pytorch`, `frontend-jax`, ...
  * Implement custom morseling rules corresponding to frontend limitations
  * Generate gradients inside the morsels and wrap them using the required API
* Possibly: `overload` and `intern`.


## Justification

### Inference

`infr` would be *immediately useful* to debug current code.

It would also be useful outside of the machine learning community, which increases the number of eyeballs and the chance of having external collaborators.

Furthermore, as substantial code bases are fed through the inferrer, it will be necessary to make sure that it scales well.

### Morseling

The current direction is a holistic approch where we compile entire programs using Myia. I am starting to believe this might be a mistake and we could provide value much faster if we were able to extract the compilable parts automatically and only handle these.

I propose to focus on having only the inferrer be able to go through as much of the Python language as possible. Once it does, we endeavor to identify the graphs and subgraphs that further steps in the pipeline could handle.

* The parts we can't handle (mutation, unknown operations, etc.) we regenerate Python for, mirroring the original code.
* The parts we can handle, we create new function symbols for, which we insert in the Python code, and then we proceed to compile/transform these parts.

The morseling rules would depend on the rest of the pipeline:

* Some backends may only understand some operations.
* Some backends may not understand control flow.
* If we want to compute gradients, we can only include operations that we have rules for.
* But gradients are not integral anymore: they are just one kind of transform that we might want to have. All we have so far can be useful without having any gradients at all.

Thus we could design a general morseling algorithm that backends and frontends can peruse in order to transform or optimize program chunks. This, also, can be useful in many domains.

### Backends

Same as we have now, but if each backend can define its own morseling logic, we can throw away uniformity requirements: each backend can have its own primitives.

### Frontends

PyTorch, Jax and other frameworks have ways to define custom operations with custom gradient logic. We can leverage this by combining our gradient transforms and a different backend in order to compile optimized chunks that are as large as possible.
