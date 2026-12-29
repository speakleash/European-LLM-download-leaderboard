# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-29
- **Generated at:** 2026-12-29T14:49:16Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,190,663 | -60,068 | 63,940,075 | 3.4% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 803,997 | -1,107 | 68,177,057 | 1.2% | 7.24B | 1 |
| 3 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 795,322 | +15,790 | 824,041 | 86.1% | — | 2 |
| 4 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 608,274 | -5,071 | 5,518,109 | 10.8% | 13.95B | 6 |
| 5 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 306,606 | +8,350 | 2,994,620 | 9.9% | 8.92B | 6 |
| 6 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 298,773 | +4,647 | 6,340,868 | 4.6% | 3.85B | 7 |
| 7 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 292,227 | -789 | 8,939,219 | 3.2% | 8.02B | 1 |
| 8 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 287,084 | -1,509 | 33,301,208 | 0.9% | 46.70B | 2 |
| 9 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 262,570 | -1,992 | 47,032,733 | 0.6% | 7.24B | 2 |
| 10 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 248,768 | -35,782 | 7,254,187 | 3.4% | 4.68B | 1 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 186,433 | +2,564 | 5,314,830 | 3.4% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 148,621 | -1,220 | 582,686 | 21.8% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 103,281 | -421 | 153,520 | 40.7% | 31.59B | 6 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 88,504 | +336 | 7,861,991 | 1.1% | 23.57B | 2 |
| 15 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 81,860 | -458 | 5,787,148 | 1.4% | 24.01B | 1 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 74,943 | -526 | 16,800,308 | 0.4% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 49,877 | -130 | 813,871 | 5.5% | 119.40B | 3 |
| 18 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 47,717 | +254 | 50,777 | 31.6% | 11.17B | 8 |
| 19 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 34,060 | +491 | 418,259 | 6.6% | 24.01B | 2 |
| 20 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 33,522 | +18,048 | 642,199 | 4.5% | 22.64B | 1 |
| 21 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 28,306 | +209 | 4,738,700 | 0.6% | 8.05B | 2 |
| 22 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 28,102 | +268 | 4,342,721 | 0.6% | 11.34B | 11 |
| 23 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 22,587 | -200 | 11,337,600 | 0.2% | 140.63B | 2 |
| 24 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 20,166 | +299 | 1,150,304 | 1.6% | 127.70B | 2 |
| 25 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,924 | +298 | 827,358 | 1.8% | 11.25B | 10 |
| 26 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 14,226 | -172 | 762,217 | 1.6% | 7.77B | 5 |
| 27 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,248 | +93 | 4,965,912 | 0.3% | 122.61B | 1 |
| 28 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 12,989 | +303 | 291,364 | 3.3% | 4.76B | 8 |
| 29 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,901 | +171 | 107,004 | 6.2% | — | 5 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 12,532 | +168 | 768,167 | 1.4% | 8.90B | 5 |
| 31 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,889 | +77 | 78,293 | 5.5% | 1.60B | 10 |
| 32 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,407 | +151 | 156,865 | 3.7% | — | 2 |
| 33 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 9,345 | +56 | 90,286 | 4.9% | 9.09B | 1 |
| 34 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,329 | -169 | 174,629 | 3.4% | 9.15B | 1 |
| 35 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 9,147 | +16 | 164,888 | 3.5% | 2.25B | 7 |
| 36 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,549 | +970 | 818,574 | 0.9% | 23.57B | 2 |
| 37 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 8,281 | -225 | 25,683 | 6.6% | 11.17B | 8 |
| 38 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,852 | -82 | 5,404,276 | 0.1% | 22.25B | 1 |
| 39 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 7,721 | +1,695 | 151,196 | 3.1% | 7.40B | 3 |
| 40 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,573 | +173 | 1,009,508 | 0.7% | 24.26B | 1 |
| 41 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 7,010 | +297 | 140,540 | 2.9% | 7.48B | 10 |
| 42 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,945 | -171 | 33,761 | 5.2% | 3.83B | 5 |
| 43 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 6,906 | -6 | 31,451 | 5.3% | 4.30B | 2 |
| 44 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,555 | -130 | 262,456 | 1.5% | — | 1 |
| 45 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,546 | +98 | 127,735 | 2.4% | 8.42B | 7 |
| 46 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 5,516 | +468 | 87,759 | 2.9% | 7.04B | 4 |
| 47 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,510 | +4 | 560,299 | 0.8% | 70.60B | 2 |
| 48 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,464 | -15 | 146,705 | 2.2% | 2.89B | 1 |
| 49 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,380 | -35 | 167,588 | 2.0% | 351.6M | 1 |
| 50 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 5,067 | +207 | 114,860 | 2.4% | 7.45B | 1 |
| 51 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 5,058 | +245 | 808,233 | 0.6% | — | 3 |
| 52 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,057 | +107 | 163,623 | 1.9% | 23.57B | 2 |
| 53 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,979 | -103 | 43,378 | 3.5% | 72.01B | 4 |
| 54 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,845 | +352 | 676,775 | 0.6% | 7.45B | 2 |
| 55 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,749 | +42 | 52,238 | 3.1% | 13.29B | 3 |
| 56 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 4,725 | -241 | 535,679 | 0.7% | 7.24B | 8 |
| 57 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,677 | +52 | 176,807 | 1.7% | 11.17B | 16 |
| 58 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,605 | +11 | 24,195 | 3.7% | 1.51B | 6 |
| 59 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 4,332 | +18 | 64,010 | 2.6% | 8.03B | 7 |
| 60 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,325 | -25 | 161,915 | 1.7% | 7.24B | 4 |
| 61 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 4,155 | -16 | 26,625 | 3.3% | 12.19B | 2 |
| 62 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,912 | +53 | 384,632 | 0.8% | 7.24B | 8 |
| 63 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,825 | +2 | 130,824 | 1.7% | 8.54B | 2 |
| 64 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,468 | +45 | 19,085 | 2.9% | 4.33B | 3 |
| 65 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,423 | +112 | 85,681 | 1.8% | 7.45B | 1 |
| 66 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,421 | -10 | 26,988 | 2.7% | 27.43B | 3 |
| 67 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,375 | -6 | 5,052,769 | 0.1% | 122.61B | 1 |
| 68 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,128 | +15 | 7,987 | 2.9% | 3.93B | 2 |
| 69 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,069 | -243 | 35,919 | 2.3% | 22.64B | 1 |
| 70 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,820 | -19 | 101,103 | 1.4% | 2.89B | 1 |
| 71 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,800 | -35 | 74,707 | 1.6% | 14.08B | 1 |
| 72 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,738 | -12 | 93,488 | 1.4% | 2.22B | 1 |
| 73 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,662 | -267 | 955,093 | 0.3% | 1.66B | 1 |
| 74 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,620 | +79 | 90,029 | 1.4% | 9.15B | 1 |
| 75 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,591 | +10 | 99,596 | 1.3% | 8.03B | 10 |
| 76 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,573 | -47 | 46,014 | 1.8% | 2.61B | 3 |
| 77 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,512 | -5 | 58,876 | 1.6% | 7.77B | 3 |
| 78 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,501 | +14 | 43,602 | 1.7% | 56.7M | 1 |
| 79 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,408 | -1 | 222,108 | 0.7% | 12.19B | 3 |
| 80 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,098 | -20 | 11,894 | 1.9% | 28.84B | 3 |
| 81 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,094 | +9 | 505,441 | 0.3% | 9.15B | 1 |
| 82 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 1,993 | +15 | 28,038 | 1.6% | 572.6M | 5 |
| 83 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,938 | +2 | 26,458 | 1.5% | 11.17B | 5 |
| 84 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,883 | -4 | 34,133 | 1.4% | 11.17B | 5 |
| 85 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,879 | +34 | 423,390 | 0.4% | 353.4M | 1 |
| 86 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,772 | -12 | 177,749 | 0.6% | 11.51B | 9 |
| 87 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,659 | -6 | 47,380 | 1.1% | 12.19B | 2 |
| 88 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,537 | +120 | 233,227 | 0.5% | 35.13B | 4 |
| 89 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 1,487 | -9 | 105,860 | 0.7% | 30.68B | 1 |
| 90 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,480 | -13 | 57,332 | 0.9% | 7.24B | 5 |
| 91 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,469 | +3 | 12,535 | 1.3% | 9.82B | 1 |
| 92 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,391 | -8 | 55,940 | 0.9% | 7.24B | 1 |
| 93 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,354 | +10 | 14,611 | 1.2% | 40.43B | 2 |
| 94 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,242 | +15 | 60,860 | 0.8% | 1.35B | 3 |
| 95 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,239 | +20 | 419,275 | 0.2% | 1.20B | 1 |
| 96 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,223 | +26 | 456,679 | 0.2% | 40.43B | 1 |
| 97 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,214 | +6 | 3,079 | 1.2% | 852,480 | 2 |
| 98 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,168 | -47 | 3,632 | 1.1% | 9.15B | 2 |
| 99 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,154 | +20 | 29,378 | 0.9% | 9.24B | 2 |
| 100 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,139 | +32 | 58,532 | 0.7% | 7.55B | 1 |
| 101 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,129 | +8 | 98,580 | 0.6% | 1.35B | 8 |
| 102 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,096 | +5 | 403,970 | 0.2% | 3.21B | 1 |
| 103 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,032 | -5 | 23,519 | 0.8% | 2.61B | 2 |
| 104 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 912 | +2 | 23,282 | 0.7% | 9.24B | 2 |
| 105 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 896 | +12 | 3,062 | 0.9% | 608.3M | 1 |
| 106 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 845 | +15 | 46,145 | 0.6% | 12.25B | 3 |
| 107 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 830 | -45 | 54,143 | 0.5% | 9.24B | 4 |
| 108 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 818 | -7 | 6,737 | 0.8% | 11.51B | 5 |
| 109 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 811 | -40 | 162,221 | 0.3% | 1.10B | 1 |
| 110 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 798 | -47 | 37,166 | 0.6% | 22.64B | 1 |
| 111 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 746 | -52 | 360,653 | 0.2% | — | 3 |
| 112 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 712 | -47 | 188,836 | 0.2% | 6.74B | 1 |
| 113 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 689 | +31 | 13,106 | 0.6% | 27.23B | 2 |
| 114 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 681 | -48 | 305,493 | 0.2% | 6.74B | 2 |
| 115 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 672 | +7 | 32,871 | 0.5% | 33.12B | 1 |
| 116 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 660 | -50 | 149,494 | 0.3% | 13.02B | 1 |
| 117 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 632 | -41 | 181,693 | 0.2% | 12.25B | 6 |
| 118 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 623 | +8 | 35,635 | 0.5% | 14.03B | 1 |
| 119 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 585 | 0 | 42,036 | 0.4% | 70.55B | 3 |
| 120 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 569 | 0 | 3,499 | 0.5% | 4.02B | 2 |
| 121 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 565 | -138 | 14,906 | 0.5% | 9.15B | 1 |
| 122 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 526 | +13 | 4,572 | 0.5% | 30.68B | 1 |
| 123 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 503 | -10 | 21,634 | 0.4% | 3.20B | 2 |
| 124 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 458 | +15 | 40,065 | 0.3% | 7.48B | 2 |
| 125 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 435 | +6 | 113,165 | 0.2% | 7.29B | 2 |
| 126 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 428 | 0 | 33,625 | 0.3% | 40.43B | 2 |
| 127 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 399 | -17 | 17,794 | 0.3% | 1.54B | 4 |
| 128 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 392 | -7 | 42,601 | 0.3% | 11.17B | 1 |
| 129 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 379 | -2 | 45,222 | 0.3% | 7.70B | 5 |
| 130 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 351 | +14 | 71,160 | 0.2% | 8.03B | 3 |
| 131 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 347 | -12 | 9,127 | 0.3% | 9.57B | 1 |
| 132 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 344 | -5 | 17,205 | 0.3% | 7.29B | 2 |
| 133 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 323 | -6 | 10,417 | 0.3% | 4.30B | 3 |
| 134 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 311 | +16 | 13,172 | 0.3% | 70.55B | 2 |
| 135 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 304 | +9 | 234,132 | 0.1% | — | 2 |
| 136 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 275 | 0 | 3,450 | 0.3% | 40.43B | 2 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 262 | +4 | 107,743 | 0.1% | — | 3 |
| 138 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 244 | +10 | 322,707 | 0.1% | 7.24B | 2 |
| 139 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 237 | +6 | 4,768 | 0.2% | — | 1 |
| 140 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 231 | -5 | 4,929 | 0.2% | 8.03B | 3 |
| 141 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 215 | 0 | 3,049 | 0.2% | 3.02B | 1 |
| 142 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 203 | +2 | 2,104 | 0.2% | — | 1 |
| 143 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 188 | +1 | 28,758 | 0.1% | 46.70B | 6 |
| 144 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 184 | +8 | 20,012 | 0.2% | 68.98B | 2 |
| 145 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 171 | +18 | 5,320 | 0.2% | 70.55B | 3 |
| 146 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 170 | 0 | 38,408 | 0.1% | 27.23B | 3 |
| 147 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 150 | +3 | 654 | 0.1% | 437.8M | 1 |
| 148 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 148 | +2 | 5,436 | 0.1% | 437.8M | 1 |
| 149 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 143 | -2 | 1,500 | 0.1% | 560.9M | 1 |
| 150 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 137 | 0 | 3,435 | 0.1% | 31.59B | 6 |
| 151 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 132 | -7 | 1,101 | 0.1% | 7.24B | 1 |
| 152 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 128 | -7 | 4,835 | 0.1% | — | 1 |
| 153 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 116 | -1 | 419 | 0.1% | 437.8M | 1 |
| 154 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 113 | 0 | 450 | 0.1% | 437.8M | 1 |
| 155 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 112 | +1 | 349 | 0.1% | 437.8M | 1 |
| 156 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 105 | 0 | 30,037 | 0.1% | 1.01B | 1 |
| 157 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 99 | -2 | 38,923 | 0.1% | 70.55B | 3 |
| 158 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 97 | -6 | 78,800 | 0.1% | — | 1 |
| 159 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 94 | +8 | 3,181 | 0.1% | 2.06B | 1 |
| 160 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 93 | +1 | 5,667 | 0.1% | — | 1 |
| 161 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 92 | 0 | 7,608 | 0.1% | 31.58B | 6 |
| 162 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 88 | +4 | 2,739 | 0.1% | — | 1 |
| 163 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 88 | -9 | 1,560 | 0.1% | 1.62B | 1 |
| 164 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 83 | -26 | 1,291 | 0.1% | 380.0M | 1 |
| 165 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 78 | +13 | 276 | 0.1% | 3.89B | 1 |
| 166 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 77 | -19 | 1,238 | 0.1% | 3.02B | 1 |
| 167 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 76 | -2 | 992 | 0.1% | — | 1 |
| 168 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 73 | -7 | 1,743 | 0.1% | 1.64B | 1 |
| 169 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 63 | -1 | 2,183 | 0.1% | 8.90B | 1 |
| 170 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 61 | -1 | 14,908 | 0.1% | 1.35B | 1 |
| 171 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 60 | 0 | 1,495 | 0.1% | 9.66B | 1 |
| 172 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 58 | -2 | 574 | 0.1% | 9.66B | 1 |
| 173 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 51 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 174 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 50 | -2 | 703 | 0.0% | 6.25B | 2 |
| 175 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 46 | -1 | 3,781 | 0.0% | 8.19B | 1 |
| 176 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 43 | -4 | 258 | 0.0% | 4.55B | 1 |
| 177 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 41 | 0 | 1,552 | 0.0% | 31.58B | 2 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 40 | 0 | 547,946 | 0.0% | 23.85B | 1 |
| 179 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 40 | -1 | 443 | 0.0% | 12.25B | 1 |
| 180 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 28 | 0 | 111,782 | 0.0% | 7.54B | 3 |
| 181 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 25 | 0 | 1,508 | 0.0% | 8.03B | 1 |
| 182 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 23 | -1 | 640 | 0.0% | 1.35B | 1 |
| 183 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 23 | +2 | 6,199 | 0.0% | 12.25B | 3 |
| 184 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 23 | +3 | 150 | 0.0% | 4.33B | 1 |
| 185 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 22 | +2 | 191 | 0.0% | 7.24B | 1 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,720,913 | 311,489,727 | 27 | 2.2% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 151,940 | 719,848 | 7 | 18.5% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 147,117 | 6,756,900 | 14 | 2.1% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 103,551 | 166,115 | 4 | 38.9% |
| 5 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 64,894 | 2,788,887 | 18 | 2.2% |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 64,870 | 6,196,538 | 7 | 1.0% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 29,324 | 1,501,013 | 10 | 1.8% |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 28,681 | 605,186 | 13 | 4.1% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 22,495 | 626,350 | 5 | 3.1% |
| 10 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 13,335 | 877,316 | 3 | 1.4% |
| 11 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 12,360 | 1,345,537 | 6 | 0.9% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,389 | 388,796 | 13 | 2.3% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,345 | 90,286 | 4 | 4.9% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 8,888 | 466,311 | 6 | 1.6% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,383 | 213,022 | 3 | 2.0% |
| 16 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 5,808 | 1,170,120 | 4 | 0.5% |
| 17 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,682 | 168,879 | 5 | 2.1% |
| 18 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 5,516 | 87,759 | 2 | 2.9% |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,597 | 20,522 | 2 | 3.8% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,156 | 707,339 | 2 | 0.5% |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,239 | 408,667 | 12 | 0.6% |
| 22 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,784 | 2,169,353 | 9 | 0.1% |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,455 | 174,988 | 4 | 0.9% |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 2,183 | 500,551 | 3 | 0.4% |
| 25 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,013 | 110,432 | 2 | 1.0% |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 1,427 | 666,146 | 2 | 0.2% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 638 | 94,888 | 7 | 0.3% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 69 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,190,663 | 63,940,075 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 148,621 | 582,686 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 103,281 | 153,520 | 13 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.2 | 47,717 | 50,777 | 18 |
| 5 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-22B-Instruct (2512) | 33,522 | 642,199 | 20 |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 28,306 | 4,738,700 | 21 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 14,226 | 762,217 | 26 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 9,345 | 90,286 | 33 |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 7B v1.0 | 7,721 | 151,196 | 39 |
| 10 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 6,906 | 31,451 | 43 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,546 | 127,735 | 45 |
| 12 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 5,516 | 87,759 | 46 |
| 13 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 5,067 | 114,860 | 50 |
| 14 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 5,058 | 808,233 | 51 |
| 15 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,749 | 52,238 | 55 |
| 16 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 4,332 | 64,010 | 59 |
| 17 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,325 | 161,915 | 60 |
| 18 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,912 | 384,632 | 62 |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,128 | 7,987 | 68 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,800 | 74,707 | 71 |
| 21 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,591 | 99,596 | 75 |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 1,487 | 105,860 | 89 |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,242 | 60,860 | 94 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2512) | 845 | 46,145 | 106 |
| 25 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 811 | 162,221 | 109 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 746 | 360,653 | 111 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 128 | 4,835 | 152 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Magistral 24B reasoning | 40 | 547,946 | 178 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 38.9% | 103,551 | 166,115 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 18.5% | 151,940 | 719,848 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 4.9% | 9,345 | 90,286 | 13 |
| 4 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 4.1% | 28,681 | 605,186 | 8 |
| 5 | [domyn](https://huggingface.co/domyn) | 3.8% | 4,597 | 20,522 | 19 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3.1% | 22,495 | 626,350 | 9 |
| 7 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 2.9% | 5,516 | 87,759 | 18 |
| 8 | [mii-llm](https://huggingface.co/mii-llm) | 2.3% | 11,389 | 388,796 | 12 |
| 9 | [utter-project](https://huggingface.co/utter-project) | 2.2% | 64,894 | 2,788,887 | 5 |
| 10 | [mistralai](https://huggingface.co/mistralai) | 2.2% | 6,720,913 | 311,489,727 | 1 |
| 11 | [speakleash](https://huggingface.co/speakleash) | 2.1% | 147,117 | 6,756,900 | 3 |
| 12 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.1% | 5,682 | 168,879 | 17 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 2.0% | 6,383 | 213,022 | 15 |
| 14 | [BSC-LT](https://huggingface.co/BSC-LT) | 1.8% | 29,324 | 1,501,013 | 7 |
| 15 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.6% | 8,888 | 466,311 | 14 |
| 16 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.4% | 13,335 | 877,316 | 10 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 64,870 | 6,196,538 | 6 |
| 18 | [TildeAI](https://huggingface.co/TildeAI) | 1.0% | 2,013 | 110,432 | 25 |
| 19 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,455 | 174,988 | 23 |
| 20 | [PleIAs](https://huggingface.co/PleIAs) | 0.9% | 12,360 | 1,345,537 | 11 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.6% | 3,239 | 408,667 | 21 |
| 22 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,156 | 707,339 | 20 |
| 23 | [LeoLM](https://huggingface.co/LeoLM) | 0.5% | 5,808 | 1,170,120 | 16 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.4% | 2,183 | 500,551 | 24 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.3% | 638 | 94,888 | 27 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.2% | 1,427 | 666,146 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,784 | 2,169,353 | 22 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 69 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
