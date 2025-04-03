# About this repo

`accessible-tex-skeletonizer` was created for the [Disabilities and Computing Program](https://dcp.ucla.edu/) at UCLA. It is a workflow meant to create accessible [Accompanying Documents](https://github.com/JCDCalso/accessible-tex-skeletonizer/wiki/About-the-%22Accompanying-Document%22-Accessibility-Product#the-accompanying-document-style) for academic courses.

# Motivation

This project sought to bridge [a fundamental gap in making technical STEM content accessible](https://github.com/JCDCalso/accessible-tex-skeletonizer/wiki/Background). The "Accompanying Doc" style grew out of the desire to transition content to LaTeX [(Why LaTeX?)](https://github.com/JCDCalso/accessible-tex-skeletonizer/wiki/Why-LaTeX%3F). Ideally, all content, including drawings and especially mathematical symbols, should be created in LaTeX, but it can be time-consuming to recreate presentation files (with all visual content). **The "Accompanying Doc" style can serve as a flexible and modular platform to bridge course content between their original presentation files to truly accessible digital content.**

# Structure of the "Accompanying Document"

The accessibility document is meant to accompany the slide deck that would have been distributed. It is simply a LaTeX article wherein a screenshot of each slide is accompanied by a breakdown of its contents. 

## The Screenshot/Slide Image
The screenshot is meant to serve as an orientation tool, which can be useful for sighted or low-vision users who may want to switch between the original slide deck file and the accompanying file. Each screenshot should be appropriately captioned and have alt text that also provides the same context for screen reader users to orient themselves to the correct slide. LaTeX allows for captioning and (with appropriate packages) alt text.

## The Explanation or "Breakdown" Portion
The explanation portion under each slide allows for highly structured and detailed descriptions of technical concepts on the slide. This is where the true power of creating accessibility documents in LaTeX. These explanations go beyond the capabilities of basic alt text or even captioning. The strongly enforced structure of LaTeX, with proper headings, lists, mathematical typesetting, and granular control over formatting can and should be used in its entirety to communicate dense, technical topics.

### Example Explanation Portion using the ISS Diagram
If we had a slide deck containing the diagram introduced earlier, we'd be severely limited using alt text to try to faithfully communicate the complete information provided by the image.

![NASA diagram of the International Space Station with over forty labelled components, 3D rendering. Highly complex image used as an example for difficult alt text.](https://www.nasa.gov/wp-content/uploads/2023/05/iss-blowout-updated-view-2023-300.png "NASA diagram of the International Space Station with over forty labelled components, 3D rendering. Highly complex image used as an example for difficult alt text.") 

Our alt text might say something like "NASA 3D rendering of the International Space Station, exploded view with over forty labelled components." We could _try_ to add more detail, such as there are four pairs of photvoltaic arrays, three labs, there is a multipurpose module connected to a Russian node, etc." or even try to start listing the elements, but begin to violate the requirement that alt text is concise.

In an accompanying doc, written in LaTeX, we have more options beyond alt text:
* An entire subsection can be dedicated to this diagram, making use of LaTeX's strongly enforced heading structure. 
* One subheading could be dedicated to a general takeaway of this image and its use in the context of the slide deck (i.e. is this a lecture on the use of photovoltaic arrays or on truss architecture of space-borne vessels?). 
* Another subheading could employ a LaTeX `enumerate` or `itemize` environment to effectively communicate all the components in a structured way. 
* Another subheading could detail the main connections or even separate components by use, type, etc.

This type of explanation, while lengthy, is far more accessible than any built-in accessibility tool provided by any document platform. This is largely due to the strong typesetting and structuring enforced by LaTeX.