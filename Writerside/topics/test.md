# Components
This section documents the shared user interface components defined in <shortcut>Common.ui</shortcut>. These components provide a consistent look and feel across the application, utilizing a standardized set of textures and behaviors.

## Component Categories
- Buttons: Interactive elements for user actions (<shortcut>Button</shortcut>, <shortcut>TextButton</shortcut>, and <shortcut>variants</shortcut>).
- Containers: Layout structures (<shortcut>Container</shortcut>, <shortcut>Panel</shortcut>, <shortcut>DecoratedContainer</shortcut>).
- Inputs: Text and number entry fields (<shortcut>TextField</shortcut>, <shortcut>NumberField</shortcut>).
- Selection Controls: Options and toggles (<shortcut>CheckBox</shortcut>, <shortcut>DropdownBox</shortcut>, <shortcut>Slider</shortcut>).
- Typography: Text styles and labels (<shortcut>Title</shortcut>, <shortcut>Subtitle</shortcut>, <shortcut>Label</shortcut>).
- Navigation & Headers: Tabs and header elements.

## Short Example

<code-block>
    $Common = "../Common.ui";
    
    // Example usage
    $Common.@MyContainer = $Common.@Container {
        $Common.@CloseButton = true;
        // ...
    };
</code-block>