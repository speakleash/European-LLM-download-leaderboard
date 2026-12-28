# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-28
- **Generated at:** 2026-12-28T15:59:52Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,250,731 | -50,900 | 63,910,054 | 3.5% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 805,104 | -7,747 | 68,157,021 | 1.2% | 7.24B | 1 |
| 3 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 779,532 | +3,818 | 807,525 | 85.9% | — | 2 |
| 4 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 613,345 | -3,267 | 5,503,596 | 10.9% | 13.95B | 6 |
| 5 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 298,256 | +7,273 | 2,981,816 | 9.7% | 8.92B | 6 |
| 6 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 294,126 | +5,037 | 6,330,684 | 4.6% | 3.85B | 7 |
| 7 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 293,016 | +640 | 8,930,849 | 3.2% | 8.02B | 1 |
| 8 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 288,593 | -1,229 | 33,292,943 | 0.9% | 46.70B | 2 |
| 9 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 284,550 | -36,076 | 7,252,396 | 3.9% | 4.68B | 1 |
| 10 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 264,562 | -2,048 | 47,026,477 | 0.6% | 7.24B | 2 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 183,869 | +423 | 5,310,138 | 3.4% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 149,841 | -894 | 575,914 | 22.2% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 103,702 | +102 | 150,413 | 41.4% | 31.59B | 6 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 88,168 | +778 | 7,858,685 | 1.1% | 23.57B | 2 |
| 15 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 82,318 | -245 | 5,785,076 | 1.4% | 24.01B | 1 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 75,469 | -780 | 16,798,631 | 0.4% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 50,007 | +59 | 813,201 | 5.5% | 119.40B | 3 |
| 18 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 47,463 | +2,293 | 49,491 | 31.7% | 11.17B | 8 |
| 19 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 33,569 | +145 | 416,963 | 6.5% | 24.01B | 2 |
| 20 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 28,097 | +1,697 | 4,737,770 | 0.6% | 8.05B | 2 |
| 21 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 27,834 | -2,764 | 4,342,080 | 0.6% | 11.34B | 11 |
| 22 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 22,787 | -150 | 11,337,346 | 0.2% | 140.63B | 2 |
| 23 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 19,867 | +405 | 1,149,619 | 1.6% | 127.70B | 2 |
| 24 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,626 | +81 | 826,597 | 1.8% | 11.25B | 10 |
| 25 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 15,474 | +12,492 | 623,947 | 2.1% | 22.64B | 1 |
| 26 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 14,398 | -38 | 762,046 | 1.7% | 7.77B | 5 |
| 27 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,155 | +189 | 4,965,381 | 0.3% | 122.61B | 1 |
| 28 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,730 | +103 | 106,657 | 6.2% | — | 5 |
| 29 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 12,686 | +124 | 290,911 | 3.2% | 4.76B | 8 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 12,364 | -261 | 767,716 | 1.4% | 8.90B | 5 |
| 31 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,812 | +36 | 78,001 | 5.5% | 1.60B | 10 |
| 32 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,498 | -49 | 174,592 | 3.5% | 9.15B | 1 |
| 33 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 9,289 | +34 | 90,208 | 4.9% | 9.09B | 1 |
| 34 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,256 | +46 | 156,628 | 3.6% | — | 2 |
| 35 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 9,131 | +62 | 164,712 | 3.4% | 2.25B | 7 |
| 36 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 8,506 | -1,523 | 25,610 | 6.8% | 11.17B | 8 |
| 37 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,934 | -40 | 5,404,050 | 0.1% | 22.25B | 1 |
| 38 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,579 | +84 | 817,478 | 0.8% | 23.57B | 2 |
| 39 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,400 | +251 | 1,009,181 | 0.7% | 24.26B | 1 |
| 40 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,116 | -104 | 33,681 | 5.3% | 3.83B | 5 |
| 41 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 6,912 | +877 | 31,362 | 5.3% | 4.30B | 2 |
| 42 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,713 | +137 | 140,155 | 2.8% | 7.48B | 10 |
| 43 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 6,026 | +986 | 149,356 | 2.4% | 7.40B | 3 |
| 44 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,685 | -340 | 262,445 | 1.6% | — | 1 |
| 45 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,506 | +120 | 560,178 | 0.8% | 70.60B | 2 |
| 46 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,479 | -6 | 146,541 | 2.2% | 2.89B | 1 |
| 47 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,448 | +61 | 127,534 | 2.4% | 8.42B | 7 |
| 48 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,415 | -3 | 167,424 | 2.0% | 351.6M | 1 |
| 49 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,082 | +45 | 43,348 | 3.5% | 72.01B | 4 |
| 50 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 5,048 | 0 | 87,287 | 2.7% | 7.04B | 4 |
| 51 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 4,966 | -277 | 535,588 | 0.8% | 7.24B | 8 |
| 52 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 4,950 | +62 | 163,487 | 1.9% | 23.57B | 2 |
| 53 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,860 | -42 | 114,579 | 2.3% | 7.45B | 1 |
| 54 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 4,813 | -13 | 807,950 | 0.5% | — | 3 |
| 55 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,707 | +103 | 52,092 | 3.1% | 13.29B | 3 |
| 56 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,625 | -68 | 176,606 | 1.7% | 11.17B | 16 |
| 57 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,594 | +45 | 24,127 | 3.7% | 1.51B | 6 |
| 58 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,493 | +18 | 676,400 | 0.6% | 7.45B | 2 |
| 59 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,350 | -7 | 161,793 | 1.7% | 7.24B | 4 |
| 60 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 4,314 | +100 | 63,924 | 2.6% | 8.03B | 7 |
| 61 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 4,171 | +67 | 26,556 | 3.3% | 12.19B | 2 |
| 62 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,859 | -27 | 384,447 | 0.8% | 7.24B | 8 |
| 63 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,823 | -2 | 130,704 | 1.7% | 8.54B | 2 |
| 64 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,431 | +2 | 26,969 | 2.7% | 27.43B | 3 |
| 65 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,423 | +336 | 19,035 | 2.9% | 4.33B | 3 |
| 66 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,381 | +24 | 5,052,681 | 0.1% | 122.61B | 1 |
| 67 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,312 | -130 | 35,912 | 2.4% | 22.64B | 1 |
| 68 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,311 | -38 | 85,503 | 1.8% | 7.45B | 1 |
| 69 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,113 | +39 | 7,933 | 2.9% | 3.93B | 2 |
| 70 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,929 | -266 | 955,073 | 0.3% | 1.66B | 1 |
| 71 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,839 | -4 | 101,020 | 1.4% | 2.89B | 1 |
| 72 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,835 | +7 | 74,617 | 1.6% | 14.08B | 1 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,750 | -1 | 93,407 | 1.4% | 2.22B | 1 |
| 74 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,620 | -10 | 45,919 | 1.8% | 2.61B | 3 |
| 75 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,581 | -14 | 99,521 | 1.3% | 8.03B | 10 |
| 76 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,541 | +224 | 89,943 | 1.3% | 9.15B | 1 |
| 77 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,517 | +29 | 58,789 | 1.6% | 7.77B | 3 |
| 78 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,487 | -17 | 43,513 | 1.7% | 56.7M | 1 |
| 79 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,409 | +31 | 222,078 | 0.7% | 12.19B | 3 |
| 80 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,118 | +23 | 11,889 | 1.9% | 28.84B | 3 |
| 81 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,085 | -45 | 505,405 | 0.3% | 9.15B | 1 |
| 82 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 1,978 | +35 | 27,975 | 1.5% | 572.6M | 5 |
| 83 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,936 | +6 | 26,436 | 1.5% | 11.17B | 5 |
| 84 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,887 | +13 | 34,117 | 1.4% | 11.17B | 5 |
| 85 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,845 | +65 | 423,330 | 0.4% | 353.4M | 1 |
| 86 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,784 | -35 | 177,720 | 0.6% | 11.51B | 9 |
| 87 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,665 | -8 | 47,359 | 1.1% | 12.19B | 2 |
| 88 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 1,496 | -41 | 105,801 | 0.7% | 30.68B | 1 |
| 89 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,493 | -8 | 57,289 | 0.9% | 7.24B | 5 |
| 90 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,466 | +4 | 12,501 | 1.3% | 9.82B | 1 |
| 91 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,417 | +18 | 233,062 | 0.4% | 35.13B | 4 |
| 92 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,399 | -2 | 55,898 | 0.9% | 7.24B | 1 |
| 93 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,344 | +2 | 14,578 | 1.2% | 40.43B | 2 |
| 94 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,227 | +12 | 60,818 | 0.8% | 1.35B | 3 |
| 95 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,219 | +31 | 419,236 | 0.2% | 1.20B | 1 |
| 96 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,215 | -31 | 3,626 | 1.2% | 9.15B | 2 |
| 97 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,208 | -3 | 3,068 | 1.2% | 852,480 | 2 |
| 98 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,197 | +17 | 456,622 | 0.2% | 40.43B | 1 |
| 99 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,134 | +143 | 29,324 | 0.9% | 9.24B | 2 |
| 100 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,121 | +23 | 98,550 | 0.6% | 1.35B | 8 |
| 101 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,107 | +8 | 58,481 | 0.7% | 7.55B | 1 |
| 102 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,091 | +11 | 403,948 | 0.2% | 3.21B | 1 |
| 103 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,037 | +161 | 23,468 | 0.8% | 2.61B | 2 |
| 104 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 910 | +3 | 23,269 | 0.7% | 9.24B | 2 |
| 105 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 884 | +17 | 3,023 | 0.9% | 608.3M | 1 |
| 106 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 875 | -37 | 54,124 | 0.6% | 9.24B | 4 |
| 107 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 851 | -39 | 162,204 | 0.3% | 1.10B | 1 |
| 108 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 845 | -43 | 37,151 | 0.6% | 22.64B | 1 |
| 109 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 830 | +4 | 46,120 | 0.6% | 12.25B | 3 |
| 110 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 825 | +2 | 6,724 | 0.8% | 11.51B | 5 |
| 111 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 798 | -58 | 360,639 | 0.2% | — | 3 |
| 112 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 759 | -42 | 188,825 | 0.3% | 6.74B | 1 |
| 113 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 729 | -50 | 305,477 | 0.2% | 6.74B | 2 |
| 114 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 710 | -41 | 149,483 | 0.3% | 13.02B | 1 |
| 115 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 703 | -33 | 14,906 | 0.6% | 9.15B | 1 |
| 116 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 673 | -32 | 181,679 | 0.2% | 12.25B | 6 |
| 117 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 665 | +2 | 32,847 | 0.5% | 33.12B | 1 |
| 118 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 658 | +16 | 13,069 | 0.6% | 27.23B | 2 |
| 119 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 615 | +14 | 35,608 | 0.5% | 14.03B | 1 |
| 120 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 585 | +9 | 42,019 | 0.4% | 70.55B | 3 |
| 121 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 569 | +12 | 3,492 | 0.5% | 4.02B | 2 |
| 122 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 513 | -1 | 21,632 | 0.4% | 3.20B | 2 |
| 123 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 513 | +4 | 4,545 | 0.5% | 30.68B | 1 |
| 124 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 443 | -6 | 40,049 | 0.3% | 7.48B | 2 |
| 125 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 429 | -1 | 113,130 | 0.2% | 7.29B | 2 |
| 126 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 428 | -17 | 33,623 | 0.3% | 40.43B | 2 |
| 127 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 416 | -6 | 17,787 | 0.4% | 1.54B | 4 |
| 128 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 399 | +19 | 42,592 | 0.3% | 11.17B | 1 |
| 129 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 381 | -8 | 45,213 | 0.3% | 7.70B | 5 |
| 130 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 359 | -8 | 9,122 | 0.3% | 9.57B | 1 |
| 131 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 349 | -2 | 17,182 | 0.3% | 7.29B | 2 |
| 132 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 337 | +8 | 71,138 | 0.2% | 8.03B | 3 |
| 133 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 329 | -4 | 10,409 | 0.3% | 4.30B | 3 |
| 134 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 295 | -6 | 234,116 | 0.1% | — | 2 |
| 135 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 295 | 0 | 13,153 | 0.3% | 70.55B | 2 |
| 136 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 275 | -17 | 3,444 | 0.3% | 40.43B | 2 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 258 | -12 | 107,733 | 0.1% | — | 3 |
| 138 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 236 | +1 | 4,925 | 0.2% | 8.03B | 3 |
| 139 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 234 | +3 | 322,682 | 0.1% | 7.24B | 2 |
| 140 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 231 | +15 | 4,759 | 0.2% | — | 1 |
| 141 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 215 | -2 | 3,047 | 0.2% | 3.02B | 1 |
| 142 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 201 | +5 | 2,100 | 0.2% | — | 1 |
| 143 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 187 | +6 | 28,754 | 0.1% | 46.70B | 6 |
| 144 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 176 | -4 | 19,999 | 0.1% | 68.98B | 2 |
| 145 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 170 | +5 | 38,407 | 0.1% | 27.23B | 3 |
| 146 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 153 | +2 | 5,301 | 0.1% | 70.55B | 3 |
| 147 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 147 | +1 | 649 | 0.1% | 437.8M | 1 |
| 148 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 146 | +1 | 5,431 | 0.1% | 437.8M | 1 |
| 149 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 145 | +2 | 1,498 | 0.1% | 560.9M | 1 |
| 150 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 139 | -5 | 1,099 | 0.1% | 7.24B | 1 |
| 151 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 137 | 0 | 3,435 | 0.1% | 31.59B | 6 |
| 152 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 135 | +1 | 4,834 | 0.1% | — | 1 |
| 153 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 117 | -1 | 415 | 0.1% | 437.8M | 1 |
| 154 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 113 | -1 | 448 | 0.1% | 437.8M | 1 |
| 155 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 111 | +1 | 346 | 0.1% | 437.8M | 1 |
| 156 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 109 | +2 | 1,291 | 0.1% | 380.0M | 1 |
| 157 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 105 | 0 | 30,037 | 0.1% | 1.01B | 1 |
| 158 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 103 | -10 | 78,794 | 0.1% | — | 1 |
| 159 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 101 | -1 | 38,922 | 0.1% | 70.55B | 3 |
| 160 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 97 | -1 | 1,556 | 0.1% | 1.62B | 1 |
| 161 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 96 | +6 | 1,238 | 0.1% | 3.02B | 1 |
| 162 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 92 | -1 | 5,662 | 0.1% | — | 1 |
| 163 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 92 | +1 | 7,608 | 0.1% | 31.58B | 6 |
| 164 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 86 | +2 | 3,172 | 0.1% | 2.06B | 1 |
| 165 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 84 | -3 | 2,735 | 0.1% | — | 1 |
| 166 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 80 | -1 | 1,741 | 0.1% | 1.64B | 1 |
| 167 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 78 | 0 | 992 | 0.1% | — | 1 |
| 168 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 65 | -2 | 263 | 0.1% | 3.89B | 1 |
| 169 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 64 | +1 | 2,182 | 0.1% | 8.90B | 1 |
| 170 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 62 | -3 | 14,906 | 0.1% | 1.35B | 1 |
| 171 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 60 | +6 | 574 | 0.1% | 9.66B | 1 |
| 172 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 60 | +1 | 1,493 | 0.1% | 9.66B | 1 |
| 173 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 52 | 0 | 701 | 0.1% | 6.25B | 2 |
| 174 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 51 | -3 | 142,028 | 0.0% | 20.92B | 5 |
| 175 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 47 | +1 | 3,780 | 0.0% | 8.19B | 1 |
| 176 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 47 | +2 | 258 | 0.0% | 4.55B | 1 |
| 177 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 41 | +2 | 442 | 0.0% | 12.25B | 1 |
| 178 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 41 | 0 | 1,552 | 0.0% | 31.58B | 2 |
| 179 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 40 | 0 | 547,946 | 0.0% | 23.85B | 1 |
| 180 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 28 | 0 | 111,782 | 0.0% | 7.54B | 3 |
| 181 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 25 | +2 | 1,507 | 0.0% | 8.03B | 1 |
| 182 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 24 | -1 | 640 | 0.0% | 1.35B | 1 |
| 183 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 21 | 0 | 6,197 | 0.0% | 12.25B | 3 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 20 | -2 | 188 | 0.0% | 7.24B | 1 |
| 185 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 20 | 0 | 147 | 0.0% | 4.33B | 1 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,794,485 | 311,343,322 | 27 | 2.2% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 153,224 | 713,032 | 7 | 18.8% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 146,062 | 6,752,628 | 14 | 2.1% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 103,972 | 163,008 | 4 | 39.5% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 64,737 | 6,194,795 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 47,867 | 2,770,300 | 18 | 1.7% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 29,453 | 1,500,477 | 10 | 1.8% |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 28,646 | 604,690 | 13 | 4.1% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 20,848 | 624,062 | 5 | 2.9% |
| 10 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 12,664 | 876,482 | 3 | 1.3% |
| 11 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 12,233 | 1,345,142 | 6 | 0.8% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,449 | 388,475 | 13 | 2.3% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,289 | 90,208 | 4 | 4.9% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 8,703 | 465,941 | 6 | 1.5% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,272 | 212,796 | 3 | 2.0% |
| 16 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,717 | 168,692 | 5 | 2.1% |
| 17 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 5,542 | 1,169,798 | 4 | 0.4% |
| 18 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 5,048 | 87,287 | 2 | 2.7% |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,579 | 20,434 | 2 | 3.8% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,093 | 707,129 | 2 | 0.5% |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,228 | 408,547 | 12 | 0.6% |
| 22 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,781 | 2,169,276 | 9 | 0.1% |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,434 | 174,914 | 4 | 0.9% |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 2,320 | 500,512 | 3 | 0.4% |
| 25 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,009 | 110,346 | 2 | 1.0% |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 1,527 | 666,116 | 2 | 0.2% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 694 | 94,870 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 69 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,250,731 | 63,910,054 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 149,841 | 575,914 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 103,702 | 150,413 | 13 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.2 | 47,463 | 49,491 | 18 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 28,097 | 4,737,770 | 20 |
| 6 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-22B-Instruct (2512) | 15,474 | 623,947 | 25 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 14,398 | 762,046 | 26 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 9,289 | 90,208 | 33 |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 6,912 | 31,362 | 41 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 7B v1.0 | 6,026 | 149,356 | 43 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,448 | 127,534 | 47 |
| 12 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 5,048 | 87,287 | 50 |
| 13 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 4,860 | 114,579 | 53 |
| 14 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 4,813 | 807,950 | 54 |
| 15 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,707 | 52,092 | 55 |
| 16 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,350 | 161,793 | 59 |
| 17 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 4,314 | 63,924 | 60 |
| 18 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,859 | 384,447 | 62 |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,113 | 7,933 | 69 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,835 | 74,617 | 72 |
| 21 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,581 | 99,521 | 75 |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 1,496 | 105,801 | 88 |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,227 | 60,818 | 94 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 851 | 162,204 | 107 |
| 25 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2512) | 830 | 46,120 | 109 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 798 | 360,639 | 111 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 135 | 4,834 | 152 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Magistral 24B reasoning | 40 | 547,946 | 179 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 39.5% | 103,972 | 163,008 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 18.8% | 153,224 | 713,032 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 4.9% | 9,289 | 90,208 | 13 |
| 4 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 4.1% | 28,646 | 604,690 | 8 |
| 5 | [domyn](https://huggingface.co/domyn) | 3.8% | 4,579 | 20,434 | 19 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.9% | 20,848 | 624,062 | 9 |
| 7 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 2.7% | 5,048 | 87,287 | 18 |
| 8 | [mii-llm](https://huggingface.co/mii-llm) | 2.3% | 11,449 | 388,475 | 12 |
| 9 | [mistralai](https://huggingface.co/mistralai) | 2.2% | 6,794,485 | 311,343,322 | 1 |
| 10 | [speakleash](https://huggingface.co/speakleash) | 2.1% | 146,062 | 6,752,628 | 3 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.1% | 5,717 | 168,692 | 16 |
| 12 | [ilsp](https://huggingface.co/ilsp) | 2.0% | 6,272 | 212,796 | 15 |
| 13 | [BSC-LT](https://huggingface.co/BSC-LT) | 1.8% | 29,453 | 1,500,477 | 7 |
| 14 | [utter-project](https://huggingface.co/utter-project) | 1.7% | 47,867 | 2,770,300 | 6 |
| 15 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.5% | 8,703 | 465,941 | 14 |
| 16 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.3% | 12,664 | 876,482 | 10 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 64,737 | 6,194,795 | 5 |
| 18 | [TildeAI](https://huggingface.co/TildeAI) | 1.0% | 2,009 | 110,346 | 25 |
| 19 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,434 | 174,914 | 23 |
| 20 | [PleIAs](https://huggingface.co/PleIAs) | 0.8% | 12,233 | 1,345,142 | 11 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.6% | 3,228 | 408,547 | 21 |
| 22 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,093 | 707,129 | 20 |
| 23 | [LeoLM](https://huggingface.co/LeoLM) | 0.4% | 5,542 | 1,169,798 | 17 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.4% | 2,320 | 500,512 | 24 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 694 | 94,870 | 27 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.2% | 1,527 | 666,116 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,781 | 2,169,276 | 22 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 69 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
