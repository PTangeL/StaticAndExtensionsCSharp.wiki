DateTime Extensions

TimeSpan Elapsed(this DateTime datetime)
int WeekOfYear(this DateTime datetime, CalendarWeekRule weekrule, DayOfWeek firstDayOfWeek)
int WeekOfYear(this DateTime datetime, DayOfWeek firstDayOfWeek)
int WeekOfYear(this DateTime datetime, CalendarWeekRule weekrule)
int WeekOfYear(this DateTime datetime)
DateTime GetDateTimeForDayOfWeek(this DateTime datetime, DayOfWeek day, DayOfWeek firstDayOfWeek)
DateTime GetDateTimeForDayOfWeek(this DateTime datetime, DayOfWeek day)
DateTime FirstDateTimeOfWeek(this DateTime datetime)
DateTime FirstDateTimeOfWeek(this DateTime datetime, DayOfWeek firstDayOfWeek)
string GetValueOrDefaultToString(this DateTime? datetime, string defaulVvalue, string format = "")