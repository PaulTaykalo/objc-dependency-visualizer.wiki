# The idea
The idea for building dependency tree using Swifts AST (Abstract syntax tree) is relatively simple
Swifts AST contains all information that can be needed in order to build dependency tree
All dependencies can be tracked relatively easy by traversing the AST and gathering information attached
to the nodes of AST

# Input source
In the current version of the visualizer, output of the `--ast-dump` is used
For this, we would need to change swift compiler to our proxy and run build phase once
Setup instructions can be found [here](https://github.com/keith/xcode-ast-dump)

# Processing
The current version of the dependency visualizer parses the output of the `--ast-dump` and builds own AST tree, using Ruby library. The parsing itself is not 100% perfect due to some [instability](https://github.com/apple/swift/pull/12201) :) and fragility of the output.
In general, it cannot be used as the source of truth, so some parts can be missed, while some unexpected dependencies can be found

# Pros
* Potentially the most detailed dependency tree can be built
* Different types of the dependencies can be tracked easily
* Different objects can be tracked easily

# Cons
* Fragile, plugin/driver will be more reliable
* No optimizations are performed over AST tree
* Slow tree traversing for big projects 

# Running

```
./generate-objc-dependencies-to-json.rb --ast-file file.ast > origin.js
```
