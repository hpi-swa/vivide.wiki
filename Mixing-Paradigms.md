### Introduction

This page should illustrate some examples of how to use scripts in your object-oriented code and how to use object-oriented code in your scripts. It also covers a mixture of Morphic's morphs and Vivide's panes.

This page will not consider the interactive script editor of Vivide. It will rather provide examples that can be executed with a do-it in any workspace.

Due to historic reasons, the terms *query* and *script* can be used interchangeably.

### Embedding Vivide in a Morph

Vivide can be embedded in any Morphic structure because `ViPane` inherits from `Morph`. The following example creates a pane with a script and some objects:

```Smalltalk
ViPane new
   currentQuery: [:num | num * num] asScript;
   objects: #(1 2 3 4);
   openInWorld.
```

Note that a script's view class is specified in the first script part of a script. Although one could think of manually configuring panes with views, we consider it convenient to store the preferred view in the script itself. You can easily do that in the example above:

```Smalltalk
ViPane new
   currentQuery: { [:num | num * num] -> {#view -> ViTableView} } asScript;
   objects: #(1 2 3 4);
   openInWorld.
```

Here, we use the #asScript implementation on any `SequenceableCollection`. The association defines the script's properties, here the `#view` property.