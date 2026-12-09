<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Календарь</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: #0f172a;
            padding: 20px;
        }

        /* Фиксированный размер календаря */
        .calendar {
            width: 380px;
            height: 480px;
            background: #1e293b;
            border-radius: 16px;
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.5),
                        inset 0 1px 0 rgba(255, 255, 255, 0.05);
            overflow: hidden;
            display: flex;
            flex-direction: column;
            border: 1px solid #334155;
        }

        .calendar-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 18px 20px;
            background: linear-gradient(135deg, #6366f1, #8b5cf6);
            color: #fff;
            flex-shrink: 0;
        }

        .calendar-header h2 {
            font-size: 1.05rem;
            font-weight: 600;
            text-transform: capitalize;
            letter-spacing: 0.5px;
        }

        .calendar-header button {
            background: rgba(255, 255, 255, 0.15);
            border: 1px solid rgba(255, 255, 255, 0.2);
            color: #fff;
            width: 34px;
            height: 34px;
            border-radius: 10px;
            cursor: pointer;
            font-size: 1rem;
            transition: background 0.2s, transform 0.1s;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .calendar-header button:hover {
            background: rgba(255, 255, 255, 0.3);
        }

        .calendar-header button:active {
            transform: scale(0.92);
        }

        .calendar-weekdays {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            padding: 12px 16px 8px;
            flex-shrink: 0;
        }

        .calendar-weekdays div {
            text-align: center;
            font-size: 0.72rem;
            font-weight: 700;
            color: #94a3b8;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .calendar-days {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            grid-auto-rows: 1fr;
            padding: 8px 16px 16px;
            gap: 6px;
            flex: 1;
        }

        .calendar-days div {
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.9rem;
            border-radius: 10px;
            cursor: pointer;
            transition: background 0.15s, color 0.15s;
            color: #e2e8f0;
            user-select: none;
        }

        .calendar-days div:hover:not(.empty) {
            background: #334155;
        }

        .calendar-days .other-month {
            color: #475569;
        }

        .calendar-days .other-month:hover {
            background: transparent;
            cursor: default;
        }

        .calendar-days .today {
            background: linear-gradient(135deg, #6366f1, #8b5cf6);
            color: #fff;
            font-weight: 700;
            box-shadow: 0 4px 12px rgba(99, 102, 241, 0.4);
        }

        .calendar-days .today:hover {
            background: linear-gradient(135deg, #7c7ff5, #9d6df7);
        }
    </style>
</head>
<body>

<div class="calendar">
    <div class="calendar-header">
        <button id="prevBtn" aria-label="Предыдущий месяц">&#10094;</button>
        <h2 id="monthYear"></h2>
        <button id="nextBtn" aria-label="Следующий месяц">&#10095;</button>
    </div>
    <div class="calendar-weekdays">
        <div>Пн</div>
        <div>Вт</div>
        <div>Ср</div>
        <div>Чт</div>
        <div>Пт</div>
        <div>Сб</div>
        <div>Вс</div>
    </div>
    <div class="calendar-days" id="days"></div>
</div>

<script>
    const monthYear = document.getElementById('monthYear');
    const daysContainer = document.getElementById('days');
    const prevBtn = document.getElementById('prevBtn');
    const nextBtn = document.getElementById('nextBtn');

    const months = [
        'Январь', 'Февраль', 'Март', 'Апрель', 'Май', 'Июнь',
        'Июль', 'Август', 'Сентябрь', 'Октябрь', 'Ноябрь', 'Декабрь'
    ];

    let currentDate = new Date();

    function renderCalendar() {
        const year = currentDate.getFullYear();
        const month = currentDate.getMonth();

        monthYear.textContent = `${months[month]} ${year}`;

        const firstDay = new Date(year, month, 1).getDay();
        const startOffset = (firstDay === 0 ? 6 : firstDay - 1);
        const daysInMonth = new Date(year, month + 1, 0).getDate();
        const daysInPrevMonth = new Date(year, month, 0).getDate();

        daysContainer.innerHTML = '';

        // Дни предыдущего месяца
        for (let i = startOffset - 1; i >= 0; i--) {
            const day = document.createElement('div');
            day.classList.add('other-month');
            day.textContent = daysInPrevMonth - i;
            daysContainer.appendChild(day);
        }

        // Дни текущего месяца
        const today = new Date();
        const isCurrentMonth =
            today.getFullYear() === year && today.getMonth() === month;

        for (let d = 1; d <= daysInMonth; d++) {
            const day = document.createElement('div');
            day.textContent = d;
            if (isCurrentMonth && d === today.getDate()) {
                day.classList.add('today');
            }
            daysContainer.appendChild(day);
        }

        // Дни следующего месяца (добиваем до 6 недель = 42 ячейки)
        const totalCells = startOffset + daysInMonth;
        const remaining = (7 - (totalCells % 7)) % 7;
        for (let i = 1; i <= remaining; i++) {
            const day = document.createElement('div');
            day.classList.add('other-month');
            day.textContent = i;
            daysContainer.appendChild(day);
        }
    }

    prevBtn.addEventListener('click', () => {
        currentDate.setMonth(currentDate.getMonth() - 1);
        renderCalendar();
    });

    nextBtn.addEventListener('click', () => {
        currentDate.setMonth(currentDate.getMonth() + 1);
        renderCalendar();
    });

    renderCalendar();
</script>

</body>
</html>
