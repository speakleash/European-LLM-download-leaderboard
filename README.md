# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-05
- **Generated at:** 2026-12-05T15:28:16Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,166,868 | +35,852 | 62,194,715 | 3.5% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 858,392 | -2,865 | 67,501,324 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 665,826 | +11,207 | 5,035,871 | 13.0% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 570,532 | +38,431 | 7,125,000 | 7.9% | 4.68B | 1 |
| 5 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 414,560 | -40,515 | 46,823,252 | 0.9% | 7.24B | 2 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 326,105 | +889 | 33,066,642 | 1.0% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 259,362 | -3,989 | 2,757,175 | 9.1% | 8.92B | 6 |
| 8 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 240,801 | +7,595 | 6,096,436 | 3.9% | 3.85B | 7 |
| 9 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 207,636 | -3,574 | 474,358 | 36.2% | 12.77B | 4 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 175,527 | +2,966 | 5,167,964 | 3.3% | 24.01B | 2 |
| 11 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 129,398 | -3,158 | 4,318,177 | 2.9% | 11.34B | 11 |
| 12 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 110,901 | -1,397 | 5,721,998 | 1.9% | 24.01B | 1 |
| 13 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 107,907 | +3,738 | 138,561 | 45.2% | 78.10B | 4 |
| 14 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 105,724 | -1,826 | 8,696,839 | 1.2% | 8.02B | 1 |
| 15 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 90,770 | -1,159 | 16,737,400 | 0.5% | 12.25B | 3 |
| 16 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 84,045 | -467 | 7,791,440 | 1.1% | 23.57B | 2 |
| 17 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 55,886 | +6,762 | 68,347 | 33.2% | 31.59B | 6 |
| 18 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 36,449 | -378 | 11,318,066 | 0.3% | 140.63B | 2 |
| 19 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 30,331 | +860 | 771,417 | 3.5% | 119.40B | 3 |
| 20 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 28,360 | +419 | 4,715,601 | 0.6% | 8.05B | 2 |
| 21 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 26,076 | -29 | 753,878 | 3.1% | 7.77B | 5 |
| 22 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 23,794 | +1,258 | 388,556 | 4.9% | 24.01B | 2 |
| 23 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 22,619 | -476 | 34,098 | 16.9% | — | 2 |
| 24 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 21,720 | +917 | 281,158 | 5.7% | 4.76B | 8 |
| 25 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 19,511 | +463 | 19,515 | 16.3% | 11.17B | 8 |
| 26 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 16,460 | -811 | 260,000 | 4.6% | — | 1 |
| 27 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,855 | -49 | 813,533 | 1.7% | 11.25B | 10 |
| 28 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 15,542 | +875 | 1,134,185 | 1.3% | 127.70B | 2 |
| 29 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,916 | -220 | 4,955,963 | 0.3% | 122.61B | 1 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 13,134 | +82 | 757,872 | 1.5% | 8.90B | 5 |
| 31 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 11,186 | +695 | 96,827 | 5.7% | — | 5 |
| 32 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 10,869 | +5,208 | 10,869 | 9.8% | 11.17B | 8 |
| 33 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,831 | -23 | 533,186 | 1.7% | 7.24B | 8 |
| 34 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,924 | +312 | 169,317 | 3.7% | 9.15B | 1 |
| 35 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,427 | -118 | 953,819 | 0.9% | 1.66B | 1 |
| 36 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,843 | -229 | 5,398,096 | 0.2% | 22.25B | 1 |
| 37 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,748 | +129 | 149,277 | 3.5% | — | 2 |
| 38 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 8,323 | +590 | 35,379 | 6.1% | 22.64B | 1 |
| 39 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,987 | -166 | 503,866 | 1.3% | 9.15B | 1 |
| 40 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,218 | +395 | 1,003,486 | 0.7% | 24.26B | 1 |
| 41 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,070 | +190 | 27,987 | 5.5% | 3.83B | 5 |
| 42 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 7,012 | +196 | 70,004 | 4.1% | 1.60B | 9 |
| 43 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,349 | -294 | 609,852 | 0.9% | 22.64B | 1 |
| 44 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 6,317 | -197 | 60,056 | 3.9% | 8.03B | 7 |
| 45 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 6,071 | +1,352 | 82,775 | 3.3% | 9.09B | 1 |
| 46 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,816 | +185 | 556,103 | 0.9% | 70.60B | 2 |
| 47 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,526 | -13 | 163,147 | 2.1% | 351.6M | 1 |
| 48 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,483 | -63 | 142,174 | 2.3% | 2.89B | 1 |
| 49 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,313 | +1,280 | 25,901 | 4.2% | 27.43B | 3 |
| 50 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 5,263 | +1,247 | 135,509 | 2.2% | 7.48B | 10 |
| 51 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 5,181 | +1,270 | 49,494 | 3.5% | 13.29B | 3 |
| 52 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,000 | -58 | 811,057 | 0.5% | 23.57B | 2 |
| 53 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 4,956 | -170 | 123,230 | 2.2% | 8.42B | 7 |
| 54 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,872 | -463 | 26,582 | 3.8% | 572.6M | 5 |
| 55 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,710 | -432 | 20,239 | 3.9% | 1.51B | 6 |
| 56 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,691 | -43 | 156,370 | 1.8% | 2.25B | 7 |
| 57 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,439 | -20 | 144,229 | 1.8% | 7.40B | 3 |
| 58 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,355 | -1 | 158,338 | 1.7% | 7.24B | 4 |
| 59 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,228 | -208 | 41,821 | 3.0% | 56.7M | 1 |
| 60 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,205 | +97 | 13,549 | 3.7% | 40.43B | 2 |
| 61 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,081 | +462 | 39,916 | 2.9% | 72.01B | 4 |
| 62 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,892 | -119 | 5,610 | 3.7% | 3.93B | 2 |
| 63 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,838 | +102 | 56,972 | 2.4% | 7.77B | 3 |
| 64 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,789 | 0 | 381,408 | 0.8% | 7.24B | 8 |
| 65 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,750 | -42 | 127,641 | 1.6% | 8.54B | 2 |
| 66 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,739 | -94 | 44,078 | 2.6% | 2.61B | 3 |
| 67 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,549 | +829 | 23,541 | 2.9% | 12.19B | 2 |
| 68 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,332 | -16 | 5,049,992 | 0.1% | 122.61B | 1 |
| 69 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,168 | -10 | 172,667 | 1.2% | 11.17B | 16 |
| 70 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,168 | -296 | 14,623 | 2.8% | 9.15B | 1 |
| 71 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,960 | -27 | 98,782 | 1.5% | 2.89B | 1 |
| 72 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,874 | +408 | 25,442 | 2.3% | 4.30B | 2 |
| 73 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,865 | +4 | 72,421 | 1.7% | 14.08B | 1 |
| 74 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,765 | +68 | 104,888 | 1.3% | 30.68B | 1 |
| 75 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,727 | -14 | 91,209 | 1.4% | 2.22B | 1 |
| 76 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,531 | -73 | 421,725 | 0.5% | 353.4M | 1 |
| 77 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,441 | -3 | 97,280 | 1.2% | 8.03B | 10 |
| 78 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,344 | -102 | 403,059 | 0.5% | 3.21B | 1 |
| 79 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,336 | -106 | 418,199 | 0.5% | 1.20B | 1 |
| 80 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,077 | +319 | 2,991 | 2.0% | 9.15B | 2 |
| 81 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,075 | +11 | 455,630 | 0.4% | 40.43B | 1 |
| 82 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,059 | +1 | 82,632 | 1.1% | 7.45B | 1 |
| 83 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,019 | +2 | 110,147 | 1.0% | 7.45B | 1 |
| 84 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 2,016 | -9 | 53,627 | 1.3% | 9.24B | 4 |
| 85 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,978 | -10 | 360,222 | 0.4% | — | 3 |
| 86 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,905 | -99 | 87,465 | 1.0% | 9.15B | 1 |
| 87 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 1,897 | +89 | 158,888 | 0.7% | 23.57B | 2 |
| 88 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,891 | 0 | 161,750 | 0.7% | 1.10B | 1 |
| 89 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,868 | -7 | 36,689 | 1.4% | 22.64B | 1 |
| 90 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,846 | -8 | 305,116 | 0.5% | 6.74B | 2 |
| 91 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,826 | +2 | 188,442 | 0.6% | 6.74B | 1 |
| 92 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,798 | -3 | 149,135 | 0.7% | 13.02B | 1 |
| 93 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,780 | -44 | 11,289 | 1.6% | 9.82B | 1 |
| 94 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,764 | +7 | 181,364 | 0.6% | 12.25B | 6 |
| 95 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,528 | 0 | 56,106 | 1.0% | 7.24B | 5 |
| 96 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,449 | 0 | 54,797 | 0.9% | 7.24B | 1 |
| 97 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,290 | -71 | 231,888 | 0.4% | 35.13B | 4 |
| 98 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,213 | -18 | 803,340 | 0.1% | — | 3 |
| 99 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,190 | -3 | 59,769 | 0.7% | 1.35B | 3 |
| 100 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,158 | -23 | 176,154 | 0.4% | 11.51B | 9 |
| 101 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,101 | -8 | 97,619 | 0.6% | 1.35B | 8 |
| 102 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,033 | +18 | 15,751 | 0.9% | 4.33B | 3 |
| 103 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 876 | -65 | 45,434 | 0.6% | 12.25B | 3 |
| 104 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 864 | -18 | 672,062 | 0.1% | 7.45B | 2 |
| 105 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 851 | -7 | 45,857 | 0.6% | 12.19B | 2 |
| 106 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 772 | -11 | 2,297 | 0.8% | 608.3M | 1 |
| 107 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 761 | +2 | 57,482 | 0.5% | 7.55B | 1 |
| 108 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 733 | -6 | 24,652 | 0.6% | 11.17B | 5 |
| 109 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 704 | +73 | 9,945 | 0.6% | 28.84B | 3 |
| 110 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 696 | -36 | 10,175 | 0.6% | 4.30B | 3 |
| 111 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 682 | -142 | 41,541 | 0.5% | 70.55B | 3 |
| 112 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 645 | -64 | 219,780 | 0.2% | 12.19B | 3 |
| 113 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 636 | +31 | 636 | 0.6% | 9.09B | 1 |
| 114 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 610 | +14 | 32,359 | 0.5% | 11.17B | 5 |
| 115 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 599 | +4 | 32,323 | 0.5% | 33.12B | 1 |
| 116 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 582 | +1 | 35,116 | 0.4% | 14.03B | 1 |
| 117 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 567 | -2 | 17,488 | 0.5% | 1.54B | 4 |
| 118 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 499 | -17 | 4,132 | 0.5% | 30.68B | 1 |
| 119 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 443 | -12 | 8,843 | 0.4% | 9.57B | 1 |
| 120 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 419 | -7 | 28,370 | 0.3% | 9.24B | 2 |
| 121 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 400 | -35 | 82,284 | 0.2% | 7.04B | 4 |
| 122 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 399 | +24 | 33,282 | 0.3% | 40.43B | 2 |
| 123 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 398 | +18 | 22,553 | 0.3% | 2.61B | 2 |
| 124 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 392 | -21 | 5,975 | 0.4% | 11.51B | 5 |
| 125 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 388 | -12 | 21,168 | 0.3% | 3.20B | 2 |
| 126 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 385 | +10 | 38,276 | 0.3% | 27.23B | 3 |
| 127 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 384 | -10 | 4,768 | 0.4% | 8.03B | 3 |
| 128 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 369 | +11 | 42,288 | 0.3% | 11.17B | 1 |
| 129 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 337 | -142 | 3,322 | 0.3% | 31.59B | 6 |
| 130 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 327 | +7 | 112,784 | 0.2% | 7.29B | 2 |
| 131 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 317 | +6 | 22,469 | 0.3% | 9.24B | 2 |
| 132 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 306 | -1 | 3,201 | 0.3% | 40.43B | 2 |
| 133 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 294 | -5 | 70,838 | 0.2% | 8.03B | 3 |
| 134 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 286 | +17 | 12,509 | 0.3% | 27.23B | 2 |
| 135 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 282 | -7 | 233,874 | 0.1% | — | 2 |
| 136 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 276 | +6 | 16,922 | 0.2% | 7.29B | 2 |
| 137 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 232 | -6 | 322,507 | 0.1% | 7.24B | 2 |
| 138 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 227 | +32 | 2,953 | 0.2% | 3.02B | 1 |
| 139 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 224 | -6 | 107,497 | 0.1% | — | 3 |
| 140 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 216 | +4 | 44,881 | 0.1% | 7.70B | 5 |
| 141 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 210 | +1 | 39,653 | 0.2% | 7.48B | 2 |
| 142 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 208 | -1 | 12,926 | 0.2% | 70.55B | 2 |
| 143 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 175 | +5 | 1,932 | 0.2% | — | 1 |
| 144 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 158 | -1 | 28,591 | 0.1% | 46.70B | 6 |
| 145 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 154 | -7 | 4,583 | 0.1% | — | 1 |
| 146 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 148 | -2 | 1,874 | 0.1% | 852,480 | 2 |
| 147 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 144 | -3 | 29,943 | 0.1% | 1.01B | 1 |
| 148 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 138 | -14 | 214 | 0.1% | 3.89B | 1 |
| 149 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 130 | 0 | 1,480 | 0.1% | 1.62B | 1 |
| 150 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 126 | +5 | 5,306 | 0.1% | 437.8M | 1 |
| 151 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 124 | +3 | 528 | 0.1% | 437.8M | 1 |
| 152 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 122 | +34 | 7,588 | 0.1% | 31.58B | 6 |
| 153 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 121 | -7 | 78,715 | 0.1% | — | 1 |
| 154 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 121 | +3 | 2,961 | 0.1% | 4.02B | 2 |
| 155 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 121 | 0 | 111,767 | 0.1% | 7.54B | 3 |
| 156 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 119 | -5 | 19,835 | 0.1% | 68.98B | 2 |
| 157 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 112 | -2 | 38,835 | 0.1% | 70.55B | 3 |
| 158 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 108 | -2 | 1,218 | 0.1% | 380.0M | 1 |
| 159 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 101 | +12 | 3,108 | 0.1% | 2.06B | 1 |
| 160 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 100 | -2 | 4,736 | 0.1% | — | 1 |
| 161 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 99 | +2 | 1,004 | 0.1% | 7.24B | 1 |
| 162 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 89 | -6 | 1,680 | 0.1% | 1.64B | 1 |
| 163 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 88 | -3 | 1,444 | 0.1% | 9.66B | 1 |
| 164 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 84 | -9 | 2,656 | 0.1% | — | 1 |
| 165 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 83 | +2 | 5,587 | 0.1% | — | 1 |
| 166 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 83 | -6 | 5,154 | 0.1% | 70.55B | 3 |
| 167 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 79 | -5 | 14,856 | 0.1% | 1.35B | 1 |
| 168 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 77 | -2 | 309 | 0.1% | 437.8M | 1 |
| 169 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 76 | +1 | 243 | 0.1% | 437.8M | 1 |
| 170 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 73 | -55 | 306,790 | 0.0% | 1.47B | 4 |
| 171 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 73 | 0 | 528 | 0.1% | 9.66B | 1 |
| 172 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 65 | -1 | 1,168 | 0.1% | 3.02B | 1 |
| 173 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 64 | +3 | 131 | 0.1% | 4.33B | 1 |
| 174 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 63 | +2 | 344 | 0.1% | 437.8M | 1 |
| 175 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 62 | -2 | 2,128 | 0.1% | 8.90B | 1 |
| 176 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 55 | +6 | 1,373 | 0.1% | 560.9M | 1 |
| 177 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 53 | -3 | 924 | 0.1% | — | 1 |
| 178 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 51 | -5 | 660 | 0.1% | 6.25B | 2 |
| 179 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 48 | 0 | 547,909 | 0.0% | 23.85B | 1 |
| 180 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 47 | -2 | 142,012 | 0.0% | 20.92B | 5 |
| 181 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 38 | -3 | 408 | 0.0% | 12.25B | 1 |
| 182 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 38 | +1 | 3,739 | 0.0% | 8.19B | 1 |
| 183 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 35 | -1 | 1,486 | 0.0% | 8.03B | 1 |
| 184 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 27 | -55 | 225 | 0.0% | 4.55B | 1 |
| 185 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 26 | 0 | 171 | 0.0% | 7.24B | 1 |
| 186 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 24 | -2 | 618 | 0.0% | 1.35B | 1 |
| 187 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 8 | 0 | 893,762 | 0.0% | 186.1M | 4 |
| 188 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 7 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 189 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 5 | 0 | 6,176 | 0.0% | 12.25B | 3 |
| 190 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 4 | +2 | 1,513 | 0.0% | 31.58B | 2 |
| 191 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 3 | 0 | 2,175 | 0.0% | 47.00B | 2 |
| 192 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 193 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 194 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 195 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 68,906 | 0.0% | 7.11B | 1 |
| 196 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |
| 197 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 198 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,258,442 | 305,990,547 | 27 | 2.0% |
| 2 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 226,889 | 6,636,046 | 14 | 3.4% |
| 3 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 211,315 | 608,723 | 7 | 29.8% |
| 4 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 108,307 | 220,845 | 2 | 33.8% |
| 5 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 72,308 | 2,738,779 | 18 | 2.5% |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 68,043 | 6,144,300 | 7 | 1.1% |
| 7 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 56,349 | 80,770 | 4 | 31.2% |
| 8 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 41,741 | 1,479,409 | 10 | 2.6% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,342 | 607,134 | 5 | 2.7% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 17,392 | 1,336,595 | 6 | 1.2% |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | BG | 16,992 | 581,824 | 13 | 2.5% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 10,960 | 379,266 | 13 | 2.3% |
| 13 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 10,231 | 458,406 | 6 | 1.8% |
| 14 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 6,707 | 83,411 | 4 | 3.7% |
| 15 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,821 | 164,200 | 5 | 2.2% |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,672 | 16,899 | 2 | 4.9% |
| 17 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,515 | 499,327 | 3 | 0.9% |
| 18 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,382 | 207,764 | 3 | 1.7% |
| 19 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 4,942 | 864,841 | 3 | 0.5% |
| 20 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 4,653 | 406,155 | 12 | 0.9% |
| 21 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,021 | 703,915 | 2 | 0.5% |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,824 | 665,338 | 2 | 0.5% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,264 | 109,020 | 2 | 1.6% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,677 | 2,166,914 | 9 | 0.1% |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,394 | 172,862 | 4 | 0.9% |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 1,838 | 1,164,546 | 4 | 0.1% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 684 | 94,340 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 172 | 727,399 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,166,868 | 62,194,715 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 207,636 | 474,358 | 9 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 129,398 | 4,318,177 | 11 |
| 4 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Kolibri-1 | 107,907 | 138,561 | 13 |
| 5 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 55,886 | 68,347 | 17 |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 28,360 | 4,715,601 | 20 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 26,076 | 753,878 | 21 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 16,460 | 260,000 | 26 |
| 9 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 6,317 | 60,056 | 44 |
| 10 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 6,071 | 82,775 | 45 |
| 11 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 350M v1.0 | 5,526 | 163,147 | 47 |
| 12 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | BgGPT Gemma 3 27B | 5,313 | 25,901 | 49 |
| 13 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 5,181 | 49,494 | 51 |
| 14 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 4,956 | 123,230 | 53 |
| 15 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,355 | 158,338 | 58 |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,892 | 5,610 | 62 |
| 17 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,789 | 381,408 | 64 |
| 18 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,865 | 72,421 | 73 |
| 19 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,765 | 104,888 | 74 |
| 20 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,441 | 97,280 | 77 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 2,059 | 82,632 | 82 |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,978 | 360,222 | 85 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,891 | 161,750 | 88 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,764 | 181,364 | 94 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,213 | 803,340 | 98 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,190 | 59,769 | 99 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 130 | 1,480 | 149 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 121 | 111,767 | 155 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 33.8% | 108,307 | 220,845 | 4 |
| 2 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 31.2% | 56,349 | 80,770 | 7 |
| 3 | [cjvt](https://huggingface.co/cjvt) | 29.8% | 211,315 | 608,723 | 3 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.9% | 5,672 | 16,899 | 16 |
| 5 | [openeurollm](https://huggingface.co/openeurollm) | 3.7% | 6,707 | 83,411 | 14 |
| 6 | [speakleash](https://huggingface.co/speakleash) | 3.4% | 226,889 | 6,636,046 | 2 |
| 7 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.7% | 19,342 | 607,134 | 9 |
| 8 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.6% | 41,741 | 1,479,409 | 8 |
| 9 | [utter-project](https://huggingface.co/utter-project) | 2.5% | 72,308 | 2,738,779 | 5 |
| 10 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.5% | 16,992 | 581,824 | 11 |
| 11 | [mii-llm](https://huggingface.co/mii-llm) | 2.3% | 10,960 | 379,266 | 12 |
| 12 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,821 | 164,200 | 15 |
| 13 | [mistralai](https://huggingface.co/mistralai) | 2.0% | 6,258,442 | 305,990,547 | 1 |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.8% | 10,231 | 458,406 | 13 |
| 15 | [ilsp](https://huggingface.co/ilsp) | 1.7% | 5,382 | 207,764 | 18 |
| 16 | [TildeAI](https://huggingface.co/TildeAI) | 1.6% | 3,264 | 109,020 | 23 |
| 17 | [PleIAs](https://huggingface.co/PleIAs) | 1.2% | 17,392 | 1,336,595 | 10 |
| 18 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.1% | 68,043 | 6,144,300 | 6 |
| 19 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.9% | 5,515 | 499,327 | 17 |
| 20 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.9% | 4,653 | 406,155 | 20 |
| 21 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,394 | 172,862 | 25 |
| 22 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 4,942 | 864,841 | 19 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,021 | 703,915 | 21 |
| 24 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,824 | 665,338 | 22 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 684 | 94,340 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.1% | 1,838 | 1,164,546 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,677 | 2,166,914 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 172 | 727,399 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
