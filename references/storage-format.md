# Storage Format and File Operations

## File Location

The character database is stored at:
```
<workspace-root>/fixed_characters.json
```

Always use the **current working workspace root**. Do not hardcode paths.

## JSON Schema

```json
{
  "$schema": "fixed-characters-v1",
  "version": "1.0",
  "characters": [
    {
      "id": "neko-gym-girl",
      "name": "金猫娘",
      "created_at": "2026-08-16T22:24:00+08:00",
      "updated_at": "2026-08-16T22:24:00+08:00",
      "art_style": "日系二次元动画，赛璐璐平涂画风，干净锐利线条，明亮柔和上色",
      "character_appearance": "1位少女，金色短发，头顶呆毛，金色猫耳，猫耳内侧是白色绒毛，琥珀棕色大眼睛，精致动漫五官，脸颊淡淡的红晕，运动型匀称身材，清晰腹肌线条，皮肤细腻",
      "default_outfit": "白色运动背心，黑色紧身运动短裤",
      "consistency_markers": "人物五官长相固定，角色一致性，固定IP形象",
      "quality_specs": "全身构图，完整人物，构图居中，最佳画质，超精细",
      "negative_prompt": "丑陋，畸形，五官崩坏，脸变形，猫耳错位，多余肢体，缺失肢体，水印，文字，3D渲染，写实照片，油画，模糊，低画质，杂乱线条，扭曲身体，手部畸形，手指多余，交叉眼，大小眼",
      "preferred_ratio": "2:3",
      "preferred_resolution": "1K",
      "preferred_background": "opaque",
      "notes": "猫耳运动少女，默认健身房场景",
      "generation_count": 0
    }
  ]
}
```

### Field Descriptions

| Field | Required | Description |
|-------|----------|-------------|
| `id` | Yes | URL-safe slug (lowercase, hyphens, no spaces). Used for file naming and internal reference. |
| `name` | Yes | Human-readable name. Used for fuzzy matching when user refers to the character. |
| `created_at` | Yes | ISO-8601 timestamp with timezone. |
| `updated_at` | Yes | ISO-8601 timestamp. Updated on any modification. |
| `art_style` | Yes | Visual style description. Fixed across all generations. |
| `character_appearance` | Yes | Physical traits that define the character. NEVER changes between generations. |
| `default_outfit` | Yes | Standard clothing. Can be overridden per-generation. |
| `consistency_markers` | Yes | Tags that enforce model consistency. Usually fixed. |
| `quality_specs` | No | Default quality and composition tags. |
| `negative_prompt` | No | Negative prompt for this character's art style. |
| `preferred_ratio` | No | Default aspect ratio (1:1, 2:3, 3:2, 16:9, 9:16). |
| `preferred_resolution` | No | Default resolution (1K, 2K, 4K). |
| `preferred_background` | No | `opaque` or `transparent`. |
| `notes` | No | Free-form notes for the user or agent. |
| `generation_count` | No | Track how many images have been generated (optional, for stats). |

## File Operations

### Reading Characters

```
Read: <workspace>/fixed_characters.json
```

- If file does not exist, treat as empty database: `{ "version": "1.0", "characters": [] }`
- Parse as JSON. Validate basic structure (has `characters` array).

### Finding a Character

Match by `name` (case-insensitive, fuzzy). If multiple matches, prefer exact match, then substring match, then Levenshtein distance.

If no match found, ask the user to clarify or offer to create a new character.

### Adding a Character

1. Read existing file (or create empty structure).
2. Generate `id` from `name`: lowercase, replace spaces/special chars with hyphens.
3. Ensure `id` is unique. If duplicate, append `-2`, `-3`, etc.
4. Set `created_at` and `updated_at` to current ISO-8601 timestamp.
5. Append to `characters` array.
6. Write back the entire file with pretty-printed JSON (indent 2).

### Updating a Character

1. Find the character by `id` or `name`.
2. Modify the requested fields.
3. Update `updated_at` to current timestamp.
4. Write back the entire file.

### Listing Characters

Read the file and present a formatted list:
- Name
- Created date
- Brief description (first 50 chars of character_appearance)
- Number of generations (if tracked)

## ID Generation Rules

From `name`, generate `id`:
1. Convert to lowercase
2. Replace spaces with hyphens
3. Remove all characters except `a-z`, `0-9`, `-`
4. Collapse multiple hyphens
5. Trim hyphens from ends
6. If empty after sanitization, use `character-{timestamp}`
7. Ensure uniqueness in the `characters` array

## Example: Full Create Flow

```
User: "创建一个角色，叫黑狐巫女"
→ Ask Step 1-5 questions
→ User answers all
→ Assemble prompt
→ Generate image (image_generation skill)
→ On success:
   - Read fixed_characters.json
   - Create entry:
     id: "hei-hu-wu-nv"
     name: "黑狐巫女"
     ... (all fields)
   - Write fixed_characters.json
   - Confirm to user: "角色'黑狐巫女'已创建并保存！"
```

## Example: Full Reuse Flow

```
User: "让黑狐巫女在樱花树下施法"
→ Read fixed_characters.json
→ Find character "黑狐巫女" (match by name)
→ Ask clarifying questions (if needed):
   - "需要换服装吗？还是保持默认巫女服？"
   - "要什么构图？全身还是半身？"
→ Assemble prompt:
   [art_style] + [character_appearance] + [default_outfit] + [consistency_markers] +
   "樱花树下，飘落的花瓣，魔法光芒，施法动作，举起法杖" + [quality_specs]
→ Generate image (image_generation skill)
→ Display result
→ Do NOT modify fixed_characters.json
```
