# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-02
- **Generated at:** 2026-12-02T01:46:57Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,135,690 | -26,289 | 61,809,094 | 3.4% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 879,643 | -5,883 | 67,396,641 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 653,475 | -2,405 | 4,934,310 | 13.0% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 494,594 | +28,600 | 7,039,437 | 6.9% | 4.68B | 1 |
| 5 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 472,453 | -8,033 | 46,780,361 | 1.0% | 7.24B | 2 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 328,714 | -559 | 33,024,400 | 1.0% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 241,927 | +1,329 | 2,695,753 | 8.7% | 8.92B | 6 |
| 8 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 226,242 | +3,582 | 6,051,684 | 3.7% | 3.85B | 7 |
| 9 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 213,904 | -1,191 | 443,011 | 39.4% | 12.77B | 4 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 169,034 | +7,242 | 5,137,963 | 3.2% | 24.01B | 2 |
| 11 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 132,931 | -5,070 | 4,315,025 | 3.0% | 11.34B | 11 |
| 12 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 110,581 | +723 | 5,708,680 | 1.9% | 24.01B | 1 |
| 13 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 93,658 | +6,899 | 122,364 | 42.1% | 78.10B | 4 |
| 14 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 92,542 | -353 | 16,727,941 | 0.5% | 12.25B | 3 |
| 15 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 91,198 | +291 | 7,778,106 | 1.2% | 23.57B | 2 |
| 16 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 83,461 | +8,719 | 8,657,119 | 1.0% | 8.02B | 1 |
| 17 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 41,843 | +3,452 | 54,217 | 27.1% | 31.59B | 6 |
| 18 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 39,158 | -181 | 11,315,556 | 0.3% | 140.63B | 2 |
| 19 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 29,354 | +1,060 | 749,505 | 3.5% | 7.77B | 5 |
| 20 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 28,543 | -10,838 | 4,711,190 | 0.6% | 8.05B | 2 |
| 21 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 28,143 | +663 | 765,350 | 3.3% | 119.40B | 3 |
| 22 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 23,790 | -32 | 29,872 | 18.3% | — | 2 |
| 23 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 22,299 | +428 | 385,164 | 4.6% | 24.01B | 2 |
| 24 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 20,587 | +102 | 278,620 | 5.4% | 4.76B | 8 |
| 25 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 17,648 | +218 | 17,648 | 15.0% | 11.17B | 8 |
| 26 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 16,576 | +760 | 257,973 | 4.6% | — | 1 |
| 27 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,825 | -1,300 | 810,970 | 1.7% | 11.25B | 10 |
| 28 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,303 | +326 | 1,130,811 | 1.2% | 127.70B | 2 |
| 29 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,232 | -14 | 4,953,343 | 0.3% | 122.61B | 1 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 11,888 | +126 | 755,872 | 1.4% | 8.90B | 5 |
| 31 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,649 | -40 | 531,284 | 1.7% | 7.24B | 8 |
| 32 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 10,054 | +386 | 94,618 | 5.2% | — | 5 |
| 33 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 10,038 | -839 | 952,675 | 1.0% | 1.66B | 1 |
| 34 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,645 | -343 | 503,437 | 1.6% | 9.15B | 1 |
| 35 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,019 | +32 | 5,396,798 | 0.2% | 22.25B | 1 |
| 36 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,416 | +245 | 147,785 | 3.4% | — | 2 |
| 37 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,357 | +148 | 165,582 | 2.8% | 9.15B | 1 |
| 38 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,807 | +302 | 609,200 | 1.0% | 22.64B | 1 |
| 39 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,741 | +37 | 27,046 | 5.3% | 3.83B | 5 |
| 40 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,729 | +62 | 1,002,139 | 0.6% | 24.26B | 1 |
| 41 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 6,529 | -121 | 59,754 | 4.1% | 8.03B | 7 |
| 42 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 6,392 | +52 | 68,642 | 3.8% | 1.60B | 9 |
| 43 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,321 | +12 | 32,987 | 4.8% | 22.64B | 1 |
| 44 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,911 | +146 | 19,758 | 4.9% | 1.51B | 6 |
| 45 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,608 | -14 | 162,401 | 2.1% | 351.6M | 1 |
| 46 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,583 | +70 | 554,992 | 0.9% | 70.60B | 2 |
| 47 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,554 | -2 | 141,440 | 2.3% | 2.89B | 1 |
| 48 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,363 | +76 | 26,155 | 4.3% | 572.6M | 5 |
| 49 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,355 | +226 | 122,552 | 2.4% | 8.42B | 7 |
| 50 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 5,068 | +51 | 155,907 | 2.0% | 2.25B | 7 |
| 51 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,771 | +192 | 41,341 | 3.4% | 56.7M | 1 |
| 52 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,724 | +116 | 47,692 | 3.2% | 13.29B | 3 |
| 53 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 4,632 | +97 | 81,102 | 2.6% | 9.09B | 1 |
| 54 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 4,625 | -2,187 | 810,192 | 0.5% | 23.57B | 2 |
| 55 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,618 | +60 | 143,667 | 1.9% | 7.40B | 3 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,385 | -5 | 157,739 | 1.7% | 7.24B | 4 |
| 57 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,101 | 0 | 13,290 | 3.6% | 40.43B | 2 |
| 58 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,973 | -39 | 127,127 | 1.7% | 8.54B | 2 |
| 59 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,854 | +32 | 43,606 | 2.7% | 2.61B | 3 |
| 60 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,848 | +706 | 24,327 | 3.1% | 27.43B | 3 |
| 61 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,834 | +137 | 5,054 | 3.6% | 3.93B | 2 |
| 62 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,831 | +17 | 380,871 | 0.8% | 7.24B | 8 |
| 63 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,811 | -159 | 133,584 | 1.6% | 7.48B | 10 |
| 64 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,653 | +36 | 56,480 | 2.3% | 7.77B | 3 |
| 65 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,637 | -66 | 14,418 | 3.2% | 9.15B | 1 |
| 66 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,586 | +508 | 3,586 | 3.5% | 11.17B | 8 |
| 67 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,318 | +13 | 5,049,511 | 0.1% | 122.61B | 1 |
| 68 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 3,168 | -6 | 98,384 | 1.6% | 2.89B | 1 |
| 69 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,130 | +132 | 38,560 | 2.3% | 72.01B | 4 |
| 70 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,119 | +36 | 172,238 | 1.1% | 11.17B | 16 |
| 71 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,825 | -2 | 72,007 | 1.6% | 14.08B | 1 |
| 72 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,823 | -3 | 87,431 | 1.5% | 9.15B | 1 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,741 | -6 | 90,848 | 1.4% | 2.22B | 1 |
| 74 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,680 | -177 | 22,510 | 2.2% | 12.19B | 2 |
| 75 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,667 | +12 | 104,460 | 1.3% | 30.68B | 1 |
| 76 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,572 | +1 | 421,532 | 0.5% | 353.4M | 1 |
| 77 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,487 | -24 | 97,056 | 1.3% | 8.03B | 10 |
| 78 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,432 | +9 | 402,900 | 0.5% | 3.21B | 1 |
| 79 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,420 | -4 | 418,054 | 0.5% | 1.20B | 1 |
| 80 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,237 | -75 | 24,657 | 1.8% | 4.30B | 2 |
| 81 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,077 | -3 | 455,494 | 0.4% | 40.43B | 1 |
| 82 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,056 | -9 | 82,334 | 1.1% | 7.45B | 1 |
| 83 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 2,029 | -16 | 53,376 | 1.3% | 9.24B | 4 |
| 84 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 2,023 | -7 | 359,971 | 0.4% | — | 3 |
| 85 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,016 | +13 | 109,874 | 1.0% | 7.45B | 1 |
| 86 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,910 | -9 | 161,483 | 0.7% | 1.10B | 1 |
| 87 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,875 | -7 | 36,432 | 1.4% | 22.64B | 1 |
| 88 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,875 | -4 | 304,873 | 0.5% | 6.74B | 2 |
| 89 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,835 | -11 | 188,192 | 0.6% | 6.74B | 1 |
| 90 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,817 | -2 | 148,896 | 0.7% | 13.02B | 1 |
| 91 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,779 | -30 | 11,108 | 1.6% | 9.82B | 1 |
| 92 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,779 | -23 | 181,119 | 0.6% | 12.25B | 6 |
| 93 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 1,732 | +35 | 158,619 | 0.7% | 23.57B | 2 |
| 94 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,662 | +75 | 2,553 | 1.6% | 9.15B | 2 |
| 95 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,532 | +1 | 55,903 | 1.0% | 7.24B | 5 |
| 96 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,457 | -5 | 54,599 | 0.9% | 7.24B | 1 |
| 97 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,437 | -54 | 231,730 | 0.4% | 35.13B | 4 |
| 98 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,298 | -32 | 803,218 | 0.1% | — | 3 |
| 99 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,208 | +6 | 176,004 | 0.4% | 11.51B | 9 |
| 100 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,208 | -17 | 59,654 | 0.8% | 1.35B | 3 |
| 101 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,134 | +12 | 97,506 | 0.6% | 1.35B | 8 |
| 102 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,066 | -4 | 15,640 | 0.9% | 4.33B | 3 |
| 103 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,055 | +2 | 57,415 | 0.7% | 7.55B | 1 |
| 104 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,008 | -11 | 45,344 | 0.7% | 12.25B | 3 |
| 105 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 917 | +14 | 671,977 | 0.1% | 7.45B | 2 |
| 106 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 914 | -23 | 219,710 | 0.3% | 12.19B | 3 |
| 107 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 874 | +27 | 45,776 | 0.6% | 12.19B | 2 |
| 108 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 871 | -41 | 41,471 | 0.6% | 70.55B | 3 |
| 109 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 811 | -9 | 2,191 | 0.8% | 608.3M | 1 |
| 110 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 767 | -70 | 10,109 | 0.7% | 4.30B | 3 |
| 111 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 719 | -13 | 24,542 | 0.6% | 11.17B | 5 |
| 112 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 681 | +5 | 32,226 | 0.5% | 33.12B | 1 |
| 113 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 649 | -3 | 9,809 | 0.6% | 28.84B | 3 |
| 114 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 620 | +7 | 35,038 | 0.5% | 14.03B | 1 |
| 115 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 619 | +3 | 32,279 | 0.5% | 11.17B | 5 |
| 116 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 609 | +12 | 112,749 | 0.3% | 7.29B | 2 |
| 117 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 581 | +20 | 581 | 0.6% | 9.09B | 1 |
| 118 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 571 | -14 | 17,417 | 0.5% | 1.54B | 4 |
| 119 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 551 | -8 | 82,253 | 0.3% | 7.04B | 4 |
| 120 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 529 | +5 | 4,069 | 0.5% | 30.68B | 1 |
| 121 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 483 | -39 | 8,794 | 0.4% | 9.57B | 1 |
| 122 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 478 | +2 | 3,317 | 0.5% | 31.59B | 6 |
| 123 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 421 | -16 | 21,144 | 0.3% | 3.20B | 2 |
| 124 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 419 | +6 | 4,730 | 0.4% | 8.03B | 3 |
| 125 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 414 | -21 | 38,257 | 0.3% | 27.23B | 3 |
| 126 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 407 | -15 | 28,265 | 0.3% | 9.24B | 2 |
| 127 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 394 | +7 | 22,496 | 0.3% | 2.61B | 2 |
| 128 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 389 | -4 | 5,931 | 0.4% | 11.51B | 5 |
| 129 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 388 | +10 | 233,848 | 0.1% | — | 2 |
| 130 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 364 | +29 | 33,229 | 0.3% | 40.43B | 2 |
| 131 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 358 | +1 | 1,867 | 0.4% | 852,480 | 2 |
| 132 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 329 | +12 | 42,231 | 0.2% | 11.17B | 1 |
| 133 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 311 | -15 | 22,389 | 0.3% | 9.24B | 2 |
| 134 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 303 | 0 | 3,178 | 0.3% | 40.43B | 2 |
| 135 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 301 | -8 | 70,811 | 0.2% | 8.03B | 3 |
| 136 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 278 | +37 | 16,901 | 0.2% | 7.29B | 2 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 250 | -5 | 107,488 | 0.1% | — | 3 |
| 138 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 246 | -23 | 12,423 | 0.2% | 27.23B | 2 |
| 139 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 241 | -3 | 1,475 | 0.2% | 1.62B | 1 |
| 140 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 239 | +7 | 322,477 | 0.1% | 7.24B | 2 |
| 141 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 218 | +9 | 39,628 | 0.2% | 7.48B | 2 |
| 142 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 211 | +15 | 44,862 | 0.1% | 7.70B | 5 |
| 143 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 189 | +25 | 12,898 | 0.2% | 70.55B | 2 |
| 144 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 165 | +3 | 29,941 | 0.1% | 1.01B | 1 |
| 145 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 162 | +21 | 2,863 | 0.2% | 3.02B | 1 |
| 146 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 159 | 0 | 215 | 0.2% | 4.55B | 1 |
| 147 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 157 | +12 | 1,913 | 0.2% | — | 1 |
| 148 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 154 | -10 | 28,572 | 0.1% | 46.70B | 6 |
| 149 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 146 | +2 | 200 | 0.1% | 3.89B | 1 |
| 150 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 142 | -4 | 78,708 | 0.1% | — | 1 |
| 151 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 136 | -5 | 19,831 | 0.1% | 68.98B | 2 |
| 152 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 134 | +9 | 4,547 | 0.1% | — | 1 |
| 153 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 132 | 0 | 306,790 | 0.0% | 1.47B | 4 |
| 154 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 120 | -15 | 5,291 | 0.1% | 437.8M | 1 |
| 155 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 119 | +13 | 521 | 0.1% | 437.8M | 1 |
| 156 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 117 | +3 | 1,214 | 0.1% | 380.0M | 1 |
| 157 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 111 | 0 | 2,932 | 0.1% | 4.02B | 2 |
| 158 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 109 | +1 | 38,827 | 0.1% | 70.55B | 3 |
| 159 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 108 | 0 | 111,754 | 0.1% | 7.54B | 3 |
| 160 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 105 | +7 | 1,674 | 0.1% | 1.64B | 1 |
| 161 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 101 | +1 | 4,727 | 0.1% | — | 1 |
| 162 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 96 | -1 | 5,151 | 0.1% | 70.55B | 3 |
| 163 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 94 | -6 | 2,651 | 0.1% | — | 1 |
| 164 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 93 | +24 | 996 | 0.1% | 7.24B | 1 |
| 165 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 92 | -1 | 1,436 | 0.1% | 9.66B | 1 |
| 166 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 90 | +2 | 14,852 | 0.1% | 1.35B | 1 |
| 167 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 90 | -2 | 3,088 | 0.1% | 2.06B | 1 |
| 168 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 88 | 0 | 7,540 | 0.1% | 31.59B | 6 |
| 169 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 85 | -1 | 5,578 | 0.1% | — | 1 |
| 170 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 78 | -4 | 305 | 0.1% | 437.8M | 1 |
| 171 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 74 | -4 | 239 | 0.1% | 437.8M | 1 |
| 172 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 69 | +1 | 518 | 0.1% | 9.66B | 1 |
| 173 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 68 | 0 | 2,123 | 0.1% | 8.90B | 1 |
| 174 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 63 | 0 | 1,162 | 0.1% | 3.02B | 1 |
| 175 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 61 | 0 | 127 | 0.1% | 4.33B | 1 |
| 176 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 59 | -3 | 338 | 0.1% | 437.8M | 1 |
| 177 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 56 | 0 | 656 | 0.1% | 6.25B | 2 |
| 178 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 56 | 0 | 917 | 0.1% | — | 1 |
| 179 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 47 | +4 | 1,362 | 0.0% | 560.9M | 1 |
| 180 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 45 | 0 | 547,906 | 0.0% | 23.85B | 1 |
| 181 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 43 | -1 | 3,736 | 0.0% | 8.19B | 1 |
| 182 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 37 | 0 | 1,484 | 0.0% | 8.03B | 1 |
| 183 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 37 | +1 | 404 | 0.0% | 12.25B | 1 |
| 184 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 29 | 0 | 618 | 0.0% | 1.35B | 1 |
| 185 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 29 | 0 | 141,990 | 0.0% | 20.92B | 5 |
| 186 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 25 | +1 | 170 | 0.0% | 7.24B | 1 |
| 187 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 8 | 0 | 893,762 | 0.0% | 186.1M | 4 |
| 188 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 7 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 189 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 5 | 0 | 6,176 | 0.0% | 12.25B | 3 |
| 190 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 191 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 4 | 0 | 1,511 | 0.0% | 31.58B | 2 |
| 192 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 3 | 0 | 2,175 | 0.0% | 47.00B | 2 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,165,506 | 304,985,794 | 27 | 2.0% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 217,854 | 576,985 | 7 | 32.2% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 217,812 | 6,612,584 | 14 | 3.2% |
| 4 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 94,209 | 204,617 | 2 | 30.9% |
| 5 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 71,648 | 2,726,806 | 18 | 2.5% |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 67,159 | 6,133,573 | 7 | 1.1% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 45,087 | 1,473,598 | 10 | 2.9% |
| 8 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 42,413 | 66,585 | 4 | 25.5% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,918 | 604,576 | 5 | 2.8% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 17,730 | 1,333,710 | 6 | 1.2% |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | BG | 14,513 | 577,652 | 13 | 2.1% |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 11,193 | 457,634 | 6 | 2.0% |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,175 | 377,791 | 13 | 2.3% |
| 14 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,932 | 163,397 | 5 | 2.3% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,784 | 207,042 | 3 | 1.9% |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,613 | 16,162 | 2 | 4.8% |
| 17 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,562 | 498,571 | 3 | 0.9% |
| 18 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 5,213 | 81,683 | 4 | 2.9% |
| 19 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 4,989 | 864,185 | 3 | 0.5% |
| 20 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 4,901 | 405,625 | 12 | 1.0% |
| 21 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,070 | 703,348 | 2 | 0.5% |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,898 | 664,844 | 2 | 0.5% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,196 | 108,529 | 2 | 1.5% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,760 | 2,166,660 | 9 | 0.1% |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,461 | 172,630 | 4 | 0.9% |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 2,072 | 1,164,385 | 4 | 0.2% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 847 | 94,293 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 156 | 727,383 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,135,690 | 61,809,094 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 213,904 | 443,011 | 9 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 132,931 | 4,315,025 | 11 |
| 4 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Kolibri-1 | 93,658 | 122,364 | 13 |
| 5 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 41,843 | 54,217 | 17 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 29,354 | 749,505 | 19 |
| 7 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 28,543 | 4,711,190 | 20 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 16,576 | 257,973 | 26 |
| 9 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 6,529 | 59,754 | 41 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 350M v1.0 | 5,608 | 162,401 | 45 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,355 | 122,552 | 49 |
| 12 | [PleIAs](https://huggingface.co/PleIAs) | Monad | 4,771 | 41,341 | 51 |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 4,632 | 81,102 | 53 |
| 14 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,385 | 157,739 | 56 |
| 15 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | BgGPT Gemma 3 27B | 3,848 | 24,327 | 60 |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,834 | 5,054 | 61 |
| 17 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,831 | 380,871 | 62 |
| 18 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,825 | 72,007 | 71 |
| 19 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,667 | 104,460 | 75 |
| 20 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,487 | 97,056 | 77 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 2,056 | 82,334 | 82 |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 2,023 | 359,971 | 84 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,910 | 161,483 | 86 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,779 | 181,119 | 92 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,298 | 803,218 | 98 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,208 | 59,654 | 100 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 241 | 1,475 | 139 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 108 | 111,754 | 159 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [cjvt](https://huggingface.co/cjvt) | 32.2% | 217,854 | 576,985 | 2 |
| 2 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 30.9% | 94,209 | 204,617 | 4 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 25.5% | 42,413 | 66,585 | 8 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.8% | 5,613 | 16,162 | 16 |
| 5 | [speakleash](https://huggingface.co/speakleash) | 3.2% | 217,812 | 6,612,584 | 3 |
| 6 | [openeurollm](https://huggingface.co/openeurollm) | 2.9% | 5,213 | 81,683 | 18 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.9% | 45,087 | 1,473,598 | 7 |
| 8 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,918 | 604,576 | 9 |
| 9 | [utter-project](https://huggingface.co/utter-project) | 2.5% | 71,648 | 2,726,806 | 5 |
| 10 | [mii-llm](https://huggingface.co/mii-llm) | 2.3% | 11,175 | 377,791 | 13 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.3% | 5,932 | 163,397 | 14 |
| 12 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.1% | 14,513 | 577,652 | 11 |
| 13 | [mistralai](https://huggingface.co/mistralai) | 2.0% | 6,165,506 | 304,985,794 | 1 |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | 2.0% | 11,193 | 457,634 | 12 |
| 15 | [ilsp](https://huggingface.co/ilsp) | 1.9% | 5,784 | 207,042 | 15 |
| 16 | [TildeAI](https://huggingface.co/TildeAI) | 1.5% | 3,196 | 108,529 | 23 |
| 17 | [PleIAs](https://huggingface.co/PleIAs) | 1.2% | 17,730 | 1,333,710 | 10 |
| 18 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.1% | 67,159 | 6,133,573 | 6 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1.0% | 4,901 | 405,625 | 20 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.9% | 5,562 | 498,571 | 17 |
| 21 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,461 | 172,630 | 25 |
| 22 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 4,989 | 864,185 | 19 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,898 | 664,844 | 22 |
| 24 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,070 | 703,348 | 21 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 847 | 94,293 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.2% | 2,072 | 1,164,385 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,760 | 2,166,660 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 156 | 727,383 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
