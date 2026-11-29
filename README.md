# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-11-29
- **Generated at:** 2026-11-29T15:22:45Z
- **Ranking metric:** `total_downloads_30d` (last 30 days, summed across official format variants)
- **Rows:** 197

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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,140,290 | +11,590 | 61,663,221 | 3.5% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 891,658 | -9,232 | 67,352,595 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 660,107 | -6,207 | 4,892,000 | 13.2% | 13.95B | 6 |
| 4 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 487,133 | -4,567 | 46,762,232 | 1.0% | 7.24B | 2 |
| 5 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 436,306 | +31,307 | 6,970,583 | 6.2% | 4.68B | 1 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 330,466 | -173 | 33,004,623 | 1.0% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 242,362 | -2,546 | 2,684,272 | 8.7% | 8.92B | 6 |
| 8 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 221,816 | -3,170 | 6,037,066 | 3.6% | 3.85B | 7 |
| 9 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 216,914 | -1,608 | 426,869 | 41.2% | 12.77B | 4 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 162,498 | -4,648 | 5,126,360 | 3.1% | 24.01B | 2 |
| 11 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 137,910 | +2,838 | 4,314,273 | 3.1% | 11.34B | 11 |
| 12 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 109,410 | -585 | 5,702,910 | 1.9% | 24.01B | 1 |
| 13 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 93,178 | -1,008 | 16,723,269 | 0.6% | 12.25B | 3 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 91,223 | +62 | 7,770,686 | 1.2% | 23.57B | 2 |
| 15 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 70,979 | +5,344 | 98,884 | 35.7% | 78.10B | 4 |
| 16 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 66,728 | +7,219 | 8,638,319 | 0.8% | 8.02B | 1 |
| 17 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 55,226 | -15,628 | 4,709,717 | 1.1% | 8.05B | 2 |
| 18 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 39,385 | -314 | 11,314,595 | 0.3% | 140.63B | 2 |
| 19 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 34,818 | +3,346 | 47,140 | 23.7% | 31.59B | 6 |
| 20 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 28,453 | -1,745 | 747,661 | 3.4% | 7.77B | 5 |
| 21 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 27,246 | -531 | 763,274 | 3.2% | 119.40B | 3 |
| 22 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 24,783 | -1,277 | 28,088 | 19.3% | — | 2 |
| 23 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 21,619 | +320 | 383,498 | 4.5% | 24.01B | 2 |
| 24 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 20,591 | -496 | 278,226 | 5.4% | 4.76B | 8 |
| 25 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 17,358 | +44 | 810,000 | 1.9% | 11.25B | 10 |
| 26 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 17,135 | +1,068 | 17,135 | 14.6% | 11.17B | 8 |
| 27 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 16,194 | +42 | 256,767 | 4.5% | — | 1 |
| 28 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,478 | -137 | 4,952,256 | 0.3% | 122.61B | 1 |
| 29 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,863 | -308 | 1,129,791 | 1.1% | 127.70B | 2 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 12,078 | -882 | 755,372 | 1.4% | 8.90B | 5 |
| 31 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 11,180 | -544 | 952,154 | 1.1% | 1.66B | 1 |
| 32 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,690 | -74 | 530,633 | 1.7% | 7.24B | 8 |
| 33 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 10,293 | -252 | 503,320 | 1.7% | 9.15B | 1 |
| 34 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,650 | -243 | 93,934 | 5.0% | — | 5 |
| 35 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,137 | -2,344 | 809,912 | 1.0% | 23.57B | 2 |
| 36 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,002 | -6 | 5,396,142 | 0.2% | 22.25B | 1 |
| 37 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,212 | -283 | 147,372 | 3.3% | — | 2 |
| 38 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,152 | +3 | 165,103 | 2.7% | 9.15B | 1 |
| 39 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 6,951 | -179 | 59,616 | 4.4% | 8.03B | 7 |
| 40 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,697 | -58 | 26,588 | 5.3% | 3.83B | 5 |
| 41 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,678 | -206 | 1,001,800 | 0.6% | 24.26B | 1 |
| 42 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,634 | -196 | 608,486 | 0.9% | 22.64B | 1 |
| 43 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,340 | -18 | 32,610 | 4.8% | 22.64B | 1 |
| 44 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 6,266 | +4 | 68,192 | 3.7% | 1.60B | 9 |
| 45 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,809 | -28 | 19,535 | 4.9% | 1.51B | 6 |
| 46 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,607 | -7 | 162,016 | 2.1% | 351.6M | 1 |
| 47 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,604 | -149 | 141,067 | 2.3% | 2.89B | 1 |
| 48 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,505 | -63 | 554,677 | 0.8% | 70.60B | 2 |
| 49 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,279 | -3 | 26,002 | 4.2% | 572.6M | 5 |
| 50 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,151 | -752 | 122,093 | 2.3% | 8.42B | 7 |
| 51 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,961 | +16 | 155,594 | 1.9% | 2.25B | 7 |
| 52 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,592 | -34 | 47,392 | 3.1% | 13.29B | 3 |
| 53 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 4,590 | -24 | 80,923 | 2.5% | 9.09B | 1 |
| 54 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,528 | -48 | 41,032 | 3.2% | 56.7M | 1 |
| 55 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,520 | +48 | 143,337 | 1.9% | 7.40B | 3 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,425 | +7 | 157,449 | 1.7% | 7.24B | 4 |
| 57 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,106 | -4 | 13,237 | 3.6% | 40.43B | 2 |
| 58 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,059 | -11 | 133,445 | 1.7% | 7.48B | 10 |
| 59 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,028 | +1 | 126,891 | 1.8% | 8.54B | 2 |
| 60 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,855 | +3 | 380,592 | 0.8% | 7.24B | 8 |
| 61 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,804 | -23 | 43,314 | 2.7% | 2.61B | 3 |
| 62 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,698 | -27 | 4,822 | 3.5% | 3.93B | 2 |
| 63 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,642 | +3 | 14,206 | 3.2% | 9.15B | 1 |
| 64 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,590 | -18 | 56,278 | 2.3% | 7.77B | 3 |
| 65 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,310 | +2 | 5,049,308 | 0.1% | 122.61B | 1 |
| 66 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,211 | -25 | 23,539 | 2.6% | 27.43B | 3 |
| 67 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 3,170 | +3 | 98,184 | 1.6% | 2.89B | 1 |
| 68 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,163 | -461 | 38,276 | 2.3% | 72.01B | 4 |
| 69 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,016 | -3 | 171,981 | 1.1% | 11.17B | 16 |
| 70 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,836 | -5 | 87,402 | 1.5% | 9.15B | 1 |
| 71 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,814 | +6 | 22,400 | 2.3% | 12.19B | 2 |
| 72 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,812 | -32 | 96,946 | 1.4% | 8.03B | 10 |
| 73 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,799 | +9 | 71,794 | 1.6% | 14.08B | 1 |
| 74 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,749 | +11 | 90,669 | 1.4% | 2.22B | 1 |
| 75 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,656 | -17 | 104,315 | 1.3% | 30.68B | 1 |
| 76 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,563 | 0 | 421,487 | 0.5% | 353.4M | 1 |
| 77 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,427 | +3 | 402,861 | 0.5% | 3.21B | 1 |
| 78 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,426 | +1 | 418,020 | 0.5% | 1.20B | 1 |
| 79 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,246 | -6 | 24,458 | 1.8% | 4.30B | 2 |
| 80 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,079 | -11 | 455,427 | 0.4% | 40.43B | 1 |
| 81 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 2,072 | -3 | 53,258 | 1.4% | 9.24B | 4 |
| 82 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,065 | -9 | 82,197 | 1.1% | 7.45B | 1 |
| 83 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 2,041 | +6 | 359,847 | 0.4% | — | 3 |
| 84 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,001 | +1 | 109,726 | 1.0% | 7.45B | 1 |
| 85 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,929 | -50 | 161,359 | 0.7% | 1.10B | 1 |
| 86 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,887 | 0 | 36,315 | 1.4% | 22.64B | 1 |
| 87 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,886 | 0 | 304,754 | 0.5% | 6.74B | 2 |
| 88 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,858 | -12 | 11,038 | 1.7% | 9.82B | 1 |
| 89 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,855 | -38 | 188,072 | 0.6% | 6.74B | 1 |
| 90 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,824 | 0 | 148,778 | 0.7% | 13.02B | 1 |
| 91 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,807 | +3 | 181,013 | 0.6% | 12.25B | 6 |
| 92 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 1,701 | -9 | 158,539 | 0.7% | 23.57B | 2 |
| 93 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,566 | -63 | 231,649 | 0.5% | 35.13B | 4 |
| 94 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,561 | +11 | 55,801 | 1.0% | 7.24B | 5 |
| 95 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,527 | +42 | 2,418 | 1.5% | 9.15B | 2 |
| 96 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,474 | +1 | 54,502 | 1.0% | 7.24B | 1 |
| 97 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,353 | -23 | 803,141 | 0.1% | — | 3 |
| 98 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,230 | -15 | 59,593 | 0.8% | 1.35B | 3 |
| 99 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,202 | 0 | 175,938 | 0.4% | 11.51B | 9 |
| 100 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,123 | +12 | 97,433 | 0.6% | 1.35B | 8 |
| 101 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,072 | +20 | 15,612 | 0.9% | 4.33B | 3 |
| 102 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,055 | -1 | 57,376 | 0.7% | 7.55B | 1 |
| 103 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,038 | -25 | 45,290 | 0.7% | 12.25B | 3 |
| 104 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 979 | -68 | 41,437 | 0.7% | 70.55B | 3 |
| 105 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 953 | +27 | 219,669 | 0.3% | 12.19B | 3 |
| 106 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 909 | -1 | 671,910 | 0.1% | 7.45B | 2 |
| 107 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 864 | -24 | 10,083 | 0.8% | 4.30B | 3 |
| 108 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 843 | +12 | 45,697 | 0.6% | 12.19B | 2 |
| 109 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 819 | -2 | 2,144 | 0.8% | 608.3M | 1 |
| 110 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 761 | -4 | 24,500 | 0.6% | 11.17B | 5 |
| 111 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 682 | -15 | 32,184 | 0.5% | 33.12B | 1 |
| 112 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 639 | +13 | 9,771 | 0.6% | 28.84B | 3 |
| 113 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 619 | -12 | 32,230 | 0.5% | 11.17B | 5 |
| 114 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 615 | -16 | 34,996 | 0.5% | 14.03B | 1 |
| 115 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 586 | -19 | 112,701 | 0.3% | 7.29B | 2 |
| 116 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 581 | -1 | 17,373 | 0.5% | 1.54B | 4 |
| 117 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 578 | -20 | 82,239 | 0.3% | 7.04B | 4 |
| 118 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 568 | -22 | 8,766 | 0.5% | 9.57B | 1 |
| 119 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 543 | +13 | 543 | 0.5% | 9.09B | 1 |
| 120 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 527 | -3 | 4,035 | 0.5% | 30.68B | 1 |
| 121 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 478 | 0 | 3,315 | 0.5% | 31.59B | 6 |
| 122 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 456 | -12 | 21,119 | 0.4% | 3.20B | 2 |
| 123 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 439 | -74 | 233,820 | 0.1% | — | 2 |
| 124 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 433 | +4 | 433 | 0.4% | 9.09B | 1 |
| 125 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 432 | -3 | 38,237 | 0.3% | 27.23B | 3 |
| 126 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 415 | -20 | 28,191 | 0.3% | 9.24B | 2 |
| 127 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 407 | -9 | 4,690 | 0.4% | 8.03B | 3 |
| 128 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 374 | -7 | 5,899 | 0.4% | 11.51B | 5 |
| 129 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 352 | +16 | 1,860 | 0.3% | 852,480 | 2 |
| 130 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 344 | -5 | 22,431 | 0.3% | 2.61B | 2 |
| 131 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 337 | +22 | 33,195 | 0.3% | 40.43B | 2 |
| 132 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 335 | -11 | 22,359 | 0.3% | 9.24B | 2 |
| 133 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 305 | -40 | 70,801 | 0.2% | 8.03B | 3 |
| 134 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 303 | -6 | 42,193 | 0.2% | 11.17B | 1 |
| 135 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 300 | +11 | 3,170 | 0.3% | 40.43B | 2 |
| 136 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 294 | -15 | 12,411 | 0.3% | 27.23B | 2 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 258 | +5 | 107,475 | 0.1% | — | 3 |
| 138 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 235 | 0 | 1,459 | 0.2% | 1.62B | 1 |
| 139 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 220 | +7 | 322,448 | 0.1% | 7.24B | 2 |
| 140 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 217 | +7 | 16,833 | 0.2% | 7.29B | 2 |
| 141 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 216 | +7 | 39,606 | 0.2% | 7.48B | 2 |
| 142 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 185 | +13 | 44,832 | 0.1% | 7.70B | 5 |
| 143 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 182 | -27 | 29,932 | 0.1% | 1.01B | 1 |
| 144 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 163 | -8 | 28,567 | 0.1% | 46.70B | 6 |
| 145 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 155 | 0 | 211 | 0.2% | 4.55B | 1 |
| 146 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 154 | +4 | 12,858 | 0.1% | 70.55B | 2 |
| 147 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 148 | -7 | 2,832 | 0.1% | 3.02B | 1 |
| 148 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 147 | -3 | 19,823 | 0.1% | 68.98B | 2 |
| 149 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 144 | -21 | 198 | 0.1% | 3.89B | 1 |
| 150 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 143 | +3 | 1,899 | 0.1% | — | 1 |
| 151 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 141 | +6 | 78,691 | 0.1% | — | 1 |
| 152 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 132 | 0 | 306,790 | 0.0% | 1.47B | 4 |
| 153 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 132 | 0 | 5,285 | 0.1% | 437.8M | 1 |
| 154 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 120 | -9 | 4,528 | 0.1% | — | 1 |
| 155 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 108 | 0 | 111,754 | 0.1% | 7.54B | 3 |
| 156 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 107 | -1 | 38,821 | 0.1% | 70.55B | 3 |
| 157 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 107 | +6 | 2,923 | 0.1% | 4.02B | 2 |
| 158 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 106 | +2 | 2,651 | 0.1% | — | 1 |
| 159 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 103 | 0 | 7,540 | 0.1% | 31.59B | 6 |
| 160 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 102 | 0 | 502 | 0.1% | 437.8M | 1 |
| 161 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 101 | -13 | 1,661 | 0.1% | 1.64B | 1 |
| 162 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 97 | -3 | 5,148 | 0.1% | 70.55B | 3 |
| 163 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 95 | -1 | 1,434 | 0.1% | 9.66B | 1 |
| 164 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 94 | -1 | 3,086 | 0.1% | 2.06B | 1 |
| 165 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 88 | 0 | 1,182 | 0.1% | 380.0M | 1 |
| 166 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 86 | +1 | 14,844 | 0.1% | 1.35B | 1 |
| 167 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 83 | 0 | 5,571 | 0.1% | — | 1 |
| 168 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 80 | +4 | 301 | 0.1% | 437.8M | 1 |
| 169 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 77 | +1 | 235 | 0.1% | 437.8M | 1 |
| 170 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 76 | -2 | 4,699 | 0.1% | — | 1 |
| 171 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 69 | -5 | 2,118 | 0.1% | 8.90B | 1 |
| 172 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 66 | -6 | 127 | 0.1% | 4.33B | 1 |
| 173 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 65 | -1 | 514 | 0.1% | 9.66B | 1 |
| 174 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 61 | 0 | 96 | 0.1% | 9.10B | 1 |
| 175 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 60 | +1 | 335 | 0.1% | 437.8M | 1 |
| 176 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 58 | +7 | 961 | 0.1% | 7.24B | 1 |
| 177 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 55 | 0 | 914 | 0.1% | — | 1 |
| 178 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 53 | 0 | 649 | 0.1% | 6.25B | 2 |
| 179 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 45 | 0 | 547,906 | 0.0% | 23.85B | 1 |
| 180 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 43 | 0 | 3,733 | 0.0% | 8.19B | 1 |
| 181 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 43 | 0 | 1,142 | 0.0% | 3.02B | 1 |
| 182 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 40 | 0 | 1,353 | 0.0% | 560.9M | 1 |
| 183 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 36 | +1 | 1,482 | 0.0% | 8.03B | 1 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 35 | 0 | 168 | 0.0% | 7.24B | 1 |
| 185 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 34 | +2 | 401 | 0.0% | 12.25B | 1 |
| 186 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 29 | +3 | 141,990 | 0.0% | 20.92B | 5 |
| 187 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 28 | +1 | 616 | 0.0% | 1.35B | 1 |
| 188 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 8 | 0 | 893,762 | 0.0% | 186.1M | 4 |
| 189 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 7 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 190 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 6 | -2 | 1,511 | 0.0% | 31.58B | 2 |
| 191 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 5 | 0 | 6,176 | 0.0% | 12.25B | 3 |
| 192 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 193 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 3 | 0 | 2,175 | 0.0% | 47.00B | 2 |
| 194 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 195 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 196 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 68,906 | 0.0% | 7.11B | 1 |
| 197 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,122,359 | 304,561,173 | 27 | 2.0% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 220,950 | 560,615 | 7 | 33.4% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 220,284 | 6,604,645 | 13 | 3.3% |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 93,757 | 6,130,167 | 7 | 1.5% |
| 5 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 72,608 | 2,722,520 | 18 | 2.6% |
| 6 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 71,557 | 181,123 | 2 | 25.5% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 43,991 | 1,471,062 | 10 | 2.8% |
| 8 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 35,405 | 59,506 | 4 | 22.2% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,941 | 603,243 | 5 | 2.8% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 17,355 | 1,332,936 | 6 | 1.2% |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | BG | 13,969 | 576,072 | 13 | 2.1% |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 11,848 | 457,258 | 6 | 2.1% |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,263 | 377,046 | 13 | 2.4% |
| 14 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,913 | 162,999 | 5 | 2.2% |
| 15 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 5,627 | 81,995 | 4 | 3.1% |
| 16 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,608 | 498,209 | 3 | 0.9% |
| 17 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,556 | 15,860 | 2 | 4.8% |
| 18 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,552 | 206,531 | 3 | 1.8% |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 5,017 | 405,330 | 12 | 1.0% |
| 20 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 4,975 | 863,833 | 3 | 0.5% |
| 21 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,075 | 703,040 | 2 | 0.5% |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,927 | 664,601 | 2 | 0.5% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,183 | 108,350 | 2 | 1.5% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 3,050 | 2,166,515 | 9 | 0.1% |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,467 | 172,486 | 4 | 0.9% |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 2,197 | 1,164,259 | 4 | 0.2% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 779 | 94,177 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 156 | 727,383 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,140,290 | 61,663,221 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 216,914 | 426,869 | 9 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 137,910 | 4,314,273 | 11 |
| 4 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Kolibri-1 | 70,979 | 98,884 | 15 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 55,226 | 4,709,717 | 17 |
| 6 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 34,818 | 47,140 | 19 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 28,453 | 747,661 | 20 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 16,194 | 256,767 | 27 |
| 9 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 6,951 | 59,616 | 39 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 350M v1.0 | 5,607 | 162,016 | 46 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,151 | 122,093 | 50 |
| 12 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,592 | 47,392 | 52 |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 4,590 | 80,923 | 53 |
| 14 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,425 | 157,449 | 56 |
| 15 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,855 | 380,592 | 60 |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,698 | 4,822 | 62 |
| 17 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | BgGPT Gemma 3 27B | 3,211 | 23,539 | 66 |
| 18 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,812 | 96,946 | 72 |
| 19 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,799 | 71,794 | 73 |
| 20 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,656 | 104,315 | 75 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 2,065 | 82,197 | 82 |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 2,041 | 359,847 | 83 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,929 | 161,359 | 85 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,807 | 181,013 | 91 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,353 | 803,141 | 97 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,230 | 59,593 | 98 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 235 | 1,459 | 138 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 108 | 111,754 | 155 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [cjvt](https://huggingface.co/cjvt) | 33.4% | 220,950 | 560,615 | 2 |
| 2 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 25.5% | 71,557 | 181,123 | 6 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 22.2% | 35,405 | 59,506 | 8 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.8% | 5,556 | 15,860 | 17 |
| 5 | [speakleash](https://huggingface.co/speakleash) | 3.3% | 220,284 | 6,604,645 | 3 |
| 6 | [openeurollm](https://huggingface.co/openeurollm) | 3.1% | 5,627 | 81,995 | 15 |
| 7 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,941 | 603,243 | 9 |
| 8 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.8% | 43,991 | 1,471,062 | 7 |
| 9 | [utter-project](https://huggingface.co/utter-project) | 2.6% | 72,608 | 2,722,520 | 5 |
| 10 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,263 | 377,046 | 13 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,913 | 162,999 | 14 |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | 2.1% | 11,848 | 457,258 | 12 |
| 13 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.1% | 13,969 | 576,072 | 11 |
| 14 | [mistralai](https://huggingface.co/mistralai) | 2.0% | 6,122,359 | 304,561,173 | 1 |
| 15 | [ilsp](https://huggingface.co/ilsp) | 1.8% | 5,552 | 206,531 | 18 |
| 16 | [TildeAI](https://huggingface.co/TildeAI) | 1.5% | 3,183 | 108,350 | 23 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.5% | 93,757 | 6,130,167 | 4 |
| 18 | [PleIAs](https://huggingface.co/PleIAs) | 1.2% | 17,355 | 1,332,936 | 10 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1.0% | 5,017 | 405,330 | 19 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.9% | 5,608 | 498,209 | 16 |
| 21 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,467 | 172,486 | 25 |
| 22 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 4,975 | 863,833 | 20 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,927 | 664,601 | 22 |
| 24 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,075 | 703,040 | 21 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 779 | 94,177 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.2% | 2,197 | 1,164,259 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 3,050 | 2,166,515 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 156 | 727,383 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
