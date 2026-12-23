# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-23
- **Generated at:** 2026-12-23T13:27:12Z
- **Ranking metric:** `total_downloads_30d` (last 30 days, summed across official format variants)
- **Rows:** 198

General-purpose generative LLMs, including general-purpose multimodal models. Task-specific OCR, translation, RAG, coding, math/proof, decision and function-calling specialists are excluded, alongside auxiliary models.

Historical snapshots retain their original scope; changes across the scope correction on 2026-11-16 also reflect the removed repositories.

## Charts

![Top models by 30-day downloads](docs/charts/top-models-30d.png)

![Organizations by best single model (30-day downloads)](docs/charts/orgs-best-single-model-30d.png)

![Best single model per organization (30-day downloads, log scale)](docs/charts/orgs-best-single-model-30d-log.png)

### Trends over time

From daily snapshots in `data/metrics/timeseries.jsonl` (top 15 models / top 10 orgs by latest-day volume). Rolling-30d charts use a symlog y-axis (0 at zero, log compression above).

Rolling-30-day charts omit incomplete model observations; organization totals have a gap if any member model is incomplete. Complete zero observations remain zero.

Daily estimates omit intervals where the catalog changed, its identity is unknown, or a fetch was incomplete; they resume after two complete observations of the same catalog. This avoids counting newly added models’ lifetime downloads as daily growth.

![Top models: rolling 30-day downloads over time (symlog scale)](docs/charts/timeseries-top-models-30d.png)

![Top models: estimated daily downloads (Δ all-time)](docs/charts/timeseries-top-models-daily.png)

![Top organizations: summed rolling 30-day downloads over time (symlog scale)](docs/charts/timeseries-orgs-30d.png)

![Top organizations: estimated daily downloads (Δ all-time)](docs/charts/timeseries-orgs-daily.png)

| Rank | Model | Country | Developer | Org | Downloads (30d) | Δ 30d | All-time | Momentum | Params | Repos |
| ---: | --- | :---: | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,423,798 | -10,730 | 63,711,075 | 3.8% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 820,015 | -13,853 | 68,055,061 | 1.2% | 7.24B | 1 |
| 3 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 710,679 | +1,907 | 734,819 | 85.1% | — | 2 |
| 4 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 642,822 | -18,727 | 5,414,144 | 11.7% | 13.95B | 6 |
| 5 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 427,792 | -31,920 | 7,243,172 | 5.8% | 4.68B | 1 |
| 6 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 318,114 | -6,605 | 46,999,150 | 0.7% | 7.24B | 2 |
| 7 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 300,375 | -2,103 | 33,248,472 | 0.9% | 46.70B | 2 |
| 8 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 282,558 | +3,583 | 2,929,385 | 9.3% | 8.92B | 6 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 275,194 | +2,092 | 6,267,339 | 4.3% | 3.85B | 7 |
| 10 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 259,662 | +7,813 | 8,883,629 | 2.9% | 8.02B | 1 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 196,390 | +457 | 5,289,083 | 3.6% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 155,185 | -1,129 | 537,825 | 24.3% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 103,639 | -147 | 132,342 | 44.6% | 31.59B | 6 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 85,736 | -107 | 7,841,021 | 1.1% | 23.57B | 2 |
| 15 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 85,088 | -260 | 5,773,724 | 1.4% | 24.01B | 1 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 78,670 | -1,170 | 16,789,420 | 0.5% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 49,765 | +102 | 808,792 | 5.5% | 119.40B | 3 |
| 18 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 42,313 | +2,219 | 42,366 | 29.7% | 11.17B | 8 |
| 19 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 30,681 | -270 | 4,338,655 | 0.7% | 11.34B | 11 |
| 20 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 29,684 | +560 | 408,039 | 5.8% | 24.01B | 2 |
| 21 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 25,074 | -283 | 4,730,664 | 0.5% | 8.05B | 2 |
| 22 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 24,785 | -1,261 | 11,336,028 | 0.2% | 140.63B | 2 |
| 23 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 23,299 | -323 | 289,169 | 6.0% | 4.76B | 8 |
| 24 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 18,816 | +117 | 1,146,154 | 1.5% | 127.70B | 2 |
| 25 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 17,161 | -1,192 | 761,276 | 2.0% | 7.77B | 5 |
| 26 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,115 | -7 | 823,438 | 1.7% | 11.25B | 10 |
| 27 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,292 | -84 | 4,963,107 | 0.3% | 122.61B | 1 |
| 28 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,260 | +7 | 105,014 | 6.5% | — | 5 |
| 29 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 13,096 | +48 | 766,242 | 1.5% | 8.90B | 5 |
| 30 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 12,046 | -2,172 | 25,075 | 9.6% | 11.17B | 8 |
| 31 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 10,215 | -1 | 89,791 | 5.4% | 9.09B | 1 |
| 32 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,946 | +22 | 174,406 | 3.6% | 9.15B | 1 |
| 33 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,807 | +73 | 76,945 | 5.5% | 1.60B | 10 |
| 34 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,430 | -92 | 155,563 | 3.7% | — | 2 |
| 35 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 8,790 | +183 | 163,785 | 3.3% | 2.25B | 7 |
| 36 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 8,685 | -1,176 | 262,413 | 2.4% | — | 1 |
| 37 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,098 | -27 | 5,402,739 | 0.1% | 22.25B | 1 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,381 | -284 | 33,052 | 5.5% | 3.83B | 5 |
| 39 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,736 | +59 | 1,007,552 | 0.6% | 24.26B | 1 |
| 40 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,383 | +2 | 139,292 | 2.7% | 7.48B | 10 |
| 41 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 6,355 | -270 | 535,119 | 1.0% | 7.24B | 8 |
| 42 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,597 | +245 | 29,558 | 4.3% | 4.30B | 2 |
| 43 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,536 | -15 | 145,609 | 2.3% | 2.89B | 1 |
| 44 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,421 | -12 | 166,494 | 2.0% | 351.6M | 1 |
| 45 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,289 | +75 | 814,153 | 0.6% | 23.57B | 2 |
| 46 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,211 | -176 | 559,232 | 0.8% | 70.60B | 2 |
| 47 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,131 | -35 | 126,691 | 2.3% | 8.42B | 7 |
| 48 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,998 | -237 | 147,449 | 2.0% | 7.40B | 3 |
| 49 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,972 | -7 | 114,345 | 2.3% | 7.45B | 1 |
| 50 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 4,856 | +60 | 87,063 | 2.6% | 7.04B | 4 |
| 51 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,855 | +17 | 176,184 | 1.8% | 11.17B | 16 |
| 52 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 4,737 | +32 | 807,664 | 0.5% | — | 3 |
| 53 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,709 | -337 | 23,742 | 3.8% | 1.51B | 6 |
| 54 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,428 | -69 | 51,388 | 2.9% | 13.29B | 3 |
| 55 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,378 | -23 | 161,062 | 1.7% | 7.24B | 4 |
| 56 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,190 | +54 | 675,980 | 0.5% | 7.45B | 2 |
| 57 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,149 | -390 | 954,945 | 0.4% | 1.66B | 1 |
| 58 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,132 | +99 | 41,773 | 2.9% | 72.01B | 4 |
| 59 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,050 | -389 | 35,869 | 3.0% | 22.64B | 1 |
| 60 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,849 | -10 | 130,082 | 1.7% | 8.54B | 2 |
| 61 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,824 | +47 | 383,756 | 0.8% | 7.24B | 8 |
| 62 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,715 | -293 | 611,209 | 0.5% | 22.64B | 1 |
| 63 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 3,635 | +247 | 62,572 | 2.2% | 8.03B | 7 |
| 64 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,467 | -15 | 85,321 | 1.9% | 7.45B | 1 |
| 65 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,459 | -12 | 26,878 | 2.7% | 27.43B | 3 |
| 66 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,389 | +72 | 7,562 | 3.2% | 3.93B | 2 |
| 67 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,295 | -3 | 5,052,095 | 0.1% | 122.61B | 1 |
| 68 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,934 | +106 | 24,811 | 2.4% | 12.19B | 2 |
| 69 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,877 | -44 | 45,477 | 2.0% | 2.61B | 3 |
| 70 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,861 | -14 | 100,537 | 1.4% | 2.89B | 1 |
| 71 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,828 | -13 | 74,140 | 1.6% | 14.08B | 1 |
| 72 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,811 | -52 | 43,233 | 2.0% | 56.7M | 1 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,764 | -10 | 92,942 | 1.4% | 2.22B | 1 |
| 74 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,454 | +25 | 160,239 | 0.9% | 23.57B | 2 |
| 75 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,435 | +104 | 17,915 | 2.1% | 4.33B | 3 |
| 76 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,383 | -28 | 58,380 | 1.5% | 7.77B | 3 |
| 77 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,367 | -67 | 505,033 | 0.4% | 9.15B | 1 |
| 78 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,236 | +6 | 98,785 | 1.1% | 8.03B | 10 |
| 79 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 2,050 | -220 | 27,705 | 1.6% | 572.6M | 5 |
| 80 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,966 | +93 | 11,650 | 1.8% | 28.84B | 3 |
| 81 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,918 | +797 | 26,319 | 1.5% | 11.17B | 5 |
| 82 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,848 | +781 | 33,993 | 1.4% | 11.17B | 5 |
| 83 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,793 | -29 | 177,525 | 0.6% | 11.51B | 9 |
| 84 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,793 | -238 | 422,913 | 0.3% | 353.4M | 1 |
| 85 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,759 | -4 | 221,259 | 0.5% | 12.19B | 3 |
| 86 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 1,693 | -433 | 105,619 | 0.8% | 30.68B | 1 |
| 87 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,647 | -142 | 3,611 | 1.6% | 9.15B | 2 |
| 88 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,638 | +2 | 47,206 | 1.1% | 12.19B | 2 |
| 89 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,498 | -9 | 57,025 | 1.0% | 7.24B | 5 |
| 90 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,470 | -42 | 12,315 | 1.3% | 9.82B | 1 |
| 91 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,419 | -12 | 55,663 | 0.9% | 7.24B | 1 |
| 92 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,406 | -268 | 419,048 | 0.3% | 1.20B | 1 |
| 93 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,317 | -284 | 403,821 | 0.3% | 3.21B | 1 |
| 94 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,301 | -18 | 14,250 | 1.1% | 40.43B | 2 |
| 95 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,281 | +15 | 232,719 | 0.4% | 35.13B | 4 |
| 96 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,221 | +26 | 456,403 | 0.2% | 40.43B | 1 |
| 97 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,202 | -17 | 60,563 | 0.7% | 1.35B | 3 |
| 98 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,154 | +6 | 2,988 | 1.1% | 852,480 | 2 |
| 99 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,091 | -62 | 54,027 | 0.7% | 9.24B | 4 |
| 100 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,077 | -45 | 162,113 | 0.4% | 1.10B | 1 |
| 101 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,076 | -48 | 360,552 | 0.2% | — | 3 |
| 102 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,071 | -73 | 98,308 | 0.5% | 1.35B | 8 |
| 103 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,030 | -52 | 37,014 | 0.8% | 22.64B | 1 |
| 104 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,024 | +2 | 58,247 | 0.6% | 7.55B | 1 |
| 105 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 998 | -47 | 188,753 | 0.3% | 6.74B | 1 |
| 106 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 976 | -49 | 305,401 | 0.2% | 6.74B | 2 |
| 107 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 946 | -47 | 149,411 | 0.4% | 13.02B | 1 |
| 108 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 938 | -42 | 14,898 | 0.8% | 9.15B | 1 |
| 109 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 903 | -1 | 29,043 | 0.7% | 9.24B | 2 |
| 110 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 893 | -30 | 181,593 | 0.3% | 12.25B | 6 |
| 111 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 892 | +7 | 23,220 | 0.7% | 9.24B | 2 |
| 112 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 844 | -22 | 2,852 | 0.8% | 608.3M | 1 |
| 113 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 821 | +20 | 23,190 | 0.7% | 2.61B | 2 |
| 114 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 811 | +5 | 88,121 | 0.4% | 9.15B | 1 |
| 115 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 810 | -2 | 6,687 | 0.8% | 11.51B | 5 |
| 116 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 796 | -21 | 45,993 | 0.5% | 12.25B | 3 |
| 117 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 618 | +4 | 32,704 | 0.5% | 33.12B | 1 |
| 118 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 616 | +8 | 12,977 | 0.5% | 27.23B | 2 |
| 119 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 559 | +2 | 35,466 | 0.4% | 14.03B | 1 |
| 120 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 553 | -2 | 21,614 | 0.5% | 3.20B | 2 |
| 121 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 552 | +3 | 41,885 | 0.4% | 70.55B | 3 |
| 122 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 527 | +1 | 4,464 | 0.5% | 30.68B | 1 |
| 123 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 518 | +9 | 33,562 | 0.4% | 40.43B | 2 |
| 124 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 514 | +1 | 3,418 | 0.5% | 4.02B | 2 |
| 125 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 443 | -6 | 17,732 | 0.4% | 1.54B | 4 |
| 126 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 436 | +4 | 39,977 | 0.3% | 7.48B | 2 |
| 127 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 422 | +17 | 3,406 | 0.4% | 40.43B | 2 |
| 128 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 422 | +5 | 42,500 | 0.3% | 11.17B | 1 |
| 129 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 396 | -9 | 9,085 | 0.4% | 9.57B | 1 |
| 130 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 388 | +2 | 113,050 | 0.2% | 7.29B | 2 |
| 131 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 351 | -9 | 10,337 | 0.3% | 4.30B | 3 |
| 132 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 346 | +2 | 45,125 | 0.2% | 7.70B | 5 |
| 133 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 341 | +9 | 17,120 | 0.3% | 7.29B | 2 |
| 134 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 301 | +20 | 71,060 | 0.2% | 8.03B | 3 |
| 135 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 297 | -12 | 234,074 | 0.1% | — | 2 |
| 136 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 290 | +4 | 13,113 | 0.3% | 70.55B | 2 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 268 | +6 | 107,693 | 0.1% | — | 3 |
| 138 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 231 | -15 | 4,877 | 0.2% | 8.03B | 3 |
| 139 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 224 | +14 | 322,632 | 0.1% | 7.24B | 2 |
| 140 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 222 | -5 | 2,080 | 0.2% | — | 1 |
| 141 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 210 | -19 | 3,029 | 0.2% | 3.02B | 1 |
| 142 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 186 | +10 | 4,698 | 0.2% | — | 1 |
| 143 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 184 | +9 | 19,980 | 0.2% | 68.98B | 2 |
| 144 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 182 | -42 | 38,376 | 0.1% | 27.23B | 3 |
| 145 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 173 | +2 | 28,722 | 0.1% | 46.70B | 6 |
| 146 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 160 | -282 | 3,435 | 0.2% | 31.59B | 6 |
| 147 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 157 | -2 | 1,088 | 0.2% | 7.24B | 1 |
| 148 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 147 | -14 | 641 | 0.1% | 437.8M | 1 |
| 149 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 144 | +5 | 5,278 | 0.1% | 70.55B | 3 |
| 150 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 143 | 0 | 1,486 | 0.1% | 560.9M | 1 |
| 151 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 142 | +3 | 4,825 | 0.1% | — | 1 |
| 152 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 140 | +1 | 5,405 | 0.1% | 437.8M | 1 |
| 153 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 120 | -5 | 30,033 | 0.1% | 1.01B | 1 |
| 154 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 114 | -1 | 406 | 0.1% | 437.8M | 1 |
| 155 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 113 | 0 | 78,777 | 0.1% | — | 1 |
| 156 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 108 | -1 | 338 | 0.1% | 437.8M | 1 |
| 157 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 106 | -13 | 7,607 | 0.1% | 31.58B | 6 |
| 158 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 105 | +2 | 436 | 0.1% | 437.8M | 1 |
| 159 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 104 | -3 | 1,536 | 0.1% | 1.62B | 1 |
| 160 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 102 | +3 | 1,276 | 0.1% | 380.0M | 1 |
| 161 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 93 | +2 | 5,651 | 0.1% | — | 1 |
| 162 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 91 | +7 | 248 | 0.1% | 3.89B | 1 |
| 163 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 87 | +2 | 3,157 | 0.1% | 2.06B | 1 |
| 164 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 87 | +7 | 38,895 | 0.1% | 70.55B | 3 |
| 165 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 83 | +2 | 985 | 0.1% | — | 1 |
| 166 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 79 | +3 | 1,733 | 0.1% | 1.64B | 1 |
| 167 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 78 | +1 | 1,216 | 0.1% | 3.02B | 1 |
| 168 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 64 | +2 | 2,697 | 0.1% | — | 1 |
| 169 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 59 | -21 | 1,476 | 0.1% | 9.66B | 1 |
| 170 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 57 | +3 | 14,888 | 0.0% | 1.35B | 1 |
| 171 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 56 | +2 | 2,170 | 0.1% | 8.90B | 1 |
| 172 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 54 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 173 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 53 | +3 | 691 | 0.1% | 6.25B | 2 |
| 174 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 45 | +2 | 553 | 0.0% | 9.66B | 1 |
| 175 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 45 | +8 | 254 | 0.0% | 4.55B | 1 |
| 176 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 44 | 0 | 3,771 | 0.0% | 8.19B | 1 |
| 177 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 43 | 0 | 1,552 | 0.0% | 31.58B | 2 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 42 | 0 | 547,946 | 0.0% | 23.85B | 1 |
| 179 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 39 | +2 | 430 | 0.0% | 12.25B | 1 |
| 180 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 29 | -85 | 111,782 | 0.0% | 7.54B | 3 |
| 181 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 21 | +2 | 634 | 0.0% | 1.35B | 1 |
| 182 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 21 | +2 | 1,496 | 0.0% | 8.03B | 1 |
| 183 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 21 | 0 | 6,197 | 0.0% | 12.25B | 3 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 20 | 0 | 183 | 0.0% | 7.24B | 1 |
| 185 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 16 | +8 | 143 | 0.0% | 4.33B | 1 |
| 186 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 893,766 | 0.0% | 186.1M | 4 |
| 187 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | 0 | 306,793 | 0.0% | 1.47B | 4 |
| 188 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | 0 | 68,909 | 0.0% | 7.11B | 1 |
| 189 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 1 | 0 | 2,176 | 0.0% | 47.00B | 2 |
| 190 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 191 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 192 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 193 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 194 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0 | 0 | 0 | 0.0% | — | 0 |
| 195 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |
| 196 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 197 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 198 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 7,091,983 | 310,543,667 | 27 | 2.3% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 158,830 | 674,642 | 7 | 20.5% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 158,645 | 6,733,267 | 14 | 2.3% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 103,948 | 144,936 | 4 | 42.4% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 61,653 | 6,182,410 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 41,154 | 2,754,209 | 18 | 1.4% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 31,949 | 1,497,694 | 10 | 2.0% |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 23,749 | 597,877 | 13 | 3.4% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,924 | 619,667 | 5 | 2.8% |
| 10 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 12,629 | 875,646 | 3 | 1.3% |
| 11 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 12,599 | 1,343,255 | 6 | 0.9% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,447 | 386,608 | 13 | 2.4% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 10,215 | 89,791 | 4 | 5.4% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 7,669 | 463,593 | 6 | 1.4% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,913 | 211,793 | 3 | 1.9% |
| 16 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,744 | 167,727 | 5 | 2.1% |
| 17 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 5,486 | 1,169,411 | 4 | 0.4% |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,859 | 19,877 | 2 | 4.1% |
| 19 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 4,856 | 87,063 | 2 | 2.6% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,048 | 706,388 | 2 | 0.5% |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,347 | 407,991 | 12 | 0.7% |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 3,021 | 500,277 | 3 | 0.5% |
| 23 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,457 | 2,168,529 | 9 | 0.1% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,351 | 174,393 | 4 | 0.9% |
| 25 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,220 | 110,083 | 2 | 1.1% |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 2,052 | 665,953 | 2 | 0.3% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 716 | 94,783 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 72 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,423,798 | 63,711,075 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 155,185 | 537,825 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 103,639 | 132,342 | 13 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.2 | 42,313 | 42,366 | 18 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 25,074 | 4,730,664 | 21 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 17,161 | 761,276 | 25 |
| 7 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 10,215 | 89,791 | 31 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-9B-Instruct (2512) | 9,946 | 174,406 | 32 |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 5,597 | 29,558 | 42 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,536 | 145,609 | 43 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,131 | 126,691 | 47 |
| 12 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 4,972 | 114,345 | 49 |
| 13 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 4,856 | 87,063 | 50 |
| 14 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 4,737 | 807,664 | 52 |
| 15 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,428 | 51,388 | 54 |
| 16 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,378 | 161,062 | 55 |
| 17 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,824 | 383,756 | 61 |
| 18 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 3,635 | 62,572 | 63 |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,389 | 7,562 | 66 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,828 | 74,140 | 71 |
| 21 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,236 | 98,785 | 78 |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 1,693 | 105,619 | 86 |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,202 | 60,563 | 97 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,077 | 162,113 | 100 |
| 25 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,076 | 360,552 | 101 |
| 26 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 893 | 181,593 | 110 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 142 | 4,825 | 151 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Magistral 24B reasoning | 42 | 547,946 | 178 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 42.4% | 103,948 | 144,936 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 20.5% | 158,830 | 674,642 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 5.4% | 10,215 | 89,791 | 13 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.1% | 4,859 | 19,877 | 18 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3.4% | 23,749 | 597,877 | 8 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,924 | 619,667 | 9 |
| 7 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 2.6% | 4,856 | 87,063 | 19 |
| 8 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,447 | 386,608 | 12 |
| 9 | [speakleash](https://huggingface.co/speakleash) | 2.3% | 158,645 | 6,733,267 | 3 |
| 10 | [mistralai](https://huggingface.co/mistralai) | 2.3% | 7,091,983 | 310,543,667 | 1 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.1% | 5,744 | 167,727 | 16 |
| 12 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.0% | 31,949 | 1,497,694 | 7 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.9% | 5,913 | 211,793 | 15 |
| 14 | [utter-project](https://huggingface.co/utter-project) | 1.4% | 41,154 | 2,754,209 | 6 |
| 15 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.4% | 7,669 | 463,593 | 14 |
| 16 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.3% | 12,629 | 875,646 | 10 |
| 17 | [TildeAI](https://huggingface.co/TildeAI) | 1.1% | 2,220 | 110,083 | 25 |
| 18 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 61,653 | 6,182,410 | 5 |
| 19 | [PleIAs](https://huggingface.co/PleIAs) | 0.9% | 12,599 | 1,343,255 | 11 |
| 20 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,351 | 174,393 | 24 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.7% | 3,347 | 407,991 | 21 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.5% | 3,021 | 500,277 | 22 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,048 | 706,388 | 20 |
| 24 | [LeoLM](https://huggingface.co/LeoLM) | 0.4% | 5,486 | 1,169,411 | 17 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 716 | 94,783 | 27 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.3% | 2,052 | 665,953 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,457 | 2,168,529 | 23 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 72 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
