# Prompt Building Guide

This guide helps extract or build character prompts in a structured way.

## Part 1: Guided Creation — Questions to Ask Users

When the user does not provide a complete prompt, ask questions one at a time. Use these as a script.

### Step 1: Art Style

**Ask**: "你想用什么画风？比如：日系二次元赛璐璐、写实照片、3D卡通、水墨国风、像素风、美式漫画等。"

**Capture**:
- Main style (日系二次元动画)
- Rendering technique (赛璐璐平涂, 厚涂, 3D渲染)
- Line quality (干净锐利线条, 柔和线条)
- Color approach (明亮柔和上色, 低饱和高级灰, 高对比)

### Step 2: Character Appearance

**Ask**: "请描述你的角色外貌。包括：性别、发型和发色、眼睛颜色和形状、是否有兽耳/角/尾巴等特殊部位、体型、肤色、明显的面部特征。"

**Capture into these sub-fields**:
- **Base identity**: Gender, age impression (少女/少年/成年女性/成年男性)
- **Hair**: Color, length, style, special features (呆毛, 双马尾, 挑染)
- **Eyes**: Color, shape, size, special traits (琥珀色竖瞳, 星辰眼)
- **Non-human traits**: Animal ears (猫耳/狐耳/狼耳), horns, tail, wings, etc. — include inner color/detail
- **Face**: Face shape, nose type, lip shape, default expression, distinctive marks (泪痣, 伤疤)
- **Body**: Build (纤细/匀称/健壮), height impression, distinctive body marks (腹肌, 纹身)
- **Skin**: Tone, texture (细腻/小麦色/苍白)

**Important**: Ask the user to be specific about facial features. The face is the most important for consistency.

### Step 3: Default Outfit

**Ask**: "角色的默认服装是什么样的？包括上衣、下装、鞋子，以及配饰。"

**Capture**:
- Top (上衣)
- Bottom (下装)
- Footwear (鞋)
- Accessories (配饰: 眼镜, 项链, 发饰, 武器)
- Color scheme of the outfit

### Step 4: Base Scene (First Image)

**Ask**: "第一张参考图想要什么场景？比如在哪里、做什么动作、什么时间、什么氛围？"

**Capture**:
- Location (室内/室外, 具体地点)
- Time of day (白天/黄昏/夜晚)
- Weather/atmosphere (晴天/雨天/雪天/梦幻)
- Action or pose (站立/行走/战斗/休息)
- Props in scene

### Step 5: Quality Preferences

**Ask**: "构图和质量偏好：要全身还是半身？什么比例？1K还是2K或4K？"

**Capture**:
- Shot type: 全身 / 半身 / 胸像 / 特写
- Ratio: 1:1 / 2:3 / 3:2 / 16:9 / 9:16
- Resolution: 1K / 2K / 4K
- Lighting preference: 自然光 / 柔和光 / 戏剧性光影 / 背光
- Composition: 居中 / 三分法 / 动态构图

---

## Part 2: Direct Creation — Parsing a Full Prompt

When the user provides a complete prompt (like a paragraph of tags), split it into components.

### Parsing Rules

**Rule 1: Art Style** → Look for style descriptors at the beginning or explicitly tagged.
- Keywords: 画风, 风格, rendering style mentions
- Examples: 赛璐璐, 厚涂, 3D, 写实, 水墨, pixel art

**Rule 2: Character Appearance** → Extract everything describing the character's body and face.
- Includes: gender, hair, eyes, ears, horns, tail, body build, skin, facial features
- Does NOT include: clothing, background, action

**Rule 3: Outfit** → Extract clothing and wearable accessories.
- Includes: top, bottom, footwear, jewelry, glasses, hats, armor
- Does NOT include: handheld props that are scene-specific (e.g., a dumbbell in a gym scene is scene prop, not outfit)

**Rule 4: Scene** → Extract environment, location, background elements.
- Includes: indoor/outdoor, location name, furniture, landscape, weather

**Rule 5: Action/Pose** → Extract what the character is doing.
- Includes: 站立, 坐着, 跑步, 战斗姿态, holding something

**Rule 6: Quality/Composition** → Extract technical tags.
- Includes: 全身构图, 完整人物, 最佳画质, 超精细, 8K, masterpiece, 居中, 对焦

**Rule 7: Negative Prompt** → Extract everything after 负面词 markers or in a separate list.
- Common separators: "Negative prompt:", "负面提示词:", "排除:", or just a comma list of unwanted traits

### Parsing Example

**Original Prompt**:
> 日系二次元动画，赛璐璐平涂画风，干净锐利线条，明亮柔和上色，1位少女，金色短发，头顶呆毛，金色猫耳，猫耳内侧是白色绒毛，琥珀棕色大眼睛，精致动漫五官，脸颊淡淡的红晕，运动型匀称身材，清晰腹肌线条，皮肤细腻，人物五官长相固定，角色一致性，固定IP形象，白色运动背心，黑色紧身运动短裤，普拉提室内环境，健身器械，大窗户自然光，柔和光影，全身构图，完整人物，构图居中。丑陋，畸形，五官崩坏，脸变形，猫耳错位，多余肢体，缺失肢体，水印，文字，3D渲染，写实照片，油画，模糊，低画质，杂乱线条，扭曲身体，手部畸形。

**Parsed Components**:

| Component | Extracted Text |
|-----------|---------------|
| art_style | 日系二次元动画，赛璐璐平涂画风，干净锐利线条，明亮柔和上色 |
| character_appearance | 1位少女，金色短发，头顶呆毛，金色猫耳，猫耳内侧是白色绒毛，琥珀棕色大眼睛，精致动漫五官，脸颊淡淡的红晕，运动型匀称身材，清晰腹肌线条，皮肤细腻 |
| default_outfit | 白色运动背心，黑色紧身运动短裤 |
| consistency_markers | 人物五官长相固定，角色一致性，固定IP形象 |
| scene (for first image) | 普拉提室内环境，健身器械，大窗户自然光，柔和光影 |
| quality_specs | 全身构图，完整人物，构图居中 |
| negative_prompt | 丑陋，畸形，五官崩坏，脸变形，猫耳错位，多余肢体，缺失肢体，水印，文字，3D渲染，写实照片，油画，模糊，低画质，杂乱线条，扭曲身体，手部畸形 |

---

## Part 3: Outfit Override Rules

When reusing a character, the user may want to change clothes.

**Rule**: If the user mentions new clothing (e.g., "穿泳衣", "换校服", "穿和服"), use the NEW outfit instead of the default. All other character traits remain fixed.

**Example**:
- User: "让金猫娘穿泳衣在海边"
- Outfit override: "比基尼泳衣" (replaces default "白色运动背心，黑色紧身运动短裤")
- Everything else stays the same

If the user does NOT mention clothing changes, always use the `default_outfit`.
