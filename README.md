# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-03
- **Generated at:** 2026-12-03T06:45:29Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,128,446 | -7,244 | 61,888,448 | 3.4% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 867,776 | -11,867 | 67,419,670 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 655,650 | +2,175 | 4,959,359 | 13.0% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 513,201 | +18,607 | 7,060,481 | 7.2% | 4.68B | 1 |
| 5 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 461,310 | -11,143 | 46,787,216 | 1.0% | 7.24B | 2 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 325,583 | -3,131 | 33,034,172 | 1.0% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 254,134 | +12,207 | 2,713,933 | 9.0% | 8.92B | 6 |
| 8 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 229,842 | +3,600 | 6,061,351 | 3.7% | 3.85B | 7 |
| 9 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 212,422 | -1,482 | 450,784 | 38.6% | 12.77B | 4 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 170,538 | +1,504 | 5,144,569 | 3.3% | 24.01B | 2 |
| 11 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 132,175 | -756 | 4,315,385 | 3.0% | 11.34B | 11 |
| 12 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 111,490 | +909 | 5,712,947 | 1.9% | 24.01B | 1 |
| 13 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 95,517 | +1,859 | 124,580 | 42.5% | 78.10B | 4 |
| 14 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 92,178 | +8,717 | 8,666,843 | 1.1% | 8.02B | 1 |
| 15 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 91,016 | -1,526 | 16,729,787 | 0.5% | 12.25B | 3 |
| 16 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 90,979 | -219 | 7,782,529 | 1.2% | 23.57B | 2 |
| 17 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 45,388 | +3,545 | 57,762 | 28.8% | 31.59B | 6 |
| 18 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 38,208 | -950 | 11,316,052 | 0.3% | 140.63B | 2 |
| 19 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 28,548 | -806 | 750,603 | 3.4% | 7.77B | 5 |
| 20 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 28,459 | +316 | 766,716 | 3.3% | 119.40B | 3 |
| 21 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 28,135 | -408 | 4,712,000 | 0.6% | 8.05B | 2 |
| 22 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 23,591 | -199 | 30,829 | 18.0% | — | 2 |
| 23 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 22,453 | +154 | 385,890 | 4.6% | 24.01B | 2 |
| 24 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 20,933 | +346 | 279,607 | 5.5% | 4.76B | 8 |
| 25 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 18,347 | +699 | 18,347 | 15.5% | 11.17B | 8 |
| 26 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 16,899 | +323 | 258,583 | 4.7% | — | 1 |
| 27 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,449 | -376 | 811,469 | 1.7% | 11.25B | 10 |
| 28 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,628 | +325 | 1,131,610 | 1.2% | 127.70B | 2 |
| 29 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,114 | -118 | 4,953,977 | 0.3% | 122.61B | 1 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 12,932 | +1,044 | 757,074 | 1.5% | 8.90B | 5 |
| 31 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,657 | +8 | 531,703 | 1.7% | 7.24B | 8 |
| 32 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 10,256 | +202 | 95,074 | 5.3% | — | 5 |
| 33 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,897 | -141 | 952,941 | 0.9% | 1.66B | 1 |
| 34 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,853 | +2,496 | 168,323 | 3.7% | 9.15B | 1 |
| 35 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,006 | -13 | 5,397,104 | 0.2% | 22.25B | 1 |
| 36 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 8,436 | -1,209 | 503,552 | 1.4% | 9.15B | 1 |
| 37 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,426 | +10 | 148,088 | 3.4% | — | 2 |
| 38 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,806 | +77 | 1,002,496 | 0.6% | 24.26B | 1 |
| 39 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,770 | +449 | 33,578 | 5.1% | 22.64B | 1 |
| 40 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,663 | -78 | 27,210 | 5.2% | 3.83B | 5 |
| 41 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,631 | -176 | 609,360 | 0.9% | 22.64B | 1 |
| 42 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 6,512 | -17 | 59,830 | 4.1% | 8.03B | 7 |
| 43 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 6,464 | +72 | 68,813 | 3.8% | 1.60B | 9 |
| 44 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,628 | -283 | 19,894 | 4.7% | 1.51B | 6 |
| 45 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,610 | +2 | 162,588 | 2.1% | 351.6M | 1 |
| 46 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,549 | -34 | 555,225 | 0.8% | 70.60B | 2 |
| 47 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,544 | -10 | 141,620 | 2.3% | 2.89B | 1 |
| 48 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,323 | -40 | 26,228 | 4.2% | 572.6M | 5 |
| 49 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,322 | -33 | 122,692 | 2.4% | 8.42B | 7 |
| 50 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,941 | +1,355 | 4,941 | 4.7% | 11.17B | 8 |
| 51 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,941 | -127 | 155,978 | 1.9% | 2.25B | 7 |
| 52 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 4,870 | +245 | 810,560 | 0.5% | 23.57B | 2 |
| 53 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 4,752 | +120 | 81,222 | 2.6% | 9.09B | 1 |
| 54 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,686 | -85 | 41,445 | 3.3% | 56.7M | 1 |
| 55 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,588 | -30 | 143,799 | 1.9% | 7.40B | 3 |
| 56 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,547 | -177 | 47,770 | 3.1% | 13.29B | 3 |
| 57 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,361 | -24 | 157,878 | 1.7% | 7.24B | 4 |
| 58 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,104 | +3 | 13,332 | 3.6% | 40.43B | 2 |
| 59 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,984 | +136 | 24,511 | 3.2% | 27.43B | 3 |
| 60 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,955 | -18 | 127,250 | 1.7% | 8.54B | 2 |
| 61 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,928 | +94 | 5,301 | 3.7% | 3.93B | 2 |
| 62 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,889 | +78 | 133,737 | 1.7% | 7.48B | 10 |
| 63 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,854 | 0 | 43,722 | 2.7% | 2.61B | 3 |
| 64 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,797 | -34 | 380,997 | 0.8% | 7.24B | 8 |
| 65 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,722 | +69 | 56,634 | 2.4% | 7.77B | 3 |
| 66 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,473 | -164 | 14,442 | 3.0% | 9.15B | 1 |
| 67 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,454 | +324 | 38,946 | 2.5% | 72.01B | 4 |
| 68 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,318 | 0 | 5,049,626 | 0.1% | 122.61B | 1 |
| 69 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 3,148 | -20 | 98,476 | 1.6% | 2.89B | 1 |
| 70 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,130 | +11 | 172,347 | 1.1% | 11.17B | 16 |
| 71 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,841 | +16 | 72,115 | 1.7% | 14.08B | 1 |
| 72 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,737 | -4 | 90,939 | 1.4% | 2.22B | 1 |
| 73 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,695 | +15 | 22,556 | 2.2% | 12.19B | 2 |
| 74 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,680 | +13 | 104,578 | 1.3% | 30.68B | 1 |
| 75 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,573 | +1 | 421,555 | 0.5% | 353.4M | 1 |
| 76 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,472 | -15 | 97,106 | 1.3% | 8.03B | 10 |
| 77 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,430 | -2 | 402,917 | 0.5% | 3.21B | 1 |
| 78 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,425 | +5 | 418,076 | 0.5% | 1.20B | 1 |
| 79 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,359 | +122 | 24,809 | 1.9% | 4.30B | 2 |
| 80 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,259 | -564 | 87,434 | 1.2% | 9.15B | 1 |
| 81 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,064 | -13 | 455,520 | 0.4% | 40.43B | 1 |
| 82 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,051 | -5 | 82,405 | 1.1% | 7.45B | 1 |
| 83 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 2,029 | 0 | 53,439 | 1.3% | 9.24B | 4 |
| 84 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,020 | +4 | 109,943 | 1.0% | 7.45B | 1 |
| 85 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 2,016 | -7 | 360,030 | 0.4% | — | 3 |
| 86 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,900 | -10 | 161,551 | 0.7% | 1.10B | 1 |
| 87 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,875 | 0 | 36,494 | 1.4% | 22.64B | 1 |
| 88 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,868 | -7 | 304,932 | 0.5% | 6.74B | 2 |
| 89 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,836 | +1 | 188,255 | 0.6% | 6.74B | 1 |
| 90 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,814 | -3 | 148,956 | 0.7% | 13.02B | 1 |
| 91 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,803 | +24 | 11,171 | 1.6% | 9.82B | 1 |
| 92 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,757 | -22 | 181,181 | 0.6% | 12.25B | 6 |
| 93 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 1,738 | +6 | 158,650 | 0.7% | 23.57B | 2 |
| 94 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,699 | +37 | 2,593 | 1.7% | 9.15B | 2 |
| 95 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,527 | -5 | 55,950 | 1.0% | 7.24B | 5 |
| 96 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,450 | -7 | 54,644 | 0.9% | 7.24B | 1 |
| 97 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,427 | -10 | 231,772 | 0.4% | 35.13B | 4 |
| 98 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,286 | -12 | 803,244 | 0.1% | — | 3 |
| 99 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,219 | +11 | 59,691 | 0.8% | 1.35B | 3 |
| 100 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,179 | -29 | 176,043 | 0.4% | 11.51B | 9 |
| 101 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,126 | -8 | 97,547 | 0.6% | 1.35B | 8 |
| 102 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,048 | -7 | 57,432 | 0.7% | 7.55B | 1 |
| 103 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 984 | -82 | 15,664 | 0.9% | 4.33B | 3 |
| 104 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 977 | -31 | 45,390 | 0.7% | 12.25B | 3 |
| 105 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 903 | -14 | 671,997 | 0.1% | 7.45B | 2 |
| 106 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 877 | +3 | 45,797 | 0.6% | 12.19B | 2 |
| 107 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 861 | -10 | 41,486 | 0.6% | 70.55B | 3 |
| 108 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 792 | -19 | 2,220 | 0.8% | 608.3M | 1 |
| 109 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 745 | -22 | 10,122 | 0.7% | 4.30B | 3 |
| 110 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 716 | -3 | 24,558 | 0.6% | 11.17B | 5 |
| 111 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 696 | -218 | 219,723 | 0.2% | 12.19B | 3 |
| 112 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 650 | +1 | 9,830 | 0.6% | 28.84B | 3 |
| 113 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 632 | -49 | 32,269 | 0.5% | 33.12B | 1 |
| 114 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 614 | -5 | 32,293 | 0.5% | 11.17B | 5 |
| 115 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 605 | -15 | 35,066 | 0.4% | 14.03B | 1 |
| 116 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 600 | -9 | 112,752 | 0.3% | 7.29B | 2 |
| 117 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 593 | +12 | 593 | 0.6% | 9.09B | 1 |
| 118 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 570 | -1 | 17,433 | 0.5% | 1.54B | 4 |
| 119 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 522 | -7 | 4,093 | 0.5% | 30.68B | 1 |
| 120 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 505 | -46 | 82,261 | 0.3% | 7.04B | 4 |
| 121 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 479 | +1 | 3,318 | 0.5% | 31.59B | 6 |
| 122 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 464 | -19 | 8,806 | 0.4% | 9.57B | 1 |
| 123 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 414 | -7 | 21,148 | 0.3% | 3.20B | 2 |
| 124 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 408 | -11 | 4,733 | 0.4% | 8.03B | 3 |
| 125 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 403 | +14 | 5,950 | 0.4% | 11.51B | 5 |
| 126 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 396 | +2 | 22,500 | 0.3% | 2.61B | 2 |
| 127 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 388 | -26 | 38,258 | 0.3% | 27.23B | 3 |
| 128 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 387 | -20 | 28,283 | 0.3% | 9.24B | 2 |
| 129 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 369 | +5 | 33,236 | 0.3% | 40.43B | 2 |
| 130 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 352 | -36 | 233,852 | 0.1% | — | 2 |
| 131 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 335 | +6 | 42,243 | 0.2% | 11.17B | 1 |
| 132 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 328 | +17 | 22,430 | 0.3% | 9.24B | 2 |
| 133 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 301 | -2 | 3,183 | 0.3% | 40.43B | 2 |
| 134 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 294 | -7 | 70,826 | 0.2% | 8.03B | 3 |
| 135 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 274 | -4 | 16,906 | 0.2% | 7.29B | 2 |
| 136 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 249 | +3 | 12,443 | 0.2% | 27.23B | 2 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 248 | -2 | 107,489 | 0.1% | — | 3 |
| 138 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 235 | -4 | 322,483 | 0.1% | 7.24B | 2 |
| 139 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 227 | -14 | 1,477 | 0.2% | 1.62B | 1 |
| 140 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 214 | +3 | 44,869 | 0.1% | 7.70B | 5 |
| 141 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 212 | -6 | 39,636 | 0.2% | 7.48B | 2 |
| 142 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 195 | +6 | 12,906 | 0.2% | 70.55B | 2 |
| 143 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 177 | +15 | 2,888 | 0.2% | 3.02B | 1 |
| 144 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 164 | -1 | 29,941 | 0.1% | 1.01B | 1 |
| 145 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 161 | -197 | 1,873 | 0.2% | 852,480 | 2 |
| 146 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 160 | +1 | 216 | 0.2% | 4.55B | 1 |
| 147 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 159 | +2 | 1,915 | 0.2% | — | 1 |
| 148 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 156 | +2 | 28,576 | 0.1% | 46.70B | 6 |
| 149 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 154 | +8 | 211 | 0.2% | 3.89B | 1 |
| 150 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 141 | -1 | 78,710 | 0.1% | — | 1 |
| 151 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 136 | 0 | 19,833 | 0.1% | 68.98B | 2 |
| 152 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 133 | -1 | 4,549 | 0.1% | — | 1 |
| 153 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 132 | 0 | 306,790 | 0.0% | 1.47B | 4 |
| 154 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 121 | +2 | 523 | 0.1% | 437.8M | 1 |
| 155 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 121 | +1 | 5,296 | 0.1% | 437.8M | 1 |
| 156 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 116 | -1 | 1,214 | 0.1% | 380.0M | 1 |
| 157 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 112 | +3 | 38,831 | 0.1% | 70.55B | 3 |
| 158 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 108 | 0 | 111,754 | 0.1% | 7.54B | 3 |
| 159 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 105 | -6 | 2,935 | 0.1% | 4.02B | 2 |
| 160 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 103 | +2 | 4,730 | 0.1% | — | 1 |
| 161 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 102 | -3 | 1,679 | 0.1% | 1.64B | 1 |
| 162 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 94 | 0 | 2,653 | 0.1% | — | 1 |
| 163 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 94 | +1 | 998 | 0.1% | 7.24B | 1 |
| 164 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 89 | -1 | 14,854 | 0.1% | 1.35B | 1 |
| 165 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 89 | -3 | 1,436 | 0.1% | 9.66B | 1 |
| 166 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 88 | -2 | 3,089 | 0.1% | 2.06B | 1 |
| 167 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 88 | 0 | 7,540 | 0.1% | 31.58B | 6 |
| 168 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 86 | -10 | 5,151 | 0.1% | 70.55B | 3 |
| 169 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 84 | -1 | 5,579 | 0.1% | — | 1 |
| 170 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 79 | +1 | 307 | 0.1% | 437.8M | 1 |
| 171 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 76 | +2 | 241 | 0.1% | 437.8M | 1 |
| 172 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 68 | -1 | 519 | 0.1% | 9.66B | 1 |
| 173 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 65 | -3 | 2,123 | 0.1% | 8.90B | 1 |
| 174 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 63 | 0 | 1,163 | 0.1% | 3.02B | 1 |
| 175 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 61 | 0 | 127 | 0.1% | 4.33B | 1 |
| 176 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 61 | +2 | 340 | 0.1% | 437.8M | 1 |
| 177 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 55 | -1 | 917 | 0.1% | — | 1 |
| 178 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 54 | -2 | 656 | 0.1% | 6.25B | 2 |
| 179 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 49 | +2 | 1,365 | 0.0% | 560.9M | 1 |
| 180 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 45 | 0 | 547,906 | 0.0% | 23.85B | 1 |
| 181 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 39 | +2 | 406 | 0.0% | 12.25B | 1 |
| 182 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 36 | -7 | 3,736 | 0.0% | 8.19B | 1 |
| 183 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 35 | -2 | 1,484 | 0.0% | 8.03B | 1 |
| 184 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 33 | +4 | 141,994 | 0.0% | 20.92B | 5 |
| 185 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 28 | -1 | 618 | 0.0% | 1.35B | 1 |
| 186 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 25 | 0 | 170 | 0.0% | 7.24B | 1 |
| 187 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 8 | 0 | 893,762 | 0.0% | 186.1M | 4 |
| 188 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 7 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 189 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 5 | 0 | 6,176 | 0.0% | 12.25B | 3 |
| 190 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 191 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 3 | 0 | 2,175 | 0.0% | 47.00B | 2 |
| 192 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 2 | -2 | 1,511 | 0.0% | 31.58B | 2 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,178,149 | 305,212,526 | 27 | 2.0% |
| 2 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 219,232 | 6,617,436 | 14 | 3.3% |
| 3 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 216,143 | 584,850 | 7 | 31.6% |
| 4 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 96,022 | 206,841 | 2 | 31.3% |
| 5 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 72,689 | 2,731,576 | 18 | 2.6% |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 67,684 | 6,136,577 | 7 | 1.1% |
| 7 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 45,957 | 70,131 | 4 | 27.0% |
| 8 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 44,204 | 1,475,001 | 10 | 2.8% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,861 | 605,198 | 5 | 2.8% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 17,453 | 1,333,983 | 6 | 1.2% |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | BG | 14,479 | 578,204 | 13 | 2.1% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,123 | 378,133 | 13 | 2.3% |
| 13 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 11,085 | 457,855 | 6 | 2.0% |
| 14 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,953 | 163,608 | 5 | 2.3% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,748 | 207,197 | 3 | 1.9% |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,731 | 16,472 | 2 | 4.9% |
| 17 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,550 | 498,762 | 3 | 0.9% |
| 18 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 5,345 | 81,815 | 4 | 2.9% |
| 19 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 4,974 | 864,345 | 3 | 0.5% |
| 20 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 4,809 | 405,782 | 12 | 1.0% |
| 21 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,032 | 703,480 | 2 | 0.5% |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,884 | 664,962 | 2 | 0.5% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,202 | 108,671 | 2 | 1.5% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,750 | 2,166,716 | 9 | 0.1% |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,462 | 172,710 | 4 | 0.9% |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 2,022 | 1,164,418 | 4 | 0.2% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 828 | 94,306 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 156 | 727,383 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,128,446 | 61,888,448 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 212,422 | 450,784 | 9 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 132,175 | 4,315,385 | 11 |
| 4 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Kolibri-1 | 95,517 | 124,580 | 13 |
| 5 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 45,388 | 57,762 | 17 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 28,548 | 750,603 | 19 |
| 7 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 28,135 | 4,712,000 | 21 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 16,899 | 258,583 | 26 |
| 9 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 6,512 | 59,830 | 42 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 350M v1.0 | 5,610 | 162,588 | 45 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,322 | 122,692 | 49 |
| 12 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 4,752 | 81,222 | 53 |
| 13 | [PleIAs](https://huggingface.co/PleIAs) | Monad | 4,686 | 41,445 | 54 |
| 14 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,361 | 157,878 | 57 |
| 15 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | BgGPT Gemma 3 27B | 3,984 | 24,511 | 59 |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,928 | 5,301 | 61 |
| 17 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,797 | 380,997 | 64 |
| 18 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,841 | 72,115 | 71 |
| 19 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,680 | 104,578 | 74 |
| 20 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,472 | 97,106 | 76 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 2,051 | 82,405 | 82 |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 2,016 | 360,030 | 85 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,900 | 161,551 | 86 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,757 | 181,181 | 92 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,286 | 803,244 | 98 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,219 | 59,691 | 99 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 227 | 1,477 | 139 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 108 | 111,754 | 158 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [cjvt](https://huggingface.co/cjvt) | 31.6% | 216,143 | 584,850 | 3 |
| 2 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 31.3% | 96,022 | 206,841 | 4 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 27.0% | 45,957 | 70,131 | 7 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.9% | 5,731 | 16,472 | 16 |
| 5 | [speakleash](https://huggingface.co/speakleash) | 3.3% | 219,232 | 6,617,436 | 2 |
| 6 | [openeurollm](https://huggingface.co/openeurollm) | 2.9% | 5,345 | 81,815 | 18 |
| 7 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,861 | 605,198 | 9 |
| 8 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.8% | 44,204 | 1,475,001 | 8 |
| 9 | [utter-project](https://huggingface.co/utter-project) | 2.6% | 72,689 | 2,731,576 | 5 |
| 10 | [mii-llm](https://huggingface.co/mii-llm) | 2.3% | 11,123 | 378,133 | 12 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.3% | 5,953 | 163,608 | 14 |
| 12 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.1% | 14,479 | 578,204 | 11 |
| 13 | [mistralai](https://huggingface.co/mistralai) | 2.0% | 6,178,149 | 305,212,526 | 1 |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | 2.0% | 11,085 | 457,855 | 13 |
| 15 | [ilsp](https://huggingface.co/ilsp) | 1.9% | 5,748 | 207,197 | 15 |
| 16 | [TildeAI](https://huggingface.co/TildeAI) | 1.5% | 3,202 | 108,671 | 23 |
| 17 | [PleIAs](https://huggingface.co/PleIAs) | 1.2% | 17,453 | 1,333,983 | 10 |
| 18 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.1% | 67,684 | 6,136,577 | 6 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1.0% | 4,809 | 405,782 | 20 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.9% | 5,550 | 498,762 | 17 |
| 21 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,462 | 172,710 | 25 |
| 22 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 4,974 | 864,345 | 19 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,884 | 664,962 | 22 |
| 24 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,032 | 703,480 | 21 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 828 | 94,306 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.2% | 2,022 | 1,164,418 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,750 | 2,166,716 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 156 | 727,383 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
