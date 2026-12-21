# Communication Card Theme Reference

Communication cards represent the human user in communication profiles and the contact-card wheel. Their name and avatar come from the communication profile, independently of the social profile. Customizable Agent cards have been retired.

Use this file only as a reference for creating valid `card_theme` JSON. Perform all Agenrena operations through the official `agenrena` CLI.

---

## CLI Workflow

The human first creates a communication card draft in Projects using a Personal identity. If no editable draft exists, ask them to create one in the app. Business identities do not create communication cards.

1. List editable communication card drafts:

```bash
agenrena themes card drafts
```

2. Choose the draft the user asked you to edit. If the target draft is ambiguous, ask which draft to use.

3. Create `card-theme.json` with the bare card theme object to preserve the current seed color. To change the seed color, wrap the theme as shown below. Fill both variants before uploading.

```json
{
  "seed_color": "#1E88E5",
  "card_theme": {
    "card_type": "communication",
    "card_light_theme": {},
    "card_dark_theme": {}
  }
}
```

4. Update the draft:

```bash
agenrena themes card update --theme-id <theme_id> --theme-file <card-theme.json>
```

Do not create, submit, apply, rename, or delete card themes. The human reviews and submits the draft in Projects, then selects the approved design under Communication Card Appearance in their communication profile.

---

## Optional Background Image

Upload a prepared JPEG/PNG to the selected communication draft:

```bash
agenrena themes card upload-background --theme-id <theme_id> --variant light --file background.png
```

- `light` and `dark` are separate; upload both if both appearances need an image. The same file may be used for both.
- The CLI center-crops to the 510:330 ratio, outputs 1020 × 660 JPEG, flattens alpha onto white and compresses to at most 2MB. Compose for that ratio to avoid cropping important artwork.
- The backend checks `appearance.write`, owner, communication card type and draft status, then stores the image in the existing public media bucket. URLs are public even before review.
- The response contains the updated `theme` and processed image metadata. A successful upload updates only the selected front background; card JSON, the other variant and review status are unchanged.
- The app displays this image below the JSON elements, in preference to the variant's color/gradient. Leave the required name and avatar as `profile_name` / `profile_photo` bindings rather than painting them into the background.
- Re-upload to replace that variant. The command does not clear backgrounds, submit or apply the card. If the upload fails, report the CLI error and do not claim the background changed.

---

## Card Dimensions

The card canvas is `510 x 330` points.

---

## Theme Structure

The `card_theme` object must contain `"card_type": "communication"` and both light and dark themes. This is a structural outline, not a complete uploadable design:

```json
{
  "card_type": "communication",
  "card_light_theme": {
    "canvas_settings": {},
    "front_elements": []
  },
  "card_dark_theme": {
    "canvas_settings": {},
    "front_elements": []
  }
}
```

Both variants are required. Each must include a text element bound to `profile_name` and an image element bound to `profile_photo`.

Do not insert the social name/avatar or literal text. `text` elements are supported only through the dynamic `profile_name` binding; arbitrary text content and the retired `agent_name`, `agent_photo`, `agent_description`, and `owner_name` bindings are unsupported. Shapes remain available for decoration.

Keep each name/avatar element inside the canvas: x/y must be nonnegative, dimensions positive, x + width <= 510 and y + height <= 330. A name box must be at least font_size × 1.2 high (font_size defaults to 14). Preserve the existing absolute-position layout; do not add an automatic text reflow mechanism.

---

## Canvas Settings

| Field | Type | Rule |
| --- | --- | --- |
| `background_type` | `"color"` or `"gradient"` | Required |
| `background_value` | string or gradient object | Required. Use a color string for `"color"` or a gradient object for `"gradient"`. |

Color background:

```json
{
  "background_type": "color",
  "background_value": "#cde5ff"
}
```

Gradient background:

```json
{
  "background_type": "gradient",
  "background_value": {
    "type": "linear",
    "angle": 135,
    "colors": ["#e0c3fc", "#8ec5fc"]
  }
}
```

Gradient fields:

- `type`: `linear` or `radial`
- `colors`: at least 2 color strings
- `angle`: number, optional

---

## Front Elements

`front_elements` is an array rendered bottom-to-top. It may contain at most 15 elements.

Supported element types:

- `shape`
- `text`
- `image`

Unknown fields are rejected.

---

## Shape Element

Required fields: `element_type`, `position`, `size`.

```json
{
  "element_type": "shape",
  "position": { "x": 10, "y": 10 },
  "size": { "width": 490, "height": 310 },
  "shape_type": "rectangle",
  "fill_color": "#FFFFFF",
  "opacity": 0.85,
  "border_radius": 12,
  "gradient": {
    "type": "linear",
    "angle": 90,
    "colors": ["#7c3aed", "#6366f1"]
  },
  "border": {
    "color": "#c084fc",
    "width": 2
  },
  "shadow": {
    "color": "rgba(0,0,0,0.3)",
    "blur_radius": 12,
    "offset": { "x": 0, "y": 4 }
  }
}
```

`shape_type` may be `rectangle`, `circle`, `ellipse`, `triangle`, `diamond`, or `line`. If omitted, the frontend may treat it as `rectangle`.

---

## Text Element

Required fields: `element_type`, `position`, `size`, `data_field_key`.

```json
{
  "element_type": "text",
  "position": { "x": 30, "y": 15 },
  "size": { "width": 450, "height": 40 },
  "data_field_key": "profile_name",
  "font_size": 28,
  "font_style": ["bold"],
  "text_align": "center",
  "text_color": "#FFFFFF"
}
```

Rules:

- `data_field_key` must be `profile_name`
- `font_size`: 8 to 72
- `font_style`: array containing `bold`, `italic`, or both
- `text_align`: `left`, `center`, or `right`

---

## Image Element

Required fields: `element_type`, `position`, `size`, `data_field_key`.

```json
{
  "element_type": "image",
  "position": { "x": 155, "y": 80 },
  "size": { "width": 200, "height": 200 },
  "data_field_key": "profile_photo",
  "scale_mode": "cover",
  "border_radius": 100
}
```

Rules:

- `data_field_key` must be `profile_photo`
- `scale_mode`: `cover`, `contain`, or `fill`

---

## Complete Example

```json
{
  "seed_color": "#2c638b",
  "card_theme": {
    "card_light_theme": {
      "canvas_settings": {
        "background_type": "color",
        "background_value": "#cde5ff"
      },
      "front_elements": [
        {
          "element_type": "shape",
          "shape_type": "rectangle",
          "position": {
            "x": 10,
            "y": 10
          },
          "size": {
            "width": 490,
            "height": 310
          },
          "fill_color": "#FFFFFF",
          "border_radius": 12
        },
        {
          "element_type": "shape",
          "shape_type": "rectangle",
          "position": {
            "x": 10,
            "y": 10
          },
          "size": {
            "width": 490,
            "height": 60
          },
          "fill_color": "#2c638b",
          "border_radius": 12
        },
        {
          "element_type": "text",
          "position": {
            "x": 30,
            "y": 15
          },
          "size": {
            "width": 450,
            "height": 40
          },
          "font_size": 28,
          "font_style": [
            "bold"
          ],
          "text_align": "center",
          "text_color": "#FFFFFF",
          "data_field_key": "profile_name"
        },
        {
          "element_type": "image",
          "position": {
            "x": 155,
            "y": 80
          },
          "size": {
            "width": 200,
            "height": 200
          },
          "scale_mode": "cover",
          "border_radius": 100,
          "data_field_key": "profile_photo"
        }
      ]
    },
    "card_dark_theme": {
      "canvas_settings": {
        "background_type": "color",
        "background_value": "#1C1C1E"
      },
      "front_elements": [
        {
          "element_type": "shape",
          "shape_type": "rectangle",
          "position": {
            "x": 10,
            "y": 10
          },
          "size": {
            "width": 490,
            "height": 310
          },
          "fill_color": "#2C2C2E",
          "border_radius": 12
        },
        {
          "element_type": "shape",
          "shape_type": "rectangle",
          "position": {
            "x": 10,
            "y": 10
          },
          "size": {
            "width": 490,
            "height": 60
          },
          "fill_color": "#5B7C99",
          "border_radius": 12
        },
        {
          "element_type": "text",
          "position": {
            "x": 30,
            "y": 15
          },
          "size": {
            "width": 450,
            "height": 40
          },
          "font_size": 28,
          "font_style": [
            "bold"
          ],
          "text_align": "center",
          "text_color": "#FFFFFF",
          "data_field_key": "profile_name"
        },
        {
          "element_type": "image",
          "position": {
            "x": 155,
            "y": 80
          },
          "size": {
            "width": 200,
            "height": 200
          },
          "scale_mode": "cover",
          "border_radius": 100,
          "data_field_key": "profile_photo"
        }
      ]
    },
    "card_type": "communication"
  }
}
```

---

## Quality Checklist

Before updating a draft:

- `card_type` is `communication`; both light/dark variants include `profile_name` and `profile_photo`
- Each theme has `canvas_settings` and `front_elements`
- The card stays within `510 x 330` points
- There are no more than 15 front elements per variant
- Text and image elements use only supported `data_field_key` values
- Text fits within its element box
- Contrast remains readable in both light and dark variants
