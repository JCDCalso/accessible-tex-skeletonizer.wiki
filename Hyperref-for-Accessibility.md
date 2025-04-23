# Intro

`hyperref` is a LaTeX package allowing cross-referencing in documents, creating hyperlinks not only to external URLs but also to sections and subsections within the document. The ability to incorporate self-referential linking is a notable accessibility benefit of LaTeX, and the DCP encourages accessibility engineers to use `hyperref` in Accompanying Documents.

* [CTAN package documentation](https://ctan.org/pkg/hyperref)
* [Overleaf article on hyperlinks](https://www.overleaf.com/learn/latex/Hyperlinks) (includes other methods not discussed in this article).

# Use Cases

Below we outline ways wherein we've used `hypperref` to create accessible documents. 

## Multi-Slide Procedural Concepts

Many computer-science courses will often break down algorithms across multiple slides, allowing instructors to "animate" a concept across several slides. The DCP encourages this when slides must be used, as the only alternative would be attempting to make use of presentation animations that **do not** port well to PDF. 

This approach has the consequence of making slide decks larger, often with several redundant slides with only minor changes. A small portion of these slides may contain critical steps or "checkpoints."

We have found `hypperref` to be useful in referencing critical slides when discussing small changes, allowing users to stay oriented to long algorithms. This is especially useful in slide decks where a process may be broken up by slides containing supplementary information, i.e. multiple slides describing Markov models may be interrupted by "Sidebar: Fundamentals of Bayesian Statistics" before returning back to the main model.

We recommend creating links to slides that establish core illustrations, so that verbose descriptions can help the user maintain context.

### Example Setup for Explaining the K-Means Algorithm
* Slide 1 establishes random unorganized data points in a field.
* Slide 2 describes random initialization of centroids, the accessibility document describes the centroids by relative location and how well it seems to capture the clusters of the data (by visual inspection).
* Multiple slides work through the [K-means algorithm](https://en.wikipedia.org/wiki/K-means_clustering).
* Slide 7 assigns new centroids. To facilitate comparison, a hyperlink refers to Slide 2, allowing the user to refer back to the original initializations.
* Because K-means is iterative, there are likely multiple examples of assigning new centroids that can be linked to each other, creating an interactive topology within the Accessibility Document. 

## Linking to an Appendix of Long/Textual Descriptions

Accessibility engineers collaborating with instructional staff may elect to develop prose-form content to supplement Accompanying Documents. Although the DCP’s [best practices for Accompanying Documents](https://github.com/JCDCalso/accessible-tex-skeletonizer/wiki/Accompanying-Doc-Best-Practices#long-descriptions-are-not-supplemental) caution against introducing additional information not present in the original instructional material, there is still value in producing text-based representations of existing content. These documents may be distributed as standalone instructional aids or appended to Accompanying Documents. When linked to specific slides, they provide readers with on-demand textual alternatives that preserve the instructional intent of the visual content while avoiding the accessibility limitations often associated with complex imagery. 

# Best Practices

* Follow guidelines for [descriptive hyperlinks](https://www.section508.gov/blog/accessibility-bytes/descriptive-links-and-hypertext/)
* Consider working in "two-way linking:" 
   - If Slide 39 references Slide 14, consider working in a natural link on Slide 14 allowing readers to avoid manually scrolling back to Slide 39. 
   - Do so in a way that is still relevant to Slide 14.
   - In our [earlier example of the k-means algorithm](https://github.com/JCDCalso/accessible-tex-skeletonizer/wiki/Hyperref-for-Accessibility#example-setup-for-explaining-the-k-means-algorithm), a natural "forward link" in Slide 2 to Slide 7 may say "This current initialization of centroids will be **updated** after the following assignment steps."
