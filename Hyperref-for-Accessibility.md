# Intro

`hyperref` is a LaTeX package allowing cross-referencing in documents, creating hyperlinks not only to external URLs but also to sections and subsections within the document. The ability to incorporate self-referential linking is a notable accessibility benefit of LaTeX, and the DCP encourages accessibility engineers to use `hyperref` in Accompanying Documents.

# Use Cases

Below we outline ways wherein we've used `hypperref` to create accessible documents. 

## Multi-Slide Procedural Concepts

Many computer-science courses will often break down algorithms across multiple slides, allowing instructors to "animate" a concept across several slides. The DCP encourages this when slides must be used, as the only alternative would be attempting to make use of presentation animations that **do not** port well to PDF. 

This approach has the consequence of making slide decks larger, often with several redundant slides with only minor changes. A small portion of these slides may contain critical steps or "checkpoints."

We have found `hypperref` to be useful in linking 

# Best Practices

* Follow guidelines for [descriptive hyperlinks](https://www.section508.gov/blog/accessibility-bytes/descriptive-links-and-hypertext/)
