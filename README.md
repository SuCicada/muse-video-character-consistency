# muse-video-character-consistency

An agent skill that keeps an anime character **the same person** across
AI video shots — for Muse Video 2 and other reference-image video
models.

![Example grid: the same character across rain, classroom and snow scenes](assets/example-grid.png)

*Same character, three high-motion scenes — rain spin, classroom
stretch, snow jump. Brown hair, single side braid, X ornament, blue
eyes and cream turtleneck stay locked in every frame.*

Video models drift harder than image models: brown hair turns blonde by
shot three, the side braid dissolves, the hair ornament vanishes. This
skill makes your agent lock the character structurally instead of
re-rolling and hoping:

1. **Character profile** — 5–7 identity traits written once (hair, eyes,
   signature ornament, outfit, features), including which side
   asymmetric traits live on.
2. **Reference sheet first** — front portrait, side view, full body,
   accepted only when every locked trait is correct.
3. **Identity anchors in every shot prompt** — the same identity block,
   verbatim, first in every prompt. Wording drift becomes character
   drift, so the wording never drifts.
4. **Anti-drift negatives derived from the profile** — every other hair
   and eye color, missing-ornament terms, morphing guards.
5. **Frame-check acceptance** — start/middle/end frames checked trait by
   trait before a clip is accepted. "Close enough" is how shot four
   becomes a different girl.

![Demo: the same character across three video scenes, traits locked](assets/demo.gif)

*One profile — brown hair, side braid, X hair ornament, blue eyes, cream
turtleneck — held across three video scenes: rainy neon street,
classroom, snow. Full video: [assets/demo.mp4](assets/demo.mp4).
AI-generated demo of what trait-locked prompts aim for.*

![Without locking the character drifts every scene; with trait locking she stays the same](assets/comparison.gif)

*Why it matters: without locking (left) hair, hairstyle, eye color and
ornament mutate scene to scene; with one locked profile (right) she
stays the same person.*

## Install

One line, via the [skills CLI](https://skills.sh):

```sh
npx skills add SuCicada/muse-video-character-consistency
```

Or clone into your agent's skills directory. The skill is a single
`SKILL.md`; there is nothing to build.

## Example prompts

- "Make a 3-shot anime video of my character — rainy street, classroom,
  snow — she has to look identical in every shot."
- "My character keeps changing hair color between clips. Fix the
  prompts."
- "Build a reference sheet and shot list for this character before we
  generate anything."

## Worked example: short-haired character

A character does not need a braid or a hair ornament to have a strong
identity anchor. For this original example, use the shape of the glasses,
short side part and a small asymmetric facial feature instead.

```text
name:        Ren
hair:        black, short, side-parted to his left
eyes:        dark brown, almond-shaped
ornament:    rectangular black glasses; no hair ornament
outfit:      forest-green blazer, white shirt, charcoal trousers
features:    one small mole below his right eye
style:       clean anime linework, soft coloring
```

Use the same identity block first in every shot prompt:

```text
the same anime boy: short black hair side-parted to his left, dark brown
almond-shaped eyes, rectangular black glasses, one small mole below
his right eye, forest-green blazer, white shirt, charcoal trousers
```

For example, append `library, reaching for a book, medium shot` in one shot
and `school hallway, adjusting his glasses, close-up` in the next. Keep the
identity block identical in both. Derived negatives include `long hair,
blonde hair, red hair, blue eyes, missing glasses, round glasses, missing
mole, mirrored mole, different character, face morphing`.

On the front, side and full-body reference sheet, confirm the hair part,
glasses shape, right-side mole and uniform. When checking start, middle and
end frames, reject a clip if the glasses vanish, the mole moves to the
other side, or the hair changes length. This is a prompt example, not a
claim that a particular video model will preserve every trait.

## Related

- [comfyui-character-consistency](https://github.com/SuCicada/comfyui-character-consistency)
  — the same trait-locking idea as ComfyUI nodes for still images.
- [muse-bounty-gate-checks](https://github.com/SuCicada/muse-bounty-gate-checks)
  — verify a bounty/contest's gates before recommending it.

## 中文说明

让动漫角色在 AI 视频多镜头里保持同一个人（适用于 Muse Video 2 等
参考图视频模型）的 agent skill。做法是结构化的：先写角色档案
（5–7 个身份特征，包括不对称特征在哪一侧），先做参考图设定集，
每个镜头提示词都逐字重复同一段身份锚点，负面词按档案自动生成
防变异词，最后抽帧逐项验收——不靠抽卡碰运气。

安装：`npx skills add SuCicada/muse-video-character-consistency`

## License

MIT © SuCicada
