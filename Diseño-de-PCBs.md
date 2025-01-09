### *Polímetro, Continuidad y Circuito Básico con LED*

El polímetro es una herramienta esencial para medir y diagnosticar circuitos eléctricos. Uno de sus usos más prácticos es la medición de continuidad, que permite determinar si dos puntos están eléctricamente conectados. Esto es útil para detectar problemas como cables rotos, pistas interrumpidas o conexiones defectuosas. En esta modalidad, la mayoría de polímetros emiten un sonido si hay continuidad, facilitando la comprobación.

Las mediciones se realizan mediante sondas, cuyos extremos metálicos (llamados puntas) hacen contacto con los puntos del circuito. En algunos casos, para mayor comodidad, se pueden acoplar pinzas cocodrilo en las puntas de las sondas, lo que permite sujetar cables o componentes sin necesidad de usar las manos.
Diseño de un Circuito Básico para Encender un LED

Un ejemplo sencillo y práctico para aplicar estos conceptos es el diseño de un circuito para encender un LED. Este circuito básico consta de tres elementos principales:

- Conector: Sirve para conectar la placa base (Arduino, FPGA, etc.) al circuito del LED. Incluye dos pines: uno para el negativo (GND) y otro para la tensión de alimentación (V).
- Diodo LED: Componente luminoso con polaridad específica; debe conectarse correctamente para encenderse.
- Resistencia de Polarización: Limita la corriente que pasa por el LED, evitando daños por exceso de corriente.

### *Cálculo de la Resistencia de Polarización*

El cálculo de la resistencia adecuada se realiza usando la Ley de Ohm:
R=VI
R=IV​

Donde:

    VV: Tensión de alimentación (por ejemplo, 5V en un Arduino UNO).
    II: Corriente típica recomendada por el fabricante del LED (generalmente 20mA).

Para un LED alimentado con 5V y una corriente de 20mA:
R=50.02=250 Ω
R=0.025​=250Ω

El valor estándar más cercano es 220Ω, que es común en diseños prácticos.

### *Construcción del Circuito*

El diseño puede evolucionar desde un boceto esquemático hasta una implementación en una protoboard y finalmente una PCB. En protoboards, se utilizan componentes básicos como cables puente, LEDs y resistencias, permitiendo un montaje rápido y sin soldadura. Para una solución más robusta, se puede diseñar una PCB que integre todos los elementos.

### *Ventajas del Uso de Placas de Prototipado y Kicad*

    Placas de prototipado (protoboards): Permiten construir y probar circuitos rápidamente, aunque son menos estables para proyectos finales.
    Kicad: Una herramienta de diseño de PCBs libre y multiplataforma, ideal para pasar de un prototipo a un diseño definitivo.

En conclusión, el uso de herramientas como el polímetro, la protoboard y programas como Kicad son esenciales en el aprendizaje y desarrollo de proyectos electrónicos. Estos pasos básicos permiten sentar las bases para construir circuitos más complejos y funcionales.