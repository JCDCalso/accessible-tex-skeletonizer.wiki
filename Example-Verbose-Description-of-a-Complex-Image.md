# Introduction

This article demonstrates how one might use structure and LaTeX to verbosely describe a very difficult technical image. LaTeX syntax will be explicitly included, especially to demonstrate the use of sectioning to organize descriptive elements. Note that the sectioning is meant to be relative, i.e. there is not need for strict adherence to the example sectioning here. Depending on the context of your document the `\subsections{}` in this document might be `\sections{}`, the `\subsubsections{}` might be `\paragraphs{}`. Be consistent and follow [best practices for headings](https://www.w3.org/WAI/tutorials/page-structure/headings/)

Descriptions or names of modules/parts were obtained and synthesized from the Wikipedia pages on the [International Space Station](https://en.wikipedia.org/wiki/International_Space_Station) and [Integrated Truss Structure](https://en.wikipedia.org/wiki/Integrated_Truss_Structure#). Please note the author of this page does not have a background in aerospace, therefore excuse any erroneous or neglected information.

A [discussion](https://github.com/JCDCalso/accessible-tex-skeletonizer/wiki/Discussion-of-Example-Verbose-Description) page will highlight key components that make this an excellent example of accessible structured verbose descriptions. 

# Diagram of the ISS

![NASA diagram of the International Space Station with over forty labelled components, 3D rendering. Highly complex image used as an example for difficult alt text, verbose description below.](https://www.nasa.gov/wp-content/uploads/2023/05/iss-blowout-updated-view-2023-300.png "NASA diagram of the International Space Station with over forty labelled components, 3D rendering. Highly complex image used as an example for difficult alt text, verbose description below.") 

# Accessibility Description of Complex Image: Labelled Diagram of International Space Station

`\section{Verbose Description of ISS Diagram}`

## Image Overview

`\subsection{Image Overview}`

3D rendering of the International Space Station, from NASA.gov. Exploded view shows orientation and connection of modules along with named labels. Color coding of labels indicates membership of elements as belonging to NASA (blue), JAXA (purple), ROSCOCOSMOS (red), CSA (orange), or ESA (green). The smaller components consist mainly of laboratory and functional modules with their own connections to each other, but are organized around a central, linear bus architecture.

### Components of the Linear Bus Architecture

`\subsection{Linear Bus Architecture}`

The Integrated Truss Structure elements span the image from the lower-left to the upper-right, consisting of seven large elements, four of which having photovoltaic arrays, two having large radiators. Description from lower-left to the upper-right, all components color coded blue for NASA:

`\begin{itemize}`
- S6 Integrated Truss Segment (ITS) with four static photovoltaic arrays and one ISS Roll Out Solar Array labelled ``1B IROSA''
- Connects to the S3/S4 ITS via S5 ITS, which is a small scaffolding bridge-like structure. The S3/S4 are illustrated as combined with several components connected to them:
`\begin{itemize} % For a nested sublist`
	- Four Starbord Photovoltaic Arrays with ISS Power Augmentation (IPA)
	- 1A and 3A IROSA
	- ELC (ExPRESS Logistics Carrier) 2 and 4
	- ESP (External Stowage Platform) 3
	- A module labelled ``AMS'' on top of both S3/S4 ITS
`\end{itemize}`
- S3/S4 ITS connects to S1 ITS directly, which has an Enhanced Integrated Boom Assembly (EIBA) holding the Starboard HRS (Heat Rejector Subsystem) Radiator. This HRS looks like multiple blank, kinked panels as large as the solar arrays, but is oriented at a perpendicular angle to the axis of both the ISS and the arrays.
- The S1 ITS connects to the S0 ITS. There are several functional and research modules here, which will be discussed at length in a [different section](#research-berthing-and-docking-modules). The linear bus architecture continues towards the top right of the image from here, mirroring the previous ITS described.
- The P1 ITS is the adjacent mirror of the S1 ITS connecting to the other side of S0. It has the same boom assembly (unlabelled) and the Port side Heat Rejector Subsystem Radiator (labelled).
- P1 ITS connects to the P3/P4 ITS, again illustrated in a combined fashion. The P3/P4 ITS is a mirrored copy with some of the same components as its starboard counterpart, labelled with different numbers:
`\begin{itemize} % For a nested sublist`
	- Four Starbord Photovoltaic Arrays with ISS Power Augmentation (IPA)
	- 4A IROSA (note that there is only one IROSA)
	- ELC (ExPRESS Logistics Carrier) 1 and 3
	- No labelled External Stowage Platform, however the detail of the image might imply the presence of one. No AMS.
`\end{itemize}`
- As with the starboard counterpart, P3/P4 ITS connects to P6 ITS via the P5 scaffolding-like ITS. Like the S6 ITS, the P6 its has four static solar arrays but two ISS Roll Out Arrays (IROSA), 4B and 2B.
`\end{itemize}`

### Research, Berthing, and Docking Modules
`\subsection{Research, Berthing, and Docking Modules}`

Components of various non-truss modules are exploded in at perpendicular angles to the linear bus architecture. The majority of these components are NASA, JAXA, and ESA elements in the lower right corner of the image, and ROSCOCOSMOS elements in the upper left (on the other side of the linear bus architecture). Note these elements are all interconnected and illustrated as building off the S0 ITS discussed in the [linear bus architecture section](#components-of-the-linear-bus-architecture).

#### NASA, JAXA, CSA, ESA Elements (Lower Right Quadrant of Image)
`\subsubsection{NASA, JAXA, CSA ESA Elements (Lower Right Quadrant of Image)}`

Components connect to each other via nodes and labs, which may also have their own subcomponents. 

##### US Lab
`\paragraph{US Lab}` 

`\begin{itemize}`
- A large cylinder labelled the ``US Lab'' mates directly to the bottom of the S0 ITS. Note that the S0 ITS has braces that appear to hold the top of the US Lab. Lab modules have circular ports that mate and connect with adjacent lab modules.
- The S0 ITS also has a Mobile Servicing System (MSS) connected to both it and the US Lab. It is the only element color coded for CSA.
- The US Lab has a small exterior element labelled ``ESP 1.''
- The US Lab connects to Node 1 on its upper left side (from the point of view of the image), which will then connect to the [modules in the upper left](#roscocosmos-and-nasa-elements-upper-left-quadrant-of-image) of the image. These will be discussed in a different section.
- The US Lab connects to Node 2 on its lower right.
`\end{itemize}`

##### Node 1 and Node 3
`\paragraph{Node 1 and Node 3}` 

`\begin{itemize}`
- Node 1 is also a large cylindrical component, though only half the size of the US Lab.
- To its left, an airlock has External Stowage Platform (ESP) 2.
- To its right is Node 3, which has four components attached to it:
`\begin{itemize}`
	- On the bottom of Node 3 is a small, circular compnent labelled ``Cupola.''
	- On one side of Node 3 is the ``Bigelow Expandable Airlock Module (BEAM)''.
	- To the opposite side is the ``Permanent Multi-Purpose Module (PMM)''
	- To the terminal end of Node 3 is the ``NanoRacks Bishop Airlock.''
`\end{itemize}`
- On top of Node 1 is the Z1 Integrated Truss Structure (ITS).
- Node 1 connects back to the US Lab to the lower right and to the [ROSCOCOSMOS elements on the upper left](#roscocosmos-and-nasa-elements-upper-left-quadrant-of-image) of the image.
`\end{itemize}`

##### Node 2
`\paragraph{Node 2}` 

`\begin{itemize}`
- Node 2 connects to the opposite terminal end of the US Lab, opposite to Node 1. It has several subcomponents as well as connections to the JAXA and ESA elements.
- On top, PMA 3 (Pressurized Mating Adapter) connects to a small circular ring labelled ``IDA 3'' (International Docking Adapter).
- The terminal end of Node 2 has PMA 2 and IDA 2.
- On one side, the ``Columbus Orbital Facility'' is labelled as the only ESA element in this image. It is a cylindrical lab/berthing module, matching the other nodes and labs. It has a small external component, Bartolomeo, color-coded for NASA.
- To the other side of Node 2 are the three JAXA components:
`\begin{itemize}`
	- Node 2 directly connects to the Japanese Experimental Module (JEM) Pressurized Module (PM), a larger cylindrical structure matching the US Lab.
	- On top is the JEM Experimental Logistics Module Pressurized Section (ELM PS), an enclosed cylindrical structure. 
	- To the terminal end is a platform module with exposed components, labelled the JEM Exposed Facility (EF)
`\end{itemize}`
`\end{itemize}`

This concludes all elements in the lower right of the image.

#### ROSCOCOSMOS and NASA Elements (Upper Left Quadrant of Image)
`\subsubsection{ROSCOCOSMOS and NASA Elements (Upper Left Quadrant of Image)}`
`\begin{itemize}`
- The following components are labelled on the other side of the linear bus architecture, connected to [Node 1](#node-1-and-node-3) via Pressurized Mating Adapter (PMA) 1. 
- PMA 1 is illustrated as a larger black coupling with a boom arm, it tapers from the large cylindrical shape of Node 1 to the smaller tapered end of the Functional Cargo Block (FGB).
- The Functional Cargo Block (FGB) is a large cylindrical structure, but unlike the lab structures it has solar panel arrays and a smaller extrusion on one terminal end. FGB and PMA 1 are both NASA elements.
- Under the FGB is the Mini-Research Module (MRM) 1, a ROSCOCOSMOS element. It is a cylindrical structure, smaller than the other labs, with several bracing extrusions on the outside.
- The other terminal end of the FGB is connected to the main collection of ROSCOCOSMOS elements, via the Service Module (SM):
`\end{itemize}`

##### ROSCOCOSMOS Assembly
`\paragraph{ROSCOCOSMOS Assembly}`
`\begin{itemize}`
- There are four ROSCOCOSMOS elements forming a vertical stack. If the Linear Bus Architecture is the x-axis, the NASA, JAXA, and ESA elements are the y-axis, then the ROSCOCOSMOS elements stack onto the z-axis.
- The Service Module (SM) is a gray, tapered cylindrical structure with two solar arrays on either side of it. Its smaller terminal end mates to the Functional Cargo Block (the NASA element)
- On top of the SM is the MRM 2(Mini-Research Module), a smaller cylindrical structure with some exterior components.
- Below the SM is the Multipurpose Laboratory Module (MLM), which has a similar construction to the SM. It is a large structure with solar arrays and other exterior components that are unlabelled.
- Under the MLM is a small spherical structure with ports, labelled the Russian Node Module.
`\end{itemize}`

This concludes all elements in this image.