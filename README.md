# ToteType Android

Бұл жоба ToteType веб-нұсқасын Android WebView ішіне орап, APK құрастырады.

## GitHub-қа жүктеу
ZIP архивін телефонда ашып, ішіндегі файлдар мен `.github` жасырын бумасын
репозиторийдің түбіріне жүктеңіз. ZIP-тің өзін ғана жүктеу жеткіліксіз.

## APK құрастыру
GitHub-та Actions қойындысынан `Build ToteType APK` workflow-ын таңдаңыз,
`Run workflow` басыңыз. Аяқталған соң `ToteType-debug-apk` артефактісін
жүктеп, ішіндегі `app-debug.apk` файлын Android құрылғысына орнатыңыз.

Ескерту: бұл debug APK. Play Store-ға жариялау үшін бөлек қолтаңбамен
release нұсқасын құрастыру қажет.
