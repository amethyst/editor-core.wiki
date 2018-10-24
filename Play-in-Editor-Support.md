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