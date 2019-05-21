* `getSymbolAndFindInlineTargets` contains a bunch of methods that we shouldn't inline.
  * `supressInliningRecognizedInitialCallee`
  * `checkInlineableWithoutInitialCalleeSymbol`
  * `checkIfTargetInlineable`
    * `TR_J9VMBase::checkInlineableTarget`
* `applyPolicyToTargets` high level sieve that also checks the number of parameter slots.
* `TR_MultipleCallTargetInliner::exceedsSizeThreshold` checks against several size heuristics.
  * `adjustFanInSizeInExceedsSizeThreshold`
* `TR_InlinerBase::exceedsSizeThreshold` also checks other options and looks for constant arguments.
* `inlineCallTarget` checks for IL heuristic
* `doCorrectnessAndSizeChecksForInlineCallTarget` some lower level details for `inlineCallTarget`

