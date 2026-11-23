# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-11-23
- **Generated at:** 2026-11-23T17:44:44Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,064,293 | -2,744 | 61,231,497 | 3.4% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 988,519 | -10,817 | 67,201,468 | 1.5% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 659,954 | +1,636 | 4,738,866 | 13.6% | 13.95B | 6 |
| 4 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 536,721 | -24,220 | 46,670,103 | 1.1% | 7.24B | 2 |
| 5 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 335,849 | -1,856 | 32,937,740 | 1.0% | 46.70B | 2 |
| 6 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 271,957 | +7,029 | 2,640,314 | 9.9% | 8.92B | 6 |
| 7 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 270,962 | +36,498 | 6,785,529 | 3.9% | 4.68B | 1 |
| 8 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 225,985 | -2,045 | 375,148 | 47.6% | 12.77B | 4 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 208,891 | -62 | 5,983,260 | 3.4% | 3.85B | 7 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 156,942 | -1,025 | 5,086,461 | 3.0% | 24.01B | 2 |
| 11 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 135,881 | +198 | 4,307,259 | 3.1% | 11.34B | 11 |
| 12 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 108,920 | -433 | 5,686,004 | 1.9% | 24.01B | 1 |
| 13 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 107,452 | -13,995 | 4,704,647 | 2.2% | 8.05B | 2 |
| 14 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 105,425 | -18,856 | 16,708,076 | 0.6% | 12.25B | 3 |
| 15 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 94,591 | -523 | 7,752,664 | 1.2% | 23.57B | 2 |
| 16 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 63,107 | -290 | 8,622,686 | 0.7% | 8.02B | 1 |
| 17 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 41,299 | -445 | 11,309,832 | 0.4% | 140.63B | 2 |
| 18 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 35,595 | -110 | 758,297 | 4.1% | 119.40B | 3 |
| 19 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 33,069 | -333 | 742,841 | 3.9% | 7.77B | 5 |
| 20 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 23,490 | +523 | 23,609 | 19.0% | — | 2 |
| 21 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 22,537 | -2,316 | 808,787 | 2.5% | 23.57B | 2 |
| 22 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 18,519 | +575 | 377,520 | 3.9% | 24.01B | 2 |
| 23 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 17,515 | +6 | 806,910 | 1.9% | 11.25B | 10 |
| 24 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 15,972 | -2,922 | 950,397 | 1.5% | 1.66B | 1 |
| 25 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,576 | -105 | 1,126,904 | 1.2% | 127.70B | 2 |
| 26 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,509 | -155 | 4,949,427 | 0.3% | 122.61B | 1 |
| 27 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 14,388 | +526 | 252,787 | 4.1% | — | 1 |
| 28 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 13,710 | -1,233 | 752,755 | 1.6% | 8.90B | 5 |
| 29 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 13,567 | +3,468 | 25,601 | 10.8% | 31.59B | 6 |
| 30 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 11,981 | +163 | 38,072 | 8.7% | 78.10B | 4 |
| 31 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 11,670 | -136 | 502,472 | 1.9% | 9.15B | 1 |
| 32 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 10,768 | +744 | 10,768 | 9.7% | 11.17B | 8 |
| 33 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,588 | +9 | 528,437 | 1.7% | 7.24B | 8 |
| 34 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,483 | -50 | 5,394,389 | 0.2% | 22.25B | 1 |
| 35 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,337 | +250 | 265,268 | 2.6% | 4.76B | 8 |
| 36 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,747 | -39 | 91,391 | 4.6% | — | 5 |
| 37 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,132 | -15 | 145,756 | 3.3% | — | 2 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,672 | -314 | 25,434 | 6.1% | 3.83B | 5 |
| 39 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,295 | +10 | 164,318 | 2.8% | 9.15B | 1 |
| 40 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,248 | +4 | 1,000,633 | 0.7% | 24.26B | 1 |
| 41 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 6,924 | -77 | 58,835 | 4.4% | 8.03B | 7 |
| 42 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,819 | -63 | 607,069 | 1.0% | 22.64B | 1 |
| 43 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,774 | -71 | 18,806 | 5.7% | 1.51B | 6 |
| 44 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,472 | -641 | 37,593 | 4.7% | 72.01B | 4 |
| 45 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 6,203 | -38 | 121,439 | 2.8% | 8.42B | 7 |
| 46 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 6,052 | +18 | 154,907 | 2.4% | 2.25B | 7 |
| 47 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,773 | +33 | 31,439 | 4.4% | 22.64B | 1 |
| 48 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,760 | -18 | 139,902 | 2.4% | 2.89B | 1 |
| 49 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,724 | -62 | 553,725 | 0.9% | 70.60B | 2 |
| 50 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,641 | -9 | 160,903 | 2.2% | 351.6M | 1 |
| 51 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 5,534 | +93 | 66,560 | 3.3% | 1.60B | 9 |
| 52 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,453 | +305 | 25,524 | 4.3% | 572.6M | 5 |
| 53 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,900 | -19 | 40,278 | 3.5% | 56.7M | 1 |
| 54 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,688 | -77 | 46,818 | 3.2% | 13.29B | 3 |
| 55 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,400 | -21 | 156,536 | 1.7% | 7.24B | 4 |
| 56 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,168 | +56 | 142,154 | 1.7% | 7.40B | 3 |
| 57 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 4,139 | -17 | 379,824 | 0.9% | 7.24B | 8 |
| 58 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,101 | -27 | 126,120 | 1.8% | 8.54B | 2 |
| 59 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,021 | +22 | 132,786 | 1.7% | 7.48B | 10 |
| 60 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,007 | -5 | 12,901 | 3.5% | 40.43B | 2 |
| 61 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,786 | +28 | 55,922 | 2.4% | 7.77B | 3 |
| 62 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,666 | -30 | 42,463 | 2.6% | 2.61B | 3 |
| 63 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,501 | -5 | 13,924 | 3.1% | 9.15B | 1 |
| 64 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,490 | -30 | 5,048,715 | 0.1% | 122.61B | 1 |
| 65 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,430 | -29 | 23,365 | 2.8% | 27.43B | 3 |
| 66 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 3,418 | +15 | 79,492 | 1.9% | 9.09B | 1 |
| 67 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,413 | +5 | 4,063 | 3.3% | 3.93B | 2 |
| 68 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 3,249 | +2 | 97,582 | 1.6% | 2.89B | 1 |
| 69 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 2,954 | +16 | 171,247 | 1.1% | 11.17B | 16 |
| 70 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,886 | -23 | 96,500 | 1.5% | 8.03B | 10 |
| 71 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,806 | -7 | 71,218 | 1.6% | 14.08B | 1 |
| 72 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,762 | -11 | 87,281 | 1.5% | 9.15B | 1 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,752 | -6 | 90,091 | 1.4% | 2.22B | 1 |
| 74 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,595 | -155 | 21,784 | 2.1% | 12.19B | 2 |
| 75 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,440 | +37 | 23,935 | 2.0% | 4.30B | 2 |
| 76 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,267 | -1 | 103,478 | 1.1% | 30.68B | 1 |
| 77 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 2,112 | -23 | 52,871 | 1.4% | 9.24B | 4 |
| 78 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,089 | -9 | 81,794 | 1.1% | 7.45B | 1 |
| 79 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 2,055 | -10 | 359,416 | 0.4% | — | 3 |
| 80 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,038 | -6 | 455,163 | 0.4% | 40.43B | 1 |
| 81 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,026 | +13 | 420,810 | 0.4% | 353.4M | 1 |
| 82 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,993 | -31 | 160,979 | 0.8% | 1.10B | 1 |
| 83 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,990 | -5 | 109,312 | 1.0% | 7.45B | 1 |
| 84 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,982 | -67 | 231,409 | 0.6% | 35.13B | 4 |
| 85 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,904 | -12 | 187,700 | 0.7% | 6.74B | 1 |
| 86 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,891 | -12 | 304,368 | 0.5% | 6.74B | 2 |
| 87 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,880 | -7 | 35,922 | 1.4% | 22.64B | 1 |
| 88 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,875 | 0 | 402,199 | 0.4% | 3.21B | 1 |
| 89 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,867 | +2 | 417,348 | 0.4% | 1.20B | 1 |
| 90 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,834 | -11 | 148,411 | 0.7% | 13.02B | 1 |
| 91 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,773 | 0 | 180,645 | 0.6% | 12.25B | 6 |
| 92 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,771 | +2 | 10,776 | 1.6% | 9.82B | 1 |
| 93 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,543 | -9 | 55,474 | 1.0% | 7.24B | 5 |
| 94 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,487 | -35 | 802,902 | 0.2% | — | 3 |
| 95 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,461 | -15 | 54,192 | 0.9% | 7.24B | 1 |
| 96 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,327 | -55 | 41,319 | 0.9% | 70.55B | 3 |
| 97 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 1,242 | -160 | 157,763 | 0.5% | 23.57B | 2 |
| 98 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,226 | +22 | 45,165 | 0.8% | 12.25B | 3 |
| 99 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,167 | -21 | 57,209 | 0.7% | 7.55B | 1 |
| 100 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,141 | +7 | 175,675 | 0.4% | 11.51B | 9 |
| 101 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,130 | +12 | 59,289 | 0.7% | 1.35B | 3 |
| 102 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,055 | +5 | 15,446 | 0.9% | 4.33B | 3 |
| 103 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,024 | +8 | 9,677 | 0.9% | 28.84B | 3 |
| 104 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,018 | -5 | 45,545 | 0.7% | 12.19B | 2 |
| 105 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 970 | -37 | 9,967 | 0.9% | 4.30B | 3 |
| 106 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 960 | +17 | 97,133 | 0.5% | 1.35B | 8 |
| 107 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 958 | -6 | 671,759 | 0.1% | 7.45B | 2 |
| 108 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 954 | +46 | 1,834 | 0.9% | 9.15B | 2 |
| 109 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 916 | -49 | 32,071 | 0.7% | 33.12B | 1 |
| 110 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 887 | +22 | 219,482 | 0.3% | 12.19B | 3 |
| 111 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 830 | -8 | 1,971 | 0.8% | 608.3M | 1 |
| 112 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 827 | -16 | 233,757 | 0.2% | — | 2 |
| 113 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 810 | -6 | 24,388 | 0.7% | 11.17B | 5 |
| 114 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 716 | -13 | 82,201 | 0.4% | 7.04B | 4 |
| 115 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 701 | -8 | 112,659 | 0.3% | 7.29B | 2 |
| 116 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 693 | -50 | 8,679 | 0.6% | 9.57B | 1 |
| 117 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 688 | +3 | 21,050 | 0.6% | 3.20B | 2 |
| 118 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 660 | -672 | 34,895 | 0.5% | 14.03B | 1 |
| 119 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 656 | -13 | 32,121 | 0.5% | 11.17B | 5 |
| 120 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 639 | -13 | 17,275 | 0.5% | 1.54B | 4 |
| 121 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 568 | +7 | 28,124 | 0.4% | 9.24B | 2 |
| 122 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 556 | -3 | 3,925 | 0.5% | 30.68B | 1 |
| 123 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 531 | -15 | 1,823 | 0.5% | 852,480 | 2 |
| 124 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 458 | +2 | 458 | 0.5% | 9.09B | 1 |
| 125 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 443 | -4 | 22,320 | 0.4% | 9.24B | 2 |
| 126 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 437 | +7 | 5,866 | 0.4% | 11.51B | 5 |
| 127 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 404 | +12 | 38,156 | 0.3% | 27.23B | 3 |
| 128 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 403 | -9 | 4,624 | 0.4% | 8.03B | 3 |
| 129 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 384 | +1 | 384 | 0.4% | 9.09B | 1 |
| 130 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 349 | +4 | 12,356 | 0.3% | 27.23B | 2 |
| 131 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 346 | +5 | 22,365 | 0.3% | 2.61B | 2 |
| 132 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 337 | +4 | 70,750 | 0.2% | 8.03B | 3 |
| 133 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 275 | -6 | 107,423 | 0.1% | — | 3 |
| 134 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 249 | -3 | 1,428 | 0.2% | 1.62B | 1 |
| 135 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 239 | -2 | 33,036 | 0.2% | 40.43B | 2 |
| 136 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 220 | 0 | 42,065 | 0.2% | 11.17B | 1 |
| 137 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 207 | -4 | 29,908 | 0.2% | 1.01B | 1 |
| 138 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 204 | -3 | 322,407 | 0.0% | 7.24B | 2 |
| 139 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 193 | +4 | 39,539 | 0.1% | 7.48B | 2 |
| 140 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 186 | +2 | 16,770 | 0.2% | 7.29B | 2 |
| 141 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 183 | -22 | 2,899 | 0.2% | 4.02B | 2 |
| 142 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 175 | +2 | 28,545 | 0.1% | 46.70B | 6 |
| 143 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 174 | -12 | 3,010 | 0.2% | 31.59B | 6 |
| 144 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 173 | +8 | 44,773 | 0.1% | 7.70B | 5 |
| 145 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 166 | -7 | 19,796 | 0.1% | 68.98B | 2 |
| 146 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 157 | 0 | 209 | 0.2% | 4.55B | 1 |
| 147 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 153 | -5 | 78,660 | 0.1% | — | 1 |
| 148 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 150 | -4 | 1,651 | 0.1% | 1.64B | 1 |
| 149 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 148 | -3 | 2,800 | 0.1% | 3.02B | 1 |
| 150 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 139 | -6 | 4,509 | 0.1% | — | 1 |
| 151 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 134 | 0 | 306,790 | 0.0% | 1.47B | 4 |
| 152 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 131 | +2 | 150 | 0.1% | 3.89B | 1 |
| 153 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 130 | -2 | 2,983 | 0.1% | 40.43B | 2 |
| 154 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 130 | -4 | 5,263 | 0.1% | 437.8M | 1 |
| 155 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 128 | 0 | 12,813 | 0.1% | 70.55B | 2 |
| 156 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 118 | -3 | 2,631 | 0.1% | — | 1 |
| 157 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 108 | -1 | 5,131 | 0.1% | 70.55B | 3 |
| 158 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 106 | -1 | 3,069 | 0.1% | 2.06B | 1 |
| 159 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 105 | +2 | 38,805 | 0.1% | 70.55B | 3 |
| 160 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 101 | +1 | 1,850 | 0.1% | — | 1 |
| 161 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 101 | -3 | 2,114 | 0.1% | 8.90B | 1 |
| 162 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 93 | -2 | 1,174 | 0.1% | 380.0M | 1 |
| 163 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 91 | +1 | 482 | 0.1% | 437.8M | 1 |
| 164 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 90 | -1 | 14,830 | 0.1% | 1.35B | 1 |
| 165 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 88 | -3 | 5,557 | 0.1% | — | 1 |
| 166 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 82 | -2 | 7,512 | 0.1% | 31.59B | 6 |
| 167 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 82 | 0 | 1,396 | 0.1% | 9.66B | 1 |
| 168 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 77 | +2 | 4,683 | 0.1% | — | 1 |
| 169 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 76 | +2 | 291 | 0.1% | 437.8M | 1 |
| 170 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 75 | 0 | 228 | 0.1% | 437.8M | 1 |
| 171 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 72 | +17 | 127 | 0.1% | 4.33B | 1 |
| 172 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 66 | +17 | 507 | 0.1% | 9.66B | 1 |
| 173 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 61 | +1 | 331 | 0.1% | 437.8M | 1 |
| 174 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 57 | -2 | 1,343 | 0.1% | 560.9M | 1 |
| 175 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 53 | -1 | 901 | 0.1% | — | 1 |
| 176 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 46 | +1 | 636 | 0.0% | 6.25B | 2 |
| 177 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 44 | +1 | 3,727 | 0.0% | 8.19B | 1 |
| 178 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 44 | +2 | 1,138 | 0.0% | 3.02B | 1 |
| 179 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 43 | +3 | 547,904 | 0.0% | 23.85B | 1 |
| 180 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 42 | 0 | 64 | 0.0% | 9.10B | 1 |
| 181 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 41 | 0 | 1,474 | 0.0% | 8.03B | 1 |
| 182 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 32 | +1 | 162 | 0.0% | 7.24B | 1 |
| 183 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 31 | +1 | 613 | 0.0% | 1.35B | 1 |
| 184 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 31 | 0 | 928 | 0.0% | 7.24B | 1 |
| 185 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 26 | 0 | 141,987 | 0.0% | 20.92B | 5 |
| 186 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 26 | +2 | 390 | 0.0% | 12.25B | 1 |
| 187 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 25 | 0 | 111,668 | 0.0% | 7.54B | 3 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,075,137 | 303,242,200 | 27 | 2.0% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 230,460 | 508,173 | 7 | 37.9% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 199,862 | 6,569,350 | 13 | 3.0% |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 153,257 | 6,118,484 | 7 | 2.5% |
| 5 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 75,937 | 2,710,126 | 18 | 2.7% |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 49,512 | 1,464,230 | 10 | 3.2% |
| 7 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,877 | 598,987 | 5 | 2.8% |
| 8 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 16,186 | 1,329,424 | 6 | 1.1% |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | BG | 15,042 | 573,828 | 13 | 2.2% |
| 10 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 13,829 | 37,632 | 4 | 10.0% |
| 11 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 12,976 | 455,738 | 6 | 2.3% |
| 12 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 12,697 | 120,273 | 2 | 5.8% |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,358 | 374,791 | 13 | 2.4% |
| 14 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,569 | 205,751 | 3 | 2.1% |
| 15 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,918 | 161,795 | 5 | 2.3% |
| 16 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,731 | 497,090 | 3 | 1.0% |
| 17 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 5,301 | 404,485 | 12 | 1.1% |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,184 | 14,839 | 2 | 4.5% |
| 19 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 5,037 | 862,865 | 3 | 0.5% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,343 | 702,231 | 2 | 0.5% |
| 21 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 4,302 | 80,398 | 4 | 2.4% |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,946 | 663,784 | 2 | 0.5% |
| 23 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 3,098 | 2,166,033 | 9 | 0.1% |
| 24 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,823 | 107,403 | 2 | 1.4% |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 2,755 | 1,163,878 | 4 | 0.2% |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,211 | 171,865 | 4 | 0.8% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 863 | 94,054 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 71 | 727,295 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,064,293 | 61,231,497 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 225,985 | 375,148 | 8 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 135,881 | 4,307,259 | 11 |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 107,452 | 4,704,647 | 13 |
| 5 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 33,069 | 742,841 | 19 |
| 6 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B-Instruct | 15,972 | 950,397 | 24 |
| 7 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 13,567 | 25,601 | 29 |
| 8 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Kolibri-1 | 11,981 | 38,072 | 30 |
| 9 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 6,924 | 58,835 | 41 |
| 10 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 6,203 | 121,439 | 45 |
| 11 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,760 | 139,902 | 48 |
| 12 | [PleIAs](https://huggingface.co/PleIAs) | Monad | 4,900 | 40,278 | 53 |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,400 | 156,536 | 55 |
| 14 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 4,139 | 379,824 | 57 |
| 15 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | BgGPT Gemma 3 27B | 3,430 | 23,365 | 65 |
| 16 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 3,418 | 79,492 | 66 |
| 17 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,413 | 4,063 | 67 |
| 18 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,886 | 96,500 | 70 |
| 19 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,806 | 71,218 | 71 |
| 20 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,267 | 103,478 | 76 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 2,089 | 81,794 | 78 |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 2,055 | 359,416 | 79 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,993 | 160,979 | 82 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,773 | 180,645 | 91 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,487 | 802,902 | 94 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,130 | 59,289 | 101 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 249 | 1,428 | 134 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Magistral 24B reasoning | 43 | 547,904 | 179 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [cjvt](https://huggingface.co/cjvt) | 37.9% | 230,460 | 508,173 | 2 |
| 2 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 10.0% | 13,829 | 37,632 | 10 |
| 3 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 5.8% | 12,697 | 120,273 | 12 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.5% | 5,184 | 14,839 | 18 |
| 5 | [BSC-LT](https://huggingface.co/BSC-LT) | 3.2% | 49,512 | 1,464,230 | 6 |
| 6 | [speakleash](https://huggingface.co/speakleash) | 3.0% | 199,862 | 6,569,350 | 3 |
| 7 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,877 | 598,987 | 7 |
| 8 | [utter-project](https://huggingface.co/utter-project) | 2.7% | 75,937 | 2,710,126 | 5 |
| 9 | [swiss-ai](https://huggingface.co/swiss-ai) | 2.5% | 153,257 | 6,118,484 | 4 |
| 10 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,358 | 374,791 | 13 |
| 11 | [openeurollm](https://huggingface.co/openeurollm) | 2.4% | 4,302 | 80,398 | 21 |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | 2.3% | 12,976 | 455,738 | 11 |
| 13 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.3% | 5,918 | 161,795 | 15 |
| 14 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.2% | 15,042 | 573,828 | 9 |
| 15 | [ilsp](https://huggingface.co/ilsp) | 2.1% | 6,569 | 205,751 | 14 |
| 16 | [mistralai](https://huggingface.co/mistralai) | 2.0% | 6,075,137 | 303,242,200 | 1 |
| 17 | [TildeAI](https://huggingface.co/TildeAI) | 1.4% | 2,823 | 107,403 | 24 |
| 18 | [PleIAs](https://huggingface.co/PleIAs) | 1.1% | 16,186 | 1,329,424 | 8 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1.1% | 5,301 | 404,485 | 17 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 1.0% | 5,731 | 497,090 | 16 |
| 21 | [croissantllm](https://huggingface.co/croissantllm) | 0.8% | 2,211 | 171,865 | 26 |
| 22 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,343 | 702,231 | 20 |
| 23 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 5,037 | 862,865 | 19 |
| 24 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,946 | 663,784 | 22 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 863 | 94,054 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.2% | 2,755 | 1,163,878 | 25 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 3,098 | 2,166,033 | 23 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 71 | 727,295 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
