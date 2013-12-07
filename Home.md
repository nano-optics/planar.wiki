Solves the electromagnetic problem of reflection and transmission at a multilayer planar interface. Also computes the decay rates for a dipolar emitter near a multilayer structure.


\section{Fresnel coefficients}

The functions \texttt{recursive.fresnel} and \texttt{multilayer} both
compute the Fresnel coefficients for a multilayer stack, using two
different methods (recursive application of Fresnel coefficients for a
layer; and transfer matrix, respectively). \texttt{multilayer} is more versatile in that it also returns the fields and enhancement factors. \texttt{recursive.fresnel},  on the other hand, is more robust for some calculations involving lossless layers. Both functions are complemented by a faster implementation in \texttt{C++}, though the output is not as comprehensive.

This wiki provides information to start using the package.

[to get started](wiki/Installation)

[various utility functions](wiki/functions)

### Demos

[Stop-band of a multilayer stack](wiki/bragg_stack)

[Internal field in a multilayer stack](wiki/field_multilayer)

[Reflectivity against angle in the Kretschmann configuration](wiki/kretschmann_reflectivity)

[Sensing in the Kretschmann configuration](wiki/kretschmann_sensing)

[Dipole radiation pattern near a planar interface](wiki/LFIEF_patterns)

[Near-field from TIR of gaussian beam](wiki/gaussian_beam) (work in progress)