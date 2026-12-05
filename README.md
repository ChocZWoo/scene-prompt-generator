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

For a new location, provide a readable style reference or say that you have none. When you supply an existing scene image for a new angle, the edit uses its style.

Label reference roles: layout, style, composition, materials, or color. One image can serve several roles. Style references do not automatically supply buildings, people, or story events. Consequential conflicts require clarification when context cannot resolve them.

Same-location edits reuse the confirmed reference choice, including “no reference.” A different location starts a new check unless you explicitly reuse that choice. Without a reference or specified style, the prompt uses neutral descriptions of shapes, colors, and materials.

## Output

- **Original scene image.** By default, the skill writes a Midjourney text-to-image prompt. When you leave the composition open, it uses a three-quarter view looking diagonally into the scene along features such as a wall, road, or shoreline.
- **Multi-angle edits.** By default, the skill writes a Nano Banana 2 edit prompt for each angle, all using the same selected scene image. The usual set is a left oblique view, a right oblique view, and a reverse wide shot. If the reverse would mostly show space hidden in the original, a high oblique view can replace it. You can also name a camera position or request several views on one sheet. [Bilingual camera edit templates](references/multi-angle-edits.md)

Each requested view gets a Chinese prompt and a matching English prompt that combine the environment, style, and composition. All views show the environment alone, with people, animals, and other characters excluded even from silhouettes and reflections. If you request an original and several angles, generate the original first and use that image for each edit.

## Installation

1. Download the complete `scene-prompt-generator` folder.
2. Copy it into your host application's configured skills directory, including `SKILL.md`, `agents/`, and `references/`.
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

Name a platform for a particular step to use its prompt format. A reference used only for style still counts as a new image. The headings identify the location, purpose or camera angle, and language. The default output omits platform labels, aspect-ratio parameters, and ratio recommendations.

This skill writes prompts, without generating images or geometry. A single image is an initial reference, not a verified production asset. Structural assessment requires actual results and may need layout drawings, additional views, or details. Without an image, only the prompt's intended design can be assessed.

## Repository contents

```text
scene-prompt-generator/
├── SKILL.md
├── agents/openai.yaml
├── references/multi-angle-edits.md
├── README.md
└── README.zh-CN.md
```

[SKILL.md](SKILL.md) defines behavior; [agents/openai.yaml](agents/openai.yaml) provides display and invocation metadata.

## Related skills

- [Character Prompt Generator](https://github.com/ChocZWoo/character-prompt-generator): bilingual prompts centered on character design.
- [Blender Scene Builder](https://github.com/ChocZWoo/blender-scene-builder): editable environment construction and refinement through Blender MCP.
