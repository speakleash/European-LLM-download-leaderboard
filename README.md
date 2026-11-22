# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-11-22
- **Generated at:** 2026-11-22T14:24:45Z
- **Ranking metric:** `total_downloads_30d` (last 30 days, summed across official format variants)
- **Rows:** 197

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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,067,037 | +2,851 | 61,177,549 | 3.4% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 999,336 | -22,210 | 67,169,468 | 1.5% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 658,318 | -1,273 | 4,712,489 | 13.7% | 13.95B | 6 |
| 4 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 560,941 | +13,663 | 46,658,840 | 1.2% | 7.24B | 2 |
| 5 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 337,705 | -5,572 | 32,928,081 | 1.0% | 46.70B | 2 |
| 6 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 264,928 | -127 | 2,625,254 | 9.7% | 8.92B | 6 |
| 7 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 234,464 | +25,939 | 6,747,645 | 3.4% | 4.68B | 1 |
| 8 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 228,030 | -2,089 | 366,506 | 48.9% | 12.77B | 4 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 208,953 | -2,144 | 5,976,777 | 3.4% | 3.85B | 7 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 157,967 | -1,437 | 5,084,403 | 3.0% | 24.01B | 2 |
| 11 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 135,683 | -304 | 4,306,582 | 3.1% | 11.34B | 10 |
| 12 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 124,281 | -2,862 | 16,706,036 | 0.7% | 12.25B | 3 |
| 13 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 121,447 | -14,053 | 4,704,102 | 2.5% | 8.05B | 2 |
| 14 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 109,353 | -1,456 | 5,684,107 | 1.9% | 24.01B | 1 |
| 15 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 95,114 | -881 | 7,750,943 | 1.2% | 23.57B | 2 |
| 16 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 63,397 | +878 | 8,622,000 | 0.7% | 8.02B | 1 |
| 17 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 41,744 | -852 | 11,308,804 | 0.4% | 140.63B | 2 |
| 18 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 35,705 | -394 | 757,578 | 4.2% | 119.40B | 3 |
| 19 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 33,402 | -887 | 742,590 | 4.0% | 7.77B | 5 |
| 20 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 24,853 | -2,306 | 808,661 | 2.7% | 23.57B | 2 |
| 21 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 22,967 | +520 | 23,083 | 18.7% | — | 2 |
| 22 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 18,894 | -1,279 | 950,142 | 1.8% | 1.66B | 1 |
| 23 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 17,944 | +443 | 376,560 | 3.8% | 24.01B | 2 |
| 24 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 17,509 | -81 | 806,416 | 1.9% | 11.25B | 10 |
| 25 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 14,943 | -274 | 752,072 | 1.8% | 8.90B | 5 |
| 26 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,681 | -292 | 1,126,420 | 1.2% | 127.70B | 2 |
| 27 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,664 | -96 | 4,949,131 | 0.3% | 122.61B | 1 |
| 28 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 13,862 | +60 | 252,137 | 3.9% | — | 1 |
| 29 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 11,818 | -210 | 37,612 | 8.6% | 78.10B | 2 |
| 30 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 11,806 | +334 | 502,276 | 2.0% | 9.15B | 1 |
| 31 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,579 | -60 | 528,076 | 1.7% | 7.24B | 8 |
| 32 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 10,099 | +3,500 | 22,133 | 8.3% | 31.59B | 6 |
| 33 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 10,024 | +460 | 10,024 | 9.1% | 11.17B | 8 |
| 34 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,533 | +41 | 5,394,100 | 0.2% | 22.25B | 1 |
| 35 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,087 | +89 | 264,926 | 2.5% | 4.76B | 8 |
| 36 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,786 | -90 | 91,298 | 4.6% | — | 5 |
| 37 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,147 | -6 | 145,661 | 3.3% | — | 2 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,986 | -435 | 25,127 | 6.4% | 3.83B | 5 |
| 39 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,285 | +5 | 164,198 | 2.8% | 9.15B | 1 |
| 40 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,244 | -215 | 1,000,487 | 0.7% | 24.26B | 1 |
| 41 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,113 | -424 | 37,585 | 5.2% | 72.01B | 4 |
| 42 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 7,001 | +45 | 58,786 | 4.4% | 8.03B | 7 |
| 43 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,882 | +235 | 606,963 | 1.0% | 22.64B | 1 |
| 44 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,845 | -584 | 18,531 | 5.8% | 1.51B | 6 |
| 45 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 6,241 | -18 | 121,336 | 2.8% | 8.42B | 7 |
| 46 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 6,034 | -108 | 154,762 | 2.4% | 2.25B | 7 |
| 47 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,786 | -34 | 553,545 | 0.9% | 70.60B | 2 |
| 48 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,778 | -12 | 139,717 | 2.4% | 2.89B | 1 |
| 49 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,740 | +409 | 31,326 | 4.4% | 22.64B | 1 |
| 50 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,650 | 0 | 160,726 | 2.2% | 351.6M | 1 |
| 51 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 5,441 | -11 | 66,343 | 3.3% | 1.60B | 9 |
| 52 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,148 | -526 | 25,179 | 4.1% | 572.6M | 5 |
| 53 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,919 | -112 | 40,234 | 3.5% | 56.7M | 1 |
| 54 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,765 | -85 | 46,780 | 3.2% | 13.29B | 3 |
| 55 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,421 | +4 | 156,381 | 1.7% | 7.24B | 4 |
| 56 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 4,156 | +5 | 379,719 | 0.9% | 7.24B | 8 |
| 57 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,128 | -18 | 126,008 | 1.8% | 8.54B | 2 |
| 58 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,112 | -21 | 141,958 | 1.7% | 7.40B | 3 |
| 59 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,012 | +5 | 12,879 | 3.6% | 40.43B | 2 |
| 60 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,999 | +73 | 132,522 | 1.7% | 7.48B | 9 |
| 61 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,758 | -45 | 55,828 | 2.4% | 7.77B | 3 |
| 62 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,696 | +47 | 42,371 | 2.6% | 2.61B | 3 |
| 63 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,520 | -27 | 5,048,608 | 0.1% | 122.61B | 1 |
| 64 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,506 | +4 | 13,899 | 3.1% | 9.15B | 1 |
| 65 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,459 | +263 | 23,331 | 2.8% | 27.43B | 3 |
| 66 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,408 | -33 | 4,018 | 3.3% | 3.93B | 2 |
| 67 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 3,403 | +18 | 79,463 | 1.9% | 9.09B | 1 |
| 68 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 3,247 | +3 | 97,480 | 1.6% | 2.89B | 1 |
| 69 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 2,938 | -46 | 171,092 | 1.1% | 11.17B | 16 |
| 70 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,909 | -29 | 96,459 | 1.5% | 8.03B | 10 |
| 71 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,813 | +2 | 71,132 | 1.6% | 14.08B | 1 |
| 72 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,773 | -3 | 87,278 | 1.5% | 9.15B | 1 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,758 | +6 | 90,003 | 1.5% | 2.22B | 1 |
| 74 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,750 | -31 | 21,755 | 2.3% | 12.19B | 2 |
| 75 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,403 | +34 | 23,876 | 1.9% | 4.30B | 2 |
| 76 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,268 | -10 | 103,410 | 1.1% | 30.68B | 1 |
| 77 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 2,135 | -7 | 52,794 | 1.4% | 9.24B | 4 |
| 78 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,098 | -11 | 81,732 | 1.2% | 7.45B | 1 |
| 79 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 2,065 | -9 | 359,357 | 0.4% | — | 3 |
| 80 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 2,049 | -69 | 231,370 | 0.6% | 35.13B | 4 |
| 81 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,044 | 0 | 455,139 | 0.4% | 40.43B | 1 |
| 82 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 2,024 | -3 | 160,926 | 0.8% | 1.10B | 1 |
| 83 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,013 | +22 | 420,778 | 0.4% | 353.4M | 1 |
| 84 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,995 | -8 | 109,248 | 1.0% | 7.45B | 1 |
| 85 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,916 | -1 | 187,645 | 0.7% | 6.74B | 1 |
| 86 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,903 | -7 | 304,311 | 0.5% | 6.74B | 2 |
| 87 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,887 | -11 | 35,866 | 1.4% | 22.64B | 1 |
| 88 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,875 | +9 | 402,182 | 0.4% | 3.21B | 1 |
| 89 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,865 | 0 | 417,325 | 0.4% | 1.20B | 1 |
| 90 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,845 | -5 | 148,356 | 0.7% | 13.02B | 1 |
| 91 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,773 | +5 | 180,583 | 0.6% | 12.25B | 6 |
| 92 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,769 | +42 | 10,750 | 1.6% | 9.82B | 1 |
| 93 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,552 | +8 | 55,417 | 1.0% | 7.24B | 5 |
| 94 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,522 | -4 | 802,875 | 0.2% | — | 3 |
| 95 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,476 | +3 | 54,144 | 1.0% | 7.24B | 1 |
| 96 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 1,402 | +3 | 157,735 | 0.5% | 23.57B | 2 |
| 97 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,382 | -50 | 41,300 | 1.0% | 70.55B | 3 |
| 98 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,332 | -52 | 34,880 | 1.0% | 14.03B | 1 |
| 99 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,204 | -21 | 45,121 | 0.8% | 12.25B | 3 |
| 100 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,188 | -8 | 57,184 | 0.8% | 7.55B | 1 |
| 101 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,134 | -44 | 175,645 | 0.4% | 11.51B | 9 |
| 102 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,118 | +2 | 59,253 | 0.7% | 1.35B | 3 |
| 103 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,050 | +9 | 15,424 | 0.9% | 4.33B | 3 |
| 104 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,023 | -2 | 45,520 | 0.7% | 12.19B | 2 |
| 105 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,016 | +2 | 9,662 | 0.9% | 28.84B | 3 |
| 106 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,007 | -93 | 9,947 | 0.9% | 4.30B | 3 |
| 107 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 965 | -22 | 32,057 | 0.7% | 33.12B | 1 |
| 108 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 964 | -27 | 671,735 | 0.1% | 7.45B | 2 |
| 109 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 943 | -2 | 97,089 | 0.5% | 1.35B | 8 |
| 110 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 908 | +33 | 1,787 | 0.9% | 9.15B | 2 |
| 111 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 865 | -104 | 219,449 | 0.3% | 12.19B | 3 |
| 112 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 843 | -6 | 233,757 | 0.3% | — | 2 |
| 113 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 838 | -10 | 1,952 | 0.8% | 608.3M | 1 |
| 114 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 816 | -29 | 24,357 | 0.7% | 11.17B | 5 |
| 115 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 743 | -21 | 8,667 | 0.7% | 9.57B | 1 |
| 116 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 729 | -9 | 82,197 | 0.4% | 7.04B | 4 |
| 117 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 709 | +13 | 112,646 | 0.3% | 7.29B | 2 |
| 118 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 685 | +12 | 21,040 | 0.6% | 3.20B | 2 |
| 119 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 669 | -15 | 32,095 | 0.5% | 11.17B | 5 |
| 120 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 652 | -4 | 17,261 | 0.6% | 1.54B | 4 |
| 121 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 561 | -6 | 28,106 | 0.4% | 9.24B | 2 |
| 122 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 559 | -5 | 3,912 | 0.5% | 30.68B | 1 |
| 123 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 546 | +6 | 1,815 | 0.5% | 852,480 | 2 |
| 124 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 456 | +3 | 456 | 0.5% | 9.09B | 1 |
| 125 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 447 | -9 | 22,311 | 0.4% | 9.24B | 2 |
| 126 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 430 | -7 | 5,851 | 0.4% | 11.51B | 5 |
| 127 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 412 | -13 | 4,611 | 0.4% | 8.03B | 3 |
| 128 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 392 | -16 | 38,139 | 0.3% | 27.23B | 3 |
| 129 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 383 | +3 | 383 | 0.4% | 9.09B | 1 |
| 130 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 345 | +2 | 12,347 | 0.3% | 27.23B | 2 |
| 131 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 341 | +6 | 22,352 | 0.3% | 2.61B | 2 |
| 132 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 333 | +8 | 70,739 | 0.2% | 8.03B | 3 |
| 133 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 281 | +8 | 107,420 | 0.1% | — | 3 |
| 134 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 252 | +2 | 1,427 | 0.2% | 1.62B | 1 |
| 135 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 241 | +5 | 33,033 | 0.2% | 40.43B | 2 |
| 136 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 220 | -1 | 42,057 | 0.2% | 11.17B | 1 |
| 137 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 211 | -13 | 29,906 | 0.2% | 1.01B | 1 |
| 138 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 207 | -2 | 322,401 | 0.0% | 7.24B | 2 |
| 139 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 205 | 0 | 2,898 | 0.2% | 4.02B | 2 |
| 140 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 189 | +3 | 39,526 | 0.1% | 7.48B | 2 |
| 141 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 186 | -5 | 3,010 | 0.2% | 31.59B | 6 |
| 142 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 184 | +1 | 16,757 | 0.2% | 7.29B | 2 |
| 143 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 173 | +2 | 19,795 | 0.1% | 68.98B | 2 |
| 144 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 173 | +2 | 28,541 | 0.1% | 46.70B | 6 |
| 145 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 165 | +12 | 44,764 | 0.1% | 7.70B | 5 |
| 146 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 158 | 0 | 78,660 | 0.1% | — | 1 |
| 147 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 157 | -13 | 209 | 0.2% | 4.55B | 1 |
| 148 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 154 | 0 | 1,651 | 0.2% | 1.64B | 1 |
| 149 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 151 | +1 | 2,799 | 0.1% | 3.02B | 1 |
| 150 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 145 | -11 | 4,507 | 0.1% | — | 1 |
| 151 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 134 | 0 | 306,790 | 0.0% | 1.47B | 4 |
| 152 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 134 | +1 | 5,263 | 0.1% | 437.8M | 1 |
| 153 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 132 | -4 | 2,981 | 0.1% | 40.43B | 2 |
| 154 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 129 | +4 | 148 | 0.1% | 3.89B | 1 |
| 155 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 128 | -9 | 12,810 | 0.1% | 70.55B | 2 |
| 156 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 121 | +2 | 2,630 | 0.1% | — | 1 |
| 157 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 109 | -2 | 5,131 | 0.1% | 70.55B | 3 |
| 158 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 107 | +18 | 3,068 | 0.1% | 2.06B | 1 |
| 159 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 104 | -4 | 2,112 | 0.1% | 8.90B | 1 |
| 160 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 103 | +3 | 38,801 | 0.1% | 70.55B | 3 |
| 161 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 100 | +1 | 1,848 | 0.1% | — | 1 |
| 162 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 95 | +1 | 1,174 | 0.1% | 380.0M | 1 |
| 163 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 91 | -1 | 5,557 | 0.1% | — | 1 |
| 164 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 91 | +4 | 14,828 | 0.1% | 1.35B | 1 |
| 165 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 90 | -3 | 480 | 0.1% | 437.8M | 1 |
| 166 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 84 | -2 | 7,512 | 0.1% | 31.59B | 6 |
| 167 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 82 | +2 | 1,394 | 0.1% | 9.66B | 1 |
| 168 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 75 | +3 | 4,680 | 0.1% | — | 1 |
| 169 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 75 | 0 | 228 | 0.1% | 437.8M | 1 |
| 170 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 74 | 0 | 289 | 0.1% | 437.8M | 1 |
| 171 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 60 | -2 | 330 | 0.1% | 437.8M | 1 |
| 172 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 59 | -3 | 1,342 | 0.1% | 560.9M | 1 |
| 173 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 55 | +16 | 110 | 0.1% | 4.33B | 1 |
| 174 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 54 | +3 | 901 | 0.1% | — | 1 |
| 175 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 49 | +2 | 490 | 0.0% | 9.66B | 1 |
| 176 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 45 | +4 | 635 | 0.0% | 6.25B | 2 |
| 177 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 43 | +1 | 3,726 | 0.0% | 8.19B | 1 |
| 178 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 42 | 0 | 64 | 0.0% | 9.10B | 1 |
| 179 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 42 | +2 | 1,136 | 0.0% | 3.02B | 1 |
| 180 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 41 | +3 | 1,474 | 0.0% | 8.03B | 1 |
| 181 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 40 | +9 | 547,901 | 0.0% | 23.85B | 1 |
| 182 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 31 | +1 | 161 | 0.0% | 7.24B | 1 |
| 183 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 31 | +4 | 927 | 0.0% | 7.24B | 1 |
| 184 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 30 | 0 | 612 | 0.0% | 1.35B | 1 |
| 185 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 26 | 0 | 141,987 | 0.0% | 20.92B | 5 |
| 186 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 25 | 0 | 111,668 | 0.0% | 7.54B | 3 |
| 187 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 24 | +3 | 388 | 0.0% | 12.25B | 1 |
| 188 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 10 | 0 | 893,762 | 0.0% | 186.1M | 4 |
| 189 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 9 | 0 | 6,176 | 0.0% | 12.25B | 3 |
| 190 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 7 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 191 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 6 | 0 | 1,509 | 0.0% | 31.58B | 2 |
| 192 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 193 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 3 | 0 | 2,175 | 0.0% | 47.00B | 2 |
| 194 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 195 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 196 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 68,906 | 0.0% | 7.11B | 1 |
| 197 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,093,129 | 303,036,225 | 27 | 2.0% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 232,540 | 499,403 | 7 | 38.8% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 198,529 | 6,565,986 | 13 | 3.0% |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 169,268 | 6,116,141 | 7 | 2.7% |
| 5 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 78,534 | 2,708,427 | 18 | 2.8% |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 49,815 | 1,463,685 | 10 | 3.2% |
| 7 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,879 | 598,315 | 5 | 2.8% |
| 8 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 16,275 | 1,329,251 | 6 | 1.1% |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | BG | 15,153 | 573,536 | 13 | 2.2% |
| 10 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 13,917 | 455,577 | 6 | 2.5% |
| 11 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 12,547 | 119,809 | 2 | 5.7% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,424 | 374,421 | 13 | 2.4% |
| 13 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 10,375 | 34,164 | 4 | 7.7% |
| 14 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,595 | 205,626 | 3 | 2.2% |
| 15 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,912 | 161,602 | 5 | 2.3% |
| 16 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,785 | 496,927 | 3 | 1.0% |
| 17 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 5,316 | 404,322 | 12 | 1.1% |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,177 | 14,768 | 2 | 4.5% |
| 19 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 5,057 | 862,715 | 3 | 0.5% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,363 | 702,120 | 2 | 0.5% |
| 21 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 4,284 | 80,366 | 4 | 2.4% |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,968 | 663,668 | 2 | 0.5% |
| 23 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 3,121 | 2,165,991 | 9 | 0.1% |
| 24 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,827 | 107,322 | 2 | 1.4% |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 2,819 | 1,163,847 | 4 | 0.2% |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,182 | 171,782 | 4 | 0.8% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 879 | 94,050 | 7 | 0.5% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 68 | 727,292 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,067,037 | 61,177,549 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 228,030 | 366,506 | 8 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 135,683 | 4,306,582 | 11 |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 121,447 | 4,704,102 | 13 |
| 5 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 33,402 | 742,590 | 19 |
| 6 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B-Instruct | 18,894 | 950,142 | 22 |
| 7 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Kolibri-1 | 11,818 | 37,612 | 29 |
| 8 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 10,099 | 22,133 | 32 |
| 9 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 7,001 | 58,786 | 42 |
| 10 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 6,241 | 121,336 | 45 |
| 11 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,778 | 139,717 | 48 |
| 12 | [PleIAs](https://huggingface.co/PleIAs) | Monad | 4,919 | 40,234 | 53 |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,421 | 156,381 | 55 |
| 14 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 4,156 | 379,719 | 56 |
| 15 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | BgGPT Gemma 3 27B | 3,459 | 23,331 | 65 |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,408 | 4,018 | 66 |
| 17 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 3,403 | 79,463 | 67 |
| 18 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,909 | 96,459 | 70 |
| 19 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,813 | 71,132 | 71 |
| 20 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,268 | 103,410 | 76 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 2,098 | 81,732 | 78 |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 2,065 | 359,357 | 79 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 2,024 | 160,926 | 82 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,773 | 180,583 | 91 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,522 | 802,875 | 94 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,118 | 59,253 | 102 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 252 | 1,427 | 134 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Magistral 24B reasoning | 40 | 547,901 | 181 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [cjvt](https://huggingface.co/cjvt) | 38.8% | 232,540 | 499,403 | 2 |
| 2 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 7.7% | 10,375 | 34,164 | 13 |
| 3 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 5.7% | 12,547 | 119,809 | 11 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.5% | 5,177 | 14,768 | 18 |
| 5 | [BSC-LT](https://huggingface.co/BSC-LT) | 3.2% | 49,815 | 1,463,685 | 6 |
| 6 | [speakleash](https://huggingface.co/speakleash) | 3.0% | 198,529 | 6,565,986 | 3 |
| 7 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,879 | 598,315 | 7 |
| 8 | [utter-project](https://huggingface.co/utter-project) | 2.8% | 78,534 | 2,708,427 | 5 |
| 9 | [swiss-ai](https://huggingface.co/swiss-ai) | 2.7% | 169,268 | 6,116,141 | 4 |
| 10 | [LumiOpen](https://huggingface.co/LumiOpen) | 2.5% | 13,917 | 455,577 | 10 |
| 11 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,424 | 374,421 | 12 |
| 12 | [openeurollm](https://huggingface.co/openeurollm) | 2.4% | 4,284 | 80,366 | 21 |
| 13 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.3% | 5,912 | 161,602 | 15 |
| 14 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.2% | 15,153 | 573,536 | 9 |
| 15 | [ilsp](https://huggingface.co/ilsp) | 2.2% | 6,595 | 205,626 | 14 |
| 16 | [mistralai](https://huggingface.co/mistralai) | 2.0% | 6,093,129 | 303,036,225 | 1 |
| 17 | [TildeAI](https://huggingface.co/TildeAI) | 1.4% | 2,827 | 107,322 | 24 |
| 18 | [PleIAs](https://huggingface.co/PleIAs) | 1.1% | 16,275 | 1,329,251 | 8 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1.1% | 5,316 | 404,322 | 17 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 1.0% | 5,785 | 496,927 | 16 |
| 21 | [croissantllm](https://huggingface.co/croissantllm) | 0.8% | 2,182 | 171,782 | 26 |
| 22 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,363 | 702,120 | 20 |
| 23 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 5,057 | 862,715 | 19 |
| 24 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,968 | 663,668 | 22 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.5% | 879 | 94,050 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.2% | 2,819 | 1,163,847 | 25 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 3,121 | 2,165,991 | 23 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 68 | 727,292 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
