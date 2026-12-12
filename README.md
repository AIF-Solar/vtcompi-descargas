# VTCompi — descargas

Aquí sólo están los **paquetes** de VTCompi, tu asistente VTC, para que el
programa pueda buscar e instalar sus versiones nuevas, y el catálogo de sus
extensiones. El código no está en este repositorio.

La versión más reciente está siempre en [Releases → la última](../../releases/latest);
todas, en [Releases](../../releases).

**El programa**

| Paquete | Para |
|---|---|
| `VTCompi-Setup.exe` | **Windows 10/11: el instalador** (programa y mantenimiento, con sus accesos en el menú Inicio) |
| `VTCompi-Windows.zip` | Windows, sin instalar: el programa |
| `VTCompi-mantenimiento-Windows.zip` | Windows, sin instalar: copias, restauración y credenciales |
| `VTCompi-macOS-AppleSilicon.zip` | **Mac con chip Apple** (M1 en adelante) |
| `VTCompi-mantenimiento-macOS-AppleSilicon.zip` | Mac con chip Apple: el mantenimiento |
| `VTCompi-X.Y.Z-macOS-intel.zip` | Mac con Intel |
| `VTCompi-mantenimiento-X.Y.Z-macOS-intel.zip` | Mac con Intel: el mantenimiento |

**El servidor**, para una oficina con varios puestos

| Paquete | Para |
|---|---|
| `VTCompi-Servidor-Setup.exe` | **Windows 10/11: el instalador del servidor** (como servicio de Windows, en Docker o los dos) |
| `VTCompi-Servidor-Docker.tar.gz` | La imagen de Docker del servidor, para un NAS o un equipo con Linux |
| `VTCompi-Servidor-Docker-compose.yaml` | La configuración para arrancar esa imagen |

Y en cada versión, `sha256.txt`: la huella de cada paquete, para comprobarlo.

Las versiones marcadas como *pre-release* son pruebas: se pueden descargar,
pero el programa no se actualiza a ellas.

En `extensiones/` y `conectores/` está lo que lee el programa para su gestor
de extensiones y para los arreglos de los conectores de las plataformas.

Hace falta una licencia para usarlo.
