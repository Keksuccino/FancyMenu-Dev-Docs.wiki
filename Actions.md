To add custom actions to FancyMenu, just add an [`Action`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/action/Action.java) subclass to the [`ActionRegistry`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/action/ActionRegistry.java) on mod init!

## Action Types

There are two types of actions.

## Without Value

The first type takes no value and _just works_ without configuring anything.

An example for an action without value is the [`QuitGameAction`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/action/actions/other/QuitGameAction.java).

## With Value

The second type takes a value to work. This type can be more powerful, but can also be more complicated for users.

An example of a simple action with value is the [`CopyToClipboardAction`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/action/actions/other/CopyToClipboardAction.java).

An example of a more complex action with a value that actually holds multiple values and has a custom GUI to configure these values is the [`EditMinecraftOptionAction`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/action/actions/other/EditMinecraftOptionAction.java).