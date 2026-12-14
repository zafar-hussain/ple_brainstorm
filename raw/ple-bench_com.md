---
source_url: "https://ple-bench.com/"
type: webpage
title: "Physical-Engineering’s Last Exam"
captured_at: 2026-12-09T16:34:26.084477+00:00
contributor: "unknown"
---

# Physical-Engineering’s Last Exam

Source: https://ple-bench.com/

---

Physical-Engineering’s Last Exam



[Physical-Engineering’s Last Exam](/)

[Sign in with GitHub](/login?next=/)

[Benchmark](/)[Leaderboard](/leaderboard)[Competition](/competition)[Contribute](/contribute)[Tasks](/tasks)




[Sign in with GitHub](/login?next=/)



# Physical-Engineering’s Last Exam

Testing AI agents on real-world engineering.

85 expert-reviewed tasks across calculations, drawings, and design reviews.

[See the leaderboard](/leaderboard)
[arXiv](https://arxiv.org/abs/2610.30537)
[GitHub](https://github.com/google-research/ple)
[Dataset](https://huggingface.co/datasets/google/physical-engineerings-last-exam)

## Engineering disciplines in practice

1. Design a structural frame to carry gravity and lateral loads. [Structural engineering, 10 tasks](/tasks#structural)
2. Design a site layout for buildings, grading, and utility routes. [Civil engineering, 18 tasks](/tasks#civil)
3. Design a switchboard and feeder layout for the connected loads. [Electrical engineering, 27 tasks](/tasks#electrical)
4. Design a cooling loop to reject the facility's heat load. [Mechanical engineering, 30 tasks](/tasks#mechanical)

[Skip the drawings](#research)


1. Structural engineering
2. Civil engineering
3. Electrical engineering
4. Mechanical engineering

Design a structural frame to carry gravity and lateral loads.

[Structural engineering, 10 tasks](/tasks#structural)

## A research initiative by scientists at Google

## Enter the competition on Kaggle

Prize:
:   1st **250K USD**, 2nd **100K USD**, 3rd **50K USD**

Duration:
:   November 9, 2026 – January 5, 2027

[Join on Kaggle](https://www.kaggle.com/competitions/physical-engineerings-last-exam)

## Leaderboard

[Full leaderboard](/leaderboard)

Frontier models evaluated on the private set, ranked with their native harness.

Each model runs at its highest reasoning effort.

**Score by model on its native harness**± std

*0.0**0.1**0.2**0.3**0.4**0.5**0.6*

1. **Gemini 4 Neon**
   native harness: agy

   0.507
2. **Opus 5.5**
   native harness: claude-code

   0.483
3. **Gemini 4 Carbon**
   native harness: agy

   0.468
4. **GPT 6 Astra**
   native harness: codex

   0.458
5. **Sonnet 5.5**
   native harness: claude-code

   0.435
6. **Fable 5.1**
   native harness: claude-code

   0.416
7. **Gemini 4 Argon**
   native harness: agy

   0.406
8. **Gemini 4 Hydrogen**
   native harness: agy

   0.401
9. **Opus 5**
   native harness: claude-code

   0.400
10. **Fable 5**
    native harness: claude-code

    0.345
11. **Grok 4.7**
    native harness: grok-build

    0.301
12. **Gemini 3.8 Flash**
    native harness: agy

    0.275

The models, each on its native harness or else its best, on the 56 hidden test tasks

| # | Model | Harness | Score ± std |
| --- | --- | --- | --- |
| 1 | Gemini 4 NeonGemini 4 Neon | native harness: agy | **0.507**±0.003 |
| 2 | Claude Opus 5.5Opus 5.5 | native harness: claude-code | **0.483**±0.014 |
| 3 | Gemini 4 CarbonGemini 4 Carbon | native harness: agy | **0.468**±0.012 |
| 4 | GPT 6 AstraGPT 6 Astra | native harness: codex | **0.458**±0.006 |
| 5 | Claude Sonnet 5.5Sonnet 5.5 | native harness: claude-code | **0.435**±0.014 |
| 6 | Claude Fable 5.1Fable 5.1 | native harness: claude-code | **0.416**±0.017 |
| 7 | Gemini 4 ArgonGemini 4 Argon | native harness: agy | **0.406**±0.013 |
| 8 | Gemini 4 HydrogenGemini 4 Hydrogen | native harness: agy | **0.401**±0.012 |
| 9 | Claude Opus 5Opus 5 | native harness: claude-code | **0.400**±0.016 |
| 10 | Claude Fable 5Fable 5 | native harness: claude-code | **0.345**±0.020 |
| 11 | Grok 4.7Grok 4.7 | native harness: grok-build | **0.301**±0.007 |
| 12 | Gemini 3.8 FlashGemini 3.8 Flash | native harness: agy | **0.275**±0.007 |

Native harness; otherwise the
model's best.

## How grading works

Each task runs in an isolated container with the project's drawings, spreadsheets, specs, and local services.

Automated scripts check quantitative outputs, while an LLM judge grades open-ended engineering work against
an expert rubric.

- No internet access
- 6 hours per task
- Three runs per harness and model

## Engineering disciplines

[All 85 tasks](/tasks)

- [Structural engineering
  10 tasks, 4 in the dev set](/tasks#structural)
- [Civil engineering
  18 tasks, 9 in the dev set](/tasks#civil)
- [Electrical engineering
  27 tasks, 9 in the dev set](/tasks#electrical)
- [Mechanical engineering
  30 tasks, 7 in the dev set](/tasks#mechanical)

## Academic Partners

- [Jiajun WuStanford University](https://jiajunwu.com/)
- [Saining XieNYU Courant](https://www.sainingxie.com/)
- [Ranjay KrishnaUniversity of Washington](https://ranjaykrishna.com/)
- [Mohit BansalUNC Chapel Hill](https://www.cs.unc.edu/~mbansal/)
- [Yilun DuHarvard University](https://yilundu.github.io/)
- [Yunzhu LiColumbia University](https://yunzhuli.github.io/)

## Contribute a task

Share a realistic engineering problem with its starting files and grader. Accepted tasks join the benchmark with author credit.

[See what makes a good task](/contribute)

## Competition

Build an agent harness, pair it with the model of your choice, and compete on the hidden test set.

[Go to the competition](/competition)

## Citation

```
@misc{han2026ple,
  title         = {{PLE}: Physical-Engineering's Last Exam},
  author        = {Rujun Han and Yufan Zhuang and Arijit Ray and Han Yu and
                   Zhongying CuiZhu and George Lee and Yifei Ming and Binz Roy and
                   Varun Sakalkar and Vishy Tirumalashetty and Burak Gokturk and
                   Tomas Pfister and Chen-Yu Lee},
  year          = {2026},
  eprint        = {2610.30537},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  url           = {https://arxiv.org/abs/2610.30537}
}
```



For inquiries, email
[ple-bench@google.com](mailto:ple-bench@google.com)

[Privacy](https://policies.google.com/privacy)
[Terms](https://policies.google.com/terms)

Project
:   Physical-Engineering’s Last Exam

Sheet
:   Benchmark

Tasks
:   85 in 4 disciplines
