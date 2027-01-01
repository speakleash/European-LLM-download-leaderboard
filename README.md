# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2027-01-01
- **Generated at:** 2027-01-01T14:47:06Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,052,830 | -62,321 | 64,023,237 | 3.2% | 7.25B | 2 |
| 2 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 829,001 | +19,794 | 860,663 | 86.3% | — | 2 |
| 3 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 781,845 | -11,941 | 68,223,223 | 1.1% | 7.24B | 1 |
| 4 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 575,884 | -22,552 | 5,556,158 | 10.2% | 13.95B | 6 |
| 5 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 295,875 | -4,794 | 6,369,137 | 4.6% | 3.85B | 7 |
| 6 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 292,418 | -15,062 | 3,019,430 | 9.4% | 8.92B | 6 |
| 7 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 277,773 | -5,144 | 33,321,843 | 0.8% | 46.70B | 2 |
| 8 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 271,517 | -9,521 | 8,947,659 | 3.0% | 8.02B | 1 |
| 9 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 246,465 | -9,012 | 47,045,270 | 0.5% | 7.24B | 2 |
| 10 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 179,973 | -20,043 | 7,259,944 | 2.4% | 4.68B | 1 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 176,468 | -5,171 | 5,328,490 | 3.3% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 143,391 | -4,041 | 601,334 | 20.4% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 101,066 | -1,808 | 162,027 | 38.6% | 31.58B | 6 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 86,920 | -955 | 7,872,680 | 1.1% | 23.57B | 2 |
| 15 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 81,412 | +31,157 | 690,919 | 10.3% | 22.64B | 1 |
| 16 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 78,012 | -1,051 | 5,793,917 | 1.3% | 24.01B | 1 |
| 17 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 73,405 | -832 | 16,805,465 | 0.4% | 12.25B | 3 |
| 18 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 48,209 | -164 | 53,845 | 31.3% | 11.17B | 8 |
| 19 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 47,711 | -1,645 | 816,118 | 5.2% | 119.40B | 3 |
| 20 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 35,209 | +691 | 421,619 | 6.7% | 24.01B | 2 |
| 21 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 27,725 | -497 | 4,740,571 | 0.6% | 8.05B | 2 |
| 22 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 27,447 | -592 | 4,343,931 | 0.6% | 11.17B | 11 |
| 23 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 21,843 | -292 | 11,338,358 | 0.2% | 140.63B | 2 |
| 24 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 19,562 | -527 | 1,151,807 | 1.6% | 127.70B | 2 |
| 25 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,715 | -139 | 828,666 | 1.8% | 11.17B | 10 |
| 26 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 14,123 | +624 | 771,509 | 1.6% | 8.90B | 5 |
| 27 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 13,549 | +147 | 293,325 | 3.4% | 4.76B | 8 |
| 28 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,455 | +1,397 | 824,306 | 1.5% | 23.57B | 2 |
| 29 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,625 | -258 | 108,107 | 6.1% | — | 5 |
| 30 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,066 | -841 | 4,967,162 | 0.2% | 122.61B | 1 |
| 31 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 10,914 | -1,039 | 762,548 | 1.3% | 7.77B | 5 |
| 32 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,879 | -367 | 79,278 | 5.5% | 1.60B | 10 |
| 33 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 9,320 | +75 | 165,378 | 3.5% | 2.25B | 7 |
| 34 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 9,247 | -34 | 90,613 | 4.9% | 9.09B | 1 |
| 35 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,235 | -153 | 157,637 | 3.6% | — | 2 |
| 36 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,689 | +205 | 1,011,365 | 0.8% | 24.26B | 1 |
| 37 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 8,272 | +433 | 90,539 | 4.3% | 7.04B | 4 |
| 38 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 7,760 | +7 | 151,693 | 3.1% | 7.40B | 3 |
| 39 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,459 | -169 | 5,404,925 | 0.1% | 22.25B | 1 |
| 40 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 7,383 | +111 | 141,309 | 3.1% | 7.48B | 10 |
| 41 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 7,029 | +368 | 679,040 | 0.9% | 7.45B | 2 |
| 42 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,869 | -1,261 | 25,898 | 5.5% | 11.17B | 8 |
| 43 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 6,738 | +266 | 810,002 | 0.7% | — | 3 |
| 44 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 6,662 | -210 | 31,616 | 5.1% | 4.30B | 2 |
| 45 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 6,579 | +204 | 116,582 | 3.0% | 7.45B | 1 |
| 46 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,442 | -357 | 33,962 | 4.8% | 3.83B | 5 |
| 47 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,213 | -2,890 | 174,689 | 2.3% | 9.15B | 1 |
| 48 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,350 | -73 | 147,147 | 2.2% | 2.89B | 1 |
| 49 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,265 | -78 | 168,033 | 2.0% | 351.6M | 1 |
| 50 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,235 | -130 | 128,077 | 2.3% | 8.20B | 7 |
| 51 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,183 | -261 | 560,642 | 0.8% | 70.60B | 2 |
| 52 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,062 | -68 | 163,801 | 1.9% | 23.57B | 2 |
| 53 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,859 | +171 | 52,711 | 3.2% | 13.29B | 3 |
| 54 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,542 | -106 | 177,027 | 1.6% | 11.17B | 16 |
| 55 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 4,449 | +110 | 64,332 | 2.7% | 8.03B | 7 |
| 56 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 4,397 | +109 | 27,009 | 3.5% | 12.19B | 2 |
| 57 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,309 | +105 | 86,779 | 2.3% | 7.45B | 1 |
| 58 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,295 | -252 | 24,396 | 3.5% | 1.51B | 6 |
| 59 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,256 | -54 | 162,286 | 1.6% | 7.24B | 4 |
| 60 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,231 | -667 | 43,457 | 2.9% | 72.01B | 4 |
| 61 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,872 | +11 | 384,986 | 0.8% | 7.24B | 8 |
| 62 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,771 | -47 | 131,142 | 1.6% | 8.54B | 2 |
| 63 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,694 | -202 | 262,478 | 1.0% | — | 1 |
| 64 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 3,491 | -667 | 535,935 | 0.5% | 7.24B | 8 |
| 65 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,476 | -2 | 19,178 | 2.9% | 4.30B | 3 |
| 66 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,343 | -35 | 5,053,121 | 0.1% | 122.61B | 1 |
| 67 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,762 | -47 | 101,341 | 1.4% | 2.89B | 1 |
| 68 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,727 | -43 | 74,941 | 1.6% | 14.08B | 1 |
| 69 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,691 | -28 | 93,714 | 1.4% | 2.22B | 1 |
| 70 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 2,689 | -313 | 8,140 | 2.5% | 3.93B | 2 |
| 71 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,673 | +7 | 90,117 | 1.4% | 9.15B | 1 |
| 72 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,665 | -8 | 99,809 | 1.3% | 8.03B | 10 |
| 73 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,493 | +28 | 222,238 | 0.8% | 12.19B | 3 |
| 74 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,449 | -241 | 27,032 | 1.9% | 27.43B | 3 |
| 75 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,408 | -27 | 46,227 | 1.6% | 2.61B | 3 |
| 76 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,332 | -11 | 43,915 | 1.6% | 56.7M | 1 |
| 77 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,316 | -51 | 59,052 | 1.5% | 7.77B | 3 |
| 78 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,170 | -8 | 423,777 | 0.4% | 353.4M | 1 |
| 79 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,128 | +18 | 11,965 | 1.9% | 28.84B | 3 |
| 80 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,965 | -236 | 955,137 | 0.2% | 1.66B | 1 |
| 81 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,952 | -13 | 26,546 | 1.5% | 11.17B | 5 |
| 82 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,923 | +15 | 34,241 | 1.4% | 11.17B | 5 |
| 83 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,910 | -74 | 505,581 | 0.3% | 9.15B | 1 |
| 84 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 1,817 | -142 | 28,216 | 1.4% | 572.6M | 5 |
| 85 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,756 | -15 | 177,835 | 0.6% | 11.17B | 9 |
| 86 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,743 | +93 | 47,551 | 1.2% | 12.19B | 2 |
| 87 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,707 | +59 | 233,503 | 0.5% | 35.13B | 4 |
| 88 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,554 | +1,276 | 4,746 | 1.5% | 40.43B | 2 |
| 89 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,472 | -10 | 57,475 | 0.9% | 7.24B | 5 |
| 90 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,470 | -6 | 419,580 | 0.3% | 1.20B | 1 |
| 91 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,428 | +207 | 3,302 | 1.4% | 852,480 | 2 |
| 92 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,386 | -66 | 12,603 | 1.2% | 9.82B | 1 |
| 93 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,369 | -18 | 56,064 | 0.9% | 7.24B | 1 |
| 94 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,354 | -1,607 | 35,932 | 1.0% | 22.64B | 1 |
| 95 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,329 | -26 | 14,687 | 1.2% | 40.43B | 2 |
| 96 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 1,318 | -61 | 105,973 | 0.6% | 30.68B | 1 |
| 97 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,274 | -32 | 404,233 | 0.3% | 3.21B | 1 |
| 98 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,250 | -12 | 60,969 | 0.8% | 1.35B | 3 |
| 99 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,230 | +5 | 456,780 | 0.2% | 40.43B | 1 |
| 100 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,191 | -17 | 29,522 | 0.9% | 9.24B | 2 |
| 101 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,180 | +17 | 58,623 | 0.7% | 7.55B | 1 |
| 102 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,115 | +11 | 23,624 | 0.9% | 2.61B | 2 |
| 103 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,099 | -3 | 98,670 | 0.6% | 1.35B | 8 |
| 104 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,002 | -89 | 3,648 | 1.0% | 9.15B | 2 |
| 105 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 896 | +66 | 46,303 | 0.6% | 12.25B | 3 |
| 106 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 895 | -4 | 3,134 | 0.9% | 608.3M | 1 |
| 107 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 895 | +18 | 23,337 | 0.7% | 9.24B | 2 |
| 108 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 802 | 0 | 6,764 | 0.8% | 11.17B | 5 |
| 109 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 689 | -43 | 54,183 | 0.4% | 9.24B | 4 |
| 110 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 664 | -19 | 13,135 | 0.6% | 27.23B | 2 |
| 111 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 657 | +6 | 32,940 | 0.5% | 33.12B | 1 |
| 112 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 647 | -51 | 162,256 | 0.2% | 1.10B | 1 |
| 113 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 646 | -59 | 37,200 | 0.5% | 22.64B | 1 |
| 114 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 631 | +13 | 35,706 | 0.5% | 14.03B | 1 |
| 115 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 599 | +13 | 3,550 | 0.6% | 4.02B | 2 |
| 116 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 598 | -54 | 360,688 | 0.1% | — | 3 |
| 117 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 587 | +6 | 42,082 | 0.4% | 70.55B | 3 |
| 118 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 558 | -51 | 188,869 | 0.2% | 6.74B | 1 |
| 119 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 528 | -55 | 305,522 | 0.1% | 6.74B | 2 |
| 120 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 521 | -2 | 4,622 | 0.5% | 30.68B | 1 |
| 121 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 509 | -54 | 149,522 | 0.2% | 13.02B | 1 |
| 122 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 507 | -52 | 181,745 | 0.2% | 12.25B | 6 |
| 123 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 500 | +6 | 21,648 | 0.4% | 3.20B | 2 |
| 124 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 465 | +5 | 40,105 | 0.3% | 7.48B | 2 |
| 125 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 448 | +47 | 33,692 | 0.3% | 40.43B | 2 |
| 126 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 441 | -1 | 113,203 | 0.2% | 7.29B | 2 |
| 127 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 417 | -52 | 14,908 | 0.4% | 9.15B | 1 |
| 128 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 398 | +5 | 45,272 | 0.3% | 7.48B | 5 |
| 129 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 390 | -5 | 42,651 | 0.3% | 11.17B | 1 |
| 130 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 381 | -5 | 17,825 | 0.3% | 1.54B | 4 |
| 131 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 375 | 0 | 71,209 | 0.2% | 8.03B | 3 |
| 132 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 335 | 0 | 9,149 | 0.3% | 9.57B | 1 |
| 133 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 327 | +3 | 17,236 | 0.3% | 7.29B | 2 |
| 134 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 321 | -1 | 10,459 | 0.3% | 4.30B | 3 |
| 135 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 290 | -5 | 234,151 | 0.1% | — | 2 |
| 136 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 275 | -8 | 13,197 | 0.2% | 70.55B | 2 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 263 | 0 | 107,753 | 0.1% | — | 3 |
| 138 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 243 | +2 | 322,731 | 0.1% | 7.24B | 2 |
| 139 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 243 | +6 | 4,795 | 0.2% | — | 1 |
| 140 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 200 | -5 | 4,942 | 0.2% | 8.03B | 3 |
| 141 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 197 | 0 | 28,778 | 0.2% | 46.70B | 6 |
| 142 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 194 | -1 | 2,112 | 0.2% | — | 1 |
| 143 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 190 | 0 | 20,023 | 0.2% | 68.98B | 2 |
| 144 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 180 | +4 | 5,334 | 0.2% | 70.55B | 3 |
| 145 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 166 | -3 | 3,066 | 0.2% | 3.02B | 1 |
| 146 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 163 | +12 | 5,460 | 0.2% | 437.8M | 1 |
| 147 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 158 | +4 | 38,420 | 0.1% | 27.23B | 3 |
| 148 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 142 | +4 | 1,507 | 0.1% | 560.9M | 1 |
| 149 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 139 | +5 | 662 | 0.1% | 437.8M | 1 |
| 150 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 134 | -1 | 3,435 | 0.1% | 31.58B | 6 |
| 151 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 119 | +4 | 426 | 0.1% | 437.8M | 1 |
| 152 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 117 | +5 | 358 | 0.1% | 437.8M | 1 |
| 153 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 116 | 0 | 4,849 | 0.1% | — | 1 |
| 154 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 116 | +2 | 457 | 0.1% | 437.8M | 1 |
| 155 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 114 | +8 | 3,206 | 0.1% | 2.06B | 1 |
| 156 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 108 | +14 | 7,624 | 0.1% | 31.58B | 6 |
| 157 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 105 | 0 | 1,103 | 0.1% | 7.24B | 1 |
| 158 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 97 | +2 | 38,932 | 0.1% | 70.55B | 3 |
| 159 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 96 | 0 | 30,037 | 0.1% | 1.01B | 1 |
| 160 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 95 | +1 | 78,806 | 0.1% | — | 1 |
| 161 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 93 | +2 | 1,570 | 0.1% | 1.62B | 1 |
| 162 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 92 | +14 | 1,257 | 0.1% | 3.02B | 1 |
| 163 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 91 | 0 | 5,671 | 0.1% | — | 1 |
| 164 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 89 | +1 | 2,744 | 0.1% | — | 1 |
| 165 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 82 | 0 | 1,298 | 0.1% | 380.0M | 1 |
| 166 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 81 | -1 | 1,001 | 0.1% | — | 1 |
| 167 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 74 | +10 | 2,197 | 0.1% | 8.90B | 1 |
| 168 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 72 | +5 | 1,511 | 0.1% | 9.66B | 1 |
| 169 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 70 | 0 | 1,750 | 0.1% | 1.64B | 1 |
| 170 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 66 | +1 | 14,920 | 0.1% | 1.35B | 1 |
| 171 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 66 | -10 | 278 | 0.1% | 3.89B | 1 |
| 172 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 65 | +7 | 586 | 0.1% | 9.66B | 1 |
| 173 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 55 | +3 | 3,791 | 0.1% | 8.19B | 1 |
| 174 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 50 | +1 | 707 | 0.0% | 6.25B | 2 |
| 175 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 41 | 0 | 1,552 | 0.0% | 31.58B | 2 |
| 176 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 39 | -8 | 142,028 | 0.0% | 20.92B | 5 |
| 177 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 38 | -1 | 446 | 0.0% | 12.25B | 1 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 37 | -3 | 547,946 | 0.0% | 23.85B | 1 |
| 179 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 33 | -10 | 258 | 0.0% | 4.55B | 1 |
| 180 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 31 | +8 | 6,207 | 0.0% | 12.25B | 3 |
| 181 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 28 | 0 | 111,782 | 0.0% | 7.54B | 3 |
| 182 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 26 | +2 | 644 | 0.0% | 1.35B | 1 |
| 183 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 25 | +1 | 1,510 | 0.0% | 8.03B | 1 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 23 | +2 | 193 | 0.0% | 7.24B | 1 |
| 185 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 23 | 0 | 150 | 0.0% | 4.33B | 1 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,414,888 | 311,850,237 | 27 | 2.1% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 146,741 | 738,824 | 7 | 17.5% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 144,907 | 6,767,251 | 14 | 2.1% |
| 4 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 104,627 | 2,838,355 | 18 | 3.6% |
| 5 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 101,349 | 174,638 | 4 | 36.9% |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 63,816 | 6,202,753 | 7 | 1.0% |
| 7 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 27,981 | 606,646 | 13 | 4.0% |
| 8 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 27,290 | 1,503,578 | 10 | 1.7% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 22,242 | 628,052 | 5 | 3.1% |
| 10 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 17,917 | 882,401 | 3 | 1.8% |
| 11 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 13,000 | 1,347,350 | 6 | 0.9% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,277 | 389,787 | 13 | 2.3% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,247 | 90,613 | 4 | 4.9% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 9,211 | 467,186 | 6 | 1.6% |
| 15 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 8,272 | 90,539 | 2 | 4.3% |
| 16 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 7,481 | 1,171,929 | 4 | 0.6% |
| 17 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,098 | 213,454 | 3 | 1.9% |
| 18 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,540 | 169,341 | 5 | 2.1% |
| 19 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,115 | 707,717 | 2 | 0.5% |
| 20 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,075 | 20,743 | 2 | 3.4% |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,142 | 409,062 | 12 | 0.6% |
| 22 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,819 | 2,169,568 | 9 | 0.1% |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,441 | 175,203 | 4 | 0.9% |
| 24 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 1,839 | 110,595 | 2 | 0.9% |
| 25 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 1,714 | 500,647 | 3 | 0.3% |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 1,126 | 666,210 | 2 | 0.1% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 628 | 94,945 | 7 | 0.3% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 66 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,052,830 | 64,023,237 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 143,391 | 601,334 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 101,066 | 162,027 | 13 |
| 4 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-22B-Instruct (2512) | 81,412 | 690,919 | 15 |
| 5 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.2 | 48,209 | 53,845 | 18 |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 27,725 | 4,740,571 | 21 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 10,914 | 762,548 | 31 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 9,247 | 90,613 | 34 |
| 9 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 8,272 | 90,539 | 37 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 7B v1.0 | 7,760 | 151,693 | 38 |
| 11 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.6 | 7,029 | 679,040 | 41 |
| 12 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 6,738 | 810,002 | 43 |
| 13 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 6,662 | 31,616 | 44 |
| 14 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,235 | 128,077 | 50 |
| 15 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,859 | 52,711 | 53 |
| 16 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 4,449 | 64,332 | 55 |
| 17 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,256 | 162,286 | 59 |
| 18 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,872 | 384,986 | 61 |
| 19 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,727 | 74,941 | 68 |
| 20 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 2,689 | 8,140 | 70 |
| 21 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,665 | 99,809 | 72 |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 1,318 | 105,973 | 96 |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,250 | 60,969 | 98 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2512) | 896 | 46,303 | 105 |
| 25 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 647 | 162,256 | 112 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 598 | 360,688 | 116 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 116 | 4,849 | 153 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Magistral 24B reasoning | 37 | 547,946 | 178 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 36.9% | 101,349 | 174,638 | 5 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 17.5% | 146,741 | 738,824 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 4.9% | 9,247 | 90,613 | 13 |
| 4 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 4.3% | 8,272 | 90,539 | 15 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 4.0% | 27,981 | 606,646 | 7 |
| 6 | [utter-project](https://huggingface.co/utter-project) | 3.6% | 104,627 | 2,838,355 | 4 |
| 7 | [domyn](https://huggingface.co/domyn) | 3.4% | 4,075 | 20,743 | 20 |
| 8 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3.1% | 22,242 | 628,052 | 9 |
| 9 | [mii-llm](https://huggingface.co/mii-llm) | 2.3% | 11,277 | 389,787 | 12 |
| 10 | [speakleash](https://huggingface.co/speakleash) | 2.1% | 144,907 | 6,767,251 | 3 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.1% | 5,540 | 169,341 | 18 |
| 12 | [mistralai](https://huggingface.co/mistralai) | 2.1% | 6,414,888 | 311,850,237 | 1 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.9% | 6,098 | 213,454 | 17 |
| 14 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.8% | 17,917 | 882,401 | 10 |
| 15 | [BSC-LT](https://huggingface.co/BSC-LT) | 1.7% | 27,290 | 1,503,578 | 8 |
| 16 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.6% | 9,211 | 467,186 | 14 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 63,816 | 6,202,753 | 6 |
| 18 | [PleIAs](https://huggingface.co/PleIAs) | 0.9% | 13,000 | 1,347,350 | 11 |
| 19 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,441 | 175,203 | 23 |
| 20 | [TildeAI](https://huggingface.co/TildeAI) | 0.9% | 1,839 | 110,595 | 24 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.6% | 3,142 | 409,062 | 21 |
| 22 | [LeoLM](https://huggingface.co/LeoLM) | 0.6% | 7,481 | 1,171,929 | 16 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,115 | 707,717 | 19 |
| 24 | [lightonai](https://huggingface.co/lightonai) | 0.3% | 628 | 94,945 | 27 |
| 25 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.3% | 1,714 | 500,647 | 25 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.1% | 1,126 | 666,210 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,819 | 2,169,568 | 22 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 66 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
