# Antivirus Básico


Antivirus simple hecho en Python con interfaz gráfica (Tkinter) y funcionalidad de cuarentena. Permite escanear carpetas, detectar archivos sospechosos, excluir archivos o carpetas y trabajar en modo “juego” para no interferir con el uso de la PC.


---


## Características


- Escaneo de archivos en carpetas seleccionadas y directorios comunes.
- Detección de virus por hash conocido.
- Detección de archivos sospechosos por extensión (`.exe`, `.bat`, `.scr`, `.js`).
- Modo juego para minimizar interrupciones.
- Inicio automático al encender la PC.
- Cuarentena para archivos infectados.
- Interfaz gráfica con temas claro y oscuro.
- Exclusiones personalizables.
- Notificaciones de detección en tiempo real.


---


## Instalación


1. Descarga el archivo `AntivirusBasico.exe`.
2. Ejecuta el `.exe`.  
   - **Nota:** El programa creará automáticamente las carpetas y archivos necesarios:  
     - Carpeta de cuarentena: `C:/Antivirus_Quarantine`  
     - Archivo de configuración: `config.json`  
     - Archivo de exclusiones: `exclusions.txt`
3. La aplicación se abrirá con su interfaz gráfica.  


---


## Configuración


- **Inicio automático:** Activa esta opción para que el antivirus se inicie automáticamente al encender la PC.
- **Modo juego automático:** El antivirus reducirá notificaciones y cambios visuales si estás jugando.
- **Modo juego ON:** Cambia temporalmente el tema de la interfaz para modo oscuro minimalista.
- **Temas:** Cambia entre modo claro y oscuro.
- **Exclusiones:** Agrega archivos o carpetas que no quieras que sean escaneados.
- **Cuarentena:** Mueve archivos infectados a la carpeta de cuarentena.


---


## Uso


1. Selecciona la carpeta a escanear o usa las carpetas predeterminadas.
2. Haz clic en **Iniciar Escaneo**.
3. Los archivos detectados aparecerán en la lista inferior.
4. Puedes **Eliminar**, **Restaurar** o **Mover a Cuarentena** los archivos seleccionados.
5. Cambia los temas y modos desde la barra lateral para personalizar la experiencia.


---


## Notas de Seguridad


- La aplicación solo detecta archivos basados en **hashes conocidos** y extensiones sospechosas. No reemplaza un antivirus profesional.
- Algunos archivos pueden ser marcados como sospechosos aunque sean seguros.
- Si se marca un archivo legítimo como virus, puedes restaurarlo desde la cuarentena.


---


## Contribuciones


Si deseas contribuir al proyecto:


1. Haz un fork del repositorio.
2. Crea una nueva rama para tus cambios.
3. Realiza un pull request describiendo tus mejoras.


---


## Licencia


Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo `LICENSE` para más detalles.