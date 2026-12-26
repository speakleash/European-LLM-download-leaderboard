# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-26
- **Generated at:** 2026-12-26T12:43:55Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,339,849 | -41,353 | 63,842,229 | 3.7% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 822,573 | +2,113 | 68,133,554 | 1.2% | 7.24B | 1 |
| 3 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 766,417 | +26,532 | 793,072 | 85.8% | — | 2 |
| 4 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 620,623 | -6,601 | 5,471,974 | 11.1% | 13.95B | 6 |
| 5 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 359,035 | -19,897 | 7,249,352 | 4.9% | 4.68B | 1 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 291,506 | -2,654 | 33,276,068 | 0.9% | 46.70B | 2 |
| 7 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 289,555 | +5,775 | 6,311,567 | 4.5% | 3.85B | 7 |
| 8 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 286,304 | +64 | 2,957,973 | 9.4% | 8.92B | 6 |
| 9 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 284,035 | +8,840 | 8,912,082 | 3.2% | 8.02B | 1 |
| 10 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 273,524 | -7,583 | 47,015,412 | 0.6% | 7.24B | 2 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 187,866 | -3,431 | 5,304,269 | 3.5% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 151,569 | -867 | 560,962 | 22.9% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 103,689 | +87 | 143,244 | 42.6% | 31.59B | 6 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 86,382 | +1,241 | 7,851,498 | 1.1% | 23.57B | 2 |
| 15 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 83,514 | -511 | 5,781,270 | 1.4% | 24.01B | 1 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 76,409 | -607 | 16,795,297 | 0.5% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 50,014 | -17 | 811,709 | 5.5% | 119.40B | 3 |
| 18 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 45,170 | +914 | 45,352 | 31.1% | 11.17B | 8 |
| 19 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 31,733 | +1,620 | 413,452 | 6.2% | 24.01B | 2 |
| 20 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 30,787 | -134 | 4,340,569 | 0.7% | 11.34B | 11 |
| 21 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 26,051 | +463 | 4,734,372 | 0.5% | 8.05B | 2 |
| 22 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 23,181 | -212 | 11,336,854 | 0.2% | 140.63B | 2 |
| 23 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 19,278 | +233 | 1,148,373 | 1.5% | 127.70B | 2 |
| 24 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,554 | +68 | 825,464 | 1.8% | 11.25B | 10 |
| 25 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 15,121 | -606 | 761,762 | 1.8% | 7.77B | 5 |
| 26 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 13,289 | -18 | 767,116 | 1.5% | 8.90B | 5 |
| 27 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,040 | +22 | 4,964,489 | 0.3% | 122.61B | 1 |
| 28 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,911 | -41 | 106,217 | 6.3% | — | 5 |
| 29 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 12,565 | -103 | 290,320 | 3.2% | 4.76B | 8 |
| 30 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 10,054 | -480 | 25,389 | 8.0% | 11.17B | 8 |
| 31 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,740 | +71 | 77,630 | 5.5% | 1.60B | 10 |
| 32 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,617 | -67 | 174,522 | 3.5% | 9.15B | 1 |
| 33 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 9,404 | -838 | 90,104 | 4.9% | 9.09B | 1 |
| 34 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,322 | -124 | 156,357 | 3.6% | — | 2 |
| 35 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 8,986 | +9 | 164,384 | 3.4% | 2.25B | 7 |
| 36 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,999 | -11 | 5,403,541 | 0.1% | 22.25B | 1 |
| 37 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,445 | +90 | 817,105 | 0.8% | 23.57B | 2 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,282 | -20 | 33,511 | 5.5% | 3.83B | 5 |
| 39 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,154 | -26 | 1,008,602 | 0.6% | 24.26B | 1 |
| 40 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,493 | +54 | 139,808 | 2.7% | 7.48B | 10 |
| 41 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,175 | -333 | 262,431 | 1.7% | — | 1 |
| 42 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,988 | +179 | 30,354 | 4.6% | 4.30B | 2 |
| 43 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 5,514 | -241 | 535,427 | 0.9% | 7.24B | 8 |
| 44 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,489 | +5 | 146,180 | 2.2% | 2.89B | 1 |
| 45 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,424 | +12 | 167,063 | 2.0% | 351.6M | 1 |
| 46 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,358 | +34 | 127,247 | 2.4% | 8.42B | 7 |
| 47 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,262 | +13 | 559,741 | 0.8% | 70.60B | 2 |
| 48 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,234 | -133 | 43,264 | 3.7% | 72.01B | 4 |
| 49 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,039 | +17 | 148,061 | 2.0% | 7.40B | 3 |
| 50 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 5,039 | +16 | 87,269 | 2.7% | 7.04B | 4 |
| 51 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,936 | -45 | 114,524 | 2.3% | 7.45B | 1 |
| 52 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 4,818 | -18 | 807,888 | 0.5% | — | 3 |
| 53 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,707 | -76 | 176,425 | 1.7% | 11.17B | 16 |
| 54 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,541 | +62 | 51,786 | 3.0% | 13.29B | 3 |
| 55 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,535 | +2 | 23,976 | 3.7% | 1.51B | 6 |
| 56 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,438 | +18 | 676,302 | 0.6% | 7.45B | 2 |
| 57 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 4,381 | +2,254 | 162,657 | 1.7% | 23.57B | 2 |
| 58 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,363 | -1 | 161,508 | 1.7% | 7.24B | 4 |
| 59 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 4,037 | +122 | 63,467 | 2.5% | 8.03B | 7 |
| 60 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,892 | +38 | 384,168 | 0.8% | 7.24B | 8 |
| 61 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,830 | -7 | 130,460 | 1.7% | 8.54B | 2 |
| 62 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,527 | -69 | 35,894 | 2.6% | 22.64B | 1 |
| 63 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,438 | -18 | 26,924 | 2.7% | 27.43B | 3 |
| 64 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,408 | -171 | 955,039 | 0.3% | 1.66B | 1 |
| 65 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,391 | -48 | 85,453 | 1.8% | 7.45B | 1 |
| 66 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,337 | +42 | 5,052,433 | 0.1% | 122.61B | 1 |
| 67 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,147 | -187 | 611,321 | 0.4% | 22.64B | 1 |
| 68 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,146 | -143 | 7,823 | 2.9% | 3.93B | 2 |
| 69 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,026 | +489 | 18,591 | 2.6% | 4.33B | 3 |
| 70 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,013 | +262 | 25,320 | 2.4% | 12.19B | 2 |
| 71 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,844 | +4 | 100,833 | 1.4% | 2.89B | 1 |
| 72 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,831 | -2 | 74,428 | 1.6% | 14.08B | 1 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,755 | -16 | 93,225 | 1.4% | 2.22B | 1 |
| 74 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,740 | -61 | 45,774 | 1.9% | 2.61B | 3 |
| 75 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,578 | +29 | 99,388 | 1.3% | 8.03B | 10 |
| 76 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,558 | -66 | 43,415 | 1.8% | 56.7M | 1 |
| 77 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,456 | +25 | 58,636 | 1.5% | 7.77B | 3 |
| 78 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,264 | -27 | 505,289 | 0.4% | 9.15B | 1 |
| 79 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,099 | +569 | 89,474 | 1.1% | 9.15B | 1 |
| 80 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,060 | +76 | 11,796 | 1.8% | 28.84B | 3 |
| 81 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 1,966 | -5 | 27,852 | 1.5% | 572.6M | 5 |
| 82 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,961 | +15 | 221,530 | 0.6% | 12.19B | 3 |
| 83 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,922 | 0 | 26,385 | 1.5% | 11.17B | 5 |
| 84 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,859 | +13 | 34,058 | 1.4% | 11.17B | 5 |
| 85 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,775 | -2 | 177,603 | 0.6% | 11.51B | 9 |
| 86 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,707 | -63 | 423,142 | 0.3% | 353.4M | 1 |
| 87 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,661 | 0 | 47,306 | 1.1% | 12.19B | 2 |
| 88 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 1,557 | -41 | 105,726 | 0.8% | 30.68B | 1 |
| 89 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,500 | +6 | 57,187 | 1.0% | 7.24B | 5 |
| 90 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,488 | -4 | 12,418 | 1.3% | 9.82B | 1 |
| 91 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,404 | -3 | 55,805 | 0.9% | 7.24B | 1 |
| 92 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,363 | +17 | 232,946 | 0.4% | 35.13B | 4 |
| 93 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,360 | -52 | 14,518 | 1.2% | 40.43B | 2 |
| 94 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,296 | -77 | 3,619 | 1.3% | 9.15B | 2 |
| 95 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,201 | +8 | 3,041 | 1.2% | 852,480 | 2 |
| 96 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,179 | +31 | 60,712 | 0.7% | 1.35B | 3 |
| 97 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,172 | -151 | 419,156 | 0.2% | 1.20B | 1 |
| 98 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,171 | +22 | 456,540 | 0.2% | 40.43B | 1 |
| 99 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,097 | +28 | 98,448 | 0.6% | 1.35B | 8 |
| 100 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,076 | +2 | 58,401 | 0.7% | 7.55B | 1 |
| 101 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,065 | -152 | 403,892 | 0.2% | 3.21B | 1 |
| 102 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 965 | +23 | 29,132 | 0.7% | 9.24B | 2 |
| 103 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 948 | -52 | 54,077 | 0.6% | 9.24B | 4 |
| 104 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 939 | -45 | 37,121 | 0.7% | 22.64B | 1 |
| 105 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 934 | -46 | 162,166 | 0.4% | 1.10B | 1 |
| 106 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 910 | -57 | 360,610 | 0.2% | — | 3 |
| 107 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 902 | +6 | 23,247 | 0.7% | 9.24B | 2 |
| 108 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 872 | -1 | 23,292 | 0.7% | 2.61B | 2 |
| 109 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 853 | +17 | 2,952 | 0.8% | 608.3M | 1 |
| 110 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 852 | -48 | 188,798 | 0.3% | 6.74B | 1 |
| 111 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 827 | -49 | 305,449 | 0.2% | 6.74B | 2 |
| 112 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 821 | -2 | 46,076 | 0.6% | 12.25B | 3 |
| 113 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 820 | +4 | 6,709 | 0.8% | 11.51B | 5 |
| 114 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 800 | -46 | 149,452 | 0.3% | 13.02B | 1 |
| 115 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 760 | -22 | 14,902 | 0.7% | 9.15B | 1 |
| 116 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 750 | -44 | 181,646 | 0.3% | 12.25B | 6 |
| 117 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 659 | +4 | 32,807 | 0.5% | 33.12B | 1 |
| 118 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 639 | +16 | 13,032 | 0.6% | 27.23B | 2 |
| 119 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 593 | -3 | 35,560 | 0.4% | 14.03B | 1 |
| 120 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 569 | -3 | 41,972 | 0.4% | 70.55B | 3 |
| 121 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 542 | +13 | 3,458 | 0.5% | 4.02B | 2 |
| 122 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 524 | -4 | 33,601 | 0.4% | 40.43B | 2 |
| 123 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 515 | -14 | 21,620 | 0.4% | 3.20B | 2 |
| 124 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 509 | -2 | 4,514 | 0.5% | 30.68B | 1 |
| 125 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 438 | -4 | 40,019 | 0.3% | 7.48B | 2 |
| 126 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 427 | +21 | 113,109 | 0.2% | 7.29B | 2 |
| 127 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 423 | -5 | 3,434 | 0.4% | 40.43B | 2 |
| 128 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 422 | -9 | 17,760 | 0.4% | 1.54B | 4 |
| 129 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 396 | -42 | 42,555 | 0.3% | 11.17B | 1 |
| 130 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 377 | -10 | 9,112 | 0.3% | 9.57B | 1 |
| 131 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 355 | +1 | 45,167 | 0.2% | 7.70B | 5 |
| 132 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 348 | +1 | 17,144 | 0.3% | 7.29B | 2 |
| 133 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 338 | -5 | 10,385 | 0.3% | 4.30B | 3 |
| 134 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 324 | +10 | 71,115 | 0.2% | 8.03B | 3 |
| 135 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 301 | +1 | 234,101 | 0.1% | — | 2 |
| 136 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 293 | +1 | 13,137 | 0.3% | 70.55B | 2 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 270 | -6 | 107,722 | 0.1% | — | 3 |
| 138 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 235 | +7 | 4,911 | 0.2% | 8.03B | 3 |
| 139 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 231 | -5 | 322,658 | 0.1% | 7.24B | 2 |
| 140 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 215 | +2 | 3,041 | 0.2% | 3.02B | 1 |
| 141 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 197 | -15 | 2,087 | 0.2% | — | 1 |
| 142 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 197 | +7 | 4,721 | 0.2% | — | 1 |
| 143 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 176 | -7 | 19,992 | 0.1% | 68.98B | 2 |
| 144 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 176 | 0 | 28,740 | 0.1% | 46.70B | 6 |
| 145 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 168 | -15 | 38,392 | 0.1% | 27.23B | 3 |
| 146 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 146 | -1 | 5,292 | 0.1% | 70.55B | 3 |
| 147 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 146 | +1 | 646 | 0.1% | 437.8M | 1 |
| 148 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 146 | -6 | 1,096 | 0.1% | 7.24B | 1 |
| 149 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 144 | +2 | 5,422 | 0.1% | 437.8M | 1 |
| 150 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 142 | +2 | 1,493 | 0.1% | 560.9M | 1 |
| 151 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 140 | -1 | 4,831 | 0.1% | — | 1 |
| 152 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 137 | -3 | 3,435 | 0.1% | 31.59B | 6 |
| 153 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 117 | +4 | 414 | 0.1% | 437.8M | 1 |
| 154 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 113 | +3 | 447 | 0.1% | 437.8M | 1 |
| 155 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 110 | -5 | 78,787 | 0.1% | — | 1 |
| 156 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 110 | +5 | 344 | 0.1% | 437.8M | 1 |
| 157 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 106 | +4 | 1,286 | 0.1% | 380.0M | 1 |
| 158 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 105 | -2 | 30,037 | 0.1% | 1.01B | 1 |
| 159 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 99 | -4 | 1,551 | 0.1% | 1.62B | 1 |
| 160 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 97 | +4 | 38,914 | 0.1% | 70.55B | 3 |
| 161 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 93 | 0 | 5,658 | 0.1% | — | 1 |
| 162 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 91 | -1 | 7,607 | 0.1% | 31.58B | 6 |
| 163 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 89 | 0 | 1,230 | 0.1% | 3.02B | 1 |
| 164 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 83 | +1 | 3,165 | 0.1% | 2.06B | 1 |
| 165 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 83 | +1 | 990 | 0.1% | — | 1 |
| 166 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 81 | +3 | 1,739 | 0.1% | 1.64B | 1 |
| 167 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 79 | -1 | 262 | 0.1% | 3.89B | 1 |
| 168 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 78 | +11 | 2,719 | 0.1% | — | 1 |
| 169 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 65 | 0 | 14,902 | 0.1% | 1.35B | 1 |
| 170 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 60 | +2 | 2,176 | 0.1% | 8.90B | 1 |
| 171 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 59 | 0 | 1,487 | 0.1% | 9.66B | 1 |
| 172 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 54 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 173 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 54 | 0 | 566 | 0.1% | 9.66B | 1 |
| 174 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 47 | +1 | 696 | 0.0% | 6.25B | 2 |
| 175 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 45 | +1 | 256 | 0.0% | 4.55B | 1 |
| 176 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 44 | +1 | 3,774 | 0.0% | 8.19B | 1 |
| 177 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 43 | 0 | 1,552 | 0.0% | 31.58B | 2 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 40 | 0 | 547,946 | 0.0% | 23.85B | 1 |
| 179 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 37 | -2 | 435 | 0.0% | 12.25B | 1 |
| 180 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 28 | 0 | 111,782 | 0.0% | 7.54B | 3 |
| 181 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 24 | +1 | 637 | 0.0% | 1.35B | 1 |
| 182 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 22 | 0 | 1,502 | 0.0% | 8.03B | 1 |
| 183 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 21 | 0 | 186 | 0.0% | 7.24B | 1 |
| 184 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 21 | 0 | 6,197 | 0.0% | 12.25B | 3 |
| 185 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 20 | +1 | 147 | 0.0% | 4.33B | 1 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,957,584 | 311,082,127 | 27 | 2.2% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 155,020 | 697,939 | 7 | 19.4% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 148,356 | 6,743,694 | 14 | 2.2% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 103,960 | 155,838 | 4 | 40.6% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 63,619 | 6,189,832 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 36,927 | 2,756,706 | 18 | 1.3% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 30,192 | 1,499,521 | 10 | 1.9% |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 25,300 | 600,777 | 13 | 3.6% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,887 | 621,801 | 5 | 2.8% |
| 10 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 12,765 | 876,279 | 3 | 1.3% |
| 11 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 11,896 | 1,344,343 | 6 | 0.8% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,446 | 387,751 | 13 | 2.3% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,404 | 90,104 | 4 | 4.9% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 8,297 | 465,153 | 6 | 1.5% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,151 | 212,433 | 3 | 2.0% |
| 16 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,730 | 168,318 | 5 | 2.1% |
| 17 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 5,565 | 1,169,703 | 4 | 0.4% |
| 18 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 5,039 | 87,269 | 2 | 2.7% |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,634 | 20,241 | 2 | 3.9% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,123 | 706,826 | 2 | 0.5% |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,260 | 408,350 | 12 | 0.6% |
| 22 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,788 | 2,169,140 | 9 | 0.1% |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 2,586 | 500,416 | 3 | 0.4% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,365 | 174,699 | 4 | 0.9% |
| 25 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,066 | 110,240 | 2 | 1.0% |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 1,737 | 666,059 | 2 | 0.2% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 712 | 94,842 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 69 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,339,849 | 63,842,229 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 151,569 | 560,962 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 103,689 | 143,244 | 13 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.2 | 45,170 | 45,352 | 18 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 26,051 | 4,734,372 | 21 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 15,121 | 761,762 | 25 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-9B-Instruct (2512) | 9,617 | 174,522 | 32 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 9,404 | 90,104 | 33 |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 5,988 | 30,354 | 42 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,489 | 146,180 | 44 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,358 | 127,247 | 46 |
| 12 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 5,039 | 87,269 | 50 |
| 13 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 4,936 | 114,524 | 51 |
| 14 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 4,818 | 807,888 | 52 |
| 15 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,541 | 51,786 | 54 |
| 16 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,363 | 161,508 | 58 |
| 17 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 4,037 | 63,467 | 59 |
| 18 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,892 | 384,168 | 60 |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,146 | 7,823 | 68 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,831 | 74,428 | 72 |
| 21 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,578 | 99,388 | 75 |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 1,557 | 105,726 | 88 |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,179 | 60,712 | 96 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 934 | 162,166 | 105 |
| 25 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 910 | 360,610 | 106 |
| 26 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2512) | 821 | 46,076 | 112 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 140 | 4,831 | 151 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Magistral 24B reasoning | 40 | 547,946 | 178 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 40.6% | 103,960 | 155,838 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 19.4% | 155,020 | 697,939 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 4.9% | 9,404 | 90,104 | 13 |
| 4 | [domyn](https://huggingface.co/domyn) | 3.9% | 4,634 | 20,241 | 19 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3.6% | 25,300 | 600,777 | 8 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,887 | 621,801 | 9 |
| 7 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 2.7% | 5,039 | 87,269 | 18 |
| 8 | [mii-llm](https://huggingface.co/mii-llm) | 2.3% | 11,446 | 387,751 | 12 |
| 9 | [mistralai](https://huggingface.co/mistralai) | 2.2% | 6,957,584 | 311,082,127 | 1 |
| 10 | [speakleash](https://huggingface.co/speakleash) | 2.2% | 148,356 | 6,743,694 | 3 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.1% | 5,730 | 168,318 | 16 |
| 12 | [ilsp](https://huggingface.co/ilsp) | 2.0% | 6,151 | 212,433 | 15 |
| 13 | [BSC-LT](https://huggingface.co/BSC-LT) | 1.9% | 30,192 | 1,499,521 | 7 |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.5% | 8,297 | 465,153 | 14 |
| 15 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.3% | 12,765 | 876,279 | 10 |
| 16 | [utter-project](https://huggingface.co/utter-project) | 1.3% | 36,927 | 2,756,706 | 6 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 63,619 | 6,189,832 | 5 |
| 18 | [TildeAI](https://huggingface.co/TildeAI) | 1.0% | 2,066 | 110,240 | 25 |
| 19 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,365 | 174,699 | 24 |
| 20 | [PleIAs](https://huggingface.co/PleIAs) | 0.8% | 11,896 | 1,344,343 | 11 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.6% | 3,260 | 408,350 | 21 |
| 22 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,123 | 706,826 | 20 |
| 23 | [LeoLM](https://huggingface.co/LeoLM) | 0.4% | 5,565 | 1,169,703 | 17 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.4% | 2,586 | 500,416 | 23 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 712 | 94,842 | 27 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.2% | 1,737 | 666,059 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,788 | 2,169,140 | 22 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 69 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
