# European LLM Hugging Face download leaderboard

- **Snapshot date:** 2026-12-07
- **Generated at:** 2026-12-07T18:55:02Z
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
| 1 | Mistral 7B v0.3 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,208,596 | +18,947 | 62,416,084 | 3.5% | 7.25B | 2 |
| 2 | Mistral 7B v0.2 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 855,828 | +4,264 | 67,562,711 | 1.3% | 7.24B | 1 |
| 3 | Ministral 3 14B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 677,251 | +3,486 | 5,089,887 | 13.0% | 13.95B | 6 |
| 4 | Voxtral Mini 3B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 635,465 | +28,595 | 7,193,161 | 8.7% | 4.68B | 1 |
| 5 | Mistral 7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 409,612 | -3,236 | 46,837,712 | 0.9% | 7.24B | 2 |
| 6 | Mixtral 8x7B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 326,977 | +144 | 33,088,706 | 1.0% | 46.70B | 2 |
| 7 | Ministral 3 8B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 254,400 | +4,779 | 2,776,110 | 8.8% | 8.92B | 6 |
| 8 | Ministral 3 3B (2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 239,559 | +760 | 6,112,789 | 3.9% | 3.85B | 7 |
| 9 | GaMS3 12B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 191,688 | -8,460 | 476,487 | 33.3% | 12.77B | 4 |
| 10 | Mistral Small 3.1 (24B, 2503) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 175,510 | +1,258 | 5,177,701 | 3.3% | 24.01B | 2 |
| 11 | Ministral 8B Instruct (2410) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 120,163 | +7,959 | 8,718,714 | 1.4% | 8.02B | 1 |
| 12 | Bielik-11B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 115,324 | -7,665 | 4,318,987 | 2.6% | 11.34B | 11 |
| 13 | Mistral Small 3.2 (24B, 2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 111,131 | +285 | 5,726,962 | 1.9% | 24.01B | 1 |
| 14 | Mistral NeMo (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 89,818 | -945 | 16,741,911 | 0.5% | 12.25B | 3 |
| 15 | Mistral Small 24B (2501) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 83,964 | +1,213 | 7,796,789 | 1.1% | 23.57B | 2 |
| 16 | Soofi S Isar Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 63,128 | +3,654 | 75,589 | 36.0% | 31.59B | 6 |
| 17 | Mixtral 8x22B v0.1 | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 35,283 | -360 | 11,319,757 | 0.3% | 140.63B | 2 |
| 18 | Mistral Small 4 (119B, 2603) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 31,659 | +852 | 774,176 | 3.6% | 119.40B | 3 |
| 19 | Apertus 8B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 28,190 | +157 | 4,716,894 | 0.6% | 8.05B | 2 |
| 20 | Magistral Small (2509) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 26,298 | +1,769 | 391,810 | 5.3% | 24.01B | 2 |
| 21 | Salamandra 7B Instruct | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 25,695 | +174 | 754,672 | 3.0% | 7.77B | 5 |
| 22 | Mistral Large 4 (1T-A52B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 23,498 | +517 | 36,237 | 17.2% | — | 2 |
| 23 | Bielik-4.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 21,950 | +179 | 281,672 | 5.8% | 4.76B | 8 |
| 24 | Bielik-11B v3.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 21,405 | +340 | 21,410 | 17.6% | 11.17B | 8 |
| 25 | Mistral Medium 3.5 (128B) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 16,566 | +600 | 1,135,979 | 1.3% | 127.70B | 2 |
| 26 | Bielik-11B v2.3 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 16,060 | +127 | 814,635 | 1.8% | 11.25B | 10 |
| 27 | EuroLLM-1.7B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 15,236 | -86 | 260,263 | 4.2% | — | 1 |
| 28 | Mistral Large Instruct (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 13,511 | -203 | 4,956,685 | 0.3% | 122.61B | 1 |
| 29 | Apertus v1.5 8B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 13,075 | -171 | 758,243 | 1.5% | 8.90B | 5 |
| 30 | Bielik-11B v3.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 11,858 | +449 | 11,858 | 10.6% | 11.17B | 8 |
| 31 | Mistral Large 3 (675B, 2512) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 11,275 | +99 | 97,503 | 5.7% | — | 5 |
| 32 | Bielik-7B v0.1 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 10,599 | -155 | 533,634 | 1.7% | 7.24B | 8 |
| 33 | EuroLLM-9B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,785 | -75 | 169,594 | 3.6% | 9.15B | 1 |
| 34 | EuroLLM-1.7B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 9,327 | -49 | 954,192 | 0.9% | 1.66B | 1 |
| 35 | Mistral Small Instruct (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,995 | +167 | 5,398,817 | 0.2% | 22.25B | 1 |
| 36 | Pixtral 12B (2409) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 8,706 | -20 | 149,764 | 3.5% | — | 2 |
| 37 | Bielik-1.5B v3.0 | PL | SpeakLeash | [speakleash](https://huggingface.co/speakleash) | 7,963 | +221 | 71,245 | 4.7% | 1.60B | 10 |
| 38 | EuroLLM-22B (2512 base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,669 | -409 | 35,615 | 5.7% | 22.64B | 1 |
| 39 | EuroLLM-9B-Instruct | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 7,614 | -179 | 503,959 | 1.3% | 9.15B | 1 |
| 40 | Apertus v1.1 4B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 7,259 | +102 | 28,318 | 5.7% | 3.83B | 5 |
| 41 | Voxtral Small 24B (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 7,181 | +42 | 1,003,882 | 0.7% | 24.26B | 1 |
| 42 | OpenEuroLLM Prelude-base 9B | EU | openeurollm | [openeurollm](https://huggingface.co/openeurollm) | 6,600 | +353 | 83,361 | 3.6% | 9.09B | 1 |
| 43 | EuroLLM-22B-Instruct (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 6,370 | -28 | 610,125 | 0.9% | 22.64B | 1 |
| 44 | Apertus 70B (2509) | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 5,811 | +59 | 556,406 | 0.9% | 70.60B | 2 |
| 45 | Llama-Krikri 8B | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 5,591 | +131 | 124,087 | 2.5% | 8.42B | 7 |
| 46 | Minerva 350M v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,536 | +2 | 163,537 | 2.1% | 351.6M | 1 |
| 47 | Minerva 3B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 5,500 | +3 | 142,567 | 2.3% | 2.89B | 1 |
| 48 | Baguettotron | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 5,294 | +47 | 49,732 | 3.5% | 13.29B | 3 |
| 49 | Bielik-Minitron 7B v3.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 5,276 | +84 | 135,808 | 2.2% | 7.48B | 10 |
| 50 | Llama-Poro 2 8B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 5,183 | -143 | 60,208 | 3.2% | 8.03B | 7 |
| 51 | Magistral Small (2506) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 5,168 | +110 | 811,543 | 0.6% | 23.57B | 2 |
| 52 | Salamandra 2B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 5,120 | +289 | 156,961 | 2.0% | 2.25B | 7 |
| 53 | Minerva 7B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 4,939 | +36 | 144,958 | 2.0% | 7.40B | 3 |
| 54 | Apertus v1.1 0.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,600 | -147 | 26,676 | 3.6% | 572.6M | 5 |
| 55 | Apertus v1.1 1.5B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,481 | +52 | 20,384 | 3.7% | 1.51B | 6 |
| 56 | Maestrale Chat v0.4 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 4,392 | +22 | 158,672 | 1.7% | 7.24B | 4 |
| 57 | ALIA 40B Instruct (2606) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 4,209 | +5 | 13,622 | 3.7% | 40.43B | 2 |
| 58 | Monad | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 4,139 | +11 | 41,915 | 2.9% | 56.7M | 1 |
| 59 | Apertus v1.5 70B | CH | swiss-ai | [swiss-ai](https://huggingface.co/swiss-ai) | 4,090 | +42 | 39,977 | 2.9% | 72.01B | 4 |
| 60 | Salamandra 7B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 3,890 | +48 | 57,110 | 2.5% | 7.77B | 3 |
| 61 | Domyn Edge | IT | Domyn | [domyn](https://huggingface.co/domyn) | 3,876 | +29 | 5,748 | 3.7% | 3.93B | 2 |
| 62 | Modello Italia 9B | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 3,804 | +45 | 127,952 | 1.7% | 8.54B | 2 |
| 63 | Occiglot 7B (bilingual) | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 3,800 | +22 | 381,668 | 0.8% | 7.24B | 8 |
| 64 | Bielik-11B v2.2 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 3,771 | +74 | 173,377 | 1.4% | 11.17B | 16 |
| 65 | EuroMoE 2.6B-A0.6B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 3,722 | +18 | 44,287 | 2.6% | 2.61B | 3 |
| 66 | MamayLM Gemma 3 4B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,706 | +165 | 26,373 | 2.9% | 4.30B | 2 |
| 67 | BgGPT Gemma 3 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,455 | -1,846 | 25,945 | 2.7% | 27.43B | 3 |
| 68 | Mistral Large Instruct (2407) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 3,378 | +30 | 5,050,271 | 0.1% | 122.61B | 1 |
| 69 | MamayLM Gemma 3 12B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 3,194 | -8 | 23,665 | 2.6% | 12.19B | 2 |
| 70 | Minerva Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 2,980 | +14 | 99,001 | 1.5% | 2.89B | 1 |
| 71 | Velvet 14B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,904 | +1 | 72,647 | 1.7% | 14.08B | 1 |
| 72 | TildeOpen 30B | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 2,839 | +82 | 105,092 | 1.4% | 30.68B | 1 |
| 73 | AI Sweden Llama 3 8B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2,734 | +148 | 97,707 | 1.4% | 8.03B | 10 |
| 74 | Velvet 2B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2,733 | -5 | 91,403 | 1.4% | 2.22B | 1 |
| 75 | Pleias 350M Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,402 | -4 | 421,790 | 0.5% | 353.4M | 1 |
| 76 | Pleias 1.2B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,269 | -3 | 418,245 | 0.4% | 1.20B | 1 |
| 77 | Pleias 3B Preview | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 2,267 | 0 | 403,095 | 0.5% | 3.21B | 1 |
| 78 | Magistral Small (2507) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 2,184 | +301 | 159,304 | 0.8% | 23.57B | 2 |
| 79 | EuroLLM 1.5 9B | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 2,166 | +44 | 3,109 | 2.1% | 9.15B | 2 |
| 80 | ALIA 40B (base) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 2,108 | +29 | 455,725 | 0.4% | 40.43B | 1 |
| 81 | Teuken 7B v0.4 (research) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 2,010 | -35 | 82,729 | 1.1% | 7.45B | 1 |
| 82 | Teuken 7B v0.4 (commercial) | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 1,987 | -26 | 110,245 | 0.9% | 7.45B | 1 |
| 83 | GaMS 9B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 1,964 | -30 | 53,709 | 1.3% | 9.24B | 4 |
| 84 | TRURL 2 13B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,937 | -30 | 360,307 | 0.4% | — | 3 |
| 85 | Qra 1B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,841 | -35 | 161,852 | 0.7% | 1.10B | 1 |
| 86 | EuroLLM-9B (2512) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,819 | -665 | 14,692 | 1.6% | 9.15B | 1 |
| 87 | EuroLLM-22B-Instruct (Preview) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 1,813 | -36 | 36,761 | 1.3% | 22.64B | 1 |
| 88 | TRURL 2 7B | PL | Voicelab | [Voicelab](https://huggingface.co/Voicelab) | 1,794 | -36 | 305,191 | 0.4% | 6.74B | 2 |
| 89 | Domyn Small v1.0 | IT | Domyn | [domyn](https://huggingface.co/domyn) | 1,783 | +21 | 11,393 | 1.6% | 9.82B | 1 |
| 90 | Qra 7B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,777 | -32 | 188,516 | 0.6% | 6.74B | 1 |
| 91 | Qra 13B | PL | OPI-PG | [OPI-PG](https://huggingface.co/OPI-PG) | 1,751 | -33 | 149,211 | 0.7% | 13.02B | 1 |
| 92 | BgGPT Gemma 3 4B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,694 | +562 | 16,420 | 1.5% | 4.33B | 3 |
| 93 | PLLuM 12B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 1,694 | -34 | 181,425 | 0.6% | 12.25B | 6 |
| 94 | Maestrale Chat v0.3 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,549 | +7 | 56,225 | 1.0% | 7.24B | 5 |
| 95 | MamayLM Gemma 3 27B v2.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 1,495 | +671 | 10,772 | 1.3% | 28.84B | 3 |
| 96 | Maestrale Chat v0.2 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 1,469 | +9 | 54,913 | 0.9% | 7.24B | 1 |
| 97 | Poro 34B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 1,287 | +14 | 231,978 | 0.4% | 35.13B | 4 |
| 98 | Bielik-11B v2.6 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 1,219 | +32 | 176,269 | 0.4% | 11.51B | 9 |
| 99 | LeoLM HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 1,217 | +21 | 803,423 | 0.1% | — | 3 |
| 100 | CroissantLLM Base | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,214 | +20 | 59,840 | 0.8% | 1.35B | 3 |
| 101 | CroissantLLM Chat v0.1 | FR | croissantllm | [croissantllm](https://huggingface.co/croissantllm) | 1,109 | +13 | 97,680 | 0.6% | 1.35B | 8 |
| 102 | EuroLLM-9B (base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 947 | -606 | 87,511 | 0.5% | 9.15B | 1 |
| 103 | PLLuM 12B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 875 | +3 | 45,516 | 0.6% | 12.25B | 3 |
| 104 | MamayLM Gemma 3 12B v1.0 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 874 | +16 | 45,922 | 0.6% | 12.19B | 2 |
| 105 | Teuken 7B v0.6 | DE | openGPT-X | [openGPT-X](https://huggingface.co/openGPT-X) | 872 | +11 | 672,123 | 0.1% | 7.45B | 2 |
| 106 | Baguettotron 600M | FR | PleIAs | [PleIAs](https://huggingface.co/PleIAs) | 778 | +12 | 2,356 | 0.8% | 608.3M | 1 |
| 107 | Viking 7B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 760 | +1 | 57,526 | 0.5% | 7.55B | 1 |
| 108 | Bielik-11B v2.0 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 739 | +12 | 24,711 | 0.6% | 11.17B | 5 |
| 109 | OpenEuroLLM Prelude-long 9B | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 669 | +17 | 669 | 0.7% | 9.09B | 1 |
| 110 | Llama-Poro 2 70B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 663 | +8 | 41,582 | 0.5% | 70.55B | 3 |
| 111 | BgGPT Gemma 3 12B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 643 | -1 | 219,812 | 0.2% | 12.19B | 3 |
| 112 | Bielik-11B v2.1 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 633 | +8 | 32,408 | 0.5% | 11.17B | 5 |
| 113 | PLLuM 4B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 613 | -46 | 10,186 | 0.6% | 4.30B | 3 |
| 114 | Viking 33B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 605 | +7 | 32,361 | 0.5% | 33.12B | 1 |
| 115 | Viking 13B | FI | LumiOpen | [LumiOpen](https://huggingface.co/LumiOpen) | 582 | 0 | 35,155 | 0.4% | 14.03B | 1 |
| 116 | GaMS 1B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 560 | +2 | 17,529 | 0.5% | 1.54B | 4 |
| 117 | TildeOpen 30B (64k) | LV | Tilde | [TildeAI](https://huggingface.co/TildeAI) | 504 | +7 | 4,168 | 0.5% | 30.68B | 1 |
| 118 | BgGPT Gemma 2 2.6B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 462 | +16 | 22,643 | 0.4% | 2.61B | 2 |
| 119 | EuroVLM 9B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 417 | -10 | 8,846 | 0.4% | 9.57B | 1 |
| 120 | ALIA 40B Instruct (2601) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 412 | +10 | 33,305 | 0.3% | 40.43B | 2 |
| 121 | GaMS 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 409 | +24 | 38,301 | 0.3% | 27.23B | 3 |
| 122 | BgGPT Gemma 2 9B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 398 | -8 | 28,389 | 0.3% | 9.24B | 2 |
| 123 | GaMS 2B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 397 | +26 | 21,210 | 0.3% | 3.20B | 2 |
| 124 | Bielik-11B v2.5 | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 389 | 0 | 5,990 | 0.4% | 11.51B | 5 |
| 125 | Bielik-11B v2 (base) | PL | SpeakLeash / ACK Cyfronet AGH | [speakleash](https://huggingface.co/speakleash) | 383 | +5 | 42,321 | 0.3% | 11.17B | 1 |
| 126 | Soofi S Rhine Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 361 | +24 | 3,346 | 0.3% | 31.59B | 6 |
| 127 | Llama-PLLuM 8B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 360 | +2 | 4,786 | 0.3% | 8.03B | 3 |
| 128 | BgGPT 7B v0.2 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 358 | +12 | 112,836 | 0.2% | 7.29B | 2 |
| 129 | Pharia-1-LLM-7B-control | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 353 | -23 | 82,300 | 0.2% | 7.04B | 4 |
| 130 | MamayLM Gemma 2 9B v0.1 | UA | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 330 | +17 | 22,503 | 0.3% | 9.24B | 2 |
| 131 | ALIA 40B Instruct (2605) | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 310 | +5 | 3,210 | 0.3% | 40.43B | 2 |
| 132 | LeoLM Mistral HessianAI 7B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 294 | +10 | 233,897 | 0.1% | — | 2 |
| 133 | BgGPT Gemma 2 27B | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 290 | +4 | 12,527 | 0.3% | 27.23B | 2 |
| 134 | BgGPT 7B v0.1 | BG | INSAIT | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 273 | +2 | 16,944 | 0.2% | 7.29B | 2 |
| 135 | Llama-PLLuM 8B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 272 | -1 | 70,851 | 0.2% | 8.03B | 3 |
| 136 | TowerVision 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 242 | +12 | 2,970 | 0.2% | 3.02B | 1 |
| 137 | Occiglot 7B EU5 | EU | occiglot | [occiglot](https://huggingface.co/occiglot) | 229 | 0 | 322,524 | 0.1% | 7.24B | 2 |
| 138 | Meltemi 7B v1 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 224 | +5 | 44,896 | 0.2% | 7.70B | 5 |
| 139 | Llama-PLLuM 70B (2512) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 215 | +2 | 12,940 | 0.2% | 70.55B | 2 |
| 140 | Meltemi 7B v1.5 | GR | ILSP | [ilsp](https://huggingface.co/ilsp) | 213 | 0 | 39,665 | 0.2% | 7.48B | 2 |
| 141 | LeoLM HessianAI 13B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 204 | +4 | 107,508 | 0.1% | — | 3 |
| 142 | Open Zagreus 0.4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 203 | +81 | 611 | 0.2% | 437.8M | 1 |
| 143 | GPT-sl Base | SI | CJVT UL | [cjvt](https://huggingface.co/cjvt) | 197 | +20 | 1,955 | 0.2% | — | 1 |
| 144 | Zagreus 0.4B (ITA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 188 | +65 | 5,377 | 0.2% | 437.8M | 1 |
| 145 | PLLuM 8x7B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 165 | +9 | 28,605 | 0.1% | 46.70B | 6 |
| 146 | Pixtral Large (2411) | FR | Mistral AI | [mistralai](https://huggingface.co/mistralai) | 144 | -3 | 4,590 | 0.1% | — | 1 |
| 147 | Zagreus 0.4B (FRA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 143 | +68 | 316 | 0.1% | 437.8M | 1 |
| 148 | Minerva 1B v1.0 | IT | SapienzaNLP | [sapienzanlp](https://huggingface.co/sapienzanlp) | 142 | 0 | 29,955 | 0.1% | 1.01B | 1 |
| 149 | Zagreus 0.4B (SPA) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 141 | +66 | 381 | 0.1% | 437.8M | 1 |
| 150 | Mambaoutai 1.6B | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 135 | +3 | 1,489 | 0.1% | 1.62B | 1 |
| 151 | Velvet2 3B | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 133 | -2 | 214 | 0.1% | 3.89B | 1 |
| 152 | Zagreus 0.4B (POR) | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 133 | +71 | 419 | 0.1% | 437.8M | 1 |
| 153 | Nesso 0.4B Instruct | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 130 | +1 | 1,452 | 0.1% | 560.9M | 1 |
| 154 | Alfred 40B (1023) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 122 | +1 | 78,719 | 0.1% | — | 1 |
| 155 | Soofi S Instruct Preview | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 122 | 0 | 7,588 | 0.1% | 31.58B | 6 |
| 156 | LeoLM HessianAI 70B | DE | LeoLM | [LeoLM](https://huggingface.co/LeoLM) | 121 | +2 | 19,840 | 0.1% | 68.98B | 2 |
| 157 | NorwAI Mistral-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 121 | 0 | 111,767 | 0.1% | 7.54B | 3 |
| 158 | Nesso 4B | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 117 | +1 | 2,968 | 0.1% | 4.02B | 2 |
| 159 | Llama-PLLuM 70B (2412) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 114 | +2 | 38,838 | 0.1% | 70.55B | 3 |
| 160 | Tyr 7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 111 | +6 | 1,017 | 0.1% | 7.24B | 1 |
| 161 | PAGnol small | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 104 | +1 | 4,743 | 0.1% | — | 1 |
| 162 | EuroVLM 1.7B Preview | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 103 | +4 | 3,112 | 0.1% | 2.06B | 1 |
| 163 | PAGnol medium | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 100 | +8 | 1,229 | 0.1% | 380.0M | 1 |
| 164 | GaMS2 27B | SI | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | [cjvt](https://huggingface.co/cjvt) | 95 | -1 | 1,874 | 0.1% | 852,480 | 2 |
| 165 | Alfred 40B (0723) | FR | LightOn | [lightonai](https://huggingface.co/lightonai) | 89 | +2 | 5,595 | 0.1% | — | 1 |
| 166 | TowerVision 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 88 | -1 | 1,446 | 0.1% | 9.66B | 1 |
| 167 | PAGnol xl | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 87 | +1 | 1,688 | 0.1% | 1.64B | 1 |
| 168 | Llama-PLLuM 70B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 84 | +5 | 5,159 | 0.1% | 70.55B | 3 |
| 169 | EuroLLM-22B (Preview base) | EU | utter-project | [utter-project](https://huggingface.co/utter-project) | 79 | -2 | 2,656 | 0.1% | — | 1 |
| 170 | CroissantCool v0.2 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 76 | 0 | 14,858 | 0.1% | 1.35B | 1 |
| 171 | TowerVideo 9B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 74 | +3 | 532 | 0.1% | 9.66B | 1 |
| 172 | Salamandra VL 7B (2512) | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 66 | +3 | 2,134 | 0.1% | 8.90B | 1 |
| 173 | TowerVideo 2B | EU | UTTER consortium | [utter-project](https://huggingface.co/utter-project) | 63 | 0 | 1,170 | 0.1% | 3.02B | 1 |
| 174 | Velvet2 3B Vision | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 63 | 0 | 131 | 0.1% | 4.33B | 1 |
| 175 | PAGnol large | FR | LightOn / Inria | [lightonai](https://huggingface.co/lightonai) | 57 | +3 | 930 | 0.1% | — | 1 |
| 176 | Flor 6.3B | ES | BSC-LT | [BSC-LT](https://huggingface.co/BSC-LT) | 52 | +1 | 661 | 0.1% | 6.25B | 2 |
| 177 | GPT-SW3 20B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 48 | 0 | 142,016 | 0.0% | 20.92B | 5 |
| 178 | NorwAI Magistral 24B reasoning | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 48 | 0 | 547,909 | 0.0% | 23.85B | 1 |
| 179 | PLLuM 12B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 40 | +2 | 410 | 0.0% | 12.25B | 1 |
| 180 | Salamandra 7B Vision | ES | Barcelona Supercomputing Center | [BSC-LT](https://huggingface.co/BSC-LT) | 39 | +2 | 3,742 | 0.0% | 8.19B | 1 |
| 181 | Llama-PLLuM 8B (2508) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 36 | +1 | 1,487 | 0.0% | 8.03B | 1 |
| 182 | Maestrale Chat v0.1 | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 28 | +2 | 173 | 0.0% | 7.24B | 1 |
| 183 | CroissantCool v0.1 | FR | CroissantLLM consortium | [croissantllm](https://huggingface.co/croissantllm) | 26 | +1 | 620 | 0.0% | 1.35B | 1 |
| 184 | Velvet2 3B Speech | IT | Almawave | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 25 | 0 | 225 | 0.0% | 4.55B | 1 |
| 185 | GPT-SW3 1.3B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 17 | 0 | 306,790 | 0.0% | 1.47B | 4 |
| 186 | Soofi S Base | DE | Soofi Project | [Soofi-Project](https://huggingface.co/Soofi-Project) | 8 | 0 | 1,517 | 0.0% | 31.58B | 2 |
| 187 | GPT-SW3 126M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 6 | 0 | 893,762 | 0.0% | 186.1M | 4 |
| 188 | PLLuM 12B nc (2507) | PL | CYFRAGOVPL / PLLuM consortium | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 5 | 0 | 6,176 | 0.0% | 12.25B | 3 |
| 189 | GPT-SW3 6.7B v2 | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 4 | -3 | 262,851 | 0.0% | 7.11B | 5 |
| 190 | NorwAI Mixtral-8x7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 3 | 0 | 2,175 | 0.0% | 47.00B | 2 |
| 191 | GPT-SW3 40B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 2 | 0 | 59,798 | 0.0% | 39.93B | 2 |
| 192 | Emma 5 Boost | IT | mii-llm | [mii-llm](https://huggingface.co/mii-llm) | 0 | 0 | 8 | 0.0% | 1.39B | 1 |
| 193 | GPT-SW3 356M | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 334,511 | 0.0% | 470.6M | 4 |
| 194 | GPT-SW3 6.7B | SE | AI Sweden | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0 | 0 | 68,906 | 0.0% | 7.11B | 1 |
| 195 | Kolibri-1 | DE | Aleph Alpha | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0 | -109,387 | 0 | 0.0% | — | 0 |
| 196 | NorwAI Llama2-7B | NO | NorwAI / NTNU | [NorwAI](https://huggingface.co/NorwAI) | 0 | 0 | 65,548 | 0.0% | 7.03B | 1 |
| 197 | OpenEuroLLM Prelude SFT Excellent v0.1 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |
| 198 | OpenEuroLLM Prelude SFT Excellent v0.2 | EU | OpenEuroLLM | [openeurollm](https://huggingface.co/openeurollm) | 0 | 0 | 0 | 0.0% | — | 0 |

## Organizations

Same downloads, aggregated across every model version an organization publishes.

| Rank | Organization | Developer | Country | Downloads (30d) | All-time | Models | Momentum |
| ---: | --- | --- | :---: | ---: | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral AI | FR | 6,382,120 | 306,529,555 | 27 | 2.1% |
| 2 | [speakleash](https://huggingface.co/speakleash) | SpeakLeash / ACK Cyfronet AGH | PL | 217,569 | 6,644,325 | 14 | 3.2% |
| 3 | [cjvt](https://huggingface.co/cjvt) | CJVT UL (Center za jezikovne vire in tehnologije, University of Ljubljana) | SI | 195,310 | 611,065 | 7 | 27.5% |
| 4 | [utter-project](https://huggingface.co/utter-project) | utter-project | EU | 67,534 | 2,740,840 | 18 | 2.4% |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | swiss-ai | CH | 67,506 | 6,146,898 | 7 | 1.1% |
| 6 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi Project | DE | 63,619 | 88,040 | 4 | 33.8% |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | BSC-LT | ES | 41,901 | 1,481,142 | 10 | 2.6% |
| 8 | [sapienzanlp](https://huggingface.co/sapienzanlp) | SapienzaNLP | IT | 19,921 | 608,969 | 5 | 2.8% |
| 9 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | INSAIT | UA | 17,172 | 584,751 | 13 | 2.5% |
| 10 | [PleIAs](https://huggingface.co/PleIAs) | PleIAs | FR | 17,149 | 1,337,133 | 6 | 1.2% |
| 11 | [mii-llm](https://huggingface.co/mii-llm) | mii-llm | IT | 11,473 | 380,516 | 13 | 2.4% |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | LumiOpen | FI | 9,080 | 458,810 | 6 | 1.6% |
| 13 | [openeurollm](https://huggingface.co/openeurollm) | openeurollm | EU | 7,269 | 84,030 | 4 | 3.9% |
| 14 | [ilsp](https://huggingface.co/ilsp) | ILSP | GR | 6,028 | 208,648 | 3 | 2.0% |
| 15 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Almawave | IT | 5,858 | 164,620 | 5 | 2.2% |
| 16 | [domyn](https://huggingface.co/domyn) | Domyn | IT | 5,659 | 17,141 | 2 | 4.8% |
| 17 | [OPI-PG](https://huggingface.co/OPI-PG) | OPI-PG | PL | 5,369 | 499,579 | 3 | 0.9% |
| 18 | [openGPT-X](https://huggingface.co/openGPT-X) | openGPT-X | DE | 4,869 | 865,097 | 3 | 0.5% |
| 19 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | CYFRAGOVPL / PLLuM consortium | PL | 4,473 | 406,379 | 12 | 0.9% |
| 20 | [occiglot](https://huggingface.co/occiglot) | occiglot | EU | 4,029 | 704,192 | 2 | 0.5% |
| 21 | [Voicelab](https://huggingface.co/Voicelab) | Voicelab | PL | 3,731 | 665,498 | 2 | 0.5% |
| 22 | [TildeAI](https://huggingface.co/TildeAI) | Tilde | LV | 3,343 | 109,260 | 2 | 1.6% |
| 23 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden | SE | 2,922 | 2,167,358 | 9 | 0.1% |
| 24 | [croissantllm](https://huggingface.co/croissantllm) | croissantllm | FR | 2,425 | 172,998 | 4 | 0.9% |
| 25 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM | DE | 1,836 | 1,164,668 | 4 | 0.1% |
| 26 | [lightonai](https://huggingface.co/lightonai) | LightOn | FR | 694 | 94,393 | 7 | 0.4% |
| 27 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Aleph Alpha | DE | 353 | 82,300 | 2 | 0.2% |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI / NTNU | NO | 172 | 727,399 | 4 | 0.0% |

### By best single model

Ranked by each organization's single highest-downloading model (no summing across versions) — who has the biggest individual hit.

| Rank | Organization | Best model | Downloads (30d) | All-time | Overall model rank |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | [mistralai](https://huggingface.co/mistralai) | Mistral 7B v0.3 | 2,208,596 | 62,416,084 | 1 |
| 2 | [cjvt](https://huggingface.co/cjvt) | GaMS3 12B | 191,688 | 476,487 | 9 |
| 3 | [speakleash](https://huggingface.co/speakleash) | Bielik-11B v3.0 | 115,324 | 4,318,987 | 12 |
| 4 | [Soofi-Project](https://huggingface.co/Soofi-Project) | Soofi S Isar Preview | 63,128 | 75,589 | 16 |
| 5 | [swiss-ai](https://huggingface.co/swiss-ai) | Apertus 8B (2509) | 28,190 | 4,716,894 | 19 |
| 6 | [BSC-LT](https://huggingface.co/BSC-LT) | Salamandra 7B Instruct | 25,695 | 754,672 | 21 |
| 7 | [utter-project](https://huggingface.co/utter-project) | EuroLLM-1.7B (base) | 15,236 | 260,263 | 27 |
| 8 | [openeurollm](https://huggingface.co/openeurollm) | OpenEuroLLM Prelude-base 9B | 6,600 | 83,361 | 42 |
| 9 | [ilsp](https://huggingface.co/ilsp) | Llama-Krikri 8B | 5,591 | 124,087 | 45 |
| 10 | [sapienzanlp](https://huggingface.co/sapienzanlp) | Minerva 350M v1.0 | 5,536 | 163,537 | 46 |
| 11 | [PleIAs](https://huggingface.co/PleIAs) | Baguettotron | 5,294 | 49,732 | 48 |
| 12 | [LumiOpen](https://huggingface.co/LumiOpen) | Llama-Poro 2 8B | 5,183 | 60,208 | 50 |
| 13 | [mii-llm](https://huggingface.co/mii-llm) | Maestrale Chat v0.4 | 4,392 | 158,672 | 56 |
| 14 | [domyn](https://huggingface.co/domyn) | Domyn Edge | 3,876 | 5,748 | 61 |
| 15 | [occiglot](https://huggingface.co/occiglot) | Occiglot 7B (bilingual) | 3,800 | 381,668 | 63 |
| 16 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | MamayLM Gemma 3 4B v1.0 | 3,706 | 26,373 | 66 |
| 17 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | Velvet 14B | 2,904 | 72,647 | 71 |
| 18 | [TildeAI](https://huggingface.co/TildeAI) | TildeOpen 30B | 2,839 | 105,092 | 72 |
| 19 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | AI Sweden Llama 3 8B | 2,734 | 97,707 | 73 |
| 20 | [openGPT-X](https://huggingface.co/openGPT-X) | Teuken 7B v0.4 (research) | 2,010 | 82,729 | 81 |
| 21 | [Voicelab](https://huggingface.co/Voicelab) | TRURL 2 13B | 1,937 | 360,307 | 84 |
| 22 | [OPI-PG](https://huggingface.co/OPI-PG) | Qra 1B | 1,841 | 161,852 | 85 |
| 23 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | PLLuM 12B (2412) | 1,694 | 181,425 | 93 |
| 24 | [LeoLM](https://huggingface.co/LeoLM) | LeoLM HessianAI 7B | 1,217 | 803,423 | 99 |
| 25 | [croissantllm](https://huggingface.co/croissantllm) | CroissantLLM Base | 1,214 | 59,840 | 100 |
| 26 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | Pharia-1-LLM-7B-control | 353 | 82,300 | 129 |
| 27 | [lightonai](https://huggingface.co/lightonai) | Mambaoutai 1.6B | 135 | 1,489 | 150 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | NorwAI Mistral-7B | 121 | 111,767 | 157 |

### By momentum

Sorted by momentum (highest first). Momentum highlights orgs whose recent downloads are large *relative to their lifetime total* — i.e. accelerating adoption, not legacy long-tail traffic from an old release.

| Momentum rank | Organization | Momentum | Downloads (30d) | All-time | Downloads rank |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | [Soofi-Project](https://huggingface.co/Soofi-Project) | 33.8% | 63,619 | 88,040 | 6 |
| 2 | [cjvt](https://huggingface.co/cjvt) | 27.5% | 195,310 | 611,065 | 3 |
| 3 | [domyn](https://huggingface.co/domyn) | 4.8% | 5,659 | 17,141 | 16 |
| 4 | [openeurollm](https://huggingface.co/openeurollm) | 3.9% | 7,269 | 84,030 | 13 |
| 5 | [speakleash](https://huggingface.co/speakleash) | 3.2% | 217,569 | 6,644,325 | 2 |
| 6 | [sapienzanlp](https://huggingface.co/sapienzanlp) | 2.8% | 19,921 | 608,969 | 8 |
| 7 | [BSC-LT](https://huggingface.co/BSC-LT) | 2.6% | 41,901 | 1,481,142 | 7 |
| 8 | [INSAIT-Institute](https://huggingface.co/INSAIT-Institute) | 2.5% | 17,172 | 584,751 | 9 |
| 9 | [mii-llm](https://huggingface.co/mii-llm) | 2.4% | 11,473 | 380,516 | 11 |
| 10 | [utter-project](https://huggingface.co/utter-project) | 2.4% | 67,534 | 2,740,840 | 4 |
| 11 | [AlmawaveLabs](https://huggingface.co/AlmawaveLabs) | 2.2% | 5,858 | 164,620 | 15 |
| 12 | [mistralai](https://huggingface.co/mistralai) | 2.1% | 6,382,120 | 306,529,555 | 1 |
| 13 | [ilsp](https://huggingface.co/ilsp) | 2.0% | 6,028 | 208,648 | 14 |
| 14 | [LumiOpen](https://huggingface.co/LumiOpen) | 1.6% | 9,080 | 458,810 | 12 |
| 15 | [TildeAI](https://huggingface.co/TildeAI) | 1.6% | 3,343 | 109,260 | 22 |
| 16 | [PleIAs](https://huggingface.co/PleIAs) | 1.2% | 17,149 | 1,337,133 | 10 |
| 17 | [swiss-ai](https://huggingface.co/swiss-ai) | 1.1% | 67,506 | 6,146,898 | 5 |
| 18 | [OPI-PG](https://huggingface.co/OPI-PG) | 0.9% | 5,369 | 499,579 | 17 |
| 19 | [croissantllm](https://huggingface.co/croissantllm) | 0.9% | 2,425 | 172,998 | 24 |
| 20 | [CYFRAGOVPL](https://huggingface.co/CYFRAGOVPL) | 0.9% | 4,473 | 406,379 | 19 |
| 21 | [openGPT-X](https://huggingface.co/openGPT-X) | 0.5% | 4,869 | 865,097 | 18 |
| 22 | [occiglot](https://huggingface.co/occiglot) | 0.5% | 4,029 | 704,192 | 20 |
| 23 | [Voicelab](https://huggingface.co/Voicelab) | 0.5% | 3,731 | 665,498 | 21 |
| 24 | [lightonai](https://huggingface.co/lightonai) | 0.4% | 694 | 94,393 | 26 |
| 25 | [Aleph-Alpha](https://huggingface.co/Aleph-Alpha) | 0.2% | 353 | 82,300 | 27 |
| 26 | [LeoLM](https://huggingface.co/LeoLM) | 0.1% | 1,836 | 1,164,668 | 25 |
| 27 | [AI-Sweden-Models](https://huggingface.co/AI-Sweden-Models) | 0.1% | 2,922 | 2,167,358 | 23 |
| 28 | [NorwAI](https://huggingface.co/NorwAI) | 0.0% | 172 | 727,399 | 28 |

## Notes

- Downloads are Hugging Face Hub **rolling last-30-day** counts, aggregated over official repos matched by config regexes (GGUF / MLX / FP8 / etc. when published by the same org).
- **Params** is the max reported parameter count among member repos (`safetensors.total`, else `gguf.total`).
- **Momentum** = `downloads_30d / (downloads_all_time + 100,000)` — a recency ratio damped by a smoothing constant so low-volume/brand-new rows can't look like they have outsized momentum from a handful of downloads. Higher = more of its lifetime downloads happened in the last 30 days.
- **Trend charts** use [`data/metrics/timeseries.jsonl`](data/metrics/timeseries.jsonl). Rolling-30d lines follow HF’s sliding window; daily Δ lines use day-over-day changes in `downloads_all_time` (approximate new downloads, not unique users).
- Machine-readable data: [`output/leaderboard.json`](output/leaderboard.json), [`output/leaderboard.csv`](output/leaderboard.csv), [`output/leaderboard_orgs.json`](output/leaderboard_orgs.json), [`output/leaderboard_orgs.csv`](output/leaderboard_orgs.csv).
- How this is built / how to add models: [`DEVELOPMENT.md`](DEVELOPMENT.md).
- This file is regenerated by CI (`fetch` workflow) via `scripts/render_leaderboard_md.py`.
