# Kazakh-language video corpus (Қазақша бейне корпусы)

39 Kazakh-language videos identified on Margulan Seisembai's YouTube channel @Margulan.Seissembai. Total runtime ~8.8 hours.

## Important note about Kazakh transcripts

YouTube does NOT provide automatic Kazakh subtitles for these videos. The auto-detection mistakenly identifies them as English source language, returning garbled output. Reliable Kazakh transcription requires Whisper-class ASR models with Kazakh language support.

In this repository:
- 2 short pilot videos transcribed via faster-whisper small (CPU): see `kk_*_whisper.txt` files.
- Remaining 37 videos: not yet transcribed. Listed below for community contribution. Full list of YouTube IDs is in `kk_videos_metadata.csv`.

To transcribe additional videos yourself: install `faster-whisper`, download audio with `yt-dlp --extract-audio --audio-format mp3`, transcribe with `faster-whisper --language kk --model small <audio.mp3>`. PR welcome.

## Index of all 39 videos (sorted by date)

### «Марғұлан не дейді?» series (political-economic analysis 2020)
- vgWAmTV9_t8: «Халық көшеде тонауға шығуы мүмкін». Қазақстандағы коронавирус.
- vHPcs_zwX9Q: Коронавирус Қазақстанға несімен қауіпті?
- iukMLpdVADc: Тоқаев кімнен қолдау іздейді?
- bbaND98_2Ts: 42500 теңге жеткіліксіз. Кем дегенде екі есе көбейту керек!
- uSlc3hNbu5w: Доллар құны 550 теңгеден әрі көтерілуі мүмкін бе?
- fuQ-4x4zx5c: Жәкішев бостандықта, Сайрагүл халықаралық сыйлық иегері.
- FCYS2KxeZEo: Ағаділ өлімі, қаржылық пирамидалар және коронавирус салдары.
- 0Ur1nhNvkZQ: Митингтер, Айсұлтан және тәуелсіздікті жоғалту қаупі.
- hT1vsQ9UWXU: Қордайдағы бүліншілік неден шықты?
- ayoXpyk4kY0: Қырғызстан, Армения автокөлік иелерінің митингі.
- a6SjDlFtZk0: Қазақ халқы ұлт ретінде жойылып кетудің алдында тұр. Не істеу керек?

### «Реформалар жайында 5 минут» с Михаилом Саакашвили (2020, на казахском с русскими субтитрами либо наоборот)
- US8AJpTDXNA: Сәтті реформалардың ұстанымдары. 1-эпизод.
- 4pDHe7LP-Ck: Білім беру реформалары. 2-эпизод.
- o33E2rZtYGY: Денсаулық сақтау реформасы. 3-эпизод.
- tHr0ZPKJ_vw: Бояусыз Халықаралық валюта қоры. 4-эпизод.
- mmDQS3wKp6Q: Полиция адал қызмет ете алады! Грузия осындай жағдайға қалай қол жеткізді?
- BqOeqxKqPNI: Грузия жемқорлықты қалай жеңді?
- Irpkt3EAnhQ: Жастар елді құтқара алады. Бұл үшін не керек?
- iXF1oVPfcUs: Жемқорлық пен ұзақ кезектерсіз кеден.

### Other Kazakh-language productions
- TBsCdH1k72s: Кітапсыққыш / Книговыжималка: «Рискуя собственной шкурой» Талеб (на казахском обзор!).
- vxnf68NgtFM: Қазақстан Иран мен АҚШ қақтығысы салдарынан 500 миллион доллар жоғалтады ма?
- _yEsrOJyRIE: Тоқаев дұрыс келе жатыр ма? Неге ҰҚСК шешімдерін мұқият қадағалап отыруымыз керек?
- 5r7-okM_s_Q: Неге Тасмағамбетов әлі де Қазақстанға керек?
- 7ckhv7M2XUY: Не үшін Тараздағы зорланған қызға қатысты оқиға Қазақстан үшін ұят?
- xil_pEBlToE: ТЖ тәртібі. Тоқаев үшін бақылауды өз қолына алып, жемқорлықтың көзін құрту мүмкіндігі.
- Uelis80hGyg: Жемқорлық. Тоқаевтікі дұрыс па?
- Awxm429AX98: Өмір әлде экономика? Коронавирус дағдарысында Қазақстанның таңдауы.

### Экспедиции (Nomad Explorer)
- gNlgfkeVPqc: «Ұлытау Мұрасы» этно-экспедициясы.
- JS3Dk2jASuo: Экспедиция «Үстірт Құпиясы».
- Nnjl2TdFf7A: Ұлы Балқаш шақырады!
- bZjE0h29AHQ: NOMAD EXPLORER. Көлсай және Қайыңды көлдері.

### Интервью на казахском
- CCYymgaxY2s: МАРҒҰЛАН СЕЙСЕМБАЕВПЕН АШЫҚ СҰХБАТ.
- 0ug3kJc12is: Марғұлан Сейсембай қандай адамдармен жұмыс жасамайды?
- NxToh3Ow0ik: Сұхбат: қала шетіндегі «гетто», мәңгүрттер және ауыл жастары.
- 0Mj2AU7TaO8: Дана Орманбаеваға берген сұхбатым (тизер).
- 9mNLz7OTLwE: Икигай сіздің өміріңізге мән мағына беретін, Дубайдағы майнинг.
- dQFVUkii4aM: Туризм дамыту мәселелері.
- Hv8bJv42350: 1 DAY 1 PROJECT: «Сады Amal Bio и Жетісу бақтары».
- wDZjKTg-9as: LifeHaқs #1: Managing objects that are not under your direct control.

## Full metadata
See `kk_videos_metadata.csv` (CSV with id, title, duration, upload date, view count) for programmatic processing.
## ⚠ Transcription quality status (May 2026)

We attempted to transcribe Kazakh videos using two paths:

1. **YouTube auto-captions for Kazakh (kk)**: NOT AVAILABLE for any of the 39 videos. YouTube auto-detects them as English source language and refuses to provide Kazakh subtitles.

2. **vidiq video-transcript MCP**: returns garbled English-sounding output (Kazakh phonemes mis-mapped to English by the underlying model).

3. **faster-whisper SMALL on CPU int8**: ran on 2 short videos (TBsCdH1k72s and tHr0ZPKJ_vw). Output is LOW QUALITY with substantial garbling. Saved as `kk_*_whisper.txt` with quality warning at the top.

**For production-quality Kazakh transcription**, the corpus needs either:
- `faster-whisper large-v3` model on GPU (~30 minutes per long video).
- OpenAI Whisper API with `language=kk` (paid, ~$0.006/minute audio).
- AssemblyAI or other commercial Kazakh ASR.

**Pull Requests welcome** with high-quality transcripts of any videos from the list above.

## Why include this folder anyway

The Kazakh memory files (`memory/*_kk.md`) and Kazakh agent (`agent/margulan_kk.md`) were authored based on:
1. Translation from Russian source files (which are based on dozens of Russian-language transcripts).
2. Knowledge of Margulan's authentic Kazakh productions (Кітапсыққыш episode titles, Марғұлан не дейді framing).
3. Standard Kazakh terminology for Japanese, Arabic, Russian-loaned business concepts.

The Kazakh agent voice is therefore a **bilingual reconstruction**, not a literal transcription. For native Kazakh validation and refinement, contributions from native speakers and from those who can run high-quality Kazakh ASR are highly welcomed.