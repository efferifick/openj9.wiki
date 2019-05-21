# Optimization Strategies

Just because your new hello world optimization is now being compiled by the standard build process, doesn't mean that your optimization will get triggered. In order for your optimization to run, you need to add it to at least one optimization strategy.

There are 5 optimization levels in OpenJ9:
* cold
* warm
* hot
* very-hot
* scorching



The optimizations strategies for each optimization level can be found in the [`J9Optimizer.cpp` file](https://github.com/eclipse/openj9/blob/master/runtime/compiler/optimizer/J9Optimizer.cpp)

To add your optimization, you must first create an enum in [OMROptimizations.enum](https://github.com/eclipse/omr/blob/master/compiler/optimizer/OMROptimizations.enum#L29). This enum will then be accessible as `OMR::yourenumname`.

In order for your optimization to run, you need to add your optimization to the [`_opts` array. ](https://github.com/eclipse/openj9/blob/master/runtime/compiler/optimizer/J9Optimizer.cpp#L859). Use the enum that you declared in OMROptimizations.enum and the create method of your optimization.

Then place your optimization in one of these strategies by adding your enum to [one of the arrays](https://github.com/efferifick/openj9/blob/master/runtime/compiler/optimizer/J9Optimizer.cpp#L245)