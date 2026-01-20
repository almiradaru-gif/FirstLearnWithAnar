# Исправление проблемы с регистрацией

## Проблема

При регистрации аккаунта возникала ошибка из-за отсутствия RLS policy для INSERT в таблицу `profiles`.

## Решение

### 1. Добавлена RLS Policy для INSERT

Создан файл миграции `supabase/migrations/002_add_profile_insert_policy.sql` с политикой:

```sql
CREATE POLICY "Users can insert own profile"
  ON profiles FOR INSERT
  TO authenticated
  WITH CHECK (auth.uid() = id);
```

### 2. Улучшена обработка ошибок

В `SignupForm.tsx` добавлена более детальная обработка ошибок при создании профиля.

## Инструкция по применению исправления

### Вариант 1: Если миграция 001 еще не применена

Просто примените обе миграции по порядку в Supabase SQL Editor:
1. `001_initial_schema.sql` (уже содержит исправление)
2. `002_add_profile_insert_policy.sql` (если миграция 001 уже была применена)

### Вариант 2: Если миграция 001 уже применена

Выполните в Supabase SQL Editor:

```sql
CREATE POLICY "Users can insert own profile"
  ON profiles FOR INSERT
  TO authenticated
  WITH CHECK (auth.uid() = id);
```

Или примените файл `002_add_profile_insert_policy.sql`.

## Проверка

После применения миграции:

1. Проверьте, что policy создана:
   - Supabase Dashboard → Database → Tables → profiles → Policies
   - Должна быть policy "Users can insert own profile"

2. Попробуйте зарегистрироваться:
   - Перейдите на `/auth/signup`
   - Заполните форму
   - Регистрация должна пройти успешно

## Дополнительные настройки Supabase (опционально)

Если регистрация все еще не работает, проверьте настройки Authentication в Supabase:

1. **Email confirmation**: 
   - Authentication → Settings → Email Auth
   - Для development можно отключить "Enable email confirmations"
   - Для production оставьте включенным

2. **Site URL**:
   - Authentication → URL Configuration
   - Убедитесь, что Site URL указан правильно (http://localhost:3000 для dev)

3. **Redirect URLs**:
   - Добавьте `http://localhost:3000/**` в список разрешенных redirect URLs

## Если проблема сохраняется

1. Проверьте консоль браузера на наличие ошибок
2. Проверьте Network tab в DevTools - какой запрос падает
3. Проверьте логи Supabase Dashboard → Logs
4. Убедитесь, что переменные окружения `.env.local` заполнены правильно

