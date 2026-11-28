# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-11-28
- **Generated at:** 2026-11-28T15:18:36Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,128,700 | +23,579 | 61,575,110 | 3.5% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 900,890 | -6,314 | 67,332,400 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 666,314 | +719 | 4,872,424 | 13.4% | 13.95B | 6 |
| 4 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 491,700 | -2,250 | 46,753,143 | 1.0% | 7.24B | 2 |
| 5 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 404,999 | +38,179 | 6,932,827 | 5.8% | 4.68B | 1 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 330,639 | -2,301 | 32,994,709 | 1.0% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 244,908 | -3,055 | 2,678,921 | 8.8% | 8.92B | 6 |
| 8 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 224,986 | +3,769 | 6,032,139 | 3.7% | 3.85B | 7 |
| 9 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 218,522 | -1,350 | 418,407 | 42.2% | 12.77B | 4 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 167,146 | +1,472 | 5,123,879 | 3.2% | 24.01B | 2 |
| 11 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 135,072 | +110 | 4,310,481 | 3.1% | 11.34B | 11 |
| 12 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 109,995 | -136 | 5,700,762 | 1.9% | 24.01B | 1 |
| 13 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 94,186 | -2,746 | 16,720,936 | 0.6% | 12.25B | 3 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 91,161 | -910 | 7,767,868 | 1.2% | 23.57B | 2 |
| 15 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 70,854 | -15,841 | 4,709,037 | 1.5% | 8.05B | 2 |
| 16 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 65,635 | +5,225 | 93,289 | 34.0% | 78.10B | 4 |
| 17 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 59,509 | -4,277 | 8,629,415 | 0.7% | 8.02B | 1 |
| 18 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 39,699 | -354 | 11,314,164 | 0.3% | 140.63B | 2 |
| 19 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 31,472 | +3,723 | 43,623 | 21.9% | 31.59B | 6 |
| 20 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 30,198 | -912 | 747,463 | 3.6% | 7.77B | 5 |
| 21 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 27,777 | -111 | 762,604 | 3.2% | 119.40B | 3 |
| 22 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 26,060 | -326 | 27,632 | 20.4% | — | 2 |
| 23 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 21,299 | +412 | 382,674 | 4.4% | 24.01B | 2 |
| 24 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 21,087 | -97 | 278,021 | 5.6% | 4.76B | 8 |
| 25 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 17,314 | +142 | 809,522 | 1.9% | 11.25B | 10 |
| 26 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 16,152 | -83 | 256,410 | 4.5% | — | 1 |
| 27 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,067 | +717 | 16,067 | 13.8% | 11.17B | 8 |
| 28 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,615 | -167 | 4,951,900 | 0.3% | 122.61B | 1 |
| 29 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,171 | -327 | 1,129,502 | 1.2% | 127.70B | 2 |
| 30 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 12,960 | +773 | 754,761 | 1.5% | 8.90B | 5 |
| 31 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 11,724 | -144 | 951,861 | 1.1% | 1.66B | 1 |
| 32 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 11,481 | -2,422 | 809,816 | 1.3% | 23.57B | 2 |
| 33 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,764 | +18 | 530,266 | 1.7% | 7.24B | 8 |
| 34 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 10,545 | -147 | 503,241 | 1.7% | 9.15B | 1 |
| 35 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,893 | +133 | 93,806 | 5.1% | — | 5 |
| 36 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,008 | -382 | 5,395,855 | 0.2% | 22.25B | 1 |
| 37 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,495 | -36 | 147,277 | 3.4% | — | 2 |
| 38 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,149 | -111 | 165,028 | 2.7% | 9.15B | 1 |
| 39 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 7,130 | -31 | 59,542 | 4.5% | 8.03B | 7 |
| 40 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,884 | +93 | 1,001,665 | 0.6% | 24.26B | 1 |
| 41 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,830 | -3 | 608,368 | 1.0% | 22.64B | 1 |
| 42 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,755 | -171 | 26,385 | 5.3% | 3.83B | 5 |
| 43 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,358 | -33 | 32,470 | 4.8% | 22.64B | 1 |
| 44 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 6,262 | +28 | 68,020 | 3.7% | 1.60B | 9 |
| 45 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,903 | -41 | 121,983 | 2.7% | 8.42B | 7 |
| 46 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,837 | -39 | 19,512 | 4.9% | 1.51B | 6 |
| 47 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,753 | -22 | 140,870 | 2.4% | 2.89B | 1 |
| 48 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,614 | -10 | 161,820 | 2.1% | 351.6M | 1 |
| 49 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,568 | -49 | 554,612 | 0.9% | 70.60B | 2 |
| 50 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,282 | +17 | 25,968 | 4.2% | 572.6M | 5 |
| 51 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,945 | -14 | 155,495 | 1.9% | 2.25B | 7 |
| 52 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,626 | +29 | 47,342 | 3.1% | 13.29B | 3 |
| 53 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 4,614 | +75 | 80,892 | 2.6% | 9.09B | 1 |
| 54 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,576 | -108 | 40,961 | 3.2% | 56.7M | 1 |
| 55 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,472 | +10 | 143,175 | 1.8% | 7.40B | 3 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,418 | +3 | 157,291 | 1.7% | 7.24B | 4 |
| 57 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,110 | +2 | 13,210 | 3.6% | 40.43B | 2 |
| 58 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,070 | 0 | 133,372 | 1.7% | 7.48B | 10 |
| 59 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,027 | -9 | 126,755 | 1.8% | 8.54B | 2 |
| 60 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,852 | -41 | 380,407 | 0.8% | 7.24B | 8 |
| 61 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,827 | +93 | 43,217 | 2.7% | 2.61B | 3 |
| 62 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,725 | -117 | 4,797 | 3.6% | 3.93B | 2 |
| 63 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,639 | +11 | 14,170 | 3.2% | 9.15B | 1 |
| 64 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,624 | +184 | 38,242 | 2.6% | 72.01B | 4 |
| 65 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,608 | +7 | 56,231 | 2.3% | 7.77B | 3 |
| 66 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,308 | -14 | 5,049,200 | 0.1% | 122.61B | 1 |
| 67 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,236 | -61 | 23,517 | 2.6% | 27.43B | 3 |
| 68 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 3,167 | -2 | 98,084 | 1.6% | 2.89B | 1 |
| 69 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,019 | +63 | 171,887 | 1.1% | 11.17B | 16 |
| 70 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,844 | -19 | 96,866 | 1.4% | 8.03B | 10 |
| 71 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,841 | +17 | 87,394 | 1.5% | 9.15B | 1 |
| 72 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,808 | -38 | 22,336 | 2.3% | 12.19B | 2 |
| 73 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,790 | -20 | 71,691 | 1.6% | 14.08B | 1 |
| 74 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,738 | -22 | 90,567 | 1.4% | 2.22B | 1 |
| 75 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,673 | -2 | 104,240 | 1.3% | 30.68B | 1 |
| 76 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,563 | +6 | 421,460 | 0.5% | 353.4M | 1 |
| 77 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,425 | +5 | 418,002 | 0.5% | 1.20B | 1 |
| 78 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,424 | +2 | 402,842 | 0.5% | 3.21B | 1 |
| 79 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,252 | -28 | 24,399 | 1.8% | 4.30B | 2 |
| 80 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,090 | -6 | 455,401 | 0.4% | 40.43B | 1 |
| 81 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 2,075 | +1 | 53,193 | 1.4% | 9.24B | 4 |
| 82 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,074 | -1 | 82,130 | 1.1% | 7.45B | 1 |
| 83 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 2,035 | -5 | 359,767 | 0.4% | — | 3 |
| 84 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,000 | +7 | 109,656 | 1.0% | 7.45B | 1 |
| 85 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,979 | -5 | 161,292 | 0.8% | 1.10B | 1 |
| 86 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,893 | -3 | 188,008 | 0.7% | 6.74B | 1 |
| 87 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,887 | +5 | 36,250 | 1.4% | 22.64B | 1 |
| 88 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,886 | -5 | 304,684 | 0.5% | 6.74B | 2 |
| 89 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,870 | +43 | 11,009 | 1.7% | 9.82B | 1 |
| 90 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,824 | -3 | 148,713 | 0.7% | 13.02B | 1 |
| 91 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,804 | -11 | 180,954 | 0.6% | 12.25B | 6 |
| 92 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 1,710 | +199 | 158,512 | 0.7% | 23.57B | 2 |
| 93 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,629 | -52 | 231,615 | 0.5% | 35.13B | 4 |
| 94 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,550 | +2 | 55,737 | 1.0% | 7.24B | 5 |
| 95 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,485 | +42 | 2,376 | 1.5% | 9.15B | 2 |
| 96 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,473 | +1 | 54,450 | 1.0% | 7.24B | 1 |
| 97 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,376 | -41 | 803,101 | 0.2% | — | 3 |
| 98 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,245 | -3 | 59,566 | 0.8% | 1.35B | 3 |
| 99 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,202 | +31 | 175,876 | 0.4% | 11.51B | 9 |
| 100 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,111 | +24 | 97,400 | 0.6% | 1.35B | 8 |
| 101 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,063 | -42 | 45,265 | 0.7% | 12.25B | 3 |
| 102 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,056 | +6 | 57,348 | 0.7% | 7.55B | 1 |
| 103 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,052 | -4 | 15,580 | 0.9% | 4.33B | 3 |
| 104 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,047 | -61 | 41,420 | 0.7% | 70.55B | 3 |
| 105 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 926 | +41 | 219,622 | 0.3% | 12.19B | 3 |
| 106 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 910 | -9 | 671,883 | 0.1% | 7.45B | 2 |
| 107 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 888 | -17 | 10,067 | 0.8% | 4.30B | 3 |
| 108 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 831 | -6 | 45,664 | 0.6% | 12.19B | 2 |
| 109 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 821 | -12 | 2,122 | 0.8% | 608.3M | 1 |
| 110 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 765 | +5 | 24,484 | 0.6% | 11.17B | 5 |
| 111 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 697 | -5 | 32,165 | 0.5% | 33.12B | 1 |
| 112 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 631 | +2 | 32,216 | 0.5% | 11.17B | 5 |
| 113 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 631 | -7 | 34,980 | 0.5% | 14.03B | 1 |
| 114 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 626 | -7 | 9,745 | 0.6% | 28.84B | 3 |
| 115 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 605 | -7 | 112,694 | 0.3% | 7.29B | 2 |
| 116 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 598 | -24 | 82,236 | 0.3% | 7.04B | 4 |
| 117 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 590 | -56 | 8,751 | 0.5% | 9.57B | 1 |
| 118 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 582 | -8 | 17,353 | 0.5% | 1.54B | 4 |
| 119 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 530 | +12 | 530 | 0.5% | 9.09B | 1 |
| 120 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 530 | -2 | 4,020 | 0.5% | 30.68B | 1 |
| 121 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 513 | -97 | 233,809 | 0.2% | — | 2 |
| 122 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 478 | 0 | 3,315 | 0.5% | 31.59B | 6 |
| 123 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 468 | -1 | 21,114 | 0.4% | 3.20B | 2 |
| 124 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 435 | -81 | 28,174 | 0.3% | 9.24B | 2 |
| 125 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 435 | +8 | 38,235 | 0.3% | 27.23B | 3 |
| 126 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 429 | +5 | 429 | 0.4% | 9.09B | 1 |
| 127 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 416 | +3 | 4,684 | 0.4% | 8.03B | 3 |
| 128 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 381 | -3 | 5,896 | 0.4% | 11.51B | 5 |
| 129 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 349 | -7 | 22,426 | 0.3% | 2.61B | 2 |
| 130 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 346 | -56 | 22,351 | 0.3% | 9.24B | 2 |
| 131 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 345 | -2 | 70,797 | 0.2% | 8.03B | 3 |
| 132 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 336 | +2 | 1,843 | 0.3% | 852,480 | 2 |
| 133 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 315 | +72 | 33,170 | 0.2% | 40.43B | 2 |
| 134 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 309 | -32 | 12,402 | 0.3% | 27.23B | 2 |
| 135 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 309 | +33 | 42,189 | 0.2% | 11.17B | 1 |
| 136 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 289 | +127 | 3,156 | 0.3% | 40.43B | 2 |
| 137 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 253 | -2 | 107,460 | 0.1% | — | 3 |
| 138 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 235 | -3 | 1,454 | 0.2% | 1.62B | 1 |
| 139 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 213 | +10 | 322,440 | 0.1% | 7.24B | 2 |
| 140 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 210 | +10 | 16,814 | 0.2% | 7.29B | 2 |
| 141 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 209 | +5 | 39,588 | 0.1% | 7.48B | 2 |
| 142 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 209 | 0 | 29,932 | 0.2% | 1.01B | 1 |
| 143 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 172 | -11 | 44,816 | 0.1% | 7.70B | 5 |
| 144 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 171 | -1 | 28,565 | 0.1% | 46.70B | 6 |
| 145 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 165 | +3 | 196 | 0.2% | 3.89B | 1 |
| 146 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 155 | 0 | 2,829 | 0.2% | 3.02B | 1 |
| 147 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 155 | 0 | 211 | 0.2% | 4.55B | 1 |
| 148 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 150 | -5 | 19,818 | 0.1% | 68.98B | 2 |
| 149 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 150 | +5 | 12,851 | 0.1% | 70.55B | 2 |
| 150 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 140 | +7 | 1,895 | 0.1% | — | 1 |
| 151 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 135 | -4 | 78,679 | 0.1% | — | 1 |
| 152 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 132 | 0 | 306,790 | 0.0% | 1.47B | 4 |
| 153 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 132 | +3 | 5,283 | 0.1% | 437.8M | 1 |
| 154 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 129 | 0 | 4,526 | 0.1% | — | 1 |
| 155 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 114 | -3 | 1,659 | 0.1% | 1.64B | 1 |
| 156 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 108 | -1 | 38,817 | 0.1% | 70.55B | 3 |
| 157 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 108 | -2 | 111,754 | 0.1% | 7.54B | 3 |
| 158 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 104 | -2 | 2,643 | 0.1% | — | 1 |
| 159 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 103 | 0 | 7,540 | 0.1% | 31.59B | 6 |
| 160 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 102 | +2 | 502 | 0.1% | 437.8M | 1 |
| 161 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 101 | -3 | 2,916 | 0.1% | 4.02B | 2 |
| 162 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 100 | 0 | 5,146 | 0.1% | 70.55B | 3 |
| 163 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 96 | -1 | 1,432 | 0.1% | 9.66B | 1 |
| 164 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 95 | 0 | 3,085 | 0.1% | 2.06B | 1 |
| 165 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 88 | -1 | 1,181 | 0.1% | 380.0M | 1 |
| 166 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 85 | +2 | 14,841 | 0.1% | 1.35B | 1 |
| 167 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 83 | -1 | 5,568 | 0.1% | — | 1 |
| 168 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 78 | +5 | 4,698 | 0.1% | — | 1 |
| 169 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 76 | 0 | 234 | 0.1% | 437.8M | 1 |
| 170 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 76 | -1 | 297 | 0.1% | 437.8M | 1 |
| 171 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 74 | -2 | 2,118 | 0.1% | 8.90B | 1 |
| 172 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 72 | 0 | 127 | 0.1% | 4.33B | 1 |
| 173 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 66 | +1 | 514 | 0.1% | 9.66B | 1 |
| 174 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 61 | -2 | 94 | 0.1% | 9.10B | 1 |
| 175 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 59 | 0 | 334 | 0.1% | 437.8M | 1 |
| 176 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 55 | +3 | 912 | 0.1% | — | 1 |
| 177 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 53 | 0 | 649 | 0.1% | 6.25B | 2 |
| 178 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 51 | +6 | 954 | 0.1% | 7.24B | 1 |
| 179 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 45 | 0 | 547,906 | 0.0% | 23.85B | 1 |
| 180 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 43 | +3 | 3,733 | 0.0% | 8.19B | 1 |
| 181 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 43 | +1 | 1,142 | 0.0% | 3.02B | 1 |
| 182 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 40 | -5 | 1,353 | 0.0% | 560.9M | 1 |
| 183 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 35 | 0 | 1,480 | 0.0% | 8.03B | 1 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 35 | +3 | 167 | 0.0% | 7.24B | 1 |
| 185 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 32 | 0 | 398 | 0.0% | 12.25B | 1 |
| 186 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 27 | 0 | 614 | 0.0% | 1.35B | 1 |
| 187 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 26 | 0 | 141,987 | 0.0% | 20.92B | 5 |
| 188 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 8 | 0 | 893,762 | 0.0% | 186.1M | 4 |
| 189 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 8 | +2 | 1,511 | 0.0% | 31.58B | 2 |
| 190 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 7 | 0 | 262,851 | 0.0% | 7.11B | 5 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,109,662 | 304,343,666 | 27 | 2.0% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 222,558 | 552,040 | 7 | 34.1% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 216,943 | 6,598,297 | 13 | 3.2% |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 110,880 | 6,128,517 | 7 | 1.8% |
| 5 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 73,586 | 2,721,181 | 18 | 2.6% |
| 6 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 66,233 | 175,525 | 2 | 24.0% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 45,725 | 1,470,626 | 10 | 2.9% |
| 8 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 32,061 | 55,989 | 4 | 20.6% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 20,075 | 602,552 | 5 | 2.9% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 17,435 | 1,332,729 | 6 | 1.2% |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | BG | 13,985 | 575,724 | 13 | 2.1% |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 12,190 | 457,070 | 6 | 2.2% |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,229 | 376,656 | 13 | 2.4% |
| 14 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,284 | 206,387 | 3 | 2.1% |
| 15 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,920 | 162,792 | 5 | 2.3% |
| 16 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,696 | 498,013 | 3 | 1.0% |
| 17 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 5,634 | 81,945 | 4 | 3.1% |
| 18 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,595 | 15,806 | 2 | 4.8% |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 5,117 | 405,200 | 12 | 1.0% |
| 20 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 4,984 | 863,669 | 3 | 0.5% |
| 21 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,065 | 702,847 | 2 | 0.5% |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,921 | 664,451 | 2 | 0.5% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,203 | 108,260 | 2 | 1.5% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 3,072 | 2,166,425 | 9 | 0.1% |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,468 | 172,421 | 4 | 0.9% |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 2,292 | 1,164,188 | 4 | 0.2% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 788 | 94,151 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 156 | 727,383 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,128,700 | 61,575,110 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 218,522 | 418,407 | 9 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 135,072 | 4,310,481 | 11 |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 70,854 | 4,709,037 | 15 |
| 5 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Kolibri-1 | 65,635 | 93,289 | 16 |
| 6 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 31,472 | 43,623 | 19 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 30,198 | 747,463 | 20 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 16,152 | 256,410 | 26 |
| 9 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 7,130 | 59,542 | 39 |
| 10 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,903 | 121,983 | 45 |
| 11 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,753 | 140,870 | 47 |
| 12 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 4,626 | 47,342 | 52 |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 4,614 | 80,892 | 53 |
| 14 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,418 | 157,291 | 56 |
| 15 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,852 | 380,407 | 60 |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,725 | 4,797 | 62 |
| 17 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | BgGPT Gemma 3 27B | 3,236 | 23,517 | 67 |
| 18 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,844 | 96,866 | 70 |
| 19 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,790 | 71,691 | 73 |
| 20 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,673 | 104,240 | 75 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 2,074 | 82,130 | 82 |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 2,035 | 359,767 | 83 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,979 | 161,292 | 85 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,804 | 180,954 | 91 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,376 | 803,101 | 97 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,245 | 59,566 | 98 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 235 | 1,454 | 138 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 108 | 111,754 | 157 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [cjvt](https://huggingface.co/cjvt) | 34.1% | 222,558 | 552,040 | 2 |
| 2 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 24.0% | 66,233 | 175,525 | 6 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 20.6% | 32,061 | 55,989 | 8 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.8% | 5,595 | 15,806 | 18 |
| 5 | [speakleash](https://huggingface.co/speakleash) | 3.2% | 216,943 | 6,598,297 | 3 |
| 6 | [openeurollm](https://huggingface.co/openeurollm) | 3.1% | 5,634 | 81,945 | 17 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.9% | 45,725 | 1,470,626 | 7 |
| 8 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.9% | 20,075 | 602,552 | 9 |
| 9 | [utter-project](https://huggingface.co/utter-project) | 2.6% | 73,586 | 2,721,181 | 5 |
| 10 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,229 | 376,656 | 13 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.3% | 5,920 | 162,792 | 15 |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | 2.2% | 12,190 | 457,070 | 12 |
| 13 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.1% | 13,985 | 575,724 | 11 |
| 14 | [ilsp](https://huggingface.co/ilsp) | 2.1% | 6,284 | 206,387 | 14 |
| 15 | [mistralai](https://huggingface.co/mistralai) | 2.0% | 6,109,662 | 304,343,666 | 1 |
| 16 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.8% | 110,880 | 6,128,517 | 4 |
| 17 | [TildeAI](https://huggingface.co/TildeAI) | 1.5% | 3,203 | 108,260 | 23 |
| 18 | [PleIAs](https://huggingface.co/PleIAs) | 1.2% | 17,435 | 1,332,729 | 10 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1.0% | 5,117 | 405,200 | 19 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 1.0% | 5,696 | 498,013 | 16 |
| 21 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,468 | 172,421 | 25 |
| 22 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 4,984 | 863,669 | 20 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,921 | 664,451 | 22 |
| 24 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,065 | 702,847 | 21 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 788 | 94,151 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.2% | 2,292 | 1,164,188 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 3,072 | 2,166,425 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 156 | 727,383 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
