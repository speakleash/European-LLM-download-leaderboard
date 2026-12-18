# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-18
- **Generated at:** 2026-12-18T12:18:02Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,444,334 | +7,386 | 63,423,313 | 3.8% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 851,829 | -7,575 | 67,912,493 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 691,565 | -13,237 | 5,322,207 | 12.8% | 13.95B | 6 |
| 4 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 641,667 | +178,289 | 662,707 | 84.1% | — | 2 |
| 5 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 566,914 | -35,542 | 7,233,166 | 7.7% | 4.68B | 1 |
| 6 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 381,624 | -9,057 | 46,971,608 | 0.8% | 7.24B | 2 |
| 7 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 308,811 | -2,809 | 33,201,379 | 0.9% | 46.70B | 2 |
| 8 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 272,697 | +2,745 | 2,874,437 | 9.2% | 8.92B | 6 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 259,269 | +1,221 | 6,214,000 | 4.1% | 3.85B | 7 |
| 10 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 220,565 | +7,524 | 8,837,178 | 2.5% | 8.02B | 1 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 200,503 | +806 | 5,264,814 | 3.7% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 160,582 | +1,069 | 498,966 | 26.8% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 101,890 | +3,267 | 114,478 | 47.5% | 31.59B | 6 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 87,662 | -549 | 7,828,489 | 1.1% | 23.57B | 2 |
| 15 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 84,693 | -1,947 | 5,760,474 | 1.4% | 24.01B | 1 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 78,218 | +2,737 | 16,774,981 | 0.5% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 49,067 | -153 | 804,631 | 5.4% | 119.40B | 3 |
| 18 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 35,695 | +2,152 | 35,733 | 26.3% | 11.17B | 8 |
| 19 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 32,462 | -2,376 | 4,336,330 | 0.7% | 11.34B | 11 |
| 20 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 31,352 | -1,671 | 11,334,863 | 0.3% | 140.63B | 2 |
| 21 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 28,995 | +363 | 402,621 | 5.8% | 24.01B | 2 |
| 22 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 25,306 | -481 | 4,726,872 | 0.5% | 8.05B | 2 |
| 23 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 23,545 | -87 | 287,598 | 6.1% | 4.76B | 8 |
| 24 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 21,015 | -968 | 760,418 | 2.4% | 7.77B | 5 |
| 25 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 18,388 | -396 | 1,143,538 | 1.5% | 127.70B | 2 |
| 26 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,810 | -1,084 | 24,226 | 12.7% | 11.17B | 8 |
| 27 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,654 | -64 | 820,637 | 1.7% | 11.25B | 10 |
| 28 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,535 | +1 | 103,453 | 6.7% | — | 5 |
| 29 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,269 | -21 | 4,961,105 | 0.3% | 122.61B | 1 |
| 30 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 11,156 | -259 | 262,337 | 3.1% | — | 1 |
| 31 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 10,738 | +1,895 | 173,235 | 3.9% | 9.15B | 1 |
| 32 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 10,246 | +186 | 761,499 | 1.2% | 8.90B | 5 |
| 33 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,759 | -157 | 154,373 | 3.8% | — | 2 |
| 34 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,223 | -8 | 75,039 | 5.3% | 1.60B | 10 |
| 35 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 8,711 | +86 | 88,010 | 4.6% | 9.09B | 1 |
| 36 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,468 | -44 | 5,401,558 | 0.2% | 22.25B | 1 |
| 37 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 7,815 | -302 | 534,743 | 1.2% | 7.24B | 8 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,779 | +55 | 32,442 | 5.9% | 3.83B | 5 |
| 39 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 7,735 | +1,641 | 161,799 | 3.0% | 2.25B | 7 |
| 40 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,063 | -234 | 1,006,347 | 0.6% | 24.26B | 1 |
| 41 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,613 | -183 | 138,718 | 2.8% | 7.48B | 10 |
| 42 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,786 | -301 | 35,827 | 4.3% | 22.64B | 1 |
| 43 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,710 | -450 | 954,847 | 0.5% | 1.66B | 1 |
| 44 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,551 | -118 | 558,421 | 0.8% | 70.60B | 2 |
| 45 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,546 | -4 | 144,687 | 2.3% | 2.89B | 1 |
| 46 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,411 | -53 | 165,560 | 2.0% | 351.6M | 1 |
| 47 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,356 | -79 | 813,559 | 0.6% | 23.57B | 2 |
| 48 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,251 | -67 | 28,953 | 4.1% | 4.30B | 2 |
| 49 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,006 | -98 | 22,981 | 4.1% | 1.51B | 6 |
| 50 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,980 | -37 | 146,577 | 2.0% | 7.40B | 3 |
| 51 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,936 | -100 | 175,745 | 1.8% | 11.17B | 16 |
| 52 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 4,910 | +124 | 125,907 | 2.2% | 8.42B | 7 |
| 53 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,905 | +7 | 113,940 | 2.3% | 7.45B | 1 |
| 54 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,649 | -128 | 610,749 | 0.7% | 22.64B | 1 |
| 55 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 4,471 | -6 | 807,229 | 0.5% | — | 3 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,421 | -13 | 160,341 | 1.7% | 7.24B | 4 |
| 57 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 4,336 | -2 | 86,508 | 2.3% | 7.04B | 4 |
| 58 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,239 | -1,313 | 50,794 | 2.8% | 13.29B | 3 |
| 59 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,878 | -275 | 504,590 | 0.6% | 9.15B | 1 |
| 60 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,846 | -20 | 129,475 | 1.7% | 8.54B | 2 |
| 61 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,787 | -145 | 41,191 | 2.7% | 72.01B | 4 |
| 62 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,744 | +7 | 675,408 | 0.5% | 7.45B | 2 |
| 63 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,608 | -115 | 382,952 | 0.7% | 7.24B | 8 |
| 64 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,496 | -50 | 85,018 | 1.9% | 7.45B | 1 |
| 65 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,352 | -34 | 5,051,581 | 0.1% | 122.61B | 1 |
| 66 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,287 | +85 | 7,106 | 3.1% | 3.93B | 2 |
| 67 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,267 | -3 | 26,265 | 2.6% | 27.43B | 3 |
| 68 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,041 | -49 | 45,035 | 2.1% | 2.61B | 3 |
| 69 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 2,997 | -46 | 61,385 | 1.9% | 8.03B | 7 |
| 70 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,890 | -13 | 100,053 | 1.4% | 2.89B | 1 |
| 71 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,887 | -121 | 42,852 | 2.0% | 56.7M | 1 |
| 72 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,824 | -4 | 73,669 | 1.6% | 14.08B | 1 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,775 | +5 | 92,483 | 1.4% | 2.22B | 1 |
| 74 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,763 | +2 | 24,354 | 2.2% | 12.19B | 2 |
| 75 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 2,512 | -153 | 27,457 | 2.0% | 572.6M | 5 |
| 76 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,452 | +12 | 160,033 | 0.9% | 23.57B | 2 |
| 77 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,260 | -21 | 57,901 | 1.4% | 7.77B | 3 |
| 78 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,251 | -72 | 105,449 | 1.1% | 30.68B | 1 |
| 79 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,185 | 0 | 98,430 | 1.1% | 8.03B | 10 |
| 80 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,074 | +12 | 422,659 | 0.4% | 353.4M | 1 |
| 81 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,982 | +53 | 3,560 | 1.9% | 9.15B | 2 |
| 82 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,837 | -44 | 177,374 | 0.7% | 11.51B | 9 |
| 83 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,799 | -5 | 11,431 | 1.6% | 28.84B | 3 |
| 84 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,754 | -2 | 418,913 | 0.3% | 1.20B | 1 |
| 85 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,709 | -3 | 403,716 | 0.3% | 3.21B | 1 |
| 86 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,675 | -205 | 16,969 | 1.4% | 4.33B | 3 |
| 87 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,639 | +10 | 47,063 | 1.1% | 12.19B | 2 |
| 88 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,531 | -4 | 56,776 | 1.0% | 7.24B | 5 |
| 89 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,496 | -10 | 220,881 | 0.5% | 12.19B | 3 |
| 90 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,439 | -6 | 55,431 | 0.9% | 7.24B | 1 |
| 91 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,430 | +48 | 11,994 | 1.3% | 9.82B | 1 |
| 92 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,403 | -56 | 53,921 | 0.9% | 9.24B | 4 |
| 93 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,325 | -6 | 60,380 | 0.8% | 1.35B | 3 |
| 94 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,317 | -61 | 360,478 | 0.3% | — | 3 |
| 95 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,300 | -44 | 14,016 | 1.1% | 40.43B | 2 |
| 96 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,298 | -57 | 162,033 | 0.5% | 1.10B | 1 |
| 97 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,255 | -59 | 36,939 | 0.9% | 22.64B | 1 |
| 98 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,231 | -56 | 188,682 | 0.4% | 6.74B | 1 |
| 99 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,224 | -13 | 232,477 | 0.4% | 35.13B | 4 |
| 100 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,222 | -7 | 14,891 | 1.1% | 9.15B | 1 |
| 101 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,220 | -9 | 98,116 | 0.6% | 1.35B | 8 |
| 102 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,210 | -59 | 305,332 | 0.3% | 6.74B | 2 |
| 103 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,178 | -56 | 149,347 | 0.5% | 13.02B | 1 |
| 104 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,129 | -63 | 181,530 | 0.4% | 12.25B | 6 |
| 105 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,126 | -6 | 456,176 | 0.2% | 40.43B | 1 |
| 106 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,124 | -15 | 25,411 | 0.9% | 11.17B | 5 |
| 107 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,071 | -29 | 33,110 | 0.8% | 11.17B | 5 |
| 108 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 910 | +91 | 2,717 | 0.9% | 852,480 | 2 |
| 109 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 896 | +5 | 28,984 | 0.7% | 9.24B | 2 |
| 110 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 895 | -7 | 45,925 | 0.6% | 12.25B | 3 |
| 111 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 882 | -16 | 23,172 | 0.7% | 9.24B | 2 |
| 112 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 810 | -15 | 57,904 | 0.5% | 7.55B | 1 |
| 113 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 805 | -9 | 6,638 | 0.8% | 11.51B | 5 |
| 114 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 720 | -9 | 2,603 | 0.7% | 608.3M | 1 |
| 115 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 694 | +96 | 23,001 | 0.6% | 2.61B | 2 |
| 116 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 605 | +22 | 87,780 | 0.3% | 9.15B | 1 |
| 117 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 594 | -8 | 12,919 | 0.5% | 27.23B | 2 |
| 118 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 592 | -3 | 32,589 | 0.4% | 33.12B | 1 |
| 119 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 574 | -15 | 21,574 | 0.5% | 3.20B | 2 |
| 120 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 554 | -16 | 41,788 | 0.4% | 70.55B | 3 |
| 121 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 546 | 0 | 35,361 | 0.4% | 14.03B | 1 |
| 122 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 521 | -2 | 33,522 | 0.4% | 40.43B | 2 |
| 123 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 517 | -5 | 4,385 | 0.5% | 30.68B | 1 |
| 124 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 505 | -3 | 3,391 | 0.5% | 4.02B | 2 |
| 125 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 479 | -16 | 17,685 | 0.4% | 1.54B | 4 |
| 126 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 467 | +1 | 39,954 | 0.3% | 7.48B | 2 |
| 127 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 463 | -143 | 854 | 0.5% | 9.09B | 1 |
| 128 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 442 | -4 | 3,435 | 0.4% | 31.59B | 6 |
| 129 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 421 | -2 | 9,042 | 0.4% | 9.57B | 1 |
| 130 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 420 | -24 | 10,294 | 0.4% | 4.30B | 3 |
| 131 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 402 | -2 | 3,372 | 0.4% | 40.43B | 2 |
| 132 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 401 | -1 | 42,431 | 0.3% | 11.17B | 1 |
| 133 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 392 | -10 | 113,012 | 0.2% | 7.29B | 2 |
| 134 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 365 | +4 | 45,095 | 0.3% | 7.70B | 5 |
| 135 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 310 | -10 | 17,040 | 0.3% | 7.29B | 2 |
| 136 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 296 | -2 | 234,038 | 0.1% | — | 2 |
| 137 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 290 | -12 | 38,352 | 0.2% | 27.23B | 3 |
| 138 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 274 | -5 | 70,976 | 0.2% | 8.03B | 3 |
| 139 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 273 | -1 | 107,666 | 0.1% | — | 3 |
| 140 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 272 | 0 | 4,857 | 0.3% | 8.03B | 3 |
| 141 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 256 | +2 | 13,043 | 0.2% | 70.55B | 2 |
| 142 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 236 | -1 | 3,024 | 0.2% | 3.02B | 1 |
| 143 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 224 | -75 | 2,063 | 0.2% | — | 1 |
| 144 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 213 | -25 | 322,601 | 0.1% | 7.24B | 2 |
| 145 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 180 | -1 | 19,960 | 0.2% | 68.98B | 2 |
| 146 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 164 | -1 | 640 | 0.2% | 437.8M | 1 |
| 147 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 158 | +1 | 4,653 | 0.2% | — | 1 |
| 148 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 158 | -4 | 5,400 | 0.1% | 437.8M | 1 |
| 149 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 147 | -3 | 1,064 | 0.1% | 7.24B | 1 |
| 150 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 145 | -3 | 4,815 | 0.1% | — | 1 |
| 151 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 138 | +1 | 1,474 | 0.1% | 560.9M | 1 |
| 152 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 130 | +5 | 5,247 | 0.1% | 70.55B | 3 |
| 153 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 128 | -1 | 404 | 0.1% | 437.8M | 1 |
| 154 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 127 | -3 | 1,527 | 0.1% | 1.62B | 1 |
| 155 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 120 | +1 | 7,607 | 0.1% | 31.58B | 6 |
| 156 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 116 | -2 | 78,766 | 0.1% | — | 1 |
| 157 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 114 | 0 | 111,782 | 0.1% | 7.54B | 3 |
| 158 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 114 | -2 | 333 | 0.1% | 437.8M | 1 |
| 159 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 110 | -1 | 433 | 0.1% | 437.8M | 1 |
| 160 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 106 | -16 | 28,632 | 0.1% | 46.70B | 6 |
| 161 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 100 | 0 | 1,266 | 0.1% | 380.0M | 1 |
| 162 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 98 | +2 | 3,143 | 0.1% | 2.06B | 1 |
| 163 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 90 | 0 | 5,638 | 0.1% | — | 1 |
| 164 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 90 | -10 | 38,872 | 0.1% | 70.55B | 3 |
| 165 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 90 | -11 | 224 | 0.1% | 3.89B | 1 |
| 166 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 85 | 0 | 1,471 | 0.1% | 9.66B | 1 |
| 167 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 84 | 0 | 976 | 0.1% | — | 1 |
| 168 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 80 | -2 | 1,723 | 0.1% | 1.64B | 1 |
| 169 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 80 | +1 | 1,212 | 0.1% | 3.02B | 1 |
| 170 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 75 | -5 | 29,972 | 0.1% | 1.01B | 1 |
| 171 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 66 | -5 | 2,681 | 0.1% | — | 1 |
| 172 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 62 | -5 | 14,877 | 0.1% | 1.35B | 1 |
| 173 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 62 | 0 | 2,164 | 0.1% | 8.90B | 1 |
| 174 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 62 | -1 | 548 | 0.1% | 9.66B | 1 |
| 175 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 58 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 176 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 55 | 0 | 133 | 0.1% | 4.33B | 1 |
| 177 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 54 | 0 | 547,946 | 0.0% | 23.85B | 1 |
| 178 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 47 | 0 | 673 | 0.0% | 6.25B | 2 |
| 179 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 47 | +1 | 3,768 | 0.0% | 8.19B | 1 |
| 180 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 43 | 0 | 425 | 0.0% | 12.25B | 1 |
| 181 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 41 | 0 | 1,550 | 0.0% | 31.58B | 2 |
| 182 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 40 | +3 | 244 | 0.0% | 4.55B | 1 |
| 183 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 26 | 0 | 180 | 0.0% | 7.24B | 1 |
| 184 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 25 | -1 | 1,491 | 0.0% | 8.03B | 1 |
| 185 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 21 | -1 | 628 | 0.0% | 1.35B | 1 |
| 186 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 18 | +4 | 6,189 | 0.0% | 12.25B | 3 |
| 187 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 8 | 0 | 306,793 | 0.0% | 1.47B | 4 |
| 188 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 893,766 | 0.0% | 186.1M | 4 |
| 189 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | 0 | 68,909 | 0.0% | 7.11B | 1 |
| 190 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 191 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 1 | -3 | 2,176 | 0.0% | 47.00B | 2 |
| 192 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 193 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 194 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 195 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0 | 0 | 0 | 0.0% | — | 0 |
| 196 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |
| 197 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 198 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 7,281,565 | 309,623,561 | 27 | 2.4% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 164,462 | 635,278 | 7 | 22.4% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 156,991 | 6,713,733 | 14 | 2.3% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 102,493 | 127,070 | 4 | 45.1% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 60,187 | 6,170,863 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 51,070 | 2,750,911 | 18 | 1.8% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 34,515 | 1,493,809 | 10 | 2.2% |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 21,658 | 594,044 | 13 | 3.1% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,858 | 616,271 | 5 | 2.8% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 13,383 | 1,341,537 | 6 | 0.9% |
| 11 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 12,145 | 874,366 | 3 | 1.2% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,624 | 384,864 | 13 | 2.4% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,174 | 88,864 | 4 | 4.9% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 6,723 | 461,504 | 6 | 1.2% |
| 15 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,784 | 166,753 | 5 | 2.2% |
| 16 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,742 | 210,956 | 3 | 1.8% |
| 17 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 5,220 | 1,168,893 | 4 | 0.4% |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,717 | 19,100 | 2 | 4.0% |
| 19 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 4,336 | 86,508 | 2 | 2.3% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 3,821 | 705,553 | 2 | 0.5% |
| 21 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 3,707 | 500,062 | 3 | 0.6% |
| 22 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,658 | 407,481 | 12 | 0.7% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,768 | 109,834 | 2 | 1.3% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,628 | 174,001 | 4 | 1.0% |
| 25 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 2,527 | 665,810 | 2 | 0.3% |
| 26 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,407 | 2,168,150 | 9 | 0.1% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 742 | 94,711 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 169 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,444,334 | 63,423,313 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 160,582 | 498,966 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 101,890 | 114,478 | 13 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.2 | 35,695 | 35,733 | 18 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 25,306 | 4,726,872 | 22 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 21,015 | 760,418 | 24 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 11,156 | 262,337 | 30 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 8,711 | 88,010 | 35 |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,546 | 144,687 | 45 |
| 10 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 5,251 | 28,953 | 48 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 4,910 | 125,907 | 52 |
| 12 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 4,905 | 113,940 | 53 |
| 13 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 4,471 | 807,229 | 55 |
| 14 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,421 | 160,341 | 56 |
| 15 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 4,336 | 86,508 | 57 |
| 16 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,239 | 50,794 | 58 |
| 17 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,608 | 382,952 | 63 |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,287 | 7,106 | 66 |
| 19 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 2,997 | 61,385 | 69 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,824 | 73,669 | 72 |
| 21 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,251 | 105,449 | 78 |
| 22 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,185 | 98,430 | 79 |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,325 | 60,380 | 93 |
| 24 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,317 | 360,478 | 94 |
| 25 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,298 | 162,033 | 96 |
| 26 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,129 | 181,530 | 104 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 145 | 4,815 | 150 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 114 | 111,782 | 157 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 45.1% | 102,493 | 127,070 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 22.4% | 164,462 | 635,278 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 4.9% | 9,174 | 88,864 | 13 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.0% | 4,717 | 19,100 | 18 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3.1% | 21,658 | 594,044 | 8 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,858 | 616,271 | 9 |
| 7 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,624 | 384,864 | 12 |
| 8 | [mistralai](https://huggingface.co/mistralai) | 2.4% | 7,281,565 | 309,623,561 | 1 |
| 9 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 2.3% | 4,336 | 86,508 | 19 |
| 10 | [speakleash](https://huggingface.co/speakleash) | 2.3% | 156,991 | 6,713,733 | 3 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,784 | 166,753 | 15 |
| 12 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.2% | 34,515 | 1,493,809 | 7 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.8% | 5,742 | 210,956 | 16 |
| 14 | [utter-project](https://huggingface.co/utter-project) | 1.8% | 51,070 | 2,750,911 | 6 |
| 15 | [TildeAI](https://huggingface.co/TildeAI) | 1.3% | 2,768 | 109,834 | 23 |
| 16 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.2% | 12,145 | 874,366 | 11 |
| 17 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.2% | 6,723 | 461,504 | 14 |
| 18 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 60,187 | 6,170,863 | 5 |
| 19 | [croissantllm](https://huggingface.co/croissantllm) | 1.0% | 2,628 | 174,001 | 24 |
| 20 | [PleIAs](https://huggingface.co/PleIAs) | 0.9% | 13,383 | 1,341,537 | 10 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.7% | 3,658 | 407,481 | 22 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.6% | 3,707 | 500,062 | 21 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 3,821 | 705,553 | 20 |
| 24 | [LeoLM](https://huggingface.co/LeoLM) | 0.4% | 5,220 | 1,168,893 | 17 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 742 | 94,711 | 27 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.3% | 2,527 | 665,810 | 25 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,407 | 2,168,150 | 26 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 169 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
