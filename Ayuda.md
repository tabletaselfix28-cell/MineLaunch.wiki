# Ayuda y Preguntas Frecuentes (FAQ)

Encuentra respuestas rápidas, soluciones a problemas comunes y cómo reportar errores en **MineLaunch**.

## Preguntas frecuentes (FAQ)

### ¿Dónde está el código fuente oficial?
Todo el código fuente y las actualizaciones están en el repositorio de GitHub:
https://github.com/tabletaselfix28-cell/MineLaunch

### ¿Qué versión de Java necesito?
Depende de la versión de Minecraft que quieras jugar:
| Versión de Minecraft | Java requerido |
| :--- | :--- |
| `1.20.5` o superior | **Java 21** |
| `1.17` – `1.20.4` | **Java 17** |
| `1.16.5` o inferior | **Java 8** |

### ¿Cómo respaldo mis mundos y perfiles?
Copia las carpetas `saves/`, `config/`, `mods/` y el archivo `options.txt` de la carpeta de tu perfil a un lugar seguro antes de actualizar o eliminar una instancia.

### ¿Puedo usar mods de Fabric en Forge (o al revés)?
No. Cada Mod Loader es independiente. Asegúrate de que el mod que descargues coincida exactamente con tu **Mod Loader** y tu **versión de Minecraft**.

---

## Errores conocidos y soluciones rápidas

| Problema | Solución recomendada |
| :--- | :--- |
| **El juego se cierra al iniciar (Crash)** | Revisa `logs/latest.log` en la carpeta del perfil. Casi siempre se debe a un mod incompatible o a una dependencia faltante (por ejemplo, `Fabric API`). |
| **Error de versión de Java** | Comprueba que la ruta al ejecutable de Java sea de 64 bits y coincida con la tabla superior. |
| **Falta memoria RAM / tirones** | Aumenta la RAM asignada en la configuración del perfil (recomendado 4 GB–6 GB para modpacks, sin asignar toda la RAM de tu PC). |

---

## Cómo reportar un bug

Si encuentras un error que no aparece aquí, abre un nuevo Issue en [GitHub Issues](https://github.com/tabletaselfix28-cell/MineLaunch/issues) e incluye:

1. **Sistema operativo:** (ej. Windows 10/11 64-bit).
2. **Versión de MineLaunch** y **versión de Java** que estás usando.
3. **Versión de Minecraft y Mod Loader** (si aplica).
4. **Pasos exactos** para reproducir el problema.
5. **Registro de error (`latest.log`)** o captura de pantalla del mensaje.

## Artículos relacionados
* [[Home]]
* [[Instalación|Instalacion]]
* [[Desarrollo|Desarrollo]]