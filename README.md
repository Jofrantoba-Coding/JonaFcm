# JonaFcm

Cliente Firebase para enviar notificaciones mediante los protocolos HTTP y XMPP.

## Compilación

El proyecto usa [Maven](https://maven.apache.org/). Para compilar todos los módulos y ejecutar las pruebas:

```bash
mvn clean install
```

## Requisitos de configuración

Antes de enviar notificaciones necesitas definir:

- **Clave del servidor**: la "server key" del proyecto de Firebase.
- **Project ID**: identificador del proyecto de Firebase (usado en el protocolo XMPP).

## Ejemplo de envío por HTTP

```java
String serverKey = "AAA..."; // Clave del servidor
HttpFcmConection http = new HttpFcmConection(serverKey, "application/json");

NotificationMessage message = new NotificationMessage();
message.setTargetTo("DEVICE_TOKEN");
message.setPayLoadNotification(
    new JSONObject().put("title", "Hola").put("body", "Mundo")
);

http.sendNotificationHttp(message);
```

## Ejemplo de envío por XMPP

```java
String serverKey = "AAA...";
String projectId = "mi-proyecto";

XmppFcmNotification xmpp = new XmppFcmNotification(projectId, serverKey);
xmpp.initXmppDeveloper(false); // o xmpp.initXmppProduction(false)

NotificationMessage message = new NotificationMessage();
message.setTargetTo("DEVICE_TOKEN");
message.setPayLoadNotification(
    new JSONObject().put("title", "Hola").put("body", "Mundo")
);

xmpp.sendNotificationXmpp(message);
```

