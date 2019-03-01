If you write a new inlining strategy, instead of changing the inlining strategies in the optimization plans, it would be best to create an inlining strategy that selects the inlining strategy based on command line arguments.

By default, it should call the default inlining strategies.