---
title: Interaction model
permalink: /Interaction_model/
---

I've create a model for representing multi-protein complexes and the sub-species from which they are composed in terms of connected graphs. This simple model is not capable of representing the full complexity that exists in complex formation, but it makes possible a simple approach to looking at a wide range of possible systems of interacting proteins and their associated behaviors.

### Enumeration of simple, connected nonisomorphic graphs

I take a simple view of a multi-protein complex as a graph, where nodes represent proteins, edges represent interactions, and the set of all subgraphs represents the set of all complex subspecies. Nodes are labeled to represent different types of proteins so that there can be multiple occurrences of the same protein in a complex by giving two nodes the same label. Proteins in the model are considered to have defined binding interfaces. This is accomplished by requiring that given two nodes with the same name, the sets of labels to which each nodes is adjacent must be equivalent. I can enumerate a large list of hypothetical complexes which presently includes all simple connected graphs of up to 7 nodes. This amounts to 3395 different systems of interacting proteins.

[Image:4node-example.jpg](/Image:4node-example.jpg "wikilink")