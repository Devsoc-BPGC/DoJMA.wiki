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
   getStartDateObj() {
   EventItem foo;
   //Initialise the foo item from the database
   ...
   Date dateObj = foo.getStartDateObj();
```

####getStartDateFormatted()
#####Get date as a string of the format `dd MMM`
return <a href="https://developer.android.com/reference/java/lang/String.html">`String`</a> - Formatted date or else return the String as mentioned in Firebase
```java
   EventItem foo;
   //Initialise the foo item from the database
   ...
   DHC.log("Formatted date is " + foo.getStartDateFormatted());
```

####getStartTimeFormatted()
#####Get time as a string of the format `h:mm a`
return <a href="https://developer.android.com/reference/java/lang/String.html">`String`</a> - Formatted time or else return the String as mentioned in Firebase
```java
   EventItem foo;
   //Initialise the foo item from the database
   ...
   DHC.log("Formatted time is " + foo.getStartTimeFormatted());
```
