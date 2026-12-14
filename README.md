# Прокси для C++ Solver (Vercel)

Ключ хранится только в переменных окружения Vercel. Сайт ходит на `https://<проект>.vercel.app/api/...`.

## Деплой
1. Создайте новый проект Vercel из этой папки (`vercel` в консоли или импорт репозитория).
2. Project → Settings → Environment Variables (вводите ключ только здесь):
   - `UPSTREAM_KEY` — ваш новый ключ ru-openrouter (старые отзовите)
   - `ALLOWED_ORIGINS` — адрес вашего сайта, например `https://mysite.com` (несколько через запятую)
   - `ALLOWED_MODELS` — например `openai/gpt-4o-mini` (необязательно, но защищает от траты баланса на дорогие модели)
   - `UPSTREAM_BASE` — по умолчанию `https://api.ru-openrouter.ru/v1`
   - `MAX_TOKENS_CAP` (6000) и `RATE_PER_MIN` (20) — необязательно
3. Redeploy.
4. В `index.html` впишите `const PROXY_URL = "https://<проект>.vercel.app/api";` — режим «Прокси» появится и станет режимом по умолчанию.

Проверка: `curl https://<проект>.vercel.app/api/models` (с разрешённого Origin).

Лимит по IP работает на один экземпляр функции и защищает лишь частично. Для жёсткой защиты поставьте лимит расходов на ключе у провайдера.
