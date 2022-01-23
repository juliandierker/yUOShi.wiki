> Die Meteor-React App verwendet MongoDB als dokumentenbasierte Datenbank.
> Da wir das Backend in das jeweilige LMS ausgelagert haben (Stud.IP) benötigen wir die MongoDB so gut wie nicht.

* Wir legen anhand der oAuth-Studip-Kennung einen Meteor-User mit einer eigenen ID an, die keine personenbezogenen Daten enthält.
* Wir legen ein Dokument ```Package-Cache``` an, das sich die User-Id und das zuletzt verwendete Lern-Paket merkt.

Der Package-Cache in der Meteor-MongoDB hat die Form:

```
{
    position,
    taskId,
    packageId,
    userId: Meteor.userId()
}
```