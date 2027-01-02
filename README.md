# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2027-01-02
- **Generated at:** 2027-01-02T13:20:00Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 1,983,076 | -69,754 | 64,050,364 | 3.1% | 7.25B | 2 |
| 2 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 838,388 | +9,387 | 871,334 | 86.3% | — | 2 |
| 3 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 768,239 | -13,606 | 68,241,924 | 1.1% | 7.24B | 1 |
| 4 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 564,323 | -11,561 | 5,570,155 | 10.0% | 13.95B | 6 |
| 5 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 294,642 | -1,233 | 6,377,202 | 4.5% | 3.85B | 7 |
| 6 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 288,102 | -4,316 | 3,026,281 | 9.2% | 8.92B | 6 |
| 7 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 274,808 | -2,965 | 33,329,654 | 0.8% | 46.70B | 2 |
| 8 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 261,589 | -9,928 | 8,948,607 | 2.9% | 8.02B | 1 |
| 9 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 234,531 | -11,934 | 47,049,924 | 0.5% | 7.24B | 2 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 172,272 | -4,196 | 5,332,124 | 3.2% | 24.01B | 2 |
| 11 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 160,356 | -19,617 | 7,261,385 | 2.2% | 4.68B | 1 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 142,039 | -1,352 | 607,877 | 20.1% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 100,761 | -305 | 165,116 | 38.0% | 31.58B | 6 |
| 14 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 99,143 | +17,731 | 708,814 | 12.3% | 22.64B | 1 |
| 15 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 87,217 | +297 | 7,875,846 | 1.1% | 23.57B | 2 |
| 16 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 77,009 | -1,003 | 5,796,257 | 1.3% | 24.01B | 1 |
| 17 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 72,103 | -1,302 | 16,807,197 | 0.4% | 12.25B | 3 |
| 18 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 48,068 | -141 | 54,542 | 31.1% | 11.17B | 8 |
| 19 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 47,079 | -632 | 816,980 | 5.1% | 119.40B | 3 |
| 20 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 35,896 | +687 | 422,908 | 6.9% | 24.01B | 2 |
| 21 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 27,495 | +48 | 4,344,357 | 0.6% | 11.17B | 11 |
| 22 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 27,483 | -242 | 4,741,179 | 0.6% | 8.05B | 2 |
| 23 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 21,581 | -262 | 11,338,589 | 0.2% | 140.63B | 2 |
| 24 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 19,267 | -295 | 1,152,478 | 1.5% | 127.70B | 2 |
| 25 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,251 | -464 | 829,280 | 1.7% | 11.17B | 10 |
| 26 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 15,373 | +1,918 | 826,338 | 1.7% | 23.57B | 2 |
| 27 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 14,434 | +311 | 772,050 | 1.7% | 8.90B | 5 |
| 28 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 13,956 | +407 | 294,259 | 3.5% | 4.76B | 8 |
| 29 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,178 | -447 | 108,356 | 5.8% | — | 5 |
| 30 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,014 | -52 | 4,967,499 | 0.2% | 122.61B | 1 |
| 31 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 10,218 | -696 | 762,711 | 1.2% | 7.77B | 5 |
| 32 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,777 | -102 | 79,423 | 5.4% | 1.60B | 10 |
| 33 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 9,297 | -23 | 165,531 | 3.5% | 2.25B | 7 |
| 34 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 9,034 | -213 | 90,741 | 4.7% | 9.09B | 1 |
| 35 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,024 | -211 | 157,865 | 3.5% | — | 2 |
| 36 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,671 | -18 | 1,011,621 | 0.8% | 24.26B | 1 |
| 37 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 8,280 | +8 | 90,555 | 4.3% | 7.04B | 4 |
| 38 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 7,747 | -13 | 151,820 | 3.1% | 7.40B | 3 |
| 39 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,369 | -90 | 5,405,160 | 0.1% | 22.25B | 1 |
| 40 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 7,359 | -24 | 141,456 | 3.0% | 7.48B | 10 |
| 41 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 7,059 | +30 | 679,097 | 0.9% | 7.45B | 2 |
| 42 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,809 | -60 | 26,023 | 5.4% | 11.17B | 8 |
| 43 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 6,745 | +7 | 810,036 | 0.7% | — | 3 |
| 44 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 6,534 | -45 | 116,607 | 3.0% | 7.45B | 1 |
| 45 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 6,470 | -192 | 31,711 | 4.9% | 4.30B | 2 |
| 46 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,238 | -204 | 34,015 | 4.7% | 3.83B | 5 |
| 47 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,708 | -505 | 174,699 | 2.1% | 9.15B | 1 |
| 48 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,305 | -45 | 147,293 | 2.1% | 2.89B | 1 |
| 49 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,220 | -45 | 168,179 | 1.9% | 351.6M | 1 |
| 50 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,166 | -69 | 128,187 | 2.3% | 8.20B | 7 |
| 51 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,108 | +46 | 163,895 | 1.9% | 23.57B | 2 |
| 52 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 5,033 | +174 | 52,982 | 3.3% | 13.29B | 3 |
| 53 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,911 | -272 | 560,763 | 0.7% | 70.60B | 2 |
| 54 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,498 | -44 | 177,079 | 1.6% | 11.17B | 16 |
| 55 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 4,457 | +8 | 64,436 | 2.7% | 8.03B | 7 |
| 56 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 4,380 | -17 | 27,060 | 3.4% | 12.19B | 2 |
| 57 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,295 | 0 | 24,467 | 3.5% | 1.51B | 6 |
| 58 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,245 | -64 | 86,803 | 2.3% | 7.45B | 1 |
| 59 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,218 | -38 | 162,404 | 1.6% | 7.24B | 4 |
| 60 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,937 | -294 | 43,473 | 2.7% | 72.01B | 4 |
| 61 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,894 | +22 | 385,160 | 0.8% | 7.24B | 8 |
| 62 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,748 | -23 | 131,247 | 1.6% | 8.54B | 2 |
| 63 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,563 | +87 | 19,287 | 3.0% | 4.30B | 3 |
| 64 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,322 | -21 | 5,053,209 | 0.1% | 122.61B | 1 |
| 65 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,216 | -478 | 262,480 | 0.9% | — | 1 |
| 66 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 3,180 | -311 | 536,038 | 0.5% | 7.24B | 8 |
| 67 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,120 | +447 | 90,577 | 1.6% | 9.15B | 1 |
| 68 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,735 | -27 | 101,416 | 1.4% | 2.89B | 1 |
| 69 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,712 | -15 | 75,019 | 1.5% | 14.08B | 1 |
| 70 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,676 | -15 | 93,792 | 1.4% | 2.22B | 1 |
| 71 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 2,668 | -21 | 8,204 | 2.5% | 3.93B | 2 |
| 72 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,652 | -13 | 99,863 | 1.3% | 8.03B | 10 |
| 73 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,559 | +66 | 222,328 | 0.8% | 12.19B | 3 |
| 74 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,415 | +99 | 59,249 | 1.5% | 7.77B | 3 |
| 75 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,388 | -20 | 46,328 | 1.6% | 2.61B | 3 |
| 76 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,263 | -69 | 43,973 | 1.6% | 56.7M | 1 |
| 77 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,192 | +22 | 423,869 | 0.4% | 353.4M | 1 |
| 78 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,120 | -8 | 12,005 | 1.9% | 28.84B | 3 |
| 79 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,001 | +258 | 47,833 | 1.4% | 12.19B | 2 |
| 80 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,937 | -15 | 26,569 | 1.5% | 11.17B | 5 |
| 81 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,919 | -4 | 34,257 | 1.4% | 11.17B | 5 |
| 82 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,800 | -110 | 505,628 | 0.3% | 9.15B | 1 |
| 83 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,759 | +3 | 177,877 | 0.6% | 11.17B | 9 |
| 84 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 1,757 | -60 | 28,259 | 1.4% | 572.6M | 5 |
| 85 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,712 | +5 | 233,552 | 0.5% | 35.13B | 4 |
| 86 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,610 | -355 | 955,143 | 0.2% | 1.66B | 1 |
| 87 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,559 | +5 | 4,754 | 1.5% | 40.43B | 2 |
| 88 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,457 | -15 | 57,513 | 0.9% | 7.24B | 5 |
| 89 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,454 | -16 | 419,614 | 0.3% | 1.20B | 1 |
| 90 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,441 | +13 | 3,315 | 1.4% | 852,480 | 2 |
| 91 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,398 | +12 | 12,642 | 1.2% | 9.82B | 1 |
| 92 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,358 | +128 | 456,942 | 0.2% | 40.43B | 1 |
| 93 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,353 | -16 | 56,102 | 0.9% | 7.24B | 1 |
| 94 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,280 | +30 | 61,017 | 0.8% | 1.35B | 3 |
| 95 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 1,272 | -46 | 106,011 | 0.6% | 30.68B | 1 |
| 96 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,244 | -30 | 404,256 | 0.2% | 3.21B | 1 |
| 97 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,217 | -112 | 14,724 | 1.1% | 40.43B | 2 |
| 98 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,192 | +1 | 29,556 | 0.9% | 9.24B | 2 |
| 99 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,184 | -1,265 | 27,046 | 0.9% | 27.43B | 3 |
| 100 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,182 | +2 | 58,643 | 0.7% | 7.55B | 1 |
| 101 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,133 | +18 | 23,653 | 0.9% | 2.61B | 2 |
| 102 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,125 | +26 | 98,718 | 0.6% | 1.35B | 8 |
| 103 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 913 | +18 | 23,373 | 0.7% | 9.24B | 2 |
| 104 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 896 | +1 | 3,164 | 0.9% | 608.3M | 1 |
| 105 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 892 | -4 | 46,315 | 0.6% | 12.25B | 3 |
| 106 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 799 | -203 | 3,648 | 0.8% | 9.15B | 2 |
| 107 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 797 | -5 | 6,769 | 0.7% | 11.17B | 5 |
| 108 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 684 | -670 | 35,938 | 0.5% | 22.64B | 1 |
| 109 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 656 | -1 | 32,956 | 0.5% | 33.12B | 1 |
| 110 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 654 | -10 | 13,156 | 0.6% | 27.23B | 2 |
| 111 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 648 | -41 | 54,206 | 0.4% | 9.24B | 4 |
| 112 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 637 | +6 | 35,729 | 0.5% | 14.03B | 1 |
| 113 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 614 | +15 | 3,569 | 0.6% | 4.02B | 2 |
| 114 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 596 | -50 | 37,215 | 0.4% | 22.64B | 1 |
| 115 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 593 | -54 | 162,270 | 0.2% | 1.10B | 1 |
| 116 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 592 | +5 | 42,110 | 0.4% | 70.55B | 3 |
| 117 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 558 | +110 | 33,810 | 0.4% | 40.43B | 2 |
| 118 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 547 | -51 | 360,699 | 0.1% | — | 3 |
| 119 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 522 | +1 | 4,636 | 0.5% | 30.68B | 1 |
| 120 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 508 | -50 | 188,883 | 0.2% | 6.74B | 1 |
| 121 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 489 | -11 | 21,656 | 0.4% | 3.20B | 2 |
| 122 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 475 | -53 | 305,531 | 0.1% | 6.74B | 2 |
| 123 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 464 | -45 | 149,536 | 0.2% | 13.02B | 1 |
| 124 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 460 | -5 | 40,110 | 0.3% | 7.48B | 2 |
| 125 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 453 | +12 | 113,219 | 0.2% | 7.29B | 2 |
| 126 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 445 | -62 | 181,753 | 0.2% | 12.25B | 6 |
| 127 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 402 | +4 | 45,278 | 0.3% | 7.48B | 5 |
| 128 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 387 | +12 | 71,222 | 0.2% | 8.03B | 3 |
| 129 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 383 | -7 | 42,657 | 0.3% | 11.17B | 1 |
| 130 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 368 | -13 | 17,834 | 0.3% | 1.54B | 4 |
| 131 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 330 | +3 | 17,244 | 0.3% | 7.29B | 2 |
| 132 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 328 | -89 | 14,908 | 0.3% | 9.15B | 1 |
| 133 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 327 | -8 | 9,154 | 0.3% | 9.57B | 1 |
| 134 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 323 | +2 | 10,480 | 0.3% | 4.30B | 3 |
| 135 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 291 | +1 | 234,160 | 0.1% | — | 2 |
| 136 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 285 | +10 | 13,211 | 0.3% | 70.55B | 2 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 270 | +7 | 107,762 | 0.1% | — | 3 |
| 138 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 238 | -5 | 322,741 | 0.1% | 7.24B | 2 |
| 139 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 222 | -21 | 4,804 | 0.2% | — | 1 |
| 140 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 203 | +6 | 28,788 | 0.2% | 46.70B | 6 |
| 141 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 202 | +2 | 4,956 | 0.2% | 8.03B | 3 |
| 142 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 197 | +7 | 20,030 | 0.2% | 68.98B | 2 |
| 143 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 190 | +10 | 5,344 | 0.2% | 70.55B | 3 |
| 144 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 186 | -8 | 2,113 | 0.2% | — | 1 |
| 145 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 169 | +11 | 38,431 | 0.1% | 27.23B | 3 |
| 146 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 166 | +3 | 5,470 | 0.2% | 437.8M | 1 |
| 147 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 142 | 0 | 1,514 | 0.1% | 560.9M | 1 |
| 148 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 136 | -3 | 663 | 0.1% | 437.8M | 1 |
| 149 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 135 | -31 | 3,070 | 0.1% | 3.02B | 1 |
| 150 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 132 | -2 | 3,435 | 0.1% | 31.58B | 6 |
| 151 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 120 | +1 | 429 | 0.1% | 437.8M | 1 |
| 152 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 117 | 0 | 360 | 0.1% | 437.8M | 1 |
| 153 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 116 | +2 | 3,214 | 0.1% | 2.06B | 1 |
| 154 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 116 | 0 | 4,851 | 0.1% | — | 1 |
| 155 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 115 | -1 | 458 | 0.1% | 437.8M | 1 |
| 156 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 107 | +10 | 38,942 | 0.1% | 70.55B | 3 |
| 157 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 101 | -4 | 1,103 | 0.1% | 7.24B | 1 |
| 158 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 98 | +3 | 78,811 | 0.1% | — | 1 |
| 159 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 97 | +6 | 5,680 | 0.1% | — | 1 |
| 160 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 96 | +3 | 1,574 | 0.1% | 1.62B | 1 |
| 161 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 96 | 0 | 30,037 | 0.1% | 1.01B | 1 |
| 162 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 91 | -1 | 1,258 | 0.1% | 3.02B | 1 |
| 163 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 90 | +1 | 2,746 | 0.1% | — | 1 |
| 164 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 81 | -1 | 1,298 | 0.1% | 380.0M | 1 |
| 165 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 78 | -3 | 1,001 | 0.1% | — | 1 |
| 166 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 74 | +4 | 1,754 | 0.1% | 1.64B | 1 |
| 167 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 73 | +7 | 287 | 0.1% | 3.89B | 1 |
| 168 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 70 | -2 | 1,513 | 0.1% | 9.66B | 1 |
| 169 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 69 | -5 | 2,197 | 0.1% | 8.90B | 1 |
| 170 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 68 | +2 | 14,923 | 0.1% | 1.35B | 1 |
| 171 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 60 | -48 | 7,624 | 0.1% | 31.58B | 6 |
| 172 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 60 | -5 | 587 | 0.1% | 9.66B | 1 |
| 173 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 52 | -3 | 3,791 | 0.1% | 8.19B | 1 |
| 174 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 49 | -1 | 707 | 0.0% | 6.25B | 2 |
| 175 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 41 | 0 | 1,552 | 0.0% | 31.58B | 2 |
| 176 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 40 | +2 | 448 | 0.0% | 12.25B | 1 |
| 177 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 37 | 0 | 547,946 | 0.0% | 23.85B | 1 |
| 178 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 33 | 0 | 258 | 0.0% | 4.55B | 1 |
| 179 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 31 | 0 | 6,207 | 0.0% | 12.25B | 3 |
| 180 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 29 | -10 | 142,028 | 0.0% | 20.92B | 5 |
| 181 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 27 | +2 | 1,513 | 0.0% | 8.03B | 1 |
| 182 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 26 | 0 | 644 | 0.0% | 1.35B | 1 |
| 183 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 23 | 0 | 193 | 0.0% | 7.24B | 1 |
| 184 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 19 | -4 | 150 | 0.0% | 4.33B | 1 |
| 185 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 15 | -13 | 111,782 | 0.0% | 7.54B | 3 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,273,759 | 311,967,956 | 27 | 2.0% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 145,340 | 745,432 | 7 | 17.2% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 144,188 | 6,770,586 | 14 | 2.1% |
| 4 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 120,281 | 2,856,920 | 18 | 4.1% |
| 5 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 100,994 | 177,727 | 4 | 36.4% |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 63,055 | 6,204,206 | 7 | 1.0% |
| 7 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 26,952 | 607,471 | 13 | 3.8% |
| 8 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 26,792 | 1,504,416 | 10 | 1.7% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 22,116 | 628,576 | 5 | 3.0% |
| 10 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 17,838 | 882,507 | 3 | 1.8% |
| 11 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 13,082 | 1,347,858 | 6 | 0.9% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,196 | 390,099 | 13 | 2.3% |
| 13 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 9,236 | 467,426 | 6 | 1.6% |
| 14 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,034 | 90,741 | 4 | 4.7% |
| 15 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 8,280 | 90,555 | 2 | 4.3% |
| 16 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 7,503 | 1,171,988 | 4 | 0.6% |
| 17 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,028 | 213,575 | 3 | 1.9% |
| 18 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,513 | 169,506 | 5 | 2.0% |
| 19 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,132 | 707,901 | 2 | 0.5% |
| 20 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,066 | 20,846 | 2 | 3.4% |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,132 | 409,179 | 12 | 0.6% |
| 22 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,792 | 2,169,622 | 9 | 0.1% |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,499 | 175,302 | 4 | 0.9% |
| 24 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 1,794 | 110,647 | 2 | 0.9% |
| 25 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 1,565 | 500,689 | 3 | 0.3% |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 1,022 | 666,230 | 2 | 0.1% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 640 | 94,969 | 7 | 0.3% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 53 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 1,983,076 | 64,050,364 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 142,039 | 607,877 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 100,761 | 165,116 | 13 |
| 4 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-22B-Instruct (2512) | 99,143 | 708,814 | 14 |
| 5 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.2 | 48,068 | 54,542 | 18 |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 27,483 | 4,741,179 | 22 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 10,218 | 762,711 | 31 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 9,034 | 90,741 | 34 |
| 9 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 8,280 | 90,555 | 37 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 7B v1.0 | 7,747 | 151,820 | 38 |
| 11 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.6 | 7,059 | 679,097 | 41 |
| 12 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 6,745 | 810,036 | 43 |
| 13 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 6,470 | 31,711 | 45 |
| 14 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,166 | 128,187 | 50 |
| 15 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 5,033 | 52,982 | 52 |
| 16 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 4,457 | 64,436 | 55 |
| 17 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,218 | 162,404 | 59 |
| 18 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,894 | 385,160 | 61 |
| 19 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,712 | 75,019 | 69 |
| 20 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 2,668 | 8,204 | 71 |
| 21 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,652 | 99,863 | 72 |
| 22 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,280 | 61,017 | 94 |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 1,272 | 106,011 | 95 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2512) | 892 | 46,315 | 105 |
| 25 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 593 | 162,270 | 115 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 547 | 360,699 | 118 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 116 | 4,851 | 154 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Magistral 24B reasoning | 37 | 547,946 | 177 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 36.4% | 100,994 | 177,727 | 5 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 17.2% | 145,340 | 745,432 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 4.7% | 9,034 | 90,741 | 14 |
| 4 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 4.3% | 8,280 | 90,555 | 15 |
| 5 | [utter-project](https://huggingface.co/utter-project) | 4.1% | 120,281 | 2,856,920 | 4 |
| 6 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3.8% | 26,952 | 607,471 | 7 |
| 7 | [domyn](https://huggingface.co/domyn) | 3.4% | 4,066 | 20,846 | 20 |
| 8 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3.0% | 22,116 | 628,576 | 9 |
| 9 | [mii-llm](https://huggingface.co/mii-llm) | 2.3% | 11,196 | 390,099 | 12 |
| 10 | [speakleash](https://huggingface.co/speakleash) | 2.1% | 144,188 | 6,770,586 | 3 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.0% | 5,513 | 169,506 | 18 |
| 12 | [mistralai](https://huggingface.co/mistralai) | 2.0% | 6,273,759 | 311,967,956 | 1 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.9% | 6,028 | 213,575 | 17 |
| 14 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.8% | 17,838 | 882,507 | 10 |
| 15 | [BSC-LT](https://huggingface.co/BSC-LT) | 1.7% | 26,792 | 1,504,416 | 8 |
| 16 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.6% | 9,236 | 467,426 | 13 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 63,055 | 6,204,206 | 6 |
| 18 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,499 | 175,302 | 23 |
| 19 | [PleIAs](https://huggingface.co/PleIAs) | 0.9% | 13,082 | 1,347,858 | 11 |
| 20 | [TildeAI](https://huggingface.co/TildeAI) | 0.9% | 1,794 | 110,647 | 24 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.6% | 3,132 | 409,179 | 21 |
| 22 | [LeoLM](https://huggingface.co/LeoLM) | 0.6% | 7,503 | 1,171,988 | 16 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,132 | 707,901 | 19 |
| 24 | [lightonai](https://huggingface.co/lightonai) | 0.3% | 640 | 94,969 | 27 |
| 25 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.3% | 1,565 | 500,689 | 25 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.1% | 1,022 | 666,230 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,792 | 2,169,622 | 22 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 53 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
