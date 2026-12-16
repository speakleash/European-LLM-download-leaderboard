# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-16
- **Generated at:** 2026-12-16T02:06:16Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,377,462 | -6,676 | 63,176,608 | 3.8% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 853,726 | -1,062 | 67,809,500 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 695,218 | +8,897 | 5,263,917 | 13.0% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 639,999 | -559 | 7,219,852 | 8.7% | 4.68B | 1 |
| 5 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 398,556 | +35,243 | 46,951,201 | 0.8% | 7.24B | 2 |
| 6 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 392,216 | +54,528 | 409,207 | 77.0% | — | 2 |
| 7 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 317,069 | -2,003 | 33,172,156 | 1.0% | 46.70B | 2 |
| 8 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 266,494 | +536 | 2,849,617 | 9.0% | 8.92B | 6 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 249,277 | +2,105 | 6,181,330 | 4.0% | 3.85B | 7 |
| 10 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 195,943 | +6,968 | 8,808,191 | 2.2% | 8.02B | 1 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 194,854 | +5,433 | 5,236,018 | 3.7% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 145,780 | -77 | 477,667 | 25.2% | 12.77B | 4 |
| 13 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 95,671 | -5,427 | 5,751,451 | 1.6% | 24.01B | 1 |
| 14 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 91,139 | +3,019 | 103,727 | 44.7% | 31.59B | 6 |
| 15 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 88,593 | -247 | 7,821,213 | 1.1% | 23.57B | 2 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 76,456 | -1,555 | 16,763,725 | 0.5% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 49,795 | +360 | 801,661 | 5.5% | 119.40B | 3 |
| 18 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 43,067 | -1,645 | 4,334,933 | 1.0% | 11.34B | 11 |
| 19 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 36,266 | +1,524 | 11,333,338 | 0.3% | 140.63B | 2 |
| 20 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 32,344 | +888 | 32,369 | 24.4% | 11.17B | 8 |
| 21 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 28,896 | -64 | 399,504 | 5.8% | 24.01B | 2 |
| 22 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 27,091 | -327 | 4,723,660 | 0.6% | 8.05B | 2 |
| 23 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 23,451 | +101 | 758,965 | 2.7% | 7.77B | 5 |
| 24 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 23,170 | +1,272 | 285,582 | 6.0% | 4.76B | 8 |
| 25 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 18,265 | +296 | 1,141,571 | 1.5% | 127.70B | 2 |
| 26 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 17,553 | -324 | 23,680 | 14.2% | 11.17B | 8 |
| 27 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,859 | -663 | 819,260 | 1.7% | 11.25B | 10 |
| 28 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,386 | +158 | 4,959,884 | 0.3% | 122.61B | 1 |
| 29 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,089 | +355 | 101,764 | 6.5% | — | 5 |
| 30 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 12,446 | -930 | 261,770 | 3.4% | — | 1 |
| 31 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 10,798 | -109 | 760,396 | 1.3% | 8.90B | 5 |
| 32 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,853 | +307 | 153,129 | 3.9% | — | 2 |
| 33 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,025 | +18 | 74,397 | 5.2% | 1.60B | 10 |
| 34 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 8,593 | -221 | 534,436 | 1.4% | 7.24B | 8 |
| 35 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 8,588 | +220 | 170,396 | 3.2% | 9.15B | 1 |
| 36 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,561 | -94 | 5,400,742 | 0.2% | 22.25B | 1 |
| 37 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 8,509 | +212 | 87,336 | 4.5% | 9.09B | 1 |
| 38 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,455 | +79 | 1,005,798 | 0.7% | 24.26B | 1 |
| 39 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,372 | -55 | 31,125 | 5.6% | 3.83B | 5 |
| 40 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,964 | +1,118 | 138,430 | 2.9% | 7.48B | 10 |
| 41 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,542 | -181 | 954,551 | 0.6% | 1.66B | 1 |
| 42 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,439 | -99 | 35,656 | 4.7% | 22.64B | 1 |
| 43 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,546 | -18 | 144,128 | 2.3% | 2.89B | 1 |
| 44 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 5,538 | +93 | 50,558 | 3.7% | 13.29B | 3 |
| 45 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,462 | -30 | 164,998 | 2.1% | 351.6M | 1 |
| 46 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,429 | -57 | 557,648 | 0.8% | 70.60B | 2 |
| 47 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,393 | -17 | 22,821 | 4.4% | 1.51B | 6 |
| 48 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,303 | +105 | 813,009 | 0.6% | 23.57B | 2 |
| 49 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 5,261 | +194 | 158,870 | 2.0% | 2.25B | 7 |
| 50 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,253 | +16 | 28,678 | 4.1% | 4.30B | 2 |
| 51 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,034 | -201 | 504,417 | 0.8% | 9.15B | 1 |
| 52 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,951 | -2 | 146,127 | 2.0% | 7.40B | 3 |
| 53 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,897 | -73 | 610,435 | 0.7% | 22.64B | 1 |
| 54 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,829 | +47 | 175,230 | 1.8% | 11.17B | 16 |
| 55 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 4,785 | +73 | 125,312 | 2.1% | 8.42B | 7 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,415 | -15 | 159,893 | 1.7% | 7.24B | 4 |
| 57 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,198 | +131 | 40,890 | 3.0% | 72.01B | 4 |
| 58 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,178 | +470 | 113,000 | 2.0% | 7.45B | 1 |
| 59 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,112 | -16 | 13,919 | 3.6% | 40.43B | 2 |
| 60 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 3,931 | -29 | 61,066 | 2.4% | 8.03B | 7 |
| 61 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,868 | -13 | 129,108 | 1.7% | 8.54B | 2 |
| 62 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,711 | -29 | 382,566 | 0.8% | 7.24B | 8 |
| 63 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 3,696 | +556 | 806,328 | 0.4% | — | 3 |
| 64 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,457 | -16 | 5,051,273 | 0.1% | 122.61B | 1 |
| 65 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,257 | +113 | 6,589 | 3.1% | 3.93B | 2 |
| 66 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,237 | +3 | 26,199 | 2.6% | 27.43B | 3 |
| 67 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 3,218 | +807 | 85,349 | 1.7% | 7.04B | 4 |
| 68 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,189 | -37 | 44,834 | 2.2% | 2.61B | 3 |
| 69 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 3,184 | +27 | 42,487 | 2.2% | 56.7M | 1 |
| 70 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,129 | +226 | 84,434 | 1.7% | 7.45B | 1 |
| 71 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 2,922 | -215 | 27,311 | 2.3% | 572.6M | 5 |
| 72 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,896 | -22 | 99,753 | 1.4% | 2.89B | 1 |
| 73 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,843 | -16 | 73,383 | 1.6% | 14.08B | 1 |
| 74 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,772 | +598 | 674,329 | 0.4% | 7.45B | 2 |
| 75 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,767 | -15 | 92,193 | 1.4% | 2.22B | 1 |
| 76 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,719 | +6 | 24,169 | 2.2% | 12.19B | 2 |
| 77 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,688 | +136 | 98,249 | 1.4% | 8.03B | 10 |
| 78 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,443 | +14 | 159,918 | 0.9% | 23.57B | 2 |
| 79 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,443 | -42 | 105,363 | 1.2% | 30.68B | 1 |
| 80 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,433 | +86 | 422,511 | 0.5% | 353.4M | 1 |
| 81 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,304 | +32 | 57,592 | 1.5% | 7.77B | 3 |
| 82 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,212 | +18 | 3,373 | 2.1% | 9.15B | 2 |
| 83 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,185 | +46 | 403,662 | 0.4% | 3.21B | 1 |
| 84 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,167 | +49 | 418,840 | 0.4% | 1.20B | 1 |
| 85 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,888 | +14 | 177,273 | 0.7% | 11.51B | 9 |
| 86 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,698 | -26 | 16,662 | 1.5% | 4.33B | 3 |
| 87 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,590 | +37 | 46,923 | 1.1% | 12.19B | 2 |
| 88 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,551 | -54 | 53,867 | 1.0% | 9.24B | 4 |
| 89 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,532 | -8 | 56,624 | 1.0% | 7.24B | 5 |
| 90 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,508 | -28 | 11,733 | 1.3% | 9.82B | 1 |
| 91 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,479 | -57 | 360,444 | 0.3% | — | 3 |
| 92 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,474 | +21 | 220,750 | 0.5% | 12.19B | 3 |
| 93 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,461 | +51 | 11,048 | 1.3% | 28.84B | 3 |
| 94 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,451 | -56 | 161,992 | 0.6% | 1.10B | 1 |
| 95 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,442 | -10 | 55,286 | 0.9% | 7.24B | 1 |
| 96 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,402 | -52 | 36,893 | 1.0% | 22.64B | 1 |
| 97 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,380 | -53 | 188,644 | 0.5% | 6.74B | 1 |
| 98 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,364 | -56 | 305,296 | 0.3% | 6.74B | 2 |
| 99 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,342 | -30 | 14,724 | 1.2% | 9.15B | 1 |
| 100 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,327 | -55 | 149,309 | 0.5% | 13.02B | 1 |
| 101 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,300 | +30 | 60,262 | 0.8% | 1.35B | 3 |
| 102 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,292 | -54 | 181,501 | 0.5% | 12.25B | 6 |
| 103 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,254 | +38 | 98,032 | 0.6% | 1.35B | 8 |
| 104 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,240 | +9 | 232,370 | 0.4% | 35.13B | 4 |
| 105 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,131 | -24 | 25,317 | 0.9% | 11.17B | 5 |
| 106 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,126 | +6 | 456,072 | 0.2% | 40.43B | 1 |
| 107 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,072 | -21 | 33,019 | 0.8% | 11.17B | 5 |
| 108 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 836 | +1 | 45,786 | 0.6% | 12.25B | 3 |
| 109 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 833 | -2 | 57,845 | 0.5% | 7.55B | 1 |
| 110 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 830 | +19 | 6,609 | 0.8% | 11.51B | 5 |
| 111 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 804 | +287 | 28,876 | 0.6% | 9.24B | 2 |
| 112 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 766 | +24 | 2,553 | 0.7% | 608.3M | 1 |
| 113 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 719 | +6 | 815 | 0.7% | 9.09B | 1 |
| 114 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 683 | -139 | 87,631 | 0.4% | 9.15B | 1 |
| 115 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 613 | +234 | 2,411 | 0.6% | 852,480 | 2 |
| 116 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 606 | -2 | 32,547 | 0.5% | 33.12B | 1 |
| 117 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 602 | +17 | 22,856 | 0.5% | 2.61B | 2 |
| 118 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 585 | -6 | 41,740 | 0.4% | 70.55B | 3 |
| 119 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 544 | 0 | 35,311 | 0.4% | 14.03B | 1 |
| 120 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 529 | 0 | 4,342 | 0.5% | 30.68B | 1 |
| 121 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 522 | -14 | 17,668 | 0.4% | 1.54B | 4 |
| 122 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 511 | +79 | 21,462 | 0.4% | 3.20B | 2 |
| 123 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 509 | +10 | 33,491 | 0.4% | 40.43B | 2 |
| 124 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 485 | +20 | 3,368 | 0.5% | 4.02B | 2 |
| 125 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 477 | +19 | 10,280 | 0.4% | 4.30B | 3 |
| 126 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 463 | +127 | 12,762 | 0.4% | 27.23B | 2 |
| 127 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 441 | -2 | 39,919 | 0.3% | 7.48B | 2 |
| 128 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 411 | +3 | 3,362 | 0.4% | 40.43B | 2 |
| 129 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 409 | 0 | 3,398 | 0.4% | 31.59B | 6 |
| 130 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 405 | +4 | 42,406 | 0.3% | 11.17B | 1 |
| 131 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 396 | +7 | 112,991 | 0.2% | 7.29B | 2 |
| 132 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 366 | -18 | 38,340 | 0.3% | 27.23B | 3 |
| 133 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 366 | +11 | 22,617 | 0.3% | 9.24B | 2 |
| 134 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 363 | +32 | 8,937 | 0.3% | 9.57B | 1 |
| 135 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 351 | -4 | 45,068 | 0.2% | 7.70B | 5 |
| 136 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 323 | -16 | 4,847 | 0.3% | 8.03B | 3 |
| 137 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 315 | +28 | 17,028 | 0.3% | 7.29B | 2 |
| 138 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 290 | +5 | 70,942 | 0.2% | 8.03B | 3 |
| 139 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 284 | +8 | 2,045 | 0.3% | — | 1 |
| 140 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 265 | +22 | 233,986 | 0.1% | — | 2 |
| 141 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 252 | +1 | 3,007 | 0.2% | 3.02B | 1 |
| 142 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 248 | +20 | 13,024 | 0.2% | 70.55B | 2 |
| 143 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 237 | +27 | 107,611 | 0.1% | — | 3 |
| 144 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 222 | +2 | 322,575 | 0.1% | 7.24B | 2 |
| 145 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 192 | -18 | 639 | 0.2% | 437.8M | 1 |
| 146 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 167 | -12 | 5,397 | 0.2% | 437.8M | 1 |
| 147 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 152 | +15 | 1,062 | 0.2% | 7.24B | 1 |
| 148 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 148 | +7 | 4,801 | 0.1% | — | 1 |
| 149 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 145 | +4 | 4,629 | 0.1% | — | 1 |
| 150 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 137 | +1 | 1,523 | 0.1% | 1.62B | 1 |
| 151 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 137 | -3 | 1,469 | 0.1% | 560.9M | 1 |
| 152 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 136 | +24 | 19,909 | 0.1% | 68.98B | 2 |
| 153 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 125 | -3 | 28,624 | 0.1% | 46.70B | 6 |
| 154 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 125 | -7 | 398 | 0.1% | 437.8M | 1 |
| 155 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 118 | 0 | 7,605 | 0.1% | 31.58B | 6 |
| 156 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 117 | +2 | 78,756 | 0.1% | — | 1 |
| 157 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 116 | 0 | 29,964 | 0.1% | 1.01B | 1 |
| 158 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 116 | -14 | 330 | 0.1% | 437.8M | 1 |
| 159 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 114 | 0 | 111,782 | 0.1% | 7.54B | 3 |
| 160 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 114 | -8 | 430 | 0.1% | 437.8M | 1 |
| 161 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 113 | +20 | 5,224 | 0.1% | 70.55B | 3 |
| 162 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 113 | -2 | 1,264 | 0.1% | 380.0M | 1 |
| 163 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 105 | 0 | 38,864 | 0.1% | 70.55B | 3 |
| 164 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 101 | 0 | 216 | 0.1% | 3.89B | 1 |
| 165 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 98 | 0 | 3,137 | 0.1% | 2.06B | 1 |
| 166 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 89 | +2 | 5,630 | 0.1% | — | 1 |
| 167 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 89 | +2 | 1,713 | 0.1% | 1.64B | 1 |
| 168 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 83 | +6 | 966 | 0.1% | — | 1 |
| 169 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 83 | +2 | 1,460 | 0.1% | 9.66B | 1 |
| 170 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 79 | -5 | 1,206 | 0.1% | 3.02B | 1 |
| 171 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 76 | -8 | 2,678 | 0.1% | — | 1 |
| 172 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 70 | -6 | 14,877 | 0.1% | 1.35B | 1 |
| 173 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 61 | -4 | 2,158 | 0.1% | 8.90B | 1 |
| 174 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 61 | -1 | 542 | 0.1% | 9.66B | 1 |
| 175 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 58 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 176 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 57 | 0 | 131 | 0.1% | 4.33B | 1 |
| 177 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 47 | -1 | 3,763 | 0.0% | 8.19B | 1 |
| 178 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 43 | 0 | 664 | 0.0% | 6.25B | 2 |
| 179 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 43 | +1 | 422 | 0.0% | 12.25B | 1 |
| 180 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 41 | -3 | 547,933 | 0.0% | 23.85B | 1 |
| 181 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 37 | +2 | 241 | 0.0% | 4.55B | 1 |
| 182 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 35 | +27 | 1,544 | 0.0% | 31.58B | 2 |
| 183 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 26 | 0 | 1,489 | 0.0% | 8.03B | 1 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 25 | -1 | 179 | 0.0% | 7.24B | 1 |
| 185 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 22 | -1 | 627 | 0.0% | 1.35B | 1 |
| 186 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 10 | +2 | 306,793 | 0.0% | 1.47B | 4 |
| 187 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 10 | 0 | 6,181 | 0.0% | 12.25B | 3 |
| 188 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | +3 | 893,766 | 0.0% | 186.1M | 4 |
| 189 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 190 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 4 | +1 | 2,176 | 0.0% | 47.00B | 2 |
| 191 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | 0 | 68,909 | 0.0% | 7.11B | 1 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 7,038,448 | 308,740,206 | 27 | 2.3% |
| 2 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 166,730 | 6,702,941 | 14 | 2.5% |
| 3 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 149,627 | 613,460 | 7 | 21.0% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 91,701 | 116,274 | 4 | 42.4% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 63,203 | 6,163,851 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 53,786 | 2,745,647 | 18 | 1.9% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 37,325 | 1,488,856 | 10 | 2.3% |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 20,378 | 591,559 | 13 | 2.9% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,943 | 614,325 | 5 | 2.8% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 16,273 | 1,340,611 | 6 | 1.1% |
| 11 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,646 | 383,774 | 13 | 2.4% |
| 12 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 10,079 | 871,763 | 3 | 1.0% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,228 | 88,151 | 4 | 4.9% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 7,739 | 460,879 | 6 | 1.4% |
| 15 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,805 | 166,164 | 5 | 2.2% |
| 16 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,577 | 210,299 | 3 | 1.8% |
| 17 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,765 | 18,322 | 2 | 4.0% |
| 18 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 4,334 | 1,167,834 | 4 | 0.3% |
| 19 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 4,158 | 499,945 | 3 | 0.7% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 3,933 | 705,141 | 2 | 0.5% |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,888 | 407,184 | 12 | 0.8% |
| 22 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 3,218 | 85,349 | 2 | 1.7% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,972 | 109,705 | 2 | 1.4% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,921 | 2,167,967 | 9 | 0.1% |
| 25 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 2,843 | 665,740 | 2 | 0.4% |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,646 | 173,798 | 4 | 1.0% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 776 | 94,653 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 159 | 727,439 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,377,462 | 63,176,608 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 145,780 | 477,667 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 91,139 | 103,727 | 14 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 43,067 | 4,334,933 | 18 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 27,091 | 4,723,660 | 22 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 23,451 | 758,965 | 23 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 12,446 | 261,770 | 30 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 8,509 | 87,336 | 37 |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,546 | 144,128 | 43 |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 5,538 | 50,558 | 44 |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 5,253 | 28,678 | 50 |
| 12 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 4,785 | 125,312 | 55 |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,415 | 159,893 | 56 |
| 14 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 4,178 | 113,000 | 58 |
| 15 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 3,931 | 61,066 | 60 |
| 16 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,711 | 382,566 | 62 |
| 17 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 3,696 | 806,328 | 63 |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,257 | 6,589 | 65 |
| 19 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 3,218 | 85,349 | 67 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,843 | 73,383 | 73 |
| 21 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,688 | 98,249 | 77 |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,443 | 105,363 | 79 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,479 | 360,444 | 91 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,451 | 161,992 | 94 |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,300 | 60,262 | 101 |
| 26 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,292 | 181,501 | 102 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 148 | 4,801 | 148 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 114 | 111,782 | 159 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 42.4% | 91,701 | 116,274 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 21.0% | 149,627 | 613,460 | 3 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 4.9% | 9,228 | 88,151 | 13 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.0% | 4,765 | 18,322 | 17 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.9% | 20,378 | 591,559 | 8 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,943 | 614,325 | 9 |
| 7 | [speakleash](https://huggingface.co/speakleash) | 2.5% | 166,730 | 6,702,941 | 2 |
| 8 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,646 | 383,774 | 11 |
| 9 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.3% | 37,325 | 1,488,856 | 7 |
| 10 | [mistralai](https://huggingface.co/mistralai) | 2.3% | 7,038,448 | 308,740,206 | 1 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,805 | 166,164 | 15 |
| 12 | [utter-project](https://huggingface.co/utter-project) | 1.9% | 53,786 | 2,745,647 | 6 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.8% | 5,577 | 210,299 | 16 |
| 14 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 1.7% | 3,218 | 85,349 | 22 |
| 15 | [TildeAI](https://huggingface.co/TildeAI) | 1.4% | 2,972 | 109,705 | 23 |
| 16 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.4% | 7,739 | 460,879 | 14 |
| 17 | [PleIAs](https://huggingface.co/PleIAs) | 1.1% | 16,273 | 1,340,611 | 10 |
| 18 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.0% | 10,079 | 871,763 | 12 |
| 19 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 63,203 | 6,163,851 | 5 |
| 20 | [croissantllm](https://huggingface.co/croissantllm) | 1.0% | 2,646 | 173,798 | 26 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.8% | 3,888 | 407,184 | 21 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.7% | 4,158 | 499,945 | 19 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 3,933 | 705,141 | 20 |
| 24 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 776 | 94,653 | 27 |
| 25 | [Voicelab](https://huggingface.co/Voicelab) | 0.4% | 2,843 | 665,740 | 25 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.3% | 4,334 | 1,167,834 | 18 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,921 | 2,167,967 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 159 | 727,439 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
