---
layout: page
title: Laboratorio de red
permalink: /laboratorio/
---
![Un equipo envía una consulta al servidor DNS y recibe una respuesta]({{ '/assets/dns.svg' | relative_url }})

## ¿Falla mi wifi o la salida a Internet?

Para comparar dos conexiones utilizo el mismo portátil y repito la prueba primero por wifi y después por cable. Dejo las descargas en pausa y apunto la hora de cada serie.

1. Abro PowerShell y ejecuto `ipconfig`. Busco la puerta de enlace del adaptador que estoy usando.
2. Si la puerta de enlace es 192.168.1.1, ejecuto `ping -n 10 192.168.1.1`. Sustituyo esa IP si mi router usa otra.
3. Repito con `ping -n 10 1.1.1.1`. Anoto el mínimo, la media, el máximo y los paquetes perdidos en las dos pruebas.
4. Ejecuto `nslookup example.org` para comprobar la resolución del nombre por separado.

## Cómo leo los datos

Si ya hay saltos grandes de tiempo hasta el router por wifi y desaparecen al conectar el cable, revisaría antes la cobertura. Si el primer tramo es estable, compararía varios destinos externos. Un equipo puede limitar las respuestas ICMP aunque su servicio web funcione.

[Volver a los apuntes]({{ '/' | relative_url }})
