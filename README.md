# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-11
- **Generated at:** 2026-12-11T23:07:24Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,304,733 | +28,784 | 62,831,293 | 3.7% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 851,424 | -1,448 | 67,686,426 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 674,530 | +547 | 5,178,575 | 12.8% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 643,646 | +1,000 | 7,211,045 | 8.8% | 4.68B | 1 |
| 5 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 353,268 | -8,034 | 46,864,583 | 0.8% | 7.24B | 2 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 322,585 | -1,258 | 33,130,779 | 1.0% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 269,916 | +3,497 | 2,817,606 | 9.3% | 8.92B | 6 |
| 8 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 250,963 | +1,973 | 6,151,772 | 4.0% | 3.85B | 7 |
| 9 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 193,875 | +49,707 | 208,816 | 62.8% | — | 2 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 189,359 | +2,109 | 5,211,862 | 3.6% | 24.01B | 2 |
| 11 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 157,279 | -8,554 | 477,159 | 27.3% | 12.77B | 4 |
| 12 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 153,898 | +10,548 | 8,761,889 | 1.7% | 8.02B | 1 |
| 13 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 113,503 | +514 | 5,740,414 | 1.9% | 24.01B | 1 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 88,927 | +2,152 | 7,811,791 | 1.1% | 23.57B | 2 |
| 15 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 82,253 | -1,663 | 16,754,591 | 0.5% | 12.25B | 3 |
| 16 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 76,856 | +3,521 | 89,317 | 40.6% | 31.59B | 6 |
| 17 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 69,082 | -12,376 | 4,320,265 | 1.6% | 11.34B | 11 |
| 18 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 47,437 | +6,833 | 795,948 | 5.3% | 119.40B | 3 |
| 19 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 36,104 | +677 | 11,326,938 | 0.3% | 140.63B | 2 |
| 20 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 27,776 | +359 | 395,579 | 5.6% | 24.01B | 2 |
| 21 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 27,091 | -828 | 4,720,105 | 0.6% | 8.05B | 2 |
| 22 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 23,866 | -776 | 756,986 | 2.8% | 7.77B | 5 |
| 23 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 22,106 | +174 | 282,920 | 5.8% | 4.76B | 8 |
| 24 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 20,129 | -833 | 22,464 | 16.4% | 11.17B | 8 |
| 25 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 17,699 | +3,388 | 17,708 | 15.0% | 11.17B | 8 |
| 26 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 17,499 | -38 | 1,138,969 | 1.4% | 127.70B | 2 |
| 27 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,854 | -169 | 816,555 | 1.7% | 11.25B | 10 |
| 28 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 14,444 | +75 | 261,311 | 4.0% | — | 1 |
| 29 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,147 | -129 | 4,958,072 | 0.3% | 122.61B | 1 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 12,828 | -130 | 759,479 | 1.5% | 8.90B | 5 |
| 31 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,431 | +105 | 99,927 | 6.2% | — | 5 |
| 32 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,532 | -239 | 533,992 | 1.5% | 7.24B | 8 |
| 33 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,488 | +36 | 169,886 | 3.5% | 9.15B | 1 |
| 34 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,407 | +103 | 151,642 | 3.7% | — | 2 |
| 35 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,795 | -71 | 5,399,782 | 0.2% | 22.25B | 1 |
| 36 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 8,535 | +482 | 73,241 | 4.9% | 1.60B | 10 |
| 37 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 8,380 | -352 | 954,381 | 0.8% | 1.66B | 1 |
| 38 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,499 | +91 | 1,004,898 | 0.7% | 24.26B | 1 |
| 39 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,358 | -784 | 29,888 | 5.7% | 3.83B | 5 |
| 40 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 7,332 | +1,129 | 85,815 | 3.9% | 9.09B | 1 |
| 41 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,045 | -91 | 35,644 | 5.2% | 22.64B | 1 |
| 42 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,877 | -126 | 504,296 | 1.0% | 9.15B | 1 |
| 43 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,786 | -53 | 557,035 | 0.9% | 70.60B | 2 |
| 44 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,767 | -150 | 610,248 | 0.8% | 22.64B | 1 |
| 45 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,512 | +2 | 164,255 | 2.1% | 351.6M | 1 |
| 46 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,504 | +1 | 143,332 | 2.3% | 2.89B | 1 |
| 47 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 5,382 | +51 | 50,113 | 3.6% | 13.29B | 3 |
| 48 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 5,266 | +43 | 136,380 | 2.2% | 7.48B | 10 |
| 49 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,238 | +337 | 22,337 | 4.3% | 1.51B | 6 |
| 50 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 4,996 | +27 | 124,711 | 2.2% | 8.42B | 7 |
| 51 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 4,931 | +9 | 812,206 | 0.5% | 23.57B | 2 |
| 52 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,909 | -10 | 145,553 | 2.0% | 7.40B | 3 |
| 53 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 4,895 | +215 | 28,069 | 3.8% | 4.30B | 2 |
| 54 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,568 | +772 | 174,627 | 1.7% | 11.17B | 16 |
| 55 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,444 | +87 | 40,605 | 3.2% | 72.01B | 4 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,346 | -11 | 159,226 | 1.7% | 7.24B | 4 |
| 57 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,327 | -38 | 157,483 | 1.7% | 2.25B | 7 |
| 58 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 4,280 | -443 | 60,674 | 2.7% | 8.03B | 7 |
| 59 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,154 | -24 | 13,814 | 3.6% | 40.43B | 2 |
| 60 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,847 | -17 | 128,565 | 1.7% | 8.54B | 2 |
| 61 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,747 | -28 | 382,113 | 0.8% | 7.24B | 8 |
| 62 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,449 | +18 | 26,075 | 2.7% | 27.43B | 3 |
| 63 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,436 | -95 | 44,527 | 2.4% | 2.61B | 3 |
| 64 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 3,412 | -247 | 42,183 | 2.4% | 56.7M | 1 |
| 65 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,378 | +1 | 5,050,683 | 0.1% | 122.61B | 1 |
| 66 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,273 | +38 | 6,081 | 3.1% | 3.93B | 2 |
| 67 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,260 | -273 | 27,014 | 2.6% | 572.6M | 5 |
| 68 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,005 | -153 | 23,908 | 2.4% | 12.19B | 2 |
| 69 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,935 | -15 | 99,373 | 1.5% | 2.89B | 1 |
| 70 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,845 | -7 | 73,011 | 1.6% | 14.08B | 1 |
| 71 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,782 | 0 | 91,820 | 1.5% | 2.22B | 1 |
| 72 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,700 | -9 | 97,923 | 1.4% | 8.03B | 10 |
| 73 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,680 | -71 | 105,257 | 1.3% | 30.68B | 1 |
| 74 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,573 | -377 | 57,312 | 1.6% | 7.77B | 3 |
| 75 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,446 | +25 | 159,724 | 0.9% | 23.57B | 2 |
| 76 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,419 | +136 | 422,220 | 0.5% | 353.4M | 1 |
| 77 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,303 | +136 | 403,489 | 0.5% | 3.21B | 1 |
| 78 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,229 | +139 | 418,631 | 0.4% | 1.20B | 1 |
| 79 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,094 | +1 | 3,169 | 2.0% | 9.15B | 2 |
| 80 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,797 | -69 | 82,820 | 1.0% | 7.45B | 1 |
| 81 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,785 | -69 | 110,342 | 0.8% | 7.45B | 1 |
| 82 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,765 | -21 | 176,973 | 0.6% | 11.51B | 9 |
| 83 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,762 | -59 | 53,801 | 1.1% | 9.24B | 4 |
| 84 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,717 | -72 | 360,377 | 0.4% | — | 3 |
| 85 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,660 | -36 | 16,503 | 1.4% | 4.33B | 3 |
| 86 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,660 | -79 | 11,530 | 1.5% | 9.82B | 1 |
| 87 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,649 | -50 | 14,717 | 1.4% | 9.15B | 1 |
| 88 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,631 | -66 | 161,920 | 0.6% | 1.10B | 1 |
| 89 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,599 | -69 | 36,834 | 1.2% | 22.64B | 1 |
| 90 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,572 | -72 | 305,251 | 0.4% | 6.74B | 2 |
| 91 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,564 | -68 | 188,581 | 0.5% | 6.74B | 1 |
| 92 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,539 | +4 | 56,424 | 1.0% | 7.24B | 5 |
| 93 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,533 | -68 | 149,266 | 0.6% | 13.02B | 1 |
| 94 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,481 | -54 | 181,466 | 0.5% | 12.25B | 6 |
| 95 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,449 | -3 | 55,098 | 0.9% | 7.24B | 1 |
| 96 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,419 | +14 | 220,624 | 0.4% | 12.19B | 3 |
| 97 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,265 | -4 | 10,830 | 1.1% | 28.84B | 3 |
| 98 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,218 | -22 | 232,152 | 0.4% | 35.13B | 4 |
| 99 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,213 | -8 | 60,002 | 0.8% | 1.35B | 3 |
| 100 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,188 | -21 | 803,572 | 0.1% | — | 3 |
| 101 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,123 | -17 | 97,812 | 0.6% | 1.35B | 8 |
| 102 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,116 | -442 | 455,903 | 0.2% | 40.43B | 1 |
| 103 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 931 | -8 | 87,552 | 0.5% | 9.15B | 1 |
| 104 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 875 | -2 | 672,253 | 0.1% | 7.45B | 2 |
| 105 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 841 | -26 | 46,074 | 0.6% | 12.19B | 2 |
| 106 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 838 | +21 | 45,665 | 0.6% | 12.25B | 3 |
| 107 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 819 | +6 | 57,697 | 0.5% | 7.55B | 1 |
| 108 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 751 | -13 | 24,830 | 0.6% | 11.17B | 5 |
| 109 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 748 | +19 | 748 | 0.7% | 9.09B | 1 |
| 110 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 741 | -11 | 2,442 | 0.7% | 608.3M | 1 |
| 111 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 676 | +1 | 32,534 | 0.5% | 11.17B | 5 |
| 112 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 615 | -23 | 41,682 | 0.4% | 70.55B | 3 |
| 113 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 578 | -8 | 32,441 | 0.4% | 33.12B | 1 |
| 114 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 549 | -18 | 35,225 | 0.4% | 14.03B | 1 |
| 115 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 538 | -3 | 17,607 | 0.5% | 1.54B | 4 |
| 116 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 531 | +62 | 22,751 | 0.4% | 2.61B | 2 |
| 117 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 513 | -3 | 4,260 | 0.5% | 30.68B | 1 |
| 118 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 497 | -18 | 10,216 | 0.5% | 4.30B | 3 |
| 119 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 464 | +33 | 21,355 | 0.4% | 3.20B | 2 |
| 120 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 413 | +103 | 3,336 | 0.4% | 40.43B | 2 |
| 121 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 413 | -5 | 28,447 | 0.3% | 9.24B | 2 |
| 122 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 413 | 0 | 3,398 | 0.4% | 31.59B | 6 |
| 123 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 406 | -6 | 38,330 | 0.3% | 27.23B | 3 |
| 124 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 395 | +6 | 42,363 | 0.3% | 11.17B | 1 |
| 125 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 379 | -16 | 33,330 | 0.3% | 40.43B | 2 |
| 126 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 366 | -15 | 112,897 | 0.2% | 7.29B | 2 |
| 127 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 356 | -7 | 22,568 | 0.3% | 9.24B | 2 |
| 128 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 352 | -4 | 4,825 | 0.3% | 8.03B | 3 |
| 129 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 346 | -5 | 6,026 | 0.3% | 11.51B | 5 |
| 130 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 342 | -21 | 8,857 | 0.3% | 9.57B | 1 |
| 131 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 312 | -4 | 12,568 | 0.3% | 27.23B | 2 |
| 132 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 296 | +71 | 2,090 | 0.3% | 852,480 | 2 |
| 133 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 293 | -12 | 82,338 | 0.2% | 7.04B | 4 |
| 134 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 280 | +1 | 16,979 | 0.2% | 7.29B | 2 |
| 135 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 267 | -6 | 70,884 | 0.2% | 8.03B | 3 |
| 136 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 266 | -17 | 233,935 | 0.1% | — | 2 |
| 137 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 258 | -1 | 2,996 | 0.3% | 3.02B | 1 |
| 138 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 238 | +12 | 44,934 | 0.2% | 7.70B | 5 |
| 139 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 237 | +13 | 39,701 | 0.2% | 7.48B | 2 |
| 140 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 226 | +4 | 12,981 | 0.2% | 70.55B | 2 |
| 141 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 221 | -6 | 322,550 | 0.1% | 7.24B | 2 |
| 142 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 220 | 0 | 107,540 | 0.1% | — | 3 |
| 143 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 214 | +1 | 630 | 0.2% | 437.8M | 1 |
| 144 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 209 | +3 | 1,969 | 0.2% | — | 1 |
| 145 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 189 | +3 | 5,385 | 0.2% | 437.8M | 1 |
| 146 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 151 | -4 | 28,620 | 0.1% | 46.70B | 6 |
| 147 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 145 | +4 | 325 | 0.1% | 437.8M | 1 |
| 148 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 142 | +3 | 391 | 0.1% | 437.8M | 1 |
| 149 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 139 | +14 | 7,605 | 0.1% | 31.58B | 6 |
| 150 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 138 | +6 | 19,866 | 0.1% | 68.98B | 2 |
| 151 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 137 | +2 | 4,606 | 0.1% | — | 1 |
| 152 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 136 | +2 | 1,042 | 0.1% | 7.24B | 1 |
| 153 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 136 | +3 | 426 | 0.1% | 437.8M | 1 |
| 154 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 134 | +2 | 1,457 | 0.1% | 560.9M | 1 |
| 155 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 130 | 0 | 29,964 | 0.1% | 1.01B | 1 |
| 156 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 130 | -1 | 4,776 | 0.1% | — | 1 |
| 157 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 124 | 0 | 78,735 | 0.1% | — | 1 |
| 158 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 121 | 0 | 111,767 | 0.1% | 7.54B | 3 |
| 159 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 119 | +1 | 38,856 | 0.1% | 70.55B | 3 |
| 160 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 119 | -1 | 1,495 | 0.1% | 1.62B | 1 |
| 161 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 118 | -4 | 216 | 0.1% | 3.89B | 1 |
| 162 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 112 | -3 | 2,983 | 0.1% | 4.02B | 2 |
| 163 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 106 | -1 | 3,126 | 0.1% | 2.06B | 1 |
| 164 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 104 | +1 | 5,195 | 0.1% | 70.55B | 3 |
| 165 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 103 | -2 | 1,241 | 0.1% | 380.0M | 1 |
| 166 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 90 | -2 | 5,603 | 0.1% | — | 1 |
| 167 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 89 | +27 | 1,203 | 0.1% | 3.02B | 1 |
| 168 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 88 | +2 | 2,671 | 0.1% | — | 1 |
| 169 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 84 | 0 | 1,451 | 0.1% | 9.66B | 1 |
| 170 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 76 | -1 | 1,692 | 0.1% | 1.64B | 1 |
| 171 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 75 | -1 | 14,866 | 0.1% | 1.35B | 1 |
| 172 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 69 | -1 | 537 | 0.1% | 9.66B | 1 |
| 173 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 64 | +1 | 943 | 0.1% | — | 1 |
| 174 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 60 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 175 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 57 | 0 | 131 | 0.1% | 4.33B | 1 |
| 176 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 53 | -5 | 2,138 | 0.1% | 8.90B | 1 |
| 177 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 47 | 0 | 663 | 0.0% | 6.25B | 2 |
| 178 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 43 | +1 | 417 | 0.0% | 12.25B | 1 |
| 179 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 36 | -1 | 3,745 | 0.0% | 8.19B | 1 |
| 180 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 34 | 0 | 1,489 | 0.0% | 8.03B | 1 |
| 181 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 31 | -2 | 235 | 0.0% | 4.55B | 1 |
| 182 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 30 | +1 | 626 | 0.0% | 1.35B | 1 |
| 183 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 28 | +3 | 179 | 0.0% | 7.24B | 1 |
| 184 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 21 | -27 | 547,910 | 0.0% | 23.85B | 1 |
| 185 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 11 | -4 | 306,790 | 0.0% | 1.47B | 4 |
| 186 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 8 | 0 | 6,179 | 0.0% | 12.25B | 3 |
| 187 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 8 | 0 | 1,517 | 0.0% | 31.58B | 2 |
| 188 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 5 | -2 | 893,763 | 0.0% | 186.1M | 4 |
| 189 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 262,851 | 0.0% | 7.11B | 5 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,683,867 | 307,660,416 | 27 | 2.2% |
| 2 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 176,704 | 6,660,878 | 14 | 2.6% |
| 3 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 160,954 | 612,311 | 7 | 22.6% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 77,416 | 101,837 | 4 | 38.4% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 66,005 | 6,156,463 | 7 | 1.1% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 61,746 | 2,743,406 | 18 | 2.2% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 36,964 | 1,484,710 | 10 | 2.3% |
| 8 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,902 | 611,669 | 5 | 2.8% |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 18,792 | 588,293 | 13 | 2.7% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 16,486 | 1,339,078 | 6 | 1.1% |
| 11 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,369 | 381,905 | 13 | 2.4% |
| 12 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 8,080 | 86,563 | 4 | 4.3% |
| 13 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 8,059 | 459,871 | 6 | 1.4% |
| 14 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,833 | 165,413 | 5 | 2.2% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,471 | 209,346 | 3 | 1.8% |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,933 | 17,611 | 2 | 4.2% |
| 17 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 4,728 | 499,767 | 3 | 0.8% |
| 18 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 4,457 | 865,415 | 3 | 0.5% |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 4,120 | 406,793 | 12 | 0.8% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 3,968 | 704,663 | 2 | 0.5% |
| 21 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,289 | 665,628 | 2 | 0.4% |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,193 | 109,517 | 2 | 1.5% |
| 23 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,921 | 2,167,615 | 9 | 0.1% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,441 | 173,306 | 4 | 0.9% |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 1,812 | 1,164,913 | 4 | 0.1% |
| 26 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 706 | 94,485 | 7 | 0.4% |
| 27 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 293 | 82,338 | 2 | 0.2% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 145 | 727,400 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,304,733 | 62,831,293 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 157,279 | 477,159 | 11 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 76,856 | 89,317 | 16 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 69,082 | 4,320,265 | 17 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 27,091 | 4,720,105 | 21 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 23,866 | 756,986 | 22 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 14,444 | 261,311 | 28 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 7,332 | 85,815 | 40 |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 350M v1.0 | 5,512 | 164,255 | 45 |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 5,382 | 50,113 | 47 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 4,996 | 124,711 | 50 |
| 12 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 4,895 | 28,069 | 53 |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,346 | 159,226 | 56 |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 4,280 | 60,674 | 58 |
| 15 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,747 | 382,113 | 61 |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,273 | 6,081 | 66 |
| 17 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,845 | 73,011 | 70 |
| 18 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,700 | 97,923 | 72 |
| 19 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,680 | 105,257 | 73 |
| 20 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 1,797 | 82,820 | 80 |
| 21 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,717 | 360,377 | 84 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,631 | 161,920 | 88 |
| 23 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,481 | 181,466 | 94 |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,213 | 60,002 | 99 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,188 | 803,572 | 100 |
| 26 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 293 | 82,338 | 133 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 130 | 4,776 | 156 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 121 | 111,767 | 158 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 38.4% | 77,416 | 101,837 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 22.6% | 160,954 | 612,311 | 3 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 4.3% | 8,080 | 86,563 | 12 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.2% | 4,933 | 17,611 | 16 |
| 5 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,902 | 611,669 | 8 |
| 6 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.7% | 18,792 | 588,293 | 9 |
| 7 | [speakleash](https://huggingface.co/speakleash) | 2.6% | 176,704 | 6,660,878 | 2 |
| 8 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,369 | 381,905 | 11 |
| 9 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.3% | 36,964 | 1,484,710 | 7 |
| 10 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,833 | 165,413 | 14 |
| 11 | [mistralai](https://huggingface.co/mistralai) | 2.2% | 6,683,867 | 307,660,416 | 1 |
| 12 | [utter-project](https://huggingface.co/utter-project) | 2.2% | 61,746 | 2,743,406 | 6 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.8% | 5,471 | 209,346 | 15 |
| 14 | [TildeAI](https://huggingface.co/TildeAI) | 1.5% | 3,193 | 109,517 | 22 |
| 15 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.4% | 8,059 | 459,871 | 13 |
| 16 | [PleIAs](https://huggingface.co/PleIAs) | 1.1% | 16,486 | 1,339,078 | 10 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.1% | 66,005 | 6,156,463 | 5 |
| 18 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,441 | 173,306 | 24 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.8% | 4,120 | 406,793 | 19 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.8% | 4,728 | 499,767 | 17 |
| 21 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 3,968 | 704,663 | 20 |
| 22 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 4,457 | 865,415 | 18 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | 0.4% | 3,289 | 665,628 | 21 |
| 24 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 706 | 94,485 | 26 |
| 25 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0.2% | 293 | 82,338 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.1% | 1,812 | 1,164,913 | 25 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,921 | 2,167,615 | 23 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 145 | 727,400 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
