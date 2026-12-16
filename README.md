# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-16
- **Generated at:** 2026-12-16T16:55:27Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,387,995 | +3,857 | 63,248,890 | 3.8% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 854,045 | -743 | 67,843,748 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 704,393 | +18,072 | 5,284,590 | 13.1% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 626,038 | -14,520 | 7,223,639 | 8.5% | 4.68B | 1 |
| 5 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 463,378 | +125,690 | 482,962 | 79.5% | — | 2 |
| 6 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 395,015 | +31,702 | 46,958,044 | 0.8% | 7.24B | 2 |
| 7 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 314,160 | -4,912 | 33,181,765 | 0.9% | 46.70B | 2 |
| 8 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 267,103 | +1,145 | 2,856,457 | 9.0% | 8.92B | 6 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 253,825 | +6,653 | 6,192,238 | 4.0% | 3.85B | 7 |
| 10 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 203,821 | +14,846 | 8,817,716 | 2.3% | 8.02B | 1 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 197,516 | +8,095 | 5,245,040 | 3.7% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 151,237 | +5,380 | 483,380 | 25.9% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 94,774 | +6,654 | 107,362 | 45.7% | 31.59B | 6 |
| 14 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 91,558 | -9,540 | 5,754,845 | 1.6% | 24.01B | 1 |
| 15 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 88,120 | -720 | 7,823,647 | 1.1% | 23.57B | 2 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 75,881 | -2,130 | 16,766,102 | 0.4% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 49,488 | +53 | 802,699 | 5.5% | 119.40B | 3 |
| 18 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 38,853 | -5,859 | 4,335,391 | 0.9% | 11.34B | 11 |
| 19 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 34,537 | -205 | 11,333,686 | 0.3% | 140.63B | 2 |
| 20 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 33,543 | +2,087 | 33,568 | 25.1% | 11.17B | 8 |
| 21 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 29,003 | +43 | 400,429 | 5.8% | 24.01B | 2 |
| 22 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 26,463 | -955 | 4,724,441 | 0.5% | 8.05B | 2 |
| 23 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 23,127 | -223 | 759,645 | 2.7% | 7.77B | 5 |
| 24 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 23,066 | +1,168 | 286,167 | 6.0% | 4.76B | 8 |
| 25 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 18,556 | +587 | 1,142,314 | 1.5% | 127.70B | 2 |
| 26 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,894 | -983 | 23,817 | 13.6% | 11.17B | 8 |
| 27 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,768 | -754 | 819,690 | 1.7% | 11.25B | 10 |
| 28 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,402 | +668 | 102,461 | 6.6% | — | 5 |
| 29 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,254 | +26 | 4,960,211 | 0.3% | 122.61B | 1 |
| 30 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 11,672 | -1,704 | 262,094 | 3.2% | — | 1 |
| 31 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 10,545 | -362 | 760,783 | 1.2% | 8.90B | 5 |
| 32 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,977 | +431 | 153,630 | 3.9% | — | 2 |
| 33 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,207 | +200 | 74,743 | 5.3% | 1.60B | 10 |
| 34 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 8,972 | +604 | 171,020 | 3.3% | 9.15B | 1 |
| 35 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,505 | -150 | 5,400,982 | 0.2% | 22.25B | 1 |
| 36 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 8,475 | +178 | 87,537 | 4.5% | 9.09B | 1 |
| 37 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 8,382 | -432 | 534,574 | 1.3% | 7.24B | 8 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,649 | +222 | 31,600 | 5.8% | 3.83B | 5 |
| 39 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,352 | -24 | 1,005,969 | 0.7% | 24.26B | 1 |
| 40 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,903 | +1,057 | 138,492 | 2.9% | 7.48B | 10 |
| 41 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,275 | -263 | 35,681 | 4.6% | 22.64B | 1 |
| 42 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,268 | -455 | 954,633 | 0.6% | 1.66B | 1 |
| 43 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 5,550 | +105 | 50,659 | 3.7% | 13.29B | 3 |
| 44 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,533 | -31 | 144,302 | 2.3% | 2.89B | 1 |
| 45 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,510 | +24 | 557,857 | 0.8% | 70.60B | 2 |
| 46 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 5,482 | +415 | 159,196 | 2.1% | 2.25B | 7 |
| 47 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,450 | -42 | 165,175 | 2.1% | 351.6M | 1 |
| 48 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,391 | +193 | 813,222 | 0.6% | 23.57B | 2 |
| 49 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,363 | -47 | 22,879 | 4.4% | 1.51B | 6 |
| 50 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,314 | +77 | 28,795 | 4.1% | 4.30B | 2 |
| 51 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,978 | +25 | 146,282 | 2.0% | 7.40B | 3 |
| 52 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,945 | -290 | 504,490 | 0.8% | 9.15B | 1 |
| 53 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,934 | +152 | 175,440 | 1.8% | 11.17B | 16 |
| 54 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,838 | -132 | 610,522 | 0.7% | 22.64B | 1 |
| 55 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,789 | +1,081 | 113,684 | 2.2% | 7.45B | 1 |
| 56 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 4,749 | +37 | 125,510 | 2.1% | 8.42B | 7 |
| 57 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,410 | -20 | 160,032 | 1.7% | 7.24B | 4 |
| 58 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 4,370 | +1,230 | 807,043 | 0.5% | — | 3 |
| 59 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 4,167 | +1,756 | 86,308 | 2.2% | 7.04B | 4 |
| 60 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,982 | -85 | 41,002 | 2.8% | 72.01B | 4 |
| 61 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,847 | -34 | 129,215 | 1.7% | 8.54B | 2 |
| 62 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,675 | -65 | 382,661 | 0.8% | 7.24B | 8 |
| 63 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,565 | +1,391 | 675,168 | 0.5% | 7.45B | 2 |
| 64 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,475 | +572 | 84,852 | 1.9% | 7.45B | 1 |
| 65 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,401 | -72 | 5,051,361 | 0.1% | 122.61B | 1 |
| 66 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,261 | +27 | 26,239 | 2.6% | 27.43B | 3 |
| 67 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,202 | +58 | 6,753 | 3.0% | 3.93B | 2 |
| 68 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,131 | -95 | 44,894 | 2.2% | 2.61B | 3 |
| 69 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 3,038 | -119 | 42,551 | 2.1% | 56.7M | 1 |
| 70 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 2,998 | -962 | 61,164 | 1.9% | 8.03B | 7 |
| 71 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,888 | -30 | 99,844 | 1.4% | 2.89B | 1 |
| 72 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,827 | -32 | 73,473 | 1.6% | 14.08B | 1 |
| 73 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 2,821 | -316 | 27,374 | 2.2% | 572.6M | 5 |
| 74 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,791 | +78 | 24,293 | 2.2% | 12.19B | 2 |
| 75 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,764 | -18 | 92,283 | 1.4% | 2.22B | 1 |
| 76 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,434 | +5 | 159,955 | 0.9% | 23.57B | 2 |
| 77 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,357 | -128 | 105,382 | 1.1% | 30.68B | 1 |
| 78 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,234 | -318 | 98,317 | 1.1% | 8.03B | 10 |
| 79 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,223 | -49 | 57,697 | 1.4% | 7.77B | 3 |
| 80 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,144 | -50 | 3,439 | 2.1% | 9.15B | 2 |
| 81 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,120 | -227 | 422,567 | 0.4% | 353.4M | 1 |
| 82 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,876 | +2 | 177,318 | 0.7% | 11.51B | 9 |
| 83 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,820 | -298 | 418,854 | 0.4% | 1.20B | 1 |
| 84 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,794 | -345 | 403,675 | 0.4% | 3.21B | 1 |
| 85 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,732 | +8 | 16,748 | 1.5% | 4.33B | 3 |
| 86 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,602 | +49 | 46,958 | 1.1% | 12.19B | 2 |
| 87 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,531 | -9 | 56,672 | 1.0% | 7.24B | 5 |
| 88 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,499 | -106 | 53,883 | 1.0% | 9.24B | 4 |
| 89 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,487 | +77 | 11,089 | 1.3% | 28.84B | 3 |
| 90 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,454 | +1 | 220,795 | 0.5% | 12.19B | 3 |
| 91 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,441 | -11 | 55,332 | 0.9% | 7.24B | 1 |
| 92 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,433 | -103 | 11,772 | 1.3% | 9.82B | 1 |
| 93 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,426 | -110 | 360,453 | 0.3% | — | 3 |
| 94 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,399 | -108 | 162,004 | 0.5% | 1.10B | 1 |
| 95 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,356 | -98 | 36,908 | 1.0% | 22.64B | 1 |
| 96 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,345 | -2,783 | 13,944 | 1.2% | 40.43B | 2 |
| 97 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,331 | -102 | 188,656 | 0.5% | 6.74B | 1 |
| 98 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,312 | -108 | 305,307 | 0.3% | 6.74B | 2 |
| 99 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,309 | +39 | 60,296 | 0.8% | 1.35B | 3 |
| 100 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,278 | -104 | 149,320 | 0.5% | 13.02B | 1 |
| 101 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,251 | -95 | 181,516 | 0.4% | 12.25B | 6 |
| 102 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,247 | +31 | 98,067 | 0.6% | 1.35B | 8 |
| 103 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,231 | 0 | 232,406 | 0.4% | 35.13B | 4 |
| 104 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,195 | -177 | 14,740 | 1.0% | 9.15B | 1 |
| 105 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,137 | -18 | 25,340 | 0.9% | 11.17B | 5 |
| 106 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,108 | -12 | 456,093 | 0.2% | 40.43B | 1 |
| 107 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,091 | -2 | 33,051 | 0.8% | 11.17B | 5 |
| 108 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 905 | +550 | 23,166 | 0.7% | 9.24B | 2 |
| 109 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 881 | +364 | 28,955 | 0.7% | 9.24B | 2 |
| 110 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 831 | +20 | 6,623 | 0.8% | 11.51B | 5 |
| 111 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 829 | -6 | 57,861 | 0.5% | 7.55B | 1 |
| 112 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 825 | -10 | 45,800 | 0.6% | 12.25B | 3 |
| 113 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 748 | +6 | 2,572 | 0.7% | 608.3M | 1 |
| 114 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 658 | +279 | 2,456 | 0.6% | 852,480 | 2 |
| 115 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 606 | -107 | 830 | 0.6% | 9.09B | 1 |
| 116 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 601 | +16 | 22,858 | 0.5% | 2.61B | 2 |
| 117 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 595 | -13 | 32,559 | 0.4% | 33.12B | 1 |
| 118 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 587 | +155 | 21,554 | 0.5% | 3.20B | 2 |
| 119 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 578 | +242 | 12,884 | 0.5% | 27.23B | 2 |
| 120 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 567 | -24 | 41,755 | 0.4% | 70.55B | 3 |
| 121 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 542 | -2 | 35,325 | 0.4% | 14.03B | 1 |
| 122 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 528 | -1 | 4,358 | 0.5% | 30.68B | 1 |
| 123 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 523 | +24 | 33,512 | 0.4% | 40.43B | 2 |
| 124 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 506 | +41 | 3,389 | 0.5% | 4.02B | 2 |
| 125 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 505 | -31 | 17,674 | 0.4% | 1.54B | 4 |
| 126 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 500 | -322 | 87,637 | 0.3% | 9.15B | 1 |
| 127 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 463 | +5 | 10,286 | 0.4% | 4.30B | 3 |
| 128 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 452 | +9 | 39,932 | 0.3% | 7.48B | 2 |
| 129 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 409 | 0 | 3,398 | 0.4% | 31.59B | 6 |
| 130 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 408 | 0 | 3,366 | 0.4% | 40.43B | 2 |
| 131 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 405 | +4 | 42,416 | 0.3% | 11.17B | 1 |
| 132 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 401 | +12 | 113,008 | 0.2% | 7.29B | 2 |
| 133 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 376 | +45 | 8,967 | 0.3% | 9.57B | 1 |
| 134 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 357 | +2 | 45,075 | 0.2% | 7.70B | 5 |
| 135 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 320 | +33 | 17,035 | 0.3% | 7.29B | 2 |
| 136 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 315 | -69 | 38,345 | 0.2% | 27.23B | 3 |
| 137 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 297 | +21 | 2,059 | 0.3% | — | 1 |
| 138 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 294 | +51 | 234,022 | 0.1% | — | 2 |
| 139 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 289 | -50 | 4,848 | 0.3% | 8.03B | 3 |
| 140 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 286 | +1 | 70,960 | 0.2% | 8.03B | 3 |
| 141 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 274 | +64 | 107,649 | 0.1% | — | 3 |
| 142 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 261 | +10 | 3,020 | 0.3% | 3.02B | 1 |
| 143 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 250 | +22 | 13,029 | 0.2% | 70.55B | 2 |
| 144 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 224 | +4 | 322,579 | 0.1% | 7.24B | 2 |
| 145 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 176 | +64 | 19,951 | 0.1% | 68.98B | 2 |
| 146 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 168 | -11 | 5,398 | 0.2% | 437.8M | 1 |
| 147 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 166 | -44 | 639 | 0.2% | 437.8M | 1 |
| 148 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 151 | +10 | 4,638 | 0.1% | — | 1 |
| 149 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 150 | +13 | 1,063 | 0.1% | 7.24B | 1 |
| 150 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 143 | +2 | 4,805 | 0.1% | — | 1 |
| 151 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 138 | -2 | 1,470 | 0.1% | 560.9M | 1 |
| 152 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 130 | -6 | 1,525 | 0.1% | 1.62B | 1 |
| 153 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 127 | -5 | 401 | 0.1% | 437.8M | 1 |
| 154 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 123 | -5 | 28,626 | 0.1% | 46.70B | 6 |
| 155 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 122 | +7 | 78,762 | 0.1% | — | 1 |
| 156 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 118 | +25 | 5,232 | 0.1% | 70.55B | 3 |
| 157 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 118 | 0 | 7,605 | 0.1% | 31.58B | 6 |
| 158 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 116 | -14 | 331 | 0.1% | 437.8M | 1 |
| 159 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 114 | 0 | 111,782 | 0.1% | 7.54B | 3 |
| 160 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 112 | -10 | 432 | 0.1% | 437.8M | 1 |
| 161 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 107 | -9 | 29,968 | 0.1% | 1.01B | 1 |
| 162 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 104 | -1 | 38,867 | 0.1% | 70.55B | 3 |
| 163 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 104 | -11 | 1,264 | 0.1% | 380.0M | 1 |
| 164 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 101 | 0 | 216 | 0.1% | 3.89B | 1 |
| 165 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 96 | -2 | 3,137 | 0.1% | 2.06B | 1 |
| 166 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 89 | +2 | 5,632 | 0.1% | — | 1 |
| 167 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 87 | +6 | 1,467 | 0.1% | 9.66B | 1 |
| 168 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 81 | +4 | 969 | 0.1% | — | 1 |
| 169 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 79 | -8 | 1,714 | 0.1% | 1.64B | 1 |
| 170 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 79 | -5 | 1,209 | 0.1% | 3.02B | 1 |
| 171 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 77 | -7 | 2,679 | 0.1% | — | 1 |
| 172 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 69 | -7 | 14,877 | 0.1% | 1.35B | 1 |
| 173 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 63 | +1 | 545 | 0.1% | 9.66B | 1 |
| 174 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 62 | -3 | 2,161 | 0.1% | 8.90B | 1 |
| 175 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 58 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 176 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 55 | -2 | 133 | 0.1% | 4.33B | 1 |
| 177 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 47 | +4 | 670 | 0.0% | 6.25B | 2 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 47 | +3 | 547,939 | 0.0% | 23.85B | 1 |
| 179 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 46 | -2 | 3,766 | 0.0% | 8.19B | 1 |
| 180 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 42 | 0 | 423 | 0.0% | 12.25B | 1 |
| 181 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 37 | +29 | 1,546 | 0.0% | 31.58B | 2 |
| 182 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 37 | +2 | 241 | 0.0% | 4.55B | 1 |
| 183 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 26 | 0 | 1,491 | 0.0% | 8.03B | 1 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 26 | 0 | 180 | 0.0% | 7.24B | 1 |
| 185 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 23 | 0 | 628 | 0.0% | 1.35B | 1 |
| 186 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 10 | 0 | 6,181 | 0.0% | 12.25B | 3 |
| 187 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 8 | 0 | 306,793 | 0.0% | 1.47B | 4 |
| 188 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | +3 | 893,766 | 0.0% | 186.1M | 4 |
| 189 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 4 | +1 | 2,176 | 0.0% | 47.00B | 2 |
| 190 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | 0 | 68,909 | 0.0% | 7.11B | 1 |
| 191 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 192 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 193 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 194 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | -4 | 262,851 | 0.0% | 7.11B | 5 |
| 195 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0 | 0 | 0 | 0.0% | — | 0 |
| 196 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |
| 197 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 198 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 7,118,299 | 309,011,240 | 27 | 2.3% |
| 2 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 162,890 | 6,706,630 | 14 | 2.4% |
| 3 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 155,098 | 619,351 | 7 | 21.6% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 95,338 | 119,911 | 4 | 43.4% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 62,333 | 6,165,936 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 52,335 | 2,747,082 | 18 | 1.8% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 34,371 | 1,490,050 | 10 | 2.2% |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 21,327 | 592,823 | 13 | 3.1% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,915 | 614,942 | 5 | 2.8% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 15,070 | 1,340,878 | 6 | 1.0% |
| 11 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 11,829 | 873,704 | 3 | 1.2% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,629 | 384,128 | 13 | 2.4% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,081 | 88,367 | 4 | 4.8% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 6,762 | 461,070 | 6 | 1.2% |
| 15 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,784 | 166,346 | 5 | 2.2% |
| 16 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,558 | 210,517 | 3 | 1.8% |
| 17 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 5,114 | 1,168,665 | 4 | 0.4% |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,635 | 18,525 | 2 | 3.9% |
| 19 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 4,167 | 86,308 | 2 | 2.2% |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 4,008 | 499,980 | 3 | 0.7% |
| 21 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 3,899 | 705,240 | 2 | 0.5% |
| 22 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,787 | 407,259 | 12 | 0.7% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,885 | 109,740 | 2 | 1.4% |
| 24 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 2,738 | 665,760 | 2 | 0.4% |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,648 | 173,868 | 4 | 1.0% |
| 26 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,459 | 2,168,036 | 9 | 0.1% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 748 | 94,671 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 165 | 727,445 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,387,995 | 63,248,890 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 151,237 | 483,380 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 94,774 | 107,362 | 13 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 38,853 | 4,335,391 | 18 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 26,463 | 4,724,441 | 22 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 23,127 | 759,645 | 23 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 11,672 | 262,094 | 30 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 8,475 | 87,537 | 36 |
| 9 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 5,550 | 50,659 | 43 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,533 | 144,302 | 44 |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 5,314 | 28,795 | 50 |
| 12 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 4,789 | 113,684 | 55 |
| 13 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 4,749 | 125,510 | 56 |
| 14 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,410 | 160,032 | 57 |
| 15 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 4,370 | 807,043 | 58 |
| 16 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 4,167 | 86,308 | 59 |
| 17 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,675 | 382,661 | 62 |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,202 | 6,753 | 67 |
| 19 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 2,998 | 61,164 | 70 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,827 | 73,473 | 72 |
| 21 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,357 | 105,382 | 77 |
| 22 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,234 | 98,317 | 78 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,426 | 360,453 | 93 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,399 | 162,004 | 94 |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,309 | 60,296 | 99 |
| 26 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,251 | 181,516 | 101 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 143 | 4,805 | 150 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 114 | 111,782 | 159 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 43.4% | 95,338 | 119,911 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 21.6% | 155,098 | 619,351 | 3 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 4.8% | 9,081 | 88,367 | 13 |
| 4 | [domyn](https://huggingface.co/domyn) | 3.9% | 4,635 | 18,525 | 18 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3.1% | 21,327 | 592,823 | 8 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,915 | 614,942 | 9 |
| 7 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,629 | 384,128 | 12 |
| 8 | [speakleash](https://huggingface.co/speakleash) | 2.4% | 162,890 | 6,706,630 | 2 |
| 9 | [mistralai](https://huggingface.co/mistralai) | 2.3% | 7,118,299 | 309,011,240 | 1 |
| 10 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 2.2% | 4,167 | 86,308 | 19 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,784 | 166,346 | 15 |
| 12 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.2% | 34,371 | 1,490,050 | 7 |
| 13 | [utter-project](https://huggingface.co/utter-project) | 1.8% | 52,335 | 2,747,082 | 6 |
| 14 | [ilsp](https://huggingface.co/ilsp) | 1.8% | 5,558 | 210,517 | 16 |
| 15 | [TildeAI](https://huggingface.co/TildeAI) | 1.4% | 2,885 | 109,740 | 23 |
| 16 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.2% | 11,829 | 873,704 | 11 |
| 17 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.2% | 6,762 | 461,070 | 14 |
| 18 | [PleIAs](https://huggingface.co/PleIAs) | 1.0% | 15,070 | 1,340,878 | 10 |
| 19 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 62,333 | 6,165,936 | 5 |
| 20 | [croissantllm](https://huggingface.co/croissantllm) | 1.0% | 2,648 | 173,868 | 25 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.7% | 3,787 | 407,259 | 22 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.7% | 4,008 | 499,980 | 20 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 3,899 | 705,240 | 21 |
| 24 | [LeoLM](https://huggingface.co/LeoLM) | 0.4% | 5,114 | 1,168,665 | 17 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 748 | 94,671 | 27 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.4% | 2,738 | 665,760 | 24 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,459 | 2,168,036 | 26 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 165 | 727,445 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
