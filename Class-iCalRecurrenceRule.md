<a name="icalrecurrencerule"></a>
Full name:     **\SKien\iCal\iCalRecurrenceRule**    

---

### Class representing a an iCalendar recurrence rule (RRULE)




**See Also:**
- <a target="_blank" href="https://www.rfc-editor.org/rfc/rfc5545.html#section-3.3.10">https://www.rfc-editor.org/rfc/rfc5545.html#section-3.3.10</a> 





## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) ||
| [addExcludeDate](#addexcludedate) |Adds a date to the exclude list.|
| [getDateList](#getdatelist) |Creates the datelist that results on the specified rules.|
| [setExcludeDates](#setexcludedates) |Sets the complete array of dates to exclude.|

## Methods

### __construct



```php
public iCalRecurrenceRule::__construct(\SKien\iCal\iCalendar $oICalendar, string $strProperty)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oICalendar` | **\SKien\iCal\iCalendar**  |  |
| `strProperty` | **string**  |  |


[[go to top]](#icalrecurrencerule)

---
### addExcludeDate
Adds a date to the exclude list.


```php
public iCalRecurrenceRule::addExcludeDate(int $uxtsExDate, bool $bExcludeDay = false) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `uxtsExDate` | **int**  |  |
| `bExcludeDay` | **bool**  | if true, all timestamps of the day are axcluded |


**See Also:**
- [\SKien\iCal\iCalRecurrenceRule::setExcludeDates()](Class-iCalRecurrenceRule#setexcludedates)

[[go to top]](#icalrecurrencerule)

---
### getDateList
Creates the datelist that results on the specified rules.


```php
public iCalRecurrenceRule::getDateList(int $uxtsStartDate, int $uxtsMaxDate, string $strTZID = '') : int[]

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `uxtsStartDate` | **int**  |  |
| `uxtsMaxDate` | **int**  |  |
| `strTZID` | **string**  |  |

**Return Type:** *int[]*



[[go to top]](#icalrecurrencerule)

---
### setExcludeDates
Sets the complete array of dates to exclude.


```php
public iCalRecurrenceRule::setExcludeDates(int[] $aExcludeDates, bool $bExcludeDay = false) : void

```
We use the timestamp as aray-key; so later we just have to use 'isset'
to check, if a timestamp have to be excluded. The value itself is meaningless.  <br>
<br>
> In order to decide whether an exact timestamp should be excluded or all  <br>
> timestamps within a specific day, two separate lists must be maintained  <br>
> (the timestamp alone gives no information about this).  <br>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aExcludeDates` | **int[]**  |  |
| `bExcludeDay` | **bool**  | if true, all timestamps of the day are axcluded |


[[go to top]](#icalrecurrencerule)

---

