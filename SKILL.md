---
name: fixed-ip-generation
description: >
  Generate images with consistent, fixed IP (Intellectual Property) characters across multiple scenes, actions, and outfits.
  Use when the user wants to: (1) create a new fixed character/persona for AI image generation with consistent appearance across multiple images,
  (2) generate new images of a previously created character in different poses, actions, environments, or clothing,
  (3) maintain character consistency (角色一致性) across a series of AI-generated images,
  (4) create and reuse an OC (original character / 原创角色),
  (5) keep the same anime/game/realistic character in different backgrounds or scenarios,
  (6) manage a library of reusable character prompts.
  Trigger keywords: 固定IP, 固定形象, 角色一致性, 同一个角色, 保持一致, 原创角色, 系列图, character consistency, fixed character, same character different scene, OC, 让XX做某个动作, 给XX换背景.
---

# Fixed IP Character Generator

Generate images with consistent characters across multiple scenes. Separates **character identity** (fixed) from **scene/action** (variable).

## Two Operation Modes

### Mode A: CREATE — Define a New Fixed Character

When the user wants to create a new fixed character, use one of two paths:

**Path A1 — Guided Creation (step-by-step)**
If the user does not provide a complete prompt, guide them through 5 steps. Ask ONE question at a time. Do not generate until all steps are complete.

1. **Art Style**: Ask the user to choose or describe the visual style.
   Examples: 日系二次元赛璐璐, 美式漫画, 3D皮克斯, 写实照片, 水墨国风, 像素风.
2. **Character Appearance**: Ask for physical traits.
   - Gender, age impression
   - Hair (color, length, style, special features like 呆毛)
   - Eyes (color, shape, expression)
   - Ears/horns/tails/other non-human traits
   - Body type / build
   - Skin tone, distinctive markings (freckles, scars, tattoos)
   - Default facial expression
3. **Default Outfit**: Ask for the character's standard clothing and accessories.
   - Top, bottom, footwear
   - Accessories (jewelry, glasses, weapons, props)
4. **Base Scene (for first image)**: Ask for the environment/action for the reference image.
   - Location, time of day, atmosphere
   - Pose or action
5. **Quality Preferences**: Ask for technical preferences.
   - Shot type (全身/半身/特写)
   - Ratio and resolution (1K/2K/4K, 1:1/2:3/3:2/16:9/9:16)
   - Lighting preference

After all 5 steps, assemble the prompt, generate the first image, and save the character definition to `fixed_characters.json`.

**Path A2 — Direct Creation (user provides full prompt)**
If the user provides a complete image prompt (like a paragraph of tags), do the following:
1. Parse the prompt into components (art_style, character_appearance, outfit, scene, quality_specs, negative_prompt).
2. Extract the character identity parts as the FIXED portion.
3. Ask the user to confirm the extracted fixed parts and provide a name for the character.
4. Generate the image and save.

See `references/prompt-guide.md` for parsing rules and extraction examples.

### Mode B: GENERATE — Reuse an Existing Character

When the user asks to put an existing character in a new scene (e.g., "让金猫娘在海边跑步", "给XX换圣诞背景"):

1. Read `fixed_characters.json` from the current workspace.
2. Find the character by name or ID (fuzzy match allowed).
3. Ask the user for the new scene/action if not fully specified. Clarify:
   - New environment/background
   - New action or pose
   - Outfit change (optional — default uses stored outfit, but user can override)
   - Shot type / composition preferences
4. Assemble the full prompt using the template below.
5. Generate the image using the `image_generation` skill.
6. Save the new image. Do NOT modify the stored character definition.

### Mode C: MANAGE — List or Update Characters

When the user asks about their characters ("我有哪些角色?", "查看我的角色"):
- Read `fixed_characters.json` and list all stored characters with name, creation date, and brief description.

When the user wants to update a character:
- Allow editing any field (appearance, outfit, art_style, etc.)
- Save the updated definition

## Prompt Assembly Template

### Full Prompt Structure

```
{art_style}，{character_appearance}，{outfit}，{consistency_markers}，{scene_environment}，{action_pose}，{lighting}，{composition}，{quality_specs}
```

### Component Definitions

| Component | Source | Description |
|-----------|--------|-------------|
| `art_style` | Character (fixed) | Visual style tags (e.g., 日系二次元动画，赛璐璐平涂画风) |
| `character_appearance` | Character (fixed) | Physical traits that never change (face, hair, eyes, body, non-human features) |
| `outfit` | Character default or user override | Clothing for this specific image |
| `consistency_markers` | Auto-injected | Always append: `人物五官长相固定，角色一致性，固定IP形象` |
| `scene_environment` | User input (variable) | Background, location, atmosphere, props |
| `action_pose` | User input (variable) | What the character is doing, body pose, expression variation |
| `lighting` | User input or default | Lighting conditions for this scene |
| `composition` | User input or default | Shot type, framing, camera angle |
| `quality_specs` | Character default or user override | Technical quality tags |

### Negative Prompt

Always include the stored negative prompt from the character definition. If none exists, use a default appropriate for the art style (see `references/prompt-templates.md`).

## File Storage Convention

Maintain `fixed_characters.json` in the **current workspace root**.

### Read/Write Rules
- **Read** this file before any GENERATE or MANAGE operation.
- **Create** this file on first CREATE operation if it does not exist.
- **Write** updates atomically (rewrite the whole file).
- Use pretty-printed JSON for human readability.

### JSON Schema

```json
{
  "version": "1.0",
  "characters": [
    {
      "id": "url-safe-slug",
      "name": "用户友好的名称",
      "created_at": "ISO-8601 timestamp",
      "art_style": "画风描述",
      "character_appearance": "外貌描述（不变）",
      "default_outfit": "默认服装",
      "consistency_markers": "人物五官长相固定，角色一致性，固定IP形象",
      "quality_specs": "画质和构图标签",
      "negative_prompt": "负面提示词",
      "preferred_ratio": "2:3",
      "preferred_resolution": "1K",
      "notes": "可选备注"
    }
  ]
}
```

See `references/storage-format.md` for full schema details and file operation instructions.

## Consistency Best Practices

1. **Always inject consistency markers**: `人物五官长相固定，角色一致性，固定IP形象` — these are critical for Chinese anime-generation models.
2. **Lock facial features**: The character_appearance must include detailed face description (eyes, nose, mouth shape, expression baseline) and never change between generations.
3. **Lock body proportions**: Include height, build, and distinctive body features.
4. **Variable elements only**: scene, action, lighting, outfit (if user requests change), expression mood (within character range).
5. **Use reference images when possible**: If a previous generation of this character exists as a local file, convert it to a public URL via `image-to-url` and pass it as `--reference-image` to improve consistency.

## Reference Files

- `references/prompt-guide.md` — Detailed step-by-step guide for gathering character info from users, and rules for parsing full prompts into components.
- `references/prompt-templates.md` — Templates for different art styles, recommended negative prompts per style, and example assembled prompts.
- `references/storage-format.md` — Full JSON schema, file operation patterns, and character update workflows.
