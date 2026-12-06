# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-06
- **Generated at:** 2026-12-06T15:31:04Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,189,649 | +22,781 | 62,306,906 | 3.5% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 851,564 | -6,828 | 67,530,409 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 673,765 | +7,939 | 5,064,938 | 13.0% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 606,870 | +36,338 | 7,163,022 | 8.4% | 4.68B | 1 |
| 5 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 412,848 | -1,712 | 46,831,651 | 0.9% | 7.24B | 2 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 326,833 | +728 | 33,078,007 | 1.0% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 249,621 | -9,741 | 2,765,559 | 8.7% | 8.92B | 6 |
| 8 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 238,799 | -2,002 | 6,104,063 | 3.8% | 3.85B | 7 |
| 9 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 200,148 | -7,488 | 476,207 | 34.7% | 12.77B | 4 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 174,252 | -1,275 | 5,173,253 | 3.3% | 24.01B | 2 |
| 11 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 122,989 | -6,409 | 4,318,618 | 2.8% | 11.34B | 11 |
| 12 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 112,204 | +6,480 | 8,708,048 | 1.3% | 8.02B | 1 |
| 13 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 110,846 | -55 | 5,724,557 | 1.9% | 24.01B | 1 |
| 14 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 109,387 | +1,480 | 141,178 | 45.4% | 78.10B | 4 |
| 15 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 90,763 | -7 | 16,739,926 | 0.5% | 12.25B | 3 |
| 16 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 82,751 | -1,294 | 7,794,027 | 1.0% | 23.57B | 2 |
| 17 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 59,474 | +3,588 | 71,935 | 34.6% | 31.59B | 6 |
| 18 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 35,643 | -806 | 11,318,972 | 0.3% | 140.63B | 2 |
| 19 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 30,807 | +476 | 772,795 | 3.5% | 119.40B | 3 |
| 20 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 28,033 | -327 | 4,716,161 | 0.6% | 8.05B | 2 |
| 21 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 25,521 | -555 | 754,109 | 3.0% | 7.77B | 5 |
| 22 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 24,529 | +735 | 389,637 | 5.0% | 24.01B | 2 |
| 23 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 22,981 | +362 | 35,239 | 17.0% | — | 2 |
| 24 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 21,771 | +51 | 281,367 | 5.7% | 4.76B | 8 |
| 25 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 21,065 | +1,554 | 21,069 | 17.4% | 11.17B | 8 |
| 26 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 15,966 | +424 | 1,135,041 | 1.3% | 127.70B | 2 |
| 27 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,933 | +78 | 814,059 | 1.7% | 11.25B | 10 |
| 28 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 15,322 | -1,138 | 260,162 | 4.3% | — | 1 |
| 29 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,714 | -202 | 4,956,376 | 0.3% | 122.61B | 1 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 13,246 | +112 | 758,105 | 1.5% | 8.90B | 5 |
| 31 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 11,409 | +540 | 11,409 | 10.2% | 11.17B | 8 |
| 32 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 11,176 | -10 | 97,159 | 5.7% | — | 5 |
| 33 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,754 | -77 | 533,448 | 1.7% | 7.24B | 8 |
| 34 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,860 | -64 | 169,494 | 3.7% | 9.15B | 1 |
| 35 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,376 | -51 | 954,031 | 0.9% | 1.66B | 1 |
| 36 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,828 | -15 | 5,398,393 | 0.2% | 22.25B | 1 |
| 37 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,726 | -22 | 149,563 | 3.5% | — | 2 |
| 38 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 8,078 | -245 | 35,507 | 6.0% | 22.64B | 1 |
| 39 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,793 | -194 | 503,875 | 1.3% | 9.15B | 1 |
| 40 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 7,742 | +730 | 70,844 | 4.5% | 1.60B | 9 |
| 41 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,157 | +87 | 28,149 | 5.6% | 3.83B | 5 |
| 42 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,139 | -79 | 1,003,654 | 0.6% | 24.26B | 1 |
| 43 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,398 | +49 | 610,051 | 0.9% | 22.64B | 1 |
| 44 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 6,247 | +176 | 83,002 | 3.4% | 9.09B | 1 |
| 45 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,752 | -64 | 556,237 | 0.9% | 70.60B | 2 |
| 46 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,534 | +8 | 163,347 | 2.1% | 351.6M | 1 |
| 47 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,497 | +14 | 142,375 | 2.3% | 2.89B | 1 |
| 48 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,460 | +504 | 123,856 | 2.4% | 8.42B | 7 |
| 49 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 5,326 | -991 | 60,131 | 3.3% | 8.03B | 7 |
| 50 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 5,301 | -12 | 25,908 | 4.2% | 27.43B | 3 |
| 51 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 5,247 | +66 | 49,623 | 3.5% | 13.29B | 3 |
| 52 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 5,192 | -71 | 135,614 | 2.2% | 7.48B | 10 |
| 53 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,058 | +58 | 811,333 | 0.6% | 23.57B | 2 |
| 54 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,903 | +464 | 144,806 | 2.0% | 7.40B | 3 |
| 55 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,831 | +140 | 156,604 | 1.9% | 2.25B | 7 |
| 56 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,747 | -125 | 26,606 | 3.7% | 572.6M | 5 |
| 57 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,429 | -281 | 20,288 | 3.7% | 1.51B | 6 |
| 58 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,370 | +15 | 158,500 | 1.7% | 7.24B | 4 |
| 59 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,204 | -1 | 13,582 | 3.7% | 40.43B | 2 |
| 60 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,128 | -100 | 41,865 | 2.9% | 56.7M | 1 |
| 61 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,048 | -33 | 39,926 | 2.9% | 72.01B | 4 |
| 62 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,847 | -45 | 5,663 | 3.6% | 3.93B | 2 |
| 63 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,842 | +4 | 57,024 | 2.4% | 7.77B | 3 |
| 64 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,778 | -11 | 381,535 | 0.8% | 7.24B | 8 |
| 65 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,759 | +9 | 127,781 | 1.7% | 8.54B | 2 |
| 66 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,704 | -35 | 44,172 | 2.6% | 2.61B | 3 |
| 67 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,697 | +529 | 173,223 | 1.4% | 11.17B | 16 |
| 68 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,541 | +667 | 26,162 | 2.8% | 4.30B | 2 |
| 69 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,348 | +16 | 5,050,124 | 0.1% | 122.61B | 1 |
| 70 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,202 | -347 | 23,626 | 2.6% | 12.19B | 2 |
| 71 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,966 | +6 | 98,887 | 1.5% | 2.89B | 1 |
| 72 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,903 | +38 | 72,553 | 1.7% | 14.08B | 1 |
| 73 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,757 | -8 | 104,948 | 1.3% | 30.68B | 1 |
| 74 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,738 | +11 | 91,314 | 1.4% | 2.22B | 1 |
| 75 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,586 | +145 | 97,482 | 1.3% | 8.03B | 10 |
| 76 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,484 | -684 | 14,653 | 2.2% | 9.15B | 1 |
| 77 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,406 | -125 | 421,763 | 0.5% | 353.4M | 1 |
| 78 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,272 | -64 | 418,224 | 0.4% | 1.20B | 1 |
| 79 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,267 | -77 | 403,076 | 0.5% | 3.21B | 1 |
| 80 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,122 | +45 | 3,057 | 2.1% | 9.15B | 2 |
| 81 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,079 | +4 | 455,672 | 0.4% | 40.43B | 1 |
| 82 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,045 | -14 | 82,691 | 1.1% | 7.45B | 1 |
| 83 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,013 | -6 | 110,205 | 1.0% | 7.45B | 1 |
| 84 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,994 | -22 | 53,672 | 1.3% | 9.24B | 4 |
| 85 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,967 | -11 | 360,275 | 0.4% | — | 3 |
| 86 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 1,883 | -14 | 158,935 | 0.7% | 23.57B | 2 |
| 87 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,876 | -15 | 161,818 | 0.7% | 1.10B | 1 |
| 88 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,849 | -19 | 36,735 | 1.4% | 22.64B | 1 |
| 89 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,830 | -16 | 305,166 | 0.5% | 6.74B | 2 |
| 90 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,809 | -17 | 188,490 | 0.6% | 6.74B | 1 |
| 91 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,784 | -14 | 149,184 | 0.7% | 13.02B | 1 |
| 92 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,762 | -18 | 11,335 | 1.6% | 9.82B | 1 |
| 93 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,728 | -36 | 181,405 | 0.6% | 12.25B | 6 |
| 94 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,553 | -352 | 87,509 | 0.8% | 9.15B | 1 |
| 95 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,542 | +14 | 56,170 | 1.0% | 7.24B | 5 |
| 96 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,460 | +11 | 54,856 | 0.9% | 7.24B | 1 |
| 97 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,273 | -17 | 231,926 | 0.4% | 35.13B | 4 |
| 98 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,196 | -17 | 803,371 | 0.1% | — | 3 |
| 99 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,194 | +4 | 59,796 | 0.7% | 1.35B | 3 |
| 100 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,187 | +29 | 176,225 | 0.4% | 11.51B | 9 |
| 101 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,132 | +99 | 15,853 | 1.0% | 4.33B | 3 |
| 102 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,096 | -5 | 97,644 | 0.6% | 1.35B | 8 |
| 103 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 872 | -4 | 45,495 | 0.6% | 12.25B | 3 |
| 104 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 861 | -3 | 672,089 | 0.1% | 7.45B | 2 |
| 105 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 858 | +7 | 45,884 | 0.6% | 12.19B | 2 |
| 106 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 824 | +120 | 10,088 | 0.7% | 28.84B | 3 |
| 107 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 766 | -6 | 2,320 | 0.7% | 608.3M | 1 |
| 108 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 759 | -2 | 57,497 | 0.5% | 7.55B | 1 |
| 109 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 727 | -6 | 24,673 | 0.6% | 11.17B | 5 |
| 110 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 659 | -37 | 10,175 | 0.6% | 4.30B | 3 |
| 111 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 655 | -27 | 41,557 | 0.5% | 70.55B | 3 |
| 112 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 652 | +16 | 652 | 0.6% | 9.09B | 1 |
| 113 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 644 | -1 | 219,794 | 0.2% | 12.19B | 3 |
| 114 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 625 | +15 | 32,383 | 0.5% | 11.17B | 5 |
| 115 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 598 | -1 | 32,338 | 0.5% | 33.12B | 1 |
| 116 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 582 | 0 | 35,134 | 0.4% | 14.03B | 1 |
| 117 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 558 | -9 | 17,504 | 0.5% | 1.54B | 4 |
| 118 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 497 | -2 | 4,148 | 0.5% | 30.68B | 1 |
| 119 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 446 | +48 | 22,616 | 0.4% | 2.61B | 2 |
| 120 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 427 | -16 | 8,843 | 0.4% | 9.57B | 1 |
| 121 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 406 | -13 | 28,380 | 0.3% | 9.24B | 2 |
| 122 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 402 | +3 | 33,291 | 0.3% | 40.43B | 2 |
| 123 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 389 | -3 | 5,978 | 0.4% | 11.51B | 5 |
| 124 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 385 | 0 | 38,276 | 0.3% | 27.23B | 3 |
| 125 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 378 | +9 | 42,307 | 0.3% | 11.17B | 1 |
| 126 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 376 | -24 | 82,289 | 0.2% | 7.04B | 4 |
| 127 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 371 | -17 | 21,169 | 0.3% | 3.20B | 2 |
| 128 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 358 | -26 | 4,774 | 0.3% | 8.03B | 3 |
| 129 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 346 | +19 | 112,808 | 0.2% | 7.29B | 2 |
| 130 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 337 | 0 | 3,322 | 0.3% | 31.59B | 6 |
| 131 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 313 | -4 | 22,478 | 0.3% | 9.24B | 2 |
| 132 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 305 | -1 | 3,204 | 0.3% | 40.43B | 2 |
| 133 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 286 | 0 | 12,516 | 0.3% | 27.23B | 2 |
| 134 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 284 | +2 | 233,882 | 0.1% | — | 2 |
| 135 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 273 | -21 | 70,845 | 0.2% | 8.03B | 3 |
| 136 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 271 | -5 | 16,928 | 0.2% | 7.29B | 2 |
| 137 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 230 | +3 | 2,956 | 0.2% | 3.02B | 1 |
| 138 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 229 | -3 | 322,509 | 0.1% | 7.24B | 2 |
| 139 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 219 | +3 | 44,887 | 0.2% | 7.70B | 5 |
| 140 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 213 | +5 | 12,934 | 0.2% | 70.55B | 2 |
| 141 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 213 | +3 | 39,658 | 0.2% | 7.48B | 2 |
| 142 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 200 | -24 | 107,500 | 0.1% | — | 3 |
| 143 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 177 | +2 | 1,934 | 0.2% | — | 1 |
| 144 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 156 | -2 | 28,594 | 0.1% | 46.70B | 6 |
| 145 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 147 | -7 | 4,589 | 0.1% | — | 1 |
| 146 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 142 | -2 | 29,953 | 0.1% | 1.01B | 1 |
| 147 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 135 | -3 | 214 | 0.1% | 3.89B | 1 |
| 148 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 132 | +2 | 1,483 | 0.1% | 1.62B | 1 |
| 149 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 129 | +74 | 1,450 | 0.1% | 560.9M | 1 |
| 150 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 123 | -3 | 5,306 | 0.1% | 437.8M | 1 |
| 151 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 122 | -2 | 529 | 0.1% | 437.8M | 1 |
| 152 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 122 | 0 | 7,588 | 0.1% | 31.58B | 6 |
| 153 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 121 | 0 | 78,717 | 0.1% | — | 1 |
| 154 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 121 | 0 | 111,767 | 0.1% | 7.54B | 3 |
| 155 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 119 | 0 | 19,836 | 0.1% | 68.98B | 2 |
| 156 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 116 | -5 | 2,962 | 0.1% | 4.02B | 2 |
| 157 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 112 | 0 | 38,836 | 0.1% | 70.55B | 3 |
| 158 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 105 | +6 | 1,010 | 0.1% | 7.24B | 1 |
| 159 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 103 | +3 | 4,741 | 0.1% | — | 1 |
| 160 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 99 | -2 | 3,108 | 0.1% | 2.06B | 1 |
| 161 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 96 | -52 | 1,874 | 0.1% | 852,480 | 2 |
| 162 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 92 | -16 | 1,220 | 0.1% | 380.0M | 1 |
| 163 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 89 | +1 | 1,445 | 0.1% | 9.66B | 1 |
| 164 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 87 | +4 | 5,591 | 0.1% | — | 1 |
| 165 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 86 | -3 | 1,681 | 0.1% | 1.64B | 1 |
| 166 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 81 | -3 | 2,656 | 0.1% | — | 1 |
| 167 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 79 | -4 | 5,154 | 0.1% | 70.55B | 3 |
| 168 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 76 | -3 | 14,856 | 0.1% | 1.35B | 1 |
| 169 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 75 | -1 | 243 | 0.1% | 437.8M | 1 |
| 170 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 75 | -2 | 310 | 0.1% | 437.8M | 1 |
| 171 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 71 | -2 | 528 | 0.1% | 9.66B | 1 |
| 172 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 63 | +1 | 2,131 | 0.1% | 8.90B | 1 |
| 173 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 63 | -2 | 1,168 | 0.1% | 3.02B | 1 |
| 174 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 63 | -1 | 131 | 0.1% | 4.33B | 1 |
| 175 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 62 | -1 | 344 | 0.1% | 437.8M | 1 |
| 176 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 54 | +1 | 926 | 0.1% | — | 1 |
| 177 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 51 | 0 | 660 | 0.1% | 6.25B | 2 |
| 178 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 48 | +1 | 142,016 | 0.0% | 20.92B | 5 |
| 179 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 48 | 0 | 547,909 | 0.0% | 23.85B | 1 |
| 180 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 38 | 0 | 408 | 0.0% | 12.25B | 1 |
| 181 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 37 | -1 | 3,740 | 0.0% | 8.19B | 1 |
| 182 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 35 | 0 | 1,486 | 0.0% | 8.03B | 1 |
| 183 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 26 | 0 | 171 | 0.0% | 7.24B | 1 |
| 184 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 25 | +1 | 619 | 0.0% | 1.35B | 1 |
| 185 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 25 | -2 | 225 | 0.0% | 4.55B | 1 |
| 186 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 17 | -56 | 306,790 | 0.0% | 1.47B | 4 |
| 187 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 8 | +4 | 1,517 | 0.0% | 31.58B | 2 |
| 188 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 7 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 189 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 6 | -2 | 893,762 | 0.0% | 186.1M | 4 |
| 190 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 5 | 0 | 6,176 | 0.0% | 12.25B | 3 |
| 191 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 3 | 0 | 2,175 | 0.0% | 47.00B | 2 |
| 192 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 193 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 194 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 195 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 68,906 | 0.0% | 7.11B | 1 |
| 196 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |
| 197 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 198 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,310,710 | 306,266,176 | 27 | 2.1% |
| 2 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 223,858 | 6,641,217 | 14 | 3.3% |
| 3 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 203,729 | 610,636 | 7 | 28.7% |
| 4 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 109,763 | 223,467 | 2 | 33.9% |
| 5 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 69,599 | 2,739,950 | 18 | 2.5% |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 67,412 | 6,145,472 | 7 | 1.1% |
| 7 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 59,941 | 84,362 | 4 | 32.5% |
| 8 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 41,335 | 1,480,017 | 10 | 2.6% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,835 | 608,262 | 5 | 2.8% |
| 10 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | BG | 17,570 | 583,041 | 13 | 2.6% |
| 11 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 17,086 | 1,336,871 | 6 | 1.2% |
| 12 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,066 | 379,736 | 13 | 2.3% |
| 13 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 9,193 | 458,583 | 6 | 1.6% |
| 14 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 6,899 | 83,654 | 4 | 3.8% |
| 15 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 5,892 | 208,401 | 3 | 1.9% |
| 16 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,864 | 164,437 | 5 | 2.2% |
| 17 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,609 | 16,998 | 2 | 4.8% |
| 18 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,469 | 499,492 | 3 | 0.9% |
| 19 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 4,919 | 864,985 | 3 | 0.5% |
| 20 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 4,528 | 406,282 | 12 | 0.9% |
| 21 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,007 | 704,044 | 2 | 0.5% |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,797 | 665,441 | 2 | 0.5% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,254 | 109,096 | 2 | 1.6% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,771 | 2,167,126 | 9 | 0.1% |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,391 | 172,915 | 4 | 0.9% |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 1,799 | 1,164,589 | 4 | 0.1% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 675 | 94,359 | 7 | 0.3% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 172 | 727,399 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,189,649 | 62,306,906 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 200,148 | 476,207 | 9 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 122,989 | 4,318,618 | 11 |
| 4 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Kolibri-1 | 109,387 | 141,178 | 14 |
| 5 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 59,474 | 71,935 | 17 |
| 6 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 28,033 | 4,716,161 | 20 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 25,521 | 754,109 | 21 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 15,322 | 260,162 | 28 |
| 9 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 6,247 | 83,002 | 44 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 350M v1.0 | 5,534 | 163,347 | 46 |
| 11 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,460 | 123,856 | 48 |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 5,326 | 60,131 | 49 |
| 13 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | BgGPT Gemma 3 27B | 5,301 | 25,908 | 50 |
| 14 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 5,247 | 49,623 | 51 |
| 15 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,370 | 158,500 | 58 |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,847 | 5,663 | 62 |
| 17 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,778 | 381,535 | 64 |
| 18 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,903 | 72,553 | 72 |
| 19 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,757 | 104,948 | 73 |
| 20 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,586 | 97,482 | 75 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 2,045 | 82,691 | 82 |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,967 | 360,275 | 85 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,876 | 161,818 | 87 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,728 | 181,405 | 93 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,196 | 803,371 | 98 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,194 | 59,796 | 99 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 132 | 1,483 | 148 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 121 | 111,767 | 154 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 33.9% | 109,763 | 223,467 | 4 |
| 2 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 32.5% | 59,941 | 84,362 | 7 |
| 3 | [cjvt](https://huggingface.co/cjvt) | 28.7% | 203,729 | 610,636 | 3 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.8% | 5,609 | 16,998 | 17 |
| 5 | [openeurollm](https://huggingface.co/openeurollm) | 3.8% | 6,899 | 83,654 | 14 |
| 6 | [speakleash](https://huggingface.co/speakleash) | 3.3% | 223,858 | 6,641,217 | 2 |
| 7 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,835 | 608,262 | 9 |
| 8 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.6% | 41,335 | 1,480,017 | 8 |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.6% | 17,570 | 583,041 | 10 |
| 10 | [utter-project](https://huggingface.co/utter-project) | 2.5% | 69,599 | 2,739,950 | 5 |
| 11 | [mii-llm](https://huggingface.co/mii-llm) | 2.3% | 11,066 | 379,736 | 12 |
| 12 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,864 | 164,437 | 16 |
| 13 | [mistralai](https://huggingface.co/mistralai) | 2.1% | 6,310,710 | 306,266,176 | 1 |
| 14 | [ilsp](https://huggingface.co/ilsp) | 1.9% | 5,892 | 208,401 | 15 |
| 15 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.6% | 9,193 | 458,583 | 13 |
| 16 | [TildeAI](https://huggingface.co/TildeAI) | 1.6% | 3,254 | 109,096 | 23 |
| 17 | [PleIAs](https://huggingface.co/PleIAs) | 1.2% | 17,086 | 1,336,871 | 11 |
| 18 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.1% | 67,412 | 6,145,472 | 6 |
| 19 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.9% | 5,469 | 499,492 | 18 |
| 20 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.9% | 4,528 | 406,282 | 20 |
| 21 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,391 | 172,915 | 25 |
| 22 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 4,919 | 864,985 | 19 |
| 23 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,007 | 704,044 | 21 |
| 24 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,797 | 665,441 | 22 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.3% | 675 | 94,359 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.1% | 1,799 | 1,164,589 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,771 | 2,167,126 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 172 | 727,399 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
