package [`com.csatimes.dojma.models.EventItem`](https://github.com/MobileApplicationsClub/DoJMA/blob/master/app/src/main/java/com/csatimes/dojma/models/EventItem.java)<br>
extends [`RealmObject`](https://realm.io/docs/java/latest/api/io/realm/RealmObject.html)<br>
access `public`

```java
@Primary String key
@Required String title
@Required String startDate
@Required String startTime
String desc
String location
@Excluded long time
```


###Extra Methods
####getStartDateObj()
#####Get Date object
return <a href="https://developer.android.com/reference/java/util/Date.html">`Date`</a> - Returns a Date object from the date mentioned in Firebase or null if date could not be constructed
```java
    @Exclude
    public Date getStartDateObj() {
        String dtStart = getStartDate() + getStartTime();
        Date date = null;
        SimpleDateFormat format = new SimpleDateFormat("ddMMyyyyHHmm", Locale.ENGLISH);
        try {
            date = format.parse(dtStart);
        } catch (Exception e) {
            DHC.log("Date parse error in ###start dateTime " + dtStart + e.getMessage());
        }
        return date;
    }
```

####getStartDateFormatted()
#####Get date as a string of the format `dd MMM`
return <a href="https://developer.android.com/reference/java/lang/String.html">`String`</a> - Formatted date or else return the String as mentioned in Firebase
```java
    @Exclude
    public String getStartDateFormatted() {
        String dateString;
        Date date = getStartDateObj();
        if (date != null) {
            SimpleDateFormat sdf = new SimpleDateFormat("dd MMM", Locale.ENGLISH);
            try {
                dateString = sdf.format(date);
                return dateString;
            } catch (Exception e) {
                DHC.log("Date parse error in getStartDateFormatted");
            }
        }
        return getStartDate();
    }
```

####getStartTimeFormatted()
#####Get time as a string of the format `h:mm a`
return <a href="https://developer.android.com/reference/java/lang/String.html">`String`</a> - Formatted time or else return the String as mentioned in Firebase
```java
    @Exclude
    public String getStartTimeFormatted() {
        String timeString;
        Date date = getStartDateObj();
        if (date != null) {
            SimpleDateFormat sdf = new SimpleDateFormat("h:mm a", Locale.ENGLISH);
            try {
                timeString = sdf.format(date);
                return timeString;
            } catch (Exception e) {
                DHC.log("Date parse error in getStartTimeFormatted");
            }
        }
        return getStartTime();
    }
```
