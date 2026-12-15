# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-15
- **Generated at:** 2026-12-15T01:07:00Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,384,138 | +47,642 | 63,119,444 | 3.8% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 854,788 | +4,104 | 67,784,164 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 686,321 | +12,018 | 5,245,838 | 12.8% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 640,558 | -1,501 | 7,217,496 | 8.8% | 4.68B | 1 |
| 5 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 363,313 | +17,583 | 46,907,952 | 0.8% | 7.24B | 2 |
| 6 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 337,688 | +3,981 | 354,288 | 74.3% | — | 2 |
| 7 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 319,072 | -644 | 33,163,200 | 1.0% | 46.70B | 2 |
| 8 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 265,958 | -5,159 | 2,843,262 | 9.0% | 8.92B | 6 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 247,172 | -5,528 | 6,173,788 | 3.9% | 3.85B | 7 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 189,421 | +1,332 | 5,228,254 | 3.6% | 24.01B | 2 |
| 11 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 188,975 | +10,152 | 8,800,299 | 2.1% | 8.02B | 1 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 145,857 | -91 | 477,546 | 25.3% | 12.77B | 4 |
| 13 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 101,098 | -4,866 | 5,748,934 | 1.7% | 24.01B | 1 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 88,840 | +75 | 7,819,172 | 1.1% | 23.57B | 2 |
| 15 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 88,120 | +3,864 | 100,708 | 43.9% | 31.59B | 6 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 78,011 | -1,122 | 16,761,863 | 0.5% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 49,435 | +820 | 800,676 | 5.5% | 119.40B | 3 |
| 18 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 44,712 | -10,123 | 4,332,130 | 1.0% | 11.34B | 11 |
| 19 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 34,742 | -419 | 11,330,737 | 0.3% | 140.63B | 2 |
| 20 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 31,456 | +1,392 | 31,469 | 23.9% | 11.17B | 8 |
| 21 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 28,960 | +505 | 398,603 | 5.8% | 24.01B | 2 |
| 22 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 27,418 | -789 | 4,723,104 | 0.6% | 8.05B | 2 |
| 23 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 23,350 | +192 | 758,554 | 2.7% | 7.77B | 5 |
| 24 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 21,898 | +114 | 284,035 | 5.7% | 4.76B | 8 |
| 25 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 17,969 | +202 | 1,140,954 | 1.4% | 127.70B | 2 |
| 26 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 17,877 | -1,173 | 23,253 | 14.5% | 11.17B | 8 |
| 27 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,522 | +104 | 818,831 | 1.8% | 11.25B | 10 |
| 28 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 13,376 | -476 | 261,479 | 3.7% | — | 1 |
| 29 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,228 | +13 | 4,959,423 | 0.3% | 122.61B | 1 |
| 30 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,734 | +110 | 101,288 | 6.3% | — | 5 |
| 31 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 10,907 | -45 | 760,245 | 1.3% | 8.90B | 5 |
| 32 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,546 | +106 | 152,717 | 3.8% | — | 2 |
| 33 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,007 | +245 | 74,079 | 5.2% | 1.60B | 10 |
| 34 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 8,814 | -168 | 534,318 | 1.4% | 7.24B | 8 |
| 35 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,655 | -48 | 5,400,542 | 0.2% | 22.25B | 1 |
| 36 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 8,368 | -175 | 169,947 | 3.1% | 9.15B | 1 |
| 37 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 8,297 | +173 | 87,120 | 4.4% | 9.09B | 1 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,427 | +318 | 30,927 | 5.7% | 3.83B | 5 |
| 39 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,376 | -139 | 1,005,608 | 0.7% | 24.26B | 1 |
| 40 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,723 | -683 | 954,506 | 0.6% | 1.66B | 1 |
| 41 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,538 | -267 | 35,654 | 4.8% | 22.64B | 1 |
| 42 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 5,846 | +581 | 137,214 | 2.5% | 7.48B | 10 |
| 43 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,564 | +53 | 143,958 | 2.3% | 2.89B | 1 |
| 44 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,492 | -25 | 164,841 | 2.1% | 351.6M | 1 |
| 45 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,486 | -143 | 557,466 | 0.8% | 70.60B | 2 |
| 46 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 5,445 | +19 | 50,383 | 3.6% | 13.29B | 3 |
| 47 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,410 | -40 | 22,779 | 4.4% | 1.51B | 6 |
| 48 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,237 | +6 | 28,631 | 4.1% | 4.30B | 2 |
| 49 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,235 | -284 | 504,372 | 0.9% | 9.15B | 1 |
| 50 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,198 | +123 | 812,807 | 0.6% | 23.57B | 2 |
| 51 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 5,067 | +629 | 158,603 | 2.0% | 2.25B | 7 |
| 52 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,970 | -151 | 610,379 | 0.7% | 22.64B | 1 |
| 53 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,953 | +28 | 146,005 | 2.0% | 7.40B | 3 |
| 54 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,782 | +99 | 175,107 | 1.7% | 11.17B | 16 |
| 55 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 4,712 | -28 | 125,082 | 2.1% | 8.42B | 7 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,430 | +97 | 159,758 | 1.7% | 7.24B | 4 |
| 57 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,128 | +4 | 13,902 | 3.6% | 40.43B | 2 |
| 58 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,067 | +10 | 40,749 | 2.9% | 72.01B | 4 |
| 59 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 3,960 | +138 | 60,997 | 2.5% | 8.03B | 7 |
| 60 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,881 | +21 | 129,000 | 1.7% | 8.54B | 2 |
| 61 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,740 | +19 | 382,479 | 0.8% | 7.24B | 8 |
| 62 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,708 | +492 | 112,466 | 1.7% | 7.45B | 1 |
| 63 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,473 | +11 | 5,051,174 | 0.1% | 122.61B | 1 |
| 64 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,234 | +7 | 26,150 | 2.6% | 27.43B | 3 |
| 65 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,226 | -36 | 44,760 | 2.2% | 2.61B | 3 |
| 66 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 3,157 | -9 | 42,405 | 2.2% | 56.7M | 1 |
| 67 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,144 | +83 | 6,367 | 3.0% | 3.93B | 2 |
| 68 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 3,140 | +535 | 805,741 | 0.3% | — | 3 |
| 69 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,137 | -65 | 27,237 | 2.5% | 572.6M | 5 |
| 70 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,918 | +6 | 99,675 | 1.5% | 2.89B | 1 |
| 71 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,903 | +300 | 84,142 | 1.6% | 7.45B | 1 |
| 72 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,859 | +6 | 73,306 | 1.6% | 14.08B | 1 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,782 | +7 | 92,115 | 1.4% | 2.22B | 1 |
| 74 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,713 | -218 | 24,097 | 2.2% | 12.19B | 2 |
| 75 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,552 | -23 | 98,080 | 1.3% | 8.03B | 10 |
| 76 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,485 | -43 | 105,338 | 1.2% | 30.68B | 1 |
| 77 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,429 | +9 | 159,852 | 0.9% | 23.57B | 2 |
| 78 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 2,411 | +628 | 84,529 | 1.3% | 7.04B | 4 |
| 79 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,347 | +24 | 422,397 | 0.4% | 353.4M | 1 |
| 80 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,272 | -202 | 57,516 | 1.4% | 7.77B | 3 |
| 81 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,194 | +24 | 3,314 | 2.1% | 9.15B | 2 |
| 82 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,174 | +398 | 673,706 | 0.3% | 7.45B | 2 |
| 83 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,139 | +15 | 403,592 | 0.4% | 3.21B | 1 |
| 84 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,118 | +12 | 418,766 | 0.4% | 1.20B | 1 |
| 85 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,874 | +136 | 177,222 | 0.7% | 11.51B | 9 |
| 86 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,724 | +28 | 16,619 | 1.5% | 4.33B | 3 |
| 87 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,605 | -44 | 53,857 | 1.0% | 9.24B | 4 |
| 88 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,553 | +1 | 46,865 | 1.1% | 12.19B | 2 |
| 89 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,540 | -2 | 56,579 | 1.0% | 7.24B | 5 |
| 90 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,536 | -20 | 11,698 | 1.4% | 9.82B | 1 |
| 91 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,536 | -58 | 360,436 | 0.3% | — | 3 |
| 92 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,507 | -34 | 161,984 | 0.6% | 1.10B | 1 |
| 93 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,454 | -53 | 36,883 | 1.1% | 22.64B | 1 |
| 94 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,453 | +19 | 220,705 | 0.5% | 12.19B | 3 |
| 95 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,452 | +1 | 55,246 | 0.9% | 7.24B | 1 |
| 96 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,433 | -37 | 188,637 | 0.5% | 6.74B | 1 |
| 97 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,420 | -47 | 305,289 | 0.4% | 6.74B | 2 |
| 98 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,410 | +47 | 10,995 | 1.3% | 28.84B | 3 |
| 99 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,382 | -47 | 149,302 | 0.6% | 13.02B | 1 |
| 100 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,372 | -157 | 14,722 | 1.2% | 9.15B | 1 |
| 101 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,346 | -46 | 181,499 | 0.5% | 12.25B | 6 |
| 102 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,270 | +42 | 60,199 | 0.8% | 1.35B | 3 |
| 103 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,231 | +2 | 232,328 | 0.4% | 35.13B | 4 |
| 104 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,216 | +59 | 97,964 | 0.6% | 1.35B | 8 |
| 105 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,155 | +14 | 25,303 | 0.9% | 11.17B | 5 |
| 106 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,120 | +17 | 456,036 | 0.2% | 40.43B | 1 |
| 107 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,093 | +12 | 32,994 | 0.8% | 11.17B | 5 |
| 108 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 835 | +28 | 45,747 | 0.6% | 12.25B | 3 |
| 109 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 835 | -14 | 57,820 | 0.5% | 7.55B | 1 |
| 110 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 822 | -101 | 87,622 | 0.4% | 9.15B | 1 |
| 111 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 811 | +12 | 6,572 | 0.8% | 11.51B | 5 |
| 112 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 742 | +5 | 2,506 | 0.7% | 608.3M | 1 |
| 113 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 713 | +10 | 803 | 0.7% | 9.09B | 1 |
| 114 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 608 | +3 | 32,528 | 0.5% | 33.12B | 1 |
| 115 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 591 | +1 | 41,728 | 0.4% | 70.55B | 3 |
| 116 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 585 | +35 | 22,836 | 0.5% | 2.61B | 2 |
| 117 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 544 | -6 | 35,293 | 0.4% | 14.03B | 1 |
| 118 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 536 | -7 | 17,663 | 0.5% | 1.54B | 4 |
| 119 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 529 | +3 | 4,325 | 0.5% | 30.68B | 1 |
| 120 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 517 | +20 | 28,583 | 0.4% | 9.24B | 2 |
| 121 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 499 | +1 | 33,476 | 0.4% | 40.43B | 2 |
| 122 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 465 | +1 | 3,347 | 0.4% | 4.02B | 2 |
| 123 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 458 | -22 | 10,245 | 0.4% | 4.30B | 3 |
| 124 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 443 | +149 | 39,917 | 0.3% | 7.48B | 2 |
| 125 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 432 | -12 | 21,369 | 0.4% | 3.20B | 2 |
| 126 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 409 | 0 | 3,398 | 0.4% | 31.59B | 6 |
| 127 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 408 | -1 | 3,355 | 0.4% | 40.43B | 2 |
| 128 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 401 | -1 | 42,396 | 0.3% | 11.17B | 1 |
| 129 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 389 | +24 | 112,979 | 0.2% | 7.29B | 2 |
| 130 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 384 | -8 | 38,337 | 0.3% | 27.23B | 3 |
| 131 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 379 | 0 | 2,175 | 0.4% | 852,480 | 2 |
| 132 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 355 | -6 | 22,601 | 0.3% | 9.24B | 2 |
| 133 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 355 | +78 | 45,066 | 0.2% | 7.70B | 5 |
| 134 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 339 | -5 | 4,841 | 0.3% | 8.03B | 3 |
| 135 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 336 | +2 | 12,612 | 0.3% | 27.23B | 2 |
| 136 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 331 | +1 | 8,893 | 0.3% | 9.57B | 1 |
| 137 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 287 | +5 | 16,998 | 0.2% | 7.29B | 2 |
| 138 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 285 | +12 | 70,933 | 0.2% | 8.03B | 3 |
| 139 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 276 | +2 | 2,037 | 0.3% | — | 1 |
| 140 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 251 | -6 | 3,003 | 0.2% | 3.02B | 1 |
| 141 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 243 | +12 | 233,959 | 0.1% | — | 2 |
| 142 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 228 | 0 | 12,999 | 0.2% | 70.55B | 2 |
| 143 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 220 | +4 | 322,572 | 0.1% | 7.24B | 2 |
| 144 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 210 | +9 | 107,579 | 0.1% | — | 3 |
| 145 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 210 | -1 | 635 | 0.2% | 437.8M | 1 |
| 146 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 179 | -8 | 5,397 | 0.2% | 437.8M | 1 |
| 147 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 141 | +6 | 4,793 | 0.1% | — | 1 |
| 148 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 141 | +2 | 4,623 | 0.1% | — | 1 |
| 149 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 140 | +1 | 1,465 | 0.1% | 560.9M | 1 |
| 150 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 137 | +3 | 1,047 | 0.1% | 7.24B | 1 |
| 151 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 136 | +1 | 1,519 | 0.1% | 1.62B | 1 |
| 152 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 132 | -7 | 398 | 0.1% | 437.8M | 1 |
| 153 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 130 | -7 | 330 | 0.1% | 437.8M | 1 |
| 154 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 128 | -15 | 28,623 | 0.1% | 46.70B | 6 |
| 155 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 122 | -1 | 430 | 0.1% | 437.8M | 1 |
| 156 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 118 | 0 | 7,605 | 0.1% | 31.58B | 6 |
| 157 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 116 | -2 | 29,964 | 0.1% | 1.01B | 1 |
| 158 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 115 | -4 | 78,752 | 0.1% | — | 1 |
| 159 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 115 | +3 | 1,259 | 0.1% | 380.0M | 1 |
| 160 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 114 | 0 | 111,782 | 0.1% | 7.54B | 3 |
| 161 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 112 | +5 | 19,883 | 0.1% | 68.98B | 2 |
| 162 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 105 | 0 | 38,863 | 0.1% | 70.55B | 3 |
| 163 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 101 | 0 | 216 | 0.1% | 3.89B | 1 |
| 164 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 98 | -3 | 3,135 | 0.1% | 2.06B | 1 |
| 165 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 93 | -2 | 5,202 | 0.1% | 70.55B | 3 |
| 166 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 87 | -4 | 5,627 | 0.1% | — | 1 |
| 167 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 87 | +5 | 1,710 | 0.1% | 1.64B | 1 |
| 168 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 84 | -6 | 2,678 | 0.1% | — | 1 |
| 169 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 84 | -1 | 1,206 | 0.1% | 3.02B | 1 |
| 170 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 81 | -4 | 1,457 | 0.1% | 9.66B | 1 |
| 171 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 77 | +4 | 959 | 0.1% | — | 1 |
| 172 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 76 | -3 | 14,877 | 0.1% | 1.35B | 1 |
| 173 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 65 | -4 | 2,157 | 0.1% | 8.90B | 1 |
| 174 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 62 | +1 | 540 | 0.1% | 9.66B | 1 |
| 175 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 58 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 176 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 57 | 0 | 131 | 0.1% | 4.33B | 1 |
| 177 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 48 | +15 | 3,762 | 0.0% | 8.19B | 1 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 44 | 0 | 547,933 | 0.0% | 23.85B | 1 |
| 179 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 43 | -3 | 664 | 0.0% | 6.25B | 2 |
| 180 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 42 | 0 | 421 | 0.0% | 12.25B | 1 |
| 181 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 35 | 0 | 239 | 0.0% | 4.55B | 1 |
| 182 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 26 | -2 | 1,489 | 0.0% | 8.03B | 1 |
| 183 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 26 | 0 | 179 | 0.0% | 7.24B | 1 |
| 184 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 23 | -7 | 627 | 0.0% | 1.35B | 1 |
| 185 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 10 | +2 | 6,181 | 0.0% | 12.25B | 3 |
| 186 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 8 | 0 | 306,791 | 0.0% | 1.47B | 4 |
| 187 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 8 | 0 | 1,517 | 0.0% | 31.58B | 2 |
| 188 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 189 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | 0 | 68,909 | 0.0% | 7.11B | 1 |
| 190 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 3 | 0 | 2,175 | 0.0% | 47.00B | 2 |
| 191 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 192 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 1 | 0 | 893,763 | 0.0% | 186.1M | 4 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,939,239 | 308,486,958 | 27 | 2.2% |
| 2 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 166,248 | 6,694,923 | 14 | 2.4% |
| 3 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 149,469 | 612,984 | 7 | 21.0% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 88,655 | 113,228 | 4 | 41.6% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 63,852 | 6,162,507 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 55,269 | 2,744,550 | 18 | 1.9% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 37,000 | 1,488,025 | 10 | 2.3% |
| 8 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 20,006 | 613,768 | 5 | 2.8% |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 19,793 | 590,671 | 13 | 2.9% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 15,948 | 1,340,049 | 6 | 1.1% |
| 11 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,744 | 383,447 | 13 | 2.4% |
| 12 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,010 | 87,923 | 4 | 4.8% |
| 13 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 8,785 | 870,314 | 3 | 0.9% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 7,769 | 460,694 | 6 | 1.4% |
| 15 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,834 | 166,007 | 5 | 2.2% |
| 16 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,510 | 210,065 | 3 | 1.8% |
| 17 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,680 | 18,065 | 2 | 4.0% |
| 18 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 4,322 | 499,923 | 3 | 0.7% |
| 19 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 3,960 | 705,051 | 2 | 0.5% |
| 20 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,895 | 407,043 | 12 | 0.8% |
| 21 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 3,705 | 1,167,162 | 4 | 0.3% |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,014 | 109,663 | 2 | 1.4% |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 2,956 | 665,725 | 2 | 0.4% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,765 | 2,167,778 | 9 | 0.1% |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,585 | 173,667 | 4 | 0.9% |
| 26 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 2,411 | 84,529 | 2 | 1.3% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 758 | 94,619 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 161 | 727,438 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,384,138 | 63,119,444 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 145,857 | 477,546 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 88,120 | 100,708 | 15 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 44,712 | 4,332,130 | 18 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 27,418 | 4,723,104 | 22 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 23,350 | 758,554 | 23 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 13,376 | 261,479 | 28 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 8,297 | 87,120 | 37 |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,564 | 143,958 | 43 |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 5,445 | 50,383 | 46 |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 5,237 | 28,631 | 48 |
| 12 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 4,712 | 125,082 | 55 |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,430 | 159,758 | 56 |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 3,960 | 60,997 | 59 |
| 15 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,740 | 382,479 | 61 |
| 16 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 3,708 | 112,466 | 62 |
| 17 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,144 | 6,367 | 67 |
| 18 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 3,140 | 805,741 | 68 |
| 19 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,859 | 73,306 | 72 |
| 20 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,552 | 98,080 | 75 |
| 21 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,485 | 105,338 | 76 |
| 22 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 2,411 | 84,529 | 78 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,536 | 360,436 | 91 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,507 | 161,984 | 92 |
| 25 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,346 | 181,499 | 101 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,270 | 60,199 | 102 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 141 | 4,793 | 147 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 114 | 111,782 | 160 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 41.6% | 88,655 | 113,228 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 21.0% | 149,469 | 612,984 | 3 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 4.8% | 9,010 | 87,923 | 12 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.0% | 4,680 | 18,065 | 17 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.9% | 19,793 | 590,671 | 9 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 20,006 | 613,768 | 8 |
| 7 | [speakleash](https://huggingface.co/speakleash) | 2.4% | 166,248 | 6,694,923 | 2 |
| 8 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,744 | 383,447 | 11 |
| 9 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.3% | 37,000 | 1,488,025 | 7 |
| 10 | [mistralai](https://huggingface.co/mistralai) | 2.2% | 6,939,239 | 308,486,958 | 1 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,834 | 166,007 | 15 |
| 12 | [utter-project](https://huggingface.co/utter-project) | 1.9% | 55,269 | 2,744,550 | 6 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.8% | 5,510 | 210,065 | 16 |
| 14 | [TildeAI](https://huggingface.co/TildeAI) | 1.4% | 3,014 | 109,663 | 22 |
| 15 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.4% | 7,769 | 460,694 | 14 |
| 16 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 1.3% | 2,411 | 84,529 | 26 |
| 17 | [PleIAs](https://huggingface.co/PleIAs) | 1.1% | 15,948 | 1,340,049 | 10 |
| 18 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 63,852 | 6,162,507 | 5 |
| 19 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,585 | 173,667 | 25 |
| 20 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.9% | 8,785 | 870,314 | 13 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.8% | 3,895 | 407,043 | 20 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.7% | 4,322 | 499,923 | 18 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 3,960 | 705,051 | 19 |
| 24 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 758 | 94,619 | 27 |
| 25 | [Voicelab](https://huggingface.co/Voicelab) | 0.4% | 2,956 | 665,725 | 23 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.3% | 3,705 | 1,167,162 | 21 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,765 | 2,167,778 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 161 | 727,438 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
