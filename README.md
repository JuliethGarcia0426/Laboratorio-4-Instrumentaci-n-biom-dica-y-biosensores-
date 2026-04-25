# Incubadora Neonatal a Escala  
Instrumentación Biomédica y Biosensores  

## Introducción  

Las incubadoras neonatales son dispositivos médicos esenciales para garantizar la supervivencia y el adecuado desarrollo de los recién nacidos, especialmente aquellos prematuros o con bajo peso. Estos pacientes presentan una capacidad limitada para regular su temperatura corporal debido a la inmadurez de su sistema fisiológico, lo que los hace altamente vulnerables a condiciones ambientales adversas.

El control preciso de variables como la temperatura, la humedad y la oxigenación es fundamental para recrear un entorno similar al del vientre materno. Un fallo en cualquiera de estas variables puede generar complicaciones graves, como hipotermia, hipertermia o dificultades respiratorias. Por esta razón, el diseño de incubadoras implica altos estándares de precisión, seguridad y confiabilidad.

En este contexto, el presente proyecto busca emular el funcionamiento básico de una incubadora neonatal mediante un prototipo a escala, permitiendo comprender la importancia del control de variables en aplicaciones biomédicas.

---

## Descripción del proyecto  

El presente proyecto consiste en el diseño y construcción de una incubadora neonatal a escala, capaz de controlar la temperatura interna en un rango entre 36 °C y 37.5 °C y de estimar el peso del neonato mediante un sistema de medición basado en celda de carga.

El sistema fue implementado utilizando un sensor de temperatura tipo termistor NTC, un elemento calefactor basado en un bombillo, y un sistema de medición de peso compuesto por una celda de carga y un módulo HX711. La estructura de la incubadora fue construida con una cápsula de cristal, permitiendo visibilidad del interior y reduciendo pérdidas térmicas.

---

## Objetivos  

### Objetivo general  
Desarrollar un sistema funcional que emule el comportamiento básico de una incubadora neonatal, controlando variables críticas como la temperatura y el peso.

### Objetivos específicos  
- Implementar un sistema de control de temperatura en lazo cerrado  
- Diseñar un sistema de medición de peso utilizando galga extensiométrica  
- Visualizar las variables mediante una pantalla LCD  
- Evaluar el desempeño del sistema desarrollado  

---

## Componentes utilizados  

- Arduino  
- Termistor NTC (sensor de temperatura)  
- Bombillo como elemento calefactor  
- Módulo HX711  
- Celda de carga  
- Pantalla LCD 16x2  
- LEDs indicadores  
- Relé  
- Resistencias y protoboard  

---

## Sistema de control de temperatura  

El sistema mide la temperatura interna mediante un termistor NTC. A partir de la lectura analógica, se calcula la temperatura usando el modelo basado en el parámetro Beta.

El control se realiza de forma discreta (ON/OFF) mediante un relé que activa o desactiva el bombillo encargado de generar calor dentro de la cápsula de cristal.

### Lógica de funcionamiento  
- Temperatura menor a 36 °C: activación del sistema de calefacción y encendido de LED rojo  
- Temperatura entre 36 °C y 37.5 °C: condición estable, encendido de LED verde  
- Temperatura mayor a 37.5 °C: desactivación del calentamiento y alerta con LED rojo  

---

## Sistema de medición de peso  

El peso se mide mediante una celda de carga conectada a un módulo HX711, el cual permite amplificar y digitalizar la señal.

Se realizó una calibración utilizando un peso patrón de 170 gramos, permitiendo obtener un factor de conversión adecuado para las mediciones.

El valor del peso se muestra en gramos a través de la pantalla LCD.

---

## Análisis de resultados  

El sistema logró mantener la temperatura dentro del rango establecido, aunque presenta limitaciones debido al control tipo ON/OFF, generando oscilaciones alrededor del valor deseado. Además, el uso de un bombillo como elemento calefactor introduce inercia térmica en el sistema, lo que afecta la rapidez de respuesta.

En cuanto a la medición de peso, se obtuvo una precisión aceptable tras la calibración, aunque el sistema es sensible a vibraciones, distribución de la carga y condiciones mecánicas de la estructura.

---

## Conclusiones  

El desarrollo del prototipo demuestra que es posible implementar un sistema funcional de monitoreo de temperatura y peso utilizando componentes electrónicos básicos. Sin embargo, alcanzar la precisión y confiabilidad requeridas en aplicaciones clínicas implica el uso de sistemas de control avanzados, sensores certificados y múltiples mecanismos de seguridad.

Este tipo de proyectos permite comprender la complejidad de los dispositivos biomédicos y la importancia de un diseño robusto cuando se trata de aplicaciones relacionadas con la vida humana.

---

## Preguntas de discusión  

### ¿Qué otras variables son críticas en el monitoreo neonatal?  

Además de la temperatura y el peso, existen múltiples variables fisiológicas y ambientales que son fundamentales para garantizar la estabilidad del neonato. Entre ellas se encuentra la humedad relativa, la cual es esencial para evitar la deshidratación y proteger la piel del recién nacido, especialmente en prematuros.

La saturación de oxígeno (SpO₂) es otra variable crítica, ya que permite evaluar la eficiencia del sistema respiratorio. De igual manera, la frecuencia cardíaca proporciona información sobre el estado general del neonato y posibles alteraciones fisiológicas.

El flujo de aire dentro de la incubadora también juega un papel importante, ya que asegura una adecuada renovación del oxígeno y evita la acumulación de dióxido de carbono. Asimismo, variables como la presión y la calidad del aire pueden ser relevantes en sistemas más avanzados.

En conjunto, el monitoreo de estas variables permite crear un entorno controlado que simula las condiciones del útero materno, favoreciendo el desarrollo adecuado del neonato.

---

### ¿Qué haría falta para convertir el sistema en una incubadora neonatal real?  

Para transformar este prototipo en una incubadora neonatal real sería necesario implementar mejoras significativas en múltiples aspectos del sistema. En primer lugar, se requeriría un sistema de control más preciso, como un controlador PID, que permita regular la temperatura de manera continua y evitar fluctuaciones.

También sería indispensable incorporar sensores médicos certificados que garanticen exactitud y confiabilidad en las mediciones. Además, se debería integrar un sistema de control de humedad, ventilación adecuada y monitoreo de oxígeno.

Desde el punto de vista de seguridad, el sistema debería contar con redundancia en componentes críticos, alarmas ante fallos, sistemas de respaldo energético y protección contra sobrecalentamiento.

En términos de diseño, sería necesario utilizar materiales biocompatibles, fáciles de limpiar y que cumplan con normas sanitarias. Finalmente, el dispositivo tendría que pasar por procesos rigurosos de validación, pruebas clínicas y certificaciones regulatorias exigidas por entidades como INVIMA o FDA.

En conclusión, aunque el prototipo cumple una función educativa, el desarrollo de una incubadora neonatal real implica un alto nivel de ingeniería, regulación y validación clínica.

---

## Autores  

Julieth García  
Yader Ortiz  
Felipe Torres 

