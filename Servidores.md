# Servidores

Documentación para crear, configurar y administrar servidores de Minecraft desde MineLaunch.

## Tipos de servidor
* **Vanilla:** Servidor oficial de Mojang sin soporte de plugins ni mods.
* **Paper:** Servidor de alto rendimiento compatible con plugins de Bukkit/Spigot/Paper.

## Configuración esencial

### 1. Memoria RAM y Java
Asigna memoria con las banderas `-Xms` (mínima) y `-Xmx` (máxima). Ejemplo para 4 GB:
```bash
java -Xms2G -Xmx4G -jar server.jar nogui