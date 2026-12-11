# Настройка проекта, досок и рабочих процессов (Workflows) в Jira Cloud

## 1. Настройка проекта и досок

* **Тип проекта:** Проект разработки ПО, управляемый компанией (`Company-managed`), ключ проекта — `DEV` (**NetoLearning**).
* **Созданные доски:**
  * **Kanban-доска** (`DEV-Kanban`) — для непрерывного потока работы и отслеживания задач.
  * **Scrum-доска** (`DEV-SCRUM`) — для разработки спринтами.

---

## 2. Настроенные рабочие процессы (Workflows)

В проекте настроены два независимых бизнес-процесса, разделённых по типам задач через схему рабочих процессов (`Workflow Scheme`):

### 2.1. Жизненный цикл для типа задачи `Bug` (`Bug Workflow`)

Применяется исключительно к задачам типа **Баг (Bug)**:

```text
Open -> On reproduce
On reproduce -> Open, Done reproduce
Done reproduce -> On fix
On fix -> On reproduce, Done fix
Done fix -> On test
On test -> On fix, Done
Done -> Closed, Open
```

* **Файл схемы для импорта:** [`Bug_Workflow.xml`](./Bug_Workflow.xml)
* **Скриншот диаграммы:** ![Схема Bug Workflow](./screenshots/bug_workflow.png)

---

### 2.2. Жизненный цикл для остальных типов задач (`Standard Task Workflow`)

Применяется ко всем остальным типам задач проекта (**Epic**, **Story**, **Task**, **Sub-task**):

```text
Open -> On develop
On develop -> Open, Done develop
Done develop -> On test
On test -> On develop, Done
Done -> Closed, Open
```

* **Файл схемы для импорта:** [`Standard_Task_Workflow.xml`](./Standard_Task_Workflow.xml)
* **Скриншот диаграммы:** ![Схема Standard Task Workflow](./screenshots/standard_task_workflow.png)

---

## 3. Проверка работы и тестирование процессов

1. **Тестирование `Bug Workflow`:** создана задача типа `Bug`, успешно проведена по всем этапам воспроизведения, исправления и тестирования до финальных статусов `Done` и `Closed`.
2. **Работа на Kanban-доске:** создан `Epic` и привязанные к нему дочерние задачи типа `Task`. Столбцы доски сопоставлены со статусами workflow, задачи успешно проведены по доске до состояния `Done`.
3. **Работа в Scrum (цикл спринта):**
   * В разделе **Бэклог** спланирован и запущен новый спринт, включающий задачи из созданного Эпика и один `Bug`.
   
---

## 4. Структура файлов в репозитории

```text
.
├── README.md                      
├── Bug_Workflow.xml               # Экспортированная схема workflow для задач типа Bug
├── Standard_Task_Workflow.xml     # Экспортированная схема workflow для остальных типов задач
└── screenshots/                   
    ├── bug_workflow.png
    └── standard_task_workflow.png
```
