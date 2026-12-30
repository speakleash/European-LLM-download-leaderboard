# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-30
- **Generated at:** 2026-12-30T13:58:01Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,161,321 | -29,342 | 63,967,137 | 3.4% | 7.25B | 2 |
| 2 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 809,207 | +13,885 | 838,919 | 86.2% | — | 2 |
| 3 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 798,945 | -5,052 | 68,194,340 | 1.2% | 7.24B | 1 |
| 4 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 598,436 | -9,838 | 5,530,572 | 10.6% | 13.95B | 6 |
| 5 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 307,480 | +874 | 3,001,712 | 9.9% | 8.92B | 6 |
| 6 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 300,669 | +1,896 | 6,351,093 | 4.7% | 3.85B | 7 |
| 7 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 289,554 | -2,673 | 8,945,917 | 3.2% | 8.02B | 1 |
| 8 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 284,735 | -2,349 | 33,308,623 | 0.9% | 46.70B | 2 |
| 9 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 257,159 | -5,411 | 47,037,189 | 0.5% | 7.24B | 2 |
| 10 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 219,031 | -29,737 | 7,256,044 | 3.0% | 4.68B | 1 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 182,445 | -3,988 | 5,319,967 | 3.4% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 147,432 | -1,189 | 589,516 | 21.4% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 102,874 | -407 | 156,623 | 40.1% | 31.59B | 6 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 88,357 | -147 | 7,866,119 | 1.1% | 23.57B | 2 |
| 15 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 81,231 | -629 | 5,789,466 | 1.4% | 24.01B | 1 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 74,025 | -918 | 16,801,836 | 0.4% | 12.25B | 3 |
| 17 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 50,255 | +16,733 | 659,443 | 6.6% | 22.64B | 1 |
| 18 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 49,356 | -521 | 814,583 | 5.4% | 119.40B | 3 |
| 19 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 47,656 | -61 | 50,830 | 31.6% | 11.17B | 8 |
| 20 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 34,518 | +458 | 419,623 | 6.6% | 24.01B | 2 |
| 21 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 28,557 | +251 | 4,739,668 | 0.6% | 8.05B | 2 |
| 22 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 28,046 | -56 | 4,343,043 | 0.6% | 11.34B | 11 |
| 23 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 22,370 | -217 | 11,337,888 | 0.2% | 140.63B | 2 |
| 24 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 20,089 | -77 | 1,150,824 | 1.6% | 127.70B | 2 |
| 25 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,815 | -109 | 827,756 | 1.8% | 11.25B | 10 |
| 26 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 13,499 | +967 | 769,315 | 1.6% | 8.90B | 5 |
| 27 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 13,314 | +325 | 291,921 | 3.4% | 4.76B | 8 |
| 28 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,122 | -126 | 4,966,432 | 0.3% | 122.61B | 1 |
| 29 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 13,058 | -1,168 | 762,350 | 1.5% | 7.77B | 5 |
| 30 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,883 | -18 | 107,407 | 6.2% | — | 5 |
| 31 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 10,429 | +1,880 | 820,594 | 1.1% | 23.57B | 2 |
| 32 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,100 | +211 | 78,721 | 5.7% | 1.60B | 10 |
| 33 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,362 | -45 | 157,132 | 3.6% | — | 2 |
| 34 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 9,281 | -64 | 90,380 | 4.9% | 9.09B | 1 |
| 35 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 9,129 | -18 | 165,005 | 3.4% | 2.25B | 7 |
| 36 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,103 | -226 | 174,668 | 3.3% | 9.15B | 1 |
| 37 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,306 | +733 | 1,010,430 | 0.7% | 24.26B | 1 |
| 38 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 8,130 | -151 | 25,761 | 6.5% | 11.17B | 8 |
| 39 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,725 | -127 | 5,404,496 | 0.1% | 22.25B | 1 |
| 40 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 7,683 | -38 | 151,341 | 3.1% | 7.40B | 3 |
| 41 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 7,331 | +1,815 | 89,584 | 3.9% | 7.04B | 4 |
| 42 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 7,271 | +261 | 140,843 | 3.0% | 7.48B | 10 |
| 43 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 6,872 | -34 | 31,526 | 5.2% | 4.30B | 2 |
| 44 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,799 | -146 | 33,833 | 5.1% | 3.83B | 5 |
| 45 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 6,295 | +1,450 | 678,269 | 0.8% | 7.45B | 2 |
| 46 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 6,158 | +1,100 | 809,368 | 0.7% | — | 3 |
| 47 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 6,118 | +1,051 | 115,987 | 2.8% | 7.45B | 1 |
| 48 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,444 | -66 | 560,431 | 0.8% | 70.60B | 2 |
| 49 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,437 | -27 | 146,867 | 2.2% | 2.89B | 1 |
| 50 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,359 | -21 | 167,750 | 2.0% | 351.6M | 1 |
| 51 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,315 | -231 | 127,858 | 2.3% | 8.42B | 7 |
| 52 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,100 | +43 | 163,710 | 1.9% | 23.57B | 2 |
| 53 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,898 | -81 | 43,409 | 3.4% | 72.01B | 4 |
| 54 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,688 | -61 | 52,373 | 3.1% | 13.29B | 3 |
| 55 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,656 | -21 | 176,894 | 1.7% | 11.17B | 16 |
| 56 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,574 | -981 | 262,472 | 1.3% | — | 1 |
| 57 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,547 | -58 | 24,264 | 3.7% | 1.51B | 6 |
| 58 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 4,477 | -248 | 535,748 | 0.7% | 7.24B | 8 |
| 59 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 4,341 | +9 | 64,086 | 2.6% | 8.03B | 7 |
| 60 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,314 | -11 | 162,046 | 1.6% | 7.24B | 4 |
| 61 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 4,288 | +133 | 26,792 | 3.4% | 12.19B | 2 |
| 62 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,051 | +628 | 86,380 | 2.2% | 7.45B | 1 |
| 63 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,876 | -36 | 384,741 | 0.8% | 7.24B | 8 |
| 64 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,818 | -7 | 130,935 | 1.7% | 8.54B | 2 |
| 65 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,478 | +10 | 19,116 | 2.9% | 4.33B | 3 |
| 66 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,357 | -18 | 5,052,865 | 0.1% | 122.61B | 1 |
| 67 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,002 | -126 | 8,044 | 2.8% | 3.93B | 2 |
| 68 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,961 | -108 | 35,922 | 2.2% | 22.64B | 1 |
| 69 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,811 | -9 | 101,190 | 1.4% | 2.89B | 1 |
| 70 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,794 | -6 | 74,793 | 1.6% | 14.08B | 1 |
| 71 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,725 | -13 | 93,566 | 1.4% | 2.22B | 1 |
| 72 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,690 | -731 | 27,016 | 2.1% | 27.43B | 3 |
| 73 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,648 | +28 | 90,076 | 1.4% | 9.15B | 1 |
| 74 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,619 | +28 | 99,668 | 1.3% | 8.03B | 10 |
| 75 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,491 | -82 | 46,079 | 1.7% | 2.61B | 3 |
| 76 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,465 | +57 | 222,175 | 0.8% | 12.19B | 3 |
| 77 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,447 | -215 | 955,110 | 0.2% | 1.66B | 1 |
| 78 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,437 | -75 | 58,909 | 1.5% | 7.77B | 3 |
| 79 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,343 | -158 | 43,674 | 1.6% | 56.7M | 1 |
| 80 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,110 | +12 | 11,919 | 1.9% | 28.84B | 3 |
| 81 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,045 | -49 | 505,482 | 0.3% | 9.15B | 1 |
| 82 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,036 | +157 | 423,564 | 0.4% | 353.4M | 1 |
| 83 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 1,959 | -34 | 28,100 | 1.5% | 572.6M | 5 |
| 84 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,936 | -2 | 26,474 | 1.5% | 11.17B | 5 |
| 85 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,885 | +2 | 34,158 | 1.4% | 11.17B | 5 |
| 86 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,775 | +3 | 177,772 | 0.6% | 11.51B | 9 |
| 87 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,649 | -10 | 47,410 | 1.1% | 12.19B | 2 |
| 88 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,631 | +94 | 233,355 | 0.5% | 35.13B | 4 |
| 89 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,478 | -2 | 57,379 | 0.9% | 7.24B | 5 |
| 90 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,452 | -17 | 12,557 | 1.3% | 9.82B | 1 |
| 91 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 1,447 | -40 | 105,899 | 0.7% | 30.68B | 1 |
| 92 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,388 | -3 | 55,984 | 0.9% | 7.24B | 1 |
| 93 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,377 | +138 | 419,429 | 0.3% | 1.20B | 1 |
| 94 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,355 | +1 | 14,641 | 1.2% | 40.43B | 2 |
| 95 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,250 | +8 | 60,901 | 0.8% | 1.35B | 3 |
| 96 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,221 | +7 | 3,088 | 1.2% | 852,480 | 2 |
| 97 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,214 | +118 | 404,111 | 0.2% | 3.21B | 1 |
| 98 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,212 | -11 | 456,701 | 0.2% | 40.43B | 1 |
| 99 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,162 | +8 | 29,426 | 0.9% | 9.24B | 2 |
| 100 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,146 | +7 | 58,559 | 0.7% | 7.55B | 1 |
| 101 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,108 | -21 | 98,610 | 0.6% | 1.35B | 8 |
| 102 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,091 | -77 | 3,637 | 1.1% | 9.15B | 2 |
| 103 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,041 | +9 | 23,537 | 0.8% | 2.61B | 2 |
| 104 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 902 | -10 | 23,291 | 0.7% | 9.24B | 2 |
| 105 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 899 | +3 | 3,087 | 0.9% | 608.3M | 1 |
| 106 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 830 | -15 | 46,172 | 0.6% | 12.25B | 3 |
| 107 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 815 | -3 | 6,745 | 0.8% | 11.51B | 5 |
| 108 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 780 | -50 | 54,151 | 0.5% | 9.24B | 4 |
| 109 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 759 | -52 | 162,233 | 0.3% | 1.10B | 1 |
| 110 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 753 | -45 | 37,178 | 0.5% | 22.64B | 1 |
| 111 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 699 | -47 | 360,665 | 0.2% | — | 3 |
| 112 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 691 | +2 | 13,114 | 0.6% | 27.23B | 2 |
| 113 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 659 | -53 | 188,845 | 0.2% | 6.74B | 1 |
| 114 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 659 | -13 | 32,883 | 0.5% | 33.12B | 1 |
| 115 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 634 | -47 | 305,503 | 0.2% | 6.74B | 2 |
| 116 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 619 | -4 | 35,650 | 0.5% | 14.03B | 1 |
| 117 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 611 | -49 | 149,503 | 0.2% | 13.02B | 1 |
| 118 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 596 | -36 | 181,710 | 0.2% | 12.25B | 6 |
| 119 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 586 | +17 | 3,518 | 0.6% | 4.02B | 2 |
| 120 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 579 | -6 | 42,045 | 0.4% | 70.55B | 3 |
| 121 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 523 | -3 | 4,589 | 0.5% | 30.68B | 1 |
| 122 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 494 | -9 | 21,638 | 0.4% | 3.20B | 2 |
| 123 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 493 | -72 | 14,906 | 0.4% | 9.15B | 1 |
| 124 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 449 | -9 | 40,078 | 0.3% | 7.48B | 2 |
| 125 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 429 | -6 | 113,178 | 0.2% | 7.29B | 2 |
| 126 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 401 | -27 | 33,630 | 0.3% | 40.43B | 2 |
| 127 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 388 | -4 | 42,614 | 0.3% | 11.17B | 1 |
| 128 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 383 | -16 | 17,797 | 0.3% | 1.54B | 4 |
| 129 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 373 | -6 | 45,235 | 0.3% | 7.70B | 5 |
| 130 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 368 | +17 | 71,179 | 0.2% | 8.03B | 3 |
| 131 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 341 | -6 | 9,132 | 0.3% | 9.57B | 1 |
| 132 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 322 | -22 | 17,222 | 0.3% | 7.29B | 2 |
| 133 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 322 | -1 | 10,427 | 0.3% | 4.30B | 3 |
| 134 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 290 | -14 | 234,138 | 0.1% | — | 2 |
| 135 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 283 | -28 | 13,180 | 0.2% | 70.55B | 2 |
| 136 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 278 | +3 | 3,456 | 0.3% | 40.43B | 2 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 256 | -6 | 107,744 | 0.1% | — | 3 |
| 138 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 237 | -7 | 322,713 | 0.1% | 7.24B | 2 |
| 139 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 232 | -5 | 4,779 | 0.2% | — | 1 |
| 140 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 205 | -26 | 4,934 | 0.2% | 8.03B | 3 |
| 141 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 195 | -8 | 2,108 | 0.2% | — | 1 |
| 142 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 195 | +7 | 28,766 | 0.2% | 46.70B | 6 |
| 143 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 193 | -22 | 3,052 | 0.2% | 3.02B | 1 |
| 144 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 189 | +5 | 20,020 | 0.2% | 68.98B | 2 |
| 145 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 169 | -2 | 5,320 | 0.2% | 70.55B | 3 |
| 146 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 154 | -16 | 38,411 | 0.1% | 27.23B | 3 |
| 147 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 151 | +3 | 5,442 | 0.1% | 437.8M | 1 |
| 148 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 138 | -5 | 1,500 | 0.1% | 560.9M | 1 |
| 149 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 135 | -2 | 3,435 | 0.1% | 31.59B | 6 |
| 150 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 134 | -16 | 655 | 0.1% | 437.8M | 1 |
| 151 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 115 | -1 | 420 | 0.1% | 437.8M | 1 |
| 152 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 114 | -14 | 4,841 | 0.1% | — | 1 |
| 153 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 114 | +1 | 452 | 0.1% | 437.8M | 1 |
| 154 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 112 | 0 | 351 | 0.1% | 437.8M | 1 |
| 155 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 105 | -27 | 1,101 | 0.1% | 7.24B | 1 |
| 156 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 98 | +4 | 3,186 | 0.1% | 2.06B | 1 |
| 157 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 97 | -2 | 38,924 | 0.1% | 70.55B | 3 |
| 158 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 96 | -9 | 30,037 | 0.1% | 1.01B | 1 |
| 159 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 94 | +2 | 7,610 | 0.1% | 31.58B | 6 |
| 160 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 93 | -4 | 78,801 | 0.1% | — | 1 |
| 161 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 90 | -3 | 5,668 | 0.1% | — | 1 |
| 162 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 89 | +1 | 2,740 | 0.1% | — | 1 |
| 163 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 87 | -1 | 1,562 | 0.1% | 1.62B | 1 |
| 164 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 81 | -2 | 1,295 | 0.1% | 380.0M | 1 |
| 165 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 80 | +4 | 997 | 0.1% | — | 1 |
| 166 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 78 | +1 | 1,240 | 0.1% | 3.02B | 1 |
| 167 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 76 | -2 | 276 | 0.1% | 3.89B | 1 |
| 168 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 72 | -1 | 1,746 | 0.1% | 1.64B | 1 |
| 169 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 64 | +1 | 2,187 | 0.1% | 8.90B | 1 |
| 170 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 63 | +3 | 1,499 | 0.1% | 9.66B | 1 |
| 171 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 62 | +1 | 14,914 | 0.1% | 1.35B | 1 |
| 172 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 58 | 0 | 576 | 0.1% | 9.66B | 1 |
| 173 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 51 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 174 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 47 | -3 | 703 | 0.0% | 6.25B | 2 |
| 175 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 46 | 0 | 3,782 | 0.0% | 8.19B | 1 |
| 176 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 43 | 0 | 258 | 0.0% | 4.55B | 1 |
| 177 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 41 | 0 | 1,552 | 0.0% | 31.58B | 2 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 40 | 0 | 547,946 | 0.0% | 23.85B | 1 |
| 179 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 40 | 0 | 444 | 0.0% | 12.25B | 1 |
| 180 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 28 | 0 | 111,782 | 0.0% | 7.54B | 3 |
| 181 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 24 | -1 | 1,508 | 0.0% | 8.03B | 1 |
| 182 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 23 | 0 | 641 | 0.0% | 1.35B | 1 |
| 183 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 23 | 0 | 6,199 | 0.0% | 12.25B | 3 |
| 184 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 23 | 0 | 150 | 0.0% | 4.33B | 1 |
| 185 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 21 | -1 | 191 | 0.0% | 7.24B | 1 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,649,444 | 311,619,697 | 27 | 2.1% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 150,659 | 726,709 | 7 | 18.2% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 147,264 | 6,759,280 | 14 | 2.1% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 103,144 | 169,220 | 4 | 38.3% |
| 5 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 79,781 | 2,806,398 | 18 | 2.7% |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 65,703 | 6,199,020 | 7 | 1.0% |
| 7 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 28,099 | 605,722 | 13 | 4.0% |
| 8 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 28,027 | 1,501,364 | 10 | 1.8% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 22,393 | 626,930 | 5 | 3.1% |
| 10 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 16,464 | 880,636 | 3 | 1.7% |
| 11 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 12,557 | 1,346,238 | 6 | 0.9% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,362 | 389,136 | 13 | 2.3% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,281 | 90,380 | 4 | 4.9% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 8,975 | 466,578 | 6 | 1.6% |
| 15 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 7,331 | 89,584 | 2 | 3.9% |
| 16 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 6,893 | 1,171,270 | 4 | 0.5% |
| 17 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,137 | 213,171 | 3 | 2.0% |
| 18 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,661 | 169,043 | 5 | 2.1% |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,454 | 20,601 | 2 | 3.7% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,113 | 707,454 | 2 | 0.5% |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,152 | 408,763 | 12 | 0.6% |
| 22 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,785 | 2,169,425 | 9 | 0.1% |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,443 | 175,066 | 4 | 0.9% |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 2,029 | 500,581 | 3 | 0.3% |
| 25 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 1,970 | 110,488 | 2 | 0.9% |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 1,333 | 666,168 | 2 | 0.2% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 617 | 94,910 | 7 | 0.3% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 69 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,161,321 | 63,967,137 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 147,432 | 589,516 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 102,874 | 156,623 | 13 |
| 4 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-22B-Instruct (2512) | 50,255 | 659,443 | 17 |
| 5 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.2 | 47,656 | 50,830 | 19 |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 28,557 | 4,739,668 | 21 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 13,058 | 762,350 | 29 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 9,281 | 90,380 | 34 |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 7B v1.0 | 7,683 | 151,341 | 40 |
| 10 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 7,331 | 89,584 | 41 |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 6,872 | 31,526 | 43 |
| 12 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.6 | 6,295 | 678,269 | 45 |
| 13 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 6,158 | 809,368 | 46 |
| 14 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,315 | 127,858 | 51 |
| 15 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,688 | 52,373 | 54 |
| 16 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 4,341 | 64,086 | 59 |
| 17 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,314 | 162,046 | 60 |
| 18 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,876 | 384,741 | 63 |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,002 | 8,044 | 67 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,794 | 74,793 | 70 |
| 21 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,619 | 99,668 | 74 |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 1,447 | 105,899 | 91 |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,250 | 60,901 | 95 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2512) | 830 | 46,172 | 106 |
| 25 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 759 | 162,233 | 109 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 699 | 360,665 | 111 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 114 | 4,841 | 152 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Magistral 24B reasoning | 40 | 547,946 | 178 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 38.3% | 103,144 | 169,220 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 18.2% | 150,659 | 726,709 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 4.9% | 9,281 | 90,380 | 13 |
| 4 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 4.0% | 28,099 | 605,722 | 7 |
| 5 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 3.9% | 7,331 | 89,584 | 15 |
| 6 | [domyn](https://huggingface.co/domyn) | 3.7% | 4,454 | 20,601 | 19 |
| 7 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3.1% | 22,393 | 626,930 | 9 |
| 8 | [utter-project](https://huggingface.co/utter-project) | 2.7% | 79,781 | 2,806,398 | 5 |
| 9 | [mii-llm](https://huggingface.co/mii-llm) | 2.3% | 11,362 | 389,136 | 12 |
| 10 | [speakleash](https://huggingface.co/speakleash) | 2.1% | 147,264 | 6,759,280 | 3 |
| 11 | [mistralai](https://huggingface.co/mistralai) | 2.1% | 6,649,444 | 311,619,697 | 1 |
| 12 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.1% | 5,661 | 169,043 | 18 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 2.0% | 6,137 | 213,171 | 17 |
| 14 | [BSC-LT](https://huggingface.co/BSC-LT) | 1.8% | 28,027 | 1,501,364 | 8 |
| 15 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.7% | 16,464 | 880,636 | 10 |
| 16 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.6% | 8,975 | 466,578 | 14 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 65,703 | 6,199,020 | 6 |
| 18 | [TildeAI](https://huggingface.co/TildeAI) | 0.9% | 1,970 | 110,488 | 25 |
| 19 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,443 | 175,066 | 23 |
| 20 | [PleIAs](https://huggingface.co/PleIAs) | 0.9% | 12,557 | 1,346,238 | 11 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.6% | 3,152 | 408,763 | 21 |
| 22 | [LeoLM](https://huggingface.co/LeoLM) | 0.5% | 6,893 | 1,171,270 | 16 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,113 | 707,454 | 20 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.3% | 2,029 | 500,581 | 24 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.3% | 617 | 94,910 | 27 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.2% | 1,333 | 666,168 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,785 | 2,169,425 | 22 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 69 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
