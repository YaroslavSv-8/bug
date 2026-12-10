Баг 1a. Некорректный фильтр для активных задач
Файл: app.py, строка с if status == 'active':.
Шаги воспроизведения:
Запустить приложение.
Выполнить GET‑запрос: /api/tasks?status=active.
Убедиться, что возвращаются задачи со completed = 1 (завершённые), а не активные.
Первопричина: в условии указано completed = 1, что соответствует завершённым задачам, а не активным.
Исправление: заменить 
completed = 1 на completed = 0.
Критичность: High.

Баг 1b. Некорректный фильтр для завершённых задач
Файл: app.py, строка с elif status == 'completed':.
Шаги воспроизведения:
Запустить приложение.
Выполнить GET‑запрос: /api/tasks?status=completed.
Убедиться, что возвращаются задачи со completed = 0 (активные), а не завершённые.
Первопричина: в условии указано completed = 0, что соответствует активным задачам, а не завершённым.
Исправление: заменить 
completed = 0 на completed = 1.
Критичность: High.

Баг 2. Ошибка в пагинации (неверный лимит)
Файл: app.py, строка с query += f" ORDER BY created_at DESC LIMIT {per_page - 1} OFFSET {offset}".
Шаги воспроизведения:
Запустить приложение.
Выполнить GET‑запрос: /api/tasks?per_page=10.
Убедиться, что возвращается 9 записей вместо 10.
Первопричина: используется per_page - 1 вместо per_page.
Исправление: заменить 
{per_page - 1} на {per_page}.
Критичность: Medium.

Баг 3. Уязвимость к SQL‑инъекции в поиске
Файл: app.py, строка с query = f"SELECT * FROM tasks WHERE title LIKE '%{q}%'" .
Шаги воспроизведения:
Запустить приложение.
Выполнить GET‑запрос: /api/tasks/search?q=%' OR '1'='1.
Убедиться, что возвращаются все задачи без фильтрации.
Первопричина: прямое встраивание пользовательского ввода в SQL‑запрос.
Исправление: использовать параметризованный запрос:
query = "SELECT * FROM tasks WHERE title LIKE ?"
rows = c.execute(query, (f"%{q}%",)).fetchall()
Критичность: Critical.

Баг 4. Отсутствие валидации пустого заголовка задачи
Файл: app.py, строка с title = data.get('title', '').
Шаги воспроизведения:
Запустить приложение.
Выполнить POST‑запрос на /api/tasks с телом {"title": ""}.
Убедиться, что задача создаётся с пустым заголовком, несмотря на NOT NULL в схеме БД.
Первопричина: нет проверки на пустую строку перед вставкой в БД.
Исправление: добавить валидацию:
if not title:
    return jsonify({"error": "Title is required"}), 400
Критичность: High.

Баг 5. Неверный HTTP‑статус при создании задачи
Файл: app.py, строка с return jsonify({"id": task_id, "message": "created"}), 200.
Шаги воспроизведения:
Запустить приложение.
Создать новую задачу через POST‑запрос.
Убедиться, что ответ имеет статус 200, а не 201.
Первопричина: по стандарту REST для создания ресурса должен возвращаться статус 201 Created.
Исправление: заменить 200 на 201.
Критичность: Low.

Баг 6. Отсутствие условия WHERE при обновлении поля completed
Файл: app.py, строка с c.execute("UPDATE tasks SET completed = ?", (data['completed'],)).
Шаги воспроизведения:
Запустить приложение.
Выполнить PUT‑запрос на /api/tasks/1 с телом {"completed": 1}.
Убедиться, что обновляются все задачи, а не только с id = 1.
Первопричина: запрос UPDATE выполняется без условия WHERE, затрагивая всю таблицу.
Исправление: добавить WHERE id = ?:
c.execute("UPDATE tasks SET completed = ? WHERE id = ?", (data['completed'], task_id))
Критичность: Critical.

Баг 7. Soft‑delete вместо реального удаления
Файл: app.py, строка с c.execute("UPDATE tasks SET completed = 1 WHERE id = ?", (task_id,)).
Шаги воспроизведения:
Запустить приложение.
Удалить задачу через DELETE‑запрос на /api/tasks/1.
Убедиться, что задача остаётся в БД с completed = 1, а не удаляется.
Первопричина: вместо DELETE выполняется UPDATE, помечающий задачу как завершённую.
Исправление: заменить UPDATE на DELETE:
c.execute("DELETE FROM tasks WHERE id = ?", (task_id,))
Критичность: High.

Баг 8. Статистика возвращает долю вместо процентов
Файл: app.py, строка с rate = (completed / total) if total > 0 else 0.
Шаги воспроизведения:
Запустить приложение.
Выполнить GET‑запрос /api/stats.
Убедиться, что rate возвращается как 0.33, а не 33%.
Первопричина: расчёт даёт долю (0–1), а не проценты (0–100).
Исправление: умножить на 100:
rate = (completed / total * 100) if total > 0 else 0
Критичность: Medium.

Дефект 1. Уязвимость XSS (Cross‑Site Scripting)
Файл и строка: index.html, функция render() (в блоке создания HTML для элемента задачи).
Шаги воспроизведения:
В поле «Название» или «Описание» при добавлении задачи введите вредоносный скрипт, например: <script>alert('XSS')</script>.
Нажмите «Добавить».
Задача отобразится в списке, и скрипт выполнится в браузере.
Фактический результат: скрипт выполняется, появляется всплывающее окно alert.
Ожидаемый результат: пользовательский ввод должен отображаться как текст, без выполнения кода.
Root cause: использование innerHTML для вставки неэкранированных пользовательских данных (t.title, t.description).
Исправление (diff):
diff
- li.innerHTML = `
-     <div><strong>${t.title}</strong> — ${t.description}</div>
-     <div>
-         <button onclick="toggle(${t.id}, ${t.completed})">${t.completed ? 'Вернуть' : 'Готово'}</button>
-         <button onclick="del(${t.id})">Удалить</button>
-     </div>`;
+ const titleEl = document.createElement('strong');
+ titleEl.textContent = t.title;
+ const descEl = document.createElement('span');
+ descEl.textContent = t.description;
+
+ const div1 = document.createElement('div');
+ div1.appendChild(titleEl);
+ div1.appendChild(document.createTextNode(' — '));
+ div1.appendChild(descEl);
+
+ const div2 = document.createElement('div');
+ const toggleBtn = document.createElement('button');
+ toggleBtn.textContent = t.completed ? 'Вернуть' : 'Готово';
+ toggleBtn.onclick = () => toggle(t.id, t.completed);
+ const delBtn = document.createElement('button');
+ delBtn.textContent = 'Удалить';
+ delBtn.onclick = () => del(t.id);
+ div2.appendChild(toggleBtn);
+ div2.appendChild(delBtn);
+
+ li.appendChild(div1);
+ li.appendChild(div2);
Критичность: High — позволяет выполнить произвольный JavaScript в контексте страницы, что может привести к краже куки, перехвату сессии и т.д.
Дефект 2. Некорректное значение кодировки в мета‑теге
Файл и строка: index.html, строка с <meta charset="UTF-8">.
Шаги воспроизведения: открыть страницу в браузере. В инструментах разработчика (вкладка Network) проверить заголовок Content‑Type или мета‑тег.
Фактический результат: кодировка указана как UTF-8, что является некорректным синтаксисом.
Ожидаемый результат: корректная кодировка UTF-8 должна быть указана как UTF-8.
Root cause: опечатка в значении атрибута charset.
Исправление (diff):
diff
- <meta charset="UTF-8">
+ <meta charset="UTF-8">
Критичность: Low — может вызвать проблемы с отображением символов в некоторых браузерах или конфигурациях.
Дефект 3. Отсутствие обработки ошибок API
Файл и строка: index.html, функции loadTasks(), searchTasks(), addTask(), toggle(), del(), loadStats().
Шаги воспроизведения:
Отключить интернет или остановить бэкенд‑сервер.
Попытаться добавить задачу, обновить список или выполнить поиск.
Фактический результат: приложение «зависает» или выдаёт неинформативную ошибку в консоли. Интерфейс не обновляется, пользователь не получает обратной связи.
Ожидаемый результат: отображение сообщения об ошибке (например, «Не удалось загрузить задачи. Проверьте подключение и повторите попытку»).
Root cause: вызовы fetch() не содержат обработки исключений (try/catch). Ошибки сети или сервера не перехватываются и не отображаются пользователю.
Исправление (diff, пример для loadTasks()):
diff
async function loadTasks() {
    const status = document.getElementById('status').value;
    try {
        const res = await fetch(`/api/tasks?status=${status}&per_page=10`);
        if (!res.ok) throw new Error(`HTTP error! status: ${res.status}`);
        render(await res.json());
    } catch (error) {
        console.error('Error loading tasks:', error);
        document.getElementById('taskList').innerHTML = '<li>Ошибка загрузки задач. Проверьте подключение.</li>';
    }
}
Аналогичную обработку нужно добавить в searchTasks(), addTask(), toggle(), del() и loadStats().

Критичность: Medium — ухудшает пользовательский опыт и затрудняет диагностику проблем.
Дефект 4. Некорректная логика переключения статуса задачи
Файл и строка: index.html, функция toggle(id, completed).
Шаги воспроизведения:
Создать задачу.
Нажать «Готово» — задача помечается как завершённая.
Нажать «Вернуть» — ожидается, что задача станет активной.
Фактический результат: при нажатии «Вернуть» отправляется запрос с completed: 0, что логически неверно (если задача уже completed, то 0 означает «не завершена»).
Ожидаемый результат: функция должна отправлять противоположное текущему значение статуса.
Root cause: логика completed ? 0 : 1 инвертирует значение, но не учитывает, что completed из интерфейса — это текущее состояние, а не целевое.
Исправление (diff):
diff
- body: JSON.stringify({completed: completed ? 0 : 1})
+ body: JSON.stringify({completed: !completed})
Критичность: Medium — приводит к некорректному поведению интерфейса и данных на сервере.
