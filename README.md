# BillWise — Smart Bill Due Date Planner & Reminder

BillWise is a lightweight, browser-based tool that helps people plan recurring bill payments. Enter each bill once, including its amount, frequency, and next due date. BillWise creates a 12-month payment schedule, calculates monthly totals, and lets you export reminders to a calendar or spreadsheet.

## Problem Statement

Keeping track of bills with different payment cycles can be difficult. A missed due date may lead to late fees or interrupted services. Standard monthly calendar repeats can also be unreliable for bills due on the 29th, 30th, or 31st because some months do not contain those dates.

BillWise addresses this problem by generating a clear payment schedule from a single bill list and handling short months explicitly.

## Proposed Solution

BillWise provides one place to:
- Record bills with their amount, payment frequency, and next due date.
- Generate payment dates for the next 12 months.
- Calculate a reminder date a chosen number of days before each payment.
- Adjust weekend reminder dates to the preceding Friday when that option is enabled.
- Show monthly totals and identify the month with the highest scheduled amount.
- Export reminders as an `.ics` calendar file or payment details as a `.csv` spreadsheet.

## Key Features

### Multiple payment frequencies
- Weekly
- Every 2 weeks
- Every 4 weeks
- Monthly
- Every 3 months
- Every 6 months
- Yearly
- One-time payments

### Short-month date handling
For month-based schedules, BillWise preserves the day number from the entered next due date. If that day does not exist in a particular month, the payment is scheduled for that month's final day and marked as **moved**. For example, a bill based on the 31st is scheduled on the last day of February rather than being omitted.

### Custom reminders
Choose a reminder lead time from 0 to 14 days. If enabled, reminders that fall on Saturday or Sunday are moved to the Friday before.

### Weekend due-date indicators
Due dates that fall on a Saturday or Sunday are flagged. The tool does not automatically change the due date itself; users should check the relevant biller's weekend payment policy.

### Monthly payment summary
The results show the total scheduled payments over the selected 12-month period, the average amount per month, the month with the highest total, and a month-by-month breakdown.

### Export and print
- **Calendar (`.ics`):** Creates one all-day calendar event for each payment, dated on its reminder day.
- **Spreadsheet (`.csv`):** Exports due date, bill name, amount, reminder date, and schedule notes.
- **Print:** Opens a print-friendly version of the schedule.

## How It Works

1. Add a bill and enter its name.
2. Enter the payment amount.
3. Select how often the bill is due.
4. Enter its next due date.
5. Set the reminder lead time and calendar start date.
6. Choose whether weekend reminders should move to Friday.
7. Review the generated schedule and monthly totals.
8. Export the schedule or print it.

## Scheduling Logic

- **Month-based frequencies:** Monthly, every 3 months, every 6 months, and yearly schedules retain the day number from the next due date. If the day is unavailable in a month, the last day of that month is used.
- **Day-based frequencies:** Weekly, every 2 weeks, and every 4 weeks are calculated using 7-, 14-, and 28-day intervals from the entered next due date.
- **One-time payments:** A one-time bill appears once if its due date is within the selected schedule window.
- **Reminder dates:** The selected number of days is subtracted from each due date. Weekend reminders can optionally move to the preceding Friday.
- **Monthly totals:** Amounts are grouped by the calendar month in which each payment is due.

## Technology Used

- HTML
- CSS
- JavaScript
- Browser Local Storage
- Blob and download APIs for `.ics` and `.csv` exports

The project is a single-page, client-side web application. It does not require a backend server or database.

## Run Locally

1. Download or clone the project.
2. Open `index.html` in a modern web browser.
3. Add your bills and configure the reminder settings.

No build step or package installation is required.

## Data and Privacy

BillWise runs in the browser. The bill list is saved in the browser's Local Storage on the device being used. The application does not send the bill list to a server.

Because the data is stored locally, it may not automatically appear on another browser or device. Clearing the browser's site data may also remove the saved list. Export a copy when you need to keep a separate record.

## Project Files

- `index.html` — the complete BillWise application.
- `README.md` — project overview, features, and usage documentation.
- `LICENSE` — project license.

## Validation

The original project documentation reports that the scheduling logic was checked against a separate Python implementation based on `dateutil.relativedelta` using 300 random cases, covering 10,590 payments, with no differences found. It also reports that the generated `.ics` output was parsed using the Python `icalendar` library.

## License

This project is distributed under the license included in the `LICENSE` file.

LIVE DEMO: **https://billwise-reminder.lovable.app**
