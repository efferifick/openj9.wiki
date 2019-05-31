# Optimization Strategies

Just because your new hello world optimization is now being compiled by the standard build process, doesn't mean that your optimization will get triggered. In order for your optimization to run, you need to add it to at least one optimization strategy.

There are 5 optimization levels in OpenJ9:
* cold
* warm
* hot
* very-hot
* scorching



The optimizations strategies for each optimization level can be found in the [`J9Optimizer.cpp` file](https://github.com/eclipse/openj9/blob/master/runtime/compiler/optimizer/J9Optimizer.cpp). Each level is actually a bit more nuanced, and warm is actually the default level for all compiles, unless a few special circumstances apply.

To add your optimization, you must first create an enum in [OMROptimizations.enum](https://github.com/eclipse/omr/blob/master/compiler/optimizer/OMROptimizations.enum#L29). This enum will then be accessible as `OMR::yourenumname`.

In order for your optimization to run, you need to let the optimizer know about your optimization. 
1) Include your opt by adding `#include "<path-to-your-opt's-headerfile>"` [here](https://github.com/efferifick/openj9/blob/master/runtime/compiler/optimizer/J9Optimizer.cpp#L78)

2) add your opt to the [`_opts` array. ](https://github.com/eclipse/openj9/blob/master/runtime/compiler/optimizer/J9Optimizer.cpp#L859). Use the enum that you declared in OMROptimizations.enum and the create method of your optimization.

3) Place your optimization in one of these strategies by adding your enum to [one of the arrays](https://github.com/efferifick/openj9/blob/master/runtime/compiler/optimizer/J9Optimizer.cpp#L245)

**Do not place the opt in plain warm however**, as it is [overridden](https://github.com/eclipse/openj9/blob/69e9b4f8054818b352cea0c0315b84f7a82d1e0b/runtime/compiler/optimizer/J9Optimizer.cpp#L924) by the cheapwarm strategy.