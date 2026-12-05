# Echopecker

Echopecker («Эхо-дятел») — патч для OpenCode v2.4.5. После HTTP 429 или повторяемой ошибки 5xx клиент ждёт секунду и повторяет запрос. Окно повторов длится до 72 часов, а более длинная пауза из Retry-After имеет приоритет.

В чистой рабочей копии OpenCode на теге v2.4.5 выполните команды, подставив путь к Echopecker.

```sh
git apply --check /path/to/echopecker/patches/model-retries.patch
git apply /path/to/echopecker/patches/model-retries.patch
```

Патч включает политику повторов и тесты. Лицензия исходного кода OpenCode приведена в LICENSE-OpenCode.
