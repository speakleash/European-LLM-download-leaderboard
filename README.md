# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-20
- **Generated at:** 2026-12-20T11:52:21Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,436,207 | -18,510 | 63,551,544 | 3.8% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 842,918 | -1,602 | 67,976,059 | 1.2% | 7.24B | 1 |
| 3 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 691,789 | +2,772 | 714,265 | 85.0% | — | 2 |
| 4 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 670,705 | -11,077 | 5,356,386 | 12.3% | 13.95B | 6 |
| 5 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 522,902 | -21,696 | 7,237,282 | 7.1% | 4.68B | 1 |
| 6 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 358,061 | -14,278 | 46,984,172 | 0.8% | 7.24B | 2 |
| 7 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 305,058 | -2,049 | 33,220,773 | 0.9% | 46.70B | 2 |
| 8 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 275,524 | -736 | 2,893,474 | 9.2% | 8.92B | 6 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 261,876 | +740 | 6,232,073 | 4.1% | 3.85B | 7 |
| 10 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 236,113 | +7,956 | 8,856,094 | 2.6% | 8.02B | 1 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 193,002 | -4,988 | 5,273,068 | 3.6% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 158,741 | -1,336 | 515,052 | 25.8% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 103,817 | -112 | 121,800 | 46.8% | 31.59B | 6 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 84,386 | -2,567 | 7,832,945 | 1.1% | 23.57B | 2 |
| 15 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 83,571 | -221 | 5,765,770 | 1.4% | 24.01B | 1 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 80,996 | -1,499 | 16,784,773 | 0.5% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 49,419 | +23 | 806,373 | 5.5% | 119.40B | 3 |
| 18 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 37,259 | +635 | 37,308 | 27.1% | 11.17B | 8 |
| 19 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 30,845 | -626 | 4,337,086 | 0.7% | 11.34B | 11 |
| 20 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 28,865 | -280 | 404,433 | 5.7% | 24.01B | 2 |
| 21 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 27,887 | -1,629 | 11,335,299 | 0.2% | 140.63B | 2 |
| 22 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 24,429 | -286 | 4,727,873 | 0.5% | 8.05B | 2 |
| 23 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 23,618 | +172 | 288,313 | 6.1% | 4.76B | 8 |
| 24 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 18,909 | -1,362 | 760,857 | 2.2% | 7.77B | 5 |
| 25 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 18,594 | +6 | 1,144,566 | 1.5% | 127.70B | 2 |
| 26 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,604 | -22 | 821,519 | 1.7% | 11.25B | 10 |
| 27 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,042 | -248 | 24,579 | 12.1% | 11.17B | 8 |
| 28 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,422 | +7 | 4,962,171 | 0.3% | 122.61B | 1 |
| 29 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,058 | -388 | 104,033 | 6.4% | — | 5 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 11,029 | +114 | 762,714 | 1.3% | 8.90B | 5 |
| 31 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 10,428 | -262 | 262,360 | 2.9% | — | 1 |
| 32 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,585 | -987 | 173,610 | 3.5% | 9.15B | 1 |
| 33 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,560 | +433 | 75,748 | 5.4% | 1.60B | 10 |
| 34 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,355 | -249 | 154,787 | 3.7% | — | 2 |
| 35 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 9,349 | +45 | 88,786 | 5.0% | 9.09B | 1 |
| 36 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,342 | -108 | 5,402,025 | 0.2% | 22.25B | 1 |
| 37 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 8,093 | +299 | 162,755 | 3.1% | 2.25B | 7 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,672 | -48 | 32,693 | 5.8% | 3.83B | 5 |
| 39 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 7,180 | -243 | 534,888 | 1.1% | 7.24B | 8 |
| 40 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,511 | -70 | 138,892 | 2.7% | 7.48B | 10 |
| 41 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,404 | -12 | 1,006,740 | 0.6% | 24.26B | 1 |
| 42 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,557 | +4 | 145,071 | 2.3% | 2.89B | 1 |
| 43 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,426 | +7 | 165,947 | 2.0% | 351.6M | 1 |
| 44 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,300 | +53 | 29,117 | 4.1% | 4.30B | 2 |
| 45 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,276 | -66 | 813,783 | 0.6% | 23.57B | 2 |
| 46 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,217 | -151 | 558,642 | 0.8% | 70.60B | 2 |
| 47 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,160 | +70 | 126,337 | 2.3% | 8.42B | 7 |
| 48 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,153 | +106 | 146,974 | 2.1% | 7.40B | 3 |
| 49 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,030 | -267 | 954,897 | 0.5% | 1.66B | 1 |
| 50 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,027 | -400 | 35,831 | 3.7% | 22.64B | 1 |
| 51 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,889 | +28 | 175,898 | 1.8% | 11.17B | 16 |
| 52 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,824 | -38 | 113,998 | 2.3% | 7.45B | 1 |
| 53 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,785 | +79 | 23,254 | 3.9% | 1.51B | 6 |
| 54 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 4,464 | +5 | 807,293 | 0.5% | — | 3 |
| 55 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,418 | -7 | 160,641 | 1.7% | 7.24B | 4 |
| 56 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 4,341 | +9 | 86,534 | 2.3% | 7.04B | 4 |
| 57 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,312 | -175 | 610,796 | 0.6% | 22.64B | 1 |
| 58 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,239 | -11 | 50,958 | 2.8% | 13.29B | 3 |
| 59 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,839 | -2 | 129,717 | 1.7% | 8.54B | 2 |
| 60 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,797 | +24 | 41,347 | 2.7% | 72.01B | 4 |
| 61 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,766 | +12 | 675,475 | 0.5% | 7.45B | 2 |
| 62 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,678 | +17 | 383,268 | 0.8% | 7.24B | 8 |
| 63 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,401 | -43 | 85,062 | 1.8% | 7.45B | 1 |
| 64 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,324 | -22 | 5,051,796 | 0.1% | 122.61B | 1 |
| 65 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,317 | +18 | 26,345 | 2.6% | 27.43B | 3 |
| 66 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,276 | -417 | 504,622 | 0.5% | 9.15B | 1 |
| 67 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,255 | -44 | 7,229 | 3.0% | 3.93B | 2 |
| 68 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 3,130 | +21 | 61,738 | 1.9% | 8.03B | 7 |
| 69 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,004 | -24 | 45,201 | 2.1% | 2.61B | 3 |
| 70 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,878 | -3 | 100,253 | 1.4% | 2.89B | 1 |
| 71 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,839 | -2 | 73,869 | 1.6% | 14.08B | 1 |
| 72 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,832 | -58 | 43,026 | 2.0% | 56.7M | 1 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,780 | -6 | 92,678 | 1.4% | 2.22B | 1 |
| 74 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,731 | -40 | 24,457 | 2.2% | 12.19B | 2 |
| 75 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,415 | -58 | 160,105 | 0.9% | 23.57B | 2 |
| 76 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 2,401 | -53 | 27,522 | 1.9% | 572.6M | 5 |
| 77 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,221 | +85 | 98,629 | 1.1% | 8.03B | 10 |
| 78 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,220 | -35 | 57,989 | 1.4% | 7.77B | 3 |
| 79 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,171 | -42 | 105,507 | 1.1% | 30.68B | 1 |
| 80 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,999 | -65 | 422,739 | 0.4% | 353.4M | 1 |
| 81 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,845 | -112 | 3,592 | 1.8% | 9.15B | 2 |
| 82 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,831 | +38 | 11,481 | 1.6% | 28.84B | 3 |
| 83 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,780 | -28 | 177,414 | 0.6% | 11.51B | 9 |
| 84 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,718 | -7 | 17,121 | 1.5% | 4.33B | 3 |
| 85 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,701 | +216 | 221,140 | 0.5% | 12.19B | 3 |
| 86 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,651 | -75 | 418,956 | 0.3% | 1.20B | 1 |
| 87 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,625 | -10 | 47,113 | 1.1% | 12.19B | 2 |
| 88 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,598 | -84 | 403,752 | 0.3% | 3.21B | 1 |
| 89 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,553 | +21 | 12,207 | 1.4% | 9.82B | 1 |
| 90 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,517 | -8 | 56,876 | 1.0% | 7.24B | 5 |
| 91 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,435 | -3 | 55,526 | 0.9% | 7.24B | 1 |
| 92 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,293 | +21 | 14,139 | 1.1% | 40.43B | 2 |
| 93 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,270 | -109 | 53,988 | 0.8% | 9.24B | 4 |
| 94 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,250 | +24 | 232,580 | 0.4% | 35.13B | 4 |
| 95 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,226 | +29 | 98,205 | 0.6% | 1.35B | 8 |
| 96 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,218 | -49 | 360,509 | 0.3% | — | 3 |
| 97 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,211 | -66 | 60,432 | 0.8% | 1.35B | 3 |
| 98 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,209 | -48 | 162,066 | 0.5% | 1.10B | 1 |
| 99 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,166 | -43 | 36,967 | 0.9% | 22.64B | 1 |
| 100 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,142 | +8 | 456,244 | 0.2% | 40.43B | 1 |
| 101 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,138 | -48 | 188,714 | 0.4% | 6.74B | 1 |
| 102 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,136 | +13 | 2,945 | 1.1% | 852,480 | 2 |
| 103 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,122 | +9 | 25,456 | 0.9% | 11.17B | 5 |
| 104 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,118 | -46 | 305,364 | 0.3% | 6.74B | 2 |
| 105 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,085 | -45 | 149,376 | 0.4% | 13.02B | 1 |
| 106 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,080 | -1 | 33,148 | 0.8% | 11.17B | 5 |
| 107 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,027 | -49 | 181,546 | 0.4% | 12.25B | 6 |
| 108 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,023 | -151 | 14,891 | 0.9% | 9.15B | 1 |
| 109 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 964 | +113 | 58,126 | 0.6% | 7.55B | 1 |
| 110 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 900 | -2 | 29,002 | 0.7% | 9.24B | 2 |
| 111 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 885 | -1 | 45,953 | 0.6% | 12.25B | 3 |
| 112 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 880 | 0 | 23,186 | 0.7% | 9.24B | 2 |
| 113 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 808 | -5 | 6,655 | 0.8% | 11.51B | 5 |
| 114 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 791 | +23 | 2,718 | 0.8% | 608.3M | 1 |
| 115 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 776 | +35 | 23,116 | 0.6% | 2.61B | 2 |
| 116 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 605 | +6 | 12,939 | 0.5% | 27.23B | 2 |
| 117 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 600 | +5 | 32,635 | 0.5% | 33.12B | 1 |
| 118 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 572 | -8 | 21,596 | 0.5% | 3.20B | 2 |
| 119 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 550 | -3 | 41,828 | 0.4% | 70.55B | 3 |
| 120 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 547 | 0 | 35,407 | 0.4% | 14.03B | 1 |
| 121 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 536 | -80 | 87,812 | 0.3% | 9.15B | 1 |
| 122 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 518 | -1 | 33,534 | 0.4% | 40.43B | 2 |
| 123 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 518 | -1 | 4,414 | 0.5% | 30.68B | 1 |
| 124 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 501 | -3 | 3,394 | 0.5% | 4.02B | 2 |
| 125 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 470 | +5 | 17,712 | 0.4% | 1.54B | 4 |
| 126 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 456 | 0 | 39,965 | 0.3% | 7.48B | 2 |
| 127 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 442 | 0 | 3,435 | 0.4% | 31.59B | 6 |
| 128 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 422 | -5 | 875 | 0.4% | 9.09B | 1 |
| 129 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 403 | -2 | 3,381 | 0.4% | 40.43B | 2 |
| 130 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 402 | -1 | 42,451 | 0.3% | 11.17B | 1 |
| 131 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 401 | -8 | 9,053 | 0.4% | 9.57B | 1 |
| 132 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 384 | -1 | 113,017 | 0.2% | 7.29B | 2 |
| 133 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 383 | -10 | 10,307 | 0.3% | 4.30B | 3 |
| 134 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 359 | 0 | 45,107 | 0.2% | 7.70B | 5 |
| 135 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 300 | +3 | 17,048 | 0.3% | 7.29B | 2 |
| 136 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 300 | +1 | 234,052 | 0.1% | — | 2 |
| 137 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 270 | +3 | 70,997 | 0.2% | 8.03B | 3 |
| 138 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 264 | -2 | 107,673 | 0.1% | — | 3 |
| 139 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 261 | -5 | 4,864 | 0.2% | 8.03B | 3 |
| 140 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 258 | 0 | 13,062 | 0.2% | 70.55B | 2 |
| 141 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 240 | -20 | 38,372 | 0.2% | 27.23B | 3 |
| 142 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 230 | -1 | 3,026 | 0.2% | 3.02B | 1 |
| 143 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 220 | -2 | 2,067 | 0.2% | — | 1 |
| 144 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 213 | +1 | 322,611 | 0.1% | 7.24B | 2 |
| 145 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 177 | +3 | 19,965 | 0.1% | 68.98B | 2 |
| 146 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 174 | +71 | 28,710 | 0.1% | 46.70B | 6 |
| 147 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 160 | -3 | 640 | 0.2% | 437.8M | 1 |
| 148 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 160 | -1 | 4,663 | 0.2% | — | 1 |
| 149 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 147 | 0 | 1,069 | 0.1% | 7.24B | 1 |
| 150 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 145 | -2 | 4,821 | 0.1% | — | 1 |
| 151 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 143 | -8 | 5,402 | 0.1% | 437.8M | 1 |
| 152 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 142 | +4 | 1,484 | 0.1% | 560.9M | 1 |
| 153 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 125 | -1 | 5,252 | 0.1% | 70.55B | 3 |
| 154 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 119 | 0 | 7,607 | 0.1% | 31.58B | 6 |
| 155 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 116 | -7 | 405 | 0.1% | 437.8M | 1 |
| 156 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 114 | 0 | 111,782 | 0.1% | 7.54B | 3 |
| 157 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 113 | +1 | 78,771 | 0.1% | — | 1 |
| 158 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 110 | -17 | 1,532 | 0.1% | 1.62B | 1 |
| 159 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 107 | -3 | 334 | 0.1% | 437.8M | 1 |
| 160 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 104 | -2 | 434 | 0.1% | 437.8M | 1 |
| 161 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 101 | +2 | 1,272 | 0.1% | 380.0M | 1 |
| 162 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 98 | -1 | 3,147 | 0.1% | 2.06B | 1 |
| 163 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 88 | -2 | 232 | 0.1% | 3.89B | 1 |
| 164 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 87 | 0 | 5,642 | 0.1% | — | 1 |
| 165 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 84 | 0 | 981 | 0.1% | — | 1 |
| 166 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 82 | -2 | 1,472 | 0.1% | 9.66B | 1 |
| 167 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 79 | -5 | 38,873 | 0.1% | 70.55B | 3 |
| 168 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 79 | 0 | 1,212 | 0.1% | 3.02B | 1 |
| 169 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 77 | +1 | 1,726 | 0.1% | 1.64B | 1 |
| 170 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 72 | +2 | 29,978 | 0.1% | 1.01B | 1 |
| 171 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 61 | 0 | 548 | 0.1% | 9.66B | 1 |
| 172 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 57 | -4 | 14,880 | 0.0% | 1.35B | 1 |
| 173 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 57 | -1 | 2,682 | 0.1% | — | 1 |
| 174 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 55 | -3 | 2,165 | 0.1% | 8.90B | 1 |
| 175 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 54 | -2 | 142,028 | 0.0% | 20.92B | 5 |
| 176 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 54 | 0 | 547,946 | 0.0% | 23.85B | 1 |
| 177 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 46 | 0 | 677 | 0.0% | 6.25B | 2 |
| 178 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 45 | -1 | 3,769 | 0.0% | 8.19B | 1 |
| 179 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 43 | 0 | 1,552 | 0.0% | 31.58B | 2 |
| 180 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 42 | 0 | 427 | 0.0% | 12.25B | 1 |
| 181 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 39 | -2 | 133 | 0.0% | 4.33B | 1 |
| 182 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 35 | -5 | 244 | 0.0% | 4.55B | 1 |
| 183 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 23 | -1 | 182 | 0.0% | 7.24B | 1 |
| 184 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 20 | -2 | 1,491 | 0.0% | 8.03B | 1 |
| 185 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 19 | -2 | 630 | 0.0% | 1.35B | 1 |
| 186 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 16 | -1 | 6,192 | 0.0% | 12.25B | 3 |
| 187 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 893,766 | 0.0% | 186.1M | 4 |
| 188 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | -3 | 306,793 | 0.0% | 1.47B | 4 |
| 189 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | 0 | 68,909 | 0.0% | 7.11B | 1 |
| 190 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 1 | 0 | 2,176 | 0.0% | 47.00B | 2 |
| 191 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 192 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 193 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 194 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 195 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0 | 0 | 0 | 0.0% | — | 0 |
| 196 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |
| 197 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 198 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 7,229,629 | 310,029,452 | 27 | 2.3% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 162,649 | 651,732 | 7 | 21.6% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 155,700 | 6,719,355 | 14 | 2.3% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 104,421 | 134,394 | 4 | 44.5% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 59,330 | 6,174,045 | 7 | 0.9% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 46,240 | 2,751,719 | 18 | 1.6% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 32,724 | 1,495,510 | 10 | 2.1% |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 22,068 | 595,082 | 13 | 3.2% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 20,047 | 617,687 | 5 | 2.8% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 13,110 | 1,342,149 | 6 | 0.9% |
| 11 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 11,991 | 874,535 | 3 | 1.2% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,544 | 385,579 | 13 | 2.4% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,771 | 89,661 | 4 | 5.2% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 7,041 | 462,314 | 6 | 1.3% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,975 | 211,409 | 3 | 1.9% |
| 16 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,781 | 167,156 | 5 | 2.2% |
| 17 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 5,205 | 1,168,983 | 4 | 0.4% |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,808 | 19,436 | 2 | 4.0% |
| 19 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 4,341 | 86,534 | 2 | 2.3% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 3,891 | 705,879 | 2 | 0.5% |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,540 | 407,674 | 12 | 0.7% |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 3,432 | 500,156 | 3 | 0.6% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,689 | 109,921 | 2 | 1.3% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,513 | 174,147 | 4 | 0.9% |
| 25 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,432 | 2,168,354 | 9 | 0.1% |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 2,336 | 665,873 | 2 | 0.3% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 717 | 94,745 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 169 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,436,207 | 63,551,544 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 158,741 | 515,052 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 103,817 | 121,800 | 13 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.2 | 37,259 | 37,308 | 18 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 24,429 | 4,727,873 | 22 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 18,909 | 760,857 | 24 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 10,428 | 262,360 | 31 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 9,349 | 88,786 | 35 |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,557 | 145,071 | 42 |
| 10 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 5,300 | 29,117 | 44 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,160 | 126,337 | 47 |
| 12 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 4,824 | 113,998 | 52 |
| 13 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 4,464 | 807,293 | 54 |
| 14 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,418 | 160,641 | 55 |
| 15 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 4,341 | 86,534 | 56 |
| 16 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,239 | 50,958 | 58 |
| 17 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,678 | 383,268 | 62 |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,255 | 7,229 | 67 |
| 19 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 3,130 | 61,738 | 68 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,839 | 73,869 | 71 |
| 21 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,221 | 98,629 | 77 |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,171 | 105,507 | 79 |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Chat v0.1 | 1,226 | 98,205 | 95 |
| 24 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,218 | 360,509 | 96 |
| 25 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,209 | 162,066 | 98 |
| 26 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,027 | 181,546 | 107 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 145 | 4,821 | 150 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 114 | 111,782 | 156 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 44.5% | 104,421 | 134,394 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 21.6% | 162,649 | 651,732 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 5.2% | 9,771 | 89,661 | 13 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.0% | 4,808 | 19,436 | 18 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3.2% | 22,068 | 595,082 | 8 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 20,047 | 617,687 | 9 |
| 7 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,544 | 385,579 | 12 |
| 8 | [mistralai](https://huggingface.co/mistralai) | 2.3% | 7,229,629 | 310,029,452 | 1 |
| 9 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 2.3% | 4,341 | 86,534 | 19 |
| 10 | [speakleash](https://huggingface.co/speakleash) | 2.3% | 155,700 | 6,719,355 | 3 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,781 | 167,156 | 16 |
| 12 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.1% | 32,724 | 1,495,510 | 7 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.9% | 5,975 | 211,409 | 15 |
| 14 | [utter-project](https://huggingface.co/utter-project) | 1.6% | 46,240 | 2,751,719 | 6 |
| 15 | [TildeAI](https://huggingface.co/TildeAI) | 1.3% | 2,689 | 109,921 | 23 |
| 16 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.3% | 7,041 | 462,314 | 14 |
| 17 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.2% | 11,991 | 874,535 | 11 |
| 18 | [swiss-ai](https://huggingface.co/swiss-ai) | 0.9% | 59,330 | 6,174,045 | 5 |
| 19 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,513 | 174,147 | 24 |
| 20 | [PleIAs](https://huggingface.co/PleIAs) | 0.9% | 13,110 | 1,342,149 | 10 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.7% | 3,540 | 407,674 | 21 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.6% | 3,432 | 500,156 | 22 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 3,891 | 705,879 | 20 |
| 24 | [LeoLM](https://huggingface.co/LeoLM) | 0.4% | 5,205 | 1,168,983 | 17 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 717 | 94,745 | 27 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.3% | 2,336 | 665,873 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,432 | 2,168,354 | 25 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 169 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
