<a name="icalrecurrencerule"></a>
Full name:     **\SKien\iCal\iCalRecurrenceRule**    

---

### Class representing a an iCalendar recurrence rule (RRULE).

In an iCalendar, recurrence rules are used for two purposes:
<ul><li>
  Defining a date series for recurring items (events, tasks)
</l><li>
  Describing the annual changeover times between daylight and standard time in a time zone
</l></ul>

> **Note:** <br>
> The RFC 5545 specification contains a  lot of examples for all the possible combinations   <br>
> of recurrence rules. **All** of these examples are covered by the UnitTests within this    <br>
> package!   <br>


**See Also:**
- <a target="_blank" href="https://www.rfc-editor.org/rfc/rfc5545.html#section-3.3.10">https://www.rfc-editor.org/rfc/rfc5545.html#section-3.3.10</a> 





## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Creates an instance of a recurrence rule.|
| [addExcludeDate](#addexcludedate) |Adds a date to the exclude list.|
| [getDateList](#getdatelist) |Creates the datelist that results on the specified rules.|
| [setExcludeDates](#setexcludedates) |Sets the complete array of dates to exclude.|

## Methods

### __construct
Creates an instance of a recurrence rule.


```php
public iCalRecurrenceRule::__construct(\SKien\iCal\iCalendar $oICalendar, string $strValue)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oICalendar` | **\SKien\iCal\iCalendar**  | The iCalendar instance the rule belongs to. |
| `strValue` | **string**  | The RRULE value string. |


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


**See Also:**
- [\SKien\iCal\iCalComponent::addExcludeDate()](Class-iCalComponent#addexcludedate)

[[go to top]](#icalrecurrencerule)

---

