# Настройка Email в Supabase

## Проблема

При регистрации появляется ошибка **"Error sending confirmation email"** или не приходят письма на почту для подтверждения email.

**Причина:** В Supabase включено подтверждение email, но SMTP не настроен.

📖 **Быстрое решение:** См. файл `QUICK_FIX_EMAIL.md`

## Решения

### Вариант 1: Отключить подтверждение email (для Development)

**Рекомендуется для локальной разработки:**

1. Зайдите в Supabase Dashboard
2. Перейдите в **Authentication** → **Settings**
3. Найдите раздел **Email Auth**
4. **Отключите** опцию **"Enable email confirmations"**
5. Сохраните изменения

После этого пользователи смогут регистрироваться и сразу входить в систему без подтверждения email.

⚠️ **Важно:** Не используйте это в production! Всегда требуйте подтверждение email для безопасности.

---

### Вариант 2: Настроить отправку email (для Production)

#### Шаг 1: Настройка SMTP в Supabase

1. Зайдите в Supabase Dashboard
2. Перейдите в **Settings** → **Auth** → **SMTP Settings**
3. Настройте SMTP провайдера:

**Для Gmail:**
- SMTP Host: `smtp.gmail.com`
- SMTP Port: `465` (SSL) или `587` (TLS)
- SMTP User: ваш email
- SMTP Password: пароль приложения (не обычный пароль!)
- Sender email: ваш email
- Sender name: название вашего приложения

**Для других провайдеров:**
- Используйте настройки вашего email провайдера
- Или используйте сервисы типа SendGrid, Mailgun, AWS SES

#### Шаг 2: Настройка Email Templates

1. Перейдите в **Authentication** → **Email Templates**
2. Настройте шаблоны:
   - **Confirm signup** - письмо для подтверждения регистрации
   - **Magic Link** - для входа по ссылке
   - **Change Email Address** - для смены email

#### Шаг 3: Настройка URL для редиректа

1. Перейдите в **Authentication** → **URL Configuration**
2. Установите **Site URL**: `http://localhost:3000` (для dev) или ваш production URL
3. Добавьте в **Redirect URLs**:
   - `http://localhost:3000/auth/callback`
   - `http://localhost:3000/**`
   - Ваш production URL с `/auth/callback`

---

### Вариант 3: Использовать тестовый email (для Development)

Supabase предоставляет возможность использовать тестовые email адреса:

1. В Supabase Dashboard перейдите в **Authentication** → **Users**
2. Создайте тестового пользователя вручную
3. Или используйте email вида `test@example.com` - Supabase может пропускать такие адреса

---

## Проверка работы email

### Проверка в логах Supabase

1. Зайдите в **Logs** → **Auth Logs**
2. Попробуйте зарегистрироваться
3. Проверьте, отправляется ли email
4. Если есть ошибки, они будут видны в логах

### Проверка в коде

После регистрации проверьте:
- В консоли браузера должно быть сообщение о необходимости подтверждения email
- Пользователь должен увидеть сообщение с инструкцией проверить почту

---

## Настройка для Production

### Обязательные настройки:

1. ✅ **Включить подтверждение email** (Authentication → Settings → Email Auth)
2. ✅ **Настроить SMTP** (Settings → Auth → SMTP Settings)
3. ✅ **Установить правильный Site URL** (Authentication → URL Configuration)
4. ✅ **Добавить redirect URLs** (Authentication → URL Configuration)
5. ✅ **Настроить email templates** (Authentication → Email Templates)

### Рекомендации:

- Используйте надежный SMTP провайдер (SendGrid, Mailgun, AWS SES)
- Настройте SPF и DKIM записи для вашего домена
- Добавьте кастомный домен для отправки email
- Настройте мониторинг доставки email

---

## Troubleshooting

### Email не приходит

1. **Проверьте папку "Спам"** - письма могут попадать туда
2. **Проверьте логи Supabase** - там будут ошибки отправки
3. **Проверьте настройки SMTP** - правильные ли данные
4. **Проверьте Site URL** - должен совпадать с вашим доменом
5. **Проверьте email адрес** - правильный ли формат

### Ошибка "Invalid redirect URL"

1. Добавьте ваш URL в **Redirect URLs** в настройках Supabase
2. Убедитесь, что Site URL правильный
3. Проверьте, что используете правильный домен (localhost для dev, ваш домен для production)

### Пользователь не может войти после подтверждения

1. Проверьте, что callback URL правильный (`/auth/callback`)
2. Убедитесь, что профиль создан (проверьте таблицу `profiles`)
3. Проверьте RLS policies - они должны разрешать доступ

---

## Дополнительная информация

- [Документация Supabase Auth](https://supabase.com/docs/guides/auth)
- [Настройка SMTP](https://supabase.com/docs/guides/auth/auth-smtp)
- [Email Templates](https://supabase.com/docs/guides/auth/auth-email-templates)

