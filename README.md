# Eureka Server

Este microservicio actúa como el **Service Discovery** del sistema, permitiendo que todos los microservicios se registren y se localicen dinámicamente sin necesidad de configurar URLs estáticas.

## Detalles Técnicos
- **Puerto:** 8761
- **Tecnología:** Spring Cloud Netflix Eureka Server.

## Acceso al Dashboard
Una vez que el servicio esté corriendo, puedes acceder a la interfaz web de Eureka en:
[http://localhost:8761](http://localhost:8761)

Aquí podrás ver el estado de salud de todos los microservicios (`UP`, `DOWN`, etc.).
