# Discussion

This article discusses the [example accessible description of the ISS diagram](https://github.com/JCDCalso/accessible-tex-skeletonizer/wiki/Example-Verbose-Description-of-a-Complex-Image#research-berthing-and-docking-modules).

# Structured Descriptions are Accessible

## Structure through Headings and Lists

Heading structure was preserved and respected throughout, with both explicit LaTeX syntax provided as examples and in the markdown structure of the article itself. 

This is an extremely verbose description, but to break up the verbosity lists and subsectioning were used. This ensures that the screen reader user is not subjected to a wall of text, but is empowered to navigate to relevant sections they deem useful. This mirrors the experience of an individual with full sight, who can focus on parts of the image at their own discretion.

## Structure through Context-Aware Logic and Flow

The description began with a general overview to orient the reader to what the image was trying to convey, its complexity, and a general sense of organization. It "grounds" the reader and establishes a logic of accessible communication from the remediator/accessibility engineer to the reader. The overview can be thought of as "an extended alt text," and is often more robust, descriptive, and useful on its own than basic confined alt text. 

Note that this pattern of "overview, then details" follows as the image is further broken down into its components and levels of granularity. We do not skip straight into flooding the reader with details; instead, we continue discussing logical hierarchies of our complex image, mirrored in our document hierarchy with subsectioning and nested lists (which are strongly syntactically enforced in LaTeX).

There is overall a logic of explaining ISS components in context of the image itself; instead of working in an arbitrary fashion, e.g. starting at the top of the image and working clockwise, care was taken to communicate the image in a context relevant to how the ISS is constructed or functions. 

Note that this is where subject matter expertise of the accessibility engineer comes into play: the accessibility engineer has knowledge of the context this image is being used in. In this case, that context is connectivity of elements and the organization of functional modules around them, so the organization of the actual long description reflects that with the use of sectioning (heading structure) and clear organization.

Additionally, as mentioned earlier, the author of this example did not have any background in aerospace, engineering, or space station construction (the author is by training a bioinformatician/data analyst in computational medicine). Yet this exemplar description illustrates that commitment to structured communication of the image can still make a significant and meaningful difference in communicating complex images to screen reader users.

## Structure through Self-Referential Elements

A level of interactivity is achieved with descriptive hyperlinks that link to other sections within the same text. This was utilized to keep the reader grounded when breaks in a logical flow were unavoidable, but also to signal to the reader that there are dedicated sections for certain elements (i.e. the skeleton of the ISS has its own section separate from the research modules). Again, it reinforces a [guiding logic](#structure-through-context-aware-logic-and-flow) that must be established by the remediator or accessibility engineer. This level of interactivity also allows a more universal experience; a reader can choose to follow the link to a different part of the article or continue with the current description, jumping back and forth as one would when parsing the visual elements of a complex image.

This tool is another reason why markup languages (HTML, LaTeX, Markdown) are significantly more accessible than standard word processors (Word, Docs). Word processing software does not have the same native and **portable** support for self-referencing. 

It is imperative that accessibility engineers who make use of self-referencing hyperlinks follow the tenets of [descriptive hyperlinks](https://www.section508.gov/blog/accessibility-bytes/descriptive-links-and-hypertext/) and [relevant documentation for LaTeX hyperref](https://ctan.org/pkg/hyperref).

# Final Points

## Long Descriptions Are Not Supplemental

Do **not** add information to long descriptions (or [Accompanying Accessibility Documents](https://github.com/JCDCalso/accessible-tex-skeletonizer/wiki/About#structure-of-the-accompanying-document)) that was otherwise excluded in the original content. It may be tempting to "sneak in" additional information into these accessible formats (similar to how some designers might try to use alt text as a caption). The structured long description might be especially tempting, given the opportunities for adding more sections and subsections. 

In the example description, the author did not include information that was not native to the image itself. No additional details were provided about what the purpose of each module was, for example. This provides for an equal experience between users who rely only on the image and users who rely on alt text and long descriptions. 

A somewhat contradictory caveat to this is the concept of tailoring descriptions to the context the image is used in. One may choose to highlight the chronology of how these elements were added if the image was used in the context of a lecture detailing the various missions that added to the ISS. In this scenario, extra information - both implicit and explicit - is inevitable and a sign of thoughtful remediation.