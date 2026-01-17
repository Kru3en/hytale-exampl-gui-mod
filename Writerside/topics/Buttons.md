# Buttons
Buttons are the primary interactive elements. The <shortcut>Common.ui</shortcut> file defines a base hierarchy starting from styles and extending to concrete <shortcut>Button</shortcut> (icon only) and <shortcut>TextButton</shortcut> (text + background) components.

## Base Components

### TextButton
<shortcut>@TextButton</shortcut> A standard button with a text label and background.

#### Parameters:
- Text: The string to display on the button.
- Anchor: (Optional) Overrides for the button's layout anchor.
- Sounds: (Optional) Additional sound definitions.

#### Default Style:
- Height: <shortcut>@DefaultButtonHeight</shortcut> (44px)
- Padding: <shortcut>@DefaultButtonPadding</shortcut> (24px)
- Background: <shortcut>Common/Buttons/Primary.png</shortcut> (Patch)

### Button (Icon/Square)
<shortcut>@Button</shortcut> A square button typically used for icons or uniform dimensions.

#### Default Style: {id="default-style_1"}
- Dimensions: Square, <shortcut>@DefaultButtonHeight</shortcut> x <shortcut>@DefaultButtonHeight</shortcut>.

## Variants
The library provides variants for different contexts.

### Destructive / Cancel
Used for negative actions (Close, Delete, Cancel).

| Component                              | Description                                                             |
|----------------------------------------|-------------------------------------------------------------------------|
| <shortcut>@CancelTextButton</shortcut> | Text button with red "Destructive" styling.                             |
| <shortcut>@CancelButton</shortcut>     | Square button with red "Destructive" styling.                           |
| <shortcut>@CloseButton</shortcut>      | A specialized 32x32 button fixed to the top-right corner of containers. |

### Secondary
Used for alternative actions that shouldn't compete with the primary call-to-action.

| Component                                      | Description                                 |
|------------------------------------------------|---------------------------------------------|
| <shortcut>@SecondaryTextButton</shortcut>      | Standard height, secondary styling.         |
| <shortcut>@SecondaryButton</shortcut>          | Square, secondary styling.                  |
| <shortcut>@SmallSecondaryTextButton</shortcut> | Smaller height (32px), smaller font (14px). |

### Tertiary
Used for low-priority actions.

| Component                                     | Description                        |
|-----------------------------------------------|------------------------------------|
| <shortcut>@TertiaryTextButton</shortcut>      | Standard height, tertiary styling. |
| <shortcut>@TertiaryButton</shortcut>          | Square, tertiary styling.          |
| <shortcut>@SmallTertiaryTextButton</shortcut> | Smaller height (32px).             |

### Action Buttons
<shortcut>@ActionButtonContainer</shortcut> A helper group pre-configured for bottom-right placement of action buttons in a dialog.

#### Layout:
- Anchor: Right: 50, Bottom: 50, Height: 27.
- LayoutMode: Right (Stacks children horizontally from right to left).

## Example
![buttonExample.png](buttonExample.png)

The above example is produced by the following code:
<code-block>
    $C = "../Common.ui";
    
    $C.@DecoratedContainer {
    Anchor: (Width: 500, Height: 500);
    
        #Title {
            Label #WindowTitle {
              Text: "Test Page";
              Style: (
                ...$C.@TitleStyle,
                HorizontalAlignment: Center,
              );
              Padding: (Horizontal: 19);
            }
        }
    
        #Content {
            $C.@TextButton {
                Anchor: (Bottom: 10, Height: 50);
                Text: "TextButton";
            }
    
            $C.@CancelTextButton {
                Anchor: (Bottom: 10, Height: 50);
                Text: "CancelTextButton";
            }
    
            $C.@SecondaryTextButton {
                Anchor: (Bottom: 10, Height: 50);
                Text: "SecondaryTextButton";
            }
    
            $C.@TertiaryTextButton {
                Anchor: (Bottom: 10, Height: 50);
                Text: "TertiaryTextButton";
            }
        }
    }
</code-block>
