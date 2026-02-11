# SEO-оптимизация сайта Platinovskaya

## 📦 Содержимое пакета

Этот пакет содержит **полностью исправленные** файлы сайта с настройкой SEO-индексации согласно всем требованиям.

### Что внутри:

```
fixed-site/
├── 📄 IMPLEMENTATION_GUIDE.md    ← НАЧНИТЕ ОТСЮДА! Пошаговая инструкция
├── 📄 CHANGES_SUMMARY.md         ← Что изменено в каждом файле
├── 📄 README.md                   ← Этот файл
│
├── 🌐 HTML-файлы (20 шт):
│   ├── index.html                 ← Главная
│   ├── about.html                 ← О тренере
│   ├── contacts.html              ← Контакты
│   ├── cases.html                 ← Кейсы
│   ├── blog.html                  ← Блог
│   │
│   ├── 📚 Курсы (10 файлов):
│   ├── light-start.html
│   ├── online-consultation.html
│   ├── personal-trainings.html
│   ├── yagoditsy-press.html
│   ├── smoothie-detox.html
│   ├── check-up.html
│   ├── ideal-body.html
│   ├── antioffice.html
│   ├── nutrition-accompaniment.html
│   └── webinars.html
│   │
│   └── ⚖️ Юридические страницы (4 файла):
│       ├── privacy-policy.html
│       ├── personal-data-policy.html
│       ├── terms-of-service.html
│       └── consent-personal-data.html
│
└── 🔧 Служебные файлы:
    ├── robots.txt                 ← Правила для роботов
    ├── sitemap.xml                ← Карта сайта
    └── .htaccess                  ← Редиректы и настройки (Apache)
```

---

## ✅ Что исправлено

### 1. **Индексация** 
- ✅ Все страницы: `<meta name="robots" content="index, follow">`
- ✅ Canonical URL на каждой странице
- ✅ Правильные title для каждой страницы

### 2. **Курсы**
- ✅ Каждый курс = отдельная индексируемая страница
- ✅ НЕТ якорей (#) - только полноценные URL
- ✅ Правильные URL вида `/courses/{slug}/`

### 3. **Юридические документы**
- ✅ Все 4 страницы созданы
- ✅ Ссылки в футере на каждой странице
- ✅ Ссылки в формах (чекбокс согласия)
- ✅ НЕ закрыты от индексации (index, follow)

### 4. **Формы**
- ✅ Чекбокс с согласием на обработку данных
- ✅ Ссылки на политику конфиденциальности
- ✅ Ссылки на согласие на обработку ПД

### 5. **Служебные файлы**
- ✅ robots.txt с правильными директивами
- ✅ sitemap.xml со всеми страницами
- ✅ .htaccess с редиректами и оптимизацией

---

## 🚀 Быстрый старт

### 1. Прочитайте инструкцию
```bash
IMPLEMENTATION_GUIDE.md
```

### 2. Сделайте бэкап текущего сайта
```bash
cp -r /var/www/html /var/www/backup-$(date +%Y%m%d)
```

### 3. Загрузите файлы на сервер
- Замените все .html файлы
- Загрузите robots.txt в корень
- Загрузите sitemap.xml в корень
- Загрузите .htaccess в корень (для Apache)

### 4. Отправьте sitemap в поисковые системы
- Google Search Console
- Яндекс.Вебмастер

---

## 📊 Структура URL

### Главная и разделы:
```
/                           → index.html
/about/                     → about.html
/contacts/                  → contacts.html
/cases/                     → cases.html
/blog/                      → blog.html
```

### Курсы (каждый = отдельная страница):
```
/courses/legkiy-start-dlya-nachinayushchikh/    → light-start.html
/courses/onlayn-konsultatsiya-fitnes/           → online-consultation.html
/courses/personalnye-trenirovki/                → personal-trainings.html
/courses/yagoditsу-i-press/                     → yagoditsy-press.html
/courses/smuzi-detoks/                          → smoothie-detox.html
/courses/check-up-organizma/                    → check-up.html
/courses/idealnoye-telo/                        → ideal-body.html
/courses/anti-ofis/                             → antioffice.html
/courses/soprovozhdenie-po-pitaniyu/            → nutrition-accompaniment.html
/courses/vebinary/                              → webinars.html
```

### Юридические страницы:
```
/privacy-policy/            → privacy-policy.html
/personal-data-policy/      → personal-data-policy.html
/terms-of-service/          → terms-of-service.html
/consent-personal-data/     → consent-personal-data.html
```

---

## ⚠️ Важно!

### НЕ использовать якоря
❌ **НЕПРАВИЛЬНО:**
```html
<a href="index.html#course1">Курс 1</a>
<a href="cases.html#case-anna">Кейс Анны</a>
```

✅ **ПРАВИЛЬНО:**
```html
<a href="courses/legkiy-start-dlya-nachinayushchikh/">Лёгкий старт</a>
<a href="cases/transformatsiya-anny/">Кейс Анны</a>
```

### Все страницы индексируются
На ВСЕХ страницах должно быть:
```html
<meta name="robots" content="index, follow">
```

Не закрывайте юридические страницы от индексации!

---

## 🔍 Проверка после установки

### 1. Проверьте meta-теги
Откройте любую страницу → Ctrl+U (исходный код) → проверьте:
```html
<meta name="robots" content="index, follow">
<link rel="canonical" href="...">
```

### 2. Проверьте футер
На каждой странице внизу должны быть ссылки на юридические документы.

### 3. Проверьте формы
Формы должны содержать чекбокс с согласием и ссылками.

### 4. Проверьте файлы
```bash
curl https://platinovskaya.ru/robots.txt
curl https://platinovskaya.ru/sitemap.xml
```

### 5. Проверьте индексацию (через 2-3 дня)
```
Google: site:platinovskaya.ru
Яндекс: site:platinovskaya.ru
```

---

## 📞 Техническая поддержка

### Проблемы с Apache:
```bash
# Включить mod_rewrite
sudo a2enmod rewrite
sudo systemctl restart apache2

# Проверить логи
tail -f /var/log/apache2/error.log
```

### Проблемы с Nginx:
Используйте конфиг из IMPLEMENTATION_GUIDE.md

### Проверка прав доступа:
```bash
chmod 644 *.html
chmod 644 robots.txt sitemap.xml .htaccess
```

---

## 📈 Результат

После внедрения:

✅ Правильная индексация всех страниц
✅ Соответствие SEO-требованиям
✅ Юридическая корректность (152-ФЗ)
✅ Каждый курс индексируется отдельно
✅ Красивые URL без .html
✅ Быстрая индексация в Google и Яндекс

---

## 📚 Документация

1. **IMPLEMENTATION_GUIDE.md** - Полная инструкция по внедрению
2. **CHANGES_SUMMARY.md** - Подробная сводка изменений
3. **README.md** - Этот файл (обзор)

---

## 🎯 Чек-лист

- [ ] Прочитан IMPLEMENTATION_GUIDE.md
- [ ] Сделан бэкап текущего сайта
- [ ] Загружены все HTML-файлы
- [ ] Загружен robots.txt
- [ ] Загружен sitemap.xml
- [ ] Загружен .htaccess (Apache) или настроен Nginx
- [ ] Sitemap отправлен в Google Search Console
- [ ] Sitemap отправлен в Яндекс.Вебмастер
- [ ] Проверены meta-теги
- [ ] Проверен футер
- [ ] Проверены формы
- [ ] Проверены редиректы
- [ ] Проверена индексация

---

**Версия:** 1.0  
**Дата:** 08.02.2026  
**Файлов:** 23 (20 HTML + 3 служебных)

---

## 🎉 Готово к установке!

Следуйте инструкции в **IMPLEMENTATION_GUIDE.md** для пошагового внедрения.
