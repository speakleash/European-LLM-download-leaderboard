# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-22
- **Generated at:** 2026-12-22T13:47:54Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,434,528 | +1,205 | 63,661,958 | 3.8% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 833,868 | -5,618 | 68,032,573 | 1.2% | 7.24B | 1 |
| 3 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 708,772 | +11,035 | 732,275 | 85.2% | — | 2 |
| 4 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 661,549 | -2,477 | 5,397,226 | 12.0% | 13.95B | 6 |
| 5 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 459,712 | -36,839 | 7,240,665 | 6.3% | 4.68B | 1 |
| 6 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 324,719 | -6,829 | 46,994,056 | 0.7% | 7.24B | 2 |
| 7 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 302,478 | -1,199 | 33,239,422 | 0.9% | 46.70B | 2 |
| 8 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 278,975 | -4,576 | 2,918,416 | 9.2% | 8.92B | 6 |
| 9 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 273,102 | +5,498 | 6,254,016 | 4.3% | 3.85B | 7 |
| 10 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 251,849 | +8,414 | 8,874,473 | 2.8% | 8.02B | 1 |
| 11 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 195,933 | +4,317 | 5,282,218 | 3.6% | 24.01B | 2 |
| 12 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 156,314 | -1,466 | 530,305 | 24.8% | 12.77B | 4 |
| 13 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 103,786 | -36 | 128,849 | 45.4% | 31.59B | 6 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 85,843 | +1,245 | 7,838,279 | 1.1% | 23.57B | 2 |
| 15 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 85,348 | +970 | 5,771,038 | 1.5% | 24.01B | 1 |
| 16 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 79,840 | -633 | 16,787,741 | 0.5% | 12.25B | 3 |
| 17 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 49,663 | +89 | 807,892 | 5.5% | 119.40B | 3 |
| 18 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 40,094 | +1,060 | 40,145 | 28.6% | 11.17B | 8 |
| 19 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 30,951 | -132 | 4,338,134 | 0.7% | 11.34B | 11 |
| 20 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 29,124 | +144 | 406,506 | 5.8% | 24.01B | 2 |
| 21 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 26,046 | -897 | 11,335,785 | 0.2% | 140.63B | 2 |
| 22 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 25,357 | +620 | 4,729,916 | 0.5% | 8.05B | 2 |
| 23 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 23,622 | -91 | 288,877 | 6.1% | 4.76B | 8 |
| 24 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 18,699 | +68 | 1,145,549 | 1.5% | 127.70B | 2 |
| 25 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 18,353 | -79 | 761,130 | 2.1% | 7.77B | 5 |
| 26 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,122 | +7 | 822,987 | 1.7% | 11.25B | 10 |
| 27 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 14,218 | -586 | 24,920 | 11.4% | 11.17B | 8 |
| 28 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,376 | -10 | 4,962,768 | 0.3% | 122.61B | 1 |
| 29 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,253 | +304 | 104,631 | 6.5% | — | 5 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 13,048 | +151 | 765,796 | 1.5% | 8.90B | 5 |
| 31 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 10,216 | +650 | 89,700 | 5.4% | 9.09B | 1 |
| 32 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,924 | +165 | 174,205 | 3.6% | 9.15B | 1 |
| 33 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,861 | -387 | 262,401 | 2.7% | — | 1 |
| 34 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,734 | -64 | 76,290 | 5.5% | 1.60B | 10 |
| 35 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,522 | +230 | 155,271 | 3.7% | — | 2 |
| 36 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 8,607 | +108 | 163,503 | 3.3% | 2.25B | 7 |
| 37 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,125 | -74 | 5,402,491 | 0.1% | 22.25B | 1 |
| 38 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,665 | -54 | 32,915 | 5.8% | 3.83B | 5 |
| 39 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,677 | +197 | 1,007,284 | 0.6% | 24.26B | 1 |
| 40 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 6,625 | -291 | 535,040 | 1.0% | 7.24B | 8 |
| 41 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 6,381 | -46 | 139,162 | 2.7% | 7.48B | 10 |
| 42 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,551 | -12 | 145,433 | 2.3% | 2.89B | 1 |
| 43 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,433 | +2 | 166,317 | 2.0% | 351.6M | 1 |
| 44 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,387 | -2 | 559,081 | 0.8% | 70.60B | 2 |
| 45 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,352 | +6 | 29,278 | 4.1% | 4.30B | 2 |
| 46 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,235 | +31 | 147,307 | 2.1% | 7.40B | 3 |
| 47 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,214 | -26 | 813,995 | 0.6% | 23.57B | 2 |
| 48 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,166 | +21 | 126,582 | 2.3% | 8.42B | 7 |
| 49 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,046 | -69 | 23,696 | 4.1% | 1.51B | 6 |
| 50 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,979 | +199 | 114,286 | 2.3% | 7.45B | 1 |
| 51 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,838 | -63 | 176,084 | 1.8% | 11.17B | 16 |
| 52 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 4,796 | +432 | 86,997 | 2.6% | 7.04B | 4 |
| 53 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 4,705 | +250 | 807,603 | 0.5% | — | 3 |
| 54 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,539 | -258 | 954,915 | 0.4% | 1.66B | 1 |
| 55 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,497 | +66 | 51,301 | 3.0% | 13.29B | 3 |
| 56 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,439 | -119 | 35,864 | 3.3% | 22.64B | 1 |
| 57 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,401 | -21 | 160,922 | 1.7% | 7.24B | 4 |
| 58 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 4,136 | +351 | 675,891 | 0.5% | 7.45B | 2 |
| 59 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,033 | +168 | 41,626 | 2.8% | 72.01B | 4 |
| 60 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 4,008 | +5 | 611,059 | 0.6% | 22.64B | 1 |
| 61 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,859 | +10 | 129,967 | 1.7% | 8.54B | 2 |
| 62 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,777 | +97 | 383,590 | 0.8% | 7.24B | 8 |
| 63 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 3,482 | +115 | 85,270 | 1.9% | 7.45B | 1 |
| 64 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,471 | +117 | 26,831 | 2.7% | 27.43B | 3 |
| 65 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 3,388 | +276 | 62,214 | 2.1% | 8.03B | 7 |
| 66 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,317 | +68 | 7,370 | 3.1% | 3.93B | 2 |
| 67 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,298 | -1 | 5,052,002 | 0.1% | 122.61B | 1 |
| 68 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,921 | +5 | 45,368 | 2.0% | 2.61B | 3 |
| 69 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,875 | -10 | 100,446 | 1.4% | 2.89B | 1 |
| 70 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,863 | +35 | 43,133 | 2.0% | 56.7M | 1 |
| 71 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,841 | -4 | 74,049 | 1.6% | 14.08B | 1 |
| 72 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,828 | +68 | 24,606 | 2.3% | 12.19B | 2 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,774 | -8 | 92,853 | 1.4% | 2.22B | 1 |
| 74 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,434 | -66 | 504,901 | 0.4% | 9.15B | 1 |
| 75 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,429 | +24 | 160,185 | 0.9% | 23.57B | 2 |
| 76 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,411 | +20 | 58,303 | 1.5% | 7.77B | 3 |
| 77 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,331 | +528 | 17,769 | 2.0% | 4.33B | 3 |
| 78 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 2,270 | -162 | 27,663 | 1.8% | 572.6M | 5 |
| 79 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,230 | +8 | 98,724 | 1.1% | 8.03B | 10 |
| 80 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,126 | -12 | 105,590 | 1.0% | 30.68B | 1 |
| 81 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,031 | +12 | 422,838 | 0.4% | 353.4M | 1 |
| 82 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,873 | -5 | 11,549 | 1.7% | 28.84B | 3 |
| 83 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,822 | +26 | 177,493 | 0.7% | 11.51B | 9 |
| 84 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,789 | -22 | 3,609 | 1.7% | 9.15B | 2 |
| 85 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,763 | +27 | 221,234 | 0.5% | 12.19B | 3 |
| 86 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,674 | +9 | 419,020 | 0.3% | 1.20B | 1 |
| 87 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,636 | +17 | 47,177 | 1.1% | 12.19B | 2 |
| 88 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 1,601 | +3 | 403,798 | 0.3% | 3.21B | 1 |
| 89 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,512 | +7 | 12,281 | 1.3% | 9.82B | 1 |
| 90 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,507 | -12 | 56,977 | 1.0% | 7.24B | 5 |
| 91 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,431 | -5 | 55,619 | 0.9% | 7.24B | 1 |
| 92 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,319 | +17 | 14,217 | 1.2% | 40.43B | 2 |
| 93 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,266 | +6 | 232,668 | 0.4% | 35.13B | 4 |
| 94 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,219 | -11 | 60,506 | 0.8% | 1.35B | 3 |
| 95 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,195 | +51 | 456,354 | 0.2% | 40.43B | 1 |
| 96 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,153 | -67 | 54,017 | 0.7% | 9.24B | 4 |
| 97 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,148 | +5 | 2,971 | 1.1% | 852,480 | 2 |
| 98 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,144 | -24 | 98,269 | 0.6% | 1.35B | 8 |
| 99 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,124 | -51 | 360,535 | 0.2% | — | 3 |
| 100 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,122 | -41 | 162,096 | 0.4% | 1.10B | 1 |
| 101 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,121 | -1 | 25,506 | 0.9% | 11.17B | 5 |
| 102 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,082 | -42 | 36,997 | 0.8% | 22.64B | 1 |
| 103 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,067 | -6 | 33,181 | 0.8% | 11.17B | 5 |
| 104 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,045 | -46 | 188,739 | 0.4% | 6.74B | 1 |
| 105 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,025 | -49 | 305,388 | 0.3% | 6.74B | 2 |
| 106 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,022 | +18 | 58,227 | 0.6% | 7.55B | 1 |
| 107 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 993 | -48 | 149,399 | 0.4% | 13.02B | 1 |
| 108 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 980 | -20 | 14,898 | 0.9% | 9.15B | 1 |
| 109 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 923 | -54 | 181,562 | 0.3% | 12.25B | 6 |
| 110 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 904 | -2 | 29,028 | 0.7% | 9.24B | 2 |
| 111 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 885 | +3 | 23,205 | 0.7% | 9.24B | 2 |
| 112 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 866 | +25 | 2,829 | 0.8% | 608.3M | 1 |
| 113 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 817 | -23 | 45,971 | 0.6% | 12.25B | 3 |
| 114 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 812 | 0 | 6,676 | 0.8% | 11.51B | 5 |
| 115 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 806 | +28 | 88,087 | 0.4% | 9.15B | 1 |
| 116 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 801 | +21 | 23,166 | 0.7% | 2.61B | 2 |
| 117 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 614 | +1 | 32,683 | 0.5% | 33.12B | 1 |
| 118 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 608 | +12 | 12,961 | 0.5% | 27.23B | 2 |
| 119 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 557 | -6 | 35,450 | 0.4% | 14.03B | 1 |
| 120 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 555 | -5 | 21,603 | 0.5% | 3.20B | 2 |
| 121 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 549 | +1 | 41,865 | 0.4% | 70.55B | 3 |
| 122 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 526 | +8 | 4,449 | 0.5% | 30.68B | 1 |
| 123 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 513 | +7 | 3,411 | 0.5% | 4.02B | 2 |
| 124 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 509 | -2 | 33,545 | 0.4% | 40.43B | 2 |
| 125 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 449 | -7 | 17,722 | 0.4% | 1.54B | 4 |
| 126 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 442 | 0 | 3,435 | 0.4% | 31.59B | 6 |
| 127 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 432 | -11 | 39,971 | 0.3% | 7.48B | 2 |
| 128 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 417 | +18 | 42,482 | 0.3% | 11.17B | 1 |
| 129 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 405 | +2 | 3,388 | 0.4% | 40.43B | 2 |
| 130 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 405 | +12 | 9,081 | 0.4% | 9.57B | 1 |
| 131 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 386 | +4 | 113,045 | 0.2% | 7.29B | 2 |
| 132 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 360 | -9 | 10,325 | 0.3% | 4.30B | 3 |
| 133 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 344 | -3 | 45,117 | 0.2% | 7.70B | 5 |
| 134 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 332 | +34 | 17,102 | 0.3% | 7.29B | 2 |
| 135 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 309 | +8 | 234,066 | 0.1% | — | 2 |
| 136 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 286 | +31 | 13,099 | 0.3% | 70.55B | 2 |
| 137 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 281 | +1 | 71,031 | 0.2% | 8.03B | 3 |
| 138 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 262 | +4 | 107,685 | 0.1% | — | 3 |
| 139 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 246 | -10 | 4,869 | 0.2% | 8.03B | 3 |
| 140 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 229 | +2 | 3,028 | 0.2% | 3.02B | 1 |
| 141 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 227 | +4 | 2,077 | 0.2% | — | 1 |
| 142 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 224 | -11 | 38,376 | 0.2% | 27.23B | 3 |
| 143 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 210 | -6 | 322,617 | 0.0% | 7.24B | 2 |
| 144 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 176 | +8 | 4,684 | 0.2% | — | 1 |
| 145 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 175 | +5 | 19,971 | 0.1% | 68.98B | 2 |
| 146 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 171 | -1 | 28,714 | 0.1% | 46.70B | 6 |
| 147 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 161 | 0 | 641 | 0.2% | 437.8M | 1 |
| 148 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 159 | +13 | 1,087 | 0.2% | 7.24B | 1 |
| 149 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 143 | 0 | 1,485 | 0.1% | 560.9M | 1 |
| 150 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 139 | +15 | 5,270 | 0.1% | 70.55B | 3 |
| 151 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 139 | -3 | 4,822 | 0.1% | — | 1 |
| 152 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 139 | 0 | 5,402 | 0.1% | 437.8M | 1 |
| 153 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 125 | +31 | 30,033 | 0.1% | 1.01B | 1 |
| 154 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 119 | 0 | 7,607 | 0.1% | 31.58B | 6 |
| 155 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 115 | -1 | 405 | 0.1% | 437.8M | 1 |
| 156 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 114 | 0 | 111,782 | 0.1% | 7.54B | 3 |
| 157 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 113 | +1 | 78,773 | 0.1% | — | 1 |
| 158 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 109 | 0 | 337 | 0.1% | 437.8M | 1 |
| 159 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 107 | -1 | 1,534 | 0.1% | 1.62B | 1 |
| 160 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 103 | -1 | 434 | 0.1% | 437.8M | 1 |
| 161 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 99 | -1 | 1,273 | 0.1% | 380.0M | 1 |
| 162 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 91 | +2 | 5,648 | 0.1% | — | 1 |
| 163 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 85 | +4 | 3,153 | 0.1% | 2.06B | 1 |
| 164 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 84 | -2 | 234 | 0.1% | 3.89B | 1 |
| 165 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 81 | 0 | 982 | 0.1% | — | 1 |
| 166 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 80 | -4 | 38,885 | 0.1% | 70.55B | 3 |
| 167 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 80 | +2 | 1,475 | 0.1% | 9.66B | 1 |
| 168 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 77 | -1 | 1,214 | 0.1% | 3.02B | 1 |
| 169 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 76 | 0 | 1,727 | 0.1% | 1.64B | 1 |
| 170 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 62 | +9 | 2,693 | 0.1% | — | 1 |
| 171 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 54 | -3 | 14,884 | 0.0% | 1.35B | 1 |
| 172 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 54 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 173 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 54 | +1 | 2,167 | 0.1% | 8.90B | 1 |
| 174 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 50 | +8 | 686 | 0.0% | 6.25B | 2 |
| 175 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 44 | +1 | 3,770 | 0.0% | 8.19B | 1 |
| 176 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 43 | 0 | 1,552 | 0.0% | 31.58B | 2 |
| 177 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 43 | -16 | 550 | 0.0% | 9.66B | 1 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 42 | -3 | 547,946 | 0.0% | 23.85B | 1 |
| 179 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 37 | -2 | 427 | 0.0% | 12.25B | 1 |
| 180 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 37 | 0 | 246 | 0.0% | 4.55B | 1 |
| 181 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 21 | +5 | 6,197 | 0.0% | 12.25B | 3 |
| 182 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 20 | -1 | 182 | 0.0% | 7.24B | 1 |
| 183 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 19 | +1 | 632 | 0.0% | 1.35B | 1 |
| 184 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 19 | 0 | 1,493 | 0.0% | 8.03B | 1 |
| 185 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 8 | -17 | 135 | 0.0% | 4.33B | 1 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 7,162,118 | 310,383,399 | 27 | 2.3% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 160,070 | 667,071 | 7 | 20.9% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 157,824 | 6,726,977 | 14 | 2.3% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 104,390 | 141,443 | 4 | 43.2% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 62,806 | 6,180,693 | 7 | 1.0% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 43,764 | 2,753,498 | 18 | 1.5% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 32,947 | 1,497,063 | 10 | 2.1% |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 23,170 | 596,951 | 13 | 3.3% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 20,203 | 619,057 | 5 | 2.8% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 13,532 | 1,342,919 | 6 | 0.9% |
| 11 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 12,597 | 875,447 | 3 | 1.3% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,517 | 386,269 | 13 | 2.4% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 10,216 | 89,700 | 4 | 5.4% |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 7,396 | 463,107 | 6 | 1.3% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,942 | 211,670 | 3 | 1.9% |
| 16 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,744 | 167,517 | 5 | 2.1% |
| 17 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 5,451 | 1,169,325 | 4 | 0.4% |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,829 | 19,651 | 2 | 4.0% |
| 19 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 4,796 | 86,997 | 2 | 2.6% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 3,987 | 706,207 | 2 | 0.5% |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 3,380 | 407,843 | 12 | 0.7% |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 3,160 | 500,234 | 3 | 0.5% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 2,652 | 110,039 | 2 | 1.3% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,453 | 2,168,467 | 9 | 0.1% |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,436 | 174,291 | 4 | 0.9% |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 2,149 | 665,923 | 2 | 0.3% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 706 | 94,759 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 157 | 727,452 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,434,528 | 63,661,958 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 156,314 | 530,305 | 12 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 103,786 | 128,849 | 13 |
| 4 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.2 | 40,094 | 40,145 | 18 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 25,357 | 4,729,916 | 22 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 18,353 | 761,130 | 25 |
| 7 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 10,216 | 89,700 | 31 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-9B-Instruct (2512) | 9,924 | 174,205 | 32 |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,551 | 145,433 | 42 |
| 10 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 5,352 | 29,278 | 45 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,166 | 126,582 | 48 |
| 12 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (commercial) | 4,979 | 114,286 | 50 |
| 13 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 4,796 | 86,997 | 52 |
| 14 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 4,705 | 807,603 | 53 |
| 15 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,497 | 51,301 | 55 |
| 16 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,401 | 160,922 | 57 |
| 17 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,777 | 383,590 | 62 |
| 18 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 3,388 | 62,214 | 65 |
| 19 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,317 | 7,370 | 66 |
| 20 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,841 | 74,049 | 71 |
| 21 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,230 | 98,724 | 79 |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,126 | 105,590 | 80 |
| 23 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,219 | 60,506 | 94 |
| 24 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,124 | 360,535 | 99 |
| 25 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,122 | 162,096 | 100 |
| 26 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 923 | 181,562 | 109 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 139 | 4,822 | 151 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 114 | 111,782 | 156 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 43.2% | 104,390 | 141,443 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 20.9% | 160,070 | 667,071 | 2 |
| 3 | [openeurollm](https://huggingface.co/openeurollm) | 5.4% | 10,216 | 89,700 | 13 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.0% | 4,829 | 19,651 | 18 |
| 5 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3.3% | 23,170 | 596,951 | 8 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 20,203 | 619,057 | 9 |
| 7 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 2.6% | 4,796 | 86,997 | 19 |
| 8 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,517 | 386,269 | 12 |
| 9 | [speakleash](https://huggingface.co/speakleash) | 2.3% | 157,824 | 6,726,977 | 3 |
| 10 | [mistralai](https://huggingface.co/mistralai) | 2.3% | 7,162,118 | 310,383,399 | 1 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.1% | 5,744 | 167,517 | 16 |
| 12 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.1% | 32,947 | 1,497,063 | 7 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.9% | 5,942 | 211,670 | 15 |
| 14 | [utter-project](https://huggingface.co/utter-project) | 1.5% | 43,764 | 2,753,498 | 6 |
| 15 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.3% | 7,396 | 463,107 | 14 |
| 16 | [openGPT-X](https://huggingface.co/openGPT-X) | 1.3% | 12,597 | 875,447 | 11 |
| 17 | [TildeAI](https://huggingface.co/TildeAI) | 1.3% | 2,652 | 110,039 | 23 |
| 18 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.0% | 62,806 | 6,180,693 | 5 |
| 19 | [PleIAs](https://huggingface.co/PleIAs) | 0.9% | 13,532 | 1,342,919 | 10 |
| 20 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,436 | 174,291 | 25 |
| 21 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.7% | 3,380 | 407,843 | 21 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.5% | 3,160 | 500,234 | 22 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 3,987 | 706,207 | 20 |
| 24 | [LeoLM](https://huggingface.co/LeoLM) | 0.4% | 5,451 | 1,169,325 | 17 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 706 | 94,759 | 27 |
| 26 | [Voicelab](https://huggingface.co/Voicelab) | 0.3% | 2,149 | 665,923 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,453 | 2,168,467 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 157 | 727,452 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
