# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-09
- **Generated at:** 2026-12-09T20:19:21Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,252,695 | +48,990 | 62,619,642 | 3.6% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 850,995 | -1,481 | 67,619,843 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 672,654 | +195 | 5,133,869 | 12.9% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 641,399 | +347 | 7,203,671 | 8.8% | 4.68B | 1 |
| 5 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 382,547 | -23,875 | 46,850,859 | 0.8% | 7.24B | 2 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 325,263 | +786 | 33,108,750 | 1.0% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 264,432 | +3,564 | 2,798,078 | 9.1% | 8.92B | 6 |
| 8 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 248,700 | +3,674 | 6,132,760 | 4.0% | 3.85B | 7 |
| 9 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 182,504 | +3,011 | 5,193,096 | 3.4% | 24.01B | 2 |
| 10 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 174,312 | -8,610 | 476,773 | 30.2% | 12.77B | 4 |
| 11 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 135,391 | +8,168 | 8,737,528 | 1.5% | 8.02B | 1 |
| 12 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 113,249 | +1,438 | 5,733,556 | 1.9% | 24.01B | 1 |
| 13 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 95,677 | +71,280 | 109,459 | 45.7% | — | 2 |
| 14 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 93,807 | -11,840 | 4,319,618 | 2.1% | 11.34B | 11 |
| 15 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 86,457 | +601 | 7,803,913 | 1.1% | 23.57B | 2 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 85,461 | +700 | 16,749,567 | 0.5% | 12.25B | 3 |
| 17 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 69,720 | +3,671 | 82,181 | 38.3% | 31.59B | 6 |
| 18 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 35,162 | -118 | 11,322,723 | 0.3% | 140.63B | 2 |
| 19 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 34,850 | +2,919 | 778,747 | 4.0% | 119.40B | 3 |
| 20 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 28,674 | +501 | 4,718,857 | 0.6% | 8.05B | 2 |
| 21 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 27,357 | +416 | 393,877 | 5.5% | 24.01B | 2 |
| 22 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 25,204 | -348 | 755,572 | 2.9% | 7.77B | 5 |
| 23 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 21,905 | -16 | 282,221 | 5.7% | 4.76B | 8 |
| 24 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 21,831 | +260 | 21,843 | 17.9% | 11.17B | 8 |
| 25 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 17,151 | +296 | 1,137,450 | 1.4% | 127.70B | 2 |
| 26 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,004 | +17 | 815,589 | 1.7% | 11.25B | 10 |
| 27 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 14,867 | -225 | 260,308 | 4.1% | — | 1 |
| 28 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,447 | -53 | 4,957,324 | 0.3% | 122.61B | 1 |
| 29 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 13,325 | +775 | 13,329 | 11.8% | 11.17B | 8 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 13,299 | +307 | 759,091 | 1.5% | 8.90B | 5 |
| 31 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 11,946 | +341 | 98,686 | 6.0% | — | 5 |
| 32 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,992 | -268 | 533,789 | 1.6% | 7.24B | 8 |
| 33 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,537 | -112 | 169,668 | 3.5% | 9.15B | 1 |
| 34 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,101 | +226 | 150,619 | 3.6% | — | 2 |
| 35 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,937 | -25 | 5,399,306 | 0.2% | 22.25B | 1 |
| 36 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 8,934 | -206 | 954,220 | 0.8% | 1.66B | 1 |
| 37 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 8,073 | +105 | 72,241 | 4.7% | 1.60B | 10 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,924 | +778 | 29,381 | 6.1% | 3.83B | 5 |
| 39 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,412 | +149 | 1,004,411 | 0.7% | 24.26B | 1 |
| 40 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,228 | -98 | 35,625 | 5.3% | 22.64B | 1 |
| 41 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,897 | -502 | 504,088 | 1.1% | 9.15B | 1 |
| 42 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,088 | -168 | 610,162 | 0.9% | 22.64B | 1 |
| 43 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 6,054 | +224 | 84,525 | 3.3% | 9.09B | 1 |
| 44 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,833 | +41 | 556,739 | 0.9% | 70.60B | 2 |
| 45 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,511 | +9 | 163,881 | 2.1% | 351.6M | 1 |
| 46 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,488 | +23 | 142,941 | 2.3% | 2.89B | 1 |
| 47 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 5,357 | +5 | 49,922 | 3.6% | 13.29B | 3 |
| 48 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,260 | +41 | 811,822 | 0.6% | 23.57B | 2 |
| 49 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 5,172 | -21 | 136,048 | 2.2% | 7.48B | 10 |
| 50 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 5,030 | -94 | 60,526 | 3.1% | 8.03B | 7 |
| 51 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,023 | +538 | 21,045 | 4.1% | 1.51B | 6 |
| 52 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 4,992 | -47 | 124,426 | 2.2% | 8.42B | 7 |
| 53 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,855 | -83 | 145,232 | 2.0% | 7.40B | 3 |
| 54 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,634 | -621 | 157,272 | 1.8% | 2.25B | 7 |
| 55 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 4,594 | +699 | 27,355 | 3.6% | 4.30B | 2 |
| 56 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,399 | -81 | 26,883 | 3.5% | 572.6M | 5 |
| 57 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,360 | +9 | 158,935 | 1.7% | 7.24B | 4 |
| 58 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,306 | +2 | 40,281 | 3.1% | 72.01B | 4 |
| 59 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,275 | +17 | 13,762 | 3.8% | 40.43B | 2 |
| 60 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,915 | -5 | 5,910 | 3.7% | 3.93B | 2 |
| 61 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 3,835 | -357 | 42,060 | 2.7% | 56.7M | 1 |
| 62 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,828 | +31 | 128,240 | 1.7% | 8.54B | 2 |
| 63 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,784 | +47 | 173,629 | 1.4% | 11.17B | 16 |
| 64 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,762 | +9 | 381,874 | 0.8% | 7.24B | 8 |
| 65 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,621 | -49 | 44,430 | 2.5% | 2.61B | 3 |
| 66 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,510 | -371 | 57,213 | 2.2% | 7.77B | 3 |
| 67 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,436 | +29 | 26,030 | 2.7% | 27.43B | 3 |
| 68 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,381 | +37 | 5,050,479 | 0.1% | 122.61B | 1 |
| 69 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,257 | +48 | 23,800 | 2.6% | 12.19B | 2 |
| 70 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,952 | +3 | 99,180 | 1.5% | 2.89B | 1 |
| 71 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,845 | -40 | 72,822 | 1.6% | 14.08B | 1 |
| 72 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,796 | -24 | 105,190 | 1.4% | 30.68B | 1 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,736 | +17 | 91,589 | 1.4% | 2.22B | 1 |
| 74 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,705 | +9 | 97,808 | 1.4% | 8.03B | 10 |
| 75 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,374 | +16 | 159,573 | 0.9% | 23.57B | 2 |
| 76 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,374 | -10 | 421,853 | 0.5% | 353.4M | 1 |
| 77 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,270 | 0 | 403,154 | 0.5% | 3.21B | 1 |
| 78 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,194 | -43 | 418,286 | 0.4% | 1.20B | 1 |
| 79 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,107 | -7 | 3,149 | 2.0% | 9.15B | 2 |
| 80 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,914 | -43 | 82,776 | 1.0% | 7.45B | 1 |
| 81 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,897 | -40 | 110,291 | 0.9% | 7.45B | 1 |
| 82 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,867 | -37 | 53,745 | 1.2% | 9.24B | 4 |
| 83 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,865 | -259 | 455,812 | 0.3% | 40.43B | 1 |
| 84 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,835 | -46 | 360,338 | 0.4% | — | 3 |
| 85 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,764 | -41 | 11,468 | 1.6% | 9.82B | 1 |
| 86 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,741 | -45 | 161,881 | 0.7% | 1.10B | 1 |
| 87 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,731 | -53 | 14,707 | 1.5% | 9.15B | 1 |
| 88 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,718 | -43 | 36,796 | 1.3% | 22.64B | 1 |
| 89 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,707 | +5 | 16,463 | 1.5% | 4.33B | 3 |
| 90 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,694 | -43 | 305,217 | 0.4% | 6.74B | 2 |
| 91 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,685 | -5 | 176,795 | 0.6% | 11.51B | 9 |
| 92 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,679 | -44 | 188,545 | 0.6% | 6.74B | 1 |
| 93 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,648 | -45 | 149,234 | 0.7% | 13.02B | 1 |
| 94 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,595 | -39 | 181,450 | 0.6% | 12.25B | 6 |
| 95 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,536 | +1 | 56,316 | 1.0% | 7.24B | 5 |
| 96 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,454 | +1 | 55,001 | 0.9% | 7.24B | 1 |
| 97 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,265 | -233 | 10,793 | 1.1% | 28.84B | 3 |
| 98 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,245 | +8 | 232,062 | 0.4% | 35.13B | 4 |
| 99 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,215 | +9 | 803,503 | 0.1% | — | 3 |
| 100 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,214 | -11 | 59,918 | 0.8% | 1.35B | 3 |
| 101 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,144 | +27 | 97,766 | 0.6% | 1.35B | 8 |
| 102 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 941 | -9 | 87,545 | 0.5% | 9.15B | 1 |
| 103 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 883 | +1 | 672,194 | 0.1% | 7.45B | 2 |
| 104 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 857 | -7 | 46,006 | 0.6% | 12.19B | 2 |
| 105 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 832 | -8 | 45,569 | 0.6% | 12.25B | 3 |
| 106 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 805 | +7 | 57,619 | 0.5% | 7.55B | 1 |
| 107 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 791 | +67 | 24,814 | 0.6% | 11.17B | 5 |
| 108 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 766 | -13 | 2,406 | 0.7% | 608.3M | 1 |
| 109 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 713 | +21 | 713 | 0.7% | 9.09B | 1 |
| 110 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 671 | +16 | 219,860 | 0.2% | 12.19B | 3 |
| 111 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 671 | +56 | 32,498 | 0.5% | 11.17B | 5 |
| 112 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 649 | +20 | 41,642 | 0.5% | 70.55B | 3 |
| 113 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 593 | -5 | 32,398 | 0.4% | 33.12B | 1 |
| 114 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 573 | +4 | 35,189 | 0.4% | 14.03B | 1 |
| 115 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 547 | -1 | 17,572 | 0.5% | 1.54B | 4 |
| 116 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 546 | -26 | 10,200 | 0.5% | 4.30B | 3 |
| 117 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 514 | +14 | 4,217 | 0.5% | 30.68B | 1 |
| 118 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 450 | -10 | 22,654 | 0.4% | 2.61B | 2 |
| 119 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 426 | +18 | 21,276 | 0.4% | 3.20B | 2 |
| 120 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 422 | -4 | 38,326 | 0.3% | 27.23B | 3 |
| 121 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 413 | 0 | 3,398 | 0.4% | 31.59B | 6 |
| 122 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 411 | +9 | 28,421 | 0.3% | 9.24B | 2 |
| 123 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 403 | -5 | 33,316 | 0.3% | 40.43B | 2 |
| 124 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 383 | -16 | 8,851 | 0.4% | 9.57B | 1 |
| 125 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 382 | +8 | 42,340 | 0.3% | 11.17B | 1 |
| 126 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 380 | +1 | 112,880 | 0.2% | 7.29B | 2 |
| 127 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 378 | -10 | 6,012 | 0.4% | 11.51B | 5 |
| 128 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 352 | +1 | 4,813 | 0.3% | 8.03B | 3 |
| 129 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 346 | +10 | 22,537 | 0.3% | 9.24B | 2 |
| 130 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 324 | -13 | 82,321 | 0.2% | 7.04B | 4 |
| 131 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 315 | +2 | 12,558 | 0.3% | 27.23B | 2 |
| 132 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 309 | +2 | 3,221 | 0.3% | 40.43B | 2 |
| 133 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 284 | -1 | 233,918 | 0.1% | — | 2 |
| 134 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 278 | -8 | 16,970 | 0.2% | 7.29B | 2 |
| 135 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 276 | +2 | 70,871 | 0.2% | 8.03B | 3 |
| 136 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 258 | +4 | 2,992 | 0.3% | 3.02B | 1 |
| 137 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 227 | +2 | 12,962 | 0.2% | 70.55B | 2 |
| 138 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 220 | 0 | 322,531 | 0.1% | 7.24B | 2 |
| 139 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 219 | -1 | 44,912 | 0.2% | 7.70B | 5 |
| 140 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 216 | +4 | 39,678 | 0.2% | 7.48B | 2 |
| 141 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 216 | 0 | 625 | 0.2% | 437.8M | 1 |
| 142 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 210 | +8 | 107,524 | 0.1% | — | 3 |
| 143 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 205 | +7 | 1,964 | 0.2% | — | 1 |
| 144 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 184 | 0 | 5,379 | 0.2% | 437.8M | 1 |
| 145 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 163 | +4 | 28,616 | 0.1% | 46.70B | 6 |
| 146 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 143 | +8 | 1,925 | 0.1% | 852,480 | 2 |
| 147 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 141 | -4 | 29,964 | 0.1% | 1.01B | 1 |
| 148 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 141 | -1 | 319 | 0.1% | 437.8M | 1 |
| 149 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 141 | -1 | 385 | 0.1% | 437.8M | 1 |
| 150 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 135 | 0 | 4,596 | 0.1% | — | 1 |
| 151 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 133 | 0 | 422 | 0.1% | 437.8M | 1 |
| 152 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 132 | +2 | 1,455 | 0.1% | 560.9M | 1 |
| 153 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 127 | +2 | 1,033 | 0.1% | 7.24B | 1 |
| 154 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 126 | +20 | 4,768 | 0.1% | — | 1 |
| 155 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 123 | +9 | 19,849 | 0.1% | 68.98B | 2 |
| 156 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 123 | -5 | 1,494 | 0.1% | 1.62B | 1 |
| 157 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 122 | +5 | 78,727 | 0.1% | — | 1 |
| 158 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 122 | 0 | 7,588 | 0.1% | 31.58B | 6 |
| 159 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 122 | -11 | 214 | 0.1% | 3.89B | 1 |
| 160 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 121 | 0 | 111,767 | 0.1% | 7.54B | 3 |
| 161 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 116 | +5 | 38,847 | 0.1% | 70.55B | 3 |
| 162 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 113 | +2 | 2,973 | 0.1% | 4.02B | 2 |
| 163 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 107 | +7 | 3,121 | 0.1% | 2.06B | 1 |
| 164 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 104 | +5 | 1,237 | 0.1% | 380.0M | 1 |
| 165 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 102 | +4 | 5,185 | 0.1% | 70.55B | 3 |
| 166 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 91 | +2 | 5,601 | 0.1% | — | 1 |
| 167 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 85 | +2 | 1,448 | 0.1% | 9.66B | 1 |
| 168 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 84 | +6 | 2,663 | 0.1% | — | 1 |
| 169 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 79 | 0 | 1,691 | 0.1% | 1.64B | 1 |
| 170 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 75 | +2 | 14,861 | 0.1% | 1.35B | 1 |
| 171 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 70 | -1 | 534 | 0.1% | 9.66B | 1 |
| 172 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 61 | +5 | 938 | 0.1% | — | 1 |
| 173 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 61 | 0 | 1,172 | 0.1% | 3.02B | 1 |
| 174 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 61 | -2 | 131 | 0.1% | 4.33B | 1 |
| 175 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 60 | +12 | 142,028 | 0.0% | 20.92B | 5 |
| 176 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 58 | 0 | 2,136 | 0.1% | 8.90B | 1 |
| 177 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 49 | +2 | 663 | 0.0% | 6.25B | 2 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 48 | 0 | 547,909 | 0.0% | 23.85B | 1 |
| 179 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 42 | +1 | 414 | 0.0% | 12.25B | 1 |
| 180 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 39 | +1 | 3,745 | 0.0% | 8.19B | 1 |
| 181 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 34 | -1 | 1,487 | 0.0% | 8.03B | 1 |
| 182 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 33 | 0 | 235 | 0.0% | 4.55B | 1 |
| 183 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 29 | +3 | 623 | 0.0% | 1.35B | 1 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 26 | -2 | 174 | 0.0% | 7.24B | 1 |
| 185 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 15 | -2 | 306,790 | 0.0% | 1.47B | 4 |
| 186 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 8 | +3 | 6,179 | 0.0% | 12.25B | 3 |
| 187 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 8 | 0 | 1,517 | 0.0% | 31.58B | 2 |
| 188 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 7 | +1 | 893,763 | 0.0% | 186.1M | 4 |
| 189 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 190 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | +3 | 68,909 | 0.0% | 7.11B | 1 |
| 191 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 3 | 0 | 2,175 | 0.0% | 47.00B | 2 |
| 192 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2 | 0 | 59,798 | 0.0% | 39.93B | 2 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,513,937 | 307,064,204 | 27 | 2.1% |
| 2 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 197,800 | 6,650,766 | 14 | 2.9% |
| 3 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 177,922 | 611,581 | 7 | 25.0% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 70,263 | 94,684 | 4 | 36.1% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 69,458 | 6,152,277 | 7 | 1.1% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 64,717 | 2,741,479 | 18 | 2.3% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 40,346 | 1,482,712 | 10 | 2.5% |
| 8 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,823 | 610,258 | 5 | 2.8% |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 17,967 | 586,327 | 13 | 2.6% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 16,796 | 1,337,681 | 6 | 1.2% |
| 11 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,388 | 381,172 | 13 | 2.4% |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 8,895 | 459,436 | 6 | 1.6% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 6,767 | 85,238 | 4 | 3.7% |
| 14 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,797 | 164,991 | 5 | 2.2% |
| 15 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,679 | 17,378 | 2 | 4.8% |
| 16 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,427 | 209,016 | 3 | 1.8% |
| 17 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,068 | 499,660 | 3 | 0.8% |
| 18 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 4,694 | 865,261 | 3 | 0.5% |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 4,293 | 406,593 | 12 | 0.8% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 3,982 | 704,405 | 2 | 0.5% |
| 21 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,529 | 665,555 | 2 | 0.5% |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,310 | 109,407 | 2 | 1.6% |
| 23 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,923 | 2,167,491 | 9 | 0.1% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,462 | 173,168 | 4 | 0.9% |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 1,832 | 1,164,794 | 4 | 0.1% |
| 26 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 706 | 94,456 | 7 | 0.4% |
| 27 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 324 | 82,321 | 2 | 0.2% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 172 | 727,399 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,252,695 | 62,619,642 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 174,312 | 476,773 | 10 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 93,807 | 4,319,618 | 14 |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 69,720 | 82,181 | 17 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 28,674 | 4,718,857 | 20 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 25,204 | 755,572 | 22 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 14,867 | 260,308 | 27 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 6,054 | 84,525 | 43 |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 350M v1.0 | 5,511 | 163,881 | 45 |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 5,357 | 49,922 | 47 |
| 11 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 5,030 | 60,526 | 50 |
| 12 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 4,992 | 124,426 | 52 |
| 13 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 4,594 | 27,355 | 55 |
| 14 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,360 | 158,935 | 57 |
| 15 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,915 | 5,910 | 60 |
| 16 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,762 | 381,874 | 64 |
| 17 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,845 | 72,822 | 71 |
| 18 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,796 | 105,190 | 72 |
| 19 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,705 | 97,808 | 74 |
| 20 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 1,914 | 82,776 | 80 |
| 21 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,835 | 360,338 | 84 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,741 | 161,881 | 86 |
| 23 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,595 | 181,450 | 94 |
| 24 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,215 | 803,503 | 99 |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,214 | 59,918 | 100 |
| 26 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 324 | 82,321 | 130 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 126 | 4,768 | 154 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 121 | 111,767 | 160 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 36.1% | 70,263 | 94,684 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 25.0% | 177,922 | 611,581 | 3 |
| 3 | [domyn](https://huggingface.co/domyn) | 4.8% | 5,679 | 17,378 | 15 |
| 4 | [openeurollm](https://huggingface.co/openeurollm) | 3.7% | 6,767 | 85,238 | 13 |
| 5 | [speakleash](https://huggingface.co/speakleash) | 2.9% | 197,800 | 6,650,766 | 2 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,823 | 610,258 | 8 |
| 7 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.6% | 17,967 | 586,327 | 9 |
| 8 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.5% | 40,346 | 1,482,712 | 7 |
| 9 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,388 | 381,172 | 11 |
| 10 | [utter-project](https://huggingface.co/utter-project) | 2.3% | 64,717 | 2,741,479 | 6 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,797 | 164,991 | 14 |
| 12 | [mistralai](https://huggingface.co/mistralai) | 2.1% | 6,513,937 | 307,064,204 | 1 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.8% | 5,427 | 209,016 | 16 |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.6% | 8,895 | 459,436 | 12 |
| 15 | [TildeAI](https://huggingface.co/TildeAI) | 1.6% | 3,310 | 109,407 | 22 |
| 16 | [PleIAs](https://huggingface.co/PleIAs) | 1.2% | 16,796 | 1,337,681 | 10 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.1% | 69,458 | 6,152,277 | 5 |
| 18 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,462 | 173,168 | 24 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.8% | 4,293 | 406,593 | 19 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.8% | 5,068 | 499,660 | 17 |
| 21 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 3,982 | 704,405 | 20 |
| 22 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 4,694 | 865,261 | 18 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,529 | 665,555 | 21 |
| 24 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 706 | 94,456 | 26 |
| 25 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0.2% | 324 | 82,321 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.1% | 1,832 | 1,164,794 | 25 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,923 | 2,167,491 | 23 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 172 | 727,399 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
