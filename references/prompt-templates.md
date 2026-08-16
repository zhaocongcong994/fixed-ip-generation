# Prompt Templates by Art Style

This file contains recommended prompt templates and negative prompts for common art styles.

## Anime / 日系二次元 (Cel-shaded)

### Style Tags
```
日系二次元动画，赛璐璐平涂画风，干净锐利线条，明亮柔和上色，精致动漫五官
```

### Consistency Markers
```
人物五官长相固定，角色一致性，固定IP形象，同一角色
```

### Quality Tags
```
最佳画质，超精细，完整人物，全身构图
```

### Recommended Negative Prompt
```
丑陋，畸形，五官崩坏，脸变形，多余肢体，缺失肢体，水印，文字，3D渲染，写实照片，油画，模糊，低画质，杂乱线条，扭曲身体，手部畸形，手指多余，交叉眼，大小眼
```

---

## Realistic / 写实照片

### Style Tags
```
写实照片风格，超高清，真实皮肤纹理，自然光影，专业摄影
```

### Consistency Markers
```
同一人，固定人物，角色一致性，固定IP形象，相同面部特征
```

### Quality Tags
```
8K分辨率，超高清，RAW格式，专业摄影，景深效果
```

### Recommended Negative Prompt
```
绘画，插画，3D渲染，卡通，动漫，变形，扭曲，低分辨率，模糊，过度磨皮，塑料质感，不自然的比例
```

---

## 3D Pixar / 3D卡通

### Style Tags
```
3D渲染，皮克斯风格，卡通渲染，柔和立体光影，圆润造型，可爱风格
```

### Consistency Markers
```
固定角色设计，角色一致性，相同人物，固定IP形象
```

### Quality Tags
```
高清渲染，精致细节，完整人物，最佳画质
```

### Recommended Negative Prompt
```
2D平面，手绘，低模，恐怖谷，比例失调，变形，模糊，低画质，多余肢体
```

---

## Chinese Ink / 水墨国风

### Style Tags
```
水墨画风格，中国传统绘画，写意，留白，淡雅配色，国风美学
```

### Consistency Markers
```
固定人物形象，角色一致性，同一人物，固定IP形象
```

### Quality Tags
```
大师级作品，精致线条，完整构图，高清画质
```

### Recommended Negative Prompt
```
写实照片，3D渲染，西方油画，卡通，低画质，模糊，色彩杂乱，比例失调
```

---

## Pixel Art / 像素风

### Style Tags
```
像素艺术，复古游戏风格，16-bit，清晰的像素块，有限调色板
```

### Consistency Markers
```
固定角色像素设计，角色一致性，同一角色，固定IP形象
```

### Quality Tags
```
清晰的像素边缘，完整角色，游戏立绘风格
```

### Recommended Negative Prompt
```
模糊，抗锯齿，平滑边缘，3D渲染，写实，矢量插画，低分辨率拉伸
```

---

## Example Assembled Prompts

### Example 1: Anime Character — Gym Scene
**Character**: 金猫娘
**Scene**: 健身房举哑铃

```
日系二次元动画，赛璐璐平涂画风，干净锐利线条，明亮柔和上色，1位少女，金色短发，头顶呆毛，金色猫耳，猫耳内侧是白色绒毛，琥珀棕色大眼睛，精致动漫五官，脸颊淡淡的红晕，运动型匀称身材，清晰腹肌线条，皮肤细腻，人物五官长相固定，角色一致性，固定IP形象，白色运动背心，黑色紧身运动短裤，普拉提室内环境，健身器械，双手举蓝色哑铃，大窗户自然光，柔和光影，全身构图，完整人物，构图居中，最佳画质，超精细
```

### Example 2: Same Character — Beach Scene (Outfit Override)
**Character**: 金猫娘
**Scene**: 海边日落，穿泳衣

```
日系二次元动画，赛璐璐平涂画风，干净锐利线条，明亮柔和上色，1位少女，金色短发，头顶呆毛，金色猫耳，猫耳内侧是白色绒毛，琥珀棕色大眼睛，精致动漫五官，脸颊淡淡的红晕，运动型匀称身材，清晰腹肌线条，皮肤细腻，人物五官长相固定，角色一致性，固定IP形象，蓝色比基尼泳衣，沙滩海边环境，日落黄昏，金色夕阳光，海风吹动头发，赤脚站在沙滩上，全身构图，完整人物，构图居中，最佳画质，超精细
```

### Example 3: Same Character — Christmas Theme
**Character**: 金猫娘
**Scene**: 圣诞节室内

```
日系二次元动画，赛璐璐平涂画风，干净锐利线条，明亮柔和上色，1位少女，金色短发，头顶呆毛，金色猫耳，猫耳内侧是白色绒毛，琥珀棕色大眼睛，精致动漫五官，脸颊淡淡的红晕，运动型匀称身材，清晰腹肌线条，皮肤细腻，人物五官长相固定，角色一致性，固定IP形象，红色圣诞毛衣，白色毛绒围巾，圣诞帽，温暖室内环境，圣诞树，壁炉，暖色调灯光，温馨氛围，坐在地毯上拆礼物，全身构图，完整人物，构图居中，最佳画质，超精细
```

---

## Prompt Assembly Checklist

Before generating, verify:
- [ ] Art style is present
- [ ] Character appearance includes face details (eyes, hair, facial features)
- [ ] Consistency markers are injected
- [ ] Outfit is specified (default or override)
- [ ] Scene/environment is described
- [ ] Action/pose is clear
- [ ] Quality specs are included
- [ ] Negative prompt is appropriate for the art style
- [ ] No contradictory tags (e.g., both 写实照片 and 二次元)
