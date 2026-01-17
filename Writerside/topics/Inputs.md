# Inputs
Components for user data entry.

## Text Entry

### Text Input
<shortcut>@TextInput</shortcut> A standard single-line text input field.

#### Default Style:
- Height: 38px
- Padding: Horizontal 10px 
- Background: Common/InputBox.png (Patch, Border 16)
- Placeholder Color: #6e7da1

### NumberField

<shortcut>@NumberField</shortcut> A specialized input field for numeric values. Visual styling matches @TextField.

#### Default Style: {id="default-style_1"}
- Height: 38px 
- Background: Common/InputBox.png

## Search

### HeaderSearch
<shortcut>@HeaderSearch</shortcut> A pre-composed search bar group designed for headers.

#### Parameters:
- <shortcut>@MarginRight</shortcut>: Distance from the right edge. Default is 10.

#### Features:
- Includes a CompactTextField named <shortcut>#SearchInput</shortcut>. 
- Expands from 34px to 200px. 
- Includes a search icon and a clear button (@ClearButtonStyle).

## Example
![inputExample.png](inputExample.png)

The above example shows the components in use. The search field in the header is a @HeaderSearch. This example is produced by the following code:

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
    
            $C.@HeaderSearch {}
        }
    
        #Content {
            $C.@TextField {
                PlaceholderText: "TextField";
            }
    
            Group {
                Anchor: (Height: 100, Top: 5);
    
                Label {
                    Anchor: (Width: 100, Bottom: 10);
                    Text: "NumberField";
                }
    
                $C.@NumberField {}
            }
    
        }
    }
</code-block>

