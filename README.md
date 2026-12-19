# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-19
- **Generated at:** 2026-12-19T11:45:16Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,454,717 | +10,383 | 63,493,022 | 3.9% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 844,520 | -7,309 | 67,942,871 | 1.2% | 7.24B | 1 |
| 3 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 689,017 | +47,350 | 710,628 | 85.0% | — | 2 |
| 4 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 681,782 | -9,783 | 5,339,353 | 12.5% | 13.95B | 6 |
| 5 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 544,598 | -22,316 | 7,236,047 | 7.4% | 4.68B | 1 |
| 6 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 372,339 | -9,285 | 46,978,554 | 0.8% | 7.24B | 2 |
| 7 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 307,107 | -1,704 | 33,210,899 | 0.9% | 46.70B | 2 |
| 8 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 276,260 | +3,563 | 2,884,973 | 9.3% | 8.92B | 6 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 261,136 | +1,867 | 6,224,864 | 4.1% | 3.85B | 7 |
| 10 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 228,157 | +7,592 | 8,846,802 | 2.6% | 8.02B | 1 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 197,990 | -2,513 | 5,270,645 | 3.7% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 160,077 | -505 | 507,357 | 26.4% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 103,929 | +2,039 | 118,340 | 47.6% | 31.59B | 6 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 86,953 | -709 | 7,831,040 | 1.1% | 23.57B | 2 |
| 15 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 83,792 | -901 | 5,763,089 | 1.4% | 24.01B | 1 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 82,495 | +4,277 | 16,783,342 | 0.5% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 49,396 | +329 | 805,693 | 5.5% | 119.40B | 3 |
| 18 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 36,624 | +929 | 36,673 | 26.8% | 11.17B | 8 |
| 19 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 31,471 | -991 | 4,336,590 | 0.7% | 11.34B | 11 |
| 20 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 29,516 | -1,836 | 11,335,094 | 0.3% | 140.63B | 2 |
| 21 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 29,145 | +150 | 403,616 | 5.8% | 24.01B | 2 |
| 22 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 24,715 | -591 | 4,727,511 | 0.5% | 8.05B | 2 |
| 23 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 23,446 | -99 | 287,954 | 6.0% | 4.76B | 8 |
| 24 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 20,271 | -744 | 760,738 | 2.4% | 7.77B | 5 |
| 25 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 18,588 | +200 | 1,144,186 | 1.5% | 127.70B | 2 |
| 26 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,626 | -28 | 821,084 | 1.7% | 11.25B | 10 |
| 27 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,290 | -520 | 24,370 | 12.3% | 11.17B | 8 |
| 28 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,446 | -89 | 103,852 | 6.6% | — | 5 |
| 29 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,415 | +146 | 4,961,733 | 0.3% | 122.61B | 1 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 10,915 | +669 | 762,375 | 1.3% | 8.90B | 5 |
| 31 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 10,690 | -466 | 262,344 | 3.0% | — | 1 |
| 32 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 10,572 | -166 | 173,432 | 3.9% | 9.15B | 1 |
| 33 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,604 | -155 | 154,609 | 3.8% | — | 2 |
| 34 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 9,304 | +593 | 88,690 | 4.9% | 9.09B | 1 |
| 35 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,127 | -96 | 75,181 | 5.2% | 1.60B | 10 |
| 36 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,450 | -18 | 5,401,808 | 0.2% | 22.25B | 1 |
| 37 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 7,794 | +59 | 162,361 | 3.0% | 2.25B | 7 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,720 | -59 | 32,622 | 5.8% | 3.83B | 5 |
| 39 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 7,423 | -392 | 534,811 | 1.2% | 7.24B | 8 |
| 40 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,581 | -32 | 138,805 | 2.8% | 7.48B | 10 |
| 41 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,416 | -647 | 1,006,531 | 0.6% | 24.26B | 1 |
| 42 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,553 | +7 | 144,880 | 2.3% | 2.89B | 1 |
| 43 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,427 | -359 | 35,831 | 4.0% | 22.64B | 1 |
| 44 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,419 | +8 | 165,755 | 2.0% | 351.6M | 1 |
| 45 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,368 | -183 | 558,560 | 0.8% | 70.60B | 2 |
| 46 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,342 | -14 | 813,678 | 0.6% | 23.57B | 2 |
| 47 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,297 | -413 | 954,875 | 0.5% | 1.66B | 1 |
| 48 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,247 | -4 | 29,023 | 4.1% | 4.30B | 2 |
| 49 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,090 | +180 | 126,188 | 2.3% | 8.42B | 7 |
| 50 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,047 | +67 | 146,760 | 2.0% | 7.40B | 3 |
| 51 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,862 | -43 | 113,968 | 2.3% | 7.45B | 1 |
| 52 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,861 | -75 | 175,814 | 1.8% | 11.17B | 16 |
| 53 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,706 | -300 | 23,050 | 3.8% | 1.51B | 6 |
| 54 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,487 | -162 | 610,781 | 0.6% | 22.64B | 1 |
| 55 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 4,459 | -12 | 807,257 | 0.5% | — | 3 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,425 | +4 | 160,497 | 1.7% | 7.24B | 4 |
| 57 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 4,332 | -4 | 86,517 | 2.3% | 7.04B | 4 |
| 58 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,250 | +11 | 50,880 | 2.8% | 13.29B | 3 |
| 59 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,841 | -5 | 129,598 | 1.7% | 8.54B | 2 |
| 60 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,773 | -14 | 41,239 | 2.7% | 72.01B | 4 |
| 61 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,754 | +10 | 675,443 | 0.5% | 7.45B | 2 |
| 62 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,693 | -185 | 504,608 | 0.6% | 9.15B | 1 |
| 63 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,661 | +53 | 383,130 | 0.8% | 7.24B | 8 |
| 64 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,444 | -52 | 85,038 | 1.9% | 7.45B | 1 |
| 65 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,346 | -6 | 5,051,686 | 0.1% | 122.61B | 1 |
| 66 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,299 | +32 | 26,307 | 2.6% | 27.43B | 3 |
| 67 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,299 | +12 | 7,209 | 3.1% | 3.93B | 2 |
| 68 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 3,109 | +112 | 61,635 | 1.9% | 8.03B | 7 |
| 69 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,028 | -13 | 45,118 | 2.1% | 2.61B | 3 |
| 70 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,890 | +3 | 42,978 | 2.0% | 56.7M | 1 |
| 71 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,881 | -9 | 100,153 | 1.4% | 2.89B | 1 |
| 72 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,841 | +17 | 73,779 | 1.6% | 14.08B | 1 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,786 | +11 | 92,588 | 1.4% | 2.22B | 1 |
| 74 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,771 | +8 | 24,393 | 2.2% | 12.19B | 2 |
| 75 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,473 | +21 | 160,075 | 1.0% | 23.57B | 2 |
| 76 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 2,454 | -58 | 27,496 | 1.9% | 572.6M | 5 |
| 77 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,255 | -5 | 57,946 | 1.4% | 7.77B | 3 |
| 78 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,213 | -38 | 105,477 | 1.1% | 30.68B | 1 |
| 79 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,136 | -49 | 98,481 | 1.1% | 8.03B | 10 |
| 80 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,064 | -10 | 422,693 | 0.4% | 353.4M | 1 |
| 81 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,957 | -25 | 3,584 | 1.9% | 9.15B | 2 |
| 82 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,808 | -29 | 177,400 | 0.7% | 11.51B | 9 |
| 83 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,793 | -6 | 11,441 | 1.6% | 28.84B | 3 |
| 84 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,726 | -28 | 418,926 | 0.3% | 1.20B | 1 |
| 85 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,725 | +50 | 17,051 | 1.5% | 4.33B | 3 |
| 86 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,682 | -27 | 403,733 | 0.3% | 3.21B | 1 |
| 87 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,635 | -4 | 47,093 | 1.1% | 12.19B | 2 |
| 88 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,532 | +102 | 12,153 | 1.4% | 9.82B | 1 |
| 89 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,525 | -6 | 56,827 | 1.0% | 7.24B | 5 |
| 90 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,485 | -11 | 220,906 | 0.5% | 12.19B | 3 |
| 91 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,438 | -1 | 55,479 | 0.9% | 7.24B | 1 |
| 92 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,379 | -24 | 53,967 | 0.9% | 9.24B | 4 |
| 93 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,277 | -48 | 60,402 | 0.8% | 1.35B | 3 |
| 94 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,272 | -28 | 14,086 | 1.1% | 40.43B | 2 |
| 95 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,267 | -50 | 360,495 | 0.3% | — | 3 |
| 96 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,257 | -41 | 162,053 | 0.5% | 1.10B | 1 |
| 97 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,226 | +2 | 232,517 | 0.4% | 35.13B | 4 |
| 98 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,209 | -46 | 36,953 | 0.9% | 22.64B | 1 |
| 99 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,197 | -23 | 98,137 | 0.6% | 1.35B | 8 |
| 100 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,186 | -45 | 188,702 | 0.4% | 6.74B | 1 |
| 101 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,174 | -48 | 14,891 | 1.0% | 9.15B | 1 |
| 102 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,164 | -46 | 305,350 | 0.3% | 6.74B | 2 |
| 103 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,134 | +8 | 456,208 | 0.2% | 40.43B | 1 |
| 104 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,130 | -48 | 149,362 | 0.5% | 13.02B | 1 |
| 105 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,123 | +213 | 2,932 | 1.1% | 852,480 | 2 |
| 106 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,113 | -11 | 25,438 | 0.9% | 11.17B | 5 |
| 107 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,081 | +10 | 33,134 | 0.8% | 11.17B | 5 |
| 108 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,076 | -53 | 181,534 | 0.4% | 12.25B | 6 |
| 109 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 902 | +6 | 28,995 | 0.7% | 9.24B | 2 |
| 110 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 886 | -9 | 45,941 | 0.6% | 12.25B | 3 |
| 111 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 880 | -2 | 23,179 | 0.7% | 9.24B | 2 |
| 112 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 851 | +41 | 57,981 | 0.5% | 7.55B | 1 |
| 113 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 813 | +8 | 6,651 | 0.8% | 11.51B | 5 |
| 114 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 768 | +48 | 2,676 | 0.7% | 608.3M | 1 |
| 115 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 741 | +47 | 23,071 | 0.6% | 2.61B | 2 |
| 116 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 616 | +11 | 87,799 | 0.3% | 9.15B | 1 |
| 117 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 599 | +5 | 12,927 | 0.5% | 27.23B | 2 |
| 118 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 595 | +3 | 32,613 | 0.4% | 33.12B | 1 |
| 119 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 580 | +6 | 21,591 | 0.5% | 3.20B | 2 |
| 120 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 553 | -1 | 41,809 | 0.4% | 70.55B | 3 |
| 121 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 547 | +1 | 35,384 | 0.4% | 14.03B | 1 |
| 122 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 519 | -2 | 33,528 | 0.4% | 40.43B | 2 |
| 123 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 519 | +2 | 4,400 | 0.5% | 30.68B | 1 |
| 124 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 504 | -1 | 3,393 | 0.5% | 4.02B | 2 |
| 125 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 465 | -14 | 17,689 | 0.4% | 1.54B | 4 |
| 126 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 456 | -11 | 39,958 | 0.3% | 7.48B | 2 |
| 127 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 442 | 0 | 3,435 | 0.4% | 31.59B | 6 |
| 128 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 427 | -36 | 873 | 0.4% | 9.09B | 1 |
| 129 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 409 | -12 | 9,044 | 0.4% | 9.57B | 1 |
| 130 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 405 | +3 | 3,379 | 0.4% | 40.43B | 2 |
| 131 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 403 | +2 | 42,445 | 0.3% | 11.17B | 1 |
| 132 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 393 | -27 | 10,299 | 0.4% | 4.30B | 3 |
| 133 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 385 | -7 | 113,013 | 0.2% | 7.29B | 2 |
| 134 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 359 | -6 | 45,098 | 0.2% | 7.70B | 5 |
| 135 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 299 | +3 | 234,045 | 0.1% | — | 2 |
| 136 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 297 | -13 | 17,042 | 0.3% | 7.29B | 2 |
| 137 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 267 | -7 | 70,982 | 0.2% | 8.03B | 3 |
| 138 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 266 | -7 | 107,667 | 0.1% | — | 3 |
| 139 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 266 | -6 | 4,862 | 0.3% | 8.03B | 3 |
| 140 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 260 | -30 | 38,355 | 0.2% | 27.23B | 3 |
| 141 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 258 | +2 | 13,055 | 0.2% | 70.55B | 2 |
| 142 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 231 | -5 | 3,025 | 0.2% | 3.02B | 1 |
| 143 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 222 | -2 | 2,065 | 0.2% | — | 1 |
| 144 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 212 | -1 | 322,605 | 0.1% | 7.24B | 2 |
| 145 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 174 | -6 | 19,960 | 0.1% | 68.98B | 2 |
| 146 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 163 | -1 | 640 | 0.2% | 437.8M | 1 |
| 147 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 161 | +3 | 4,658 | 0.2% | — | 1 |
| 148 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 151 | -7 | 5,400 | 0.1% | 437.8M | 1 |
| 149 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 147 | +2 | 4,819 | 0.1% | — | 1 |
| 150 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 147 | 0 | 1,066 | 0.1% | 7.24B | 1 |
| 151 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 138 | 0 | 1,478 | 0.1% | 560.9M | 1 |
| 152 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 127 | 0 | 1,529 | 0.1% | 1.62B | 1 |
| 153 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 126 | -4 | 5,249 | 0.1% | 70.55B | 3 |
| 154 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 123 | -5 | 405 | 0.1% | 437.8M | 1 |
| 155 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 119 | -1 | 7,607 | 0.1% | 31.58B | 6 |
| 156 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 114 | 0 | 111,782 | 0.1% | 7.54B | 3 |
| 157 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 112 | -4 | 78,767 | 0.1% | — | 1 |
| 158 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 110 | -4 | 334 | 0.1% | 437.8M | 1 |
| 159 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 106 | -4 | 434 | 0.1% | 437.8M | 1 |
| 160 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 103 | -3 | 28,636 | 0.1% | 46.70B | 6 |
| 161 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 99 | +1 | 3,145 | 0.1% | 2.06B | 1 |
| 162 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 99 | -1 | 1,269 | 0.1% | 380.0M | 1 |
| 163 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 90 | 0 | 226 | 0.1% | 3.89B | 1 |
| 164 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 87 | -3 | 5,639 | 0.1% | — | 1 |
| 165 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 84 | -6 | 38,872 | 0.1% | 70.55B | 3 |
| 166 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 84 | 0 | 979 | 0.1% | — | 1 |
| 167 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 84 | -1 | 1,471 | 0.1% | 9.66B | 1 |
| 168 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 79 | -1 | 1,212 | 0.1% | 3.02B | 1 |
| 169 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 76 | -4 | 1,724 | 0.1% | 1.64B | 1 |
| 170 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 70 | -5 | 29,974 | 0.1% | 1.01B | 1 |
| 171 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 61 | -1 | 14,878 | 0.1% | 1.35B | 1 |
| 172 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 61 | -1 | 548 | 0.1% | 9.66B | 1 |
| 173 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 58 | -8 | 2,682 | 0.1% | — | 1 |
| 174 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 58 | -4 | 2,165 | 0.1% | 8.90B | 1 |
| 175 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 56 | -2 | 142,028 | 0.0% | 20.92B | 5 |
| 176 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 54 | 0 | 547,946 | 0.0% | 23.85B | 1 |
| 177 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 46 | -1 | 675 | 0.0% | 6.25B | 2 |
| 178 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 46 | -1 | 3,769 | 0.0% | 8.19B | 1 |
| 179 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 43 | +2 | 1,552 | 0.0% | 31.58B | 2 |
| 180 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 42 | -1 | 426 | 0.0% | 12.25B | 1 |
| 181 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 41 | -14 | 133 | 0.0% | 4.33B | 1 |
| 182 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 40 | 0 | 244 | 0.0% | 4.55B | 1 |
| 183 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 24 | -2 | 181 | 0.0% | 7.24B | 1 |
| 184 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 22 | -3 | 1,491 | 0.0% | 8.03B | 1 |
| 185 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 21 | 0 | 629 | 0.0% | 1.35B | 1 |
| 186 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 17 | -1 | 6,192 | 0.0% | 12.25B | 3 |
| 187 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 6 | -2 | 306,793 | 0.0% | 1.47B | 4 |
| 188 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 893,766 | 0.0% | 186.1M | 4 |
| 189 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | 0 | 68,909 | 0.0% | 7.11B | 1 |
| 190 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 1 | 0 | 2,176 | 0.0% | 47.00B | 2 |
| 191 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 192 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 193 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | -2 | 59,798 | 0.0% | 39.93B | 2 |
| 194 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 195 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0 | 0 | 0 | 0.0% | — | 0 |
| 196 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |
| 197 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 198 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 7,300,161 | 309,863,348 | 27 | 2.4% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 164,106 | 643,956 | 7 | 22.1% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 155,667 | 6,716,350 | 14 | 2.3% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 104,533 | 130,934 | 4 | 45.3% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 59,651 | 6,172,853 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 49,171 | 2,751,343 | 18 | 1.7% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 33,800 | 1,494,855 | 10 | 2.1% |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 21,759 | 594,441 | 13 | 3.1% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,930 | 616,967 | 5 | 2.8% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 13,380 | 1,341,886 | 6 | 0.9% |
| 11 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 12,060 | 874,449 | 3 | 1.2% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,588 | 385,229 | 13 | 2.4% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 9,731 | 89,563 | 4 | 5.1% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 6,881 | 461,939 | 6 | 1.2% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,905 | 211,244 | 3 | 1.9% |
| 16 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,798 | 166,970 | 5 | 2.2% |
| 17 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 5,198 | 1,168,929 | 4 | 0.4% |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,831 | 19,362 | 2 | 4.0% |
| 19 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 4,332 | 86,517 | 2 | 2.3% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 3,873 | 705,735 | 2 | 0.5% |
| 21 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 3,573 | 500,117 | 3 | 0.6% |
| 22 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,540 | 407,539 | 12 | 0.7% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,732 | 109,877 | 2 | 1.3% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,556 | 174,046 | 4 | 0.9% |
| 25 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 2,431 | 665,845 | 2 | 0.3% |
| 26 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,352 | 2,168,203 | 9 | 0.1% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 732 | 94,726 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 169 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,454,717 | 63,493,022 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 160,077 | 507,357 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 103,929 | 118,340 | 13 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.2 | 36,624 | 36,673 | 18 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 24,715 | 4,727,511 | 22 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 20,271 | 760,738 | 24 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 10,690 | 262,344 | 31 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 9,304 | 88,690 | 34 |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,553 | 144,880 | 42 |
| 10 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 5,247 | 29,023 | 48 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,090 | 126,188 | 49 |
| 12 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 4,862 | 113,968 | 51 |
| 13 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 4,459 | 807,257 | 55 |
| 14 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,425 | 160,497 | 56 |
| 15 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 4,332 | 86,517 | 57 |
| 16 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,250 | 50,880 | 58 |
| 17 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,661 | 383,130 | 63 |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,299 | 7,209 | 67 |
| 19 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 3,109 | 61,635 | 68 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,841 | 73,779 | 72 |
| 21 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,213 | 105,477 | 78 |
| 22 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,136 | 98,481 | 79 |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,277 | 60,402 | 93 |
| 24 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,267 | 360,495 | 95 |
| 25 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,257 | 162,053 | 96 |
| 26 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,076 | 181,534 | 108 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 147 | 4,819 | 149 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 114 | 111,782 | 156 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 45.3% | 104,533 | 130,934 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 22.1% | 164,106 | 643,956 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 5.1% | 9,731 | 89,563 | 13 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.0% | 4,831 | 19,362 | 18 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3.1% | 21,759 | 594,441 | 8 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,930 | 616,967 | 9 |
| 7 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,588 | 385,229 | 12 |
| 8 | [mistralai](https://huggingface.co/mistralai) | 2.4% | 7,300,161 | 309,863,348 | 1 |
| 9 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 2.3% | 4,332 | 86,517 | 19 |
| 10 | [speakleash](https://huggingface.co/speakleash) | 2.3% | 155,667 | 6,716,350 | 3 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,798 | 166,970 | 16 |
| 12 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.1% | 33,800 | 1,494,855 | 7 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.9% | 5,905 | 211,244 | 15 |
| 14 | [utter-project](https://huggingface.co/utter-project) | 1.7% | 49,171 | 2,751,343 | 6 |
| 15 | [TildeAI](https://huggingface.co/TildeAI) | 1.3% | 2,732 | 109,877 | 23 |
| 16 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.2% | 12,060 | 874,449 | 11 |
| 17 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.2% | 6,881 | 461,939 | 14 |
| 18 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 59,651 | 6,172,853 | 5 |
| 19 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,556 | 174,046 | 24 |
| 20 | [PleIAs](https://huggingface.co/PleIAs) | 0.9% | 13,380 | 1,341,886 | 10 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.7% | 3,540 | 407,539 | 22 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.6% | 3,573 | 500,117 | 21 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 3,873 | 705,735 | 20 |
| 24 | [LeoLM](https://huggingface.co/LeoLM) | 0.4% | 5,198 | 1,168,929 | 17 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 732 | 94,726 | 27 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.3% | 2,431 | 665,845 | 25 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,352 | 2,168,203 | 26 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 169 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
