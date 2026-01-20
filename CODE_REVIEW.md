# Code Review - Система бронирования записей

## 📋 Общая оценка

**Оценка: 7.5/10**

Проект хорошо структурирован, следует best practices Next.js 14, но есть несколько критических и важных улучшений.

---

## ✅ Сильные стороны

1. **Хорошая структура проекта** - четкое разделение на admin/client компоненты
2. **TypeScript типизация** - большинство кода типизировано
3. **RLS policies** - правильная настройка безопасности на уровне БД
4. **Database constraints** - предотвращение дубликатов на уровне БД
5. **Server Components** - правильное использование Next.js 14 App Router
6. **Обработка ошибок** - базовая обработка присутствует

---

## 🔴 Критические проблемы

### 1. Отсутствие валидации входных данных в API routes

**Файлы:** `app/api/admin/slots/route.ts`, `app/api/client/bookings/route.ts`

**Проблема:** Нет проверки типов и формата данных перед записью в БД.

**Риск:** SQL injection (хотя Supabase защищает), некорректные данные в БД.

**Решение:**
```typescript
// Добавить валидацию с помощью zod или вручную
const body = await request.json()
const { date, start_time, end_time, duration_minutes } = body

// Валидация
if (!date || !start_time || !end_time || !duration_minutes) {
  return NextResponse.json({ error: 'Все поля обязательны' }, { status: 400 })
}

if (!/^\d{4}-\d{2}-\d{2}$/.test(date)) {
  return NextResponse.json({ error: 'Неверный формат даты' }, { status: 400 })
}

if (!/^\d{2}:\d{2}$/.test(start_time) || !/^\d{2}:\d{2}$/.test(end_time)) {
  return NextResponse.json({ error: 'Неверный формат времени' }, { status: 400 })
}

if (duration_minutes < 15 || duration_minutes > 480) {
  return NextResponse.json({ error: 'Продолжительность должна быть от 15 до 480 минут' }, { status: 400 })
}
```

### 2. Отсутствие обработки ошибок в getUserProfile

**Файл:** `lib/utils/auth.ts`

**Проблема:** Если профиль не найден или произошла ошибка БД, функция вернет `null` без логирования.

**Решение:**
```typescript
export const getUserProfile = async () => {
  const supabase = await createClient()
  const user = await getCurrentUser()
  
  if (!user) return null

  const { data: profile, error } = await supabase
    .from('profiles')
    .select('*')
    .eq('id', user.id)
    .single()

  if (error) {
    console.error('Error fetching user profile:', error)
    return null
  }

  return profile
}
```

### 3. Race condition при бронировании

**Файл:** `app/api/client/bookings/route.ts`

**Проблема:** Между проверкой доступности слота и созданием бронирования может произойти другое бронирование.

**Решение:** Использовать транзакцию или optimistic locking. Supabase RLS + UNIQUE constraint частично решает, но лучше добавить:

```typescript
// Использовать SELECT FOR UPDATE в транзакции
const { data: slot, error: slotError } = await supabase
  .rpc('check_and_reserve_slot', { slot_id: time_slot_id, user_id: user.id })
```

### 4. Проблема с переходом через полночь в calculateEndTime

**Файл:** `app/components/admin/SlotForm.tsx`

**Проблема:** Если время окончания переходит через полночь, расчет некорректен.

**Решение:**
```typescript
const calculateEndTime = (start: string, duration: number) => {
  const [hours, minutes] = start.split(':').map(Number)
  const totalMinutes = hours * 60 + minutes + duration
  const endHours = Math.floor(totalMinutes / 60) % 24
  const endMinutes = totalMinutes % 60
  return `${String(endHours).padStart(2, '0')}:${String(endMinutes).padStart(2, '0')}`
}
```

---

## ⚠️ Важные улучшения

### 5. Дублирование кода проверки роли

**Проблема:** В каждом API route повторяется проверка роли пользователя.

**Решение:** Создать middleware или helper функцию:

```typescript
// lib/utils/auth.ts
export const requireRole = async (requiredRole: 'admin' | 'client') => {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  
  if (!user) {
    throw new Error('Unauthorized')
  }

  const { data: profile } = await supabase
    .from('profiles')
    .select('role')
    .eq('id', user.id)
    .single()

  if (profile?.role !== requiredRole) {
    throw new Error('Forbidden')
  }

  return { user, profile }
}
```

### 6. Отсутствие валидации email на клиенте

**Файлы:** `app/components/auth/LoginForm.tsx`, `app/components/auth/SignupForm.tsx`

**Решение:** Добавить валидацию:

```typescript
const validateEmail = (email: string) => {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
}

// В handleSubmit перед отправкой
if (!validateEmail(email)) {
  setError('Неверный формат email')
  return
}
```

### 7. Отсутствие санитизации входных данных

**Проблема:** Пользовательский ввод не очищается от потенциально опасных символов.

**Решение:** Использовать библиотеку `DOMPurify` или встроенные функции:

```typescript
const sanitizeInput = (input: string) => {
  return input.trim().replace(/[<>]/g, '')
}
```

### 8. Нет логирования ошибок

**Проблема:** Ошибки не логируются для отладки в production.

**Решение:** Добавить логирование:

```typescript
import { logger } from '@/lib/logger' // или использовать console.error в dev

catch (error) {
  logger.error('Error in POST /api/admin/slots', {
    error: error instanceof Error ? error.message : 'Unknown error',
    userId: user?.id,
  })
  return NextResponse.json(
    { error: 'Внутренняя ошибка сервера' },
    { status: 500 }
  )
}
```

### 9. Отсутствие rate limiting

**Проблема:** API endpoints не защищены от злоупотреблений.

**Решение:** Использовать `@upstash/ratelimit` или middleware:

```typescript
import { Ratelimit } from '@upstash/ratelimit'
import { Redis } from '@upstash/redis'

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, '10 s'),
})

export async function POST(request: Request) {
  const ip = request.headers.get('x-forwarded-for') ?? 'unknown'
  const { success } = await ratelimit.limit(ip)
  
  if (!success) {
    return NextResponse.json({ error: 'Too many requests' }, { status: 429 })
  }
  // ... остальной код
}
```

### 10. Нет проверки даты в прошлом при создании слота

**Файл:** `app/components/admin/SlotForm.tsx`

**Проблема:** Можно создать слот на дату в прошлом.

**Решение:**
```typescript
const handleSubmit = async (e: React.FormEvent) => {
  e.preventDefault()
  
  // Проверка даты
  const selectedDate = new Date(date)
  const today = new Date()
  today.setHours(0, 0, 0, 0)
  
  if (selectedDate < today) {
    setError('Нельзя создать слот на дату в прошлом')
    return
  }
  
  // ... остальной код
}
```

### 11. Отсутствие обработки ошибок сети в клиентских компонентах

**Файлы:** Все клиентские компоненты с fetch

**Проблема:** Если сеть недоступна, пользователь не получит понятное сообщение.

**Решение:**
```typescript
try {
  const response = await fetch(...)
  // ...
} catch (err) {
  if (err instanceof TypeError && err.message === 'Failed to fetch') {
    setError('Проблема с подключением к серверу. Проверьте интернет.')
  } else {
    setError('Произошла ошибка')
  }
}
```

---

## 💡 Рекомендации по улучшению

### 12. Добавить loading states для лучшего UX

**Файлы:** Все страницы со списками

**Рекомендация:** Использовать Suspense boundaries:

```typescript
import { Suspense } from 'react'

export default function Page() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <SlotList />
    </Suspense>
  )
}
```

### 13. Добавить error boundaries

**Рекомендация:** Создать `app/error.tsx` и `app/global-error.tsx`:

```typescript
'use client'

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string }
  reset: () => void
}) {
  return (
    <div>
      <h2>Что-то пошло не так!</h2>
      <button onClick={() => reset()}>Попробовать снова</button>
    </div>
  )
}
```

### 14. Оптимизировать запросы к БД

**Проблема:** В некоторых местах делаются лишние запросы.

**Пример:** В `app/admin/dashboard/page.tsx` можно объединить запросы.

### 15. Добавить индексы в БД для производительности

**Рекомендация:** Убедиться, что все часто используемые поля проиндексированы:

```sql
CREATE INDEX idx_time_slots_date_available ON time_slots(date, is_available);
CREATE INDEX idx_appointments_client_status ON appointments(client_id, status);
```

### 16. Добавить тесты

**Рекомендация:** Написать unit и integration тесты для критических функций.

### 17. Улучшить типизацию

**Проблема:** Использование `as any` в некоторых местах.

**Файлы:** `app/admin/dashboard/page.tsx`, `app/client/dashboard/page.tsx`

**Решение:** Создать правильные типы для joined queries.

---

## 📝 Мелкие замечания

1. **Консистентность сообщений об ошибках** - использовать единый формат
2. **Добавить aria-labels** для accessibility
3. **Добавить мета-теги** для SEO
4. **Использовать константы** вместо magic numbers (например, минимальная продолжительность)
5. **Добавить комментарии** к сложной бизнес-логике

---

## 🎯 Приоритет исправлений

### Высокий приоритет (критично):
1. ✅ **ИСПРАВЛЕНО** - Валидация входных данных в API routes
2. ✅ **ИСПРАВЛЕНО** - Обработка ошибок в getUserProfile
3. ✅ **ИСПРАВЛЕНО** - Исправление calculateEndTime для полночи
4. ✅ **ИСПРАВЛЕНО** - Проверка даты в прошлом
5. ✅ **ИСПРАВЛЕНО** - Валидация email на клиенте
6. ✅ **ИСПРАВЛЕНО** - Санитизация входных данных
7. ✅ **ИСПРАВЛЕНО** - Логирование ошибок
8. ✅ **ИСПРАВЛЕНО** - Обработка сетевых ошибок
9. ✅ **ДОБАВЛЕНО** - Helper функция requireRole для устранения дублирования

### Средний приоритет (важно):
5. ✅ Рефакторинг дублирования кода проверки роли
6. ✅ Валидация email на клиенте
7. ✅ Логирование ошибок
8. ✅ Rate limiting

### Низкий приоритет (желательно):
9. ✅ Error boundaries
10. ✅ Улучшение типизации
11. ✅ Оптимизация запросов
12. ✅ Тесты

---

## ✅ Итоговая оценка

**Код готов к использованию после исправления критических проблем.**

Основные проблемы связаны с валидацией и обработкой ошибок, что типично для MVP. После исправления критических моментов проект будет готов к production.

