

\section{Fresnel coefficients}

The functions \texttt{recursive.fresnel} and \texttt{multilayer} both
compute the Fresnel coefficients for a multilayer stack, using two
different methods (recursive application of Fresnel coefficients for a
layer; and transfer matrix, respectively). \texttt{multilayer} is more versatile in that it also returns the fields and enhancement factors. \texttt{recursive.fresnel},  on the other hand, is more robust for some calculations involving lossless layers. Both functions are complemented by a faster implementation in \texttt{C++}, though the output is not as comprehensive.