This wiki attempts to gather notes, ideas, and learnings from the Amethyst
editor development effort. It is a shared, centralized repository for
knowledge, and anyone interested in contributing to the development effort
is welcome to edit this document as they see fit.

* [[Active Projects]]
* [[Architectural Design]]

## Front End Technologies

One of the big questions in building the editor is which GUI technology should
we use? There are many options out there, but few have tight integration with
Rust at this point. As such, we need to experiment with a variety of options
in order to get practical experience determining which route will yield the
best results in the long term.

> TODO: List out different GUI technologies.

## Play-in-Editor Support

One of the defining features of a game editor is the ability to preview and
play your game in the editor. While it may be possible to build a solid editor
that doesn't offer this feature, it will greatly hamper developer excitement
for the editor and will limit Amethyst's adoption if we don't support it.

Embedding the engine into the editor is a somewhat difficult matter as most UI
toolkits don't currently support Vulkan out of the box meaning that some kind
of conversion has to happen in order display the Vulkan image outputted by the
engine. The naive way of doing this is by 

> TODO: Detail the different options for supporting PIE while still having
> the editor run in a separate process.