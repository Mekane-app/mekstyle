# mekstyle

Local models from [Mekane](https://mekane.app), the motorcycle and car service library.

`mekstyle` is a LoRA for [FLUX.2 Klein 4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) that redraws
service-manual and lesson pictures in the flat Mekane style: a calm grey base, the part of the step highlighted in
orange, dark-grey arrows for direction, no text and no people. It runs on a single 12 GB consumer GPU.

**Weights:** [huggingface.co/Mekane-app/mekstyle-flux2-klein-4b-lora](https://huggingface.co/Mekane-app/mekstyle-flux2-klein-4b-lora)
(published there, not in this repository).

> Status: in training. The first public version will be linked here when it is released.

## Style rules

The training pairs follow these rules, and so should prompts and briefs:

- No people, hands, silhouettes or body parts. Tools are allowed, drawn grey.
- Only the part named in the step is orange (`#E8692A`). Everything else is grey on white.
- Parts stay where they are in the source. Nothing is added, removed or split apart.
- Loosening or tightening: a circular arrow at the fastener. "Where": an arrow to the part.
- Colour carries meaning only where the text needs it (oil, coolant, carbon deposits).
- A picture about a condition (rust, carbon, a worn plug) has no orange and no tool.

## Usage

Trigger word: `mekstyle`.

- **ComfyUI:** put `mekstyle.safetensors` into `models/loras` and load it with *LoraLoaderModelOnly* after the
  FLUX.2 Klein 4B model, strength 0.8–1.0. Give the reference picture as the edit input.
- **diffusers:**

  ```python
  import torch
  from diffusers import Flux2KleinPipeline

  pipe = Flux2KleinPipeline.from_pretrained(
      "black-forest-labs/FLUX.2-klein-4B", torch_dtype=torch.bfloat16
  ).to("cuda")
  pipe.load_lora_weights(
      "Mekane-app/mekstyle-flux2-klein-4b-lora", weight_name="mekstyle.safetensors"
  )
  ```

Best results come with a bounding box of the part: the highlight is then placed by mask and arrows are drawn as a
separate layer.

## Training

| | |
|---|---|
| Base | FLUX.2 Klein 4B, qfloat8 |
| Trainer | [ai-toolkit](https://github.com/ostris/ai-toolkit) |
| Rank | 32 |
| Learning rate | 1e-4 (5e-5 where 1e-4 diverged) |
| Resolution | 768, both sides divisible by 16 |
| Data | ~200 pairs "source picture → Mekane redraw", each checked by hand against the rules above |
| Hardware | one RTX 5070 12 GB, with a GPU temperature watchdog |

Training configs will be added to `configs/` with the first release. The paired dataset is not published: its source
pictures come from third-party manuals and courses.

## License

Code and configs in this repository: Apache-2.0. The LoRA weights follow the license of the base model
(Apache-2.0); see the model card on Hugging Face.

Contact: hello@mekane.app
