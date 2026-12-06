# Группа компаний «Легион»

Сайт: https://artembelyaev1212-ops.github.io/Legion/

Страницы генерируются скриптом: `python3 tools/build.py` (тексты, направления, проекты — внутри скрипта).
Калькулятор и список компаний: `assets/site-data.js`.

## Видео первого экрана

Ролик кладётся в `video/hero-office.webm` (приоритет) и `video/hero-office.mp4`. Скрипт `assets/g.js` подключает его сам, если файл есть; иначе показывается постер `img/hero-group.jpg`. Рекомендации: 1280×720, 12–18 с, без звука, до 2–3 МБ; `ffmpeg -i in.mp4 -an -vf scale=1280:-2 -c:v libx264 -crf 28 -preset veryfast -movflags +faststart hero-office.mp4` и `-c:v libvpx-vp9 -crf 36 -b:v 0` для webm.
