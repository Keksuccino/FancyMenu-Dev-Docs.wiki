To add custom placeholders to FancyMenu, you just need to register a [`Placeholder`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/placeholder/Placeholder.java) subclass to the [`PlaceholderRegistry`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/placeholder/PlaceholderRegistry.java) on mod init.

# Placeholder Types

There are two types of placeholders.

## Without Values

The first type has no customizable values and is only the placeholder name:<br>
`{"placeholder":"placeholder_name"}`

An example for a placeholder without values is the [`ScreenWidthPlaceholder`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/placeholder/placeholders/gui/ScreenWidthPlaceholder.java).

## With Values

The second type has values the user needs to customize. This type looks like the first one, but with a `values` section:<br>
`{"placeholder":"placeholder_name","values":{"value_1":"---","value_2":"---"}}`

An example for a placeholder with values is the [`CalculatorPlaceholder`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/placeholder/placeholders/advanced/CalculatorPlaceholder.java).
