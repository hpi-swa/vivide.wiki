### Introduction

This page should illustrate some examples of how to use scripts in your object-oriented code and how to use object-oriented code in your scripts. It also covers a mixture of Morphic's morphs and Vivide's panes.

This page will not consider the interactive script editor of Vivide. It will rather provide examples that can be executed with a do-it in any workspace.

Due to history reasons, the terms *query* and *script* can be used interchangeably.

### Embedding Vivide in a Morph



```Smalltalk
ViPane new
   currentQuery: [:num | num * num] asScript;
   objects: #(1 2 3 4);
   openInWorld.
```