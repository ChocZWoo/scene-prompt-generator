[English](README.md) | [简体中文](README.zh-CN.md)

# Scene Prompt Generator

A skill for turning environment ideas into Chinese and English prompts for image-generation tools. It supports interiors, architecture, landscapes, imagined locations, reference interpretation, and scene revisions.

Readable layouts, scale, paths, structures, and materials take priority. Specified artistic characteristics remain visible without automatically turning every scene into photorealism or a 3D render.

## Who it is for

Environment artists, concept artists, level designers, art directors, and other creators can use it to organize scene briefs, revise prompts based on generated images, and prepare initial visual references for modeling teams.

## What to provide

Start with any combination of:

- A short idea, location description, existing prompt, or image to diagnose.
- A script excerpt or setting sheet identifying the location's function and relevant facts.
- A floor plan or layout sketch showing entrances, routes, levels, and important objects.
- Readable reference images for layout, style, composition, materials, or color.
- Required changes and fixed features, plus any specified viewpoint, time, weather, or lighting.

Established facts come first; necessary spatial details are then supplied. Significant added design judgments are identified separately. Missing details receive neutral treatment; questions address gaps that would change the location's nature or structure.

## How scene decisions are handled

**Space and construction.** Prompts describe major masses, relative scale, entrances, and circulation. Architecture connects floors, walls, roofs, openings, and supports. Landscapes clarify elevations and relationships among rock, vegetation, and water. Established unusual structures remain; unresolved key layouts are marked for exploration.

**Materials and composition.** Materials and colors remain distinguishable; wear, moss, and surface details have local placement. Clear depth relationships reveal paths and important structures. Environmental context stays visible. Cutaways, exploded views, and stitched views are not added automatically.

**Lighting and style.** Specified time, weather, and lighting take priority. Otherwise, soft illumination reveals volume and original colors. Specified shapes, color organization, linework, brushwork, and texture remain, with effects controlled to preserve readability. Countries, cultural origins, eras, times of day, media, and tool parameters are not invented.

## Working with reference images

If style-reference status is unknown, the assistant asks before delivering final prompts. Say “I have no style reference” to proceed without one, or provide a readable image or accessible folder. Filenames alone are insufficient.

Label reference roles: layout, style, composition, materials, or color. One image can serve several roles. Style references do not automatically supply buildings, people, or story events. Consequential conflicts require clarification when context cannot resolve them.

Same-location edits reuse the confirmed state, including “no reference.” A different location starts a new check unless you explicitly reuse that state. Without a reference or specified style, neutral visual goals fill the style section without choosing a medium or artistic movement.

## Output

Each language receives one complete, copyable prompt with three labeled sections:

```text
内容：地点、布局、物件、材质与场景状态。
风格：指定的画面表现与参考图特征。
造型构图：视点、取景、空间层次、尺度与光照。
```

```text
Content: Location, layout, objects, materials, and scene state.
Style: Specified visual treatment and reference characteristics.
Form and composition: Viewpoint, framing, depth, scale, and lighting.
```

Both versions carry the same meaning. Multiple views identify shared spatial anchors and individual changes. Other delivery formats can be requested.

## Installation

1. Download the complete `scene-prompt-generator` folder.
2. Copy it into your host application's configured skills directory, preserving `SKILL.md` and `agents/openai.yaml`.
3. Follow the host's documented loading process; directory and refresh behavior depend on the host.

In a host supporting explicit skill invocation, start with `$scene-prompt-generator` and your request. The assistant must be able to read any supplied references.

## Copyable requests

### A new location

```text
Use $scene-prompt-generator. I have no style reference. Design a narrow valley with a walkable path beside a stream and a small stone bridge. Keep the route and elevation changes readable. Give me Chinese and English prompts.
```

### A script and floor plan

```text
Use $scene-prompt-generator with the attached script excerpt and floor plan. I have no style reference. Preserve the workshop's entrances, work areas, and central aisle. Show the room from the main entrance without adding story events. Give me Chinese and English prompts.
```

### Separate reference roles

```text
Use $scene-prompt-generator. Image A defines the layout, image B defines style, and image C defines stone and wood materials. Keep A's courtyard and passage positions, with the overcast lighting I specify. Give me Chinese and English prompts.
```

### Revise the same place

```text
Use $scene-prompt-generator. Continue with the same valley and the previously confirmed no-reference state. Change it to an early morning after rain. Preserve the path, mountain layout, scale, and established style. Give me Chinese and English prompts.
```

## Tool adaptation and limits

Without a named tool, output uses general natural language. Specifying one enables adaptation of formatting, references, requested parameters, and supported negative-prompt fields. Uncertain syntax requires official documentation. Links and unsupported controls are not invented.

This skill writes prompts, without generating images or geometry. A single image is an initial reference, not a verified production asset. Structural assessment requires actual results and may need layout drawings, additional views, or details. Without an image, only the prompt's intended design can be assessed.

## Repository contents

```text
scene-prompt-generator/
├── SKILL.md
├── agents/openai.yaml
├── README.md
└── README.zh-CN.md
```

[SKILL.md](SKILL.md) defines behavior; [agents/openai.yaml](agents/openai.yaml) provides display and invocation metadata.

## Related skills

- [Character Prompt Generator](https://github.com/ChocZWoo/character-prompt-generator): bilingual prompts centered on character design.
- [Blender Scene Builder](https://github.com/ChocZWoo/blender-scene-builder): editable environment construction and refinement through Blender MCP.
