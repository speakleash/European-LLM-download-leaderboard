# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-17
- **Generated at:** 2026-12-17T12:42:00Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,436,948 | +48,953 | 63,355,495 | 3.8% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 859,404 | +5,359 | 67,882,782 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 704,802 | +409 | 5,307,856 | 13.0% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 602,456 | -23,582 | 7,228,659 | 8.2% | 4.68B | 1 |
| 5 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 463,378 | 0 | 482,962 | 79.5% | — | 2 |
| 6 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 390,681 | -4,334 | 46,964,721 | 0.8% | 7.24B | 2 |
| 7 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 311,620 | -2,540 | 33,192,362 | 0.9% | 46.70B | 2 |
| 8 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 269,952 | +2,849 | 2,864,272 | 9.1% | 8.92B | 6 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 258,048 | +4,223 | 6,202,996 | 4.1% | 3.85B | 7 |
| 10 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 213,041 | +9,220 | 8,828,158 | 2.4% | 8.02B | 1 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 199,697 | +2,181 | 5,254,769 | 3.7% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 159,513 | +8,276 | 491,906 | 26.9% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 98,623 | +3,849 | 111,211 | 46.7% | 31.59B | 6 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 88,211 | +91 | 7,826,379 | 1.1% | 23.57B | 2 |
| 15 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 86,640 | -4,918 | 5,757,942 | 1.5% | 24.01B | 1 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 75,481 | -400 | 16,768,751 | 0.4% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 49,220 | -268 | 803,737 | 5.4% | 119.40B | 3 |
| 18 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 34,838 | -4,015 | 4,336,068 | 0.8% | 11.34B | 11 |
| 19 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 33,543 | 0 | 33,568 | 25.1% | 11.17B | 8 |
| 20 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 33,023 | -1,514 | 11,334,636 | 0.3% | 140.63B | 2 |
| 21 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 28,632 | -371 | 401,488 | 5.7% | 24.01B | 2 |
| 22 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 25,787 | -676 | 4,725,928 | 0.5% | 8.05B | 2 |
| 23 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 23,632 | +566 | 287,219 | 6.1% | 4.76B | 8 |
| 24 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 21,983 | -1,144 | 760,173 | 2.6% | 7.77B | 5 |
| 25 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 18,784 | +228 | 1,143,020 | 1.5% | 127.70B | 2 |
| 26 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,894 | 0 | 23,817 | 13.6% | 11.17B | 8 |
| 27 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,718 | -50 | 820,223 | 1.7% | 11.25B | 10 |
| 28 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,534 | +132 | 102,971 | 6.7% | — | 5 |
| 29 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,290 | +36 | 4,960,678 | 0.3% | 122.61B | 1 |
| 30 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 11,415 | -257 | 262,241 | 3.2% | — | 1 |
| 31 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 10,060 | -485 | 760,961 | 1.2% | 8.90B | 5 |
| 32 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,916 | -61 | 154,023 | 3.9% | — | 2 |
| 33 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,231 | +24 | 74,889 | 5.3% | 1.60B | 10 |
| 34 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 8,843 | -129 | 171,149 | 3.3% | 9.15B | 1 |
| 35 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 8,625 | +150 | 87,866 | 4.6% | 9.09B | 1 |
| 36 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,512 | +7 | 5,401,291 | 0.2% | 22.25B | 1 |
| 37 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 8,117 | -265 | 534,667 | 1.3% | 7.24B | 8 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,724 | +75 | 32,152 | 5.8% | 3.83B | 5 |
| 39 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,297 | -55 | 1,006,192 | 0.7% | 24.26B | 1 |
| 40 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,796 | -107 | 138,625 | 2.8% | 7.48B | 10 |
| 41 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,160 | -108 | 954,780 | 0.6% | 1.66B | 1 |
| 42 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 6,094 | +612 | 159,970 | 2.3% | 2.25B | 7 |
| 43 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,087 | -188 | 35,801 | 4.5% | 22.64B | 1 |
| 44 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,669 | +159 | 558,217 | 0.9% | 70.60B | 2 |
| 45 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 5,552 | +2 | 50,745 | 3.7% | 13.29B | 3 |
| 46 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,550 | +17 | 144,507 | 2.3% | 2.89B | 1 |
| 47 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,464 | +14 | 165,382 | 2.1% | 351.6M | 1 |
| 48 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,435 | +44 | 813,467 | 0.6% | 23.57B | 2 |
| 49 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,318 | +4 | 28,892 | 4.1% | 4.30B | 2 |
| 50 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,104 | -259 | 22,950 | 4.2% | 1.51B | 6 |
| 51 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 5,036 | +102 | 175,666 | 1.8% | 11.17B | 16 |
| 52 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,017 | +39 | 146,459 | 2.0% | 7.40B | 3 |
| 53 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,898 | +109 | 113,860 | 2.3% | 7.45B | 1 |
| 54 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 4,786 | +37 | 125,676 | 2.1% | 8.42B | 7 |
| 55 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,777 | -61 | 610,693 | 0.7% | 22.64B | 1 |
| 56 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 4,477 | +107 | 807,192 | 0.5% | — | 3 |
| 57 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,434 | +24 | 160,201 | 1.7% | 7.24B | 4 |
| 58 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 4,338 | +171 | 86,499 | 2.3% | 7.04B | 4 |
| 59 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,153 | -792 | 504,559 | 0.7% | 9.15B | 1 |
| 60 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,932 | -50 | 41,150 | 2.8% | 72.01B | 4 |
| 61 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,866 | +19 | 129,360 | 1.7% | 8.54B | 2 |
| 62 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,737 | +172 | 675,373 | 0.5% | 7.45B | 2 |
| 63 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,723 | +48 | 382,825 | 0.8% | 7.24B | 8 |
| 64 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,546 | +71 | 84,993 | 1.9% | 7.45B | 1 |
| 65 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,386 | -15 | 5,051,480 | 0.1% | 122.61B | 1 |
| 66 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,270 | +9 | 26,257 | 2.6% | 27.43B | 3 |
| 67 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,202 | 0 | 6,753 | 3.0% | 3.93B | 2 |
| 68 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,090 | -41 | 44,965 | 2.1% | 2.61B | 3 |
| 69 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 3,043 | +45 | 61,321 | 1.9% | 8.03B | 7 |
| 70 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 3,008 | -30 | 42,732 | 2.1% | 56.7M | 1 |
| 71 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,903 | +15 | 99,959 | 1.5% | 2.89B | 1 |
| 72 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,828 | +1 | 73,573 | 1.6% | 14.08B | 1 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,770 | +6 | 92,383 | 1.4% | 2.22B | 1 |
| 74 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,761 | -30 | 24,324 | 2.2% | 12.19B | 2 |
| 75 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 2,665 | -156 | 27,425 | 2.1% | 572.6M | 5 |
| 76 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,440 | +6 | 159,995 | 0.9% | 23.57B | 2 |
| 77 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,323 | -34 | 105,425 | 1.1% | 30.68B | 1 |
| 78 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,281 | +58 | 57,866 | 1.4% | 7.77B | 3 |
| 79 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,185 | -49 | 98,376 | 1.1% | 8.03B | 10 |
| 80 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,062 | -58 | 422,617 | 0.4% | 353.4M | 1 |
| 81 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,929 | -215 | 3,458 | 1.9% | 9.15B | 2 |
| 82 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,881 | +5 | 177,356 | 0.7% | 11.51B | 9 |
| 83 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,880 | +148 | 16,921 | 1.6% | 4.33B | 3 |
| 84 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,804 | +317 | 11,425 | 1.6% | 28.84B | 3 |
| 85 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,756 | -64 | 418,887 | 0.3% | 1.20B | 1 |
| 86 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,712 | -82 | 403,698 | 0.3% | 3.21B | 1 |
| 87 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,629 | +27 | 47,012 | 1.1% | 12.19B | 2 |
| 88 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,535 | +4 | 56,728 | 1.0% | 7.24B | 5 |
| 89 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,506 | +52 | 220,874 | 0.5% | 12.19B | 3 |
| 90 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,459 | -40 | 53,904 | 0.9% | 9.24B | 4 |
| 91 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,445 | +4 | 55,385 | 0.9% | 7.24B | 1 |
| 92 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,382 | -51 | 11,867 | 1.2% | 9.82B | 1 |
| 93 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,378 | -48 | 360,469 | 0.3% | — | 3 |
| 94 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,355 | -44 | 162,020 | 0.5% | 1.10B | 1 |
| 95 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,344 | -1 | 13,998 | 1.2% | 40.43B | 2 |
| 96 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,331 | +22 | 60,354 | 0.8% | 1.35B | 3 |
| 97 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,314 | -42 | 36,926 | 1.0% | 22.64B | 1 |
| 98 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,287 | -44 | 188,671 | 0.4% | 6.74B | 1 |
| 99 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,269 | -43 | 305,323 | 0.3% | 6.74B | 2 |
| 100 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,237 | +6 | 232,451 | 0.4% | 35.13B | 4 |
| 101 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,234 | -44 | 149,336 | 0.5% | 13.02B | 1 |
| 102 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,229 | -18 | 98,092 | 0.6% | 1.35B | 8 |
| 103 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,229 | +34 | 14,864 | 1.1% | 9.15B | 1 |
| 104 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,192 | -59 | 181,526 | 0.4% | 12.25B | 6 |
| 105 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,139 | +2 | 25,391 | 0.9% | 11.17B | 5 |
| 106 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,132 | +24 | 456,148 | 0.2% | 40.43B | 1 |
| 107 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,100 | +9 | 33,099 | 0.8% | 11.17B | 5 |
| 108 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 902 | +77 | 45,912 | 0.6% | 12.25B | 3 |
| 109 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 898 | -7 | 23,170 | 0.7% | 9.24B | 2 |
| 110 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 891 | +10 | 28,973 | 0.7% | 9.24B | 2 |
| 111 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 825 | -4 | 57,883 | 0.5% | 7.55B | 1 |
| 112 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 819 | +161 | 2,618 | 0.8% | 852,480 | 2 |
| 113 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 814 | -17 | 6,631 | 0.8% | 11.51B | 5 |
| 114 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 729 | -19 | 2,588 | 0.7% | 608.3M | 1 |
| 115 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 606 | 0 | 830 | 0.6% | 9.09B | 1 |
| 116 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 602 | +24 | 12,910 | 0.5% | 27.23B | 2 |
| 117 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 598 | -3 | 22,888 | 0.5% | 2.61B | 2 |
| 118 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 595 | 0 | 32,575 | 0.4% | 33.12B | 1 |
| 119 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 589 | +2 | 21,573 | 0.5% | 3.20B | 2 |
| 120 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 583 | +83 | 87,755 | 0.3% | 9.15B | 1 |
| 121 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 570 | +3 | 41,775 | 0.4% | 70.55B | 3 |
| 122 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 546 | +4 | 35,343 | 0.4% | 14.03B | 1 |
| 123 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 523 | 0 | 33,518 | 0.4% | 40.43B | 2 |
| 124 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 522 | -6 | 4,370 | 0.5% | 30.68B | 1 |
| 125 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 508 | +2 | 3,391 | 0.5% | 4.02B | 2 |
| 126 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 495 | -10 | 17,680 | 0.4% | 1.54B | 4 |
| 127 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 466 | +14 | 39,949 | 0.3% | 7.48B | 2 |
| 128 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 446 | +37 | 3,435 | 0.4% | 31.59B | 6 |
| 129 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 444 | -19 | 10,291 | 0.4% | 4.30B | 3 |
| 130 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 423 | +47 | 9,029 | 0.4% | 9.57B | 1 |
| 131 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 404 | -4 | 3,370 | 0.4% | 40.43B | 2 |
| 132 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 402 | +1 | 113,011 | 0.2% | 7.29B | 2 |
| 133 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 402 | -3 | 42,423 | 0.3% | 11.17B | 1 |
| 134 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 361 | +4 | 45,082 | 0.2% | 7.70B | 5 |
| 135 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 320 | 0 | 17,039 | 0.3% | 7.29B | 2 |
| 136 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 302 | -13 | 38,348 | 0.2% | 27.23B | 3 |
| 137 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 299 | +2 | 2,061 | 0.3% | — | 1 |
| 138 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 298 | +4 | 234,033 | 0.1% | — | 2 |
| 139 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 279 | -7 | 70,966 | 0.2% | 8.03B | 3 |
| 140 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 274 | 0 | 107,660 | 0.1% | — | 3 |
| 141 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 272 | -17 | 4,851 | 0.3% | 8.03B | 3 |
| 142 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 254 | +4 | 13,038 | 0.2% | 70.55B | 2 |
| 143 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 238 | +14 | 322,596 | 0.1% | 7.24B | 2 |
| 144 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 237 | -24 | 3,022 | 0.2% | 3.02B | 1 |
| 145 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 181 | +5 | 19,959 | 0.2% | 68.98B | 2 |
| 146 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 165 | -1 | 639 | 0.2% | 437.8M | 1 |
| 147 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 162 | -6 | 5,399 | 0.2% | 437.8M | 1 |
| 148 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 157 | +6 | 4,647 | 0.1% | — | 1 |
| 149 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 150 | 0 | 1,063 | 0.1% | 7.24B | 1 |
| 150 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 148 | +5 | 4,812 | 0.1% | — | 1 |
| 151 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 137 | -1 | 1,471 | 0.1% | 560.9M | 1 |
| 152 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 130 | 0 | 1,526 | 0.1% | 1.62B | 1 |
| 153 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 129 | +2 | 404 | 0.1% | 437.8M | 1 |
| 154 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 125 | +7 | 5,239 | 0.1% | 70.55B | 3 |
| 155 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 122 | -1 | 28,632 | 0.1% | 46.70B | 6 |
| 156 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 119 | +1 | 7,606 | 0.1% | 31.58B | 6 |
| 157 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 118 | -4 | 78,764 | 0.1% | — | 1 |
| 158 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 116 | 0 | 333 | 0.1% | 437.8M | 1 |
| 159 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 114 | 0 | 111,782 | 0.1% | 7.54B | 3 |
| 160 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 111 | -1 | 432 | 0.1% | 437.8M | 1 |
| 161 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 101 | 0 | 216 | 0.1% | 3.89B | 1 |
| 162 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 100 | -4 | 38,871 | 0.1% | 70.55B | 3 |
| 163 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 100 | -4 | 1,264 | 0.1% | 380.0M | 1 |
| 164 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 96 | 0 | 3,139 | 0.1% | 2.06B | 1 |
| 165 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 90 | +1 | 5,635 | 0.1% | — | 1 |
| 166 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 85 | -2 | 1,469 | 0.1% | 9.66B | 1 |
| 167 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 84 | +3 | 973 | 0.1% | — | 1 |
| 168 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 82 | +3 | 1,721 | 0.1% | 1.64B | 1 |
| 169 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 80 | -27 | 29,968 | 0.1% | 1.01B | 1 |
| 170 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 79 | 0 | 1,211 | 0.1% | 3.02B | 1 |
| 171 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 71 | -6 | 2,680 | 0.1% | — | 1 |
| 172 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 67 | -2 | 14,877 | 0.1% | 1.35B | 1 |
| 173 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 63 | 0 | 547 | 0.1% | 9.66B | 1 |
| 174 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 62 | 0 | 2,163 | 0.1% | 8.90B | 1 |
| 175 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 58 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 176 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 55 | 0 | 133 | 0.1% | 4.33B | 1 |
| 177 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 54 | +7 | 547,946 | 0.0% | 23.85B | 1 |
| 178 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 47 | 0 | 671 | 0.0% | 6.25B | 2 |
| 179 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 46 | 0 | 3,767 | 0.0% | 8.19B | 1 |
| 180 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 43 | +1 | 424 | 0.0% | 12.25B | 1 |
| 181 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 41 | +4 | 1,550 | 0.0% | 31.58B | 2 |
| 182 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 37 | 0 | 241 | 0.0% | 4.55B | 1 |
| 183 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 26 | 0 | 1,491 | 0.0% | 8.03B | 1 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 26 | 0 | 180 | 0.0% | 7.24B | 1 |
| 185 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 22 | -1 | 628 | 0.0% | 1.35B | 1 |
| 186 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 14 | +4 | 6,185 | 0.0% | 12.25B | 3 |
| 187 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 8 | 0 | 306,793 | 0.0% | 1.47B | 4 |
| 188 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 893,766 | 0.0% | 186.1M | 4 |
| 189 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 4 | 0 | 2,176 | 0.0% | 47.00B | 2 |
| 190 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | 0 | 68,909 | 0.0% | 7.11B | 1 |
| 191 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 192 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 193 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 194 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 195 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0 | 0 | 0 | 0.0% | — | 0 |
| 196 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |
| 197 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 198 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 7,153,985 | 309,255,729 | 27 | 2.3% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 163,476 | 628,090 | 7 | 22.5% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 159,141 | 6,709,642 | 14 | 2.3% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 99,229 | 123,802 | 4 | 44.3% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 60,941 | 6,168,783 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 50,634 | 2,748,288 | 18 | 1.8% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 33,916 | 1,491,644 | 10 | 2.1% |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 21,879 | 593,696 | 13 | 3.2% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,977 | 615,676 | 5 | 2.8% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 14,819 | 1,341,267 | 6 | 1.0% |
| 11 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 12,181 | 874,226 | 3 | 1.3% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,671 | 384,530 | 13 | 2.4% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,231 | 88,696 | 4 | 4.9% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 6,816 | 461,348 | 6 | 1.2% |
| 15 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,791 | 166,546 | 5 | 2.2% |
| 16 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,613 | 210,707 | 3 | 1.8% |
| 17 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 5,230 | 1,168,844 | 4 | 0.4% |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,584 | 18,620 | 2 | 3.9% |
| 19 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 4,338 | 86,499 | 2 | 2.3% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 3,961 | 705,421 | 2 | 0.5% |
| 21 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 3,876 | 500,027 | 3 | 0.6% |
| 22 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,773 | 407,426 | 12 | 0.7% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,845 | 109,795 | 2 | 1.4% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,649 | 173,951 | 4 | 1.0% |
| 25 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 2,647 | 665,792 | 2 | 0.3% |
| 26 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,410 | 2,168,095 | 9 | 0.1% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 752 | 94,695 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 172 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,436,948 | 63,355,495 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 159,513 | 491,906 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 98,623 | 111,211 | 13 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 34,838 | 4,336,068 | 18 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 25,787 | 4,725,928 | 22 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 21,983 | 760,173 | 24 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 11,415 | 262,241 | 30 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 8,625 | 87,866 | 35 |
| 9 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 5,552 | 50,745 | 45 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,550 | 144,507 | 46 |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 5,318 | 28,892 | 49 |
| 12 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 4,898 | 113,860 | 53 |
| 13 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 4,786 | 125,676 | 54 |
| 14 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 4,477 | 807,192 | 56 |
| 15 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,434 | 160,201 | 57 |
| 16 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 4,338 | 86,499 | 58 |
| 17 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,723 | 382,825 | 63 |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,202 | 6,753 | 67 |
| 19 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 3,043 | 61,321 | 69 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,828 | 73,573 | 72 |
| 21 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,323 | 105,425 | 77 |
| 22 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,185 | 98,376 | 79 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,378 | 360,469 | 93 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,355 | 162,020 | 94 |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,331 | 60,354 | 96 |
| 26 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,192 | 181,526 | 104 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 148 | 4,812 | 150 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 114 | 111,782 | 159 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 44.3% | 99,229 | 123,802 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 22.5% | 163,476 | 628,090 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 4.9% | 9,231 | 88,696 | 13 |
| 4 | [domyn](https://huggingface.co/domyn) | 3.9% | 4,584 | 18,620 | 18 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3.2% | 21,879 | 593,696 | 8 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,977 | 615,676 | 9 |
| 7 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,671 | 384,530 | 12 |
| 8 | [speakleash](https://huggingface.co/speakleash) | 2.3% | 159,141 | 6,709,642 | 3 |
| 9 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 2.3% | 4,338 | 86,499 | 19 |
| 10 | [mistralai](https://huggingface.co/mistralai) | 2.3% | 7,153,985 | 309,255,729 | 1 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,791 | 166,546 | 15 |
| 12 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.1% | 33,916 | 1,491,644 | 7 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.8% | 5,613 | 210,707 | 16 |
| 14 | [utter-project](https://huggingface.co/utter-project) | 1.8% | 50,634 | 2,748,288 | 6 |
| 15 | [TildeAI](https://huggingface.co/TildeAI) | 1.4% | 2,845 | 109,795 | 23 |
| 16 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.3% | 12,181 | 874,226 | 11 |
| 17 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.2% | 6,816 | 461,348 | 14 |
| 18 | [PleIAs](https://huggingface.co/PleIAs) | 1.0% | 14,819 | 1,341,267 | 10 |
| 19 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 60,941 | 6,168,783 | 5 |
| 20 | [croissantllm](https://huggingface.co/croissantllm) | 1.0% | 2,649 | 173,951 | 24 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.7% | 3,773 | 407,426 | 22 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.6% | 3,876 | 500,027 | 21 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 3,961 | 705,421 | 20 |
| 24 | [LeoLM](https://huggingface.co/LeoLM) | 0.4% | 5,230 | 1,168,844 | 17 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 752 | 94,695 | 27 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.3% | 2,647 | 665,792 | 25 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,410 | 2,168,095 | 26 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 172 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
