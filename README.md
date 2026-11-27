# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-11-27
- **Generated at:** 2026-11-27T16:24:32Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,105,121 | +23,597 | 61,496,439 | 3.4% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 907,204 | -10,971 | 67,308,886 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 665,595 | +225 | 4,851,014 | 13.4% | 13.95B | 6 |
| 4 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 493,950 | -6,381 | 46,740,737 | 1.1% | 7.24B | 2 |
| 5 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 366,820 | +20,335 | 6,891,281 | 5.2% | 4.68B | 1 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 332,940 | +702 | 32,983,498 | 1.0% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 247,963 | -10,776 | 2,671,524 | 8.9% | 8.92B | 6 |
| 8 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 221,217 | +2,151 | 6,022,061 | 3.6% | 3.85B | 7 |
| 9 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 219,872 | -867 | 409,684 | 43.1% | 12.77B | 4 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 165,674 | -3,069 | 5,116,234 | 3.2% | 24.01B | 2 |
| 11 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 134,962 | +114 | 4,309,782 | 3.1% | 11.34B | 11 |
| 12 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 110,131 | -562 | 5,697,730 | 1.9% | 24.01B | 1 |
| 13 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 96,932 | -806 | 16,718,747 | 0.6% | 12.25B | 3 |
| 14 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 92,071 | -2,336 | 7,765,065 | 1.2% | 23.57B | 2 |
| 15 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 86,695 | -15,541 | 4,708,323 | 1.8% | 8.05B | 2 |
| 16 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 63,786 | -170 | 8,627,962 | 0.7% | 8.02B | 1 |
| 17 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 60,410 | +12,044 | 87,670 | 32.2% | 78.10B | 4 |
| 18 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 40,053 | -478 | 11,313,654 | 0.4% | 140.63B | 2 |
| 19 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 31,110 | -1,301 | 746,616 | 3.7% | 7.77B | 5 |
| 20 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 27,888 | -2,087 | 761,755 | 3.2% | 119.40B | 3 |
| 21 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 27,749 | +7,066 | 39,900 | 19.8% | 31.59B | 6 |
| 22 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 26,386 | +1,297 | 26,748 | 20.8% | — | 2 |
| 23 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 21,184 | +242 | 277,746 | 5.6% | 4.76B | 8 |
| 24 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 20,887 | +585 | 381,714 | 4.3% | 24.01B | 2 |
| 25 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 17,172 | +38 | 808,866 | 1.9% | 11.25B | 10 |
| 26 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 16,235 | -31 | 256,248 | 4.6% | — | 1 |
| 27 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 15,350 | +1,763 | 15,350 | 13.3% | 11.17B | 8 |
| 28 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,782 | -5 | 4,951,398 | 0.3% | 122.61B | 1 |
| 29 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 14,498 | -1 | 1,129,112 | 1.2% | 127.70B | 2 |
| 30 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,903 | -2,324 | 809,665 | 1.5% | 23.57B | 2 |
| 31 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 12,187 | -956 | 753,855 | 1.4% | 8.90B | 5 |
| 32 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 11,868 | -215 | 951,599 | 1.1% | 1.66B | 1 |
| 33 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,746 | +40 | 529,879 | 1.7% | 7.24B | 8 |
| 34 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 10,692 | -427 | 503,019 | 1.8% | 9.15B | 1 |
| 35 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,760 | +196 | 93,326 | 5.0% | — | 5 |
| 36 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 9,390 | -35 | 5,395,530 | 0.2% | 22.25B | 1 |
| 37 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,531 | +31 | 147,022 | 3.5% | — | 2 |
| 38 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,260 | -105 | 164,888 | 2.7% | 9.15B | 1 |
| 39 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 7,161 | +88 | 59,433 | 4.5% | 8.03B | 7 |
| 40 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 6,926 | -460 | 26,271 | 5.5% | 3.83B | 5 |
| 41 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,833 | +83 | 608,156 | 1.0% | 22.64B | 1 |
| 42 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 6,791 | -45 | 1,001,423 | 0.6% | 24.26B | 1 |
| 43 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,391 | +6 | 32,369 | 4.8% | 22.64B | 1 |
| 44 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 6,234 | +40 | 67,878 | 3.7% | 1.60B | 9 |
| 45 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,944 | -106 | 121,893 | 2.7% | 8.42B | 7 |
| 46 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,876 | -404 | 19,444 | 4.9% | 1.51B | 6 |
| 47 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,775 | -35 | 140,669 | 2.4% | 2.89B | 1 |
| 48 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,624 | -6 | 161,617 | 2.1% | 351.6M | 1 |
| 49 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,617 | -21 | 554,473 | 0.9% | 70.60B | 2 |
| 50 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,265 | +6 | 25,884 | 4.2% | 572.6M | 5 |
| 51 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,959 | -21 | 155,382 | 1.9% | 2.25B | 7 |
| 52 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,684 | -179 | 40,841 | 3.3% | 56.7M | 1 |
| 53 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,597 | -61 | 47,256 | 3.1% | 13.29B | 3 |
| 54 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 4,539 | +1,050 | 80,743 | 2.5% | 9.09B | 1 |
| 55 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,462 | +48 | 143,009 | 1.8% | 7.40B | 3 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,415 | +3 | 157,131 | 1.7% | 7.24B | 4 |
| 57 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,108 | +54 | 13,162 | 3.6% | 40.43B | 2 |
| 58 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 4,070 | +39 | 133,312 | 1.7% | 7.48B | 10 |
| 59 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,036 | -7 | 126,626 | 1.8% | 8.54B | 2 |
| 60 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,893 | -76 | 380,265 | 0.8% | 7.24B | 8 |
| 61 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,842 | +228 | 4,687 | 3.7% | 3.93B | 2 |
| 62 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,734 | +13 | 43,021 | 2.6% | 2.61B | 3 |
| 63 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,628 | +10 | 14,143 | 3.2% | 9.15B | 1 |
| 64 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,601 | -223 | 56,175 | 2.3% | 7.77B | 3 |
| 65 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 3,440 | -1,262 | 38,046 | 2.5% | 72.01B | 4 |
| 66 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,322 | -74 | 5,049,088 | 0.1% | 122.61B | 1 |
| 67 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,297 | -50 | 23,487 | 2.7% | 27.43B | 3 |
| 68 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 3,169 | 0 | 97,979 | 1.6% | 2.89B | 1 |
| 69 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 2,956 | +28 | 171,705 | 1.1% | 11.17B | 16 |
| 70 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,863 | -25 | 96,814 | 1.5% | 8.03B | 10 |
| 71 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,846 | -14 | 22,309 | 2.3% | 12.19B | 2 |
| 72 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,824 | +22 | 87,373 | 1.5% | 9.15B | 1 |
| 73 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,810 | -8 | 71,593 | 1.6% | 14.08B | 1 |
| 74 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,760 | +6 | 90,469 | 1.4% | 2.22B | 1 |
| 75 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,675 | +11 | 104,171 | 1.3% | 30.68B | 1 |
| 76 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,557 | +145 | 421,434 | 0.5% | 353.4M | 1 |
| 77 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,422 | +154 | 402,826 | 0.5% | 3.21B | 1 |
| 78 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,420 | +164 | 417,982 | 0.5% | 1.20B | 1 |
| 79 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2,280 | +36 | 24,365 | 1.8% | 4.30B | 2 |
| 80 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,096 | -8 | 455,370 | 0.4% | 40.43B | 1 |
| 81 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,075 | -5 | 82,058 | 1.1% | 7.45B | 1 |
| 82 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 2,074 | -1 | 53,129 | 1.4% | 9.24B | 4 |
| 83 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 2,040 | -1 | 359,698 | 0.4% | — | 3 |
| 84 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,993 | +7 | 109,585 | 1.0% | 7.45B | 1 |
| 85 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,984 | -3 | 161,230 | 0.8% | 1.10B | 1 |
| 86 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,896 | -2 | 187,944 | 0.7% | 6.74B | 1 |
| 87 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,891 | -2 | 304,620 | 0.5% | 6.74B | 2 |
| 88 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,882 | 0 | 36,182 | 1.4% | 22.64B | 1 |
| 89 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,827 | +7 | 10,929 | 1.6% | 9.82B | 1 |
| 90 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,827 | -4 | 148,650 | 0.7% | 13.02B | 1 |
| 91 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,815 | +4 | 180,893 | 0.6% | 12.25B | 6 |
| 92 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,681 | -41 | 231,586 | 0.5% | 35.13B | 4 |
| 93 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,548 | -2 | 55,683 | 1.0% | 7.24B | 5 |
| 94 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 1,511 | +25 | 158,278 | 0.6% | 23.57B | 2 |
| 95 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,472 | -2 | 54,397 | 1.0% | 7.24B | 1 |
| 96 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,443 | +135 | 2,334 | 1.4% | 9.15B | 2 |
| 97 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,417 | -11 | 803,073 | 0.2% | — | 3 |
| 98 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,248 | -4 | 59,534 | 0.8% | 1.35B | 3 |
| 99 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,171 | 0 | 175,824 | 0.4% | 11.51B | 9 |
| 100 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,108 | -61 | 41,405 | 0.8% | 70.55B | 3 |
| 101 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,105 | -73 | 45,254 | 0.8% | 12.25B | 3 |
| 102 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,087 | +4 | 97,352 | 0.6% | 1.35B | 8 |
| 103 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,056 | -17 | 15,566 | 0.9% | 4.33B | 3 |
| 104 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,050 | +21 | 57,319 | 0.7% | 7.55B | 1 |
| 105 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 919 | -6 | 671,866 | 0.1% | 7.45B | 2 |
| 106 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 905 | -32 | 10,049 | 0.8% | 4.30B | 3 |
| 107 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 885 | -18 | 219,569 | 0.3% | 12.19B | 3 |
| 108 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 837 | +7 | 45,646 | 0.6% | 12.19B | 2 |
| 109 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 833 | -14 | 2,105 | 0.8% | 608.3M | 1 |
| 110 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 760 | -12 | 24,461 | 0.6% | 11.17B | 5 |
| 111 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 702 | +8 | 32,149 | 0.5% | 33.12B | 1 |
| 112 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 646 | -13 | 8,737 | 0.6% | 9.57B | 1 |
| 113 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 638 | +3 | 34,966 | 0.5% | 14.03B | 1 |
| 114 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 633 | -20 | 9,736 | 0.6% | 28.84B | 3 |
| 115 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 629 | -15 | 32,199 | 0.5% | 11.17B | 5 |
| 116 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 622 | -17 | 82,231 | 0.3% | 7.04B | 4 |
| 117 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 612 | +2 | 112,682 | 0.3% | 7.29B | 2 |
| 118 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 610 | -88 | 233,799 | 0.2% | — | 2 |
| 119 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 590 | -13 | 17,340 | 0.5% | 1.54B | 4 |
| 120 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 532 | +2 | 4,007 | 0.5% | 30.68B | 1 |
| 121 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 518 | +49 | 518 | 0.5% | 9.09B | 1 |
| 122 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 516 | -51 | 28,165 | 0.4% | 9.24B | 2 |
| 123 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 478 | +3 | 3,315 | 0.5% | 31.59B | 6 |
| 124 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 469 | -180 | 21,109 | 0.4% | 3.20B | 2 |
| 125 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 427 | +21 | 38,224 | 0.3% | 27.23B | 3 |
| 126 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 424 | +34 | 424 | 0.4% | 9.09B | 1 |
| 127 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 413 | +2 | 4,677 | 0.4% | 8.03B | 3 |
| 128 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 402 | -18 | 22,345 | 0.3% | 9.24B | 2 |
| 129 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 384 | -19 | 5,889 | 0.4% | 11.51B | 5 |
| 130 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 356 | +2 | 22,422 | 0.3% | 2.61B | 2 |
| 131 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 347 | +4 | 70,791 | 0.2% | 8.03B | 3 |
| 132 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 341 | -14 | 12,392 | 0.3% | 27.23B | 2 |
| 133 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 334 | -188 | 1,840 | 0.3% | 852,480 | 2 |
| 134 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 276 | +36 | 42,145 | 0.2% | 11.17B | 1 |
| 135 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 255 | -3 | 107,452 | 0.1% | — | 3 |
| 136 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 243 | +20 | 33,090 | 0.2% | 40.43B | 2 |
| 137 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 238 | +5 | 1,452 | 0.2% | 1.62B | 1 |
| 138 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 209 | -1 | 29,932 | 0.2% | 1.01B | 1 |
| 139 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 204 | +6 | 39,580 | 0.1% | 7.48B | 2 |
| 140 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 203 | +6 | 322,427 | 0.0% | 7.24B | 2 |
| 141 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 200 | -2 | 16,796 | 0.2% | 7.29B | 2 |
| 142 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 183 | -3 | 44,812 | 0.1% | 7.70B | 5 |
| 143 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 172 | +3 | 28,564 | 0.1% | 46.70B | 6 |
| 144 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 162 | +36 | 3,028 | 0.2% | 40.43B | 2 |
| 145 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 162 | +13 | 183 | 0.2% | 3.89B | 1 |
| 146 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 155 | -1 | 19,815 | 0.1% | 68.98B | 2 |
| 147 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 155 | -3 | 2,826 | 0.2% | 3.02B | 1 |
| 148 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 155 | -2 | 211 | 0.2% | 4.55B | 1 |
| 149 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 145 | +6 | 12,845 | 0.1% | 70.55B | 2 |
| 150 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 139 | -1 | 78,678 | 0.1% | — | 1 |
| 151 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 133 | +16 | 1,886 | 0.1% | — | 1 |
| 152 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 132 | 0 | 306,790 | 0.0% | 1.47B | 4 |
| 153 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 129 | -8 | 4,523 | 0.1% | — | 1 |
| 154 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 129 | +1 | 5,278 | 0.1% | 437.8M | 1 |
| 155 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 117 | -24 | 1,658 | 0.1% | 1.64B | 1 |
| 156 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 110 | 0 | 111,754 | 0.1% | 7.54B | 3 |
| 157 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 109 | +5 | 38,817 | 0.1% | 70.55B | 3 |
| 158 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 106 | -2 | 2,641 | 0.1% | — | 1 |
| 159 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 104 | -44 | 2,916 | 0.1% | 4.02B | 2 |
| 160 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 103 | -1 | 7,540 | 0.1% | 31.59B | 6 |
| 161 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 100 | +2 | 5,146 | 0.1% | 70.55B | 3 |
| 162 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 100 | +1 | 500 | 0.1% | 437.8M | 1 |
| 163 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 97 | -3 | 1,429 | 0.1% | 9.66B | 1 |
| 164 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 95 | -3 | 3,082 | 0.1% | 2.06B | 1 |
| 165 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 89 | 0 | 1,180 | 0.1% | 380.0M | 1 |
| 166 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 84 | 0 | 5,565 | 0.1% | — | 1 |
| 167 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 83 | +1 | 14,837 | 0.1% | 1.35B | 1 |
| 168 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 77 | 0 | 297 | 0.1% | 437.8M | 1 |
| 169 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 76 | -9 | 2,116 | 0.1% | 8.90B | 1 |
| 170 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 76 | -1 | 234 | 0.1% | 437.8M | 1 |
| 171 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 73 | +1 | 4,691 | 0.1% | — | 1 |
| 172 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 72 | 0 | 127 | 0.1% | 4.33B | 1 |
| 173 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 65 | -1 | 512 | 0.1% | 9.66B | 1 |
| 174 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 63 | +22 | 94 | 0.1% | 9.10B | 1 |
| 175 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 59 | -1 | 334 | 0.1% | 437.8M | 1 |
| 176 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 53 | -3 | 649 | 0.1% | 6.25B | 2 |
| 177 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 52 | 0 | 907 | 0.1% | — | 1 |
| 178 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 45 | -1 | 1,351 | 0.0% | 560.9M | 1 |
| 179 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 45 | 0 | 547,906 | 0.0% | 23.85B | 1 |
| 180 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 45 | +1 | 948 | 0.0% | 7.24B | 1 |
| 181 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 42 | 0 | 1,141 | 0.0% | 3.02B | 1 |
| 182 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 40 | -2 | 3,730 | 0.0% | 8.19B | 1 |
| 183 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 35 | 0 | 1,480 | 0.0% | 8.03B | 1 |
| 184 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 32 | -1 | 164 | 0.0% | 7.24B | 1 |
| 185 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 32 | +3 | 398 | 0.0% | 12.25B | 1 |
| 186 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 27 | -2 | 613 | 0.0% | 1.35B | 1 |
| 187 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 26 | 0 | 141,987 | 0.0% | 20.92B | 5 |
| 188 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 8 | 0 | 893,762 | 0.0% | 186.1M | 4 |
| 189 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 7 | 0 | 262,851 | 0.0% | 7.11B | 5 |
| 190 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 6 | 0 | 1,509 | 0.0% | 31.58B | 2 |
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
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,067,235 | 304,114,414 | 27 | 2.0% |
| 2 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 223,899 | 543,212 | 7 | 34.8% |
| 3 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 215,894 | 6,595,036 | 13 | 3.2% |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 126,006 | 6,126,296 | 7 | 2.0% |
| 5 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 73,996 | 2,719,700 | 18 | 2.6% |
| 6 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 61,032 | 169,901 | 2 | 22.6% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 46,448 | 1,469,318 | 10 | 3.0% |
| 8 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 28,336 | 52,264 | 4 | 18.6% |
| 9 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 20,106 | 601,853 | 5 | 2.9% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 17,513 | 1,332,444 | 6 | 1.2% |
| 11 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | BG | 14,261 | 575,480 | 13 | 2.1% |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 12,340 | 456,858 | 6 | 2.2% |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,226 | 376,272 | 13 | 2.4% |
| 14 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,331 | 206,285 | 3 | 2.1% |
| 15 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,959 | 162,583 | 5 | 2.3% |
| 16 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,707 | 497,824 | 3 | 1.0% |
| 17 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,669 | 15,616 | 2 | 4.9% |
| 18 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 5,544 | 81,779 | 4 | 3.0% |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 5,183 | 405,090 | 12 | 1.0% |
| 20 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 4,987 | 863,509 | 3 | 0.5% |
| 21 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,096 | 702,692 | 2 | 0.5% |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,931 | 664,318 | 2 | 0.5% |
| 23 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,207 | 108,178 | 2 | 1.5% |
| 24 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 3,085 | 2,166,367 | 9 | 0.1% |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,445 | 172,336 | 4 | 0.9% |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 2,437 | 1,164,139 | 4 | 0.2% |
| 27 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 792 | 94,131 | 7 | 0.4% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 158 | 727,383 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,105,121 | 61,496,439 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 219,872 | 409,684 | 9 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 134,962 | 4,309,782 | 11 |
| 4 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 86,695 | 4,708,323 | 15 |
| 5 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Kolibri-1 | 60,410 | 87,670 | 17 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 31,110 | 746,616 | 19 |
| 7 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 27,749 | 39,900 | 21 |
| 8 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 16,235 | 256,248 | 26 |
| 9 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 7,161 | 59,433 | 39 |
| 10 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,944 | 121,893 | 45 |
| 11 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 3B v1.0 | 5,775 | 140,669 | 47 |
| 12 | [PleIAs](https://huggingface.co/PleIAs) | Monad | 4,684 | 40,841 | 52 |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 4,539 | 80,743 | 54 |
| 14 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,415 | 157,131 | 56 |
| 15 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,893 | 380,265 | 60 |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,842 | 4,687 | 61 |
| 17 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | BgGPT Gemma 3 27B | 3,297 | 23,487 | 67 |
| 18 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,863 | 96,814 | 70 |
| 19 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,810 | 71,593 | 73 |
| 20 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,675 | 104,171 | 75 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 2,075 | 82,058 | 81 |
| 22 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 2,040 | 359,698 | 83 |
| 23 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,984 | 161,230 | 85 |
| 24 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,815 | 180,893 | 91 |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,417 | 803,073 | 97 |
| 26 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,248 | 59,534 | 98 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 238 | 1,452 | 137 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 110 | 111,754 | 156 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [cjvt](https://huggingface.co/cjvt) | 34.8% | 223,899 | 543,212 | 2 |
| 2 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 22.6% | 61,032 | 169,901 | 6 |
| 3 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 18.6% | 28,336 | 52,264 | 8 |
| 4 | [domyn](https://huggingface.co/domyn) | 4.9% | 5,669 | 15,616 | 17 |
| 5 | [speakleash](https://huggingface.co/speakleash) | 3.2% | 215,894 | 6,595,036 | 3 |
| 6 | [openeurollm](https://huggingface.co/openeurollm) | 3.0% | 5,544 | 81,779 | 18 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | 3.0% | 46,448 | 1,469,318 | 7 |
| 8 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.9% | 20,106 | 601,853 | 9 |
| 9 | [utter-project](https://huggingface.co/utter-project) | 2.6% | 73,996 | 2,719,700 | 5 |
| 10 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,226 | 376,272 | 13 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.3% | 5,959 | 162,583 | 15 |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | 2.2% | 12,340 | 456,858 | 12 |
| 13 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.1% | 14,261 | 575,480 | 11 |
| 14 | [ilsp](https://huggingface.co/ilsp) | 2.1% | 6,331 | 206,285 | 14 |
| 15 | [swiss-ai](https://huggingface.co/swiss-ai) | 2.0% | 126,006 | 6,126,296 | 4 |
| 16 | [mistralai](https://huggingface.co/mistralai) | 2.0% | 6,067,235 | 304,114,414 | 1 |
| 17 | [TildeAI](https://huggingface.co/TildeAI) | 1.5% | 3,207 | 108,178 | 23 |
| 18 | [PleIAs](https://huggingface.co/PleIAs) | 1.2% | 17,513 | 1,332,444 | 10 |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1.0% | 5,183 | 405,090 | 19 |
| 20 | [OPI-PG](https://huggingface.co/OPI-PG) | 1.0% | 5,707 | 497,824 | 16 |
| 21 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,445 | 172,336 | 25 |
| 22 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 4,987 | 863,509 | 20 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,931 | 664,318 | 22 |
| 24 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,096 | 702,692 | 21 |
| 25 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 792 | 94,131 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.2% | 2,437 | 1,164,139 | 26 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 3,085 | 2,166,367 | 24 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 158 | 727,383 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
