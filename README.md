# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-11-24
- **Generated at:** 2026-11-24T17:16:22Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,068,664 | +4,371 | 61,291,957 | 3.4% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 968,089 | -20,430 | 67,236,922 | 1.4% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 671,477 | +11,523 | 4,773,831 | 13.8% | 13.95B | 6 |
| 4 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 521,404 | -15,317 | 46,681,667 | 1.1% | 7.24B | 2 |
| 5 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 334,688 | -1,161 | 32,948,816 | 1.0% | 46.70B | 2 |
| 6 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 301,566 | +30,604 | 6,818,025 | 4.4% | 4.68B | 1 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 272,913 | +956 | 2,647,587 | 9.9% | 8.92B | 6 |
| 8 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 224,166 | -1,819 | 383,610 | 46.4% | 12.77B | 4 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 211,761 | +2,870 | 5,993,380 | 3.5% | 3.85B | 7 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 161,429 | +4,487 | 5,093,320 | 3.1% | 24.01B | 2 |
| 11 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 136,158 | +277 | 4,308,006 | 3.1% | 11.34B | 11 |
| 12 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 109,954 | +1,034 | 5,688,870 | 1.9% | 24.01B | 1 |
| 13 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 103,750 | -3,702 | 4,705,783 | 2.2% | 8.05B | 2 |
| 14 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 103,669 | -1,756 | 16,710,965 | 0.6% | 12.25B | 3 |
| 15 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 95,671 | +1,080 | 7,755,866 | 1.2% | 23.57B | 2 |
| 16 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 63,566 | +459 | 8,624,043 | 0.7% | 8.02B | 1 |
| 17 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 43,623 | +31,642 | 69,873 | 25.7% | 78.10B | 4 |
| 18 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 41,856 | +557 | 11,311,417 | 0.4% | 140.63B | 2 |
| 19 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 35,652 | +57 | 759,117 | 4.1% | 119.40B | 3 |
| 20 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 33,946 | +877 | 744,137 | 4.0% | 7.77B | 5 |
| 21 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 24,107 | +617 | 24,228 | 19.4% | — | 2 |
| 22 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 20,325 | -2,212 | 808,897 | 2.2% | 23.57B | 2 |
| 23 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 18,962 | +443 | 378,428 | 4.0% | 24.01B | 2 |
| 24 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 17,531 | +16 | 807,357 | 1.9% | 11.25B | 10 |
| 25 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 17,092 | +3,525 | 29,176 | 13.2% | 31.59B | 6 |
| 26 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 15,340 | -632 | 950,817 | 1.5% | 1.66B | 1 |
| 27 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 15,283 | +895 | 253,795 | 4.3% | — | 1 |
| 28 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,666 | +90 | 1,127,391 | 1.2% | 127.70B | 2 |
| 29 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,557 | +48 | 4,949,849 | 0.3% | 122.61B | 1 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 13,405 | -305 | 753,155 | 1.6% | 8.90B | 5 |
| 31 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 13,053 | +2,285 | 13,053 | 11.5% | 11.17B | 8 |
| 32 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 11,442 | -228 | 502,666 | 1.9% | 9.15B | 1 |
| 33 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,642 | +54 | 528,785 | 1.7% | 7.24B | 8 |
| 34 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,877 | +540 | 265,892 | 2.7% | 4.76B | 8 |
| 35 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,462 | -21 | 5,394,658 | 0.2% | 22.25B | 1 |
| 36 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,022 | +275 | 91,791 | 4.7% | — | 5 |
| 37 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,439 | +307 | 146,149 | 3.4% | — | 2 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,461 | -211 | 25,673 | 5.9% | 3.83B | 5 |
| 39 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,374 | +79 | 164,476 | 2.8% | 9.15B | 1 |
| 40 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,318 | +70 | 1,000,844 | 0.7% | 24.26B | 1 |
| 41 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 6,939 | +15 | 58,945 | 4.4% | 8.03B | 7 |
| 42 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,911 | +92 | 607,516 | 1.0% | 22.64B | 1 |
| 43 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,672 | -102 | 19,046 | 5.6% | 1.51B | 6 |
| 44 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 6,204 | +1 | 121,569 | 2.8% | 8.42B | 7 |
| 45 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,081 | +308 | 31,831 | 4.6% | 22.64B | 1 |
| 46 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 6,060 | +8 | 155,003 | 2.4% | 2.25B | 7 |
| 47 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 5,946 | +412 | 67,146 | 3.6% | 1.60B | 9 |
| 48 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,830 | +106 | 554,035 | 0.9% | 70.60B | 2 |
| 49 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,767 | +7 | 140,082 | 2.4% | 2.89B | 1 |
| 50 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,647 | +6 | 161,083 | 2.2% | 351.6M | 1 |
| 51 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,549 | +96 | 25,668 | 4.4% | 572.6M | 5 |
| 52 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,399 | -1,073 | 37,641 | 3.9% | 72.01B | 4 |
| 53 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 5,006 | +106 | 40,443 | 3.6% | 56.7M | 1 |
| 54 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,766 | +78 | 46,985 | 3.2% | 13.29B | 3 |
| 55 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,416 | +16 | 156,693 | 1.7% | 7.24B | 4 |
| 56 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,359 | +191 | 142,458 | 1.8% | 7.40B | 3 |
| 57 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 4,103 | -36 | 379,937 | 0.9% | 7.24B | 8 |
| 58 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,093 | -8 | 126,243 | 1.8% | 8.54B | 2 |
| 59 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,044 | +37 | 12,972 | 3.6% | 40.43B | 2 |
| 60 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,010 | -11 | 132,923 | 1.7% | 7.48B | 10 |
| 61 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,823 | +37 | 56,001 | 2.5% | 7.77B | 3 |
| 62 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,711 | +45 | 42,616 | 2.6% | 2.61B | 3 |
| 63 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,523 | +22 | 13,965 | 3.1% | 9.15B | 1 |
| 64 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,522 | +109 | 4,190 | 3.4% | 3.93B | 2 |
| 65 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 3,492 | +74 | 79,580 | 1.9% | 9.09B | 1 |
| 66 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,464 | -26 | 5,048,807 | 0.1% | 122.61B | 1 |
| 67 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,441 | +11 | 23,421 | 2.8% | 27.43B | 3 |
| 68 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 3,260 | +11 | 97,683 | 1.6% | 2.89B | 1 |
| 69 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 2,930 | -24 | 171,330 | 1.1% | 11.17B | 16 |
| 70 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,877 | -9 | 96,557 | 1.5% | 8.03B | 10 |
| 71 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,816 | +10 | 71,318 | 1.6% | 14.08B | 1 |
| 72 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,789 | +27 | 87,312 | 1.5% | 9.15B | 1 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,754 | +2 | 90,184 | 1.4% | 2.22B | 1 |
| 74 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,661 | +394 | 103,936 | 1.3% | 30.68B | 1 |
| 75 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,563 | -32 | 21,881 | 2.1% | 12.19B | 2 |
| 76 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,319 | +293 | 421,123 | 0.4% | 353.4M | 1 |
| 77 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,253 | -187 | 23,965 | 1.8% | 4.30B | 2 |
| 78 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,164 | +289 | 402,507 | 0.4% | 3.21B | 1 |
| 79 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,147 | +280 | 417,645 | 0.4% | 1.20B | 1 |
| 80 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 2,105 | -7 | 52,942 | 1.4% | 9.24B | 4 |
| 81 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,093 | +4 | 81,862 | 1.2% | 7.45B | 1 |
| 82 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 2,038 | -17 | 359,481 | 0.4% | — | 3 |
| 83 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,032 | -6 | 455,186 | 0.4% | 40.43B | 1 |
| 84 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,996 | +6 | 109,379 | 1.0% | 7.45B | 1 |
| 85 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,990 | -3 | 161,042 | 0.8% | 1.10B | 1 |
| 86 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,903 | -1 | 187,760 | 0.7% | 6.74B | 1 |
| 87 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,895 | +4 | 304,430 | 0.5% | 6.74B | 2 |
| 88 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,881 | +1 | 35,991 | 1.4% | 22.64B | 1 |
| 89 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,872 | -110 | 231,443 | 0.6% | 35.13B | 4 |
| 90 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,832 | -2 | 148,470 | 0.7% | 13.02B | 1 |
| 91 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,824 | +53 | 10,849 | 1.6% | 9.82B | 1 |
| 92 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,787 | +14 | 180,703 | 0.6% | 12.25B | 6 |
| 93 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,546 | +3 | 55,529 | 1.0% | 7.24B | 5 |
| 94 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,469 | +8 | 54,246 | 1.0% | 7.24B | 1 |
| 95 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,460 | -27 | 802,930 | 0.2% | — | 3 |
| 96 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,281 | -46 | 41,336 | 0.9% | 70.55B | 3 |
| 97 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 1,242 | 0 | 157,791 | 0.5% | 23.57B | 2 |
| 98 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,236 | +10 | 45,197 | 0.9% | 12.25B | 3 |
| 99 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,182 | +52 | 59,367 | 0.7% | 1.35B | 3 |
| 100 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,176 | +35 | 175,734 | 0.4% | 11.51B | 9 |
| 101 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,101 | -66 | 57,226 | 0.7% | 7.55B | 1 |
| 102 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,090 | +136 | 1,970 | 1.1% | 9.15B | 2 |
| 103 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,082 | +27 | 15,481 | 0.9% | 4.33B | 3 |
| 104 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,045 | +85 | 97,239 | 0.5% | 1.35B | 8 |
| 105 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 973 | +15 | 671,793 | 0.1% | 7.45B | 2 |
| 106 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 966 | -4 | 9,989 | 0.9% | 4.30B | 3 |
| 107 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 886 | -1 | 219,500 | 0.3% | 12.19B | 3 |
| 108 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 854 | +24 | 2,015 | 0.8% | 608.3M | 1 |
| 109 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 838 | -180 | 45,572 | 0.6% | 12.19B | 2 |
| 110 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 830 | -86 | 32,088 | 0.6% | 33.12B | 1 |
| 111 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 811 | -16 | 233,777 | 0.2% | — | 2 |
| 112 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 806 | -4 | 24,401 | 0.6% | 11.17B | 5 |
| 113 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 783 | -241 | 9,684 | 0.7% | 28.84B | 3 |
| 114 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 691 | -10 | 112,663 | 0.3% | 7.29B | 2 |
| 115 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 688 | -28 | 82,207 | 0.4% | 7.04B | 4 |
| 116 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 673 | -20 | 8,691 | 0.6% | 9.57B | 1 |
| 117 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 665 | +9 | 32,145 | 0.5% | 11.17B | 5 |
| 118 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 649 | -39 | 21,063 | 0.5% | 3.20B | 2 |
| 119 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 648 | -12 | 34,909 | 0.5% | 14.03B | 1 |
| 120 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 633 | -6 | 17,292 | 0.5% | 1.54B | 4 |
| 121 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 583 | +15 | 28,143 | 0.5% | 9.24B | 2 |
| 122 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 540 | -16 | 3,940 | 0.5% | 30.68B | 1 |
| 123 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 538 | +7 | 1,834 | 0.5% | 852,480 | 2 |
| 124 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 463 | +5 | 463 | 0.5% | 9.09B | 1 |
| 125 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 456 | +282 | 3,292 | 0.4% | 31.59B | 6 |
| 126 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 436 | -7 | 22,329 | 0.4% | 9.24B | 2 |
| 127 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 423 | -14 | 5,877 | 0.4% | 11.51B | 5 |
| 128 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 410 | +6 | 38,197 | 0.3% | 27.23B | 3 |
| 129 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 410 | +7 | 4,646 | 0.4% | 8.03B | 3 |
| 130 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 387 | +3 | 387 | 0.4% | 9.09B | 1 |
| 131 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 347 | -2 | 12,361 | 0.3% | 27.23B | 2 |
| 132 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 342 | +5 | 70,759 | 0.2% | 8.03B | 3 |
| 133 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 339 | -7 | 22,369 | 0.3% | 2.61B | 2 |
| 134 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 265 | -10 | 107,425 | 0.1% | — | 3 |
| 135 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 246 | +7 | 33,045 | 0.2% | 40.43B | 2 |
| 136 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 246 | -3 | 1,432 | 0.2% | 1.62B | 1 |
| 137 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 230 | +10 | 42,080 | 0.2% | 11.17B | 1 |
| 138 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 212 | +5 | 29,913 | 0.2% | 1.01B | 1 |
| 139 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 199 | -5 | 322,408 | 0.0% | 7.24B | 2 |
| 140 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 195 | +9 | 16,780 | 0.2% | 7.29B | 2 |
| 141 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 189 | -4 | 39,541 | 0.1% | 7.48B | 2 |
| 142 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 173 | -2 | 28,549 | 0.1% | 46.70B | 6 |
| 143 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 170 | -3 | 44,779 | 0.1% | 7.70B | 5 |
| 144 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 162 | +14 | 2,819 | 0.2% | 3.02B | 1 |
| 145 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 159 | -7 | 19,796 | 0.1% | 68.98B | 2 |
| 146 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 157 | 0 | 209 | 0.2% | 4.55B | 1 |
| 147 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 148 | -5 | 78,664 | 0.1% | — | 1 |
| 148 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 144 | -6 | 1,654 | 0.1% | 1.64B | 1 |
| 149 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 142 | -41 | 2,904 | 0.1% | 4.02B | 2 |
| 150 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 139 | +11 | 12,824 | 0.1% | 70.55B | 2 |
| 151 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 138 | +7 | 157 | 0.1% | 3.89B | 1 |
| 152 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 135 | -4 | 4,512 | 0.1% | — | 1 |
| 153 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 134 | 0 | 306,790 | 0.0% | 1.47B | 4 |
| 154 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 128 | -2 | 2,984 | 0.1% | 40.43B | 2 |
| 155 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 124 | -6 | 5,266 | 0.1% | 437.8M | 1 |
| 156 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 114 | -4 | 2,633 | 0.1% | — | 1 |
| 157 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 111 | +3 | 5,134 | 0.1% | 70.55B | 3 |
| 158 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 110 | +85 | 111,753 | 0.1% | 7.54B | 3 |
| 159 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 107 | +6 | 1,858 | 0.1% | — | 1 |
| 160 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 107 | +2 | 38,808 | 0.1% | 70.55B | 3 |
| 161 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 102 | -4 | 3,070 | 0.1% | 2.06B | 1 |
| 162 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 101 | +10 | 494 | 0.1% | 437.8M | 1 |
| 163 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 99 | +17 | 1,418 | 0.1% | 9.66B | 1 |
| 164 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 95 | +13 | 7,525 | 0.1% | 31.59B | 6 |
| 165 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 94 | -7 | 2,114 | 0.1% | 8.90B | 1 |
| 166 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 89 | -4 | 1,174 | 0.1% | 380.0M | 1 |
| 167 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 88 | -2 | 14,831 | 0.1% | 1.35B | 1 |
| 168 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 87 | -1 | 5,558 | 0.1% | — | 1 |
| 169 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 78 | +3 | 231 | 0.1% | 437.8M | 1 |
| 170 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 77 | +1 | 293 | 0.1% | 437.8M | 1 |
| 171 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 74 | -3 | 4,683 | 0.1% | — | 1 |
| 172 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 72 | 0 | 127 | 0.1% | 4.33B | 1 |
| 173 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 65 | -1 | 508 | 0.1% | 9.66B | 1 |
| 174 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 61 | 0 | 332 | 0.1% | 437.8M | 1 |
| 175 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 51 | -2 | 902 | 0.1% | — | 1 |
| 176 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 47 | -10 | 1,343 | 0.0% | 560.9M | 1 |
| 177 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 45 | -1 | 638 | 0.0% | 6.25B | 2 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 43 | 0 | 547,904 | 0.0% | 23.85B | 1 |
| 179 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 43 | -1 | 3,728 | 0.0% | 8.19B | 1 |
| 180 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 42 | +1 | 1,475 | 0.0% | 8.03B | 1 |
| 181 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 42 | -2 | 1,138 | 0.0% | 3.02B | 1 |
| 182 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 41 | -1 | 65 | 0.0% | 9.10B | 1 |
| 183 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 35 | +4 | 932 | 0.0% | 7.24B | 1 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 32 | 0 | 163 | 0.0% | 7.24B | 1 |
| 185 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 30 | -1 | 613 | 0.0% | 1.35B | 1 |
| 186 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 27 | +1 | 391 | 0.0% | 12.25B | 1 |
| 187 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 26 | 0 | 141,987 | 0.0% | 20.92B | 5 |
| 188 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 10 | 0 | 893,762 | 0.0% | 186.1M | 4 |
| 189 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 7 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 190 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 6 | 0 | 1,509 | 0.0% | 31.58B | 2 |
| 191 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 5 | -4 | 6,176 | 0.0% | 12.25B | 3 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,094,058 | 303,469,128 | 27 | 2.0% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 228,608 | 516,796 | 7 | 37.1% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 203,447 | 6,574,729 | 13 | 3.0% |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 148,066 | 6,121,001 | 7 | 2.4% |
| 5 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 76,682 | 2,713,232 | 18 | 2.7% |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 50,461 | 1,465,808 | 10 | 3.2% |
| 7 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 44,311 | 152,080 | 2 | 17.6% |
| 8 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 20,078 | 599,779 | 5 | 2.9% |
| 9 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 17,649 | 41,502 | 4 | 12.5% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 17,256 | 1,330,718 | 6 | 1.2% |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | BG | 14,437 | 574,149 | 13 | 2.1% |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 12,671 | 455,947 | 6 | 2.3% |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,353 | 375,185 | 13 | 2.4% |
| 14 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,563 | 205,889 | 3 | 2.1% |
| 15 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,937 | 161,995 | 5 | 2.3% |
| 16 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,725 | 497,272 | 3 | 1.0% |
| 17 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,346 | 15,039 | 2 | 4.6% |
| 18 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 5,345 | 404,651 | 12 | 1.1% |
| 19 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 5,062 | 863,034 | 3 | 0.5% |
| 20 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 4,383 | 80,495 | 4 | 2.4% |
| 21 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,302 | 702,345 | 2 | 0.5% |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,933 | 663,911 | 2 | 0.5% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,201 | 107,876 | 2 | 1.5% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 3,093 | 2,166,094 | 9 | 0.1% |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 2,695 | 1,163,928 | 4 | 0.2% |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,345 | 172,050 | 4 | 0.9% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 839 | 94,067 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 156 | 727,380 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,068,664 | 61,291,957 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 224,166 | 383,610 | 8 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 136,158 | 4,308,006 | 11 |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 103,750 | 4,705,783 | 13 |
| 5 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Kolibri-1 | 43,623 | 69,873 | 17 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 33,946 | 744,137 | 20 |
| 7 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 17,092 | 29,176 | 25 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B-Instruct | 15,340 | 950,817 | 26 |
| 9 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 6,939 | 58,945 | 41 |
| 10 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 6,204 | 121,569 | 44 |
| 11 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,767 | 140,082 | 49 |
| 12 | [PleIAs](https://huggingface.co/PleIAs) | Monad | 5,006 | 40,443 | 53 |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,416 | 156,693 | 55 |
| 14 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 4,103 | 379,937 | 57 |
| 15 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,522 | 4,190 | 64 |
| 16 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 3,492 | 79,580 | 65 |
| 17 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | BgGPT Gemma 3 27B | 3,441 | 23,421 | 67 |
| 18 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,877 | 96,557 | 70 |
| 19 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,816 | 71,318 | 71 |
| 20 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,661 | 103,936 | 74 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 2,093 | 81,862 | 81 |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 2,038 | 359,481 | 82 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,990 | 161,042 | 85 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,787 | 180,703 | 92 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,460 | 802,930 | 95 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,182 | 59,367 | 99 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 246 | 1,432 | 136 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 110 | 111,753 | 158 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [cjvt](https://huggingface.co/cjvt) | 37.1% | 228,608 | 516,796 | 2 |
| 2 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 17.6% | 44,311 | 152,080 | 7 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 12.5% | 17,649 | 41,502 | 9 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.6% | 5,346 | 15,039 | 17 |
| 5 | [BSC-LT](https://huggingface.co/BSC-LT) | 3.2% | 50,461 | 1,465,808 | 6 |
| 6 | [speakleash](https://huggingface.co/speakleash) | 3.0% | 203,447 | 6,574,729 | 3 |
| 7 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.9% | 20,078 | 599,779 | 8 |
| 8 | [utter-project](https://huggingface.co/utter-project) | 2.7% | 76,682 | 2,713,232 | 5 |
| 9 | [openeurollm](https://huggingface.co/openeurollm) | 2.4% | 4,383 | 80,495 | 20 |
| 10 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,353 | 375,185 | 13 |
| 11 | [swiss-ai](https://huggingface.co/swiss-ai) | 2.4% | 148,066 | 6,121,001 | 4 |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | 2.3% | 12,671 | 455,947 | 12 |
| 13 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.3% | 5,937 | 161,995 | 15 |
| 14 | [ilsp](https://huggingface.co/ilsp) | 2.1% | 6,563 | 205,889 | 14 |
| 15 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.1% | 14,437 | 574,149 | 11 |
| 16 | [mistralai](https://huggingface.co/mistralai) | 2.0% | 6,094,058 | 303,469,128 | 1 |
| 17 | [TildeAI](https://huggingface.co/TildeAI) | 1.5% | 3,201 | 107,876 | 23 |
| 18 | [PleIAs](https://huggingface.co/PleIAs) | 1.2% | 17,256 | 1,330,718 | 10 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1.1% | 5,345 | 404,651 | 18 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 1.0% | 5,725 | 497,272 | 16 |
| 21 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,345 | 172,050 | 26 |
| 22 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,302 | 702,345 | 21 |
| 23 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 5,062 | 863,034 | 19 |
| 24 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,933 | 663,911 | 22 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 839 | 94,067 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.2% | 2,695 | 1,163,928 | 25 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 3,093 | 2,166,094 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 156 | 727,380 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
