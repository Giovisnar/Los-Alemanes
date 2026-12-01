# Los-Alemanes
Proyecto del juego de terror basado en la alemania de 1920/30

UE 5.8

## Tabla de Integrantes y Funcionalidades (Equipo)

## Integrantes y Aportaciones

| Integrante | Usuario de GitHub | Rama de trabajo | Aportaciones principales en el prototipo | Ubicación en el repositorio (`Los_alemanes/Content/`) |
| :--- | :--- | :--- | :--- | :--- |
| **Gio** | `@Giovisnar` | `feature/gio-demo` | • Blueprints base de interacción XR: sistema de lectura de notas, recolección de objetos clave, linterna y zona de escape.<br>• Interfaz espacial (UI en mundo) para lectura de texto.<br>• Configuración del enemigo (`BP_Kobold`), lógica de persecución, audios ambientales/efectos e integración final de ramas. | • `XRFramework/Blueprints/` (`BP_Nota`, `BP_ObjetoClave`, `BP_ZonaEscape`, `BP_Linterna`, `BP_Kobold`)<br>• `XRFramework/UI/` (`WBP_NotaTexto`)<br>• `Audio/` |
| **Ingrid** |  | `rama_Ingrid_mounstruo` | • Modelado/integración del monstruo principal, asignación de materiales y configuración de movimiento/animación. | • `Content/` *(ajustar subcarpeta exacta del monstruo y materiales)* |
| **Suheily** | `nueva_rama_suheily` | • Implementación del sistema de punto de guardado (*checkpoint*) y lógica de reaparición (*respawn*) del jugador tras ser atrapado. | • `Content/` *(ajustar subcarpeta exacta del checkpoint)* |
| **Freddy** | `freddy_rama_demo` | • Diseño/ambientación del escenario y elementos del nivel dentro de la demo XR. | • `XRFramework/Levels/L_XRTemplate.umap` *(y carpetas de props/escenario)* |
---

## Controles del Nivel (Meta Quest 3)
* **Movimiento / Desplazamiento:** Teletransporte con el joystick del control derecho.
* **Rotación de Vista:** Giro fluido / libre con el joystick del control izquierdo.
* **Interactuar / Agarrar Objetos:** Botón lateral del control (*Grip / Grab*).

---

## Cómo Probar el Nivel
1. Clonar el repositorio y abrir el proyecto en **Unreal Engine** (compatible con VR Template).
2. Conectar el Meta Quest 3 en modo Link o compilar la aplicación para Android (Quest).
3. Abrir el mapa principal ubicado en `Content/XRFramework/Levels/L_XRTemplate.umap`.
4. Ejecutar en **VR Preview** o compilar directo al visor.

## GDD enlace
https://pointy-guan-f6d.notion.site/GDD-Monster-Regelwerk-VR-Terror-4df6615f9b584bceb7dd2da494e7fe0c
