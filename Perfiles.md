# Perfiles

Los perfiles (o instancias) permiten mantener diferentes versiones de Minecraft, configuraciones, mods y mundos completamente separados.

## Crear, editar y eliminar perfiles
1. **Crear:** Abre la sección de perfiles en MineLaunch y crea una nueva instancia eligiendo nombre y versión.
2. **Editar:** Modifica los parámetros de la instancia (versión, memoria RAM, ruta de Java, carpeta de juego).
3. **Eliminar:** Antes de borrar un perfil, respalda tus mundos y archivos de configuración.

> [!WARNING]
> **Pendiente de verificar en el código:** Confirmar los nombres exactos de los botones, pestañas y el archivo JSON/INI donde MineLaunch guarda los perfiles.

## Carpetas independientes y copias de seguridad
Usar carpetas independientes por perfil evita conflictos entre mods de distintas versiones.
* **Qué respaldar:** Las carpetas `saves/`, `config/`, `mods/` y `options.txt` dentro del directorio de cada perfil.

## Migración de perfiles
Para migrar una instancia desde otro launcher (como el oficial, Prism o Modrinth):
1. Crea un perfil nuevo en MineLaunch con la misma versión de Minecraft y el mismo Mod Loader.
2. Copia el contenido de `mods/`, `config/`, `resourcepacks/`, `shaderpacks/` y `saves/` a la carpeta del nuevo perfil.

## Artículos relacionados
* [[Versiones de Minecraft|Versiones-de-Minecraft]]
* [[Mapas|Mapas]]