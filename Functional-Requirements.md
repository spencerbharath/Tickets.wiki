# Working Hours, Days & Holidays
This module allows administrators to configure the organization’s operational calendar by defining working days, daily working hours, and holidays.
The configuration ensures that ticket SLAs are calculated only within business working hours and excludes weekends, non-working days, and holidays.

## Days of the Week
* The system should display Sunday → Saturday.
* Each day should have a toggle (checkbox/switch) to mark it as a working day or non-working day.

## Working Hours
* For each working day, the admin should be able to set:
> * Start Time (dropdown, e.g., 9:00 AM).
> * End Time (dropdown, e.g., 5:00 PM).
* Dropdowns should support 30-minute intervals (configurable).

## Holidays
* System should allow holiday configuration in a calendar format.
* Features:
> * Add Holiday (date picker + title).
> * Remove Holiday.
> * View Holiday list (grid or calendar).
* Holidays override working days/hours for SLA calculations.
