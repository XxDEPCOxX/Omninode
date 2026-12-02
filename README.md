# Omninode

> Servidor físico y económico que ofrece diversos servicios de forma remota.

Proyecto de **CFGM** (Proyecto I+D) desarrollado por **Diego David Perez Conde** y **Saul Ramirez Meran**.

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-yellow)
![Licencia](https://img.shields.io/badge/licencia-MIT-blue)

## Índice

1. [Descripción](#descripción)
2. [Objetivos](#objetivos)
3. [Servicios](#servicios)
4. [Hardware](#hardware)
5. [Arquitectura](#arquitectura)
6. [Instalación](#instalación)
7. [Estructura del repositorio](#estructura-del-repositorio)
8. [Planificación](#planificación)
9. [Equipo](#equipo)
10. [Documentación adicional](#documentación-adicional)
11. [Licencia](#licencia)

## Descripción

OmniNode es un servidor físico de bajo coste que centraliza distintos servicios accesibles de forma remota, como alternativa propia a depender de servicios en la nube.

El proyecto busca ofrecer una solución que permita almacenar archivos, gestionar contraseñas, alojar páginas web, administrar bases de datos y disponer de servicios multimedia y educativos desde un único equipo. Está dirigido principalmente a usuarios particulares y pequeños entornos que quieran disponer de sus propios servicios sin depender completamente de plataformas externas. De esta manera, se pretende conseguir un mayor control sobre los datos personales, reducir la dependencia de suscripciones de terceros y aprender a administrar una infraestructura de servidor propia.

## Objetivos

- **Objetivo general:** Diseñar, montar y configurar un servidor local de bajo coste capaz de ejecutar diferentes servicios simultáneamente, ofreciendo una alternativa propia a los servicios comerciales en la nube.

- **Objetivos específicos:**
  - Mantener el presupuesto del proyecto por debajo de los 500 € siempre que sea posible, aprovechando componentes disponibles y buscando alternativas económicas.
  - Instalar y configurar los servicios principales previstos: Nextcloud, MySQL, Vaultwarden, Jellyfin, Moodle, Minecraft Server, Pi-hole y otros.
  - Implementar Docker para facilitar la instalación, administración y mantenimiento de los diferentes servicios.
  - Configurar un sistema de acceso remoto seguro mediante VPN y SSH.
  - Permitir el almacenamiento, la gestión y el acceso a archivos desde diferentes dispositivos.
  - Implementar un sistema de copias de seguridad para proteger la información almacenada.
  - Supervisar el rendimiento del servidor y el consumo de sus recursos.
  - Optimizar el consumo energético y aprovechar al máximo los componentes del equipo.
  - Aplicar los conocimientos adquiridos durante el ciclo formativo de Sistemas Microinformáticos y Redes (SMX).
  - Documentar todo el proceso de montaje, instalación, configuración y puesta en funcionamiento del servidor.

## Servicios

| Servicio | Descripción | Estado |
|---|---|---|
| **MySQL** | Sistema de gestión de bases de datos relacionales que permitirá almacenar, organizar y administrar información. | Pendiente |
| **Apache / Nginx** | Servidor web que permitirá alojar páginas web y proporcionar acceso a ellas desde la red local o Internet. | Pendiente |
| **VPN** | Servicio que permitirá establecer conexiones seguras con nuestra red local desde fuera de casa. | Pendiente |
| **SSH** | Protocolo que permitirá administrar y controlar remotamente el servidor mediante una terminal. | Pendiente |
| **Nextcloud** | Plataforma de almacenamiento en la nube privada que permitirá guardar, organizar, sincronizar y compartir archivos, fotografías y vídeos. | Pendiente |
| **Vaultwarden** | Gestor de contraseñas que permitirá almacenar y administrar credenciales de forma centralizada y segura. | Pendiente |
| **Monitoring** | Sistema de monitorización que permitirá supervisar el rendimiento del servidor, el consumo de recursos y el estado de los servicios. | Pendiente |
| **Docker** | Plataforma de contenedores que permitirá instalar, ejecutar y administrar los diferentes servicios de forma independiente. | Pendiente |
| **Moodle** | Plataforma de aprendizaje virtual que permitirá crear cursos, gestionar usuarios y compartir materiales educativos. | Pendiente |
| **Jellyfin** | Servidor multimedia que permitirá organizar y reproducir películas, series, música y otros contenidos multimedia. | Pendiente |
| **Minecraft Server** | Servidor de Minecraft que permitirá crear un mundo multijugador privado para jugar con otros usuarios. | Pendiente |
| **Pi-hole** | Servicio de filtrado DNS que permitirá bloquear dominios asociados a publicidad y otros contenidos no deseados en la red local. | Pendiente |
| **Restic** | Herramienta de copias de seguridad que permitirá proteger los datos del servidor y facilitar su recuperación en caso de pérdida. | Pendiente |

## Hardware

Ver el detalle y la lista de materiales en [`docs/hardware.md`](docs/hardware.md).

| Componente | Modelo | Cantidad |
|---|---|---:|
| Procesador | Intel Core i5-13400F | 335,00 € |
| Placa base | MSI PRO B760M-P DDR4 | 95,95 € |
| RAM | Corsair Vengeance LPX DDR4 3200 MHz (16 GB) | 171,99 € |
| Fuente de alimentación | Corsair CX650 650 W 80 Plus Bronze | 59,99 € |
| Tarjeta gráfica | ASUS Dual GeForce RTX 3060 OC V2 12 GB | 459,99 € |
| Caja | Tempest Airflow Umbra ARGB ATX | 53,99 € |
| Refrigeración | Nfortec Hydrus V2 120 | 40,99 € |
| Almacenamiento | Kingston NV3 500 GB SSD NVMe | 95,99 € |

## Arquitectura

> **[POR COMPLETAR]** Añadir un diagrama de red y de servicios en `docs/img/` y enlazarlo aquí:
>
> `![Arquitectura](docs/img/arquitectura.png)`

## Instalación

Guía completa en [`docs/instalacion.md`](docs/instalacion.md).

```bash
git clone https://github.com/XxDEPCOxX/Omninode.git
cd Omninode
cp .env.example .env   # editar con vuestros valores
# ... resto de pasos en docs/instalacion.md
```

## Estructura del repositorio

```
Omninode/
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── docs/
│   ├── hardware.md
│   ├── instalacion.md
│   ├── seguridad.md
│   ├── roadmap.md
│   └── img/
├── config/
│   └── docker-compose.yml
└── scripts/
```

## Planificación

La gestión del proyecto se lleva en [Notion](https://zippy-bait-12e.notion.site/3f8aaea69fe480b9a4f7dfefc866bfc9?v=3ffaaea69fe480c59039000cda2cba41).

| Fase | Estado | Fechas |
|---|---|---|
| Propuesta de proyecto | Hecho | 21/09/2026 – 27/09/2026 |
| Definición del proyecto | Hecho | 28/09/2026 – 11/10/2026 |
| Planificación y gestión | En proceso | desde 13/10/2026 |
| Desarrollo del proyecto | Sin empezar | - |
| Memoria | En proceso | - |

Más detalle en [`docs/roadmap.md`](docs/roadmap.md).

## Equipo

| Nombre | Rol |
|---|---|
| Diego David Perez Conde | **[POR COMPLETAR]** |
| Saul Ramirez Meran | **[POR COMPLETAR]** |

## Documentación adicional

- [Hardware y lista de materiales](docs/hardware.md)
- [Instalación y configuración](docs/instalacion.md)
- [Seguridad](docs/seguridad.md)
- [Roadmap](docs/roadmap.md)

## Licencia

Distribuido bajo licencia MIT. Consulta el archivo [`LICENSE`](LICENSE).
