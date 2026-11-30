# Proyecto final integrador: *Aplicar y demostrar*

[← Módulo III](../modulo-3-comunicaciones-e-iiot/README.md) · [Comunicaciones Industriales y SCADA](../README.md)

**Semanas 15–16 · 50 % de la nota**

Diseño e implementación de una solución que **reutilice la base PLC–robot–SCADA** del Reto 2 y le añada **al menos un componente de comunicación IIoT o una aplicación inteligente** (por ejemplo, telemetría por MQTT, notificaciones con un bot o verificación con visión artificial).

```mermaid
flowchart LR
    BASE["Base del Reto 2<br/>PLC + robot ABB +<br/>Dashboard Node-RED"] --> NUEVO["Componente nuevo<br/>IIoT o aplicación<br/>inteligente"]
    NUEVO --> VAL["Pruebas y criterios<br/>de aceptación"]
    VAL --> SUS(["Sustentación"])
```

## Qué debe definir cada equipo

| Elemento | Preguntas que responde |
| --- | --- |
| **Caso de uso** | ¿Qué problema resuelve y para quién (operador, mantenimiento, calidad)? |
| **Arquitectura** | ¿Qué equipos y servicios intervienen y en qué nivel de ISA-95 está cada uno? |
| **Variables** | ¿Qué datos se intercambian, con qué tipo, unidades y frecuencia? |
| **Flujo de información** | ¿Qué protocolo usa cada enlace y por qué? |
| **Pruebas** | ¿Cómo se demuestra que funciona, incluidas las fallas de comunicación? |
| **Criterios de aceptación** | ¿Qué resultado medible indica que la solución cumple? |
| **Seguridad** | ¿Qué funciones quedan fuera del alcance de la interfaz remota y cómo se protegen las credenciales? |

## Evidencia

Solución funcional, componente IIoT o inteligente, pruebas documentadas y sustentación.

> [!IMPORTANT]
> Según el plan de estudios, la rúbrica específica y el alcance definitivo del proyecto final se formulan al cerrar el Módulo III y **aún no están aprobados**. Cuando se publiquen, se agregarán en esta carpeta.
