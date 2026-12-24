# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-24
- **Generated at:** 2026-12-24T13:33:56Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,398,651 | -25,147 | 63,755,942 | 3.8% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 818,289 | -1,726 | 68,082,094 | 1.2% | 7.24B | 1 |
| 3 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 716,241 | +5,562 | 741,347 | 85.1% | — | 2 |
| 4 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 634,667 | -8,155 | 5,434,472 | 11.5% | 13.95B | 6 |
| 5 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 401,676 | -26,116 | 7,245,649 | 5.5% | 4.68B | 1 |
| 6 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 297,262 | -20,852 | 47,004,822 | 0.6% | 7.24B | 2 |
| 7 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 296,619 | -3,756 | 33,256,832 | 0.9% | 46.70B | 2 |
| 8 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 284,232 | +1,674 | 2,941,195 | 9.3% | 8.92B | 6 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 278,363 | +3,169 | 6,281,850 | 4.4% | 3.85B | 7 |
| 10 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 267,339 | +7,677 | 8,892,491 | 3.0% | 8.02B | 1 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 193,976 | -2,414 | 5,295,247 | 3.6% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 153,210 | -1,975 | 544,824 | 23.8% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 103,395 | -244 | 135,725 | 43.9% | 31.59B | 6 |
| 14 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 84,939 | -149 | 5,776,382 | 1.4% | 24.01B | 1 |
| 15 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 84,741 | -995 | 7,844,049 | 1.1% | 23.57B | 2 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 77,224 | -1,446 | 16,791,312 | 0.5% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 49,994 | +229 | 809,956 | 5.5% | 119.40B | 3 |
| 18 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 43,200 | +887 | 43,254 | 30.2% | 11.17B | 8 |
| 19 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 31,342 | +661 | 4,339,811 | 0.7% | 11.34B | 11 |
| 20 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 29,551 | -133 | 409,150 | 5.8% | 24.01B | 2 |
| 21 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 24,491 | -583 | 4,731,238 | 0.5% | 8.05B | 2 |
| 22 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 23,572 | -1,213 | 11,336,289 | 0.2% | 140.63B | 2 |
| 23 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 18,922 | +106 | 1,146,865 | 1.5% | 127.70B | 2 |
| 24 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 16,392 | -769 | 761,438 | 1.9% | 7.77B | 5 |
| 25 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,348 | +233 | 824,178 | 1.8% | 11.25B | 10 |
| 26 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 13,223 | +127 | 766,511 | 1.5% | 8.90B | 5 |
| 27 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,099 | -193 | 4,963,470 | 0.3% | 122.61B | 1 |
| 28 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,965 | -295 | 105,384 | 6.3% | — | 5 |
| 29 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 12,883 | -10,416 | 289,807 | 3.3% | 4.76B | 8 |
| 30 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 11,655 | -391 | 25,207 | 9.3% | 11.17B | 8 |
| 31 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 10,303 | +88 | 89,914 | 5.4% | 9.09B | 1 |
| 32 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,909 | +102 | 77,226 | 5.6% | 1.60B | 10 |
| 33 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,801 | -145 | 174,437 | 3.6% | 9.15B | 1 |
| 34 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,416 | -14 | 155,880 | 3.7% | — | 2 |
| 35 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 8,963 | +173 | 164,100 | 3.4% | 2.25B | 7 |
| 36 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,050 | -48 | 5,402,990 | 0.1% | 22.25B | 1 |
| 37 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,599 | -1,086 | 262,425 | 2.1% | — | 1 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,360 | -21 | 33,276 | 5.5% | 3.83B | 5 |
| 39 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,971 | +1,682 | 816,333 | 0.8% | 23.57B | 2 |
| 40 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,920 | +184 | 1,007,930 | 0.6% | 24.26B | 1 |
| 41 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,467 | +84 | 139,483 | 2.7% | 7.48B | 10 |
| 42 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 6,081 | -274 | 535,200 | 1.0% | 7.24B | 8 |
| 43 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,690 | +93 | 29,916 | 4.4% | 4.30B | 2 |
| 44 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,531 | -5 | 145,790 | 2.3% | 2.89B | 1 |
| 45 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,420 | +1,288 | 43,109 | 3.8% | 72.01B | 4 |
| 46 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,411 | -10 | 166,673 | 2.0% | 351.6M | 1 |
| 47 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,265 | +54 | 559,423 | 0.8% | 70.60B | 2 |
| 48 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,209 | +78 | 126,879 | 2.3% | 8.42B | 7 |
| 49 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,054 | +56 | 147,640 | 2.0% | 7.40B | 3 |
| 50 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 5,023 | +51 | 114,459 | 2.3% | 7.45B | 1 |
| 51 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 5,010 | +154 | 87,223 | 2.7% | 7.04B | 4 |
| 52 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 4,833 | +96 | 807,791 | 0.5% | — | 3 |
| 53 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,805 | -50 | 176,254 | 1.7% | 11.17B | 16 |
| 54 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,649 | -60 | 23,819 | 3.8% | 1.51B | 6 |
| 55 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,424 | -4 | 51,494 | 2.9% | 13.29B | 3 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,370 | -8 | 161,202 | 1.7% | 7.24B | 4 |
| 57 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,332 | +142 | 676,140 | 0.6% | 7.45B | 2 |
| 58 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,886 | -263 | 954,977 | 0.4% | 1.66B | 1 |
| 59 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 3,865 | +230 | 62,934 | 2.4% | 8.03B | 7 |
| 60 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,846 | -3 | 130,200 | 1.7% | 8.54B | 2 |
| 61 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,839 | +15 | 383,879 | 0.8% | 7.24B | 8 |
| 62 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,748 | -302 | 35,870 | 2.8% | 22.64B | 1 |
| 63 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,494 | -221 | 611,247 | 0.5% | 22.64B | 1 |
| 64 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,484 | +17 | 85,403 | 1.9% | 7.45B | 1 |
| 65 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,451 | -8 | 26,892 | 2.7% | 27.43B | 3 |
| 66 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,363 | -26 | 7,676 | 3.1% | 3.93B | 2 |
| 67 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,291 | -4 | 5,052,189 | 0.1% | 122.61B | 1 |
| 68 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,854 | -7 | 100,632 | 1.4% | 2.89B | 1 |
| 69 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,850 | -27 | 45,587 | 2.0% | 2.61B | 3 |
| 70 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,822 | -6 | 74,231 | 1.6% | 14.08B | 1 |
| 71 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,757 | -7 | 93,028 | 1.4% | 2.22B | 1 |
| 72 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,710 | -101 | 43,303 | 1.9% | 56.7M | 1 |
| 73 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,705 | -229 | 24,905 | 2.2% | 12.19B | 2 |
| 74 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,614 | +378 | 99,213 | 1.3% | 8.03B | 10 |
| 75 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,498 | +63 | 17,996 | 2.1% | 4.33B | 3 |
| 76 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,410 | +27 | 58,452 | 1.5% | 7.77B | 3 |
| 77 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,382 | +15 | 505,229 | 0.4% | 9.15B | 1 |
| 78 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,115 | -339 | 160,296 | 0.8% | 23.57B | 2 |
| 79 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 2,005 | -45 | 27,755 | 1.6% | 572.6M | 5 |
| 80 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,970 | +4 | 11,674 | 1.8% | 28.84B | 3 |
| 81 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,931 | +13 | 26,340 | 1.5% | 11.17B | 5 |
| 82 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,855 | +7 | 34,011 | 1.4% | 11.17B | 5 |
| 83 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,818 | +25 | 422,958 | 0.3% | 353.4M | 1 |
| 84 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,780 | +21 | 221,292 | 0.6% | 12.19B | 3 |
| 85 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,773 | -20 | 177,553 | 0.6% | 11.51B | 9 |
| 86 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 1,664 | -29 | 105,653 | 0.8% | 30.68B | 1 |
| 87 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,662 | +24 | 47,255 | 1.1% | 12.19B | 2 |
| 88 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,495 | +25 | 12,353 | 1.3% | 9.82B | 1 |
| 89 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,495 | -3 | 57,072 | 1.0% | 7.24B | 5 |
| 90 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,435 | -212 | 3,615 | 1.4% | 9.15B | 2 |
| 91 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,413 | +7 | 419,076 | 0.3% | 1.20B | 1 |
| 92 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,412 | -7 | 55,706 | 0.9% | 7.24B | 1 |
| 93 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,320 | +19 | 14,334 | 1.2% | 40.43B | 2 |
| 94 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,320 | +39 | 232,783 | 0.4% | 35.13B | 4 |
| 95 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,315 | -2 | 403,841 | 0.3% | 3.21B | 1 |
| 96 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,174 | -47 | 456,436 | 0.2% | 40.43B | 1 |
| 97 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,171 | +17 | 3,005 | 1.1% | 852,480 | 2 |
| 98 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,158 | -44 | 60,602 | 0.7% | 1.35B | 3 |
| 99 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,081 | +10 | 98,346 | 0.5% | 1.35B | 8 |
| 100 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,059 | +35 | 58,304 | 0.7% | 7.55B | 1 |
| 101 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,045 | -46 | 54,040 | 0.7% | 9.24B | 4 |
| 102 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,034 | -43 | 162,131 | 0.4% | 1.10B | 1 |
| 103 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,030 | -46 | 360,572 | 0.2% | — | 3 |
| 104 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,028 | -2 | 37,072 | 0.8% | 22.64B | 1 |
| 105 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 953 | -45 | 188,765 | 0.3% | 6.74B | 1 |
| 106 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 931 | -45 | 305,416 | 0.2% | 6.74B | 2 |
| 107 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 928 | +25 | 29,077 | 0.7% | 9.24B | 2 |
| 108 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 899 | -47 | 149,422 | 0.4% | 13.02B | 1 |
| 109 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 895 | +3 | 23,229 | 0.7% | 9.24B | 2 |
| 110 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 891 | -47 | 14,898 | 0.8% | 9.15B | 1 |
| 111 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 862 | +41 | 23,246 | 0.7% | 2.61B | 2 |
| 112 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 852 | -41 | 181,617 | 0.3% | 12.25B | 6 |
| 113 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 838 | +27 | 88,159 | 0.4% | 9.15B | 1 |
| 114 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 835 | -9 | 2,888 | 0.8% | 608.3M | 1 |
| 115 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 825 | +29 | 46,029 | 0.6% | 12.25B | 3 |
| 116 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 817 | +7 | 6,695 | 0.8% | 11.51B | 5 |
| 117 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 647 | +29 | 32,747 | 0.5% | 33.12B | 1 |
| 118 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 612 | -4 | 12,988 | 0.5% | 27.23B | 2 |
| 119 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 589 | +30 | 35,507 | 0.4% | 14.03B | 1 |
| 120 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 571 | +19 | 41,918 | 0.4% | 70.55B | 3 |
| 121 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 542 | -11 | 21,614 | 0.4% | 3.20B | 2 |
| 122 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 526 | -1 | 4,481 | 0.5% | 30.68B | 1 |
| 123 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 523 | +5 | 33,573 | 0.4% | 40.43B | 2 |
| 124 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 520 | +6 | 3,429 | 0.5% | 4.02B | 2 |
| 125 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 446 | +10 | 39,992 | 0.3% | 7.48B | 2 |
| 126 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 440 | -3 | 17,741 | 0.4% | 1.54B | 4 |
| 127 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 431 | +9 | 42,518 | 0.3% | 11.17B | 1 |
| 128 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 426 | +4 | 3,414 | 0.4% | 40.43B | 2 |
| 129 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 398 | +10 | 113,066 | 0.2% | 7.29B | 2 |
| 130 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 391 | -5 | 9,093 | 0.4% | 9.57B | 1 |
| 131 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 357 | +6 | 10,357 | 0.3% | 4.30B | 3 |
| 132 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 350 | +4 | 45,136 | 0.2% | 7.70B | 5 |
| 133 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 345 | +4 | 17,131 | 0.3% | 7.29B | 2 |
| 134 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 315 | +14 | 71,084 | 0.2% | 8.03B | 3 |
| 135 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 299 | +2 | 234,080 | 0.1% | — | 2 |
| 136 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 294 | +4 | 13,124 | 0.3% | 70.55B | 2 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 273 | +5 | 107,704 | 0.1% | — | 3 |
| 138 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 239 | +8 | 4,891 | 0.2% | 8.03B | 3 |
| 139 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 227 | +3 | 322,636 | 0.1% | 7.24B | 2 |
| 140 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 219 | -3 | 2,082 | 0.2% | — | 1 |
| 141 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 213 | +3 | 3,034 | 0.2% | 3.02B | 1 |
| 142 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 188 | +4 | 19,985 | 0.2% | 68.98B | 2 |
| 143 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 186 | 0 | 4,703 | 0.2% | — | 1 |
| 144 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 184 | +2 | 38,381 | 0.1% | 27.23B | 3 |
| 145 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 177 | +4 | 28,727 | 0.1% | 46.70B | 6 |
| 146 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 156 | -1 | 1,093 | 0.2% | 7.24B | 1 |
| 147 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 148 | +4 | 5,285 | 0.1% | 70.55B | 3 |
| 148 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 147 | 0 | 642 | 0.1% | 437.8M | 1 |
| 149 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 145 | +5 | 5,415 | 0.1% | 437.8M | 1 |
| 150 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 143 | 0 | 1,488 | 0.1% | 560.9M | 1 |
| 151 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 142 | 0 | 4,826 | 0.1% | — | 1 |
| 152 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 140 | -20 | 3,435 | 0.1% | 31.59B | 6 |
| 153 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 114 | +1 | 78,779 | 0.1% | — | 1 |
| 154 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 114 | -6 | 30,035 | 0.1% | 1.01B | 1 |
| 155 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 113 | -1 | 407 | 0.1% | 437.8M | 1 |
| 156 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 109 | +4 | 441 | 0.1% | 437.8M | 1 |
| 157 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 107 | -1 | 338 | 0.1% | 437.8M | 1 |
| 158 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 104 | 0 | 1,537 | 0.1% | 1.62B | 1 |
| 159 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 104 | +2 | 1,278 | 0.1% | 380.0M | 1 |
| 160 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 92 | -1 | 5,653 | 0.1% | — | 1 |
| 161 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 92 | -14 | 7,607 | 0.1% | 31.58B | 6 |
| 162 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 90 | +3 | 38,899 | 0.1% | 70.55B | 3 |
| 163 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 86 | -5 | 256 | 0.1% | 3.89B | 1 |
| 164 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 84 | -3 | 3,158 | 0.1% | 2.06B | 1 |
| 165 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 84 | +6 | 1,224 | 0.1% | 3.02B | 1 |
| 166 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 83 | 0 | 985 | 0.1% | — | 1 |
| 167 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 79 | 0 | 1,733 | 0.1% | 1.64B | 1 |
| 168 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 64 | 0 | 2,700 | 0.1% | — | 1 |
| 169 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 60 | +3 | 14,891 | 0.1% | 1.35B | 1 |
| 170 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 59 | 0 | 1,480 | 0.1% | 9.66B | 1 |
| 171 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 57 | +1 | 2,172 | 0.1% | 8.90B | 1 |
| 172 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 54 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 173 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 52 | -1 | 694 | 0.1% | 6.25B | 2 |
| 174 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 49 | +4 | 559 | 0.0% | 9.66B | 1 |
| 175 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 45 | 0 | 254 | 0.0% | 4.55B | 1 |
| 176 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 43 | -1 | 3,772 | 0.0% | 8.19B | 1 |
| 177 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 43 | 0 | 1,552 | 0.0% | 31.58B | 2 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 42 | 0 | 547,946 | 0.0% | 23.85B | 1 |
| 179 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 38 | -1 | 431 | 0.0% | 12.25B | 1 |
| 180 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 28 | -1 | 111,782 | 0.0% | 7.54B | 3 |
| 181 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 22 | +1 | 635 | 0.0% | 1.35B | 1 |
| 182 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 22 | +1 | 1,499 | 0.0% | 8.03B | 1 |
| 183 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 21 | 0 | 6,197 | 0.0% | 12.25B | 3 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 20 | 0 | 183 | 0.0% | 7.24B | 1 |
| 185 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 16 | 0 | 143 | 0.0% | 4.33B | 1 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 7,019,271 | 310,715,119 | 27 | 2.3% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 156,811 | 681,687 | 7 | 20.1% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 149,497 | 6,737,537 | 14 | 2.2% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 103,670 | 148,319 | 4 | 41.7% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 62,413 | 6,185,131 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 38,896 | 2,754,764 | 18 | 1.4% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 31,360 | 1,498,385 | 10 | 2.0% |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 23,796 | 598,667 | 13 | 3.4% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,956 | 620,338 | 5 | 2.8% |
| 10 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 12,839 | 876,002 | 3 | 1.3% |
| 11 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 12,515 | 1,343,560 | 6 | 0.9% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,435 | 386,963 | 13 | 2.3% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 10,303 | 89,914 | 4 | 5.4% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 8,051 | 464,193 | 6 | 1.4% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,005 | 212,007 | 3 | 1.9% |
| 16 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,726 | 167,912 | 5 | 2.1% |
| 17 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 5,593 | 1,169,560 | 4 | 0.4% |
| 18 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 5,010 | 87,223 | 2 | 2.7% |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,858 | 20,029 | 2 | 4.0% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,066 | 706,515 | 2 | 0.5% |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,378 | 408,140 | 12 | 0.7% |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 2,886 | 500,318 | 3 | 0.5% |
| 23 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,834 | 2,168,962 | 9 | 0.1% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,321 | 174,474 | 4 | 0.8% |
| 25 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,190 | 110,134 | 2 | 1.0% |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 1,961 | 665,988 | 2 | 0.3% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 718 | 94,791 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 71 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,398,651 | 63,755,942 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 153,210 | 544,824 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 103,395 | 135,725 | 13 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.2 | 43,200 | 43,254 | 18 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 24,491 | 4,731,238 | 21 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 16,392 | 761,438 | 24 |
| 7 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 10,303 | 89,914 | 31 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-9B-Instruct (2512) | 9,801 | 174,437 | 33 |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 5,690 | 29,916 | 43 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,531 | 145,790 | 44 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,209 | 126,879 | 48 |
| 12 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 5,023 | 114,459 | 50 |
| 13 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 5,010 | 87,223 | 51 |
| 14 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 4,833 | 807,791 | 52 |
| 15 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,424 | 51,494 | 55 |
| 16 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,370 | 161,202 | 56 |
| 17 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 3,865 | 62,934 | 59 |
| 18 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,839 | 383,879 | 61 |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,363 | 7,676 | 66 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,822 | 74,231 | 70 |
| 21 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,614 | 99,213 | 74 |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 1,664 | 105,653 | 86 |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,158 | 60,602 | 98 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,034 | 162,131 | 102 |
| 25 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,030 | 360,572 | 103 |
| 26 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 852 | 181,617 | 112 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 142 | 4,826 | 151 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Magistral 24B reasoning | 42 | 547,946 | 178 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 41.7% | 103,670 | 148,319 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 20.1% | 156,811 | 681,687 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 5.4% | 10,303 | 89,914 | 13 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.0% | 4,858 | 20,029 | 19 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3.4% | 23,796 | 598,667 | 8 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,956 | 620,338 | 9 |
| 7 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 2.7% | 5,010 | 87,223 | 18 |
| 8 | [mii-llm](https://huggingface.co/mii-llm) | 2.3% | 11,435 | 386,963 | 12 |
| 9 | [mistralai](https://huggingface.co/mistralai) | 2.3% | 7,019,271 | 310,715,119 | 1 |
| 10 | [speakleash](https://huggingface.co/speakleash) | 2.2% | 149,497 | 6,737,537 | 3 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.1% | 5,726 | 167,912 | 16 |
| 12 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.0% | 31,360 | 1,498,385 | 7 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.9% | 6,005 | 212,007 | 15 |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.4% | 8,051 | 464,193 | 14 |
| 15 | [utter-project](https://huggingface.co/utter-project) | 1.4% | 38,896 | 2,754,764 | 6 |
| 16 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.3% | 12,839 | 876,002 | 10 |
| 17 | [TildeAI](https://huggingface.co/TildeAI) | 1.0% | 2,190 | 110,134 | 25 |
| 18 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 62,413 | 6,185,131 | 5 |
| 19 | [PleIAs](https://huggingface.co/PleIAs) | 0.9% | 12,515 | 1,343,560 | 11 |
| 20 | [croissantllm](https://huggingface.co/croissantllm) | 0.8% | 2,321 | 174,474 | 24 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.7% | 3,378 | 408,140 | 21 |
| 22 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,066 | 706,515 | 20 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.5% | 2,886 | 500,318 | 22 |
| 24 | [LeoLM](https://huggingface.co/LeoLM) | 0.4% | 5,593 | 1,169,560 | 17 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 718 | 94,791 | 27 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.3% | 1,961 | 665,988 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,834 | 2,168,962 | 23 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 71 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
