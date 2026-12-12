# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-12
- **Generated at:** 2026-12-12T21:52:35Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,316,736 | +12,003 | 62,919,479 | 3.7% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 857,243 | +5,819 | 67,722,370 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 674,944 | +414 | 5,200,695 | 12.7% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 643,900 | +254 | 7,213,953 | 8.8% | 4.68B | 1 |
| 5 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 354,858 | +1,590 | 46,873,579 | 0.8% | 7.24B | 2 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 321,681 | -904 | 33,142,000 | 1.0% | 46.70B | 2 |
| 7 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 315,757 | +121,882 | 331,212 | 73.2% | — | 2 |
| 8 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 272,579 | +2,663 | 2,826,652 | 9.3% | 8.92B | 6 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 252,848 | +1,885 | 6,159,945 | 4.0% | 3.85B | 7 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 190,591 | +1,232 | 5,219,580 | 3.6% | 24.01B | 2 |
| 11 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 169,651 | +15,753 | 8,779,071 | 1.9% | 8.02B | 1 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 148,553 | -8,726 | 477,333 | 25.7% | 12.77B | 4 |
| 13 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 110,514 | -2,989 | 5,743,621 | 1.9% | 24.01B | 1 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 89,898 | +971 | 7,815,727 | 1.1% | 23.57B | 2 |
| 15 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 81,374 | -879 | 16,757,612 | 0.5% | 12.25B | 3 |
| 16 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 80,663 | +3,807 | 93,128 | 41.8% | 31.59B | 6 |
| 17 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 56,672 | -12,410 | 4,320,544 | 1.3% | 11.34B | 11 |
| 18 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 48,745 | +1,308 | 798,124 | 5.4% | 119.40B | 3 |
| 19 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 35,958 | -146 | 11,328,788 | 0.3% | 140.63B | 2 |
| 20 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 28,171 | +395 | 396,538 | 5.7% | 24.01B | 2 |
| 21 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 27,663 | +572 | 4,721,346 | 0.6% | 8.05B | 2 |
| 22 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 23,998 | +132 | 757,590 | 2.8% | 7.77B | 5 |
| 23 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 21,658 | -448 | 283,349 | 5.6% | 4.76B | 8 |
| 24 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 19,589 | -540 | 22,817 | 15.9% | 11.17B | 8 |
| 25 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 19,478 | +1,779 | 19,487 | 16.3% | 11.17B | 8 |
| 26 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 17,786 | +287 | 1,139,767 | 1.4% | 127.70B | 2 |
| 27 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,552 | +698 | 817,824 | 1.8% | 11.25B | 10 |
| 28 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 14,246 | -198 | 261,448 | 3.9% | — | 1 |
| 29 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,302 | +155 | 4,958,797 | 0.3% | 122.61B | 1 |
| 30 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,737 | +306 | 100,638 | 6.3% | — | 5 |
| 31 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 11,391 | -1,437 | 759,718 | 1.3% | 8.90B | 5 |
| 32 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,521 | +114 | 152,119 | 3.8% | — | 2 |
| 33 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,261 | -271 | 534,105 | 1.5% | 7.24B | 8 |
| 34 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,051 | -437 | 169,905 | 3.4% | 9.15B | 1 |
| 35 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,743 | -52 | 5,400,037 | 0.2% | 22.25B | 1 |
| 36 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 8,575 | +40 | 73,478 | 4.9% | 1.60B | 10 |
| 37 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 8,294 | +962 | 86,780 | 4.4% | 9.09B | 1 |
| 38 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 8,175 | -205 | 954,461 | 0.8% | 1.66B | 1 |
| 39 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,619 | +120 | 1,005,233 | 0.7% | 24.26B | 1 |
| 40 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,409 | +51 | 30,243 | 5.7% | 3.83B | 5 |
| 41 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,962 | -83 | 35,652 | 5.1% | 22.64B | 1 |
| 42 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,812 | +26 | 557,250 | 0.9% | 70.60B | 2 |
| 43 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,637 | -240 | 504,313 | 0.9% | 9.15B | 1 |
| 44 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,558 | -209 | 610,324 | 0.8% | 22.64B | 1 |
| 45 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,514 | +2 | 164,450 | 2.1% | 351.6M | 1 |
| 46 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,508 | +4 | 143,529 | 2.3% | 2.89B | 1 |
| 47 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,480 | +242 | 22,652 | 4.5% | 1.51B | 6 |
| 48 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 5,408 | +26 | 50,210 | 3.6% | 13.29B | 3 |
| 49 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 5,295 | +29 | 136,508 | 2.2% | 7.48B | 10 |
| 50 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,003 | +72 | 812,394 | 0.5% | 23.57B | 2 |
| 51 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 4,999 | +104 | 28,252 | 3.9% | 4.30B | 2 |
| 52 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 4,970 | -26 | 124,837 | 2.2% | 8.42B | 7 |
| 53 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,909 | 0 | 145,702 | 2.0% | 7.40B | 3 |
| 54 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,684 | +116 | 174,809 | 1.7% | 11.17B | 16 |
| 55 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,427 | -17 | 40,706 | 3.1% | 72.01B | 4 |
| 56 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,350 | +23 | 157,629 | 1.7% | 2.25B | 7 |
| 57 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,344 | -2 | 159,375 | 1.7% | 7.24B | 4 |
| 58 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,150 | -4 | 13,848 | 3.6% | 40.43B | 2 |
| 59 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 3,899 | -381 | 60,722 | 2.4% | 8.03B | 7 |
| 60 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,874 | +27 | 128,726 | 1.7% | 8.54B | 2 |
| 61 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,733 | -14 | 382,240 | 0.8% | 7.24B | 8 |
| 62 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,507 | +129 | 5,050,933 | 0.1% | 122.61B | 1 |
| 63 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,334 | -102 | 44,595 | 2.3% | 2.61B | 3 |
| 64 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 3,254 | -158 | 42,344 | 2.3% | 56.7M | 1 |
| 65 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,219 | -230 | 26,098 | 2.6% | 27.43B | 3 |
| 66 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,211 | -49 | 27,104 | 2.5% | 572.6M | 5 |
| 67 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,162 | -111 | 6,166 | 3.0% | 3.93B | 2 |
| 68 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,016 | +11 | 23,992 | 2.4% | 12.19B | 2 |
| 69 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,923 | -12 | 99,473 | 1.5% | 2.89B | 1 |
| 70 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,851 | +6 | 73,113 | 1.6% | 14.08B | 1 |
| 71 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,777 | -5 | 91,922 | 1.4% | 2.22B | 1 |
| 72 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,648 | -52 | 97,989 | 1.3% | 8.03B | 10 |
| 73 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,595 | -85 | 105,281 | 1.3% | 30.68B | 1 |
| 74 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,567 | -6 | 57,382 | 1.6% | 7.77B | 3 |
| 75 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,459 | +13 | 159,781 | 0.9% | 23.57B | 2 |
| 76 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,380 | -39 | 422,301 | 0.5% | 353.4M | 1 |
| 77 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,236 | -67 | 403,545 | 0.4% | 3.21B | 1 |
| 78 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,179 | -50 | 418,708 | 0.4% | 1.20B | 1 |
| 79 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,149 | +55 | 3,246 | 2.1% | 9.15B | 2 |
| 80 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,023 | +238 | 110,650 | 1.0% | 7.45B | 1 |
| 81 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,971 | +174 | 83,067 | 1.1% | 7.45B | 1 |
| 82 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,714 | -48 | 53,824 | 1.1% | 9.24B | 4 |
| 83 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,712 | -53 | 177,005 | 0.6% | 11.51B | 9 |
| 84 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,694 | +34 | 16,548 | 1.5% | 4.33B | 3 |
| 85 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,673 | -44 | 360,404 | 0.4% | — | 3 |
| 86 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,664 | +4 | 11,601 | 1.5% | 9.82B | 1 |
| 87 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,607 | -42 | 14,718 | 1.4% | 9.15B | 1 |
| 88 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,595 | -36 | 161,950 | 0.6% | 1.10B | 1 |
| 89 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,556 | -43 | 36,859 | 1.1% | 22.64B | 1 |
| 90 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,550 | +709 | 46,815 | 1.1% | 12.19B | 2 |
| 91 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,545 | +6 | 56,479 | 1.0% | 7.24B | 5 |
| 92 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,523 | -41 | 188,606 | 0.5% | 6.74B | 1 |
| 93 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,517 | -55 | 305,265 | 0.4% | 6.74B | 2 |
| 94 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,480 | -53 | 149,279 | 0.6% | 13.02B | 1 |
| 95 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,462 | +274 | 803,883 | 0.2% | — | 3 |
| 96 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,453 | +4 | 55,150 | 0.9% | 7.24B | 1 |
| 97 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,442 | +23 | 220,659 | 0.4% | 12.19B | 3 |
| 98 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,440 | -41 | 181,476 | 0.5% | 12.25B | 6 |
| 99 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,340 | +75 | 10,912 | 1.2% | 28.84B | 3 |
| 100 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,244 | +26 | 232,222 | 0.4% | 35.13B | 4 |
| 101 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,228 | +15 | 60,049 | 0.8% | 1.35B | 3 |
| 102 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,157 | +34 | 97,866 | 0.6% | 1.35B | 8 |
| 103 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,118 | +2 | 455,954 | 0.2% | 40.43B | 1 |
| 104 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,091 | +216 | 672,504 | 0.1% | 7.45B | 2 |
| 105 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,079 | +403 | 32,951 | 0.8% | 11.17B | 5 |
| 106 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 930 | -1 | 87,578 | 0.5% | 9.15B | 1 |
| 107 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 861 | +42 | 57,771 | 0.5% | 7.55B | 1 |
| 108 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 810 | -28 | 45,678 | 0.6% | 12.25B | 3 |
| 109 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 776 | +28 | 776 | 0.8% | 9.09B | 1 |
| 110 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 750 | -1 | 24,856 | 0.6% | 11.17B | 5 |
| 111 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 743 | +2 | 2,466 | 0.7% | 608.3M | 1 |
| 112 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 602 | +24 | 32,485 | 0.5% | 33.12B | 1 |
| 113 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 600 | -15 | 41,698 | 0.4% | 70.55B | 3 |
| 114 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 565 | +272 | 82,637 | 0.3% | 7.04B | 4 |
| 115 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 556 | +7 | 35,257 | 0.4% | 14.03B | 1 |
| 116 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 547 | +9 | 17,635 | 0.5% | 1.54B | 4 |
| 117 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 528 | -3 | 22,763 | 0.4% | 2.61B | 2 |
| 118 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 513 | 0 | 4,278 | 0.5% | 30.68B | 1 |
| 119 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 491 | -6 | 10,231 | 0.4% | 4.30B | 3 |
| 120 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 474 | +61 | 28,517 | 0.4% | 9.24B | 2 |
| 121 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 463 | -1 | 21,368 | 0.4% | 3.20B | 2 |
| 122 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 417 | +4 | 3,347 | 0.4% | 40.43B | 2 |
| 123 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 409 | -4 | 3,398 | 0.4% | 31.59B | 6 |
| 124 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 405 | -1 | 38,334 | 0.3% | 27.23B | 3 |
| 125 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 398 | +3 | 42,373 | 0.3% | 11.17B | 1 |
| 126 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 385 | +6 | 33,343 | 0.3% | 40.43B | 2 |
| 127 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 362 | +66 | 2,156 | 0.4% | 852,480 | 2 |
| 128 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 355 | +3 | 4,832 | 0.3% | 8.03B | 3 |
| 129 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 351 | -5 | 22,573 | 0.3% | 9.24B | 2 |
| 130 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 341 | -25 | 112,916 | 0.2% | 7.29B | 2 |
| 131 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 335 | -7 | 8,866 | 0.3% | 9.57B | 1 |
| 132 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 317 | +5 | 12,575 | 0.3% | 27.23B | 2 |
| 133 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 299 | -47 | 6,033 | 0.3% | 11.51B | 5 |
| 134 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 285 | +5 | 16,986 | 0.2% | 7.29B | 2 |
| 135 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 277 | +10 | 70,905 | 0.2% | 8.03B | 3 |
| 136 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 259 | +1 | 3,000 | 0.3% | 3.02B | 1 |
| 137 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 251 | -15 | 233,939 | 0.1% | — | 2 |
| 138 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 249 | +11 | 44,952 | 0.2% | 7.70B | 5 |
| 139 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 243 | +6 | 39,710 | 0.2% | 7.48B | 2 |
| 140 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 233 | +7 | 12,992 | 0.2% | 70.55B | 2 |
| 141 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 223 | +2 | 322,556 | 0.1% | 7.24B | 2 |
| 142 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 219 | +10 | 1,980 | 0.2% | — | 1 |
| 143 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 219 | -1 | 107,542 | 0.1% | — | 3 |
| 144 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 213 | -1 | 632 | 0.2% | 437.8M | 1 |
| 145 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 189 | 0 | 5,387 | 0.2% | 437.8M | 1 |
| 146 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 149 | -2 | 28,622 | 0.1% | 46.70B | 6 |
| 147 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 147 | +2 | 328 | 0.1% | 437.8M | 1 |
| 148 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 142 | 0 | 393 | 0.1% | 437.8M | 1 |
| 149 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 140 | +3 | 4,613 | 0.1% | — | 1 |
| 150 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 139 | +1 | 19,868 | 0.1% | 68.98B | 2 |
| 151 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 138 | +4 | 1,463 | 0.1% | 560.9M | 1 |
| 152 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 138 | +2 | 429 | 0.1% | 437.8M | 1 |
| 153 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 134 | +4 | 4,781 | 0.1% | — | 1 |
| 154 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 134 | -2 | 1,043 | 0.1% | 7.24B | 1 |
| 155 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 131 | +7 | 78,744 | 0.1% | — | 1 |
| 156 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 127 | +8 | 1,505 | 0.1% | 1.62B | 1 |
| 157 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 127 | -3 | 29,964 | 0.1% | 1.01B | 1 |
| 158 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 124 | +3 | 111,782 | 0.1% | 7.54B | 3 |
| 159 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 118 | -21 | 7,605 | 0.1% | 31.58B | 6 |
| 160 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 118 | 0 | 216 | 0.1% | 3.89B | 1 |
| 161 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 115 | -4 | 38,860 | 0.1% | 70.55B | 3 |
| 162 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 113 | +1 | 2,990 | 0.1% | 4.02B | 2 |
| 163 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 107 | +4 | 1,246 | 0.1% | 380.0M | 1 |
| 164 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 103 | -3 | 3,129 | 0.1% | 2.06B | 1 |
| 165 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 99 | -5 | 5,196 | 0.1% | 70.55B | 3 |
| 166 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 97 | +7 | 5,611 | 0.1% | — | 1 |
| 167 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 91 | +3 | 2,677 | 0.1% | — | 1 |
| 168 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 85 | -4 | 1,204 | 0.1% | 3.02B | 1 |
| 169 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 85 | +1 | 1,454 | 0.1% | 9.66B | 1 |
| 170 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 77 | +2 | 14,869 | 0.1% | 1.35B | 1 |
| 171 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 77 | +1 | 1,696 | 0.1% | 1.64B | 1 |
| 172 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 68 | +4 | 947 | 0.1% | — | 1 |
| 173 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 63 | -6 | 537 | 0.1% | 9.66B | 1 |
| 174 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 58 | -2 | 142,028 | 0.0% | 20.92B | 5 |
| 175 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 57 | 0 | 131 | 0.1% | 4.33B | 1 |
| 176 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 52 | -1 | 2,138 | 0.1% | 8.90B | 1 |
| 177 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 46 | -1 | 663 | 0.0% | 6.25B | 2 |
| 178 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 43 | 0 | 418 | 0.0% | 12.25B | 1 |
| 179 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 38 | +17 | 547,927 | 0.0% | 23.85B | 1 |
| 180 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 35 | +4 | 239 | 0.0% | 4.55B | 1 |
| 181 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 33 | -3 | 3,745 | 0.0% | 8.19B | 1 |
| 182 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 32 | -2 | 1,489 | 0.0% | 8.03B | 1 |
| 183 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 30 | 0 | 627 | 0.0% | 1.35B | 1 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 27 | -1 | 179 | 0.0% | 7.24B | 1 |
| 185 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 10 | -1 | 306,791 | 0.0% | 1.47B | 4 |
| 186 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 8 | 0 | 6,179 | 0.0% | 12.25B | 3 |
| 187 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 8 | 0 | 1,517 | 0.0% | 31.58B | 2 |
| 188 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 189 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | -2 | 893,763 | 0.0% | 186.1M | 4 |
| 190 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | 0 | 68,909 | 0.0% | 7.11B | 1 |
| 191 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 3 | 0 | 2,175 | 0.0% | 47.00B | 2 |
| 192 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 193 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 194 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 195 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0 | 0 | 0 | 0.0% | — | 0 |
| 196 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |
| 197 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 198 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,846,265 | 308,013,258 | 27 | 2.2% |
| 2 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 166,002 | 6,666,139 | 14 | 2.5% |
| 3 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 152,263 | 612,630 | 7 | 21.4% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 81,198 | 105,648 | 4 | 39.5% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 65,393 | 6,159,019 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 60,226 | 2,743,966 | 18 | 2.1% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 37,116 | 1,485,639 | 10 | 2.3% |
| 8 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,932 | 612,371 | 5 | 2.8% |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 19,556 | 589,606 | 13 | 2.8% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 16,200 | 1,339,574 | 6 | 1.1% |
| 11 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,372 | 382,286 | 13 | 2.4% |
| 12 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,070 | 87,556 | 4 | 4.8% |
| 13 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 7,762 | 460,155 | 6 | 1.4% |
| 14 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,838 | 165,621 | 5 | 2.2% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,462 | 209,499 | 3 | 1.8% |
| 16 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 5,085 | 866,221 | 3 | 0.5% |
| 17 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,826 | 17,767 | 2 | 4.1% |
| 18 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 4,598 | 499,835 | 3 | 0.8% |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 4,052 | 406,878 | 12 | 0.8% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 3,956 | 704,796 | 2 | 0.5% |
| 21 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,190 | 665,669 | 2 | 0.4% |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,108 | 109,559 | 2 | 1.5% |
| 23 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,862 | 2,167,683 | 9 | 0.1% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,492 | 173,411 | 4 | 0.9% |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 2,071 | 1,165,232 | 4 | 0.2% |
| 26 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 741 | 94,530 | 7 | 0.4% |
| 27 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 565 | 82,637 | 2 | 0.3% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 165 | 727,432 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,316,736 | 62,919,479 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 148,553 | 477,333 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 80,663 | 93,128 | 16 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 56,672 | 4,320,544 | 17 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 27,663 | 4,721,346 | 21 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 23,998 | 757,590 | 22 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 14,246 | 261,448 | 28 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 8,294 | 86,780 | 37 |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 350M v1.0 | 5,514 | 164,450 | 45 |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 5,408 | 50,210 | 48 |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 4,999 | 28,252 | 51 |
| 12 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 4,970 | 124,837 | 52 |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,344 | 159,375 | 57 |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 3,899 | 60,722 | 59 |
| 15 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,733 | 382,240 | 61 |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,162 | 6,166 | 67 |
| 17 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,851 | 73,113 | 70 |
| 18 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,648 | 97,989 | 72 |
| 19 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,595 | 105,281 | 73 |
| 20 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 2,023 | 110,650 | 80 |
| 21 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,673 | 360,404 | 85 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,595 | 161,950 | 88 |
| 23 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,462 | 803,883 | 95 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,440 | 181,476 | 98 |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,228 | 60,049 | 101 |
| 26 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 565 | 82,637 | 114 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 134 | 4,781 | 153 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 124 | 111,782 | 158 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 39.5% | 81,198 | 105,648 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 21.4% | 152,263 | 612,630 | 3 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 4.8% | 9,070 | 87,556 | 12 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.1% | 4,826 | 17,767 | 17 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.8% | 19,556 | 589,606 | 9 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,932 | 612,371 | 8 |
| 7 | [speakleash](https://huggingface.co/speakleash) | 2.5% | 166,002 | 6,666,139 | 2 |
| 8 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,372 | 382,286 | 11 |
| 9 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.3% | 37,116 | 1,485,639 | 7 |
| 10 | [mistralai](https://huggingface.co/mistralai) | 2.2% | 6,846,265 | 308,013,258 | 1 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,838 | 165,621 | 14 |
| 12 | [utter-project](https://huggingface.co/utter-project) | 2.1% | 60,226 | 2,743,966 | 6 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.8% | 5,462 | 209,499 | 15 |
| 14 | [TildeAI](https://huggingface.co/TildeAI) | 1.5% | 3,108 | 109,559 | 22 |
| 15 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.4% | 7,762 | 460,155 | 13 |
| 16 | [PleIAs](https://huggingface.co/PleIAs) | 1.1% | 16,200 | 1,339,574 | 10 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 65,393 | 6,159,019 | 5 |
| 18 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,492 | 173,411 | 24 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.8% | 4,052 | 406,878 | 19 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.8% | 4,598 | 499,835 | 18 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 5,085 | 866,221 | 16 |
| 22 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 3,956 | 704,796 | 20 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | 0.4% | 3,190 | 665,669 | 21 |
| 24 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 741 | 94,530 | 26 |
| 25 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0.3% | 565 | 82,637 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.2% | 2,071 | 1,165,232 | 25 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,862 | 2,167,683 | 23 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 165 | 727,432 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
