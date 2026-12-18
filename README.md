<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Личный кабинет — PowerGym</title>
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>💪</text></svg>">
  <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
  <link rel="stylesheet" href="css/style.css">
</head>
<body class="min-h-screen flex flex-col" style="background: var(--color-bg);">

  <header class="header">
    <div class="container flex items-center justify-between h-16">
      <a href="index.html" class="flex items-center gap-2 text-xl font-bold" style="color: var(--color-primary);">
        <span class="text-2xl">💪</span> PowerGym
      </a>
      <nav class="flex items-center gap-4 text-sm">
        <span class="text-gray-600 hidden sm:inline">Привет, Атлет!</span>
        <a href="index.html" class="text-gray-600 hover:text-green-700">На главную</a>
        <a href="login.html" class="text-red-600 hover:underline">Выйти</a>
      </nav>
    </div>
  </header>

  <main class="flex-grow py-10">
    <div class="container">
      <h1 class="text-3xl font-bold mb-8" style="color: #14532d;">Личный кабинет</h1>

      <!-- Статистика -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 mb-10">
        <div class="stat-card">
          <p class="text-sm text-gray-500">Абонемент</p>
          <p class="text-2xl font-bold mt-1" style="color: var(--color-primary);">Силовой</p>
          <p class="text-xs text-gray-400 mt-1">до 15.03.2027</p>
        </div>
        <div class="stat-card">
          <p class="text-sm text-gray-500">Тренировок в этом месяце</p>
          <p class="text-2xl font-bold mt-1" style="color: var(--color-primary);">12</p>
        </div>
        <div class="stat-card">
          <p class="text-sm text-gray-500">Следующая тренировка</p>
          <p class="text-2xl font-bold mt-1" style="color: var(--color-primary);">Завтра</p>
          <p class="text-xs text-gray-400 mt-1">18:00 — Силовая</p>
        </div>
        <div class="stat-card">
          <p class="text-sm text-gray-500">Бонусные баллы</p>
          <p class="text-2xl font-bold mt-1" style="color: var(--color-primary);">340</p>
        </div>
      </div>

      <!-- Расписание -->
      <section class="bg-white rounded-2xl shadow-sm border border-green-100 p-6 mb-8">
        <h2 class="text-xl font-semibold mb-4">Расписание на неделю</h2>
        <div class="overflow-x-auto">
          <table class="w-full text-sm">
            <thead>
              <tr class="text-left text-gray-500 border-b">
                <th class="pb-3 font-medium">День</th>
                <th class="pb-3 font-medium">Время</th>
                <th class="pb-3 font-medium">Программа</th>
                <th class="pb-3 font-medium">Тренер</th>
              </tr>
            </thead>
            <tbody class="divide-y">
              <tr>
                <td class="py-3">Понедельник</td>
                <td>18:00</td>
                <td>Силовая</td>
                <td>Алексей К.</td>
              </tr>
              <tr>
                <td class="py-3">Среда</td>
                <td>19:30</td>
                <td>Функциональный тренинг</td>
                <td>Мария С.</td>
              </tr>
              <tr>
                <td class="py-3">Пятница</td>
                <td>17:00</td>
                <td>Кардио</td>
                <td>Игорь П.</td>
              </tr>
              <tr>
                <td class="py-3">Суббота</td>
                <td>11:00</td>
                <td>Йога</td>
                <td>Анна В.</td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>

      <div class="flex flex-wrap gap-3">
        <a href="#" class="btn btn-primary px-5 py-2.5 text-sm">Записаться на тренировку</a>
        <a href="#" class="btn btn-outline px-5 py-2.5 text-sm bg-white">Продлить абонемент</a>
        <a href="index.html" class="px-5 py-2.5 text-sm rounded-xl border border-gray-300 text-gray-700 hover:bg-gray-50">На главную</a>
      </div>
    </div>
  </main>

  <footer class="footer">
    <div class="container text-center text-sm">© 2026 PowerGym</div>
  </footer>

</body>
</html>
