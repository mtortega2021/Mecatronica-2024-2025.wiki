### **SOFTWARE Y APLICACIONES**

#### *ARQUITECTURA DE SOFTWARE*

- La estructura de software está basada en ROS 1, con un paquete creado para el software del robot.
- Se utilizan paquetes externos para sensores y comunicación con el autopiloto.

#### *Simulación en Gazebo y RViz*

- *Gazebo*: Simulación del robot con garra y gancho.
- *RViz*: Visualización del robot en el entorno.

#### *Conexión Externa a ROS*

- Utilización de "bridges" para conectar el ecosistema ROS con elementos externos no nativos.

#### *Operación del Robot*

- La puesta en marcha se realiza mediante la terminal y utilizando componentes de control de Simulink.

#### *Simulación Numérica*

- Se realiza un análisis dinámico de comportamiento en el agua, utilizando modelos de simulación para crear esquemas de control.

#### *Interfaz Web*

- Se diseñó una interfaz web para controlar el robot y visualizar datos como pose, imagen de la cámara, sonar, configuración del servidor, pruebas de motores, y configuración del control.



#### *Casos de Uso*

- **Web App**: Permite interactuar con el robot en diversos modos y validar su funcionamiento desde la página web.

- Control de la garra: El usuario tiene control sobre la apertura/cierre de la garra y la elevación del brazo.

### *VALIDACIONES*

#### **Usando un Gancho**

- **Escenarios**:
  - Estabilidad del robot.
  - Aproximación y control con mando.
  - Control para transportar la botella como carga.

#### *Agarrar Objetos con la Garra*

- **Etapas del Experimento**:
  1. Estabilización del robot.
  2. Aproximación y captura del objeto usando realimentación visual.
  3. Elevación a una profundidad prudente.
  4. Liberación del objeto.




### *Trabajos Futuros*

- Mejorar capacidades de movilidad, como la implementación de patas para el robot.
- Mejorar componentes técnicos para resolver problemas detectados en las pruebas de manipulación:
  - Electrónica de Potencia
  - Fuentes de alimentación
  - Señales de sensores y capacidad de cómputo
- Optimización de controladores para realizar trayectorias más precisas:
  - Mejorar estabilidad y robustez.
  - Reducir tiempos de estabilización y optimizar trayectorias considerando modelos dinámicos.
