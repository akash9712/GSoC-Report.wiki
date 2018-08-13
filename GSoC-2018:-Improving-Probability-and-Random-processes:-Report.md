
# About Me
My name is Akash Vaish, and I am an undergraduate student studying maths and computer science in BITS Pilani, Goa Campus.

# Introduction
My GSoC work was focused on improving the `stats` module of SymPy, and the work done during the summers revolved around implementing new features and making some improvements to the existing module.

## Pull Requests
### Major additions:
* [#14218](https://github.com/sympy/sympy/pull/14218): Basic implementation of missing classes in drv.py.
* [#14777](https://github.com/sympy/sympy/pull/14777): Removed `ProductDiscretePSpace` and `ProductContinuousPSpace`.
* [#14764](https://github.com/sympy/sympy/pull/14764): Basic structure for Joint probability classes
* [#14847](https://github.com/sympy/sympy/pull/14847): Added multivariate forms of Laplace, studentT and NormalGamma distributions
* [#14989](https://github.com/sympy/sympy/pull/14989): Added `Joint_Handmade`, `MarginalDistribution`, `CompoundDistribution` in stats

### Miscellaneous
* [#14930](https://github.com/sympy/sympy/pull/14930): Convert `list` arguments to `ImmutableDenseMatrix` for multivariate RVs
* [#14937](https://github.com/sympy/sympy/pull/14937): Minor fix in `ContinuousRV`
* [#14995](https://github.com/sympy/sympy/pull/14995): Modification in `MarginalDistribution.pdf`
* [#15074](https://github.com/sympy/sympy/pull/15074): Multivariate Random symbol does not raise error if name is 'N'

### Open Pull Requests
* [#15045](https://github.com/sympy/sympy/pull/15045): Modified `MarginalDistribution`
* [#15058](https://github.com/sympy/sympy/pull/15058): Added `BernoulliProcess`
* [#15063](https://github.com/sympy/sympy/pull/15063): Documentation changes in stats/joint_rv_types.py
* [#15079](https://github.com/sympy/sympy/pull/15079): Added `integrate` for joint probability spaces 

### Closed Pull Requests
* [#14730](https://github.com/sympy/sympy/pull/14730): [WIP]Allow expressions with multiple discrete random variables
* [#14855](https://github.com/sympy/sympy/pull/14855): Compound distribution PDF
* [#14888](https://github.com/sympy/sympy/pull/14888): Add checks for particular compound distributions
* [#14951](https://github.com/sympy/sympy/pull/14951): Added `JointRV` and `MarginalDistribution` in stats

# Future Work
* Adding stochastic processes, starting by completing [#15058](https:github.com/sympy/sympy/pull/15058)
* Implementing methods like `probability` for joint and compound distributions.
* Making SymPy random variables exportable to PyStan and PyMC3

# Conclusion
Overall, I think some significant improvements were made to the statistics module of SymPy, which includes improvements to the implementation of discrete random variables, handling of expressions with different type(continuous and discrete) random variables, joint distributions, and compound distributions.  There are some points, as stated above, on which I shall continue working on the unfinished work in the future, and hopefully complete in the near future.  
The summer has been a good learning experience for me. I am grateful to my project mentors [Francesco Bonazzi](https://github.com/Upabjojr) and [Kalevi Suominen](https://github.com/jksuom) for their help throughout the entire project. Most of the work I have done could not have been possible without their guidance. I would also like to thank [Aaron Meurer](https://github.com/asmeurer), my org. admin, for giving me this opportunity.