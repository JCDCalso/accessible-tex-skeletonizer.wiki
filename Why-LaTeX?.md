# LaTeX Enforces Structure:

Structured documents are inherently more accessible than unstructured ones. One of the best-known examples of this principle in practice is [Wikipedia](https://www.wikipedia.org/), which enforces a consistent layout and formatting style across its millions of articles. That uniformity isn’t just for aesthetics—it helps screen reader users navigate predictably and makes information easier to parse at a glance. The same is true for digital documents used in education: structure helps everyone.

LaTeX enforces structure by design. Unlike "what you see is what you get" (WYSIWYG) editors such as Microsoft Word or Google Docs, LaTeX is markup-based. Content is wrapped in clear, logical containers like `\section{}`, `\begin{itemize}`, and `\caption{}`, which aren’t just visual—they’re semantically meaningful.

It’s not easy to bypass this structure in LaTeX. For example:
- Lists require `\item` markers—there's no way to "fake" a bullet with a symbol and indentation.
- Headings must be declared using `\section`, `\subsection`, etc.—you can't just increase the font size and bold something and expect it to behave like a heading.
- Equations must be enclosed in math environments (`\[ \]`, `equation`, etc.), which makes them more easily parseable by assistive technologies that rely on MathML conversion or similar workflows.

This adherence to markup over manual styling helps prevent common accessibility pitfalls. By working *with* LaTeX’s structure rather than against it, authors are more likely to produce documents that are navigable, consistent, and screen reader–friendly right out of the gate.

---

# LaTeX is expandable, has more opportunities for a future package being added that helps with accessibility

With traditional word processors like Microsoft Word or Google Docs, accessibility features are controlled by the platform developers. While both companies have made important strides in improving digital accessibility, users are ultimately limited to the tools and features those platforms choose to support. There’s little recourse if an accessibility issue arises—beyond hoping that future updates address it.

LaTeX is different. Because it is free and open-source software (FOSS), anyone can create or contribute to packages that expand LaTeX’s capabilities—including accessibility-related ones. This open ecosystem creates room for future innovation. If an accessibility gap is discovered, a motivated user or community group could write a new package, improve an existing one, or propose best practices that others can adopt.

A relevant example is the [`accessibility` package](https://ctan.org/pkg/accessibility?lang=en). This package attempted to bring LaTeX documents closer to digital accessibility standards by:
- Enforcing additional document structure (e.g., semantic tagging)
- Supporting alt text on images
- Improving how mathematical content is represented and read by assistive technologies

Unfortunately, the `accessibility` package is currently unmaintained, and even its original authors have recommended against its use in production documents at this time. However, its existence proves that meaningful accessibility efforts *can* be undertaken within the LaTeX ecosystem. We believe that similar or even better tools may emerge in the future—especially as awareness and demand for accessible STEM content continue to grow.

We encourage the LaTeX community to build upon this foundation. There’s a clear need for accessibility-first packages, and LaTeX offers the flexibility to make them a reality. The infrastructure is already in place—it just needs contributors with the time, interest, and motivation to carry it forward.

# LaTeX Is Already Widely Used in Academia

One of the biggest strengths of LaTeX from an accessibility perspective is that it doesn’t require asking instructors or content creators to adopt a niche or specialized tool. LaTeX is already in use across countless scientific and technical fields for typesetting equations, structuring research papers, and formatting presentations. In fact, in many graduate programs and research environments, a baseline familiarity with LaTeX is expected.

This widespread academic adoption means LaTeX isn’t just an accessibility tool—it’s a *disciplinary norm*. Using LaTeX to generate accessible supporting documents allows us to:
- Integrate seamlessly into existing authoring workflows, rather than asking subject matter experts to relearn a new platform.
- Leverage an extensive ecosystem of templates, packages, and community support.
- Distribute materials that mirror the structure and formatting of published research, helping students prepare for real-world academic and industry environments.

It also means we’re not starting from scratch when working toward accessibility. Instead, we’re building accessibility into tools that are already trusted by the academic community. This makes adoption easier, support more feasible, and scalability more realistic over time.

While LaTeX doesn’t solve every accessibility challenge on its own, it positions us better to address them—because it combines structure, flexibility, and familiarity in one package.