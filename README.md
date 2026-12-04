# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-04
- **Generated at:** 2026-12-04T14:37:32Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,131,016 | +2,570 | 62,074,723 | 3.4% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 861,257 | -6,519 | 67,475,186 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 654,619 | -1,031 | 4,982,924 | 12.9% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 532,101 | +18,900 | 7,082,297 | 7.4% | 4.68B | 1 |
| 5 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 455,075 | -6,235 | 46,815,646 | 1.0% | 7.24B | 2 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 325,216 | -367 | 33,055,403 | 1.0% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 263,351 | +9,217 | 2,727,758 | 9.3% | 8.92B | 6 |
| 8 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 233,206 | +3,364 | 6,074,311 | 3.8% | 3.85B | 7 |
| 9 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 211,210 | -1,212 | 458,905 | 37.8% | 12.77B | 4 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 172,561 | +2,023 | 5,152,560 | 3.3% | 24.01B | 2 |
| 11 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 132,556 | +381 | 4,316,494 | 3.0% | 11.34B | 11 |
| 12 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 112,298 | +808 | 5,716,224 | 1.9% | 24.01B | 1 |
| 13 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 107,550 | +15,372 | 8,687,891 | 1.2% | 8.02B | 1 |
| 14 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 104,169 | +8,652 | 133,575 | 44.6% | 78.10B | 4 |
| 15 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 91,929 | +913 | 16,735,279 | 0.5% | 12.25B | 3 |
| 16 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 84,512 | -6,467 | 7,785,979 | 1.1% | 23.57B | 2 |
| 17 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 49,124 | +3,736 | 61,498 | 30.4% | 31.59B | 6 |
| 18 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 36,827 | -1,381 | 11,317,047 | 0.3% | 140.63B | 2 |
| 19 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 29,471 | +1,012 | 768,655 | 3.4% | 119.40B | 3 |
| 20 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 27,941 | -194 | 4,712,913 | 0.6% | 8.05B | 2 |
| 21 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 26,105 | -2,443 | 752,497 | 3.1% | 7.77B | 5 |
| 22 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 23,095 | -496 | 31,988 | 17.5% | — | 2 |
| 23 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 22,536 | +83 | 386,508 | 4.6% | 24.01B | 2 |
| 24 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 20,803 | -130 | 279,790 | 5.5% | 4.76B | 8 |
| 25 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 19,048 | +701 | 19,052 | 16.0% | 11.17B | 8 |
| 26 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 17,271 | +372 | 259,441 | 4.8% | — | 1 |
| 27 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,904 | +455 | 813,060 | 1.7% | 11.25B | 10 |
| 28 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,667 | +39 | 1,132,357 | 1.2% | 127.70B | 2 |
| 29 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,136 | +22 | 4,955,516 | 0.3% | 122.61B | 1 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 13,052 | +120 | 757,409 | 1.5% | 8.90B | 5 |
| 31 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,854 | +197 | 532,870 | 1.7% | 7.24B | 8 |
| 32 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 10,491 | +235 | 95,576 | 5.4% | — | 5 |
| 33 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,612 | -241 | 168,492 | 3.6% | 9.15B | 1 |
| 34 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,545 | -352 | 953,571 | 0.9% | 1.66B | 1 |
| 35 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,072 | +66 | 5,397,816 | 0.2% | 22.25B | 1 |
| 36 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,619 | +193 | 148,873 | 3.5% | — | 2 |
| 37 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 8,153 | -283 | 503,668 | 1.4% | 9.15B | 1 |
| 38 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,733 | +963 | 34,619 | 5.7% | 22.64B | 1 |
| 39 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,880 | +217 | 27,556 | 5.4% | 3.83B | 5 |
| 40 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,823 | +17 | 1,002,735 | 0.6% | 24.26B | 1 |
| 41 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 6,816 | +352 | 69,407 | 4.0% | 1.60B | 9 |
| 42 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,643 | +12 | 609,523 | 0.9% | 22.64B | 1 |
| 43 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 6,514 | +2 | 59,889 | 4.1% | 8.03B | 7 |
| 44 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 5,661 | +720 | 5,661 | 5.4% | 11.17B | 8 |
| 45 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,631 | +82 | 555,489 | 0.9% | 70.60B | 2 |
| 46 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,546 | +2 | 141,998 | 2.3% | 2.89B | 1 |
| 47 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,539 | -71 | 162,969 | 2.1% | 351.6M | 1 |
| 48 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,335 | +12 | 26,401 | 4.2% | 572.6M | 5 |
| 49 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,142 | -486 | 20,107 | 4.3% | 1.51B | 6 |
| 50 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,126 | -196 | 122,847 | 2.3% | 8.42B | 7 |
| 51 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,058 | +188 | 810,877 | 0.6% | 23.57B | 2 |
| 52 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,734 | -207 | 156,255 | 1.8% | 2.25B | 7 |
| 53 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 4,719 | -33 | 81,375 | 2.6% | 9.09B | 1 |
| 54 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,459 | -129 | 144,001 | 1.8% | 7.40B | 3 |
| 55 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,436 | -250 | 41,601 | 3.1% | 56.7M | 1 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,356 | -5 | 158,196 | 1.7% | 7.24B | 4 |
| 57 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,108 | +4 | 13,366 | 3.6% | 40.43B | 2 |
| 58 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 4,033 | +49 | 24,583 | 3.2% | 27.43B | 3 |
| 59 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,016 | +127 | 133,932 | 1.7% | 7.48B | 10 |
| 60 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 4,011 | +83 | 5,467 | 3.8% | 3.93B | 2 |
| 61 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 3,911 | -636 | 47,860 | 2.6% | 13.29B | 3 |
| 62 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,833 | -21 | 43,834 | 2.7% | 2.61B | 3 |
| 63 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,792 | -163 | 127,510 | 1.7% | 8.54B | 2 |
| 64 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,789 | -8 | 381,273 | 0.8% | 7.24B | 8 |
| 65 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,736 | +14 | 56,840 | 2.4% | 7.77B | 3 |
| 66 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,619 | +165 | 39,242 | 2.6% | 72.01B | 4 |
| 67 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,464 | -9 | 14,493 | 3.0% | 9.15B | 1 |
| 68 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,348 | +30 | 5,049,891 | 0.1% | 122.61B | 1 |
| 69 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,178 | +48 | 172,586 | 1.2% | 11.17B | 16 |
| 70 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,987 | -161 | 98,687 | 1.5% | 2.89B | 1 |
| 71 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,861 | +20 | 72,226 | 1.7% | 14.08B | 1 |
| 72 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,741 | +4 | 91,035 | 1.4% | 2.22B | 1 |
| 73 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,720 | +25 | 22,614 | 2.2% | 12.19B | 2 |
| 74 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,697 | +17 | 104,664 | 1.3% | 30.68B | 1 |
| 75 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,604 | +31 | 421,611 | 0.5% | 353.4M | 1 |
| 76 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,466 | +107 | 24,960 | 2.0% | 4.30B | 2 |
| 77 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,446 | +16 | 402,961 | 0.5% | 3.21B | 1 |
| 78 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,444 | -28 | 97,220 | 1.2% | 8.03B | 10 |
| 79 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,442 | +17 | 418,112 | 0.5% | 1.20B | 1 |
| 80 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,064 | 0 | 455,553 | 0.4% | 40.43B | 1 |
| 81 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,058 | +7 | 82,565 | 1.1% | 7.45B | 1 |
| 82 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 2,025 | -4 | 53,502 | 1.3% | 9.24B | 4 |
| 83 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,017 | -3 | 110,081 | 1.0% | 7.45B | 1 |
| 84 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,004 | -255 | 87,444 | 1.1% | 9.15B | 1 |
| 85 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,988 | -28 | 360,156 | 0.4% | — | 3 |
| 86 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,891 | -9 | 161,684 | 0.7% | 1.10B | 1 |
| 87 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,875 | 0 | 36,562 | 1.4% | 22.64B | 1 |
| 88 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,854 | -14 | 305,060 | 0.5% | 6.74B | 2 |
| 89 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,824 | +21 | 11,222 | 1.6% | 9.82B | 1 |
| 90 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,824 | -12 | 188,381 | 0.6% | 6.74B | 1 |
| 91 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 1,808 | +70 | 158,743 | 0.7% | 23.57B | 2 |
| 92 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,801 | -13 | 149,078 | 0.7% | 13.02B | 1 |
| 93 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,758 | +59 | 2,654 | 1.7% | 9.15B | 2 |
| 94 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,757 | 0 | 181,245 | 0.6% | 12.25B | 6 |
| 95 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,528 | +1 | 56,059 | 1.0% | 7.24B | 5 |
| 96 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,449 | -1 | 54,751 | 0.9% | 7.24B | 1 |
| 97 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,361 | -66 | 231,846 | 0.4% | 35.13B | 4 |
| 98 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,231 | -55 | 803,296 | 0.1% | — | 3 |
| 99 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,193 | -26 | 59,740 | 0.7% | 1.35B | 3 |
| 100 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,181 | +2 | 176,079 | 0.4% | 11.51B | 9 |
| 101 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,109 | -17 | 97,596 | 0.6% | 1.35B | 8 |
| 102 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,015 | +31 | 15,704 | 0.9% | 4.33B | 3 |
| 103 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 941 | -36 | 45,408 | 0.6% | 12.25B | 3 |
| 104 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 882 | -21 | 672,015 | 0.1% | 7.45B | 2 |
| 105 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 858 | -19 | 45,810 | 0.6% | 12.19B | 2 |
| 106 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 824 | -37 | 41,499 | 0.6% | 70.55B | 3 |
| 107 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 783 | -9 | 2,244 | 0.8% | 608.3M | 1 |
| 108 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 759 | -289 | 57,464 | 0.5% | 7.55B | 1 |
| 109 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 739 | +23 | 24,634 | 0.6% | 11.17B | 5 |
| 110 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 732 | -13 | 10,142 | 0.7% | 4.30B | 3 |
| 111 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 709 | +13 | 219,751 | 0.2% | 12.19B | 3 |
| 112 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 631 | -19 | 9,838 | 0.6% | 28.84B | 3 |
| 113 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 605 | +12 | 605 | 0.6% | 9.09B | 1 |
| 114 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 596 | -18 | 32,339 | 0.5% | 11.17B | 5 |
| 115 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 595 | -37 | 32,303 | 0.4% | 33.12B | 1 |
| 116 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 581 | -24 | 35,095 | 0.4% | 14.03B | 1 |
| 117 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 569 | -1 | 17,469 | 0.5% | 1.54B | 4 |
| 118 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 516 | -6 | 4,104 | 0.5% | 30.68B | 1 |
| 119 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 479 | 0 | 3,318 | 0.5% | 31.59B | 6 |
| 120 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 455 | -9 | 8,817 | 0.4% | 9.57B | 1 |
| 121 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 435 | -70 | 82,279 | 0.2% | 7.04B | 4 |
| 122 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 426 | +39 | 28,365 | 0.3% | 9.24B | 2 |
| 123 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 413 | +10 | 5,962 | 0.4% | 11.51B | 5 |
| 124 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 400 | -14 | 21,148 | 0.3% | 3.20B | 2 |
| 125 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 394 | -14 | 4,744 | 0.4% | 8.03B | 3 |
| 126 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 380 | -16 | 22,521 | 0.3% | 2.61B | 2 |
| 127 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 375 | +6 | 33,244 | 0.3% | 40.43B | 2 |
| 128 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 375 | -13 | 38,262 | 0.3% | 27.23B | 3 |
| 129 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 358 | +23 | 42,275 | 0.3% | 11.17B | 1 |
| 130 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 320 | -280 | 112,768 | 0.2% | 7.29B | 2 |
| 131 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 311 | -17 | 22,445 | 0.3% | 9.24B | 2 |
| 132 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 307 | +6 | 3,192 | 0.3% | 40.43B | 2 |
| 133 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 299 | +5 | 70,834 | 0.2% | 8.03B | 3 |
| 134 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 289 | -63 | 233,869 | 0.1% | — | 2 |
| 135 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 270 | -4 | 16,915 | 0.2% | 7.29B | 2 |
| 136 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 269 | +20 | 12,483 | 0.2% | 27.23B | 2 |
| 137 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 238 | +3 | 322,503 | 0.1% | 7.24B | 2 |
| 138 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 230 | -18 | 107,492 | 0.1% | — | 3 |
| 139 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 212 | -2 | 44,876 | 0.1% | 7.70B | 5 |
| 140 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 209 | +14 | 12,922 | 0.2% | 70.55B | 2 |
| 141 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 209 | -3 | 39,650 | 0.1% | 7.48B | 2 |
| 142 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 195 | +18 | 2,912 | 0.2% | 3.02B | 1 |
| 143 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 170 | +11 | 1,927 | 0.2% | — | 1 |
| 144 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 161 | +28 | 4,582 | 0.2% | — | 1 |
| 145 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 159 | +3 | 28,581 | 0.1% | 46.70B | 6 |
| 146 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 152 | -2 | 212 | 0.2% | 3.89B | 1 |
| 147 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 150 | -11 | 1,874 | 0.1% | 852,480 | 2 |
| 148 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 147 | -17 | 29,941 | 0.1% | 1.01B | 1 |
| 149 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 130 | -97 | 1,478 | 0.1% | 1.62B | 1 |
| 150 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 128 | -13 | 78,713 | 0.1% | — | 1 |
| 151 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 128 | -4 | 306,790 | 0.0% | 1.47B | 4 |
| 152 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 124 | -12 | 19,833 | 0.1% | 68.98B | 2 |
| 153 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 121 | +13 | 111,767 | 0.1% | 7.54B | 3 |
| 154 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 121 | 0 | 524 | 0.1% | 437.8M | 1 |
| 155 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 121 | 0 | 5,297 | 0.1% | 437.8M | 1 |
| 156 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 118 | +13 | 2,951 | 0.1% | 4.02B | 2 |
| 157 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 114 | +2 | 38,835 | 0.1% | 70.55B | 3 |
| 158 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 110 | -6 | 1,217 | 0.1% | 380.0M | 1 |
| 159 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 102 | -1 | 4,735 | 0.1% | — | 1 |
| 160 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 97 | +3 | 1,002 | 0.1% | 7.24B | 1 |
| 161 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 95 | -7 | 1,680 | 0.1% | 1.64B | 1 |
| 162 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 93 | -1 | 2,655 | 0.1% | — | 1 |
| 163 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 91 | +2 | 1,440 | 0.1% | 9.66B | 1 |
| 164 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 89 | +1 | 3,093 | 0.1% | 2.06B | 1 |
| 165 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 89 | +3 | 5,154 | 0.1% | 70.55B | 3 |
| 166 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 88 | 0 | 7,540 | 0.1% | 31.58B | 6 |
| 167 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 84 | -5 | 14,855 | 0.1% | 1.35B | 1 |
| 168 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 82 | -78 | 225 | 0.1% | 4.55B | 1 |
| 169 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 81 | -3 | 5,583 | 0.1% | — | 1 |
| 170 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 79 | 0 | 307 | 0.1% | 437.8M | 1 |
| 171 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 75 | -1 | 241 | 0.1% | 437.8M | 1 |
| 172 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 73 | +5 | 524 | 0.1% | 9.66B | 1 |
| 173 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 66 | +3 | 1,166 | 0.1% | 3.02B | 1 |
| 174 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 64 | -1 | 2,124 | 0.1% | 8.90B | 1 |
| 175 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 61 | 0 | 127 | 0.1% | 4.33B | 1 |
| 176 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 61 | 0 | 341 | 0.1% | 437.8M | 1 |
| 177 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 56 | +2 | 658 | 0.1% | 6.25B | 2 |
| 178 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 56 | +1 | 923 | 0.1% | — | 1 |
| 179 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 49 | +16 | 142,012 | 0.0% | 20.92B | 5 |
| 180 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 49 | 0 | 1,365 | 0.0% | 560.9M | 1 |
| 181 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 48 | +3 | 547,909 | 0.0% | 23.85B | 1 |
| 182 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 41 | +2 | 408 | 0.0% | 12.25B | 1 |
| 183 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 37 | +1 | 3,737 | 0.0% | 8.19B | 1 |
| 184 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 36 | +1 | 1,485 | 0.0% | 8.03B | 1 |
| 185 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 26 | -2 | 618 | 0.0% | 1.35B | 1 |
| 186 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 26 | +1 | 171 | 0.0% | 7.24B | 1 |
| 187 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 8 | 0 | 893,762 | 0.0% | 186.1M | 4 |
| 188 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 7 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 189 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 5 | 0 | 6,176 | 0.0% | 12.25B | 3 |
| 190 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 3 | 0 | 2,175 | 0.0% | 47.00B | 2 |
| 191 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2 | -2 | 59,798 | 0.0% | 39.93B | 2 |
| 192 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 2 | 0 | 1,511 | 0.0% | 31.58B | 2 |
| 193 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 194 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 195 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 68,906 | 0.0% | 7.11B | 1 |
| 196 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |
| 197 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 198 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,210,803 | 305,627,345 | 27 | 2.0% |
| 2 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 222,123 | 6,624,141 | 14 | 3.3% |
| 3 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 214,899 | 593,087 | 7 | 31.0% |
| 4 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 104,604 | 215,854 | 2 | 33.1% |
| 5 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 72,953 | 2,734,908 | 18 | 2.6% |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 67,600 | 6,139,117 | 7 | 1.1% |
| 7 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 49,693 | 73,867 | 4 | 28.6% |
| 8 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 41,586 | 1,477,466 | 10 | 2.6% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,483 | 606,419 | 5 | 2.8% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 16,622 | 1,334,389 | 6 | 1.2% |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | BG | 14,408 | 578,757 | 13 | 2.1% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 10,970 | 378,898 | 13 | 2.3% |
| 13 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 10,634 | 458,096 | 6 | 1.9% |
| 14 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,897 | 163,825 | 5 | 2.2% |
| 15 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,835 | 16,689 | 2 | 5.0% |
| 16 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,547 | 207,373 | 3 | 1.8% |
| 17 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,516 | 499,143 | 3 | 0.9% |
| 18 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 5,324 | 81,980 | 4 | 2.9% |
| 19 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 4,957 | 864,661 | 3 | 0.5% |
| 20 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 4,776 | 405,934 | 12 | 0.9% |
| 21 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,027 | 703,776 | 2 | 0.5% |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,842 | 665,216 | 2 | 0.5% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,213 | 108,768 | 2 | 1.5% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,735 | 2,166,852 | 9 | 0.1% |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,412 | 172,809 | 4 | 0.9% |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 1,874 | 1,164,490 | 4 | 0.1% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 702 | 94,329 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 172 | 727,399 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,131,016 | 62,074,723 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 211,210 | 458,905 | 9 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 132,556 | 4,316,494 | 11 |
| 4 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Kolibri-1 | 104,169 | 133,575 | 14 |
| 5 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 49,124 | 61,498 | 17 |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 27,941 | 4,712,913 | 20 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 26,105 | 752,497 | 21 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 17,271 | 259,441 | 26 |
| 9 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 6,514 | 59,889 | 43 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,546 | 141,998 | 46 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,126 | 122,847 | 50 |
| 12 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 4,719 | 81,375 | 53 |
| 13 | [PleIAs](https://huggingface.co/PleIAs) | Monad | 4,436 | 41,601 | 55 |
| 14 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,356 | 158,196 | 56 |
| 15 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | BgGPT Gemma 3 27B | 4,033 | 24,583 | 58 |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 4,011 | 5,467 | 60 |
| 17 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,789 | 381,273 | 64 |
| 18 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,861 | 72,226 | 71 |
| 19 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,697 | 104,664 | 74 |
| 20 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,444 | 97,220 | 78 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 2,058 | 82,565 | 81 |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,988 | 360,156 | 85 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,891 | 161,684 | 86 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,757 | 181,245 | 94 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,231 | 803,296 | 98 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,193 | 59,740 | 99 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 130 | 1,478 | 149 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 121 | 111,767 | 153 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 33.1% | 104,604 | 215,854 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 31.0% | 214,899 | 593,087 | 3 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 28.6% | 49,693 | 73,867 | 7 |
| 4 | [domyn](https://huggingface.co/domyn) | 5.0% | 5,835 | 16,689 | 15 |
| 5 | [speakleash](https://huggingface.co/speakleash) | 3.3% | 222,123 | 6,624,141 | 2 |
| 6 | [openeurollm](https://huggingface.co/openeurollm) | 2.9% | 5,324 | 81,980 | 18 |
| 7 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,483 | 606,419 | 9 |
| 8 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.6% | 41,586 | 1,477,466 | 8 |
| 9 | [utter-project](https://huggingface.co/utter-project) | 2.6% | 72,953 | 2,734,908 | 5 |
| 10 | [mii-llm](https://huggingface.co/mii-llm) | 2.3% | 10,970 | 378,898 | 12 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,897 | 163,825 | 14 |
| 12 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.1% | 14,408 | 578,757 | 11 |
| 13 | [mistralai](https://huggingface.co/mistralai) | 2.0% | 6,210,803 | 305,627,345 | 1 |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.9% | 10,634 | 458,096 | 13 |
| 15 | [ilsp](https://huggingface.co/ilsp) | 1.8% | 5,547 | 207,373 | 16 |
| 16 | [TildeAI](https://huggingface.co/TildeAI) | 1.5% | 3,213 | 108,768 | 23 |
| 17 | [PleIAs](https://huggingface.co/PleIAs) | 1.2% | 16,622 | 1,334,389 | 10 |
| 18 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.1% | 67,600 | 6,139,117 | 6 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.9% | 4,776 | 405,934 | 20 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.9% | 5,516 | 499,143 | 17 |
| 21 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,412 | 172,809 | 25 |
| 22 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 4,957 | 864,661 | 19 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,842 | 665,216 | 22 |
| 24 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,027 | 703,776 | 21 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 702 | 94,329 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.1% | 1,874 | 1,164,490 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,735 | 2,166,852 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 172 | 727,399 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
