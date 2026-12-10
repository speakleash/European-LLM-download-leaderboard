# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-10
- **Generated at:** 2026-12-10T22:14:47Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,275,949 | +23,254 | 62,725,573 | 3.6% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 852,872 | +1,877 | 67,656,100 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 673,983 | +1,329 | 5,157,478 | 12.8% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 642,646 | +1,247 | 7,207,571 | 8.8% | 4.68B | 1 |
| 5 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 361,302 | -21,245 | 46,857,586 | 0.8% | 7.24B | 2 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 323,843 | -1,420 | 33,119,961 | 1.0% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 266,419 | +1,987 | 2,807,623 | 9.2% | 8.92B | 6 |
| 8 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 248,990 | +290 | 6,141,955 | 4.0% | 3.85B | 7 |
| 9 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 187,250 | +4,746 | 5,204,105 | 3.5% | 24.01B | 2 |
| 10 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 165,833 | -8,479 | 476,962 | 28.7% | 12.77B | 4 |
| 11 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 144,168 | +48,491 | 158,558 | 55.8% | — | 2 |
| 12 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 143,350 | +7,959 | 8,749,684 | 1.6% | 8.02B | 1 |
| 13 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 112,989 | -260 | 5,736,811 | 1.9% | 24.01B | 1 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 86,775 | +318 | 7,806,707 | 1.1% | 23.57B | 2 |
| 15 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 83,916 | -1,545 | 16,752,013 | 0.5% | 12.25B | 3 |
| 16 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 81,458 | -12,349 | 4,319,970 | 1.8% | 11.34B | 11 |
| 17 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 73,335 | +3,615 | 85,796 | 39.5% | 31.59B | 6 |
| 18 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 40,604 | +5,754 | 786,401 | 4.6% | 119.40B | 3 |
| 19 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 35,427 | +265 | 11,324,968 | 0.3% | 140.63B | 2 |
| 20 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 27,919 | -755 | 4,719,563 | 0.6% | 8.05B | 2 |
| 21 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 27,417 | +60 | 394,674 | 5.5% | 24.01B | 2 |
| 22 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 24,642 | -562 | 756,251 | 2.9% | 7.77B | 5 |
| 23 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 21,932 | +27 | 282,561 | 5.7% | 4.76B | 8 |
| 24 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 20,962 | -869 | 22,183 | 17.2% | 11.17B | 8 |
| 25 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 17,537 | +386 | 1,138,282 | 1.4% | 127.70B | 2 |
| 26 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,023 | +19 | 816,060 | 1.7% | 11.25B | 10 |
| 27 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 14,369 | -498 | 260,327 | 4.0% | — | 1 |
| 28 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 14,311 | +986 | 14,320 | 12.5% | 11.17B | 8 |
| 29 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,276 | -171 | 4,957,669 | 0.3% | 122.61B | 1 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 12,958 | -341 | 759,237 | 1.5% | 8.90B | 5 |
| 31 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 12,326 | +380 | 99,378 | 6.2% | — | 5 |
| 32 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 9,771 | -221 | 533,872 | 1.5% | 7.24B | 8 |
| 33 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,452 | -85 | 169,678 | 3.5% | 9.15B | 1 |
| 34 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,304 | +203 | 151,168 | 3.7% | — | 2 |
| 35 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,866 | -71 | 5,399,552 | 0.2% | 22.25B | 1 |
| 36 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 8,732 | -202 | 954,315 | 0.8% | 1.66B | 1 |
| 37 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 8,142 | +218 | 29,714 | 6.3% | 3.83B | 5 |
| 38 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 8,053 | -20 | 72,585 | 4.7% | 1.60B | 10 |
| 39 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,408 | -4 | 1,004,606 | 0.7% | 24.26B | 1 |
| 40 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,136 | -92 | 35,633 | 5.3% | 22.64B | 1 |
| 41 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 6,203 | +149 | 84,677 | 3.4% | 9.09B | 1 |
| 42 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,003 | -894 | 504,202 | 1.0% | 9.15B | 1 |
| 43 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 5,917 | -171 | 610,228 | 0.8% | 22.64B | 1 |
| 44 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,839 | +6 | 556,885 | 0.9% | 70.60B | 2 |
| 45 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,510 | -1 | 164,068 | 2.1% | 351.6M | 1 |
| 46 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,503 | +15 | 143,144 | 2.3% | 2.89B | 1 |
| 47 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 5,331 | -26 | 49,975 | 3.6% | 13.29B | 3 |
| 48 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 5,223 | +51 | 136,221 | 2.2% | 7.48B | 10 |
| 49 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 4,969 | -23 | 124,537 | 2.2% | 8.42B | 7 |
| 50 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 4,922 | -338 | 812,018 | 0.5% | 23.57B | 2 |
| 51 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,919 | +64 | 145,425 | 2.0% | 7.40B | 3 |
| 52 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,901 | -122 | 21,379 | 4.0% | 1.51B | 6 |
| 53 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 4,723 | -307 | 60,618 | 2.9% | 8.03B | 7 |
| 54 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 4,680 | +86 | 27,791 | 3.7% | 4.30B | 2 |
| 55 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,365 | -269 | 157,391 | 1.7% | 2.25B | 7 |
| 56 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,357 | +51 | 40,502 | 3.1% | 72.01B | 4 |
| 57 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,357 | -3 | 159,085 | 1.7% | 7.24B | 4 |
| 58 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,178 | -97 | 13,792 | 3.7% | 40.43B | 2 |
| 59 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,864 | +36 | 128,413 | 1.7% | 8.54B | 2 |
| 60 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,796 | +12 | 173,712 | 1.4% | 11.17B | 16 |
| 61 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,775 | +13 | 381,998 | 0.8% | 7.24B | 8 |
| 62 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 3,659 | -176 | 42,131 | 2.6% | 56.7M | 1 |
| 63 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,533 | -866 | 26,949 | 2.8% | 572.6M | 5 |
| 64 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,531 | -90 | 44,475 | 2.4% | 2.61B | 3 |
| 65 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,431 | -5 | 26,042 | 2.7% | 27.43B | 3 |
| 66 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,377 | -4 | 5,050,574 | 0.1% | 122.61B | 1 |
| 67 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,235 | -680 | 5,949 | 3.1% | 3.93B | 2 |
| 68 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,158 | -99 | 23,857 | 2.5% | 12.19B | 2 |
| 69 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,950 | -2 | 99,280 | 1.5% | 2.89B | 1 |
| 70 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,950 | -560 | 57,266 | 1.9% | 7.77B | 3 |
| 71 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,852 | +7 | 72,922 | 1.6% | 14.08B | 1 |
| 72 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,782 | +46 | 91,728 | 1.5% | 2.22B | 1 |
| 73 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,751 | -45 | 105,226 | 1.3% | 30.68B | 1 |
| 74 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,709 | +4 | 97,871 | 1.4% | 8.03B | 10 |
| 75 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,421 | +47 | 159,647 | 0.9% | 23.57B | 2 |
| 76 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,283 | -91 | 421,945 | 0.4% | 353.4M | 1 |
| 77 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,167 | -103 | 403,228 | 0.4% | 3.21B | 1 |
| 78 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,093 | -14 | 3,155 | 2.0% | 9.15B | 2 |
| 79 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,090 | -104 | 418,371 | 0.4% | 1.20B | 1 |
| 80 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,866 | -48 | 82,801 | 1.0% | 7.45B | 1 |
| 81 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,854 | -43 | 110,322 | 0.9% | 7.45B | 1 |
| 82 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,821 | -46 | 53,771 | 1.2% | 9.24B | 4 |
| 83 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,789 | -46 | 360,363 | 0.4% | — | 3 |
| 84 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,786 | +101 | 176,946 | 0.6% | 11.51B | 9 |
| 85 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,739 | -25 | 11,489 | 1.6% | 9.82B | 1 |
| 86 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,699 | -32 | 14,707 | 1.5% | 9.15B | 1 |
| 87 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,697 | -44 | 161,904 | 0.6% | 1.10B | 1 |
| 88 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,696 | -11 | 16,478 | 1.5% | 4.33B | 3 |
| 89 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,668 | -50 | 36,818 | 1.2% | 22.64B | 1 |
| 90 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,644 | -50 | 305,238 | 0.4% | 6.74B | 2 |
| 91 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,632 | -47 | 188,566 | 0.6% | 6.74B | 1 |
| 92 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,601 | -47 | 149,254 | 0.6% | 13.02B | 1 |
| 93 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 1,558 | -307 | 455,867 | 0.3% | 40.43B | 1 |
| 94 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,535 | -1 | 56,372 | 1.0% | 7.24B | 5 |
| 95 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,535 | -60 | 181,458 | 0.5% | 12.25B | 6 |
| 96 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,452 | -2 | 55,052 | 0.9% | 7.24B | 1 |
| 97 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,405 | +734 | 220,598 | 0.4% | 12.19B | 3 |
| 98 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,269 | +4 | 10,811 | 1.1% | 28.84B | 3 |
| 99 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,240 | -5 | 232,108 | 0.4% | 35.13B | 4 |
| 100 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,221 | +7 | 59,963 | 0.8% | 1.35B | 3 |
| 101 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,209 | -6 | 803,545 | 0.1% | — | 3 |
| 102 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,140 | -4 | 97,788 | 0.6% | 1.35B | 8 |
| 103 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 939 | -2 | 87,547 | 0.5% | 9.15B | 1 |
| 104 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 877 | -6 | 672,223 | 0.1% | 7.45B | 2 |
| 105 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 867 | +10 | 46,050 | 0.6% | 12.19B | 2 |
| 106 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 817 | -15 | 45,605 | 0.6% | 12.25B | 3 |
| 107 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 813 | +8 | 57,649 | 0.5% | 7.55B | 1 |
| 108 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 764 | -27 | 24,822 | 0.6% | 11.17B | 5 |
| 109 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 752 | -14 | 2,424 | 0.7% | 608.3M | 1 |
| 110 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 729 | +16 | 729 | 0.7% | 9.09B | 1 |
| 111 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 675 | +4 | 32,517 | 0.5% | 11.17B | 5 |
| 112 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 638 | -11 | 41,659 | 0.5% | 70.55B | 3 |
| 113 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 586 | -7 | 32,418 | 0.4% | 33.12B | 1 |
| 114 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 567 | -6 | 35,206 | 0.4% | 14.03B | 1 |
| 115 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 541 | -6 | 17,589 | 0.5% | 1.54B | 4 |
| 116 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 516 | +2 | 4,241 | 0.5% | 30.68B | 1 |
| 117 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 515 | -31 | 10,208 | 0.5% | 4.30B | 3 |
| 118 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 469 | +19 | 22,676 | 0.4% | 2.61B | 2 |
| 119 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 431 | +5 | 21,301 | 0.4% | 3.20B | 2 |
| 120 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 418 | +7 | 28,438 | 0.3% | 9.24B | 2 |
| 121 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 413 | 0 | 3,398 | 0.4% | 31.59B | 6 |
| 122 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 412 | -10 | 38,327 | 0.3% | 27.23B | 3 |
| 123 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 395 | -8 | 33,321 | 0.3% | 40.43B | 2 |
| 124 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 389 | +7 | 42,351 | 0.3% | 11.17B | 1 |
| 125 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 381 | +1 | 112,890 | 0.2% | 7.29B | 2 |
| 126 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 363 | -20 | 8,853 | 0.3% | 9.57B | 1 |
| 127 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 363 | +17 | 22,557 | 0.3% | 9.24B | 2 |
| 128 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 356 | +4 | 4,820 | 0.3% | 8.03B | 3 |
| 129 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 351 | -27 | 6,018 | 0.3% | 11.51B | 5 |
| 130 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 316 | +1 | 12,563 | 0.3% | 27.23B | 2 |
| 131 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 310 | +1 | 3,227 | 0.3% | 40.43B | 2 |
| 132 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 305 | -19 | 82,330 | 0.2% | 7.04B | 4 |
| 133 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 283 | -1 | 233,927 | 0.1% | — | 2 |
| 134 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 279 | +1 | 16,975 | 0.2% | 7.29B | 2 |
| 135 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 273 | -3 | 70,878 | 0.2% | 8.03B | 3 |
| 136 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 259 | +1 | 2,995 | 0.3% | 3.02B | 1 |
| 137 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 227 | +7 | 322,542 | 0.1% | 7.24B | 2 |
| 138 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 226 | +7 | 44,919 | 0.2% | 7.70B | 5 |
| 139 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 225 | +82 | 2,010 | 0.2% | 852,480 | 2 |
| 140 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 224 | +8 | 39,686 | 0.2% | 7.48B | 2 |
| 141 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 222 | -5 | 12,970 | 0.2% | 70.55B | 2 |
| 142 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 220 | +10 | 107,536 | 0.1% | — | 3 |
| 143 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 213 | -3 | 628 | 0.2% | 437.8M | 1 |
| 144 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 206 | +1 | 1,966 | 0.2% | — | 1 |
| 145 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 186 | +2 | 5,381 | 0.2% | 437.8M | 1 |
| 146 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 155 | -8 | 28,618 | 0.1% | 46.70B | 6 |
| 147 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 141 | 0 | 321 | 0.1% | 437.8M | 1 |
| 148 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 139 | -2 | 387 | 0.1% | 437.8M | 1 |
| 149 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 135 | 0 | 4,603 | 0.1% | — | 1 |
| 150 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 134 | +7 | 1,040 | 0.1% | 7.24B | 1 |
| 151 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 133 | 0 | 423 | 0.1% | 437.8M | 1 |
| 152 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 132 | +9 | 19,858 | 0.1% | 68.98B | 2 |
| 153 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 132 | 0 | 1,455 | 0.1% | 560.9M | 1 |
| 154 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 131 | +5 | 4,775 | 0.1% | — | 1 |
| 155 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 130 | -11 | 29,964 | 0.1% | 1.01B | 1 |
| 156 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 125 | +3 | 7,591 | 0.1% | 31.58B | 6 |
| 157 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 124 | +2 | 78,731 | 0.1% | — | 1 |
| 158 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 122 | 0 | 216 | 0.1% | 3.89B | 1 |
| 159 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 121 | 0 | 111,767 | 0.1% | 7.54B | 3 |
| 160 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 120 | -3 | 1,494 | 0.1% | 1.62B | 1 |
| 161 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 118 | +2 | 38,852 | 0.1% | 70.55B | 3 |
| 162 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 115 | +2 | 2,977 | 0.1% | 4.02B | 2 |
| 163 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 107 | 0 | 3,123 | 0.1% | 2.06B | 1 |
| 164 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 105 | +1 | 1,239 | 0.1% | 380.0M | 1 |
| 165 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 103 | +1 | 5,190 | 0.1% | 70.55B | 3 |
| 166 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 92 | +1 | 5,602 | 0.1% | — | 1 |
| 167 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 86 | +2 | 2,667 | 0.1% | — | 1 |
| 168 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 84 | -1 | 1,450 | 0.1% | 9.66B | 1 |
| 169 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 77 | -2 | 1,692 | 0.1% | 1.64B | 1 |
| 170 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 76 | +1 | 14,865 | 0.1% | 1.35B | 1 |
| 171 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 70 | 0 | 536 | 0.1% | 9.66B | 1 |
| 172 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 63 | +2 | 941 | 0.1% | — | 1 |
| 173 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 62 | +1 | 1,175 | 0.1% | 3.02B | 1 |
| 174 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 60 | 0 | 142,028 | 0.0% | 20.92B | 5 |
| 175 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 58 | 0 | 2,138 | 0.1% | 8.90B | 1 |
| 176 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 57 | -4 | 131 | 0.1% | 4.33B | 1 |
| 177 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 48 | 0 | 547,909 | 0.0% | 23.85B | 1 |
| 178 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 47 | -2 | 663 | 0.0% | 6.25B | 2 |
| 179 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 42 | 0 | 415 | 0.0% | 12.25B | 1 |
| 180 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 37 | -2 | 3,745 | 0.0% | 8.19B | 1 |
| 181 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 34 | 0 | 1,488 | 0.0% | 8.03B | 1 |
| 182 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 33 | 0 | 235 | 0.0% | 4.55B | 1 |
| 183 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 29 | 0 | 625 | 0.0% | 1.35B | 1 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 25 | -1 | 176 | 0.0% | 7.24B | 1 |
| 185 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 15 | 0 | 306,790 | 0.0% | 1.47B | 4 |
| 186 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 8 | 0 | 6,179 | 0.0% | 12.25B | 3 |
| 187 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 8 | 0 | 1,517 | 0.0% | 31.58B | 2 |
| 188 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 7 | 0 | 893,763 | 0.0% | 186.1M | 4 |
| 189 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 190 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 3 | 0 | 68,909 | 0.0% | 7.11B | 1 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,587,472 | 307,365,265 | 27 | 2.1% |
| 2 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 185,494 | 6,654,138 | 14 | 2.7% |
| 3 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 169,469 | 611,926 | 7 | 23.8% |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 73,881 | 98,302 | 4 | 37.3% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 67,649 | 6,154,229 | 7 | 1.1% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 62,570 | 2,741,884 | 18 | 2.2% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 38,540 | 1,483,661 | 10 | 2.4% |
| 8 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,926 | 611,014 | 5 | 2.8% |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 18,732 | 587,726 | 13 | 2.7% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 16,282 | 1,338,074 | 6 | 1.1% |
| 11 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,378 | 381,545 | 13 | 2.4% |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 8,567 | 459,658 | 6 | 1.5% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 6,932 | 85,406 | 4 | 3.7% |
| 14 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,846 | 165,232 | 5 | 2.2% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,419 | 209,142 | 3 | 1.8% |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 4,974 | 17,438 | 2 | 4.2% |
| 17 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 4,930 | 499,724 | 3 | 0.8% |
| 18 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 4,597 | 865,346 | 3 | 0.5% |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 4,178 | 406,681 | 12 | 0.8% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,002 | 704,540 | 2 | 0.5% |
| 21 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,433 | 665,601 | 2 | 0.4% |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,267 | 109,467 | 2 | 1.6% |
| 23 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,934 | 2,167,561 | 9 | 0.1% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,466 | 173,241 | 4 | 0.9% |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 1,844 | 1,164,866 | 4 | 0.1% |
| 26 | [lightonai](https://huggingface.co/lightonai) | LightOn / Inria | FR | 712 | 94,474 | 7 | 0.4% |
| 27 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 305 | 82,330 | 2 | 0.2% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 172 | 727,399 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,275,949 | 62,725,573 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 165,833 | 476,962 | 10 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 81,458 | 4,319,970 | 16 |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 73,335 | 85,796 | 17 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 27,919 | 4,719,563 | 20 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 24,642 | 756,251 | 22 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 14,369 | 260,327 | 27 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 6,203 | 84,677 | 41 |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 350M v1.0 | 5,510 | 164,068 | 45 |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 5,331 | 49,975 | 47 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 4,969 | 124,537 | 49 |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 4,723 | 60,618 | 53 |
| 13 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 4,680 | 27,791 | 54 |
| 14 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,357 | 159,085 | 57 |
| 15 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,775 | 381,998 | 61 |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,235 | 5,949 | 67 |
| 17 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,852 | 72,922 | 71 |
| 18 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,751 | 105,226 | 73 |
| 19 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,709 | 97,871 | 74 |
| 20 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 1,866 | 82,801 | 80 |
| 21 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,789 | 360,363 | 83 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,697 | 161,904 | 87 |
| 23 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,535 | 181,458 | 95 |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,221 | 59,963 | 100 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,209 | 803,545 | 101 |
| 26 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 305 | 82,330 | 132 |
| 27 | [lightonai](https://huggingface.co/lightonai) | PAGnol small | 131 | 4,775 | 154 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 121 | 111,767 | 159 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 37.3% | 73,881 | 98,302 | 4 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 23.8% | 169,469 | 611,926 | 3 |
| 3 | [domyn](https://huggingface.co/domyn) | 4.2% | 4,974 | 17,438 | 16 |
| 4 | [openeurollm](https://huggingface.co/openeurollm) | 3.7% | 6,932 | 85,406 | 13 |
| 5 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,926 | 611,014 | 8 |
| 6 | [speakleash](https://huggingface.co/speakleash) | 2.7% | 185,494 | 6,654,138 | 2 |
| 7 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.7% | 18,732 | 587,726 | 9 |
| 8 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.4% | 38,540 | 1,483,661 | 7 |
| 9 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,378 | 381,545 | 11 |
| 10 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,846 | 165,232 | 14 |
| 11 | [utter-project](https://huggingface.co/utter-project) | 2.2% | 62,570 | 2,741,884 | 6 |
| 12 | [mistralai](https://huggingface.co/mistralai) | 2.1% | 6,587,472 | 307,365,265 | 1 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.8% | 5,419 | 209,142 | 15 |
| 14 | [TildeAI](https://huggingface.co/TildeAI) | 1.6% | 3,267 | 109,467 | 22 |
| 15 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.5% | 8,567 | 459,658 | 12 |
| 16 | [PleIAs](https://huggingface.co/PleIAs) | 1.1% | 16,282 | 1,338,074 | 10 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.1% | 67,649 | 6,154,229 | 5 |
| 18 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,466 | 173,241 | 24 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.8% | 4,178 | 406,681 | 19 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.8% | 4,930 | 499,724 | 17 |
| 21 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,002 | 704,540 | 20 |
| 22 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 4,597 | 865,346 | 18 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | 0.4% | 3,433 | 665,601 | 21 |
| 24 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 712 | 94,474 | 26 |
| 25 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0.2% | 305 | 82,330 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.1% | 1,844 | 1,164,866 | 25 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,934 | 2,167,561 | 23 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 172 | 727,399 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
