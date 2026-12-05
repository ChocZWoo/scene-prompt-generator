# 从同一张场景图编辑多个机位

每条编辑词都配合同一张场景原图使用。下文的左右以原相机的朝向为准。有具体原图时，用图中可见的结构写明相机的位置和取景目标。例如，原图中有一段石阶通往门洞，可以把相机放在石阶左下方，让近处的石阶侧缘指向远处的门洞。室内机位落在可容纳相机的位置。

机位选择参考短片中的场景参考板示例。[场景参考板示例](https://higgsfield.ai/blog/ai-short-film-youtube-guide) · [图像编辑使用指南](https://higgsfield.ai/creator-hub/help-center/ai-models/how-do-i-use-nano-banana)

## 左侧斜视

**中文**

```text
根据输入的场景图，将相机设在原机位左侧，保持原来的视线高度，镜头斜向原图的视觉中心，拍一张能交代空间深度的全景。让近处物体的边缘随视点改变而错开，露出自然可见的侧面。保留原图的布局、尺度、材质、配色和画风。时间与天气沿用原图，光源仍在场景中原来的位置。画面只呈现环境，没有人物、动物或其他角色。
```

**English**

```text
Use the supplied scene image to create a single wide view from the left of the original camera. Keep the same camera height and aim diagonally toward the original focal point. Show depth through the shift of nearby edges against the background and the side surfaces now visible. Match the source layout, scale, materials, palette, and visual style. Keep the same time of day, weather, and light source positions in the scene. Show only the environment, with no people, animals, or other characters.
```

## 右侧斜视

**中文**

```text
根据输入的场景图，把相机移到原机位右侧，以相近的高度和景别朝原图的主要空间斜拍。让靠近新机位的边缘进入前景，远处仍能看到同一处固定参照。各处结构和物件保持原来的位置、朝向和尺度，遮挡关系按新视角呈现。沿用原图的材质、配色、画风、时间、天气与光源位置。画面只有环境，没有人物、动物或其他角色。
```

**English**

```text
Use the supplied scene image to show the same space from the right of the original camera, at a similar height and shot size. Aim diagonally into the main space. Frame a nearby edge in the foreground and keep a recognizable feature visible in the distance. Preserve the positions, orientations, and scale of the structures and objects as their overlaps change with the viewpoint. Match the source materials, palette, visual style, time of day, weather, and light source positions. Show only the environment, with no people, animals, or other characters.
```

## 反向全景

**中文**

```text
以输入图中的同一地点为基础，将相机设在可见空间的另一端，镜头回望原机位所在的方向，拍一张平视全景。让原图里从这个方向仍可见的地形或结构入画，使两个视角中的位置能相互对应。原先被挡住或位于画外的部分，只沿用已有结构和材质自然补全。保留原图的空间尺度、物件位置、配色和画风，沿用同一时刻、天气和光源位置。画面只包含环境，没有人物、动物或其他角色。
```

**English**

```text
Use the supplied image as the reference for the same location. Place the camera at the far end of the visible space and look back toward the original camera position for an eye-level wide shot. Include terrain or structures from the source that remain visible in this direction so the two views can be matched. Extend the established forms and materials into areas that were hidden or outside the original frame. Preserve the spatial scale, object positions, palette, visual style, time of day, weather, and light source positions. Show only the environment, with no people, animals, or other characters.
```

## 高位斜俯视

**中文**

```text
依据输入的场景图，在原机位附近抬高相机，让镜头斜向下看，同时保留一部分远景。用这个角度交代主要空间的边界、地面轮廓和物件之间的距离。原有结构与物件保持原位和原有尺度，近处表面与后方轮廓的遮挡随新的视线高度自然变化。保持原图的材质、配色和画风，沿用相同的天气、时间与照明。画面只有环境，没有人物、动物或其他角色。
```

**English**

```text
Use the supplied scene image and raise the camera near its original position. Angle it downward while keeping part of the distant view in frame. Show the boundaries of the main space, the contours of the ground, and the distances between existing features. Keep structures and objects at their original positions and scale, with overlaps that follow the higher viewpoint. Match the source materials, palette, visual style, weather, time of day, and lighting. Show only the environment, with no people, animals, or other characters.
```
