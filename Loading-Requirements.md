To add custom loading requirements to FancyMenu, register a [`LoadingRequirement`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/loadingrequirement/LoadingRequirement.java) subclass to the [`LoadingRequirementRegistry`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/loadingrequirement/LoadingRequirementRegistry.java) on mod init.

# Requirement Types

There are two types of loading requirements.

## Without Value

The first type takes no value and works without any configuration needed.

An example for an requirement without values is the [`IsMultiplayerRequirement`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/loadingrequirement/requirements/world/IsMultiplayerRequirement.java).

## With Value

The second type takes a value to work, which can make it more powerful, but also more complicated for users.

An example for a simple requirement with value is the [`IsRealTimeDayRequirement`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/loadingrequirement/requirements/realtime/IsRealTimeDayRequirement.java).

A more complex requirement with a value that splits into multiple values and also has a custom GUI to configure the values is the [`IsTextRequirement`](https://github.com/Keksuccino/FancyMenu/blob/v3-1.20.6/common/src/main/java/de/keksuccino/fancymenu/customization/loadingrequirement/requirements/IsTextRequirement.java).