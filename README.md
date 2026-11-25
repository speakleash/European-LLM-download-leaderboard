# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-11-25
- **Generated at:** 2026-11-25T17:02:48Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,080,911 | +12,247 | 61,361,266 | 3.4% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 934,451 | -33,638 | 67,264,817 | 1.4% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 672,794 | +1,317 | 4,802,597 | 13.7% | 13.95B | 6 |
| 4 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 530,276 | +8,872 | 46,710,519 | 1.1% | 7.24B | 2 |
| 5 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 333,355 | -1,333 | 32,960,670 | 1.0% | 46.70B | 2 |
| 6 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 327,182 | +25,616 | 6,846,341 | 4.7% | 4.68B | 1 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 271,594 | -1,319 | 2,657,861 | 9.8% | 8.92B | 6 |
| 8 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 223,341 | -825 | 392,616 | 45.3% | 12.77B | 4 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 217,070 | +5,309 | 6,004,370 | 3.6% | 3.85B | 7 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 165,462 | +4,033 | 5,101,695 | 3.2% | 24.01B | 2 |
| 11 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 135,593 | -565 | 4,308,534 | 3.1% | 11.34B | 11 |
| 12 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 110,453 | +499 | 5,691,919 | 1.9% | 24.01B | 1 |
| 13 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 103,785 | +35 | 4,706,811 | 2.2% | 8.05B | 2 |
| 14 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 101,594 | -2,075 | 16,714,184 | 0.6% | 12.25B | 3 |
| 15 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 95,793 | +122 | 7,759,624 | 1.2% | 23.57B | 2 |
| 16 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 63,377 | -189 | 8,625,210 | 0.7% | 8.02B | 1 |
| 17 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 48,366 | +4,743 | 74,927 | 27.6% | 78.10B | 4 |
| 18 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 41,419 | -437 | 11,312,748 | 0.4% | 140.63B | 2 |
| 19 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 35,441 | -211 | 760,047 | 4.1% | 119.40B | 3 |
| 20 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 33,388 | -558 | 745,068 | 4.0% | 7.77B | 5 |
| 21 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 25,089 | +982 | 25,235 | 20.0% | — | 2 |
| 22 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 20,715 | +10,838 | 276,936 | 5.5% | 4.76B | 8 |
| 23 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 20,683 | +3,591 | 32,834 | 15.6% | 31.59B | 6 |
| 24 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 19,783 | +821 | 379,714 | 4.1% | 24.01B | 2 |
| 25 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 18,481 | -1,844 | 809,370 | 2.0% | 23.57B | 2 |
| 26 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 17,195 | -336 | 807,855 | 1.9% | 11.25B | 10 |
| 27 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 16,164 | +881 | 254,897 | 4.6% | — | 1 |
| 28 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,682 | +125 | 4,950,436 | 0.3% | 122.61B | 1 |
| 29 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,612 | -54 | 1,128,030 | 1.2% | 127.70B | 2 |
| 30 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 13,587 | +534 | 13,587 | 12.0% | 11.17B | 8 |
| 31 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 13,429 | -1,911 | 951,112 | 1.3% | 1.66B | 1 |
| 32 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 13,143 | -262 | 753,307 | 1.5% | 8.90B | 5 |
| 33 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 11,349 | -93 | 502,849 | 1.9% | 9.15B | 1 |
| 34 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,648 | +6 | 529,133 | 1.7% | 7.24B | 8 |
| 35 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,482 | +20 | 5,394,971 | 0.2% | 22.25B | 1 |
| 36 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,393 | +371 | 92,460 | 4.9% | — | 5 |
| 37 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,499 | +60 | 146,472 | 3.4% | — | 2 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,389 | -72 | 25,935 | 5.9% | 3.83B | 5 |
| 39 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,314 | -60 | 164,649 | 2.8% | 9.15B | 1 |
| 40 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 6,934 | -5 | 59,079 | 4.4% | 8.03B | 7 |
| 41 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,847 | -471 | 1,001,030 | 0.6% | 24.26B | 1 |
| 42 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,785 | -126 | 607,773 | 1.0% | 22.64B | 1 |
| 43 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,317 | +236 | 32,135 | 4.8% | 22.64B | 1 |
| 44 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,265 | -407 | 19,174 | 5.3% | 1.51B | 6 |
| 45 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 6,055 | -149 | 121,682 | 2.7% | 8.42B | 7 |
| 46 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 6,048 | +102 | 67,323 | 3.6% | 1.60B | 9 |
| 47 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 5,998 | -62 | 155,149 | 2.4% | 2.25B | 7 |
| 48 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,775 | +8 | 140,267 | 2.4% | 2.89B | 1 |
| 49 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,706 | -124 | 554,187 | 0.9% | 70.60B | 2 |
| 50 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,649 | +2 | 161,270 | 2.2% | 351.6M | 1 |
| 51 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,243 | -306 | 25,760 | 4.2% | 572.6M | 5 |
| 52 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,942 | -64 | 40,597 | 3.5% | 56.7M | 1 |
| 53 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,702 | -697 | 37,705 | 3.4% | 72.01B | 4 |
| 54 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,658 | -108 | 47,082 | 3.2% | 13.29B | 3 |
| 55 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,423 | +7 | 156,843 | 1.7% | 7.24B | 4 |
| 56 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,293 | -66 | 142,596 | 1.8% | 7.40B | 3 |
| 57 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,056 | -37 | 126,370 | 1.8% | 8.54B | 2 |
| 58 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,054 | +10 | 13,019 | 3.6% | 40.43B | 2 |
| 59 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 4,021 | -82 | 380,043 | 0.8% | 7.24B | 8 |
| 60 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,008 | -2 | 133,020 | 1.7% | 7.48B | 10 |
| 61 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,821 | -2 | 56,049 | 2.4% | 7.77B | 3 |
| 62 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,708 | -3 | 42,757 | 2.6% | 2.61B | 3 |
| 63 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,614 | +92 | 4,362 | 3.5% | 3.93B | 2 |
| 64 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,548 | +25 | 14,011 | 3.1% | 9.15B | 1 |
| 65 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 3,489 | -3 | 79,619 | 1.9% | 9.09B | 1 |
| 66 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,437 | -27 | 5,048,906 | 0.1% | 122.61B | 1 |
| 67 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,390 | -51 | 23,441 | 2.7% | 27.43B | 3 |
| 68 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 3,175 | -85 | 97,785 | 1.6% | 2.89B | 1 |
| 69 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 2,964 | +34 | 171,450 | 1.1% | 11.17B | 16 |
| 70 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,860 | +297 | 22,217 | 2.3% | 12.19B | 2 |
| 71 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,831 | -46 | 96,607 | 1.4% | 8.03B | 10 |
| 72 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,826 | +10 | 71,417 | 1.6% | 14.08B | 1 |
| 73 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,793 | +4 | 87,327 | 1.5% | 9.15B | 1 |
| 74 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,760 | +6 | 90,279 | 1.5% | 2.22B | 1 |
| 75 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,649 | -12 | 104,002 | 1.3% | 30.68B | 1 |
| 76 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,447 | +194 | 24,230 | 2.0% | 4.30B | 2 |
| 77 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,316 | -3 | 421,146 | 0.4% | 353.4M | 1 |
| 78 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,169 | +5 | 402,530 | 0.4% | 3.21B | 1 |
| 79 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,153 | +6 | 417,669 | 0.4% | 1.20B | 1 |
| 80 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 2,096 | -9 | 53,006 | 1.4% | 9.24B | 4 |
| 81 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,091 | -2 | 81,927 | 1.1% | 7.45B | 1 |
| 82 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,077 | +45 | 455,267 | 0.4% | 40.43B | 1 |
| 83 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 2,044 | +6 | 359,552 | 0.4% | — | 3 |
| 84 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,994 | +4 | 161,105 | 0.8% | 1.10B | 1 |
| 85 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,992 | -4 | 109,446 | 1.0% | 7.45B | 1 |
| 86 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,902 | -1 | 187,820 | 0.7% | 6.74B | 1 |
| 87 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,896 | +1 | 304,493 | 0.5% | 6.74B | 2 |
| 88 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,886 | +5 | 36,055 | 1.4% | 22.64B | 1 |
| 89 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,834 | +2 | 148,531 | 0.7% | 13.02B | 1 |
| 90 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,820 | -4 | 10,870 | 1.6% | 9.82B | 1 |
| 91 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,806 | +19 | 180,772 | 0.6% | 12.25B | 6 |
| 92 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,793 | -79 | 231,474 | 0.5% | 35.13B | 4 |
| 93 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,549 | +3 | 55,578 | 1.0% | 7.24B | 5 |
| 94 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 1,530 | +288 | 158,184 | 0.6% | 23.57B | 2 |
| 95 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,471 | +2 | 54,295 | 1.0% | 7.24B | 1 |
| 96 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,446 | -14 | 802,966 | 0.2% | — | 3 |
| 97 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,308 | +218 | 2,190 | 1.3% | 9.15B | 2 |
| 98 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,239 | +57 | 59,451 | 0.8% | 1.35B | 3 |
| 99 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,215 | -66 | 41,351 | 0.9% | 70.55B | 3 |
| 100 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,181 | -55 | 45,204 | 0.8% | 12.25B | 3 |
| 101 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,178 | +2 | 175,776 | 0.4% | 11.51B | 9 |
| 102 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,053 | -29 | 15,498 | 0.9% | 4.33B | 3 |
| 103 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,043 | -2 | 97,269 | 0.5% | 1.35B | 8 |
| 104 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,021 | -80 | 57,249 | 0.6% | 7.55B | 1 |
| 105 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 946 | -20 | 10,004 | 0.9% | 4.30B | 3 |
| 106 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 929 | -44 | 671,812 | 0.1% | 7.45B | 2 |
| 107 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 879 | -7 | 219,512 | 0.3% | 12.19B | 3 |
| 108 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 847 | -7 | 2,059 | 0.8% | 608.3M | 1 |
| 109 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 834 | -4 | 45,597 | 0.6% | 12.19B | 2 |
| 110 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 771 | -35 | 24,412 | 0.6% | 11.17B | 5 |
| 111 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 739 | -72 | 233,781 | 0.2% | — | 2 |
| 112 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 696 | -134 | 32,103 | 0.5% | 33.12B | 1 |
| 113 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 688 | -3 | 112,668 | 0.3% | 7.29B | 2 |
| 114 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 671 | -17 | 82,213 | 0.4% | 7.04B | 4 |
| 115 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 663 | -10 | 8,706 | 0.6% | 9.57B | 1 |
| 116 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 653 | -130 | 9,704 | 0.6% | 28.84B | 3 |
| 117 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 651 | -14 | 32,156 | 0.5% | 11.17B | 5 |
| 118 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 650 | +1 | 21,076 | 0.5% | 3.20B | 2 |
| 119 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 636 | -12 | 34,922 | 0.5% | 14.03B | 1 |
| 120 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 612 | -21 | 17,305 | 0.5% | 1.54B | 4 |
| 121 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 574 | -9 | 28,149 | 0.4% | 9.24B | 2 |
| 122 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 533 | -7 | 3,959 | 0.5% | 30.68B | 1 |
| 123 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 526 | -12 | 1,834 | 0.5% | 852,480 | 2 |
| 124 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 475 | +19 | 3,312 | 0.5% | 31.59B | 6 |
| 125 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 469 | +6 | 469 | 0.5% | 9.09B | 1 |
| 126 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 430 | -6 | 22,335 | 0.4% | 9.24B | 2 |
| 127 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 409 | -14 | 5,878 | 0.4% | 11.51B | 5 |
| 128 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 406 | -4 | 38,198 | 0.3% | 27.23B | 3 |
| 129 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 400 | -10 | 4,653 | 0.4% | 8.03B | 3 |
| 130 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 390 | +3 | 390 | 0.4% | 9.09B | 1 |
| 131 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 356 | +9 | 12,377 | 0.3% | 27.23B | 2 |
| 132 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 346 | +7 | 22,385 | 0.3% | 2.61B | 2 |
| 133 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 341 | -1 | 70,769 | 0.2% | 8.03B | 3 |
| 134 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 264 | -1 | 107,431 | 0.1% | — | 3 |
| 135 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 236 | -10 | 1,433 | 0.2% | 1.62B | 1 |
| 136 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 233 | +3 | 42,088 | 0.2% | 11.17B | 1 |
| 137 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 224 | -22 | 33,051 | 0.2% | 40.43B | 2 |
| 138 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 212 | 0 | 29,921 | 0.2% | 1.01B | 1 |
| 139 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 198 | +3 | 16,786 | 0.2% | 7.29B | 2 |
| 140 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 193 | +4 | 39,547 | 0.1% | 7.48B | 2 |
| 141 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 193 | -6 | 322,409 | 0.0% | 7.24B | 2 |
| 142 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 173 | +3 | 44,786 | 0.1% | 7.70B | 5 |
| 143 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 168 | -5 | 28,550 | 0.1% | 46.70B | 6 |
| 144 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 159 | -3 | 2,822 | 0.2% | 3.02B | 1 |
| 145 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 157 | 0 | 209 | 0.2% | 4.55B | 1 |
| 146 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 156 | -3 | 19,797 | 0.1% | 68.98B | 2 |
| 147 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 149 | +11 | 170 | 0.1% | 3.89B | 1 |
| 148 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 146 | -2 | 78,666 | 0.1% | — | 1 |
| 149 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 144 | +2 | 2,909 | 0.1% | 4.02B | 2 |
| 150 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 141 | -3 | 1,654 | 0.1% | 1.64B | 1 |
| 151 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 138 | -1 | 12,831 | 0.1% | 70.55B | 2 |
| 152 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 136 | +1 | 4,517 | 0.1% | — | 1 |
| 153 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 132 | -2 | 306,790 | 0.0% | 1.47B | 4 |
| 154 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 126 | -2 | 2,988 | 0.1% | 40.43B | 2 |
| 155 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 123 | -1 | 5,270 | 0.1% | 437.8M | 1 |
| 156 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 112 | -2 | 2,637 | 0.1% | — | 1 |
| 157 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 111 | +1 | 111,754 | 0.1% | 7.54B | 3 |
| 158 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 110 | +3 | 1,862 | 0.1% | — | 1 |
| 159 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 105 | -2 | 38,809 | 0.1% | 70.55B | 3 |
| 160 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 104 | +9 | 7,539 | 0.1% | 31.59B | 6 |
| 161 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 99 | 0 | 1,422 | 0.1% | 9.66B | 1 |
| 162 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 97 | -5 | 3,074 | 0.1% | 2.06B | 1 |
| 163 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 95 | -6 | 495 | 0.1% | 437.8M | 1 |
| 164 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 93 | -18 | 5,137 | 0.1% | 70.55B | 3 |
| 165 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 88 | +1 | 5,561 | 0.1% | — | 1 |
| 166 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 88 | -6 | 2,115 | 0.1% | 8.90B | 1 |
| 167 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 86 | -3 | 1,174 | 0.1% | 380.0M | 1 |
| 168 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 84 | -4 | 14,831 | 0.1% | 1.35B | 1 |
| 169 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 77 | -1 | 232 | 0.1% | 437.8M | 1 |
| 170 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 75 | -2 | 294 | 0.1% | 437.8M | 1 |
| 171 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 73 | -1 | 4,684 | 0.1% | — | 1 |
| 172 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 72 | 0 | 127 | 0.1% | 4.33B | 1 |
| 173 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 66 | +1 | 510 | 0.1% | 9.66B | 1 |
| 174 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 58 | -3 | 332 | 0.1% | 437.8M | 1 |
| 175 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 50 | -1 | 902 | 0.0% | — | 1 |
| 176 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 49 | +4 | 642 | 0.0% | 6.25B | 2 |
| 177 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 43 | -4 | 1,348 | 0.0% | 560.9M | 1 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 43 | 0 | 547,904 | 0.0% | 23.85B | 1 |
| 179 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 43 | +1 | 1,140 | 0.0% | 3.02B | 1 |
| 180 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 42 | -1 | 3,729 | 0.0% | 8.19B | 1 |
| 181 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 41 | 0 | 68 | 0.0% | 9.10B | 1 |
| 182 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 39 | +4 | 937 | 0.0% | 7.24B | 1 |
| 183 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 33 | -9 | 1,477 | 0.0% | 8.03B | 1 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 32 | 0 | 163 | 0.0% | 7.24B | 1 |
| 185 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 29 | -1 | 613 | 0.0% | 1.35B | 1 |
| 186 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 27 | 0 | 393 | 0.0% | 12.25B | 1 |
| 187 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 26 | 0 | 141,987 | 0.0% | 20.92B | 5 |
| 188 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 8 | -2 | 893,762 | 0.0% | 186.1M | 4 |
| 189 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 7 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 190 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 6 | 0 | 1,509 | 0.0% | 31.58B | 2 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,113,143 | 303,713,193 | 27 | 2.0% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 227,741 | 525,897 | 7 | 36.4% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 214,000 | 6,588,148 | 13 | 3.2% |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 146,233 | 6,122,879 | 7 | 2.3% |
| 5 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 75,840 | 2,716,066 | 18 | 2.7% |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 49,867 | 1,467,077 | 10 | 3.2% |
| 7 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 49,037 | 157,140 | 2 | 19.1% |
| 8 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 21,268 | 45,194 | 4 | 14.6% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,985 | 600,424 | 5 | 2.9% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 17,085 | 1,331,083 | 6 | 1.2% |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | BG | 14,708 | 574,899 | 13 | 2.2% |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 12,295 | 456,178 | 6 | 2.2% |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,265 | 375,552 | 13 | 2.4% |
| 14 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,421 | 206,015 | 3 | 2.1% |
| 15 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,964 | 162,202 | 5 | 2.3% |
| 16 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,730 | 497,456 | 3 | 1.0% |
| 17 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,434 | 15,232 | 2 | 4.7% |
| 18 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 5,243 | 404,775 | 12 | 1.0% |
| 19 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 5,012 | 863,185 | 3 | 0.5% |
| 20 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 4,389 | 80,546 | 4 | 2.4% |
| 21 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,214 | 702,452 | 2 | 0.5% |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,940 | 664,045 | 2 | 0.5% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,182 | 107,961 | 2 | 1.5% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 3,047 | 2,166,149 | 9 | 0.1% |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 2,605 | 1,163,975 | 4 | 0.2% |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,395 | 172,164 | 4 | 0.9% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 820 | 94,074 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 157 | 727,381 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,080,911 | 61,361,266 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 223,341 | 392,616 | 8 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 135,593 | 4,308,534 | 11 |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 103,785 | 4,706,811 | 13 |
| 5 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Kolibri-1 | 48,366 | 74,927 | 17 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 33,388 | 745,068 | 20 |
| 7 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 20,683 | 32,834 | 23 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 16,164 | 254,897 | 27 |
| 9 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 6,934 | 59,079 | 40 |
| 10 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 6,055 | 121,682 | 45 |
| 11 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,775 | 140,267 | 48 |
| 12 | [PleIAs](https://huggingface.co/PleIAs) | Monad | 4,942 | 40,597 | 52 |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,423 | 156,843 | 55 |
| 14 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 4,021 | 380,043 | 59 |
| 15 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,614 | 4,362 | 63 |
| 16 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 3,489 | 79,619 | 65 |
| 17 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | BgGPT Gemma 3 27B | 3,390 | 23,441 | 67 |
| 18 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,831 | 96,607 | 71 |
| 19 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,826 | 71,417 | 72 |
| 20 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,649 | 104,002 | 75 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 2,091 | 81,927 | 81 |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 2,044 | 359,552 | 83 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,994 | 161,105 | 84 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,806 | 180,772 | 91 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,446 | 802,966 | 96 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,239 | 59,451 | 98 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 236 | 1,433 | 135 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 111 | 111,754 | 157 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [cjvt](https://huggingface.co/cjvt) | 36.4% | 227,741 | 525,897 | 2 |
| 2 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 19.1% | 49,037 | 157,140 | 7 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 14.6% | 21,268 | 45,194 | 8 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.7% | 5,434 | 15,232 | 17 |
| 5 | [speakleash](https://huggingface.co/speakleash) | 3.2% | 214,000 | 6,588,148 | 3 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | 3.2% | 49,867 | 1,467,077 | 6 |
| 7 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.9% | 19,985 | 600,424 | 9 |
| 8 | [utter-project](https://huggingface.co/utter-project) | 2.7% | 75,840 | 2,716,066 | 5 |
| 9 | [openeurollm](https://huggingface.co/openeurollm) | 2.4% | 4,389 | 80,546 | 20 |
| 10 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,265 | 375,552 | 13 |
| 11 | [swiss-ai](https://huggingface.co/swiss-ai) | 2.3% | 146,233 | 6,122,879 | 4 |
| 12 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.3% | 5,964 | 162,202 | 15 |
| 13 | [LumiOpen](https://huggingface.co/LumiOpen) | 2.2% | 12,295 | 456,178 | 12 |
| 14 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.2% | 14,708 | 574,899 | 11 |
| 15 | [ilsp](https://huggingface.co/ilsp) | 2.1% | 6,421 | 206,015 | 14 |
| 16 | [mistralai](https://huggingface.co/mistralai) | 2.0% | 6,113,143 | 303,713,193 | 1 |
| 17 | [TildeAI](https://huggingface.co/TildeAI) | 1.5% | 3,182 | 107,961 | 23 |
| 18 | [PleIAs](https://huggingface.co/PleIAs) | 1.2% | 17,085 | 1,331,083 | 10 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1.0% | 5,243 | 404,775 | 18 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 1.0% | 5,730 | 497,456 | 16 |
| 21 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,395 | 172,164 | 26 |
| 22 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,214 | 702,452 | 21 |
| 23 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 5,012 | 863,185 | 19 |
| 24 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,940 | 664,045 | 22 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 820 | 94,074 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.2% | 2,605 | 1,163,975 | 25 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 3,047 | 2,166,149 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 157 | 727,381 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
