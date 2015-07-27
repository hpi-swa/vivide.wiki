### General Remarks

Many idioms employ general script evaluation semantics and the script editing wizard with its templates. Several patterns are recognized by the wizard such as simple one-to-one mappings. The snippet `[:number | number + 1]` will be expanded to something like:

```Smalltalk
[:in :out | [:objects | objects collect: [:number | number + 1]] 
   value: in) in: [:result | out addAll: result asList]]
```

Note that the formatting may seem rather bogus to the experienced Smalltalk programmer but it is optimized on the block filter, which can be triggerd via `[CMD] + [left/right]`.

Outside the script editor, pattern recognition and template insertion also takes place when calling `#asScript` or `openScript` messages on string literals, block literals, or array literals. Here is an example: 

```Smalltalk
[:number | number + 1] asScript.
```

Here is an example with two script parts: 

```Smalltalk
{
   [:number | number * 2].
   [:even | even + 1].
} asScript.
```

The wizard will also recognize one-to-many mappings as you can see in the example above through `out addAll: result asList`. Here, resulting objects will be converted into a single-element list except for collections that are no `Dictionary`, `ByteArray`, `String`, or `Text`. `nil` will be converted into an empty list.

