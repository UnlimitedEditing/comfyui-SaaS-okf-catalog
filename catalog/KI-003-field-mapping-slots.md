---
id: "KI-003"
title: "Field Mapping Specification & Widget Parameter Indexing"
version: "1.0.0"
type: "specification"
tags:
  - field_mapping
  - slots
  - widgets
  - node_input_index
sources:
  - "GRAYDIENT-COMPLETE-REFERENCE.md"
---

# KI-003: Field Mapping Specification & Widget Parameter Indexing

## 1. Overview
`field_mapping` maps user controls from the Graydient frontend UI or API request body (`prompt`, `seed`, `slot1`, `slot2`, `init_image_url`, `init_audio_url`) to specific input widgets of nodes in the standard ComfyUI graph.

---

## 2. Widget Indexing Rule (`node_input_index`)
> [!CAUTION]
> `node_input_index` is a **0-based index counting ONLY primitive widgets in `widgets_values`**. Connected socket inputs with incoming link IDs are **EXCLUDED** from index calculation.

### 2.1 Example Calculation
Consider a node with inputs defined in Python `INPUT_TYPES`:
1. `model` (SOCKET / LINK input from loader) ❌ *Skipped*
2. `prompt` (STRING widget) 👉 **index 0**
3. `negative_prompt` (STRING widget) 👉 **index 1**
4. `audio_length` (FLOAT widget) 👉 **index 2**
5. `num_steps` (INT widget) 👉 **index 3**
6. `guidance_scale` (FLOAT widget) 👉 **index 4**
7. `sample_rate` (INT widget) 👉 **index 5**
8. `seed` (INT widget) 👉 **index 6**

### 2.2 Field Mapping Definition Structure
```json
{
  "default_value": 48000,
  "help_text": "Sample rate of output audio file (e.g. 16000, 32000, 48000).",
  "local_field": "slot1",
  "maximum_value": 48000,
  "minimum_value": 8000,
  "node_id": 2,
  "node_input_index": 5,
  "node_input_name": "sample_rate",
  "node_name": "AudioLDM Sampler"
}
```

---

## 3. Canonical Local Field Names
- `prompt` / `prompt_positive`: Main positive text prompt.
- `prompt_negative`: Negative prompt.
- `seed`: Random seed integer.
- `length`: Output length budget (duration in seconds or token limit).
- `steps`: Step count.
- `guidance`: CFG scale.
- `slot1`, `slot2`, `slot3`: Extra dropdowns/numeric controls.
- `init_image_url`: Link to primary input image.
- `init_audio_url` / `init_audio`: Link to input audio clip.
