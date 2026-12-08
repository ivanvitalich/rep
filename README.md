//<!DOCTYPE html>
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
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 20px;
        }

        .calendar {
            width: 100%;
            max-width: 400px;
            background: #fff;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            overflow: hidden;
        }

        .calendar-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px;
            background: #4a5568;
            color: #fff;
        }

        .calendar-header h2 {
            font-size: 1.2rem;
            font-weight: 600;
            text-transform: capitalize;
        }

        .calendar-header button {
            background: rgba(255, 255, 255, 0.2);
            border: none;
            color: #fff;
            width: 36px;
            height: 36px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 1.1rem;
            transition: background 0.2s;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .calendar-header button:hover {
            background: rgba(255, 255, 255, 0.35);
        }

        .calendar-weekdays {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            background: #edf2f7;
            padding: 10px 0;
        }

        .calendar-weekdays div {
            text-align: center;
            font-size: 0.8rem;
            font-weight: 600;
            color: #718096;
            text-transform: uppercase;
        }

        .calendar-days {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            padding: 10px;
            gap: 4px;
        }

        .calendar-days div {
            aspect-ratio: 1;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.95rem;
            border-radius: 50%;
            cursor: pointer;
            transition: background 0.2s, color 0.2s;
            color: #2d3748;
        }

        .calendar-days div:hover:not(.empty) {
            background: #e2e8f0;
        }

        .calendar-days .empty {
            cursor: default;
        }

        .calendar-days .other-month {
            color: #cbd5e0;
        }

        .calendar-days .today {
            background: #667eea;
            color: #fff;
            font-weight: 700;
        }

        .calendar-days .today:hover {
            background: #5a67d8;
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

        // Заголовок
        monthYear.textContent = `${months[month]} ${year}`;

        // Первый день месяца (0 - воскресенье, 1 - понедельник, ...)
        const firstDay = new Date(year, month, 1).getDay();
        // Приводим к понедельнику как первому дню недели
        const startOffset = (firstDay === 0 ? 6 : firstDay - 1);

        // Количество дней в месяце
        const daysInMonth = new Date(year, month + 1, 0).getDate();

        // Количество дней в предыдущем месяце
        const daysInPrevMonth = new Date(year, month, 0).getDate();

        daysContainer.innerHTML = '';

        // Пустые ячейки для выравнивания (дни предыдущего месяца)
        for (let i = startOffset - 1; i >= 0; i--) {
            const day = document.createElement('div');
            day.classList.add('other-month');
            day.textContent = daysInPrevMonth - i;
            daysContainer.appendChild(day);
        }

        // Дни текущего месяца
        const today = new Date();
        const isCurrentMonth = today.getFullYear() === year && today.getMonth() === month;

        for (let d = 1; d <= daysInMonth; d++) {
            const day = document.createElement('div');
            day.textContent = d;
            if (isCurrentMonth && d === today.getDate()) {
                day.classList.add('today');
            }
            daysContainer.appendChild(day);
        }

        // Добиваем сетку до 42 ячеек (6 недель) днями следующего месяца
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
