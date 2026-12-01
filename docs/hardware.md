# Hardware - OmniNode

## 1. Elección del hardware

Para nuestro proyecto **OmniNode**, hemos seleccionado un equipo basado en componentes de gama media que nos permitan montar un servidor local capaz de ejecutar diferentes servicios simultáneamente.

Entre los servicios que queremos implementar se encuentran MySQL, alojamiento web, VPN, SSH, gestión de archivos, Vaultwarden, Nextcloud, Jellyfin, Moodle, Minecraft y diferentes herramientas de administración mediante contenedores.

A la hora de elegir los componentes hemos tenido en cuenta los siguientes aspectos:

- **Rendimiento:** capacidad para ejecutar varios servicios simultáneamente.
- **Consumo energético:** queremos evitar un consumo eléctrico excesivo, ya que el servidor podrá permanecer encendido las 24 horas.
- **Precio:** buscamos aprovechar los componentes disponibles y evitar gastos innecesarios.
- **Tamaño:** necesitamos una caja que permita instalar todos los componentes y realizar futuras ampliaciones.
- **Compatibilidad:** todos los componentes deben ser compatibles entre sí.
- **Ampliación:** queremos disponer de posibilidades para aumentar la memoria RAM y el almacenamiento en el futuro.

## 2. Lista de materiales (BOM)

La siguiente tabla recoge los componentes seleccionados para construir nuestro servidor.

| Componente | Modelo | Cantidad | Precio (€) | Enlace |
|---|---|---:|---:|---|
| Procesador | Intel Core i5-13400F | 1 | 335,00 € | [Ver producto](https://www.pccomponentes.com/procesador-intel-core-i5-13400f-2-5-ghz-4-6-ghz) |
| Placa base | MSI PRO B760M-P DDR4 | 1 | 95,95 € | [Ver producto](https://www.pccomponentes.com/msi-pro-b760m-p-ddr4) |
| RAM | Corsair Vengeance LPX DDR4 3200 MHz (16 GB) | 1 kit | 171,99 € | [Ver producto](https://www.pccomponentes.com/corsair-vengeance-lpx-ddr4-3200-pc4-25600-16gb-2x8gb-cl16-negro) |
| Fuente de alimentación | Corsair CX650 650 W 80 Plus Bronze | 1 | 59,99 € | [Ver producto](https://www.pccomponentes.com/corsair-cx650-650-w-80-plus-bronze) |
| Tarjeta gráfica | ASUS Dual GeForce RTX 3060 OC V2 12 GB | 1 | 459,99 € | [Ver producto](https://www.pccomponentes.com/asus-dual-geforce-rtx-3060-oc-edition-v2-12gb-gddr6) |
| Caja | Tempest Airflow Umbra ARGB ATX | 1 | 53,99 € | [Ver producto](https://www.pccomponentes.com/torre-pc-tempest-airflow-umbra-rgb-atx-negra) |
| Refrigeración | Nfortec Hydrus V2 120 | 1 | 40,99 € | [Ver producto](https://www.pccomponentes.com/nfortec-hydrus-v2-120-blue-kit-de-refrigeracion-liquida) |
| Almacenamiento | Kingston NV3 500 GB SSD NVMe | 1 | 95,99 € | [Ver producto](https://www.pccomponentes.com/disco-duro-kingston-nv3-500gb-ssd-m-2-nvme-2280-pcie-4-0-3d-nand) |
| | | | **TOTAL: 1.313,89 €** | |

*Los precios son orientativos y pueden variar dependiendo de la tienda y la disponibilidad.*
*Para obtener mas detalles de los componentes visitar el siguiente [Documento](https://github.com/XxDEPCOxX/Omninode/blob/main/docs/hardware/COMPONENTES%20SELECCIONADOS.pdf)* 
## 3. Justificación de los componentes seleccionados

### 3.1. Procesador: Intel Core i5-13400F

Hemos seleccionado el Intel Core i5-13400F porque ofrece una capacidad de procesamiento adecuada para ejecutar diferentes servicios simultáneamente.

Dispone de 10 núcleos y 16 hilos, alcanza una frecuencia máxima de 4,6 GHz y cuenta con 20 MB de memoria caché L3.

Estas características nos permitirán ejecutar servicios como MySQL, Moodle, Nextcloud y Minecraft al mismo tiempo, disponiendo de suficiente capacidad de procesamiento.

Su potencia base es de 65 W, aunque puede alcanzar un consumo superior cuando trabaja bajo cargas elevadas.

Debemos tener en cuenta que este modelo no incorpora gráficos integrados, por lo que necesitaremos una tarjeta gráfica dedicada.

![Intel](https://github.com/XxDEPCOxX/Omninode/blob/main/docs/imagenes/Intel%20core%20i5-13400f-Photoroom.png)


### 3.2. Placa base: MSI PRO B760M-P DDR4

Hemos elegido la MSI PRO B760M-P DDR4 porque ofrece compatibilidad con nuestro procesador y dispone de diferentes posibilidades de ampliación.

Cuenta con cuatro ranuras para memoria RAM DDR4, permitiendo instalar hasta 128 GB. También incorpora dos conexiones M.2 PCIe 4.0 y cuatro puertos SATA III, lo que nos permitirá añadir nuevas unidades de almacenamiento.

Otro aspecto importante es su conexión Ethernet de 2,5 GbE, que supera el requisito mínimo de 1 GbE y proporciona una mayor capacidad de conexión a nuestra red local.

Su formato Micro-ATX también facilita la instalación dentro de nuestra caja.

![Placa base](https://github.com/XxDEPCOxX/Omninode/blob/main/docs/imagenes/Placa%20base%20MSI%20PRO%20B760M-P%20DDR4-Photoroom.png)

### 3.3. Memoria RAM: Corsair Vengeance LPX DDR4 3200 MHz (16 GB)

Hemos seleccionado un kit de memoria Corsair Vengeance LPX DDR4 de 16 GB, distribuido en dos módulos de 8 GB.

Esta memoria funciona a 3200 MHz y dispone de una latencia CL16. Además, al utilizar dos módulos, podemos aprovechar la tecnología Dual Channel.

La capacidad seleccionada responde principalmente a una decisión económica, ya que queremos reducir el coste inicial del servidor.

Sin embargo, nuestros requisitos mínimos establecen 32 GB de memoria RAM y la configuración recomendada contempla 64 GB. Por tanto, los 16 GB actuales representan una configuración inicial que tendremos que ampliar.

Nuestra intención es alcanzar los 32 GB como primera mejora y valorar posteriormente los 64 GB si las necesidades del proyecto lo requieren.

![Mamoria](https://github.com/XxDEPCOxX/Omninode/blob/main/docs/imagenes/Memoria%20RAM%20Corsair%20Vengeance%20LPX%20DDR4%203200%20Hz.png)

### 3.4. Fuente de alimentación: Corsair CX650 650 W 80 Plus Bronze

Hemos seleccionado la Corsair CX650 porque proporciona una potencia de 650 W, suficiente para alimentar los componentes de nuestro equipo.

Dispone de certificación 80 Plus Bronze y proporciona hasta 624 W en la línea de +12 V, con una corriente de 52 A.

Hemos elegido esta fuente teniendo especialmente en cuenta la tarjeta gráfica RTX 3060 y la posibilidad de incorporar nuevos dispositivos en el futuro.

Además, al tratarse de un servidor que permanecerá encendido durante muchas horas, consideramos importante disponer de una fuente de alimentación con una eficiencia adecuada.

![Fuente de alimentacion](https://github.com/XxDEPCOxX/Omninode/blob/main/docs/imagenes/Fuente%20de%20alimentaci%C3%B3n%20Corsair%20CX650%20W%2080%20Plus%20Bronze-Photoroom.png)


### 3.5. Tarjeta gráfica: ASUS Dual GeForce RTX 3060 OC V2 (12 GB)

Hemos seleccionado la ASUS Dual GeForce RTX 3060 OC V2 porque dispone de 12 GB de memoria GDDR6 y ofrece compatibilidad con la tecnología NVIDIA NVENC.

Esta tecnología permite realizar tareas de codificación y transcodificación de vídeo mediante aceleración por hardware, reduciendo la carga de trabajo del procesador.

Esto resulta especialmente interesante para nuestro proyecto debido a la instalación de Jellyfin, ya que queremos utilizar el servidor para gestionar y reproducir nuestros propios archivos multimedia.

Además, dispone de 3584 núcleos CUDA y utiliza una interfaz PCI Express 4.0.

Aunque una tarjeta gráfica dedicada no es imprescindible para ejecutar la mayoría de los servicios previstos, en nuestro caso también es necesaria para disponer de salida de vídeo, puesto que el Intel Core i5-13400F no incorpora gráficos integrados.

![Tarjeta grafica](https://github.com/XxDEPCOxX/Omninode/blob/main/docs/imagenes/Tarjera%20grafica%20Asus%20Dual%20Gerforce%20RTX%203060%20OC%2012GB%20GDDR6-Photoroom.png)

### 3.6. Caja: Tempest Airflow Umbra ARGB ATX

Hemos seleccionado la Tempest Airflow Umbra ARGB porque ofrece el espacio necesario para instalar los componentes y dispone de una distribución adecuada para la ventilación.

Es compatible con placas base ATX, Micro-ATX e ITX, por lo que podemos instalar nuestra MSI PRO B760M-P DDR4.

Además, incorpora cuatro ventiladores de 120 mm que ayudan a mantener una circulación de aire dentro de la caja.

También dispone de espacio para instalar hasta dos discos duros de 3,5 pulgadas y dos SSD de 2,5 pulgadas, lo que nos permitirá ampliar el almacenamiento.

Por último, admite tarjetas gráficas de hasta 310 mm, por lo que nuestra RTX 3060 es compatible con sus dimensiones.


![Case](https://github.com/XxDEPCOxX/Omninode/blob/main/docs/imagenes/Caja%20Tempest%20Airflow%20Umbra%20ARGB%20ATX%20Cristal%20Templado%20Negra-Photoroom.png)

### 3.7. Refrigeración: Nfortec Hydrus V2 120

Hemos seleccionado la Nfortec Hydrus V2 120 porque queremos mantener una temperatura adecuada del procesador durante los periodos de funcionamiento prolongados.

Nuestro servidor ejecutará diferentes servicios y podrá permanecer encendido durante muchas horas, por lo que necesitamos una refrigeración que ayude a disipar el calor generado.

Este modelo incorpora un radiador de aluminio de 120 mm, un flujo de aire máximo de 62 CFM y una bomba que alcanza las 2600 RPM.

Antes de realizar el montaje, tendremos que comprobar que incluye el sistema de anclaje compatible con el socket LGA 1700 de nuestro procesador.

![Refrigeración liquida](https://github.com/XxDEPCOxX/Omninode/blob/main/docs/imagenes/Nfortec%20Hydrus%20V2%20120%20Blue%20kit%20de%20Refrigeraci%C3%B3n%20L%C3%ADquida-Photoroom.png)

### 3.8. Almacenamiento: Kingston NV3 500 GB SSD

Hemos seleccionado el Kingston NV3 de 500 GB porque ofrece una capacidad suficiente para instalar inicialmente el sistema operativo, las aplicaciones y los diferentes servicios del servidor.

Se trata de una unidad SSD NVMe con conexión PCIe 4.0 y formato M.2 2280.

Alcanza velocidades de lectura de hasta 5000 MB/s y escritura de hasta 3000 MB/s, lo que permite reducir los tiempos de carga del sistema y mejorar el acceso a las aplicaciones.

Sin embargo, necesitaremos incorporar almacenamiento adicional para guardar fotografías, vídeos, documentos y archivos de los diferentes servicios.

Por este motivo, tenemos previsto añadir un HDD de entre 2 y 4 TB.

![Almacenamiento](https://github.com/XxDEPCOxX/Omninode/blob/main/docs/imagenes/Kingston%20NV3%20500GB%20SSD%20M.2%20NVMe%202280%20PCIe%204.0%203D%20NAND%20-Photoroom.png)

## 4. Comparación con alternativas descartadas

Durante el proceso de selección también estudiamos diferentes componentes que podían cumplir algunas de las necesidades de OmniNode. Sin embargo, finalmente nos decantamos por los modelos seleccionados debido a sus prestaciones y posibilidades de ampliación.

### 4.1. Comparación de procesadores

Una de las alternativas estudiadas fue el Intel Core i3-14100F, que dispone de 4 núcleos y 8 hilos.

| Característica | Intel Core i3-14100F | Intel Core i5-13400F |
|---|---:|---:|
| Núcleos | 4 | 10 |
| Hilos | 8 | 16 |
| Frecuencia máxima | 4,7 GHz | 4,6 GHz |
| Memoria caché L3 | 12 MB | 20 MB |
| Potencia base | 58 W | 65 W |

El Intel Core i3-14100F cumple nuestros requisitos mínimos de procesamiento, pero dispone de menos núcleos e hilos que el i5-13400F.

Por este motivo, seleccionamos el i5-13400F, ya que nos proporciona mayor capacidad para repartir las tareas entre los diferentes servicios que queremos ejecutar simultáneamente.

### 4.2. Comparación de tarjetas gráficas

También estudiamos otras tarjetas gráficas, como la MANLI GeForce GTX 1650 de 4 GB y la ASUS GeForce GT 1030 de 2 GB.

| Característica | GT 1030 | GTX 1650 | RTX 3060 |
|---|---:|---:|---:|
| Memoria gráfica | 2 GB | 4 GB | 12 GB |
| Tipo de memoria | GDDR5 | GDDR6 | GDDR6 |
| Núcleos CUDA | 384 | 896 | 3584 |
| Consumo aproximado | Consultar modelo | 75 W | 170 W |

La GT 1030 y la GTX 1650 son alternativas que pueden reducir el coste de adquisición y el consumo energético.

Sin embargo, la RTX 3060 dispone de más memoria gráfica y mayor capacidad de procesamiento. Además, nos permite aprovechar NVENC para las tareas multimedia de Jellyfin.

Por este motivo, hemos seleccionado la RTX 3060, aunque debemos reconocer que supone un gasto y un consumo energético superiores.

### 4.3. Comparación de fuentes de alimentación

También estudiamos fuentes de alimentación de 450 W, como la Gigabyte P450B y la be quiet! System Power 11.

Estas alternativas ofrecen una potencia inferior a la Corsair CX650.

Teniendo en cuenta que nuestro equipo incorpora una RTX 3060 y que queremos disponer de margen para futuras ampliaciones, hemos seleccionado una fuente de 650 W.

### 4.4. Comparación de almacenamiento

Estudiamos dos posibilidades principales para almacenar los datos del servidor:

| Característica | Kingston NV3 | Seagate SkyHawk |
|---|---|---|
| Tipo | SSD NVMe | HDD |
| Capacidad | 500 GB | 1 TB |
| Interfaz | PCIe 4.0 | SATA III |
| Velocidad indicada | Hasta 5000 MB/s de lectura | Hasta 180 MB/s |
| Uso previsto | Sistema y aplicaciones | Almacenamiento de datos |

Finalmente, hemos seleccionado el Kingston NV3 como unidad principal para el sistema operativo y las aplicaciones debido a sus mayores velocidades de transferencia.

Sin embargo, ambas tecnologías pueden complementarse: utilizaremos el SSD para el sistema y las aplicaciones y un HDD adicional para almacenar nuestros archivos.

## 5. Consumo energético y coste de mantenimiento

Uno de los aspectos importantes de nuestro proyecto es el consumo energético, ya que OmniNode está pensado para funcionar durante muchas horas y posiblemente permanecer encendido las 24 horas del día.

### 5.1. Consumo estimado

Los componentes no consumen siempre la misma cantidad de energía. El consumo depende de las tareas que estén realizando, de la cantidad de servicios activos y de la utilización de la tarjeta gráfica.

Utilizaremos los siguientes escenarios orientativos:

| Escenario | Consumo medio estimado |
|---|---:|
| Reposo o actividad reducida | 60 W |
| Funcionamiento habitual | 100 W |
| Carga elevada | 150 W |

Estos valores son estimaciones de planificación y no mediciones reales del equipo.

### 5.2. Coste eléctrico mensual

Para calcular el coste eléctrico utilizaremos un funcionamiento continuo de 24 horas durante 30 días y un precio hipotético de 0,20 €/kWh.

**Fórmula:**

- Energía consumida (kWh) = Potencia (W) × Horas / 1000.
- Coste eléctrico = Energía consumida (kWh) × Precio del kWh.

| Escenario | Consumo mensual | Coste mensual | Coste anual |
|---|---:|---:|---:|
| 60 W | 43,2 kWh | 8,64 € | 103,68 € |
| 100 W | 72 kWh | 14,40 € | 172,80 € |
| 150 W | 108 kWh | 21,60 € | 259,20 € |

Por tanto, si nuestro servidor mantiene un consumo medio de 100 W durante todo el mes, el coste eléctrico estimado sería de 14,40 € mensuales.

Estos cálculos no incluyen posibles cambios en el precio de la electricidad ni otros conceptos de la factura.

Para conocer el consumo real, tendremos que medir la potencia que recibe el equipo desde el enchufe mediante un medidor de consumo eléctrico.

## 6. Posibilidades de ampliación

Uno de los objetivos de OmniNode es que el servidor pueda crecer conforme vayamos incorporando nuevos servicios.

Por este motivo, hemos seleccionado componentes que permitan realizar diferentes ampliaciones sin tener que sustituir todo el equipo.

| Componente | Configuración actual | Ampliación prevista |
|---|---|---|
| Memoria RAM | 16 GB DDR4 | 32 GB inicialmente y hasta 64 GB |
| Almacenamiento | SSD NVMe de 500 GB | HDD de 2-4 TB |
| Copias de seguridad | Pendiente | Unidad independiente para backups |
| Red | Ethernet 2,5 GbE | Aprovechar una infraestructura compatible |
| Servicios | Instalación inicial | Incorporar nuevos servicios mediante contenedores |

Estas ampliaciones nos permitirán aumentar la capacidad de almacenamiento, mejorar el rendimiento y disponer de más recursos para ejecutar nuevos servicios.

## 7. Compatibilidad y comprobaciones antes del montaje

Antes de realizar el montaje definitivo, debemos comprobar que todos los componentes son compatibles entre sí.

Los principales aspectos que debemos verificar son:

- Que el procesador Intel Core i5-13400F sea compatible con el socket LGA 1700 de la placa base.
- Que la memoria RAM DDR4 funcione correctamente con la placa base.
- Que la caja admita el formato Micro-ATX de nuestra placa base.
- Que la tarjeta gráfica RTX 3060 tenga espacio suficiente dentro de la caja.
- Que la fuente de alimentación disponga de los conectores necesarios.
- Que la refrigeración líquida incluya el anclaje LGA 1700.
- Que el radiador de 120 mm pueda instalarse correctamente en la caja.
- Que las unidades de almacenamiento sean compatibles con las conexiones M.2 y SATA disponibles.

También tendremos que comprobar que la ventilación sea adecuada para mantener temperaturas estables durante el funcionamiento prolongado del servidor.

## 8. Conclusión

Después de analizar las necesidades de OmniNode y comparar diferentes componentes, hemos seleccionado una configuración basada en un Intel Core i5-13400F, 16 GB de memoria RAM, una RTX 3060 de 12 GB y almacenamiento SSD NVMe de 500 GB.

Esta configuración nos proporciona una base para comenzar a desarrollar el proyecto y ejecutar diferentes servicios locales.

Hemos priorizado disponer de suficiente capacidad de procesamiento, una conexión de red de 2,5 GbE y una tarjeta gráfica que permita aprovechar la aceleración de vídeo de Jellyfin.

Sin embargo, también somos conscientes de algunas limitaciones de nuestra configuración actual. La principal es la memoria RAM, ya que disponemos de 16 GB frente a los 32 GB que establecimos como requisito mínimo. También necesitamos incorporar almacenamiento adicional para nuestros archivos y copias de seguridad.

En cuanto al presupuesto, el coste de los componentes seleccionados asciende a **1.313,89 €**, sin incluir todavía el almacenamiento adicional ni los elementos necesarios para realizar las copias de seguridad.

Finalmente, consideramos que esta configuración representa el punto de partida de OmniNode. Nuestra intención es aprovechar el hardware seleccionado, controlar el consumo energético y realizar ampliaciones progresivas conforme aumenten las necesidades del proyecto.

## 9. Fotografías del montaje

En este apartado incluiremos fotografías del proceso de montaje del servidor para documentar visualmente las diferentes fases de construcción.

Las imágenes se almacenarán dentro de la carpeta `docs/img/` del repositorio de GitHub.

### 9.1. Componentes antes del montaje

![Componentes del servidor](../img/componentes.jpg)

### 9.2. Instalación de los componentes

![Proceso de montaje](../img/montaje.jpg)

### 9.3. Equipo terminado

![Servidor OmniNode terminado](../img/servidor-final.jpg)

### 9.4. Interior del servidor

![Interior del servidor](../img/interior.jpg)
