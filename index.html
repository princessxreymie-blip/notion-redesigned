<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>2027 — Year at a Glance</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;1,400;1,500&family=Inter:wght@400;500&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #ffffff;
      --text: #37352f;
      --muted: #9b9a97;
      --past: #c7c5c0;
      --accent: #4b3621;       /* Espresso brown fill when ticked */
      --accent-text: #ffffff;
      --today-ring: #4b3621;   /* Espresso brown ring for today */
      --today-bg: #f4efeb;     /* Soft espresso tint for today */
      --hover: #f3efec;
      --border: #edece9;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      padding: 20px 24px 28px;
      line-height: 1.4;
      -webkit-font-smoothing: antialiased;
    }

    .container {
      max-width: 680px;
      margin: 0 auto;
    }

    .header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      border-bottom: 1px solid var(--border);
      padding-bottom: 12px;
      margin-bottom: 20px;
      flex-wrap: wrap;
      gap: 8px;
    }

    .header h1 {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-size: 32px;
      font-weight: 600;
      letter-spacing: -0.01em;
      color: var(--text);
    }

    .header .subtitle {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-style: italic;
      font-size: 16px;
      color: var(--muted);
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 24px 28px;
    }

    @media (max-width: 480px) {
      .grid {
        grid-template-columns: 1fr;
      }
    }

    .month-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      border-bottom: 1px solid var(--border);
      padding-bottom: 4px;
      margin-bottom: 8px;
    }

    .month-name {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-style: italic;
      font-size: 18px;
      font-weight: 500;
      color: var(--text);
      text-transform: lowercase;
    }

    .month-num {
      font-size: 10px;
      color: var(--muted);
      letter-spacing: 0.05em;
    }

    .weekdays, .days {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      text-align: center;
    }

    .weekdays span {
      font-size: 9px;
      color: var(--muted);
      padding-bottom: 4px;
      font-weight: 500;
    }

    .day {
      aspect-ratio: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 11px;
      border-radius: 50%;
      cursor: pointer;
      user-select: none;
      transition: background-color 0.15s ease, color 0.15s ease, transform 0.1s ease;
      margin: 1px auto;
      width: 24px;
      height: 24px;
    }

    .day.empty {
      cursor: default;
    }

    .day:not(.empty):hover {
      background-color: var(--hover);
    }

    .day:not(.empty):active {
      transform: scale(0.92);
    }

    .day.past {
      color: var(--past);
    }

    .day.today {
      border: 1.5px solid var(--today-ring);
      background-color: var(--today-bg);
      color: var(--today-ring);
      font-weight: 500;
    }

    .day.marked {
      background-color: var(--accent) !important;
      color: var(--accent-text) !important;
      border-color: var(--accent) !important;
      font-weight: 500;
    }

    .footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 24px;
      padding-top: 12px;
      border-top: 1px solid var(--border);
      font-size: 11px;
      color: var(--muted);
    }

    .footer strong {
      color: var(--text);
      font-weight: 500;
    }

    .reset-btn {
      background: none;
      border: 1px solid var(--border);
      color: var(--muted);
      font-family: inherit;
      font-size: 10px;
      padding: 4px 10px;
      border-radius: 4px;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .reset-btn:hover {
      color: var(--text);
      border-color: var(--muted);
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>2027</h1>
      <span class="subtitle">the whole year, at a glance</span>
    </div>

    <div class="grid" id="calendar"></div>

    <div class="footer">
      <span>tap a day to mark it · saved on this device · <strong id="count">0</strong> days marked</span>
      <button class="reset-btn" id="resetBtn">clear all</button>
    </div>
  </div>

  <script>
    const YEAR = 2027;
    const STORAGE_KEY = 'year_at_a_glance_2027_marked';
    const MONTHS = [
      'january', 'february', 'march', 'april',
      'may', 'june', 'july', 'august',
      'september', 'october', 'november', 'december'
    ];
    const WEEKDAYS = ['M', 'T', 'W', 'T', 'F', 'S', 'S'];

    const calendarEl = document.getElementById('calendar');
    const countEl = document.getElementById('count');
    const resetBtn = document.getElementById('resetBtn');

    let markedDays = new Set(JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]'));

    const now = new Date();
    const todayStr = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}-${String(now.getDate()).padStart(2, '0')}`;

    function save() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify([...markedDays]));
      countEl.textContent = markedDays.size;
    }

    function render() {
      calendarEl.innerHTML = '';

      MONTHS.forEach((name, monthIndex) => {
        const monthCard = document.createElement('div');
        monthCard.className = 'month';

        const header = document.createElement('div');
        header.className = 'month-header';
        header.innerHTML = `
          <span class="month-name">${name}</span>
          <span class="month-num">${String(monthIndex + 1).padStart(2, '0')}</span>
        `;
        monthCard.appendChild(header);

        const weekdaysRow = document.createElement('div');
        weekdaysRow.className = 'weekdays';
        WEEKDAYS.forEach(d => {
          const span = document.createElement('span');
          span.textContent = d;
          weekdaysRow.appendChild(span);
        });
        monthCard.appendChild(weekdaysRow);

        const daysGrid = document.createElement('div');
        daysGrid.className = 'days';

        const firstDay = new Date(YEAR, monthIndex, 1).getDay();
        const mondayOffset = (firstDay + 6) % 7;
        const daysInMonth = new Date(YEAR, monthIndex + 1, 0).getDate();

        for (let i = 0; i < mondayOffset; i++) {
          const empty = document.createElement('div');
          empty.className = 'day empty';
          daysGrid.appendChild(empty);
        }

        for (let day = 1; day <= daysInMonth; day++) {
          const dateStr = `${YEAR}-${String(monthIndex + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
          const cell = document.createElement('div');
          cell.className = 'day';
          cell.textContent = day;
          cell.title = dateStr;

          if (dateStr < todayStr) cell.classList.add('past');
          if (dateStr === todayStr) cell.classList.add('today');
          if (markedDays.has(dateStr)) cell.classList.add('marked');

          cell.addEventListener('click', () => {
            if (markedDays.has(dateStr)) {
              markedDays.delete(dateStr);
              cell.classList.remove('marked');
            } else {
              markedDays.add(dateStr);
              cell.classList.add('marked');
            }
            save();
          });

          daysGrid.appendChild(cell);
        }

        monthCard.appendChild(daysGrid);
        calendarEl.appendChild(monthCard);
      });

      countEl.textContent = markedDays.size;
    }

    resetBtn.addEventListener('click', () => {
      if (markedDays.size === 0) return;
      if (confirm('Clear all marked days?')) {
        markedDays.clear();
        save();
        render();
      }
    });

    render();
  </script>
</body>
</html>
