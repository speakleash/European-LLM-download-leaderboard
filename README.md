# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-13
- **Generated at:** 2026-12-13T21:08:53Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,336,496 | +19,760 | 63,008,083 | 3.7% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 850,684 | -6,559 | 67,750,493 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 674,303 | -641 | 5,222,311 | 12.7% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 642,059 | -1,841 | 7,215,640 | 8.8% | 4.68B | 1 |
| 5 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 345,730 | -9,128 | 46,880,291 | 0.7% | 7.24B | 2 |
| 6 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 333,707 | +17,950 | 349,766 | 74.2% | — | 2 |
| 7 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 319,716 | -1,965 | 33,151,829 | 1.0% | 46.70B | 2 |
| 8 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 271,117 | -1,462 | 2,835,702 | 9.2% | 8.92B | 6 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 252,700 | -148 | 6,166,769 | 4.0% | 3.85B | 7 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 188,089 | -2,502 | 5,223,503 | 3.5% | 24.01B | 2 |
| 11 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 178,823 | +9,172 | 8,789,369 | 2.0% | 8.02B | 1 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 145,948 | -2,605 | 477,464 | 25.3% | 12.77B | 4 |
| 13 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 105,964 | -4,550 | 5,746,147 | 1.8% | 24.01B | 1 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 88,765 | -1,133 | 7,817,360 | 1.1% | 23.57B | 2 |
| 15 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 84,256 | +3,593 | 96,844 | 42.8% | 31.59B | 6 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 79,133 | -2,241 | 16,759,664 | 0.5% | 12.25B | 3 |
| 17 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 54,835 | -1,837 | 4,331,103 | 1.2% | 11.34B | 11 |
| 18 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 48,615 | -130 | 799,223 | 5.4% | 119.40B | 3 |
| 19 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 35,161 | -797 | 11,329,835 | 0.3% | 140.63B | 2 |
| 20 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 30,064 | +10,586 | 30,073 | 23.1% | 11.17B | 8 |
| 21 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 28,455 | +284 | 397,424 | 5.7% | 24.01B | 2 |
| 22 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 28,207 | +544 | 4,722,709 | 0.6% | 8.05B | 2 |
| 23 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 23,158 | -840 | 757,995 | 2.7% | 7.77B | 5 |
| 24 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 21,784 | +126 | 283,644 | 5.7% | 4.76B | 8 |
| 25 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 19,050 | -539 | 22,989 | 15.5% | 11.17B | 8 |
| 26 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 17,767 | -19 | 1,140,312 | 1.4% | 127.70B | 2 |
| 27 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,418 | -134 | 818,302 | 1.8% | 11.25B | 10 |
| 28 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 13,852 | -394 | 261,451 | 3.8% | — | 1 |
| 29 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,215 | -87 | 4,959,102 | 0.3% | 122.61B | 1 |
| 30 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,624 | -113 | 100,967 | 6.3% | — | 5 |
| 31 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 10,952 | -439 | 760,126 | 1.3% | 8.90B | 5 |
| 32 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,440 | -81 | 152,393 | 3.7% | — | 2 |
| 33 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 8,982 | -279 | 534,188 | 1.4% | 7.24B | 8 |
| 34 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 8,762 | +187 | 73,754 | 5.0% | 1.60B | 10 |
| 35 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,703 | -40 | 5,400,286 | 0.2% | 22.25B | 1 |
| 36 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 8,543 | -508 | 169,916 | 3.2% | 9.15B | 1 |
| 37 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 8,124 | -170 | 86,942 | 4.3% | 9.09B | 1 |
| 38 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,515 | -104 | 1,005,399 | 0.7% | 24.26B | 1 |
| 39 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,406 | -769 | 954,472 | 0.7% | 1.66B | 1 |
| 40 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,109 | -300 | 30,362 | 5.5% | 3.83B | 5 |
| 41 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,805 | -157 | 35,654 | 5.0% | 22.64B | 1 |
| 42 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,629 | -183 | 557,351 | 0.9% | 70.60B | 2 |
| 43 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,519 | -118 | 504,341 | 0.9% | 9.15B | 1 |
| 44 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,517 | +3 | 164,642 | 2.1% | 351.6M | 1 |
| 45 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,511 | +3 | 143,719 | 2.3% | 2.89B | 1 |
| 46 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,450 | -30 | 22,731 | 4.4% | 1.51B | 6 |
| 47 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 5,426 | +18 | 50,304 | 3.6% | 13.29B | 3 |
| 48 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 5,265 | -30 | 136,569 | 2.2% | 7.48B | 10 |
| 49 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,231 | +232 | 28,542 | 4.1% | 4.30B | 2 |
| 50 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,121 | -437 | 610,354 | 0.7% | 22.64B | 1 |
| 51 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,075 | +72 | 812,584 | 0.6% | 23.57B | 2 |
| 52 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,925 | +16 | 145,848 | 2.0% | 7.40B | 3 |
| 53 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 4,740 | -230 | 124,957 | 2.1% | 8.42B | 7 |
| 54 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,683 | -1 | 174,957 | 1.7% | 11.17B | 16 |
| 55 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,438 | +88 | 157,885 | 1.7% | 2.25B | 7 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,333 | -11 | 159,519 | 1.7% | 7.24B | 4 |
| 57 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,124 | -26 | 13,872 | 3.6% | 40.43B | 2 |
| 58 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,057 | -370 | 40,730 | 2.9% | 72.01B | 4 |
| 59 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,860 | -14 | 128,866 | 1.7% | 8.54B | 2 |
| 60 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 3,822 | -77 | 60,798 | 2.4% | 8.03B | 7 |
| 61 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,721 | -12 | 382,351 | 0.8% | 7.24B | 8 |
| 62 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,462 | -45 | 5,051,029 | 0.1% | 122.61B | 1 |
| 63 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,262 | -72 | 44,673 | 2.3% | 2.61B | 3 |
| 64 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,227 | +8 | 26,120 | 2.6% | 27.43B | 3 |
| 65 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,216 | +1,193 | 111,910 | 1.5% | 7.45B | 1 |
| 66 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,202 | -9 | 27,180 | 2.5% | 572.6M | 5 |
| 67 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 3,166 | -88 | 42,375 | 2.2% | 56.7M | 1 |
| 68 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,061 | -101 | 6,200 | 2.9% | 3.93B | 2 |
| 69 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,931 | -85 | 24,041 | 2.4% | 12.19B | 2 |
| 70 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,912 | -11 | 99,571 | 1.5% | 2.89B | 1 |
| 71 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,853 | +2 | 73,207 | 1.6% | 14.08B | 1 |
| 72 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,775 | -2 | 92,015 | 1.4% | 2.22B | 1 |
| 73 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 2,605 | +1,143 | 805,150 | 0.3% | — | 3 |
| 74 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,603 | +632 | 83,773 | 1.4% | 7.45B | 1 |
| 75 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,575 | -73 | 98,051 | 1.3% | 8.03B | 10 |
| 76 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,528 | -67 | 105,311 | 1.2% | 30.68B | 1 |
| 77 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,474 | -93 | 57,461 | 1.6% | 7.77B | 3 |
| 78 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,420 | -39 | 159,808 | 0.9% | 23.57B | 2 |
| 79 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,323 | -57 | 422,345 | 0.4% | 353.4M | 1 |
| 80 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,170 | +21 | 3,283 | 2.1% | 9.15B | 2 |
| 81 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,124 | -112 | 403,560 | 0.4% | 3.21B | 1 |
| 82 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,106 | -73 | 418,738 | 0.4% | 1.20B | 1 |
| 83 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 1,783 | +1,218 | 83,892 | 1.0% | 7.04B | 4 |
| 84 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,776 | +685 | 673,219 | 0.2% | 7.45B | 2 |
| 85 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,738 | +26 | 177,061 | 0.6% | 11.51B | 9 |
| 86 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,696 | +2 | 16,563 | 1.5% | 4.33B | 3 |
| 87 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,649 | -65 | 53,843 | 1.1% | 9.24B | 4 |
| 88 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,594 | -79 | 360,420 | 0.3% | — | 3 |
| 89 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,556 | -108 | 11,637 | 1.4% | 9.82B | 1 |
| 90 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,552 | +2 | 46,846 | 1.1% | 12.19B | 2 |
| 91 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,542 | -3 | 56,528 | 1.0% | 7.24B | 5 |
| 92 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,541 | -54 | 161,961 | 0.6% | 1.10B | 1 |
| 93 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,529 | -78 | 14,718 | 1.3% | 9.15B | 1 |
| 94 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,507 | -49 | 36,872 | 1.1% | 22.64B | 1 |
| 95 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,470 | -53 | 188,615 | 0.5% | 6.74B | 1 |
| 96 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,467 | -50 | 305,277 | 0.4% | 6.74B | 2 |
| 97 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,451 | -2 | 55,198 | 0.9% | 7.24B | 1 |
| 98 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,434 | -8 | 220,672 | 0.4% | 12.19B | 3 |
| 99 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,429 | -51 | 149,290 | 0.6% | 13.02B | 1 |
| 100 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,392 | -48 | 181,488 | 0.5% | 12.25B | 6 |
| 101 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,363 | +23 | 10,939 | 1.2% | 28.84B | 3 |
| 102 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,229 | -15 | 232,271 | 0.4% | 35.13B | 4 |
| 103 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,228 | 0 | 60,086 | 0.8% | 1.35B | 3 |
| 104 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,157 | 0 | 97,891 | 0.6% | 1.35B | 8 |
| 105 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,141 | +391 | 25,268 | 0.9% | 11.17B | 5 |
| 106 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,103 | -15 | 455,984 | 0.2% | 40.43B | 1 |
| 107 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,081 | +2 | 32,973 | 0.8% | 11.17B | 5 |
| 108 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 923 | -7 | 87,599 | 0.5% | 9.15B | 1 |
| 109 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 849 | -12 | 57,795 | 0.5% | 7.55B | 1 |
| 110 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 807 | -3 | 45,689 | 0.6% | 12.25B | 3 |
| 111 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 799 | +500 | 6,555 | 0.7% | 11.51B | 5 |
| 112 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 737 | -6 | 2,484 | 0.7% | 608.3M | 1 |
| 113 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 703 | -73 | 787 | 0.7% | 9.09B | 1 |
| 114 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 605 | +3 | 32,505 | 0.5% | 33.12B | 1 |
| 115 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 590 | -10 | 41,710 | 0.4% | 70.55B | 3 |
| 116 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 550 | +22 | 22,793 | 0.4% | 2.61B | 2 |
| 117 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 550 | -6 | 35,273 | 0.4% | 14.03B | 1 |
| 118 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 543 | -4 | 17,654 | 0.5% | 1.54B | 4 |
| 119 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 526 | +13 | 4,308 | 0.5% | 30.68B | 1 |
| 120 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 498 | +113 | 33,472 | 0.4% | 40.43B | 2 |
| 121 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 497 | +23 | 28,556 | 0.4% | 9.24B | 2 |
| 122 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 480 | -11 | 10,237 | 0.4% | 4.30B | 3 |
| 123 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 464 | +351 | 3,344 | 0.4% | 4.02B | 2 |
| 124 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 444 | -19 | 21,369 | 0.4% | 3.20B | 2 |
| 125 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 409 | -8 | 3,349 | 0.4% | 40.43B | 2 |
| 126 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 409 | 0 | 3,398 | 0.4% | 31.59B | 6 |
| 127 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 402 | +4 | 42,390 | 0.3% | 11.17B | 1 |
| 128 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 392 | -13 | 38,337 | 0.3% | 27.23B | 3 |
| 129 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 379 | +17 | 2,174 | 0.4% | 852,480 | 2 |
| 130 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 365 | +24 | 112,950 | 0.2% | 7.29B | 2 |
| 131 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 361 | +10 | 22,592 | 0.3% | 9.24B | 2 |
| 132 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 344 | -11 | 4,835 | 0.3% | 8.03B | 3 |
| 133 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 334 | +17 | 12,606 | 0.3% | 27.23B | 2 |
| 134 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 330 | -5 | 8,878 | 0.3% | 9.57B | 1 |
| 135 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 294 | +51 | 39,766 | 0.2% | 7.48B | 2 |
| 136 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 282 | -3 | 16,990 | 0.2% | 7.29B | 2 |
| 137 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 277 | +28 | 44,986 | 0.2% | 7.70B | 5 |
| 138 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 274 | +55 | 2,035 | 0.3% | — | 1 |
| 139 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 273 | -4 | 70,914 | 0.2% | 8.03B | 3 |
| 140 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 257 | -2 | 3,003 | 0.2% | 3.02B | 1 |
| 141 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 231 | -20 | 233,941 | 0.1% | — | 2 |
| 142 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 228 | -5 | 12,994 | 0.2% | 70.55B | 2 |
| 143 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 216 | -7 | 322,563 | 0.1% | 7.24B | 2 |
| 144 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 211 | -2 | 633 | 0.2% | 437.8M | 1 |
| 145 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 201 | -18 | 107,559 | 0.1% | — | 3 |
| 146 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 187 | -2 | 5,394 | 0.2% | 437.8M | 1 |
| 147 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 143 | -6 | 28,623 | 0.1% | 46.70B | 6 |
| 148 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 139 | +1 | 1,464 | 0.1% | 560.9M | 1 |
| 149 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 139 | -1 | 4,615 | 0.1% | — | 1 |
| 150 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 139 | -3 | 398 | 0.1% | 437.8M | 1 |
| 151 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 137 | -10 | 330 | 0.1% | 437.8M | 1 |
| 152 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 135 | +8 | 1,513 | 0.1% | 1.62B | 1 |
| 153 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 135 | +1 | 4,785 | 0.1% | — | 1 |
| 154 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 134 | 0 | 1,043 | 0.1% | 7.24B | 1 |
| 155 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 123 | -15 | 430 | 0.1% | 437.8M | 1 |
| 156 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 119 | -12 | 78,747 | 0.1% | — | 1 |
| 157 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 118 | -9 | 29,964 | 0.1% | 1.01B | 1 |
| 158 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 118 | 0 | 7,605 | 0.1% | 31.58B | 6 |
| 159 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 114 | -10 | 111,782 | 0.1% | 7.54B | 3 |
| 160 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 112 | +5 | 1,253 | 0.1% | 380.0M | 1 |
| 161 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 107 | -32 | 19,868 | 0.1% | 68.98B | 2 |
| 162 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 105 | -10 | 38,861 | 0.1% | 70.55B | 3 |
| 163 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 101 | -2 | 3,133 | 0.1% | 2.06B | 1 |
| 164 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 101 | -17 | 216 | 0.1% | 3.89B | 1 |
| 165 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 95 | -4 | 5,198 | 0.1% | 70.55B | 3 |
| 166 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 91 | -6 | 5,622 | 0.1% | — | 1 |
| 167 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 90 | -1 | 2,678 | 0.1% | — | 1 |
| 168 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 85 | 0 | 1,205 | 0.1% | 3.02B | 1 |
| 169 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 85 | 0 | 1,457 | 0.1% | 9.66B | 1 |
| 170 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 82 | +5 | 1,701 | 0.1% | 1.64B | 1 |
| 171 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 79 | +2 | 14,871 | 0.1% | 1.35B | 1 |
| 172 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 73 | +5 | 953 | 0.1% | — | 1 |
| 173 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 69 | +17 | 2,157 | 0.1% | 8.90B | 1 |
| 174 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 61 | -2 | 538 | 0.1% | 9.66B | 1 |
| 175 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 58 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 176 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 57 | 0 | 131 | 0.1% | 4.33B | 1 |
| 177 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 46 | 0 | 664 | 0.0% | 6.25B | 2 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 44 | +6 | 547,933 | 0.0% | 23.85B | 1 |
| 179 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 42 | -1 | 419 | 0.0% | 12.25B | 1 |
| 180 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 35 | 0 | 239 | 0.0% | 4.55B | 1 |
| 181 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 33 | 0 | 3,745 | 0.0% | 8.19B | 1 |
| 182 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 30 | 0 | 627 | 0.0% | 1.35B | 1 |
| 183 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 28 | -4 | 1,489 | 0.0% | 8.03B | 1 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 26 | -1 | 179 | 0.0% | 7.24B | 1 |
| 185 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 8 | -2 | 306,791 | 0.0% | 1.47B | 4 |
| 186 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 8 | 0 | 6,179 | 0.0% | 12.25B | 3 |
| 187 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 8 | 0 | 1,517 | 0.0% | 31.58B | 2 |
| 188 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 189 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | 0 | 68,909 | 0.0% | 7.11B | 1 |
| 190 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 3 | 0 | 2,175 | 0.0% | 47.00B | 2 |
| 191 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 192 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 1 | -2 | 893,763 | 0.0% | 186.1M | 4 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,859,877 | 308,229,904 | 27 | 2.2% |
| 2 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 175,004 | 6,689,826 | 14 | 2.6% |
| 3 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 149,629 | 612,876 | 7 | 21.0% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 84,791 | 109,364 | 4 | 40.5% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 64,606 | 6,161,189 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 57,646 | 2,744,225 | 18 | 2.0% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 36,352 | 1,486,584 | 10 | 2.3% |
| 8 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,931 | 613,039 | 5 | 2.8% |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 19,823 | 590,210 | 13 | 2.9% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 15,882 | 1,339,806 | 6 | 1.1% |
| 11 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,664 | 382,996 | 13 | 2.4% |
| 12 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 8,827 | 87,729 | 4 | 4.7% |
| 13 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 7,645 | 460,352 | 6 | 1.4% |
| 14 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 7,595 | 868,902 | 3 | 0.8% |
| 15 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,821 | 165,808 | 5 | 2.2% |
| 16 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,311 | 209,709 | 3 | 1.7% |
| 17 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,617 | 17,837 | 2 | 3.9% |
| 18 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 4,440 | 499,866 | 3 | 0.7% |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,945 | 406,926 | 12 | 0.8% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 3,937 | 704,914 | 2 | 0.5% |
| 21 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 3,144 | 1,166,518 | 4 | 0.2% |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,061 | 665,697 | 2 | 0.4% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,054 | 109,619 | 2 | 1.5% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,785 | 2,167,745 | 9 | 0.1% |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,494 | 173,475 | 4 | 0.9% |
| 26 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 1,783 | 83,892 | 2 | 1.0% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 747 | 94,574 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 161 | 727,438 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,336,496 | 63,008,083 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 145,948 | 477,464 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 84,256 | 96,844 | 15 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 54,835 | 4,331,103 | 17 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 28,207 | 4,722,709 | 22 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 23,158 | 757,995 | 23 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 13,852 | 261,451 | 28 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 8,124 | 86,942 | 37 |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 350M v1.0 | 5,517 | 164,642 | 44 |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 5,426 | 50,304 | 47 |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 5,231 | 28,542 | 49 |
| 12 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 4,740 | 124,957 | 53 |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,333 | 159,519 | 56 |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 3,822 | 60,798 | 60 |
| 15 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,721 | 382,351 | 61 |
| 16 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 3,216 | 111,910 | 65 |
| 17 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,061 | 6,200 | 68 |
| 18 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,853 | 73,207 | 71 |
| 19 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 2,605 | 805,150 | 73 |
| 20 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,575 | 98,051 | 75 |
| 21 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,528 | 105,311 | 76 |
| 22 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 1,783 | 83,892 | 83 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,594 | 360,420 | 88 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,541 | 161,961 | 92 |
| 25 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,392 | 181,488 | 100 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,228 | 60,086 | 103 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 135 | 1,513 | 152 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 114 | 111,782 | 159 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 40.5% | 84,791 | 109,364 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 21.0% | 149,629 | 612,876 | 3 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 4.7% | 8,827 | 87,729 | 12 |
| 4 | [domyn](https://huggingface.co/domyn) | 3.9% | 4,617 | 17,837 | 17 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.9% | 19,823 | 590,210 | 9 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,931 | 613,039 | 8 |
| 7 | [speakleash](https://huggingface.co/speakleash) | 2.6% | 175,004 | 6,689,826 | 2 |
| 8 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,664 | 382,996 | 11 |
| 9 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.3% | 36,352 | 1,486,584 | 7 |
| 10 | [mistralai](https://huggingface.co/mistralai) | 2.2% | 6,859,877 | 308,229,904 | 1 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,821 | 165,808 | 15 |
| 12 | [utter-project](https://huggingface.co/utter-project) | 2.0% | 57,646 | 2,744,225 | 6 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.7% | 5,311 | 209,709 | 16 |
| 14 | [TildeAI](https://huggingface.co/TildeAI) | 1.5% | 3,054 | 109,619 | 23 |
| 15 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.4% | 7,645 | 460,352 | 13 |
| 16 | [PleIAs](https://huggingface.co/PleIAs) | 1.1% | 15,882 | 1,339,806 | 10 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 64,606 | 6,161,189 | 5 |
| 18 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 1.0% | 1,783 | 83,892 | 26 |
| 19 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,494 | 173,475 | 25 |
| 20 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.8% | 7,595 | 868,902 | 14 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.8% | 3,945 | 406,926 | 19 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.7% | 4,440 | 499,866 | 18 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 3,937 | 704,914 | 20 |
| 24 | [Voicelab](https://huggingface.co/Voicelab) | 0.4% | 3,061 | 665,697 | 22 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 747 | 94,574 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.2% | 3,144 | 1,166,518 | 21 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,785 | 2,167,745 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 161 | 727,438 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
