Good accompanying accessibility documents maximize usability and utility to all users.

# Respect the Structure

A large part of the DCP's endorsement of LaTeX is the strongly enforced structure and syntax. (See our write-up ["Why LaTeX?""](https://github.com/JCDCalso/accessible-tex-skeletonizer/wiki/Why-LaTeX%3F) for more). Do not attempt to work around syntax and structure, which would defeat the purpose of preparing the document in LaTeX. Examples include:

- Not wrapping lists in an `itemize` or `enumerate` container and instead using line breaks and hyphens
- Using images/screenshots for math equations instead of actually typesetting the math (at this point why bother with LaTeX?)
- Using text formatting (i.e. large sizing and boldface) instead of proper heading structure

## A Note on Heading Structure

For the `article` document class, LaTeX has the following levels of depth

- `\section{}` for heading level H1
- `\subsection{}` for H2
- `\subsubsection{}` for H3
- `\paragraph{}` for H4
- `\subparagraph{}` for H5

At the time of this writing, [our template](https://github.com/JCDCalso/accessible-tex-skeletonizer) reserves `\section{}` for each slide. There is a `\subsection{}` for the slide image/screenshot and a `\subsection{}` for the accompanying text/descriptors/etc.

We actively encourage that the other heading levels be used to maximize the logical organization of the accompanying document and the verbose descriptions that make up each slide.