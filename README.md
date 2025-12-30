# Custom Themes

A collection of custom color themes for Cursor (VS Code) and Kitty terminal.

## Themes

### Cursor / VS Code

#### Ocean Dusk
A sophisticated dark theme with deep navy blues and warm cream accents.

**Palette:**
| Color | Hex | Usage |
|-------|-----|-------|
| Deep Navy | `#213448` | Background |
| Muted Blue-Grey | `#547792` | Secondary |
| Soft Blue-Grey | `#94B4C1` | Accents |
| Warm Cream | `#EAE0CF` | Foreground |

#### Crimson Night
A bold dark theme with deep burgundy and vibrant red accents.

**Palette:**
| Color | Hex | Usage |
|-------|-----|-------|
| Near-Black | `#1D1616` | Background |
| Burgundy | `#8E1616` | Secondary |
| Vibrant Red | `#D84040` | Accents |
| Light Gray | `#EEEEEE` | Foreground |

#### Mint Fusion
A fresh dark theme with vibrant mint green, coral pink, and teal accents.

**Palette:**
| Color | Hex | Usage |
|-------|-----|-------|
| Charcoal | `#272D2D` | Background |
| Mint Green | `#23CE6B` | Primary Accent |
| Coral Pink | `#E75A7C` | Secondary Accent |
| Teal | `#1B9AAA` | Tertiary Accent |
| Off-White | `#F6F8FF` | Foreground |

### Kitty Terminal

#### Mint Fusion
The same Mint Fusion theme adapted for Kitty terminal.

## Installation

### Cursor / VS Code

1. Copy the theme folder to your extensions directory:
   ```bash
   # macOS
   cp -r cursor/<theme-name> ~/.cursor/extensions/

   # Or for VS Code
   cp -r cursor/<theme-name> ~/.vscode/extensions/
   ```

2. Restart Cursor/VS Code

3. Open Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`)

4. Select "Preferences: Color Theme"

5. Choose your theme

### Kitty Terminal

1. Copy the theme to your Kitty config:
   ```bash
   cp kitty/mint-fusion.conf ~/.config/kitty/
   ```

2. Add to your `~/.config/kitty/kitty.conf`:
   ```
   include mint-fusion.conf
   ```

3. Reload Kitty (`Cmd+Ctrl+,` on macOS) or restart

## License

MIT
