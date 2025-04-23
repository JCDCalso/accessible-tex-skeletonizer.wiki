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

# Long Descriptions Are Not Supplemental

Do **not** add information to long descriptions (or [Accompanying Accessibility Documents](https://github.com/JCDCalso/accessible-tex-skeletonizer/wiki/About#structure-of-the-accompanying-document)) that was otherwise excluded in the original content. It may be tempting to "sneak in" additional information into these accessible formats (similar to how some designers might try to use alt text as a caption). The structured long description might be especially tempting, given the opportunities for adding more sections and subsections. 

In the example description, the author did not include information that was not native to the image itself. No additional details were provided about what the purpose of each module was, for example. This provides for an equal experience between users who rely only on the image and users who rely on alt text and long descriptions. 

A somewhat contradictory caveat to this is the concept of tailoring descriptions to the context the image is used in. One may choose to highlight the chronology of how these elements were added if the image was used in the context of a lecture detailing the various missions that added to the ISS. In this scenario, extra information - both implicit and explicit - is inevitable and a sign of thoughtful remediation.