# Einleitung

Dieses Wiki dokumentiert die dff Cordova Plugins.
Eine Übersicht der vorhandenen Plugins zeigt die Seite
- [Pluginübersicht](Pluginübersicht)

Ein Überblick welche Plugin-Version in welchem Projekt verwendet wird zeigt
- [Projektübersicht](Projektübersicht)

Diese Plugins decken Funktionen ab, welche zur Zeit ihrer Erstellung nicht durch öffentliche Plugins
zur Verfügung standen.

## Issue Tracking
Issues zu allen Plugins werden im YouTrack Projekt [dff Cordova Plugins](https://dff.myjetbrains.com/youtrack/issues/DCP) verwaltet.

# Cordova Plugins
Die offizielle Suche für Plugins stellt Cordova bereit: [Cordova Plugins](https://cordova.apache.org/plugins/).
Eine Anleitung zur Erstellung von Plugins stellt die [Cordova Dokumentation](https://cordova.apache.org/docs/en/latest/guide/hybrid/plugins) bereit.

Auch [Ionic](https://ionicframework.com) stellt eine Übersicht allgemein verfügbarer Plugins bereit. **[Ionic Native](https://ionicframework.com/docs/native/)** ist ein Wrapper für Cordova Plugins in Typescript.

# dff Cordova Plugins

## dff Wrapper
Für die dff Cordova Plugins existieren ebenso Wrapper für JavaScript und TypeScribt.
Für AngularJS sind diese im [dff-web-core](https://github.com/dff-solutions/dff-web-core) implementiert.
Für Angular/Ionic >= `2.0.0` gibt es einen Ableger von Ionic Native: [@dff/ionic-native](https://github.com/dff-solutions/dff.ionic-native).

## Contribution

Cordova Plugins sollten nur erstellt werden, wenn es kein öffenltiches Plugin
gibt, welches die Anforderungen erfüllt.

Neue Plugins sollten folgende Richtlinien beachten:

- Die Funktionalität sollte so allgemein und abstrakt wie möglich abgebildet werden
  - *`open for extension, but closed for modification`*
  - Prinzipiel soll ein Plugin ohne Anpassungen von jeder dff-App verwendet werden
    können.
  - Wird z. B. ein Teil des Android SDK verwendet, sollen die Aktionen des Plugins 
    die Schnittstelle des SDKs abbilden.
- Es sollte keine App-spezifische Logik implementiert werden
  - Apps, welche das Plugin nutzen sollten die Verantwortung und Kontrolle haben
- Nach Möglichkeit folgende Technologien verwenden
  - Abhängigkeit und Vererbung vom [Common-Plugin](https://github.com/dff-solutions/dff.CordovaPlugin.Common)
  - Dependency Injection (DI)
  - Unter *Android* sind folgende Frameworks sinnvoll:
    - [Dagger](https://google.github.io/dagger/)
    - [Gson](https://github.com/google/gson)
    - [EventBus](http://greenrobot.org/eventbus/)
    - [realm](https://realm.io/)

Ausnahmen sind zu dokumentieren.