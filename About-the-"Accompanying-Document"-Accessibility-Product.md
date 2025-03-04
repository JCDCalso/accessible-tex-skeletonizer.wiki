# Motivation

Academic course content is predominantly shared through slide decks, often in the form of PDFs generated from presentation software such as Microsoft PowerPoint, Google Slides, or Apple Keynote. Each of these platforms offers built-in accessibility tools designed to help users create more inclusive and accessible presentations. (For more information, see [PowerPoint Accessibility](https://support.microsoft.com/en-us/office/make-your-powerpoint-presentations-accessible-to-people-with-disabilities-6f7772b2-2f33-4bd2-8ca7-dae3b2b3ef25), [Google Slides Accessibility](https://support.google.com/docs/answer/6199477?hl=en), [Keynote Accessibility](https://support.apple.com/en-us/102031)). These tools include a way to employ [universal digital practices](https://dcp.ucla.edu/faculty-quick-guide-universal-digital-practices) such as writing [descriptive alt text](https://www.section508.gov/create/alternative-text/) or checking reading order ([reading order for PDF and PowerPoint](https://dcp.ucla.edu/checking-reading-order), [(reading order in Google Slides)](https://support.google.com/docs/answer/1634140#slide_order), Keynote does not provide an explicit reading order tool but allows users to [arrange objects on their slides](https://support.apple.com/guide/keynote/layer-group-and-lock-objects-tan003ee8980/mac)).

## Hitting the Limit with Technical and Complex STEM Content

These tools should absolutely be used when creating course content. It is much more efficient to create content with accessibility in mind from the beginning. But even with these tools, it can be difficult or intractable to create accessible STEM or technical content. No amount of alt text can make the following diagram of the International Space Station accessible:

![Diagram of the International Space Station with over forty labelled components, obtained from its main Wikipedia page.](https://upload.wikimedia.org/wikipedia/commons/6/6f/ISS_configuration_2011-05_en.svg)
In STEM courses, complex images, formulas, and diagrams are often presented to students as static images or screenshots. While providing alt text is essential where possible, it is not always sufficient to ensure full accessibility. Instead, we must reconsider how we create and communicate these concepts, prioritizing accessibility from the outset and designing content in a way that is inherently inclusive.

# The "Accompanying Document" Style Provides a Bridge to More Accessible Content

## Background

Initially, efforts were made to remediate content using the built-in tools on the various presentation and document platforms, but the content of the classes hit the same limitations made earlier. The "Accompanying Doc" style grew out of the desire to transition content to LaTeX [(Why LaTeX?)](https://github.com/JCDCalso/accessible-tex-skeletonizer/wiki/Why-LaTeX%3F). Ideally, all content, including drawings and especially mathematical symbols, should be created in LaTeX, but it can be time-consuming to recreate presentation files (with all visual content). The "Accompanying Doc" style can serve as a flexible and modular platform to bridge course content between their original presentation files to truly accessible digital content. 

## Structure of the "Accompanying Document"

The accessibility document is meant to accompany the slide deck that would have been distributed. It is simply a LaTeX article wherein a screenshot of each slide is accompanied by a breakdown of its contents. 

### The Screenshot/Slide Image
The screenshot is meant to serve as an orientation tool, which can be useful for sighted or low-vision users who may want to switch between the original slide deck file and the accompanying file. Each screenshot should be appropriately captioned and have alt text that also provides the same context for screen reader users to orient themselves to the correct slide.

### The Explanation or "Breakdown" Portion
The explanation portion under each slide allows for highly structured and detailed descriptions of technical concepts on the slide. This is where the true power of creating accessibility documents in LaTeX. These explanations go beyond the capabilities of basic alt text or even captioning. The strongly enforced structure of LaTeX, with proper headings, lists, mathematical typesetting, and granular control over formatting can and should be used in its entirety to communicate dense, technical topics.

#### Example Explanation Portion using the ISS Diagram
If we had a slide deck containing the diagram introduced earlier, we'd be severely limited using alt text to try to faithfully communicate the complete information provided by the image.

| ![Diagram of the International Space Station with over forty labelled components, obtained from its main Wikipedia page.](https://upload.wikimedia.org/wikipedia/commons/6/6f/ISS_configuration_2011-05_en.svg "Diagram of the International Space Station with over forty labelled components, obtained from its main Wikipedia page.") |
|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|


Our alt text might say something like "Diagram of the International Space Station with over forty labelled components, obtained from its main Wikipedia page." We could _try_ to add more detail, such as there are four pairs of photvoltaic arrays, three labs, the Nauka multipurpose module highlighted as pending a Russian launch, etc." or even try to start listing the elements, but begin to violate the requirement that alt text is concise.

In an accompanying doc, the image could be used as a 
