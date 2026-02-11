Diagrama
<img width="760" height="736" alt="image" src="https://github.com/user-attachments/assets/e1a457b6-31a6-41ca-b1a3-fb2bf1051612" />

Flujo detallado:

**Paso 1: Vista recibe la solicitud HTTP**
La CrearCitaView recibe una petición POST del usuario con los datos de la cita.

**Paso 2: Servicio coordina la construcción**
El CitaService actúa como Director del patrón Builder, coordinando la construcción de la cita y las notificaciones

**Paso 3: Builder construye el objeto Cita**
El CitaBuilder implementa el patrón Builder, construyendo la Cita paso a paso con una interfaz fluida

**Paso 4: Factory selecciona el notificador (Patrón adicional)**
El NotificationFactory implementa el patrón Factory Method para crear el notificador apropiado.




**Ventajas de esta Arquitectura**

### 1. **Separación de Responsabilidades (SRP)**
- **Vista**: Solo maneja HTTP (request/response)
- **Servicio**: Contiene la lógica de negocio
- **Builder**: Construye objetos complejos
- **Factory**: Crea instancias de notificadores

### 2. **Patrón Builder - Ventajas**
- Construcción paso a paso de objetos complejos
- Interfaz fluida (Fluent Interface) para mejor legibilidad
- Validaciones centralizadas en el método `save()`
- Código más limpio y mantenible

### 3. **Patrón Factory Method - Ventajas**
- Desacoplamiento de la creación de objetos
- Fácil agregar nuevos tipos de notificadores
- Cumple con Open/Closed Principle

### 4. **Testabilidad**
- Cada componente puede ser testeado independientemente
- MockNotificationService para pruebas unitarias

### 5. **Flexibilidad**
- Fácil agregar nuevos pasos en CitaBuilder
- Fácil agregar nuevos tipos de notificaciones


## Patrones de Diseño Implementados

| Patrón | Clase | Propósito |
|--------|-------|-----------|
| **Builder** | `CitaBuilder` | Construir objetos Cita complejos paso a paso |
| **Factory Method** | `NotificationFactory` | Crear diferentes tipos de notificadores |
| **Strategy** | `Notificador` (interfaz) | Diferentes estrategias de notificación |

## Conclusión

La implementación del **Patrón Builder** en nuestro sistema permite construir objetos Cita de manera controlada, validada y flexible. La integración con el **Factory Method** para notificaciones demuestra cómo múltiples patrones pueden trabajar juntos para crear una arquitectura robusta, mantenible y extensible.

Esta arquitectura facilita:
- Agregar nuevos campos a las citas
- Implementar nuevos canales de notificación
- Mantener el código limpio y testeado
- Escalar el sistema según las necesidades del negocio