# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-11-30
- **Generated at:** 2026-11-30T18:49:30Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,161,979 | +21,689 | 61,754,367 | 3.5% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 885,526 | -6,132 | 67,373,998 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 655,880 | -4,227 | 4,913,052 | 13.1% | 13.95B | 6 |
| 4 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 480,486 | -6,647 | 46,770,509 | 1.0% | 7.24B | 2 |
| 5 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 465,994 | +29,688 | 7,009,300 | 6.6% | 4.68B | 1 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 329,273 | -1,193 | 33,014,570 | 1.0% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 240,598 | -1,764 | 2,688,438 | 8.6% | 8.92B | 6 |
| 8 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 222,660 | +844 | 6,042,974 | 3.6% | 3.85B | 7 |
| 9 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 215,095 | -1,819 | 435,051 | 40.2% | 12.77B | 4 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 161,792 | -706 | 5,128,665 | 3.1% | 24.01B | 2 |
| 11 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 138,001 | +91 | 4,314,663 | 3.1% | 11.34B | 11 |
| 12 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 109,858 | +448 | 5,705,570 | 1.9% | 24.01B | 1 |
| 13 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 92,895 | -283 | 16,725,515 | 0.6% | 12.25B | 3 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 90,907 | -316 | 7,773,844 | 1.2% | 23.57B | 2 |
| 15 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 86,759 | +15,780 | 114,939 | 40.4% | 78.10B | 4 |
| 16 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 74,742 | +8,014 | 8,647,677 | 0.9% | 8.02B | 1 |
| 17 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 39,381 | -15,845 | 4,710,486 | 0.8% | 8.05B | 2 |
| 18 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 39,339 | -46 | 11,315,048 | 0.3% | 140.63B | 2 |
| 19 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 38,391 | +3,573 | 50,765 | 25.5% | 31.59B | 6 |
| 20 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 28,294 | -159 | 748,045 | 3.3% | 7.77B | 5 |
| 21 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 27,480 | +234 | 764,101 | 3.2% | 119.40B | 3 |
| 22 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 23,822 | -961 | 28,839 | 18.5% | — | 2 |
| 23 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 21,871 | +252 | 384,315 | 4.5% | 24.01B | 2 |
| 24 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 20,485 | -106 | 278,380 | 5.4% | 4.76B | 8 |
| 25 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 17,430 | +295 | 17,430 | 14.8% | 11.17B | 8 |
| 26 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 17,125 | -233 | 810,470 | 1.9% | 11.25B | 10 |
| 27 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 15,816 | -378 | 256,916 | 4.4% | — | 1 |
| 28 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,246 | -232 | 4,952,694 | 0.3% | 122.61B | 1 |
| 29 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,977 | +114 | 1,130,234 | 1.1% | 127.70B | 2 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 11,762 | -316 | 755,640 | 1.4% | 8.90B | 5 |
| 31 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 10,877 | -303 | 952,448 | 1.0% | 1.66B | 1 |
| 32 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,689 | -1 | 530,974 | 1.7% | 7.24B | 8 |
| 33 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,988 | -305 | 503,347 | 1.7% | 9.15B | 1 |
| 34 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,668 | +18 | 94,131 | 5.0% | — | 5 |
| 35 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,987 | -15 | 5,396,467 | 0.2% | 22.25B | 1 |
| 36 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,171 | -41 | 147,467 | 3.3% | — | 2 |
| 37 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,209 | +57 | 165,343 | 2.7% | 9.15B | 1 |
| 38 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,812 | -2,325 | 810,040 | 0.7% | 23.57B | 2 |
| 39 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,704 | +7 | 26,856 | 5.3% | 3.83B | 5 |
| 40 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,667 | -11 | 1,001,956 | 0.6% | 24.26B | 1 |
| 41 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 6,650 | -301 | 59,689 | 4.2% | 8.03B | 7 |
| 42 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,505 | -129 | 608,722 | 0.9% | 22.64B | 1 |
| 43 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 6,340 | +74 | 68,414 | 3.8% | 1.60B | 9 |
| 44 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,309 | -31 | 32,873 | 4.7% | 22.64B | 1 |
| 45 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,765 | -44 | 19,591 | 4.8% | 1.51B | 6 |
| 46 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,622 | +15 | 162,219 | 2.1% | 351.6M | 1 |
| 47 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,556 | -48 | 141,252 | 2.3% | 2.89B | 1 |
| 48 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,513 | +8 | 554,817 | 0.8% | 70.60B | 2 |
| 49 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,287 | +8 | 26,050 | 4.2% | 572.6M | 5 |
| 50 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,129 | -22 | 122,213 | 2.3% | 8.42B | 7 |
| 51 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 5,017 | +56 | 155,751 | 2.0% | 2.25B | 7 |
| 52 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,608 | +16 | 47,503 | 3.1% | 13.29B | 3 |
| 53 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,579 | +51 | 41,114 | 3.2% | 56.7M | 1 |
| 54 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,558 | +38 | 143,490 | 1.9% | 7.40B | 3 |
| 55 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 4,535 | -55 | 80,946 | 2.5% | 9.09B | 1 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,390 | -35 | 157,600 | 1.7% | 7.24B | 4 |
| 57 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,101 | -5 | 13,260 | 3.6% | 40.43B | 2 |
| 58 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,012 | -16 | 127,011 | 1.8% | 8.54B | 2 |
| 59 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,970 | -89 | 133,532 | 1.7% | 7.48B | 10 |
| 60 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,822 | +18 | 43,463 | 2.7% | 2.61B | 3 |
| 61 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,814 | -41 | 380,730 | 0.8% | 7.24B | 8 |
| 62 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,703 | +61 | 14,361 | 3.2% | 9.15B | 1 |
| 63 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,697 | -1 | 4,871 | 3.5% | 3.93B | 2 |
| 64 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,617 | +27 | 56,380 | 2.3% | 7.77B | 3 |
| 65 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,305 | -5 | 5,049,403 | 0.1% | 122.61B | 1 |
| 66 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 3,174 | +4 | 98,290 | 1.6% | 2.89B | 1 |
| 67 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,142 | -69 | 23,567 | 2.5% | 27.43B | 3 |
| 68 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,083 | +67 | 172,134 | 1.1% | 11.17B | 16 |
| 69 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,078 | — | 3,078 | 3.0% | 11.17B | 8 |
| 70 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 2,998 | -165 | 38,399 | 2.2% | 72.01B | 4 |
| 71 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,857 | +43 | 22,473 | 2.3% | 12.19B | 2 |
| 72 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,827 | +28 | 71,916 | 1.6% | 14.08B | 1 |
| 73 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,826 | -10 | 87,409 | 1.5% | 9.15B | 1 |
| 74 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,747 | -2 | 90,760 | 1.4% | 2.22B | 1 |
| 75 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,655 | -1 | 104,384 | 1.3% | 30.68B | 1 |
| 76 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,571 | +8 | 421,514 | 0.5% | 353.4M | 1 |
| 77 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,511 | -301 | 97,010 | 1.3% | 8.03B | 10 |
| 78 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,424 | -2 | 418,039 | 0.5% | 1.20B | 1 |
| 79 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,423 | -4 | 402,876 | 0.5% | 3.21B | 1 |
| 80 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,312 | +66 | 24,551 | 1.9% | 4.30B | 2 |
| 81 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,080 | +1 | 455,459 | 0.4% | 40.43B | 1 |
| 82 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,065 | 0 | 82,265 | 1.1% | 7.45B | 1 |
| 83 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 2,045 | -27 | 53,321 | 1.3% | 9.24B | 4 |
| 84 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 2,030 | -11 | 359,912 | 0.4% | — | 3 |
| 85 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,003 | +2 | 109,800 | 1.0% | 7.45B | 1 |
| 86 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,919 | -10 | 161,415 | 0.7% | 1.10B | 1 |
| 87 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,882 | -5 | 36,376 | 1.4% | 22.64B | 1 |
| 88 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,879 | -7 | 304,816 | 0.5% | 6.74B | 2 |
| 89 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,846 | -9 | 188,129 | 0.6% | 6.74B | 1 |
| 90 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,819 | -5 | 148,839 | 0.7% | 13.02B | 1 |
| 91 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,809 | -49 | 11,073 | 1.6% | 9.82B | 1 |
| 92 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,802 | -5 | 181,066 | 0.6% | 12.25B | 6 |
| 93 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 1,697 | -4 | 158,570 | 0.7% | 23.57B | 2 |
| 94 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,587 | +60 | 2,478 | 1.5% | 9.15B | 2 |
| 95 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,531 | -30 | 55,854 | 1.0% | 7.24B | 5 |
| 96 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,491 | -75 | 231,694 | 0.4% | 35.13B | 4 |
| 97 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,462 | -12 | 54,551 | 0.9% | 7.24B | 1 |
| 98 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,330 | -23 | 803,182 | 0.1% | — | 3 |
| 99 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,225 | -5 | 59,625 | 0.8% | 1.35B | 3 |
| 100 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,202 | 0 | 175,978 | 0.4% | 11.51B | 9 |
| 101 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,122 | -1 | 97,456 | 0.6% | 1.35B | 8 |
| 102 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,070 | -2 | 15,619 | 0.9% | 4.33B | 3 |
| 103 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,053 | -2 | 57,395 | 0.7% | 7.55B | 1 |
| 104 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,019 | -19 | 45,303 | 0.7% | 12.25B | 3 |
| 105 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 937 | -16 | 219,701 | 0.3% | 12.19B | 3 |
| 106 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 912 | -67 | 41,454 | 0.6% | 70.55B | 3 |
| 107 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 903 | -6 | 671,937 | 0.1% | 7.45B | 2 |
| 108 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 847 | +4 | 45,725 | 0.6% | 12.19B | 2 |
| 109 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 837 | -27 | 10,097 | 0.8% | 4.30B | 3 |
| 110 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 820 | +1 | 2,171 | 0.8% | 608.3M | 1 |
| 111 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 732 | -29 | 24,523 | 0.6% | 11.17B | 5 |
| 112 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 676 | -6 | 32,201 | 0.5% | 33.12B | 1 |
| 113 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 652 | +13 | 9,799 | 0.6% | 28.84B | 3 |
| 114 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 616 | -3 | 32,252 | 0.5% | 11.17B | 5 |
| 115 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 613 | -2 | 35,014 | 0.5% | 14.03B | 1 |
| 116 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 597 | +11 | 112,730 | 0.3% | 7.29B | 2 |
| 117 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 585 | +4 | 17,397 | 0.5% | 1.54B | 4 |
| 118 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 561 | +18 | 561 | 0.6% | 9.09B | 1 |
| 119 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 559 | -19 | 82,245 | 0.3% | 7.04B | 4 |
| 120 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 524 | -3 | 4,050 | 0.5% | 30.68B | 1 |
| 121 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 522 | -46 | 8,783 | 0.5% | 9.57B | 1 |
| 122 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 476 | -2 | 3,315 | 0.5% | 31.59B | 6 |
| 123 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 437 | -19 | 21,131 | 0.4% | 3.20B | 2 |
| 124 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 435 | +3 | 38,242 | 0.3% | 27.23B | 3 |
| 125 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 422 | +7 | 28,224 | 0.3% | 9.24B | 2 |
| 126 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 413 | +6 | 4,702 | 0.4% | 8.03B | 3 |
| 127 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 393 | +19 | 5,921 | 0.4% | 11.51B | 5 |
| 128 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 387 | +43 | 22,487 | 0.3% | 2.61B | 2 |
| 129 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 378 | -61 | 233,829 | 0.1% | — | 2 |
| 130 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 357 | +5 | 1,865 | 0.4% | 852,480 | 2 |
| 131 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 335 | -2 | 33,198 | 0.3% | 40.43B | 2 |
| 132 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 326 | -9 | 22,371 | 0.3% | 9.24B | 2 |
| 133 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 317 | +14 | 42,211 | 0.2% | 11.17B | 1 |
| 134 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 309 | +4 | 70,809 | 0.2% | 8.03B | 3 |
| 135 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 303 | +3 | 3,175 | 0.3% | 40.43B | 2 |
| 136 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 269 | -25 | 12,417 | 0.2% | 27.23B | 2 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 255 | -3 | 107,482 | 0.1% | — | 3 |
| 138 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 244 | +9 | 1,472 | 0.2% | 1.62B | 1 |
| 139 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 241 | +24 | 16,863 | 0.2% | 7.29B | 2 |
| 140 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 232 | +12 | 322,463 | 0.1% | 7.24B | 2 |
| 141 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 209 | -7 | 39,607 | 0.1% | 7.48B | 2 |
| 142 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 196 | +11 | 44,844 | 0.1% | 7.70B | 5 |
| 143 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 164 | +10 | 12,868 | 0.1% | 70.55B | 2 |
| 144 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 164 | +1 | 28,570 | 0.1% | 46.70B | 6 |
| 145 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 162 | -20 | 29,932 | 0.1% | 1.01B | 1 |
| 146 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 159 | +4 | 215 | 0.2% | 4.55B | 1 |
| 147 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 146 | +5 | 78,704 | 0.1% | — | 1 |
| 148 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 145 | +2 | 1,901 | 0.1% | — | 1 |
| 149 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 144 | 0 | 198 | 0.1% | 3.89B | 1 |
| 150 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 141 | -6 | 19,828 | 0.1% | 68.98B | 2 |
| 151 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 141 | -7 | 2,834 | 0.1% | 3.02B | 1 |
| 152 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 135 | +3 | 5,290 | 0.1% | 437.8M | 1 |
| 153 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 132 | 0 | 306,790 | 0.0% | 1.47B | 4 |
| 154 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 125 | +5 | 4,534 | 0.1% | — | 1 |
| 155 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 114 | +26 | 1,210 | 0.1% | 380.0M | 1 |
| 156 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 111 | +4 | 2,930 | 0.1% | 4.02B | 2 |
| 157 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 108 | +1 | 38,824 | 0.1% | 70.55B | 3 |
| 158 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 108 | 0 | 111,754 | 0.1% | 7.54B | 3 |
| 159 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 106 | +4 | 508 | 0.1% | 437.8M | 1 |
| 160 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 100 | -6 | 2,651 | 0.1% | — | 1 |
| 161 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 100 | +24 | 4,725 | 0.1% | — | 1 |
| 162 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 98 | -3 | 1,664 | 0.1% | 1.64B | 1 |
| 163 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 97 | 0 | 5,149 | 0.1% | 70.55B | 3 |
| 164 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 93 | -2 | 1,435 | 0.1% | 9.66B | 1 |
| 165 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 92 | -2 | 3,087 | 0.1% | 2.06B | 1 |
| 166 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 88 | +2 | 14,847 | 0.1% | 1.35B | 1 |
| 167 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 88 | -15 | 7,540 | 0.1% | 31.59B | 6 |
| 168 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 86 | +3 | 5,577 | 0.1% | — | 1 |
| 169 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 82 | +2 | 304 | 0.1% | 437.8M | 1 |
| 170 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 78 | +1 | 237 | 0.1% | 437.8M | 1 |
| 171 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 69 | +11 | 972 | 0.1% | 7.24B | 1 |
| 172 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 68 | -1 | 2,121 | 0.1% | 8.90B | 1 |
| 173 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 68 | +3 | 517 | 0.1% | 9.66B | 1 |
| 174 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 63 | +20 | 1,162 | 0.1% | 3.02B | 1 |
| 175 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 62 | +2 | 337 | 0.1% | 437.8M | 1 |
| 176 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 61 | -5 | 127 | 0.1% | 4.33B | 1 |
| 177 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 56 | +3 | 653 | 0.1% | 6.25B | 2 |
| 178 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 56 | +1 | 916 | 0.1% | — | 1 |
| 179 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 45 | 0 | 547,906 | 0.0% | 23.85B | 1 |
| 180 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 44 | +1 | 3,735 | 0.0% | 8.19B | 1 |
| 181 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 43 | +3 | 1,358 | 0.0% | 560.9M | 1 |
| 182 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 37 | +1 | 1,483 | 0.0% | 8.03B | 1 |
| 183 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 36 | +2 | 403 | 0.0% | 12.25B | 1 |
| 184 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 29 | +1 | 617 | 0.0% | 1.35B | 1 |
| 185 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 29 | 0 | 141,990 | 0.0% | 20.92B | 5 |
| 186 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 24 | -11 | 169 | 0.0% | 7.24B | 1 |
| 187 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 8 | 0 | 893,762 | 0.0% | 186.1M | 4 |
| 188 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 7 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 189 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 5 | 0 | 6,176 | 0.0% | 12.25B | 3 |
| 190 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 191 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 4 | -2 | 1,511 | 0.0% | 31.58B | 2 |
| 192 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 3 | 0 | 2,175 | 0.0% | 47.00B | 2 |
| 193 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 194 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 195 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 68,906 | 0.0% | 7.11B | 1 |
| 196 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |
| 197 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | -61 | 0 | 0.0% | — | 0 |
| 198 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | -433 | 0 | 0.0% | — | 0 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,158,757 | 304,786,278 | 27 | 2.0% |
| 2 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 223,461 | 6,609,960 | 14 | 3.3% |
| 3 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 219,099 | 568,908 | 7 | 32.8% |
| 4 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 87,318 | 197,184 | 2 | 29.4% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 77,410 | 6,131,839 | 7 | 1.2% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 71,603 | 2,724,205 | 18 | 2.5% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 43,915 | 1,471,777 | 10 | 2.8% |
| 8 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 38,959 | 63,131 | 4 | 23.9% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,910 | 603,904 | 5 | 2.8% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 17,425 | 1,333,217 | 6 | 1.2% |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | BG | 14,059 | 576,527 | 13 | 2.1% |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 11,395 | 457,447 | 6 | 2.0% |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,198 | 377,436 | 13 | 2.3% |
| 14 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,938 | 163,216 | 5 | 2.3% |
| 15 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,584 | 498,383 | 3 | 0.9% |
| 16 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,534 | 206,664 | 3 | 1.8% |
| 17 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,506 | 15,944 | 2 | 4.7% |
| 18 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 5,096 | 81,507 | 4 | 2.8% |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 4,991 | 405,450 | 12 | 1.0% |
| 20 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 4,971 | 864,002 | 3 | 0.5% |
| 21 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,046 | 703,193 | 2 | 0.5% |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,909 | 664,728 | 2 | 0.5% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,179 | 108,434 | 2 | 1.5% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,760 | 2,166,590 | 9 | 0.1% |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,464 | 172,545 | 4 | 0.9% |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 2,104 | 1,164,321 | 4 | 0.2% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 844 | 94,268 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 156 | 727,383 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,161,979 | 61,754,367 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 215,095 | 435,051 | 9 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 138,001 | 4,314,663 | 11 |
| 4 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Kolibri-1 | 86,759 | 114,939 | 15 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 39,381 | 4,710,486 | 17 |
| 6 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 38,391 | 50,765 | 19 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 28,294 | 748,045 | 20 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 15,816 | 256,916 | 27 |
| 9 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 6,650 | 59,689 | 41 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 350M v1.0 | 5,622 | 162,219 | 46 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,129 | 122,213 | 50 |
| 12 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,608 | 47,503 | 52 |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 4,535 | 80,946 | 55 |
| 14 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,390 | 157,600 | 56 |
| 15 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,814 | 380,730 | 61 |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,697 | 4,871 | 63 |
| 17 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | BgGPT Gemma 3 27B | 3,142 | 23,567 | 67 |
| 18 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,827 | 71,916 | 72 |
| 19 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,655 | 104,384 | 75 |
| 20 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,511 | 97,010 | 77 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 2,065 | 82,265 | 82 |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 2,030 | 359,912 | 84 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,919 | 161,415 | 86 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,802 | 181,066 | 92 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,330 | 803,182 | 98 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,225 | 59,625 | 99 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 244 | 1,472 | 138 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 108 | 111,754 | 158 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [cjvt](https://huggingface.co/cjvt) | 32.8% | 219,099 | 568,908 | 3 |
| 2 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 29.4% | 87,318 | 197,184 | 4 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 23.9% | 38,959 | 63,131 | 8 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.7% | 5,506 | 15,944 | 17 |
| 5 | [speakleash](https://huggingface.co/speakleash) | 3.3% | 223,461 | 6,609,960 | 2 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,910 | 603,904 | 9 |
| 7 | [openeurollm](https://huggingface.co/openeurollm) | 2.8% | 5,096 | 81,507 | 18 |
| 8 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.8% | 43,915 | 1,471,777 | 7 |
| 9 | [utter-project](https://huggingface.co/utter-project) | 2.5% | 71,603 | 2,724,205 | 6 |
| 10 | [mii-llm](https://huggingface.co/mii-llm) | 2.3% | 11,198 | 377,436 | 13 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.3% | 5,938 | 163,216 | 14 |
| 12 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.1% | 14,059 | 576,527 | 11 |
| 13 | [LumiOpen](https://huggingface.co/LumiOpen) | 2.0% | 11,395 | 457,447 | 12 |
| 14 | [mistralai](https://huggingface.co/mistralai) | 2.0% | 6,158,757 | 304,786,278 | 1 |
| 15 | [ilsp](https://huggingface.co/ilsp) | 1.8% | 5,534 | 206,664 | 16 |
| 16 | [TildeAI](https://huggingface.co/TildeAI) | 1.5% | 3,179 | 108,434 | 23 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.2% | 77,410 | 6,131,839 | 5 |
| 18 | [PleIAs](https://huggingface.co/PleIAs) | 1.2% | 17,425 | 1,333,217 | 10 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1.0% | 4,991 | 405,450 | 19 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.9% | 5,584 | 498,383 | 15 |
| 21 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,464 | 172,545 | 25 |
| 22 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 4,971 | 864,002 | 20 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,909 | 664,728 | 22 |
| 24 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,046 | 703,193 | 21 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 844 | 94,268 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.2% | 2,104 | 1,164,321 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,760 | 2,166,590 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 156 | 727,383 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
