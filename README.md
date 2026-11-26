# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-11-26
- **Generated at:** 2026-11-26T16:38:52Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,081,524 | +613 | 61,419,324 | 3.4% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 918,175 | -16,276 | 67,286,243 | 1.4% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 665,370 | -7,424 | 4,825,816 | 13.5% | 13.95B | 6 |
| 4 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 500,331 | -29,945 | 46,728,637 | 1.1% | 7.24B | 2 |
| 5 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 346,485 | +19,303 | 6,867,902 | 5.0% | 4.68B | 1 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 332,238 | -1,117 | 32,971,483 | 1.0% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 258,739 | -12,855 | 2,664,560 | 9.4% | 8.92B | 6 |
| 8 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 220,739 | -2,602 | 400,349 | 44.1% | 12.77B | 4 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 219,066 | +1,996 | 6,013,233 | 3.6% | 3.85B | 7 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 168,743 | +3,281 | 5,109,141 | 3.2% | 24.01B | 2 |
| 11 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 134,848 | -745 | 4,309,149 | 3.1% | 11.34B | 11 |
| 12 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 110,693 | +240 | 5,694,788 | 1.9% | 24.01B | 1 |
| 13 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 102,236 | -1,549 | 4,707,620 | 2.1% | 8.05B | 2 |
| 14 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 97,738 | -3,856 | 16,716,319 | 0.6% | 12.25B | 3 |
| 15 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 94,407 | -1,386 | 7,762,301 | 1.2% | 23.57B | 2 |
| 16 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 63,956 | +579 | 8,627,091 | 0.7% | 8.02B | 1 |
| 17 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 48,366 | 0 | 74,927 | 27.6% | 78.10B | 4 |
| 18 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 40,531 | -888 | 11,313,184 | 0.4% | 140.63B | 2 |
| 19 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 32,411 | -977 | 745,820 | 3.8% | 7.77B | 5 |
| 20 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 29,975 | -5,466 | 760,897 | 3.5% | 119.40B | 3 |
| 21 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 25,089 | 0 | 25,235 | 20.0% | — | 2 |
| 22 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 20,942 | +227 | 277,288 | 5.6% | 4.76B | 8 |
| 23 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 20,683 | 0 | 32,834 | 15.6% | 31.59B | 6 |
| 24 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 20,302 | +519 | 380,639 | 4.2% | 24.01B | 2 |
| 25 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 17,134 | -61 | 808,377 | 1.9% | 11.25B | 10 |
| 26 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 16,266 | +102 | 255,863 | 4.6% | — | 1 |
| 27 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 16,227 | -2,254 | 809,538 | 1.8% | 23.57B | 2 |
| 28 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,787 | +105 | 4,950,935 | 0.3% | 122.61B | 1 |
| 29 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,499 | -113 | 1,128,583 | 1.2% | 127.70B | 2 |
| 30 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 13,587 | 0 | 13,587 | 12.0% | 11.17B | 8 |
| 31 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 13,143 | 0 | 753,307 | 1.5% | 8.90B | 5 |
| 32 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 12,083 | -1,346 | 951,422 | 1.1% | 1.66B | 1 |
| 33 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 11,119 | -230 | 502,975 | 1.8% | 9.15B | 1 |
| 34 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,706 | +58 | 529,527 | 1.7% | 7.24B | 8 |
| 35 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,564 | +171 | 92,887 | 5.0% | — | 5 |
| 36 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,425 | -57 | 5,395,237 | 0.2% | 22.25B | 1 |
| 37 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,500 | +1 | 146,730 | 3.4% | — | 2 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,386 | -3 | 26,020 | 5.9% | 3.83B | 5 |
| 39 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,365 | +51 | 164,808 | 2.8% | 9.15B | 1 |
| 40 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 7,073 | +139 | 59,290 | 4.4% | 8.03B | 7 |
| 41 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,836 | -11 | 1,001,214 | 0.6% | 24.26B | 1 |
| 42 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,750 | -35 | 607,940 | 1.0% | 22.64B | 1 |
| 43 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,385 | +68 | 32,279 | 4.8% | 22.64B | 1 |
| 44 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,280 | +15 | 19,202 | 5.3% | 1.51B | 6 |
| 45 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 6,194 | +146 | 67,748 | 3.7% | 1.60B | 9 |
| 46 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 6,050 | -5 | 121,798 | 2.7% | 8.42B | 7 |
| 47 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,810 | +35 | 140,483 | 2.4% | 2.89B | 1 |
| 48 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,638 | -68 | 554,350 | 0.9% | 70.60B | 2 |
| 49 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,630 | -19 | 161,436 | 2.2% | 351.6M | 1 |
| 50 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,259 | +16 | 25,800 | 4.2% | 572.6M | 5 |
| 51 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,980 | -1,018 | 155,282 | 2.0% | 2.25B | 7 |
| 52 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,863 | -79 | 40,735 | 3.5% | 56.7M | 1 |
| 53 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,702 | 0 | 37,705 | 3.4% | 72.01B | 4 |
| 54 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,658 | 0 | 47,179 | 3.2% | 13.29B | 3 |
| 55 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,414 | +121 | 142,841 | 1.8% | 7.40B | 3 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,412 | -11 | 156,985 | 1.7% | 7.24B | 4 |
| 57 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,054 | 0 | 13,019 | 3.6% | 40.43B | 2 |
| 58 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,043 | -13 | 126,499 | 1.8% | 8.54B | 2 |
| 59 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,031 | +23 | 133,156 | 1.7% | 7.48B | 10 |
| 60 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,969 | -52 | 380,159 | 0.8% | 7.24B | 8 |
| 61 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,824 | +3 | 56,125 | 2.4% | 7.77B | 3 |
| 62 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,721 | +13 | 42,895 | 2.6% | 2.61B | 3 |
| 63 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,618 | +70 | 14,112 | 3.2% | 9.15B | 1 |
| 64 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,614 | 0 | 4,362 | 3.5% | 3.93B | 2 |
| 65 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 3,489 | 0 | 79,619 | 1.9% | 9.09B | 1 |
| 66 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,396 | -41 | 5,048,997 | 0.1% | 122.61B | 1 |
| 67 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,347 | -43 | 23,455 | 2.7% | 27.43B | 3 |
| 68 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 3,169 | -6 | 97,884 | 1.6% | 2.89B | 1 |
| 69 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 2,928 | -36 | 171,551 | 1.1% | 11.17B | 16 |
| 70 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,888 | +57 | 96,742 | 1.5% | 8.03B | 10 |
| 71 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,860 | 0 | 22,217 | 2.3% | 12.19B | 2 |
| 72 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,818 | -8 | 71,503 | 1.6% | 14.08B | 1 |
| 73 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,802 | +9 | 87,345 | 1.5% | 9.15B | 1 |
| 74 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,754 | -6 | 90,365 | 1.4% | 2.22B | 1 |
| 75 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,664 | +15 | 104,090 | 1.3% | 30.68B | 1 |
| 76 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,412 | +96 | 421,267 | 0.5% | 353.4M | 1 |
| 77 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,268 | +99 | 402,652 | 0.5% | 3.21B | 1 |
| 78 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,256 | +103 | 417,794 | 0.4% | 1.20B | 1 |
| 79 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,244 | -203 | 24,296 | 1.8% | 4.30B | 2 |
| 80 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,104 | +27 | 455,341 | 0.4% | 40.43B | 1 |
| 81 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,080 | -11 | 81,992 | 1.1% | 7.45B | 1 |
| 82 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 2,075 | -21 | 53,066 | 1.4% | 9.24B | 4 |
| 83 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 2,041 | -3 | 359,626 | 0.4% | — | 3 |
| 84 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,987 | -7 | 161,169 | 0.8% | 1.10B | 1 |
| 85 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,986 | -6 | 109,512 | 0.9% | 7.45B | 1 |
| 86 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,898 | -4 | 187,882 | 0.7% | 6.74B | 1 |
| 87 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,893 | -3 | 304,557 | 0.5% | 6.74B | 2 |
| 88 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,882 | -4 | 36,119 | 1.4% | 22.64B | 1 |
| 89 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,831 | -3 | 148,591 | 0.7% | 13.02B | 1 |
| 90 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,820 | 0 | 10,870 | 1.6% | 9.82B | 1 |
| 91 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,811 | +5 | 180,832 | 0.6% | 12.25B | 6 |
| 92 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,722 | -71 | 231,531 | 0.5% | 35.13B | 4 |
| 93 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,550 | +1 | 55,632 | 1.0% | 7.24B | 5 |
| 94 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 1,486 | -44 | 158,223 | 0.6% | 23.57B | 2 |
| 95 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,474 | +3 | 54,347 | 1.0% | 7.24B | 1 |
| 96 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,428 | -18 | 803,013 | 0.2% | — | 3 |
| 97 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,308 | 0 | 2,190 | 1.3% | 9.15B | 2 |
| 98 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,252 | +13 | 59,500 | 0.8% | 1.35B | 3 |
| 99 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,178 | -3 | 45,235 | 0.8% | 12.25B | 3 |
| 100 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,171 | -7 | 175,799 | 0.4% | 11.51B | 9 |
| 101 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,169 | -46 | 41,379 | 0.8% | 70.55B | 3 |
| 102 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,083 | +40 | 97,326 | 0.5% | 1.35B | 8 |
| 103 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,073 | +20 | 15,532 | 0.9% | 4.33B | 3 |
| 104 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,029 | +8 | 57,278 | 0.7% | 7.55B | 1 |
| 105 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 937 | -9 | 10,031 | 0.9% | 4.30B | 3 |
| 106 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 925 | -4 | 671,843 | 0.1% | 7.45B | 2 |
| 107 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 903 | +24 | 219,544 | 0.3% | 12.19B | 3 |
| 108 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 847 | 0 | 2,059 | 0.8% | 608.3M | 1 |
| 109 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 830 | -4 | 45,621 | 0.6% | 12.19B | 2 |
| 110 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 772 | +1 | 24,444 | 0.6% | 11.17B | 5 |
| 111 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 698 | -41 | 233,794 | 0.2% | — | 2 |
| 112 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 694 | -2 | 32,123 | 0.5% | 33.12B | 1 |
| 113 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 659 | -4 | 8,723 | 0.6% | 9.57B | 1 |
| 114 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 653 | 0 | 9,704 | 0.6% | 28.84B | 3 |
| 115 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 649 | -1 | 21,090 | 0.5% | 3.20B | 2 |
| 116 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 644 | -7 | 32,187 | 0.5% | 11.17B | 5 |
| 117 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 639 | -32 | 82,227 | 0.4% | 7.04B | 4 |
| 118 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 635 | -1 | 34,944 | 0.5% | 14.03B | 1 |
| 119 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 610 | -78 | 112,678 | 0.3% | 7.29B | 2 |
| 120 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 603 | -9 | 17,322 | 0.5% | 1.54B | 4 |
| 121 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 567 | -7 | 28,155 | 0.4% | 9.24B | 2 |
| 122 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 530 | -3 | 3,990 | 0.5% | 30.68B | 1 |
| 123 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 522 | -4 | 1,834 | 0.5% | 852,480 | 2 |
| 124 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 475 | 0 | 3,312 | 0.5% | 31.59B | 6 |
| 125 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 469 | 0 | 469 | 0.5% | 9.09B | 1 |
| 126 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 420 | -10 | 22,340 | 0.3% | 9.24B | 2 |
| 127 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 411 | +11 | 4,669 | 0.4% | 8.03B | 3 |
| 128 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 406 | 0 | 38,203 | 0.3% | 27.23B | 3 |
| 129 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 403 | -6 | 5,887 | 0.4% | 11.51B | 5 |
| 130 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 390 | 0 | 390 | 0.4% | 9.09B | 1 |
| 131 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 355 | -1 | 12,383 | 0.3% | 27.23B | 2 |
| 132 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 354 | +8 | 22,407 | 0.3% | 2.61B | 2 |
| 133 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 343 | +2 | 70,780 | 0.2% | 8.03B | 3 |
| 134 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 258 | -6 | 107,439 | 0.1% | — | 3 |
| 135 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 240 | +7 | 42,099 | 0.2% | 11.17B | 1 |
| 136 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 233 | -3 | 1,438 | 0.2% | 1.62B | 1 |
| 137 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 223 | -1 | 33,061 | 0.2% | 40.43B | 2 |
| 138 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 210 | -2 | 29,929 | 0.2% | 1.01B | 1 |
| 139 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 202 | +4 | 16,792 | 0.2% | 7.29B | 2 |
| 140 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 198 | +5 | 39,569 | 0.1% | 7.48B | 2 |
| 141 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 197 | +4 | 322,414 | 0.0% | 7.24B | 2 |
| 142 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 186 | +13 | 44,805 | 0.1% | 7.70B | 5 |
| 143 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 169 | +1 | 28,557 | 0.1% | 46.70B | 6 |
| 144 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 158 | -1 | 2,825 | 0.2% | 3.02B | 1 |
| 145 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 157 | 0 | 209 | 0.2% | 4.55B | 1 |
| 146 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 156 | 0 | 19,805 | 0.1% | 68.98B | 2 |
| 147 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 149 | 0 | 170 | 0.1% | 3.89B | 1 |
| 148 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 148 | +4 | 2,914 | 0.1% | 4.02B | 2 |
| 149 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 141 | 0 | 1,657 | 0.1% | 1.64B | 1 |
| 150 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 140 | -6 | 78,669 | 0.1% | — | 1 |
| 151 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 139 | +1 | 12,836 | 0.1% | 70.55B | 2 |
| 152 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 137 | +1 | 4,520 | 0.1% | — | 1 |
| 153 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 132 | 0 | 306,790 | 0.0% | 1.47B | 4 |
| 154 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 128 | +5 | 5,276 | 0.1% | 437.8M | 1 |
| 155 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 126 | 0 | 2,988 | 0.1% | 40.43B | 2 |
| 156 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 117 | +7 | 1,869 | 0.1% | — | 1 |
| 157 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 110 | -1 | 111,754 | 0.1% | 7.54B | 3 |
| 158 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 108 | -4 | 2,638 | 0.1% | — | 1 |
| 159 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 104 | -1 | 38,811 | 0.1% | 70.55B | 3 |
| 160 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 104 | 0 | 7,539 | 0.1% | 31.59B | 6 |
| 161 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 100 | +1 | 1,426 | 0.1% | 9.66B | 1 |
| 162 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 99 | +4 | 499 | 0.1% | 437.8M | 1 |
| 163 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 98 | +1 | 3,079 | 0.1% | 2.06B | 1 |
| 164 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 98 | +5 | 5,142 | 0.1% | 70.55B | 3 |
| 165 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 89 | +3 | 1,178 | 0.1% | 380.0M | 1 |
| 166 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 85 | -3 | 2,116 | 0.1% | 8.90B | 1 |
| 167 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 84 | -4 | 5,562 | 0.1% | — | 1 |
| 168 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 82 | -2 | 14,832 | 0.1% | 1.35B | 1 |
| 169 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 77 | 0 | 234 | 0.1% | 437.8M | 1 |
| 170 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 77 | +2 | 297 | 0.1% | 437.8M | 1 |
| 171 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 72 | -1 | 4,687 | 0.1% | — | 1 |
| 172 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 72 | 0 | 127 | 0.1% | 4.33B | 1 |
| 173 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 66 | 0 | 511 | 0.1% | 9.66B | 1 |
| 174 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 60 | +2 | 334 | 0.1% | 437.8M | 1 |
| 175 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 56 | +7 | 649 | 0.1% | 6.25B | 2 |
| 176 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 52 | +2 | 905 | 0.1% | — | 1 |
| 177 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 46 | +3 | 1,351 | 0.0% | 560.9M | 1 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 45 | +2 | 547,906 | 0.0% | 23.85B | 1 |
| 179 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 44 | +5 | 943 | 0.0% | 7.24B | 1 |
| 180 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 42 | 0 | 3,730 | 0.0% | 8.19B | 1 |
| 181 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 42 | -1 | 1,140 | 0.0% | 3.02B | 1 |
| 182 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 41 | 0 | 68 | 0.0% | 9.10B | 1 |
| 183 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 35 | +2 | 1,479 | 0.0% | 8.03B | 1 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 33 | +1 | 164 | 0.0% | 7.24B | 1 |
| 185 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 29 | 0 | 613 | 0.0% | 1.35B | 1 |
| 186 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 29 | +2 | 395 | 0.0% | 12.25B | 1 |
| 187 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 26 | 0 | 141,987 | 0.0% | 20.92B | 5 |
| 188 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 8 | 0 | 893,762 | 0.0% | 186.1M | 4 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,058,219 | 303,903,657 | 27 | 2.0% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 225,111 | 533,733 | 7 | 35.5% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 213,600 | 6,590,799 | 13 | 3.2% |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 144,644 | 6,124,004 | 7 | 2.3% |
| 5 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 74,530 | 2,718,290 | 18 | 2.6% |
| 6 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 49,005 | 157,154 | 2 | 19.1% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 47,905 | 1,468,131 | 10 | 3.1% |
| 8 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 21,268 | 45,194 | 4 | 14.6% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 20,107 | 601,188 | 5 | 2.9% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 17,304 | 1,331,686 | 6 | 1.2% |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | BG | 14,418 | 575,124 | 13 | 2.1% |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 12,322 | 456,545 | 6 | 2.2% |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,273 | 375,925 | 13 | 2.4% |
| 14 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,434 | 206,172 | 3 | 2.1% |
| 15 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,950 | 162,374 | 5 | 2.3% |
| 16 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,716 | 497,642 | 3 | 1.0% |
| 17 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,434 | 15,232 | 2 | 4.7% |
| 18 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 5,259 | 404,943 | 12 | 1.0% |
| 19 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 4,991 | 863,347 | 3 | 0.5% |
| 20 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 4,389 | 80,546 | 4 | 2.4% |
| 21 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,166 | 702,573 | 2 | 0.5% |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,934 | 664,183 | 2 | 0.5% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,194 | 108,080 | 2 | 1.5% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 3,109 | 2,166,290 | 9 | 0.1% |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 2,540 | 1,164,051 | 4 | 0.2% |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,446 | 172,271 | 4 | 0.9% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 811 | 94,096 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 158 | 727,383 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,081,524 | 61,419,324 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 220,739 | 400,349 | 8 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 134,848 | 4,309,149 | 11 |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 102,236 | 4,707,620 | 13 |
| 5 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Kolibri-1 | 48,366 | 74,927 | 17 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 32,411 | 745,820 | 19 |
| 7 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 20,683 | 32,834 | 23 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 16,266 | 255,863 | 26 |
| 9 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 7,073 | 59,290 | 40 |
| 10 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 6,050 | 121,798 | 46 |
| 11 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,810 | 140,483 | 47 |
| 12 | [PleIAs](https://huggingface.co/PleIAs) | Monad | 4,863 | 40,735 | 52 |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,412 | 156,985 | 56 |
| 14 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,969 | 380,159 | 60 |
| 15 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,614 | 4,362 | 64 |
| 16 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 3,489 | 79,619 | 65 |
| 17 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | BgGPT Gemma 3 27B | 3,347 | 23,455 | 67 |
| 18 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,888 | 96,742 | 70 |
| 19 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,818 | 71,503 | 72 |
| 20 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,664 | 104,090 | 75 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 2,080 | 81,992 | 81 |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 2,041 | 359,626 | 83 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,987 | 161,169 | 84 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,811 | 180,832 | 91 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,428 | 803,013 | 96 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,252 | 59,500 | 98 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 233 | 1,438 | 136 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 110 | 111,754 | 157 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [cjvt](https://huggingface.co/cjvt) | 35.5% | 225,111 | 533,733 | 2 |
| 2 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 19.1% | 49,005 | 157,154 | 6 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 14.6% | 21,268 | 45,194 | 8 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.7% | 5,434 | 15,232 | 17 |
| 5 | [speakleash](https://huggingface.co/speakleash) | 3.2% | 213,600 | 6,590,799 | 3 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | 3.1% | 47,905 | 1,468,131 | 7 |
| 7 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.9% | 20,107 | 601,188 | 9 |
| 8 | [utter-project](https://huggingface.co/utter-project) | 2.6% | 74,530 | 2,718,290 | 5 |
| 9 | [openeurollm](https://huggingface.co/openeurollm) | 2.4% | 4,389 | 80,546 | 20 |
| 10 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,273 | 375,925 | 13 |
| 11 | [swiss-ai](https://huggingface.co/swiss-ai) | 2.3% | 144,644 | 6,124,004 | 4 |
| 12 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.3% | 5,950 | 162,374 | 15 |
| 13 | [LumiOpen](https://huggingface.co/LumiOpen) | 2.2% | 12,322 | 456,545 | 12 |
| 14 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.1% | 14,418 | 575,124 | 11 |
| 15 | [ilsp](https://huggingface.co/ilsp) | 2.1% | 6,434 | 206,172 | 14 |
| 16 | [mistralai](https://huggingface.co/mistralai) | 2.0% | 6,058,219 | 303,903,657 | 1 |
| 17 | [TildeAI](https://huggingface.co/TildeAI) | 1.5% | 3,194 | 108,080 | 23 |
| 18 | [PleIAs](https://huggingface.co/PleIAs) | 1.2% | 17,304 | 1,331,686 | 10 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1.0% | 5,259 | 404,943 | 18 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 1.0% | 5,716 | 497,642 | 16 |
| 21 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,446 | 172,271 | 26 |
| 22 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,166 | 702,573 | 21 |
| 23 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 4,991 | 863,347 | 19 |
| 24 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,934 | 664,183 | 22 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 811 | 94,096 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.2% | 2,540 | 1,164,051 | 25 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 3,109 | 2,166,290 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 158 | 727,383 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
