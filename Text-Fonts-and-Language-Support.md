# Text Fonts & Language Support

## Overview

The 3D text rendering system loads all character data from CSV at runtime. To change fonts or add language support, replace two files:

1. **Texture atlas**: `textures/3DUI/text_atlas_main.dds`
2. **Character metrics**: `Data/SKSE/Plugins/3DUI/text_atlas_main_mapping.csv`

## CSV Format

```
Character,Unicode,Index,Row,Col,X,Y,Width,WidthRatio
A,U+0041,33,2,1,128,256,54,0.4219
```

| Column | Description |
|--------|-------------|
| Character | The character itself |
| Unicode | Unicode codepoint (U+XXXX) |
| Index | Sequential index in atlas |
| Row | Row in atlas grid (0-based) |
| Col | Column in atlas grid (0-based) |
| X, Y | Pixel position (informational) |
| Width | Character width in pixels (including outline) |
| WidthRatio | Width / CellSize, used for proportional spacing |

## Generating a New Atlas

Use the Python generator script in `assets/fonts/generator/`:

```bash
cd assets/fonts/generator

# 1. Edit characters.txt with desired characters (or run extract_characters.py)

# 2. Edit generate_atlas.py config:
FONT_PATH = "path/to/your/font.ttf"
FONT_SIZE = 115
OUTLINE_WIDTH = 5

# 3. Generate atlas
python generate_atlas.py
```

### Output Files

- `text_atlas_main.png` - Source texture
- `text_atlas_main.dds` - Compressed texture (BC3_UNORM)
- `text_atlas_main_mapping.csv` - Character metrics

### Deployment

1. Copy `.dds` to `textures/3DUI/`
2. Copy `.csv` to `Data/SKSE/Plugins/3DUI/`

## Adding Characters

1. Add characters to `characters.txt` (one continuous string, UTF-8)
2. Regenerate atlas with `python generate_atlas.py`
3. Deploy new files

## See Also

- [[Home]] - Back to main documentation
