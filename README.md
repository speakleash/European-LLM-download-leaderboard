# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-25
- **Generated at:** 2026-12-25T13:23:48Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,381,202 | -17,449 | 63,803,720 | 3.7% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 820,460 | +2,171 | 68,108,470 | 1.2% | 7.24B | 1 |
| 3 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 739,885 | +23,644 | 765,785 | 85.5% | — | 2 |
| 4 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 627,224 | -7,443 | 5,453,233 | 11.3% | 13.95B | 6 |
| 5 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 378,932 | -22,744 | 7,247,609 | 5.2% | 4.68B | 1 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 294,160 | -2,459 | 33,266,507 | 0.9% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 286,240 | +2,008 | 2,950,922 | 9.4% | 8.92B | 6 |
| 8 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 283,780 | +5,417 | 6,297,321 | 4.4% | 3.85B | 7 |
| 9 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 281,107 | -16,155 | 47,010,502 | 0.6% | 7.24B | 2 |
| 10 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 275,195 | +7,856 | 8,902,384 | 3.1% | 8.02B | 1 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 191,297 | -2,679 | 5,300,812 | 3.5% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 152,436 | -774 | 552,921 | 23.3% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 103,602 | +207 | 139,563 | 43.2% | 31.59B | 6 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 85,141 | +400 | 7,847,619 | 1.1% | 23.57B | 2 |
| 15 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 84,025 | -914 | 5,778,913 | 1.4% | 24.01B | 1 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 77,016 | -208 | 16,793,539 | 0.5% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 50,031 | +37 | 810,925 | 5.5% | 119.40B | 3 |
| 18 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 44,256 | +1,056 | 44,310 | 30.7% | 11.17B | 8 |
| 19 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 30,921 | -421 | 4,340,095 | 0.7% | 11.34B | 11 |
| 20 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 30,113 | +562 | 410,798 | 5.9% | 24.01B | 2 |
| 21 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 25,588 | +1,097 | 4,733,231 | 0.5% | 8.05B | 2 |
| 22 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 23,393 | -179 | 11,336,592 | 0.2% | 140.63B | 2 |
| 23 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 19,045 | +123 | 1,147,631 | 1.5% | 127.70B | 2 |
| 24 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,486 | +138 | 824,896 | 1.8% | 11.25B | 10 |
| 25 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 15,727 | -665 | 761,618 | 1.8% | 7.77B | 5 |
| 26 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 13,307 | +84 | 766,834 | 1.5% | 8.90B | 5 |
| 27 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,018 | -81 | 4,963,977 | 0.3% | 122.61B | 1 |
| 28 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,952 | -13 | 105,850 | 6.3% | — | 5 |
| 29 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 12,668 | -215 | 289,990 | 3.2% | 4.76B | 8 |
| 30 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 10,534 | -1,121 | 25,306 | 8.4% | 11.17B | 8 |
| 31 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 10,242 | -61 | 90,020 | 5.4% | 9.09B | 1 |
| 32 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,684 | -117 | 174,490 | 3.5% | 9.15B | 1 |
| 33 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,669 | -240 | 77,434 | 5.4% | 1.60B | 10 |
| 34 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,446 | +30 | 156,174 | 3.7% | — | 2 |
| 35 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 8,977 | +14 | 164,260 | 3.4% | 2.25B | 7 |
| 36 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,010 | -40 | 5,403,268 | 0.1% | 22.25B | 1 |
| 37 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,355 | +384 | 816,896 | 0.8% | 23.57B | 2 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,302 | -58 | 33,417 | 5.5% | 3.83B | 5 |
| 39 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,180 | +260 | 1,008,394 | 0.6% | 24.26B | 1 |
| 40 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,508 | -1,091 | 262,429 | 1.8% | — | 1 |
| 41 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,439 | -28 | 139,629 | 2.7% | 7.48B | 10 |
| 42 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,809 | +119 | 30,101 | 4.5% | 4.30B | 2 |
| 43 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 5,755 | -326 | 535,300 | 0.9% | 7.24B | 8 |
| 44 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,484 | -47 | 145,981 | 2.2% | 2.89B | 1 |
| 45 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,412 | +1 | 166,862 | 2.0% | 351.6M | 1 |
| 46 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,367 | -53 | 43,238 | 3.7% | 72.01B | 4 |
| 47 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,324 | +115 | 127,118 | 2.3% | 8.42B | 7 |
| 48 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,249 | -16 | 559,599 | 0.8% | 70.60B | 2 |
| 49 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 5,023 | +13 | 87,250 | 2.7% | 7.04B | 4 |
| 50 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,022 | -32 | 147,866 | 2.0% | 7.40B | 3 |
| 51 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,981 | -42 | 114,494 | 2.3% | 7.45B | 1 |
| 52 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 4,836 | +3 | 807,847 | 0.5% | — | 3 |
| 53 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,783 | -22 | 176,333 | 1.7% | 11.17B | 16 |
| 54 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,533 | -116 | 23,912 | 3.7% | 1.51B | 6 |
| 55 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,479 | +55 | 51,652 | 3.0% | 13.29B | 3 |
| 56 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,420 | +88 | 676,260 | 0.6% | 7.45B | 2 |
| 57 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,364 | -6 | 161,360 | 1.7% | 7.24B | 4 |
| 58 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 3,915 | +50 | 63,216 | 2.4% | 8.03B | 7 |
| 59 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,854 | +15 | 384,026 | 0.8% | 7.24B | 8 |
| 60 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,837 | -9 | 130,338 | 1.7% | 8.54B | 2 |
| 61 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,596 | -152 | 35,876 | 2.6% | 22.64B | 1 |
| 62 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,579 | -307 | 955,011 | 0.3% | 1.66B | 1 |
| 63 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,456 | +5 | 26,909 | 2.7% | 27.43B | 3 |
| 64 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,439 | -45 | 85,432 | 1.9% | 7.45B | 1 |
| 65 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,334 | -160 | 611,304 | 0.5% | 22.64B | 1 |
| 66 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,295 | +4 | 5,052,294 | 0.1% | 122.61B | 1 |
| 67 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,289 | -74 | 7,770 | 3.1% | 3.93B | 2 |
| 68 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,840 | -14 | 100,733 | 1.4% | 2.89B | 1 |
| 69 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,833 | +11 | 74,336 | 1.6% | 14.08B | 1 |
| 70 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,801 | -49 | 45,696 | 1.9% | 2.61B | 3 |
| 71 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,771 | +14 | 93,134 | 1.4% | 2.22B | 1 |
| 72 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,751 | +46 | 25,023 | 2.2% | 12.19B | 2 |
| 73 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,624 | -86 | 43,362 | 1.8% | 56.7M | 1 |
| 74 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,549 | -65 | 99,288 | 1.3% | 8.03B | 10 |
| 75 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,537 | +39 | 18,074 | 2.1% | 4.33B | 3 |
| 76 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,431 | +21 | 58,561 | 1.5% | 7.77B | 3 |
| 77 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,291 | -91 | 505,268 | 0.4% | 9.15B | 1 |
| 78 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,127 | +12 | 160,350 | 0.8% | 23.57B | 2 |
| 79 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,984 | +14 | 11,700 | 1.8% | 28.84B | 3 |
| 80 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 1,971 | -34 | 27,808 | 1.5% | 572.6M | 5 |
| 81 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,946 | +166 | 221,490 | 0.6% | 12.19B | 3 |
| 82 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,922 | -9 | 26,365 | 1.5% | 11.17B | 5 |
| 83 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,846 | -9 | 34,034 | 1.4% | 11.17B | 5 |
| 84 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,777 | +4 | 177,580 | 0.6% | 11.51B | 9 |
| 85 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,770 | -48 | 423,035 | 0.3% | 353.4M | 1 |
| 86 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,661 | -1 | 47,280 | 1.1% | 12.19B | 2 |
| 87 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 1,598 | -66 | 105,688 | 0.8% | 30.68B | 1 |
| 88 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,530 | +692 | 88,870 | 0.8% | 9.15B | 1 |
| 89 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,494 | -1 | 57,128 | 1.0% | 7.24B | 5 |
| 90 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,492 | -3 | 12,395 | 1.3% | 9.82B | 1 |
| 91 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,412 | +92 | 14,464 | 1.2% | 40.43B | 2 |
| 92 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,407 | -5 | 55,756 | 0.9% | 7.24B | 1 |
| 93 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,373 | -62 | 3,615 | 1.3% | 9.15B | 2 |
| 94 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,346 | +26 | 232,878 | 0.4% | 35.13B | 4 |
| 95 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,323 | -90 | 419,116 | 0.3% | 1.20B | 1 |
| 96 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,217 | -98 | 403,868 | 0.2% | 3.21B | 1 |
| 97 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,193 | +22 | 3,028 | 1.2% | 852,480 | 2 |
| 98 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,149 | -25 | 456,490 | 0.2% | 40.43B | 1 |
| 99 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,148 | -10 | 60,648 | 0.7% | 1.35B | 3 |
| 100 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,074 | +15 | 58,354 | 0.7% | 7.55B | 1 |
| 101 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,069 | -12 | 98,395 | 0.5% | 1.35B | 8 |
| 102 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,000 | -45 | 54,065 | 0.6% | 9.24B | 4 |
| 103 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 984 | -44 | 37,102 | 0.7% | 22.64B | 1 |
| 104 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 980 | -54 | 162,151 | 0.4% | 1.10B | 1 |
| 105 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 967 | -63 | 360,595 | 0.2% | — | 3 |
| 106 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 942 | +14 | 29,097 | 0.7% | 9.24B | 2 |
| 107 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 900 | -53 | 188,783 | 0.3% | 6.74B | 1 |
| 108 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 896 | +1 | 23,237 | 0.7% | 9.24B | 2 |
| 109 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 876 | -55 | 305,435 | 0.2% | 6.74B | 2 |
| 110 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 873 | +11 | 23,281 | 0.7% | 2.61B | 2 |
| 111 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 846 | -53 | 149,438 | 0.3% | 13.02B | 1 |
| 112 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 836 | +1 | 2,918 | 0.8% | 608.3M | 1 |
| 113 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 823 | -2 | 46,058 | 0.6% | 12.25B | 3 |
| 114 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 816 | -1 | 6,705 | 0.8% | 11.51B | 5 |
| 115 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 794 | -58 | 181,628 | 0.3% | 12.25B | 6 |
| 116 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 782 | -109 | 14,898 | 0.7% | 9.15B | 1 |
| 117 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 655 | +8 | 32,778 | 0.5% | 33.12B | 1 |
| 118 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 623 | +11 | 13,007 | 0.6% | 27.23B | 2 |
| 119 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 596 | +7 | 35,539 | 0.4% | 14.03B | 1 |
| 120 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 572 | +1 | 41,950 | 0.4% | 70.55B | 3 |
| 121 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 529 | -13 | 21,618 | 0.4% | 3.20B | 2 |
| 122 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 529 | +9 | 3,444 | 0.5% | 4.02B | 2 |
| 123 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 528 | +5 | 33,589 | 0.4% | 40.43B | 2 |
| 124 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 511 | -15 | 4,499 | 0.5% | 30.68B | 1 |
| 125 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 442 | -4 | 40,011 | 0.3% | 7.48B | 2 |
| 126 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 438 | +7 | 42,541 | 0.3% | 11.17B | 1 |
| 127 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 431 | -9 | 17,753 | 0.4% | 1.54B | 4 |
| 128 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 428 | +2 | 3,425 | 0.4% | 40.43B | 2 |
| 129 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 406 | +8 | 113,084 | 0.2% | 7.29B | 2 |
| 130 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 387 | -4 | 9,108 | 0.4% | 9.57B | 1 |
| 131 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 354 | +4 | 45,161 | 0.2% | 7.70B | 5 |
| 132 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 347 | +2 | 17,140 | 0.3% | 7.29B | 2 |
| 133 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 343 | -14 | 10,371 | 0.3% | 4.30B | 3 |
| 134 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 314 | -1 | 71,096 | 0.2% | 8.03B | 3 |
| 135 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 300 | +1 | 234,094 | 0.1% | — | 2 |
| 136 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 292 | -2 | 13,130 | 0.3% | 70.55B | 2 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 276 | +3 | 107,716 | 0.1% | — | 3 |
| 138 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 236 | +9 | 322,652 | 0.1% | 7.24B | 2 |
| 139 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 228 | -11 | 4,898 | 0.2% | 8.03B | 3 |
| 140 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 213 | 0 | 3,038 | 0.2% | 3.02B | 1 |
| 141 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 212 | -7 | 2,084 | 0.2% | — | 1 |
| 142 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 190 | +4 | 4,710 | 0.2% | — | 1 |
| 143 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 183 | -1 | 38,388 | 0.1% | 27.23B | 3 |
| 144 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 183 | -5 | 19,990 | 0.2% | 68.98B | 2 |
| 145 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 176 | -1 | 28,734 | 0.1% | 46.70B | 6 |
| 146 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 152 | -4 | 1,095 | 0.2% | 7.24B | 1 |
| 147 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 147 | -1 | 5,290 | 0.1% | 70.55B | 3 |
| 148 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 145 | -2 | 644 | 0.1% | 437.8M | 1 |
| 149 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 142 | -3 | 5,419 | 0.1% | 437.8M | 1 |
| 150 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 141 | -1 | 4,828 | 0.1% | — | 1 |
| 151 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 140 | -3 | 1,491 | 0.1% | 560.9M | 1 |
| 152 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 140 | 0 | 3,435 | 0.1% | 31.59B | 6 |
| 153 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 115 | +1 | 78,784 | 0.1% | — | 1 |
| 154 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 113 | 0 | 410 | 0.1% | 437.8M | 1 |
| 155 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 110 | +1 | 444 | 0.1% | 437.8M | 1 |
| 156 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 107 | -7 | 30,036 | 0.1% | 1.01B | 1 |
| 157 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 105 | -2 | 339 | 0.1% | 437.8M | 1 |
| 158 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 103 | -1 | 1,543 | 0.1% | 1.62B | 1 |
| 159 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 102 | -2 | 1,280 | 0.1% | 380.0M | 1 |
| 160 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 93 | +1 | 5,656 | 0.1% | — | 1 |
| 161 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 93 | +3 | 38,907 | 0.1% | 70.55B | 3 |
| 162 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 92 | 0 | 7,607 | 0.1% | 31.58B | 6 |
| 163 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 89 | +5 | 1,229 | 0.1% | 3.02B | 1 |
| 164 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 82 | -2 | 3,162 | 0.1% | 2.06B | 1 |
| 165 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 82 | -1 | 987 | 0.1% | — | 1 |
| 166 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 80 | -6 | 261 | 0.1% | 3.89B | 1 |
| 167 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 78 | -1 | 1,735 | 0.1% | 1.64B | 1 |
| 168 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 67 | +3 | 2,707 | 0.1% | — | 1 |
| 169 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 65 | +5 | 14,897 | 0.1% | 1.35B | 1 |
| 170 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 59 | 0 | 1,485 | 0.1% | 9.66B | 1 |
| 171 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 58 | +1 | 2,174 | 0.1% | 8.90B | 1 |
| 172 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 54 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 173 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 54 | +5 | 565 | 0.1% | 9.66B | 1 |
| 174 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 46 | -6 | 695 | 0.0% | 6.25B | 2 |
| 175 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 44 | -1 | 255 | 0.0% | 4.55B | 1 |
| 176 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 43 | 0 | 3,773 | 0.0% | 8.19B | 1 |
| 177 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 43 | 0 | 1,552 | 0.0% | 31.58B | 2 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 40 | -2 | 547,946 | 0.0% | 23.85B | 1 |
| 179 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 39 | +1 | 435 | 0.0% | 12.25B | 1 |
| 180 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 28 | 0 | 111,782 | 0.0% | 7.54B | 3 |
| 181 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 23 | +1 | 636 | 0.0% | 1.35B | 1 |
| 182 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 22 | 0 | 1,502 | 0.0% | 8.03B | 1 |
| 183 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 21 | +1 | 185 | 0.0% | 7.24B | 1 |
| 184 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 21 | 0 | 6,197 | 0.0% | 12.25B | 3 |
| 185 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 19 | +3 | 146 | 0.0% | 4.33B | 1 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,991,819 | 310,905,195 | 27 | 2.2% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 155,984 | 689,857 | 7 | 19.7% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 148,310 | 6,740,518 | 14 | 2.2% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 103,877 | 152,157 | 4 | 41.2% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 63,317 | 6,188,039 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 37,413 | 2,755,853 | 18 | 1.3% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 30,799 | 1,499,049 | 10 | 1.9% |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 24,231 | 599,423 | 13 | 3.5% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,862 | 621,083 | 5 | 2.8% |
| 10 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 12,840 | 876,186 | 3 | 1.3% |
| 11 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 12,249 | 1,343,951 | 6 | 0.8% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,410 | 387,361 | 13 | 2.3% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 10,242 | 90,020 | 4 | 5.4% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 8,158 | 464,715 | 6 | 1.4% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,120 | 212,290 | 3 | 2.0% |
| 16 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,747 | 168,132 | 5 | 2.1% |
| 17 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 5,595 | 1,169,647 | 4 | 0.4% |
| 18 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 5,023 | 87,250 | 2 | 2.7% |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,781 | 20,165 | 2 | 4.0% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,090 | 706,678 | 2 | 0.5% |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,292 | 408,246 | 12 | 0.6% |
| 22 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,765 | 2,169,039 | 9 | 0.1% |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 2,726 | 500,372 | 3 | 0.5% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,305 | 174,576 | 4 | 0.8% |
| 25 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,109 | 110,187 | 2 | 1.0% |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 1,843 | 666,030 | 2 | 0.2% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 714 | 94,813 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 69 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,381,202 | 63,803,720 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 152,436 | 552,921 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 103,602 | 139,563 | 13 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.2 | 44,256 | 44,310 | 18 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 25,588 | 4,733,231 | 21 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 15,727 | 761,618 | 25 |
| 7 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 10,242 | 90,020 | 31 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-9B-Instruct (2512) | 9,684 | 174,490 | 32 |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 5,809 | 30,101 | 42 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,484 | 145,981 | 44 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,324 | 127,118 | 47 |
| 12 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 5,023 | 87,250 | 49 |
| 13 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 4,981 | 114,494 | 51 |
| 14 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 4,836 | 807,847 | 52 |
| 15 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,479 | 51,652 | 55 |
| 16 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,364 | 161,360 | 57 |
| 17 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 3,915 | 63,216 | 58 |
| 18 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,854 | 384,026 | 59 |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,289 | 7,770 | 67 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,833 | 74,336 | 69 |
| 21 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,549 | 99,288 | 74 |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 1,598 | 105,688 | 87 |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,148 | 60,648 | 99 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 980 | 162,151 | 104 |
| 25 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 967 | 360,595 | 105 |
| 26 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2512) | 823 | 46,058 | 113 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 141 | 4,828 | 150 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Magistral 24B reasoning | 40 | 547,946 | 178 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 41.2% | 103,877 | 152,157 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 19.7% | 155,984 | 689,857 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 5.4% | 10,242 | 90,020 | 13 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.0% | 4,781 | 20,165 | 19 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3.5% | 24,231 | 599,423 | 8 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,862 | 621,083 | 9 |
| 7 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 2.7% | 5,023 | 87,250 | 18 |
| 8 | [mii-llm](https://huggingface.co/mii-llm) | 2.3% | 11,410 | 387,361 | 12 |
| 9 | [mistralai](https://huggingface.co/mistralai) | 2.2% | 6,991,819 | 310,905,195 | 1 |
| 10 | [speakleash](https://huggingface.co/speakleash) | 2.2% | 148,310 | 6,740,518 | 3 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.1% | 5,747 | 168,132 | 16 |
| 12 | [ilsp](https://huggingface.co/ilsp) | 2.0% | 6,120 | 212,290 | 15 |
| 13 | [BSC-LT](https://huggingface.co/BSC-LT) | 1.9% | 30,799 | 1,499,049 | 7 |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.4% | 8,158 | 464,715 | 14 |
| 15 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.3% | 12,840 | 876,186 | 10 |
| 16 | [utter-project](https://huggingface.co/utter-project) | 1.3% | 37,413 | 2,755,853 | 6 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 63,317 | 6,188,039 | 5 |
| 18 | [TildeAI](https://huggingface.co/TildeAI) | 1.0% | 2,109 | 110,187 | 25 |
| 19 | [PleIAs](https://huggingface.co/PleIAs) | 0.8% | 12,249 | 1,343,951 | 11 |
| 20 | [croissantllm](https://huggingface.co/croissantllm) | 0.8% | 2,305 | 174,576 | 24 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.6% | 3,292 | 408,246 | 21 |
| 22 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,090 | 706,678 | 20 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.5% | 2,726 | 500,372 | 23 |
| 24 | [LeoLM](https://huggingface.co/LeoLM) | 0.4% | 5,595 | 1,169,647 | 17 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 714 | 94,813 | 27 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.2% | 1,843 | 666,030 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,765 | 2,169,039 | 22 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 69 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
