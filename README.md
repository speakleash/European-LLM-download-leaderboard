# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-27
- **Generated at:** 2026-12-27T12:56:48Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,301,631 | -38,218 | 63,874,501 | 3.6% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 812,851 | -9,722 | 68,145,189 | 1.2% | 7.24B | 1 |
| 3 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 775,714 | +9,297 | 803,265 | 85.9% | — | 2 |
| 4 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 616,612 | -4,011 | 5,487,460 | 11.0% | 13.95B | 6 |
| 5 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 320,626 | -38,409 | 7,250,825 | 4.4% | 4.68B | 1 |
| 6 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 292,376 | +8,341 | 8,921,453 | 3.2% | 8.02B | 1 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 290,983 | +4,679 | 2,969,500 | 9.5% | 8.92B | 6 |
| 8 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 289,822 | -1,684 | 33,284,532 | 0.9% | 46.70B | 2 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 289,089 | -466 | 6,320,599 | 4.5% | 3.85B | 7 |
| 10 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 266,610 | -6,914 | 47,020,076 | 0.6% | 7.24B | 2 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 183,446 | -4,420 | 5,306,900 | 3.4% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 150,735 | -834 | 568,380 | 22.6% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 103,600 | -89 | 146,767 | 42.0% | 31.59B | 6 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 87,390 | +1,008 | 7,855,138 | 1.1% | 23.57B | 2 |
| 15 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 82,563 | -951 | 5,783,168 | 1.4% | 24.01B | 1 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 76,249 | -160 | 16,797,167 | 0.5% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 49,948 | -66 | 812,509 | 5.5% | 119.40B | 3 |
| 18 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 45,170 | 0 | 45,352 | 31.1% | 11.17B | 8 |
| 19 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 33,424 | +1,691 | 416,044 | 6.5% | 24.01B | 2 |
| 20 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 30,598 | -189 | 4,341,019 | 0.7% | 11.34B | 11 |
| 21 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 26,400 | +349 | 4,735,405 | 0.5% | 8.05B | 2 |
| 22 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 22,937 | -244 | 11,337,077 | 0.2% | 140.63B | 2 |
| 23 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 19,462 | +184 | 1,148,929 | 1.6% | 127.70B | 2 |
| 24 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,545 | -9 | 826,060 | 1.8% | 11.25B | 10 |
| 25 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 14,436 | -685 | 761,902 | 1.7% | 7.77B | 5 |
| 26 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,966 | -74 | 4,964,842 | 0.3% | 122.61B | 1 |
| 27 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,627 | -284 | 106,412 | 6.1% | — | 5 |
| 28 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 12,625 | -664 | 767,265 | 1.5% | 8.90B | 5 |
| 29 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 12,562 | -3 | 290,566 | 3.2% | 4.76B | 8 |
| 30 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 10,029 | -25 | 25,393 | 8.0% | 11.17B | 8 |
| 31 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,776 | +36 | 77,795 | 5.5% | 1.60B | 10 |
| 32 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,547 | -70 | 174,565 | 3.5% | 9.15B | 1 |
| 33 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 9,255 | -149 | 90,147 | 4.9% | 9.09B | 1 |
| 34 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,210 | -112 | 156,481 | 3.6% | — | 2 |
| 35 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 9,069 | +83 | 164,554 | 3.4% | 2.25B | 7 |
| 36 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,974 | -25 | 5,403,817 | 0.1% | 22.25B | 1 |
| 37 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,495 | +50 | 817,303 | 0.8% | 23.57B | 2 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,220 | -62 | 33,598 | 5.4% | 3.83B | 5 |
| 39 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,149 | -5 | 1,008,805 | 0.6% | 24.26B | 1 |
| 40 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,576 | +83 | 139,939 | 2.7% | 7.48B | 10 |
| 41 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 6,035 | +47 | 30,432 | 4.6% | 4.30B | 2 |
| 42 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,025 | -150 | 262,437 | 1.7% | — | 1 |
| 43 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,485 | -4 | 146,363 | 2.2% | 2.89B | 1 |
| 44 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,418 | -6 | 167,246 | 2.0% | 351.6M | 1 |
| 45 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,387 | +29 | 127,367 | 2.4% | 8.42B | 7 |
| 46 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,386 | +124 | 559,993 | 0.8% | 70.60B | 2 |
| 47 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 5,243 | -271 | 535,503 | 0.8% | 7.24B | 8 |
| 48 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 5,048 | +9 | 87,284 | 2.7% | 7.04B | 4 |
| 49 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,040 | +1 | 148,217 | 2.0% | 7.40B | 3 |
| 50 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,037 | -197 | 43,276 | 3.5% | 72.01B | 4 |
| 51 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,902 | -34 | 114,557 | 2.3% | 7.45B | 1 |
| 52 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 4,888 | +507 | 163,397 | 1.9% | 23.57B | 2 |
| 53 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 4,826 | +8 | 807,925 | 0.5% | — | 3 |
| 54 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,693 | -14 | 176,534 | 1.7% | 11.17B | 16 |
| 55 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,604 | +63 | 51,946 | 3.0% | 13.29B | 3 |
| 56 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,549 | +14 | 24,060 | 3.7% | 1.51B | 6 |
| 57 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,475 | +37 | 676,357 | 0.6% | 7.45B | 2 |
| 58 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,357 | -6 | 161,653 | 1.7% | 7.24B | 4 |
| 59 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 4,214 | +177 | 63,754 | 2.6% | 8.03B | 7 |
| 60 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 4,104 | +1,091 | 26,436 | 3.2% | 12.19B | 2 |
| 61 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,886 | -6 | 384,303 | 0.8% | 7.24B | 8 |
| 62 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,825 | -5 | 130,582 | 1.7% | 8.54B | 2 |
| 63 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,442 | -85 | 35,906 | 2.5% | 22.64B | 1 |
| 64 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,429 | -9 | 26,945 | 2.7% | 27.43B | 3 |
| 65 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,357 | +20 | 5,052,561 | 0.1% | 122.61B | 1 |
| 66 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,349 | -42 | 85,478 | 1.8% | 7.45B | 1 |
| 67 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,195 | -213 | 955,059 | 0.3% | 1.66B | 1 |
| 68 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,087 | +61 | 18,664 | 2.6% | 4.33B | 3 |
| 69 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,074 | -72 | 7,868 | 2.8% | 3.93B | 2 |
| 70 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,982 | -165 | 611,342 | 0.4% | 22.64B | 1 |
| 71 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,843 | -1 | 100,929 | 1.4% | 2.89B | 1 |
| 72 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,828 | -3 | 74,520 | 1.6% | 14.08B | 1 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,751 | -4 | 93,319 | 1.4% | 2.22B | 1 |
| 74 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,630 | -110 | 45,841 | 1.8% | 2.61B | 3 |
| 75 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,595 | +17 | 99,456 | 1.3% | 8.03B | 10 |
| 76 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,504 | -54 | 43,463 | 1.7% | 56.7M | 1 |
| 77 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,488 | +32 | 58,717 | 1.6% | 7.77B | 3 |
| 78 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,378 | +417 | 222,000 | 0.7% | 12.19B | 3 |
| 79 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,317 | +218 | 89,713 | 1.2% | 9.15B | 1 |
| 80 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,130 | -134 | 505,365 | 0.4% | 9.15B | 1 |
| 81 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,095 | +35 | 11,837 | 1.9% | 28.84B | 3 |
| 82 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 1,943 | -23 | 27,906 | 1.5% | 572.6M | 5 |
| 83 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,930 | +8 | 26,414 | 1.5% | 11.17B | 5 |
| 84 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,874 | +15 | 34,088 | 1.4% | 11.17B | 5 |
| 85 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,819 | +44 | 177,685 | 0.7% | 11.51B | 9 |
| 86 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,780 | +73 | 423,239 | 0.3% | 353.4M | 1 |
| 87 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,673 | +12 | 47,335 | 1.1% | 12.19B | 2 |
| 88 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 1,537 | -20 | 105,774 | 0.7% | 30.68B | 1 |
| 89 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,501 | +1 | 57,241 | 1.0% | 7.24B | 5 |
| 90 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,462 | -26 | 12,470 | 1.3% | 9.82B | 1 |
| 91 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,401 | -3 | 55,853 | 0.9% | 7.24B | 1 |
| 92 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,399 | +36 | 233,012 | 0.4% | 35.13B | 4 |
| 93 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,342 | -18 | 14,551 | 1.2% | 40.43B | 2 |
| 94 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,246 | -50 | 3,619 | 1.2% | 9.15B | 2 |
| 95 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,215 | +36 | 60,779 | 0.8% | 1.35B | 3 |
| 96 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,211 | +10 | 3,054 | 1.2% | 852,480 | 2 |
| 97 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,188 | +16 | 419,189 | 0.2% | 1.20B | 1 |
| 98 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,180 | +9 | 456,581 | 0.2% | 40.43B | 1 |
| 99 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,099 | +23 | 58,448 | 0.7% | 7.55B | 1 |
| 100 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,098 | +1 | 98,499 | 0.6% | 1.35B | 8 |
| 101 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,080 | +15 | 403,921 | 0.2% | 3.21B | 1 |
| 102 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 991 | +26 | 29,162 | 0.8% | 9.24B | 2 |
| 103 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 912 | -36 | 54,103 | 0.6% | 9.24B | 4 |
| 104 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 907 | +5 | 23,258 | 0.7% | 9.24B | 2 |
| 105 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 890 | -44 | 162,182 | 0.3% | 1.10B | 1 |
| 106 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 888 | -51 | 37,135 | 0.6% | 22.64B | 1 |
| 107 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 876 | +4 | 23,302 | 0.7% | 2.61B | 2 |
| 108 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 867 | +14 | 2,986 | 0.8% | 608.3M | 1 |
| 109 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 856 | -54 | 360,624 | 0.2% | — | 3 |
| 110 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 826 | +5 | 46,091 | 0.6% | 12.25B | 3 |
| 111 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 823 | +3 | 6,719 | 0.8% | 11.51B | 5 |
| 112 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 801 | -51 | 188,809 | 0.3% | 6.74B | 1 |
| 113 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 779 | -48 | 305,464 | 0.2% | 6.74B | 2 |
| 114 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 751 | -49 | 149,464 | 0.3% | 13.02B | 1 |
| 115 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 736 | -24 | 14,906 | 0.6% | 9.15B | 1 |
| 116 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 705 | -45 | 181,659 | 0.3% | 12.25B | 6 |
| 117 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 663 | +4 | 32,827 | 0.5% | 33.12B | 1 |
| 118 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 642 | +3 | 13,045 | 0.6% | 27.23B | 2 |
| 119 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 601 | +8 | 35,582 | 0.4% | 14.03B | 1 |
| 120 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 576 | +7 | 41,995 | 0.4% | 70.55B | 3 |
| 121 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 557 | +15 | 3,473 | 0.5% | 4.02B | 2 |
| 122 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 514 | -1 | 21,629 | 0.4% | 3.20B | 2 |
| 123 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 509 | 0 | 4,528 | 0.5% | 30.68B | 1 |
| 124 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 449 | +11 | 40,036 | 0.3% | 7.48B | 2 |
| 125 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 445 | -79 | 33,614 | 0.3% | 40.43B | 2 |
| 126 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 430 | +3 | 113,124 | 0.2% | 7.29B | 2 |
| 127 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 422 | 0 | 17,775 | 0.4% | 1.54B | 4 |
| 128 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 389 | +34 | 45,206 | 0.3% | 7.70B | 5 |
| 129 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 380 | -16 | 42,568 | 0.3% | 11.17B | 1 |
| 130 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 367 | -10 | 9,118 | 0.3% | 9.57B | 1 |
| 131 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 351 | +3 | 17,166 | 0.3% | 7.29B | 2 |
| 132 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 333 | -5 | 10,398 | 0.3% | 4.30B | 3 |
| 133 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 329 | +5 | 71,125 | 0.2% | 8.03B | 3 |
| 134 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 301 | 0 | 234,109 | 0.1% | — | 2 |
| 135 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 295 | +2 | 13,146 | 0.3% | 70.55B | 2 |
| 136 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 292 | -131 | 3,436 | 0.3% | 40.43B | 2 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 270 | 0 | 107,730 | 0.1% | — | 3 |
| 138 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 235 | 0 | 4,918 | 0.2% | 8.03B | 3 |
| 139 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 231 | 0 | 322,673 | 0.1% | 7.24B | 2 |
| 140 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 217 | +2 | 3,046 | 0.2% | 3.02B | 1 |
| 141 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 216 | +19 | 4,742 | 0.2% | — | 1 |
| 142 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 196 | -1 | 2,093 | 0.2% | — | 1 |
| 143 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 181 | +5 | 28,746 | 0.1% | 46.70B | 6 |
| 144 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 180 | +4 | 19,998 | 0.1% | 68.98B | 2 |
| 145 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 165 | -3 | 38,399 | 0.1% | 27.23B | 3 |
| 146 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 151 | +5 | 5,297 | 0.1% | 70.55B | 3 |
| 147 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 146 | 0 | 647 | 0.1% | 437.8M | 1 |
| 148 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 145 | +1 | 5,427 | 0.1% | 437.8M | 1 |
| 149 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 144 | -2 | 1,099 | 0.1% | 7.24B | 1 |
| 150 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 143 | +1 | 1,496 | 0.1% | 560.9M | 1 |
| 151 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 137 | 0 | 3,435 | 0.1% | 31.59B | 6 |
| 152 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 134 | -6 | 4,833 | 0.1% | — | 1 |
| 153 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 118 | +1 | 415 | 0.1% | 437.8M | 1 |
| 154 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 114 | +1 | 448 | 0.1% | 437.8M | 1 |
| 155 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 113 | +3 | 78,792 | 0.1% | — | 1 |
| 156 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 110 | 0 | 344 | 0.1% | 437.8M | 1 |
| 157 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 107 | +1 | 1,289 | 0.1% | 380.0M | 1 |
| 158 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 105 | 0 | 30,037 | 0.1% | 1.01B | 1 |
| 159 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 102 | +5 | 38,919 | 0.1% | 70.55B | 3 |
| 160 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 98 | -1 | 1,553 | 0.1% | 1.62B | 1 |
| 161 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 93 | 0 | 5,661 | 0.1% | — | 1 |
| 162 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 91 | 0 | 7,607 | 0.1% | 31.58B | 6 |
| 163 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 90 | +1 | 1,232 | 0.1% | 3.02B | 1 |
| 164 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 87 | +9 | 2,730 | 0.1% | — | 1 |
| 165 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 84 | +1 | 3,169 | 0.1% | 2.06B | 1 |
| 166 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 81 | 0 | 1,741 | 0.1% | 1.64B | 1 |
| 167 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 78 | -5 | 992 | 0.1% | — | 1 |
| 168 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 67 | -12 | 263 | 0.1% | 3.89B | 1 |
| 169 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 65 | 0 | 14,905 | 0.1% | 1.35B | 1 |
| 170 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 63 | +3 | 2,181 | 0.1% | 8.90B | 1 |
| 171 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 59 | 0 | 1,491 | 0.1% | 9.66B | 1 |
| 172 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 54 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 173 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 54 | 0 | 568 | 0.1% | 9.66B | 1 |
| 174 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 52 | +5 | 701 | 0.1% | 6.25B | 2 |
| 175 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 46 | +2 | 3,779 | 0.0% | 8.19B | 1 |
| 176 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 45 | 0 | 256 | 0.0% | 4.55B | 1 |
| 177 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 41 | -2 | 1,552 | 0.0% | 31.58B | 2 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 40 | 0 | 547,946 | 0.0% | 23.85B | 1 |
| 179 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 39 | +2 | 437 | 0.0% | 12.25B | 1 |
| 180 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 28 | 0 | 111,782 | 0.0% | 7.54B | 3 |
| 181 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 25 | +1 | 639 | 0.0% | 1.35B | 1 |
| 182 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 23 | +1 | 1,503 | 0.0% | 8.03B | 1 |
| 183 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 22 | +1 | 188 | 0.0% | 7.24B | 1 |
| 184 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 21 | 0 | 6,197 | 0.0% | 12.25B | 3 |
| 185 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 20 | 0 | 147 | 0.0% | 4.33B | 1 |
| 186 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 893,766 | 0.0% | 186.1M | 4 |
| 187 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | 0 | 306,793 | 0.0% | 1.47B | 4 |
| 188 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | 0 | 68,909 | 0.0% | 7.11B | 1 |
| 189 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 1 | 0 | 2,176 | 0.0% | 47.00B | 2 |
| 190 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 191 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 192 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 193 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 194 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0 | 0 | 0 | 0.0% | — | 0 |
| 195 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |
| 196 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 197 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 198 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,877,615 | 311,212,692 | 27 | 2.2% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 154,155 | 705,433 | 7 | 19.1% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 148,018 | 6,745,635 | 14 | 2.2% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 103,869 | 159,361 | 4 | 40.0% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 63,160 | 6,191,503 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 36,096 | 2,757,242 | 18 | 1.3% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 29,413 | 1,500,016 | 10 | 1.8% |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 26,998 | 602,706 | 13 | 3.8% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,873 | 622,445 | 5 | 2.8% |
| 10 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 12,726 | 876,392 | 3 | 1.3% |
| 11 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 12,023 | 1,344,744 | 6 | 0.8% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,457 | 388,122 | 13 | 2.3% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,255 | 90,147 | 4 | 4.9% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 8,552 | 465,618 | 6 | 1.5% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,225 | 212,609 | 3 | 2.0% |
| 16 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,711 | 168,505 | 5 | 2.1% |
| 17 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 5,577 | 1,169,762 | 4 | 0.4% |
| 18 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 5,048 | 87,284 | 2 | 2.7% |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,536 | 20,338 | 2 | 3.8% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,117 | 706,976 | 2 | 0.5% |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,240 | 408,436 | 12 | 0.6% |
| 22 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,803 | 2,169,211 | 9 | 0.1% |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 2,442 | 500,455 | 3 | 0.4% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,403 | 174,822 | 4 | 0.9% |
| 25 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,046 | 110,302 | 2 | 1.0% |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 1,635 | 666,088 | 2 | 0.2% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 704 | 94,861 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 69 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,301,631 | 63,874,501 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 150,735 | 568,380 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 103,600 | 146,767 | 13 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.2 | 45,170 | 45,352 | 18 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 26,400 | 4,735,405 | 21 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 14,436 | 761,902 | 25 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-9B-Instruct (2512) | 9,547 | 174,565 | 32 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 9,255 | 90,147 | 33 |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 6,035 | 30,432 | 41 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,485 | 146,363 | 43 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,387 | 127,367 | 45 |
| 12 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 5,048 | 87,284 | 48 |
| 13 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 4,902 | 114,557 | 51 |
| 14 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 4,826 | 807,925 | 53 |
| 15 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,604 | 51,946 | 55 |
| 16 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,357 | 161,653 | 58 |
| 17 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 4,214 | 63,754 | 59 |
| 18 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,886 | 384,303 | 61 |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,074 | 7,868 | 69 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,828 | 74,520 | 72 |
| 21 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,595 | 99,456 | 75 |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 1,537 | 105,774 | 88 |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,215 | 60,779 | 95 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 890 | 162,182 | 105 |
| 25 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 856 | 360,624 | 109 |
| 26 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2512) | 826 | 46,091 | 110 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 134 | 4,833 | 152 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Magistral 24B reasoning | 40 | 547,946 | 178 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 40.0% | 103,869 | 159,361 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 19.1% | 154,155 | 705,433 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 4.9% | 9,255 | 90,147 | 13 |
| 4 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3.8% | 26,998 | 602,706 | 8 |
| 5 | [domyn](https://huggingface.co/domyn) | 3.8% | 4,536 | 20,338 | 19 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,873 | 622,445 | 9 |
| 7 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 2.7% | 5,048 | 87,284 | 18 |
| 8 | [mii-llm](https://huggingface.co/mii-llm) | 2.3% | 11,457 | 388,122 | 12 |
| 9 | [mistralai](https://huggingface.co/mistralai) | 2.2% | 6,877,615 | 311,212,692 | 1 |
| 10 | [speakleash](https://huggingface.co/speakleash) | 2.2% | 148,018 | 6,745,635 | 3 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.1% | 5,711 | 168,505 | 16 |
| 12 | [ilsp](https://huggingface.co/ilsp) | 2.0% | 6,225 | 212,609 | 15 |
| 13 | [BSC-LT](https://huggingface.co/BSC-LT) | 1.8% | 29,413 | 1,500,016 | 7 |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.5% | 8,552 | 465,618 | 14 |
| 15 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.3% | 12,726 | 876,392 | 10 |
| 16 | [utter-project](https://huggingface.co/utter-project) | 1.3% | 36,096 | 2,757,242 | 6 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 63,160 | 6,191,503 | 5 |
| 18 | [TildeAI](https://huggingface.co/TildeAI) | 1.0% | 2,046 | 110,302 | 25 |
| 19 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,403 | 174,822 | 24 |
| 20 | [PleIAs](https://huggingface.co/PleIAs) | 0.8% | 12,023 | 1,344,744 | 11 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.6% | 3,240 | 408,436 | 21 |
| 22 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,117 | 706,976 | 20 |
| 23 | [LeoLM](https://huggingface.co/LeoLM) | 0.4% | 5,577 | 1,169,762 | 17 |
| 24 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.4% | 2,442 | 500,455 | 23 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 704 | 94,861 | 27 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.2% | 1,635 | 666,088 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,803 | 2,169,211 | 22 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 69 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
