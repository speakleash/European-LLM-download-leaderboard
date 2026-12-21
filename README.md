# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-21
- **Generated at:** 2026-12-21T14:43:50Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,433,323 | -2,884 | 63,604,364 | 3.8% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 839,486 | -3,432 | 68,005,557 | 1.2% | 7.24B | 1 |
| 3 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 697,737 | +5,948 | 720,709 | 85.0% | — | 2 |
| 4 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 664,026 | -6,679 | 5,373,244 | 12.1% | 13.95B | 6 |
| 5 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 496,551 | -26,351 | 7,238,513 | 6.8% | 4.68B | 1 |
| 6 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 331,548 | -26,513 | 46,989,131 | 0.7% | 7.24B | 2 |
| 7 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 303,677 | -1,381 | 33,230,691 | 0.9% | 46.70B | 2 |
| 8 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 283,551 | +8,027 | 2,908,305 | 9.4% | 8.92B | 6 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 267,604 | +5,728 | 6,243,615 | 4.2% | 3.85B | 7 |
| 10 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 243,435 | +7,322 | 8,865,316 | 2.7% | 8.02B | 1 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 191,616 | -1,386 | 5,275,722 | 3.6% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 157,780 | -961 | 522,910 | 25.3% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 103,822 | +5 | 125,343 | 46.1% | 31.59B | 6 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 84,598 | +212 | 7,835,182 | 1.1% | 23.57B | 2 |
| 15 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 84,378 | +807 | 5,768,277 | 1.4% | 24.01B | 1 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 80,473 | -523 | 16,786,191 | 0.5% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 49,574 | +155 | 807,042 | 5.5% | 119.40B | 3 |
| 18 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 39,034 | +1,775 | 39,083 | 28.1% | 11.17B | 8 |
| 19 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 31,083 | +238 | 4,337,731 | 0.7% | 11.34B | 11 |
| 20 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 28,980 | +115 | 405,395 | 5.7% | 24.01B | 2 |
| 21 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 26,943 | -944 | 11,335,529 | 0.2% | 140.63B | 2 |
| 22 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 24,737 | +308 | 4,728,780 | 0.5% | 8.05B | 2 |
| 23 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 23,713 | +95 | 288,617 | 6.1% | 4.76B | 8 |
| 24 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 18,631 | +37 | 1,144,976 | 1.5% | 127.70B | 2 |
| 25 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 18,432 | -477 | 760,984 | 2.1% | 7.77B | 5 |
| 26 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,115 | +511 | 822,479 | 1.7% | 11.25B | 10 |
| 27 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 14,804 | -238 | 24,767 | 11.9% | 11.17B | 8 |
| 28 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,386 | -36 | 4,962,474 | 0.3% | 122.61B | 1 |
| 29 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,949 | -109 | 104,231 | 6.3% | — | 5 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 12,897 | +1,868 | 764,962 | 1.5% | 8.90B | 5 |
| 31 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 10,248 | -180 | 262,366 | 2.8% | — | 1 |
| 32 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,798 | +238 | 76,125 | 5.6% | 1.60B | 10 |
| 33 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,759 | +174 | 173,907 | 3.6% | 9.15B | 1 |
| 34 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 9,566 | +217 | 89,024 | 5.1% | 9.09B | 1 |
| 35 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,292 | -63 | 154,942 | 3.6% | — | 2 |
| 36 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 8,499 | +406 | 163,246 | 3.2% | 2.25B | 7 |
| 37 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,199 | -143 | 5,402,263 | 0.1% | 22.25B | 1 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,719 | +47 | 32,816 | 5.8% | 3.83B | 5 |
| 39 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 6,916 | -264 | 534,946 | 1.1% | 7.24B | 8 |
| 40 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,480 | +76 | 1,006,946 | 0.6% | 24.26B | 1 |
| 41 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,427 | -84 | 139,037 | 2.7% | 7.48B | 10 |
| 42 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,563 | +6 | 145,256 | 2.3% | 2.89B | 1 |
| 43 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,431 | +5 | 166,133 | 2.0% | 351.6M | 1 |
| 44 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,389 | +172 | 558,902 | 0.8% | 70.60B | 2 |
| 45 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,346 | +46 | 29,215 | 4.1% | 4.30B | 2 |
| 46 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,240 | -36 | 813,886 | 0.6% | 23.57B | 2 |
| 47 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,204 | +51 | 147,147 | 2.1% | 7.40B | 3 |
| 48 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,145 | -15 | 126,465 | 2.3% | 8.42B | 7 |
| 49 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,115 | +330 | 23,640 | 4.1% | 1.51B | 6 |
| 50 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,901 | +12 | 175,986 | 1.8% | 11.17B | 16 |
| 51 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,797 | -233 | 954,902 | 0.5% | 1.66B | 1 |
| 52 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,780 | -44 | 114,019 | 2.2% | 7.45B | 1 |
| 53 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,558 | -469 | 35,861 | 3.4% | 22.64B | 1 |
| 54 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 4,455 | -9 | 807,324 | 0.5% | — | 3 |
| 55 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,431 | +192 | 51,208 | 2.9% | 13.29B | 3 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,422 | +4 | 160,786 | 1.7% | 7.24B | 4 |
| 57 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 4,364 | +23 | 86,561 | 2.3% | 7.04B | 4 |
| 58 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,003 | -309 | 610,938 | 0.6% | 22.64B | 1 |
| 59 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,865 | +68 | 41,450 | 2.7% | 72.01B | 4 |
| 60 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,849 | +10 | 129,839 | 1.7% | 8.54B | 2 |
| 61 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,785 | +19 | 675,516 | 0.5% | 7.45B | 2 |
| 62 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,680 | +2 | 383,386 | 0.8% | 7.24B | 8 |
| 63 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,367 | -34 | 85,090 | 1.8% | 7.45B | 1 |
| 64 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,354 | +37 | 26,393 | 2.7% | 27.43B | 3 |
| 65 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,299 | -25 | 5,051,893 | 0.1% | 122.61B | 1 |
| 66 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,249 | -6 | 7,261 | 3.0% | 3.93B | 2 |
| 67 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 3,112 | -18 | 61,869 | 1.9% | 8.03B | 7 |
| 68 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,916 | -88 | 45,267 | 2.0% | 2.61B | 3 |
| 69 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,885 | +7 | 100,353 | 1.4% | 2.89B | 1 |
| 70 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,845 | +6 | 73,961 | 1.6% | 14.08B | 1 |
| 71 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,828 | -4 | 43,059 | 2.0% | 56.7M | 1 |
| 72 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,782 | +2 | 92,769 | 1.4% | 2.22B | 1 |
| 73 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,760 | +29 | 24,511 | 2.2% | 12.19B | 2 |
| 74 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,500 | -776 | 504,774 | 0.4% | 9.15B | 1 |
| 75 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 2,432 | +31 | 27,602 | 1.9% | 572.6M | 5 |
| 76 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,405 | -10 | 160,135 | 0.9% | 23.57B | 2 |
| 77 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,391 | +171 | 58,216 | 1.5% | 7.77B | 3 |
| 78 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,222 | +1 | 98,674 | 1.1% | 8.03B | 10 |
| 79 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,138 | -33 | 105,537 | 1.0% | 30.68B | 1 |
| 80 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,019 | +20 | 422,794 | 0.4% | 353.4M | 1 |
| 81 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,878 | +47 | 11,540 | 1.7% | 28.84B | 3 |
| 82 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,811 | -34 | 3,595 | 1.7% | 9.15B | 2 |
| 83 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,803 | +85 | 17,226 | 1.5% | 4.33B | 3 |
| 84 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,796 | +16 | 177,440 | 0.6% | 11.51B | 9 |
| 85 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,736 | +35 | 221,183 | 0.5% | 12.19B | 3 |
| 86 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,665 | +14 | 418,987 | 0.3% | 1.20B | 1 |
| 87 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,619 | -6 | 47,134 | 1.1% | 12.19B | 2 |
| 88 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,598 | 0 | 403,776 | 0.3% | 3.21B | 1 |
| 89 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,519 | +2 | 56,928 | 1.0% | 7.24B | 5 |
| 90 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,505 | -48 | 12,233 | 1.3% | 9.82B | 1 |
| 91 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,436 | +1 | 55,575 | 0.9% | 7.24B | 1 |
| 92 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,302 | +9 | 14,176 | 1.1% | 40.43B | 2 |
| 93 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,260 | +10 | 232,623 | 0.4% | 35.13B | 4 |
| 94 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,230 | +19 | 60,480 | 0.8% | 1.35B | 3 |
| 95 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,220 | -50 | 54,002 | 0.8% | 9.24B | 4 |
| 96 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,175 | -43 | 360,525 | 0.3% | — | 3 |
| 97 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,168 | -58 | 98,253 | 0.6% | 1.35B | 8 |
| 98 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,163 | -46 | 162,080 | 0.4% | 1.10B | 1 |
| 99 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,144 | +2 | 456,279 | 0.2% | 40.43B | 1 |
| 100 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,143 | +7 | 2,958 | 1.1% | 852,480 | 2 |
| 101 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,124 | -42 | 36,981 | 0.8% | 22.64B | 1 |
| 102 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,122 | 0 | 25,478 | 0.9% | 11.17B | 5 |
| 103 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,091 | -47 | 188,727 | 0.4% | 6.74B | 1 |
| 104 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,074 | -44 | 305,377 | 0.3% | 6.74B | 2 |
| 105 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,073 | -7 | 33,163 | 0.8% | 11.17B | 5 |
| 106 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,041 | -44 | 149,388 | 0.4% | 13.02B | 1 |
| 107 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,004 | +40 | 58,185 | 0.6% | 7.55B | 1 |
| 108 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,000 | -23 | 14,896 | 0.9% | 9.15B | 1 |
| 109 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 977 | -50 | 181,554 | 0.3% | 12.25B | 6 |
| 110 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 906 | +6 | 29,009 | 0.7% | 9.24B | 2 |
| 111 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 882 | +2 | 23,193 | 0.7% | 9.24B | 2 |
| 112 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 841 | +50 | 2,790 | 0.8% | 608.3M | 1 |
| 113 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 840 | -45 | 45,960 | 0.6% | 12.25B | 3 |
| 114 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 812 | +4 | 6,663 | 0.8% | 11.51B | 5 |
| 115 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 780 | +4 | 23,132 | 0.6% | 2.61B | 2 |
| 116 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 778 | +242 | 88,056 | 0.4% | 9.15B | 1 |
| 117 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 613 | +13 | 32,667 | 0.5% | 33.12B | 1 |
| 118 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 596 | -9 | 12,943 | 0.5% | 27.23B | 2 |
| 119 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 563 | +16 | 35,440 | 0.4% | 14.03B | 1 |
| 120 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 560 | -12 | 21,597 | 0.5% | 3.20B | 2 |
| 121 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 548 | -2 | 41,844 | 0.4% | 70.55B | 3 |
| 122 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 518 | 0 | 4,427 | 0.5% | 30.68B | 1 |
| 123 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 511 | -7 | 33,542 | 0.4% | 40.43B | 2 |
| 124 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 506 | +5 | 3,403 | 0.5% | 4.02B | 2 |
| 125 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 456 | -14 | 17,714 | 0.4% | 1.54B | 4 |
| 126 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 443 | -13 | 39,969 | 0.3% | 7.48B | 2 |
| 127 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 442 | 0 | 3,435 | 0.4% | 31.59B | 6 |
| 128 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 403 | 0 | 3,384 | 0.4% | 40.43B | 2 |
| 129 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 399 | -3 | 42,456 | 0.3% | 11.17B | 1 |
| 130 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 393 | -8 | 9,057 | 0.4% | 9.57B | 1 |
| 131 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 382 | -2 | 113,023 | 0.2% | 7.29B | 2 |
| 132 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 369 | -14 | 10,311 | 0.3% | 4.30B | 3 |
| 133 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 347 | -12 | 45,110 | 0.2% | 7.70B | 5 |
| 134 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 301 | +1 | 234,058 | 0.1% | — | 2 |
| 135 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 298 | -2 | 17,055 | 0.3% | 7.29B | 2 |
| 136 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 280 | +10 | 71,018 | 0.2% | 8.03B | 3 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 258 | -6 | 107,677 | 0.1% | — | 3 |
| 138 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 256 | -5 | 4,867 | 0.2% | 8.03B | 3 |
| 139 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 255 | -3 | 13,065 | 0.2% | 70.55B | 2 |
| 140 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 235 | -5 | 38,374 | 0.2% | 27.23B | 3 |
| 141 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 227 | -3 | 3,026 | 0.2% | 3.02B | 1 |
| 142 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 223 | +3 | 2,071 | 0.2% | — | 1 |
| 143 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 216 | +3 | 322,617 | 0.1% | 7.24B | 2 |
| 144 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 172 | -2 | 28,713 | 0.1% | 46.70B | 6 |
| 145 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 170 | -7 | 19,965 | 0.1% | 68.98B | 2 |
| 146 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 168 | +8 | 4,672 | 0.2% | — | 1 |
| 147 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 161 | +1 | 641 | 0.2% | 437.8M | 1 |
| 148 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 146 | -1 | 1,073 | 0.1% | 7.24B | 1 |
| 149 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 143 | +1 | 1,485 | 0.1% | 560.9M | 1 |
| 150 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 142 | -3 | 4,821 | 0.1% | — | 1 |
| 151 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 139 | -4 | 5,402 | 0.1% | 437.8M | 1 |
| 152 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 124 | -1 | 5,255 | 0.1% | 70.55B | 3 |
| 153 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 119 | 0 | 7,607 | 0.1% | 31.58B | 6 |
| 154 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 116 | 0 | 405 | 0.1% | 437.8M | 1 |
| 155 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 114 | 0 | 111,782 | 0.1% | 7.54B | 3 |
| 156 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 112 | -1 | 78,771 | 0.1% | — | 1 |
| 157 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 109 | +2 | 337 | 0.1% | 437.8M | 1 |
| 158 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 108 | -2 | 1,532 | 0.1% | 1.62B | 1 |
| 159 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 104 | 0 | 434 | 0.1% | 437.8M | 1 |
| 160 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 100 | -1 | 1,272 | 0.1% | 380.0M | 1 |
| 161 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 94 | +22 | 30,000 | 0.1% | 1.01B | 1 |
| 162 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 89 | +2 | 5,646 | 0.1% | — | 1 |
| 163 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 86 | -2 | 234 | 0.1% | 3.89B | 1 |
| 164 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 84 | +5 | 38,885 | 0.1% | 70.55B | 3 |
| 165 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 81 | -17 | 3,149 | 0.1% | 2.06B | 1 |
| 166 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 81 | -3 | 981 | 0.1% | — | 1 |
| 167 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 78 | -1 | 1,214 | 0.1% | 3.02B | 1 |
| 168 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 78 | -4 | 1,472 | 0.1% | 9.66B | 1 |
| 169 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 76 | -1 | 1,726 | 0.1% | 1.64B | 1 |
| 170 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 59 | -2 | 549 | 0.1% | 9.66B | 1 |
| 171 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 57 | 0 | 14,882 | 0.0% | 1.35B | 1 |
| 172 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 54 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 173 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 53 | -4 | 2,683 | 0.1% | — | 1 |
| 174 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 53 | -2 | 2,165 | 0.1% | 8.90B | 1 |
| 175 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 45 | -9 | 547,946 | 0.0% | 23.85B | 1 |
| 176 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 43 | -2 | 3,769 | 0.0% | 8.19B | 1 |
| 177 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 43 | 0 | 1,552 | 0.0% | 31.58B | 2 |
| 178 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 42 | -4 | 677 | 0.0% | 6.25B | 2 |
| 179 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 39 | -3 | 427 | 0.0% | 12.25B | 1 |
| 180 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 37 | +2 | 246 | 0.0% | 4.55B | 1 |
| 181 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 25 | -14 | 135 | 0.0% | 4.33B | 1 |
| 182 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 21 | -2 | 182 | 0.0% | 7.24B | 1 |
| 183 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 19 | -1 | 1,493 | 0.0% | 8.03B | 1 |
| 184 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 18 | -1 | 630 | 0.0% | 1.35B | 1 |
| 185 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 16 | 0 | 6,192 | 0.0% | 12.25B | 3 |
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
| 196 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | -422 | 0 | 0.0% | — | 0 |
| 197 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 198 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 7,187,549 | 310,199,201 | 27 | 2.3% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 161,617 | 659,626 | 7 | 21.3% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 157,993 | 6,723,971 | 14 | 2.3% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 104,426 | 137,937 | 4 | 43.9% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 62,154 | 6,178,152 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 44,463 | 2,752,693 | 18 | 1.6% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 32,820 | 1,496,438 | 10 | 2.1% |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 22,340 | 595,557 | 13 | 3.2% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 20,141 | 618,375 | 5 | 2.8% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 13,382 | 1,342,614 | 6 | 0.9% |
| 11 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 11,932 | 874,625 | 3 | 1.2% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,561 | 385,939 | 13 | 2.4% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,566 | 89,024 | 4 | 5.1% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 7,100 | 462,628 | 6 | 1.3% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,935 | 211,544 | 3 | 1.9% |
| 16 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,775 | 167,345 | 5 | 2.2% |
| 17 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 5,184 | 1,169,024 | 4 | 0.4% |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,754 | 19,494 | 2 | 4.0% |
| 19 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 4,364 | 86,561 | 2 | 2.3% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 3,896 | 706,003 | 2 | 0.5% |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,431 | 407,740 | 12 | 0.7% |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 3,295 | 500,195 | 3 | 0.5% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,656 | 109,964 | 2 | 1.3% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,473 | 174,245 | 4 | 0.9% |
| 25 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,432 | 2,168,403 | 9 | 0.1% |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 2,249 | 665,902 | 2 | 0.3% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 708 | 94,749 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 160 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,433,323 | 63,604,364 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 157,780 | 522,910 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 103,822 | 125,343 | 13 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.2 | 39,034 | 39,083 | 18 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 24,737 | 4,728,780 | 22 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 18,432 | 760,984 | 25 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 10,248 | 262,366 | 31 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 9,566 | 89,024 | 34 |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,563 | 145,256 | 42 |
| 10 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 5,346 | 29,215 | 45 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,145 | 126,465 | 48 |
| 12 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 4,780 | 114,019 | 52 |
| 13 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 4,455 | 807,324 | 54 |
| 14 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,431 | 51,208 | 55 |
| 15 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,422 | 160,786 | 56 |
| 16 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 4,364 | 86,561 | 57 |
| 17 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,680 | 383,386 | 62 |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,249 | 7,261 | 66 |
| 19 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 3,112 | 61,869 | 67 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,845 | 73,961 | 70 |
| 21 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,222 | 98,674 | 78 |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,138 | 105,537 | 79 |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,230 | 60,480 | 94 |
| 24 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,175 | 360,525 | 96 |
| 25 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,163 | 162,080 | 98 |
| 26 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 977 | 181,554 | 109 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 142 | 4,821 | 150 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 114 | 111,782 | 155 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 43.9% | 104,426 | 137,937 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 21.3% | 161,617 | 659,626 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 5.1% | 9,566 | 89,024 | 13 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.0% | 4,754 | 19,494 | 18 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3.2% | 22,340 | 595,557 | 8 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 20,141 | 618,375 | 9 |
| 7 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,561 | 385,939 | 12 |
| 8 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 2.3% | 4,364 | 86,561 | 19 |
| 9 | [mistralai](https://huggingface.co/mistralai) | 2.3% | 7,187,549 | 310,199,201 | 1 |
| 10 | [speakleash](https://huggingface.co/speakleash) | 2.3% | 157,993 | 6,723,971 | 3 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,775 | 167,345 | 16 |
| 12 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.1% | 32,820 | 1,496,438 | 7 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.9% | 5,935 | 211,544 | 15 |
| 14 | [utter-project](https://huggingface.co/utter-project) | 1.6% | 44,463 | 2,752,693 | 6 |
| 15 | [TildeAI](https://huggingface.co/TildeAI) | 1.3% | 2,656 | 109,964 | 23 |
| 16 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.3% | 7,100 | 462,628 | 14 |
| 17 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.2% | 11,932 | 874,625 | 11 |
| 18 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 62,154 | 6,178,152 | 5 |
| 19 | [PleIAs](https://huggingface.co/PleIAs) | 0.9% | 13,382 | 1,342,614 | 10 |
| 20 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,473 | 174,245 | 24 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.7% | 3,431 | 407,740 | 21 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.5% | 3,295 | 500,195 | 22 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 3,896 | 706,003 | 20 |
| 24 | [LeoLM](https://huggingface.co/LeoLM) | 0.4% | 5,184 | 1,169,024 | 17 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 708 | 94,749 | 27 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.3% | 2,249 | 665,902 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,432 | 2,168,403 | 25 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 160 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
