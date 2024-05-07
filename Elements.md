To add custom elements to FancyMenu, register an [`ElementBuilder`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/element/ElementBuilder.java) subclass to the [`ElementRegistry`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/element/ElementRegistry.java) on mod init.

[`ElementBuilder`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/element/ElementBuilder.java)s also need an [`AbstractElement`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/element/AbstractElement.java) subclass to work. This is the actual element instance that handles rendering.

To be able to customize the custom element type in the layout editor, you will also need to make a subclass of [`AbstractEditorElement`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/element/editor/AbstractEditorElement.java).

## Examples

An example for a simple element is the [`ImageElement`](https://github.com/Keksuccino/FancyMenu/tree/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/element/elements/image).

A more complex element is the [`TickerElement`](https://github.com/Keksuccino/FancyMenu/tree/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/element/elements/ticker).