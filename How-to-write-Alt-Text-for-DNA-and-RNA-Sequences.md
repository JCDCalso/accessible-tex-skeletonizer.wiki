# Intro

RNA and DNA sequences, communicated in the form of long text strings of alternating G, C, T, and A's, are prevalent across bioinformatics, computational biology and medicine, and genomics fields. 

The text itself isn't inherently inaccessible, but there are some interesting quirks that the accessibility-minded should be aware of.

# Good Design Choices

These sequences can be difficult to read for sighted audiences, especially in the presence of a processing order (i.e. dyslexia), so it is important to follow [universal digital practices](https://dcp.ucla.edu/faculty-quick-guide-universal-digital-practices#dyslexic-friendly-fonts), especially with respect to [font selection and sizing](https://www.section508.gov/develop/fonts-typography/).

* Choose a font that is dyslexic friendly and better recognized by OCR technology. Good choices are: Arial, Times New Roman, Verdana, Tahoma, Century Gothic, Trebuchet, Calibri, Open Sans.
* Choose a good font size, the standard 12pt is just fine for most applications.
* Ensure [good color contrast](https://dcp.ucla.edu/checking-color-contrast).
* Avoid italicizing and underlining reads, which can often make strings difficult to parse.

The DCP continues to investigate specific design considerations for DNA and RNA sequences; check back often as we continue to publish best practices regarding specific font choices and typesetting for these specific applications.

# Screen Reader Considerations

Screen readers are excellent tools that allow visual elements to be read out loud via "text-to-speech" systems or, in the case of images, through descriptive and context-aware alt text. [Appropriate and useful alt text](https://www.ucop.edu/electronic-accessibility/web-developers/use-alt-attributes-appropriately-on-all-images.html) should be provided for all images.

Screen readers have been found to misinterpret and misread DNA and RNA sequences, attempting to treat them as whole words versus strings of individual characters. Because of this, screen reader users may hear garbled or nonsense words (Accessibility note: examples of two reads in upcoming list):

* Read 1: ATGCAT read by screen reader as "At-Cat"
* Read 2: GTAGCC read by screen reader as "Git-Agh-Kuh"

A common practice is to use dashes '-' to represent deletions or gaps in reads, especially when discussing algorithms. These can be skipped entirely by a screen reader, and users may miss critical information:

* Read 1 (repeated): ATGCAT read by screen reader as "At-Cat"
* Read 1 with gap: AT-CAT is still read by screen reader as "At-Cat"

Fortunately, there are a few simple considerations that can make DNA and RNA sequence strings more accessible.

## Flag Reads Explicitly

If reads are meant to be read as part of a body of text (for example: inline for a textbook or article), it can be helpful to explicitly communicate the presence of read. This can be as simple as enumerating them or itemizing them in a list, as it was done earlier on this page. Screen readers allow users to "enter into" a word and visit each character individually. This flag is an implicit signal to screen reader users.

## Treating DNA and RNA Sequences as Images

In academic content, reads are often used as part of a larger image, such as the visualization or flowchart of an alignment algorithm. In these cases, it is best to treat these reads as images **and add alt text** to those images. To go from text boxes to images:

1. Select proper font, sizing, and spacing in line with above recommendations for readability.
2. Save the text box **as an SVG file**, which will allow maximum clarity for those using magnifier tools.
3. Replace the text box with the SVG file, ensuring the text sizing and spacing is unchanged.
4. Add alt text to the SVG image.

### Alt Text for DNA and RNA Sequences

Good alt text will force the screen reader to sound out each character of the sequence. This can be accomplished by placing hyphens between each character and adding quotes around each character.

Read 1: ATGCAT becomes "A"-"T"-"G"-"C"-"A"-"T".

Using quotes addresses the issue where screenreaders interpret a lone "A" as the indefinite article (i.e. "a dog, a cat, a sequence") and may read out "ah" instead of the letter. 

In the case of gaps and deletions, it is necessary to explicitly write out "dash," "gap," or whatever other term is used in the context of the content the image is being used in. Consistency maximizes accessibility.

Example: Read 1 with gap AT-CAT becomes "A"-"T"-dash-"C"-"A"-"T".

### Discussion
This method of converting reads into images with formatted alt text is most useful when the specific sequence is essential to the material—such as in a worked example of an algorithm where every base or gap carries meaning. In these cases, clear and accurate alt text enhances comprehension and ensures all users can follow the logic and outcomes of the example, regardless of how they access the content.

However, this approach should be applied with intention and only in the right contexts. For instance, when sequences are used purely illustratively—such as to show a pool of random reads in a visualization—the specific composition of each sequence is often irrelevant. If a sighted user wouldn't be expected to inspect the details of each string, a screen reader user shouldn't have to either. In these cases, a grouped image with more general alt text (e.g., “Representative pool of sequences used for alignment example”) is more appropriate and less overwhelming.

It’s also important to consider sequence length. While reading a six-base-pair sequence like “ATGCAT” aloud may be helpful, forcing a screen reader to articulate all 50 characters of a longer sequence every time a slide loads can quickly become tedious and obstructive. Keep it short and purposeful.

Finally, converting text to images inherently makes that content uneditable. For dynamic materials—like slides, collaborative documents, or draft manuscripts—this can be a real limitation. When flexibility is key, you may want to prioritize screen reader-friendly text formatting over image conversion, especially if the accessibility gains are marginal in that context.

In short: apply this method when the clarity of a specific sequence is pedagogically meaningful, keep it brief, and avoid overengineering visuals when the details aren’t essential to the learning experience.

#### Helper code

[Here's an easy code snippet](https://github.com/JCDCalso/quick-seq-alt-text) you can run from the command line if you find yourself writing a lot of this kind of alt text. 
