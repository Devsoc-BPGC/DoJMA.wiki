package [`com.csatimes.dojma.models.ContactItem`](https://github.com/MobileApplicationsClub/DoJMA/blob/master/app/src/main/java/com/csatimes/dojma/models/ContactItem.java)<br>
extends [`RealmObject`](https://realm.io/docs/java/latest/api/io/realm/RealmObject.html)<br>
access `public`
<br>
```java
    @Index private String type;
    private String name;
    private String number;
    private String email;
    private String sub1;
    private String sub2;
    private String icon;
    private int id;
```

Notes:
* `sub1` and `sub2` are extra data associated with a contact. eg: office no. etc
* <b>getters</b> and <b>setters</b> are used to acces the fields