---
name: menu-images
description: "Generate professional AI food photography for Square POS catalog items. Use when creating menu images, uploading product photos, or setting up POS grid layouts for Square merchants."
roles: [frontend, cash-ios, cash-android, cash-design]
allowed-tools:
  - Bash
  - Read
  - Write
  - WebFetch
  - WebSearch
metadata:
  author: shaq
  version: "1.0.0"
  status: "stable"
---

# Square Menu Image Generator

Generate professional, consistent food photography for Square POS catalog items using AI image generation, then upload directly to the merchant's catalog.

## Master Prompt

This is the single source of truth for all menu image generation. Every image uses this template with only `{ITEM}` swapped:

```
Professional food photography of {ITEM}, 1:1 square ratio, hero shot from a 35-degree angle. Dark rustic wood surface, moody dark background with warm ambient candlelight and soft bokeh. Dramatic side lighting, shallow depth of field at f/2.8. Rich warm tones, visible texture and steam where appropriate. Editorial restaurant menu quality. No text, no watermarks, no people, no branding.
```

### Why this prompt works
- **Dark rustic wood + candlelight** = moody restaurant atmosphere, hides messy backgrounds
- **35-degree hero shot** = the most appetising angle for plated food
- **f/2.8 shallow DOF** = blurred background keeps focus on the dish
- **"No text, no watermarks, no people, no branding"** = clean output ready for POS

### Customising the style

The master prompt above is the **default dark moody** style. If a merchant wants a different vibe, swap the environment line:

| Style | Replace environment with |
|-------|------------------------|
| **Dark Moody** (default) | `Dark rustic wood surface, moody dark background with warm ambient candlelight and soft bokeh.` |
| **Bright Cafe** | `Clean white marble surface, bright natural morning light from a window, airy and fresh.` |
| **Rustic Pub** | `Worn timber bar top, dark brick background, warm Edison bulb lighting and soft bokeh.` |
| **Modern Fine Dining** | `Matte black slate surface, minimalist dark background, precise directional spotlight.` |
| **Street Food** | `Worn metal tray on a street cart, neon signage glow in background, night market atmosphere.` |

## Workflow

### Option A: OpenAI DALL-E 3 (API)

Requires an OpenAI API key.

```bash
# Generate a single image
curl -s https://api.openai.com/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "dall-e-3",
    "prompt": "Professional food photography of {ITEM}, 1:1 square ratio, hero shot from a 35-degree angle. Dark rustic wood surface, moody dark background with warm ambient candlelight and soft bokeh. Dramatic side lighting, shallow depth of field at f/2.8. Rich warm tones, visible texture and steam where appropriate. Editorial restaurant menu quality. No text, no watermarks, no people, no branding.",
    "n": 1,
    "size": "1024x1024",
    "quality": "standard"
  }' | python3 -c "import json,sys; print(json.load(sys.stdin)['data'][0]['url'])"
```

**Batch generation** (5 at a time):

```bash
generate_image() {
    local item="$1"
    local filename="$2"
    local prompt="Professional food photography of ${item}, 1:1 square ratio, hero shot from a 35-degree angle. Dark rustic wood surface, moody dark background with warm ambient candlelight and soft bokeh. Dramatic side lighting, shallow depth of field at f/2.8. Rich warm tones, visible texture and steam where appropriate. Editorial restaurant menu quality. No text, no watermarks, no people, no branding."

    URL=$(curl -s https://api.openai.com/v1/images/generations \
      -H "Content-Type: application/json" \
      -H "Authorization: Bearer $OPENAI_API_KEY" \
      -d "{\"model\":\"dall-e-3\",\"prompt\":\"${prompt}\",\"n\":1,\"size\":\"1024x1024\",\"quality\":\"standard\"}" \
      | python3 -c "import json,sys; print(json.load(sys.stdin)['data'][0]['url'])")

    curl -sL -o "${filename}" "$URL"
    echo "Generated: ${filename}"
}

# Run 5 in parallel
generate_image "Classic Banh Mi sandwich with pickled vegetables and coriander" "classic_banh_mi.png" &
generate_image "Crispy pork belly with golden crackling" "pork_belly.png" &
generate_image "Grilled lemongrass chicken with char marks" "lemongrass_chicken.png" &
generate_image "Crispy fried Vietnamese spring rolls with dipping sauce" "spring_rolls.png" &
generate_image "Vietnamese iced coffee with condensed milk layers" "viet_coffee.png" &
wait
```

### Option B: Google Gemini (Web UI)

If no API key is available, generate the prompt for each item and instruct the user to paste into Gemini (aistudio.google.com or gemini.google.com):

1. Build the full prompt for each item using the master template
2. Present all prompts in a numbered list
3. User generates in Gemini, saves to a folder
4. This skill uploads the results to Square

### Upload to Square Catalog

Once images are generated (locally at `{IMAGE_DIR}`), upload to Square:

```bash
TOKEN="<square_access_token>"
ITEM_ID="<catalog_item_id>"
IMAGE_PATH="<path_to_image>"
ITEM_NAME="<item_name>"

curl -s -X POST 'https://connect.squareup.com/v2/catalog/images' \
  -H "Authorization: Bearer $TOKEN" \
  -H "Square-Version: 2024-01-18" \
  -H "Accept: application/json" \
  -F "request={\"idempotency_key\":\"img-${ITEM_NAME}-v1\",\"object_id\":\"${ITEM_ID}\",\"image\":{\"type\":\"IMAGE\",\"id\":\"#img-${ITEM_NAME}\",\"image_data\":{\"name\":\"${ITEM_NAME}\",\"caption\":\"${ITEM_NAME}\"}}};type=application/json" \
  -F "image_file=@${IMAGE_PATH};type=image/png"
```

**Batch upload** (all images in a folder):

```bash
# Assumes files are named to match catalog items: classic_banh_mi.png, etc.
for img in ${IMAGE_DIR}/*.png; do
    ITEM_NAME=$(basename "$img" .png)
    # Look up the catalog item ID by name (query first)
    curl -s -X POST "https://connect.squareup.com/v2/catalog/images" \
      -H "Authorization: Bearer $TOKEN" \
      -H "Square-Version: 2024-01-18" \
      -H "Accept: application/json" \
      -F "request={\"idempotency_key\":\"img-${ITEM_NAME}-$(date +%s)\",\"object_id\":\"${ITEM_ID}\",\"image\":{\"type\":\"IMAGE\",\"id\":\"#img-${ITEM_NAME}\",\"image_data\":{\"name\":\"${ITEM_NAME}\"}}};type=application/json" \
      -F "image_file=@${img};type=image/png" &
done
wait
```

## Full End-to-End Flow

When invoked, follow this sequence:

1. **Collect inputs**: Square access token, list of item names (or pull from existing catalog)
2. **Check for OpenAI API key**: if available, use Option A. If not, generate prompts for Option B.
3. **Generate images**: 5 at a time in parallel, save to `/tmp/menu-images/`
4. **Preview**: Show the user 2-3 sample images for approval before uploading all
5. **Upload to Square**: Match each image to its catalog item ID, upload in parallel
6. **Report**: Table showing item name, image status (uploaded/failed), and catalog item ID

## Notes

- All images are 1024x1024 (1:1 square) — optimal for Square POS grid tiles
- DALL-E 3 costs ~$0.04 per image at standard quality
- 10 images = ~$0.40 and ~2-3 minutes total
- Pexels/Unsplash stock photos are a fallback but won't match the consistent dark moody style
- If an image doesn't look right, regenerate with a more specific `{ITEM}` description (e.g. "Crispy fried Vietnamese spring rolls on lettuce with nuoc cham dipping sauce" instead of just "Spring Rolls")
