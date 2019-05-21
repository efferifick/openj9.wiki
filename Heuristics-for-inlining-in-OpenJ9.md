* `getSymbolAndFindInlineTargets` contains a bunch of methods that we shouldn't inline.
  * [`supressInliningRecognizedInitialCallee`](https://github.com/eclipse/openj9/blob/1d51ace0bcc1080241ca8dd9c7c1eb9806a06a0e/runtime/compiler/env/VMJ9.cpp#L2806) [Methods we don't inline due to heuristics](https://github.com/eclipse/openj9/blob/1d51ace0bcc1080241ca8dd9c7c1eb9806a06a0e/runtime/compiler/env/VMJ9.cpp#L2849)
  * [`checkInlineableWithoutInitialCalleeSymbol`](https://github.com/eclipse/openj9/blob/1d51ace0bcc1080241ca8dd9c7c1eb9806a06a0e/runtime/compiler/env/VMJ9.cpp#L3091) Don't inline interfaces
  * `checkIfTargetInlineable`
    * `TR_J9VMBase::checkInlineableTarget`
* `applyPolicyToTargets` high level sieve that also checks the number of parameter slots.
* `TR_MultipleCallTargetInliner::exceedsSizeThreshold` checks against several size heuristics.
  * `adjustFanInSizeInExceedsSizeThreshold`
* `TR_InlinerBase::exceedsSizeThreshold` also checks other options and looks for constant arguments.
* `inlineCallTarget` checks for IL heuristic
* `doCorrectnessAndSizeChecksForInlineCallTarget` some lower level details for `inlineCallTarget`

