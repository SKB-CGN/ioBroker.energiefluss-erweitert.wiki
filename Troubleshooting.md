## English
### Configuration page or Live-View does not display anything and the loading spinner is displayed
If neither the configuration page nor the Live-View is displayed, please check the configuration of the Web-Adapter inside ioBroker instances.

The adapter supports websockets and http connections to ioBroker. Therefore the socket.io select needs to be either integrated or socket.io.

If you use the Web-Adapter for any other adapters, please create a new instance for the "Energiefluss-erweitert" adapter, to prevent other adapter stop to work.

## Deutsch
### Auf der Konfigurationsseite oder in der Live-Ansicht wird nichts angezeigt und der Lade-Spinner wird angezeigt
Wenn weder die Konfigurationsseite noch die Live-Ansicht angezeigt werden, überprüfen Sie bitte die Konfiguration des Web-Adapters innerhalb der ioBroker-Instanzen.

Der Adapter unterstützt WebSockets und HTTP-Verbindungen zu ioBroker. Daher muss die Auswahl socket.io entweder integriert oder socket.io sein.

Wenn Sie den Web-Adapter für andere Adapter verwenden, erstellen Sie bitte eine neue Instanz für den „Energiefluss-erweitert“-Adapter, um zu verhindern, dass andere Adapter nicht mehr funktionieren.