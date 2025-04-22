This approach is informed by internal research and [guidelines provided by the W3C Web Accessibility Initiative](https://www.w3.org/WAI/tutorials/images/complex/) on complex image accessibility.

# Context Dictates Priority

The concise nature of alt text fundamentally limits what can be communicated, so proritize and triage elements that are relevant to the context the image is being used in. Alt text should focus on elements that are most relevant to the context in which the image is used. Not all components can or should be captured in detail.

In the [example image of the International Space Station](https://camo.githubusercontent.com/511b86ecd9327d2017d597771832c1897d2ed2fc3670ba7e78c06df82adce7bd/68747470733a2f2f7777772e6e6173612e676f762f77702d636f6e74656e742f75706c6f6164732f323032332f30352f6973732d626c6f776f75742d757064617465642d766965772d323032332d3330302e706e67), alt text cannot provide a complete overview of all labeled modules. Instead, it should indicate overall complexity and selectively highlight components that support the surrounding content.

For example, in instructional material covering the integrated truss structure, alt text might emphasize the linear bus elements.  
Example:  
“Complex 3D rendering of the International Space Station with over forty labeled components. Nine main components make up the linear bus structure to which other elements attach.”

Alternatively, in a context focusing on photovoltaic systems, alt text may instead prioritize solar panel structures.  
Example:
“Complex 3D rendering of the International Space Station. Four main solar panels on the central structure, six roll-out solar arrays, and approximately ten smaller solar arrays across various submodules.”

Alt text must align with the pedagogical or contextual focus of the surrounding material.

# Consider Alternative Representations

This consideration is especially important for graphs and data visualizations. Depending on the complexity, a table may provide the necessary detailed data, while alt text is used to convey major trends or high-level takeaways.

Context again dictates the appropriate focus. For instance, if the chart is used to highlight periods of high revenue, alt text should emphasize peak years. If the graphic depicts regression analysis, then alt text should describe correlation strength, directionality, and general data distribution.

It is essential that any accompanying data tables are [properly formatted with semantic headers](https://www.w3.org/WAI/tutorials/tables/), in order to avoid introducing new accessibility issues during remediation.

# Long Description

The purpose of this repository is the implementation of long descriptions as accompanying documents in LaTeX. [An exemplar of such](https://github.com/JCDCalso/accessible-tex-skeletonizer/wiki/Example-Verbose-Description-of-a-Complex-Image) is provided. It is important to emphasize that alt text is still necessary to communicate key context-aware details and to indicate the existence and location of a long description. 

**Never include hyperlinks** in alt text. This violates both functional and semantic expectations of screen reader interaction.