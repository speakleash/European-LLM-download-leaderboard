# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-08
- **Generated at:** 2026-12-08T17:56:45Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,203,705 | -4,891 | 62,494,976 | 3.5% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 852,476 | -3,352 | 67,587,911 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 672,459 | -4,792 | 5,108,283 | 12.9% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 641,052 | +5,587 | 7,200,156 | 8.8% | 4.68B | 1 |
| 5 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 406,422 | -3,190 | 46,845,446 | 0.9% | 7.24B | 2 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 324,477 | -2,500 | 33,097,015 | 1.0% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 260,868 | +6,468 | 2,787,527 | 9.0% | 8.92B | 6 |
| 8 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 245,026 | +5,467 | 6,123,420 | 3.9% | 3.85B | 7 |
| 9 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 182,922 | -8,766 | 476,625 | 31.7% | 12.77B | 4 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 179,493 | +3,983 | 5,184,071 | 3.4% | 24.01B | 2 |
| 11 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 127,223 | +7,060 | 8,727,008 | 1.4% | 8.02B | 1 |
| 12 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 111,811 | +680 | 5,729,497 | 1.9% | 24.01B | 1 |
| 13 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 105,647 | -9,677 | 4,319,304 | 2.4% | 11.34B | 11 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 85,856 | +1,892 | 7,800,713 | 1.1% | 23.57B | 2 |
| 15 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 84,761 | -5,057 | 16,744,415 | 0.5% | 12.25B | 3 |
| 16 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 66,049 | +2,921 | 78,510 | 37.0% | 31.59B | 6 |
| 17 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 35,280 | -3 | 11,320,857 | 0.3% | 140.63B | 2 |
| 18 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 31,931 | +272 | 775,046 | 3.6% | 119.40B | 3 |
| 19 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 28,173 | -17 | 4,717,500 | 0.6% | 8.05B | 2 |
| 20 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 26,941 | +643 | 392,887 | 5.5% | 24.01B | 2 |
| 21 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 25,552 | -143 | 755,137 | 3.0% | 7.77B | 5 |
| 22 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 24,397 | +899 | 37,560 | 17.7% | — | 2 |
| 23 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 21,921 | -29 | 281,875 | 5.7% | 4.76B | 8 |
| 24 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 21,571 | +166 | 21,577 | 17.7% | 11.17B | 8 |
| 25 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 16,855 | +289 | 1,136,604 | 1.4% | 127.70B | 2 |
| 26 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,987 | -73 | 815,070 | 1.7% | 11.25B | 10 |
| 27 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 15,092 | -144 | 260,292 | 4.2% | — | 1 |
| 28 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,500 | -11 | 4,957,000 | 0.3% | 122.61B | 1 |
| 29 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 12,992 | -83 | 758,390 | 1.5% | 8.90B | 5 |
| 30 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 12,550 | +692 | 12,554 | 11.2% | 11.17B | 8 |
| 31 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 11,605 | +330 | 98,014 | 5.9% | — | 5 |
| 32 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,260 | -339 | 533,716 | 1.6% | 7.24B | 8 |
| 33 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,649 | -136 | 169,624 | 3.6% | 9.15B | 1 |
| 34 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,140 | -187 | 954,204 | 0.9% | 1.66B | 1 |
| 35 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,962 | -33 | 5,399,059 | 0.2% | 22.25B | 1 |
| 36 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,875 | +169 | 150,090 | 3.5% | — | 2 |
| 37 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 7,968 | +5 | 71,510 | 4.6% | 1.60B | 10 |
| 38 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,399 | -215 | 503,998 | 1.2% | 9.15B | 1 |
| 39 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,326 | -343 | 35,623 | 5.4% | 22.64B | 1 |
| 40 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,263 | +82 | 1,004,088 | 0.7% | 24.26B | 1 |
| 41 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,146 | -113 | 28,439 | 5.6% | 3.83B | 5 |
| 42 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,256 | -114 | 610,137 | 0.9% | 22.64B | 1 |
| 43 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 5,830 | -770 | 83,641 | 3.2% | 9.09B | 1 |
| 44 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,792 | -19 | 556,574 | 0.9% | 70.60B | 2 |
| 45 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,502 | -34 | 163,689 | 2.1% | 351.6M | 1 |
| 46 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,465 | -35 | 142,716 | 2.3% | 2.89B | 1 |
| 47 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 5,352 | +58 | 49,851 | 3.6% | 13.29B | 3 |
| 48 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 5,255 | +135 | 157,172 | 2.0% | 2.25B | 7 |
| 49 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,219 | +51 | 811,674 | 0.6% | 23.57B | 2 |
| 50 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 5,193 | -83 | 135,911 | 2.2% | 7.48B | 10 |
| 51 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 5,124 | -59 | 60,268 | 3.2% | 8.03B | 7 |
| 52 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,039 | -552 | 124,255 | 2.2% | 8.42B | 7 |
| 53 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,938 | -1 | 145,084 | 2.0% | 7.40B | 3 |
| 54 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,485 | +4 | 20,442 | 3.7% | 1.51B | 6 |
| 55 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,480 | -120 | 26,806 | 3.5% | 572.6M | 5 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,351 | -41 | 158,781 | 1.7% | 7.24B | 4 |
| 57 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,304 | +214 | 40,192 | 3.1% | 72.01B | 4 |
| 58 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,258 | +49 | 13,713 | 3.7% | 40.43B | 2 |
| 59 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,192 | +53 | 42,021 | 3.0% | 56.7M | 1 |
| 60 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,920 | +44 | 5,827 | 3.7% | 3.93B | 2 |
| 61 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,895 | +189 | 26,597 | 3.1% | 4.30B | 2 |
| 62 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,881 | -9 | 57,170 | 2.5% | 7.77B | 3 |
| 63 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,797 | -7 | 128,082 | 1.7% | 8.54B | 2 |
| 64 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,753 | -47 | 381,749 | 0.8% | 7.24B | 8 |
| 65 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,737 | -34 | 173,481 | 1.4% | 11.17B | 16 |
| 66 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,670 | -52 | 44,362 | 2.5% | 2.61B | 3 |
| 67 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,407 | -48 | 25,984 | 2.7% | 27.43B | 3 |
| 68 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,344 | -34 | 5,050,348 | 0.1% | 122.61B | 1 |
| 69 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,209 | +15 | 23,719 | 2.6% | 12.19B | 2 |
| 70 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,949 | -31 | 99,077 | 1.5% | 2.89B | 1 |
| 71 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,885 | -19 | 72,720 | 1.7% | 14.08B | 1 |
| 72 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,820 | -19 | 105,142 | 1.4% | 30.68B | 1 |
| 73 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,719 | -14 | 91,478 | 1.4% | 2.22B | 1 |
| 74 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,696 | -38 | 97,747 | 1.4% | 8.03B | 10 |
| 75 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,384 | -18 | 421,821 | 0.5% | 353.4M | 1 |
| 76 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,358 | +174 | 159,507 | 0.9% | 23.57B | 2 |
| 77 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,270 | +3 | 403,124 | 0.5% | 3.21B | 1 |
| 78 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,237 | -32 | 418,263 | 0.4% | 1.20B | 1 |
| 79 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,124 | +16 | 455,777 | 0.4% | 40.43B | 1 |
| 80 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,114 | -52 | 3,133 | 2.0% | 9.15B | 2 |
| 81 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,957 | -53 | 82,750 | 1.1% | 7.45B | 1 |
| 82 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,937 | -50 | 110,265 | 0.9% | 7.45B | 1 |
| 83 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,904 | -60 | 53,720 | 1.2% | 9.24B | 4 |
| 84 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,881 | -56 | 360,321 | 0.4% | — | 3 |
| 85 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,805 | +22 | 11,442 | 1.6% | 9.82B | 1 |
| 86 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,786 | -55 | 161,864 | 0.7% | 1.10B | 1 |
| 87 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,784 | -35 | 14,698 | 1.6% | 9.15B | 1 |
| 88 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,761 | -52 | 36,778 | 1.3% | 22.64B | 1 |
| 89 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,737 | -57 | 305,201 | 0.4% | 6.74B | 2 |
| 90 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,723 | -54 | 188,527 | 0.6% | 6.74B | 1 |
| 91 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,702 | +8 | 16,435 | 1.5% | 4.33B | 3 |
| 92 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,693 | -58 | 149,220 | 0.7% | 13.02B | 1 |
| 93 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,690 | +471 | 176,768 | 0.6% | 11.51B | 9 |
| 94 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,634 | -60 | 181,432 | 0.6% | 12.25B | 6 |
| 95 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,535 | -14 | 56,264 | 1.0% | 7.24B | 5 |
| 96 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,498 | +3 | 10,781 | 1.4% | 28.84B | 3 |
| 97 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,453 | -16 | 54,950 | 0.9% | 7.24B | 1 |
| 98 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,237 | -50 | 232,017 | 0.4% | 35.13B | 4 |
| 99 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,225 | +11 | 59,885 | 0.8% | 1.35B | 3 |
| 100 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,206 | -11 | 803,460 | 0.1% | — | 3 |
| 101 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,117 | +8 | 97,716 | 0.6% | 1.35B | 8 |
| 102 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 950 | +3 | 87,535 | 0.5% | 9.15B | 1 |
| 103 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 882 | +10 | 672,161 | 0.1% | 7.45B | 2 |
| 104 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 864 | -10 | 45,965 | 0.6% | 12.19B | 2 |
| 105 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 840 | -35 | 45,541 | 0.6% | 12.25B | 3 |
| 106 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 798 | +38 | 57,593 | 0.5% | 7.55B | 1 |
| 107 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 779 | +1 | 2,382 | 0.8% | 608.3M | 1 |
| 108 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 724 | -15 | 24,732 | 0.6% | 11.17B | 5 |
| 109 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 692 | +23 | 692 | 0.7% | 9.09B | 1 |
| 110 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 655 | +12 | 219,837 | 0.2% | 12.19B | 3 |
| 111 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 629 | -34 | 41,603 | 0.4% | 70.55B | 3 |
| 112 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 615 | -18 | 32,422 | 0.5% | 11.17B | 5 |
| 113 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 598 | -7 | 32,376 | 0.5% | 33.12B | 1 |
| 114 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 572 | -41 | 10,191 | 0.5% | 4.30B | 3 |
| 115 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 569 | -13 | 35,168 | 0.4% | 14.03B | 1 |
| 116 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 548 | -12 | 17,552 | 0.5% | 1.54B | 4 |
| 117 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 500 | -4 | 4,183 | 0.5% | 30.68B | 1 |
| 118 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 460 | -2 | 22,651 | 0.4% | 2.61B | 2 |
| 119 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 426 | +17 | 38,323 | 0.3% | 27.23B | 3 |
| 120 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 413 | +52 | 3,398 | 0.4% | 31.59B | 6 |
| 121 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 408 | -4 | 33,308 | 0.3% | 40.43B | 2 |
| 122 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 408 | +11 | 21,242 | 0.3% | 3.20B | 2 |
| 123 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 402 | +4 | 28,402 | 0.3% | 9.24B | 2 |
| 124 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 399 | -18 | 8,847 | 0.4% | 9.57B | 1 |
| 125 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 388 | -1 | 6,002 | 0.4% | 11.51B | 5 |
| 126 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 379 | +21 | 112,869 | 0.2% | 7.29B | 2 |
| 127 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 374 | -9 | 42,328 | 0.3% | 11.17B | 1 |
| 128 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 351 | -9 | 4,805 | 0.3% | 8.03B | 3 |
| 129 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 337 | -16 | 82,308 | 0.2% | 7.04B | 4 |
| 130 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 336 | +6 | 22,524 | 0.3% | 9.24B | 2 |
| 131 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 313 | +23 | 12,554 | 0.3% | 27.23B | 2 |
| 132 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 307 | -3 | 3,211 | 0.3% | 40.43B | 2 |
| 133 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 286 | +13 | 16,965 | 0.2% | 7.29B | 2 |
| 134 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 285 | -9 | 233,909 | 0.1% | — | 2 |
| 135 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 274 | +2 | 70,859 | 0.2% | 8.03B | 3 |
| 136 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 254 | +12 | 2,988 | 0.2% | 3.02B | 1 |
| 137 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 225 | +10 | 12,956 | 0.2% | 70.55B | 2 |
| 138 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 220 | -4 | 44,902 | 0.2% | 7.70B | 5 |
| 139 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 220 | -9 | 322,527 | 0.1% | 7.24B | 2 |
| 140 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 216 | +13 | 624 | 0.2% | 437.8M | 1 |
| 141 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 212 | -1 | 39,671 | 0.2% | 7.48B | 2 |
| 142 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 202 | -2 | 107,515 | 0.1% | — | 3 |
| 143 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 198 | +1 | 1,957 | 0.2% | — | 1 |
| 144 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 184 | -4 | 5,378 | 0.2% | 437.8M | 1 |
| 145 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 159 | -6 | 28,608 | 0.1% | 46.70B | 6 |
| 146 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 145 | +3 | 29,958 | 0.1% | 1.01B | 1 |
| 147 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 142 | -1 | 318 | 0.1% | 437.8M | 1 |
| 148 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 142 | +1 | 384 | 0.1% | 437.8M | 1 |
| 149 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 135 | +40 | 1,917 | 0.1% | 852,480 | 2 |
| 150 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 135 | -9 | 4,594 | 0.1% | — | 1 |
| 151 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 133 | 0 | 214 | 0.1% | 3.89B | 1 |
| 152 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 133 | 0 | 421 | 0.1% | 437.8M | 1 |
| 153 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 130 | 0 | 1,453 | 0.1% | 560.9M | 1 |
| 154 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 128 | -7 | 1,490 | 0.1% | 1.62B | 1 |
| 155 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 125 | +14 | 1,031 | 0.1% | 7.24B | 1 |
| 156 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 122 | 0 | 7,588 | 0.1% | 31.58B | 6 |
| 157 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 121 | 0 | 111,767 | 0.1% | 7.54B | 3 |
| 158 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 117 | -5 | 78,720 | 0.1% | — | 1 |
| 159 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 114 | -7 | 19,840 | 0.1% | 68.98B | 2 |
| 160 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 111 | -3 | 38,839 | 0.1% | 70.55B | 3 |
| 161 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 111 | -6 | 2,969 | 0.1% | 4.02B | 2 |
| 162 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 106 | +2 | 4,747 | 0.1% | — | 1 |
| 163 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 100 | -3 | 3,114 | 0.1% | 2.06B | 1 |
| 164 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 99 | -1 | 1,232 | 0.1% | 380.0M | 1 |
| 165 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 98 | +14 | 5,179 | 0.1% | 70.55B | 3 |
| 166 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 89 | 0 | 5,597 | 0.1% | — | 1 |
| 167 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 83 | -5 | 1,446 | 0.1% | 9.66B | 1 |
| 168 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 79 | -8 | 1,688 | 0.1% | 1.64B | 1 |
| 169 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 78 | -1 | 2,657 | 0.1% | — | 1 |
| 170 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 73 | -3 | 14,858 | 0.1% | 1.35B | 1 |
| 171 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 71 | -3 | 533 | 0.1% | 9.66B | 1 |
| 172 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 63 | 0 | 131 | 0.1% | 4.33B | 1 |
| 173 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 61 | -2 | 1,171 | 0.1% | 3.02B | 1 |
| 174 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 58 | -8 | 2,134 | 0.1% | 8.90B | 1 |
| 175 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 56 | -1 | 932 | 0.1% | — | 1 |
| 176 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 48 | 0 | 142,016 | 0.0% | 20.92B | 5 |
| 177 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 48 | 0 | 547,909 | 0.0% | 23.85B | 1 |
| 178 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 47 | -5 | 661 | 0.0% | 6.25B | 2 |
| 179 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 41 | +1 | 412 | 0.0% | 12.25B | 1 |
| 180 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 38 | -1 | 3,743 | 0.0% | 8.19B | 1 |
| 181 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 35 | -1 | 1,487 | 0.0% | 8.03B | 1 |
| 182 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 33 | +8 | 233 | 0.0% | 4.55B | 1 |
| 183 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 28 | 0 | 173 | 0.0% | 7.24B | 1 |
| 184 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 26 | 0 | 620 | 0.0% | 1.35B | 1 |
| 185 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 17 | 0 | 306,790 | 0.0% | 1.47B | 4 |
| 186 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 8 | 0 | 1,517 | 0.0% | 31.58B | 2 |
| 187 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 6 | 0 | 893,762 | 0.0% | 186.1M | 4 |
| 188 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 5 | 0 | 6,176 | 0.0% | 12.25B | 3 |
| 189 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 190 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 3 | 0 | 2,175 | 0.0% | 47.00B | 2 |
| 191 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 192 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 193 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 194 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 68,906 | 0.0% | 7.11B | 1 |
| 195 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0 | 0 | 0 | 0.0% | — | 0 |
| 196 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |
| 197 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 198 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,392,294 | 306,727,766 | 27 | 2.1% |
| 2 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 208,625 | 6,647,250 | 14 | 3.1% |
| 3 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 186,541 | 611,336 | 7 | 26.2% |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 67,372 | 6,148,343 | 7 | 1.1% |
| 5 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 66,592 | 91,013 | 4 | 34.9% |
| 6 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 66,187 | 2,741,140 | 18 | 2.3% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 41,928 | 1,482,026 | 10 | 2.7% |
| 8 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,847 | 609,529 | 5 | 2.8% |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 17,406 | 585,283 | 13 | 2.5% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 17,214 | 1,337,462 | 6 | 1.2% |
| 11 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,374 | 380,800 | 13 | 2.4% |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 8,955 | 459,025 | 6 | 1.6% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 6,522 | 84,333 | 4 | 3.5% |
| 14 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,833 | 164,776 | 5 | 2.2% |
| 15 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,725 | 17,269 | 2 | 4.9% |
| 16 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,471 | 208,828 | 3 | 1.8% |
| 17 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,202 | 499,611 | 3 | 0.9% |
| 18 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 4,776 | 865,176 | 3 | 0.5% |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 4,345 | 406,485 | 12 | 0.9% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 3,973 | 704,276 | 2 | 0.5% |
| 21 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,618 | 665,522 | 2 | 0.5% |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,320 | 109,325 | 2 | 1.6% |
| 23 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,898 | 2,167,412 | 9 | 0.1% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,441 | 173,079 | 4 | 0.9% |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 1,807 | 1,164,724 | 4 | 0.1% |
| 26 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 674 | 94,406 | 7 | 0.3% |
| 27 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 337 | 82,308 | 2 | 0.2% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 172 | 727,399 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,203,705 | 62,494,976 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 182,922 | 476,625 | 9 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 105,647 | 4,319,304 | 13 |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 66,049 | 78,510 | 16 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 28,173 | 4,717,500 | 19 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 25,552 | 755,137 | 21 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 15,092 | 260,292 | 27 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 5,830 | 83,641 | 43 |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 350M v1.0 | 5,502 | 163,689 | 45 |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 5,352 | 49,851 | 47 |
| 11 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 5,124 | 60,268 | 51 |
| 12 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,039 | 124,255 | 52 |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,351 | 158,781 | 56 |
| 14 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,920 | 5,827 | 60 |
| 15 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 3,895 | 26,597 | 61 |
| 16 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,753 | 381,749 | 64 |
| 17 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,885 | 72,720 | 71 |
| 18 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,820 | 105,142 | 72 |
| 19 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,696 | 97,747 | 74 |
| 20 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 1,957 | 82,750 | 81 |
| 21 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,881 | 360,321 | 84 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,786 | 161,864 | 86 |
| 23 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,634 | 181,432 | 94 |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,225 | 59,885 | 99 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,206 | 803,460 | 100 |
| 26 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 337 | 82,308 | 129 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 128 | 1,490 | 154 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 121 | 111,767 | 157 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 34.9% | 66,592 | 91,013 | 5 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 26.2% | 186,541 | 611,336 | 3 |
| 3 | [domyn](https://huggingface.co/domyn) | 4.9% | 5,725 | 17,269 | 15 |
| 4 | [openeurollm](https://huggingface.co/openeurollm) | 3.5% | 6,522 | 84,333 | 13 |
| 5 | [speakleash](https://huggingface.co/speakleash) | 3.1% | 208,625 | 6,647,250 | 2 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,847 | 609,529 | 8 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.7% | 41,928 | 1,482,026 | 7 |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.5% | 17,406 | 585,283 | 9 |
| 9 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,374 | 380,800 | 11 |
| 10 | [utter-project](https://huggingface.co/utter-project) | 2.3% | 66,187 | 2,741,140 | 6 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,833 | 164,776 | 14 |
| 12 | [mistralai](https://huggingface.co/mistralai) | 2.1% | 6,392,294 | 306,727,766 | 1 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 1.8% | 5,471 | 208,828 | 16 |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.6% | 8,955 | 459,025 | 12 |
| 15 | [TildeAI](https://huggingface.co/TildeAI) | 1.6% | 3,320 | 109,325 | 22 |
| 16 | [PleIAs](https://huggingface.co/PleIAs) | 1.2% | 17,214 | 1,337,462 | 10 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.1% | 67,372 | 6,148,343 | 4 |
| 18 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,441 | 173,079 | 24 |
| 19 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.9% | 5,202 | 499,611 | 17 |
| 20 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.9% | 4,345 | 406,485 | 19 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 4,776 | 865,176 | 18 |
| 22 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 3,973 | 704,276 | 20 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,618 | 665,522 | 21 |
| 24 | [lightonai](https://huggingface.co/lightonai) | 0.3% | 674 | 94,406 | 26 |
| 25 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0.2% | 337 | 82,308 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.1% | 1,807 | 1,164,724 | 25 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,898 | 2,167,412 | 23 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 172 | 727,399 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
