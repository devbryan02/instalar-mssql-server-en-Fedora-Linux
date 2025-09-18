# Guía: Instalación y Configuración de SQL Server en Fedora Linux

Esta guía te ayudará a instalar y configurar SQL Server en tu máquina con Fedora.  
Sigue los pasos al pie de la letra para que todo funcione sin problemas.

---

## Paso 1: Instalar SQL Server

Primero, añade el repositorio de Microsoft a tu sistema y luego instala el paquete de **SQL Server 2022**, que es la versión más reciente.

```bash
# Añade el repositorio de Microsoft SQL Server 2022
sudo curl -o /etc/yum.repos.d/mssql-server-2022.repo https://packages.microsoft.com/config/rhel/9/mssql-server-2022.repo

# Instala el paquete de SQL Server
sudo dnf install mssql-server
```

---

## Paso 2: Configurar la instancia de SQL Server

Después de instalar el motor de la base de datos, ejecuta el script de configuración para establecer la contraseña del usuario **SA** y seleccionar la edición que quieres usar.

```bash
sudo /opt/mssql/bin/mssql-conf setup
```

Cuando ejecutes el comando, el script te hará varias preguntas:

- Acepta la licencia escribiendo **yes**.  
- Elige una edición. Para desarrollo, la opción **2 (Developer)** es gratuita y perfecta para practicar.  
- Define una contraseña robusta para el usuario **SA**.  
  - Debe tener al menos 8 caracteres.  
  - Combinar mayúsculas, minúsculas, números y símbolos.  

---

## Paso 3: Instalar las herramientas de línea de comandos

Para poder interactuar con SQL Server desde la terminal, necesitas las herramientas **sqlcmd** y **bcp**.

```bash
# Añade el repositorio de las herramientas
sudo curl -o /etc/yum.repos.d/mssql-tools.repo https://packages.microsoft.com/config/rhel/9/prod.repo

# Instala las herramientas y sus dependencias
sudo dnf install mssql-tools unixODBC-devel

# Añade la ruta de las herramientas a tu variable PATH
echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.bashrc
source ~/.bashrc
```

---

## Paso 4: Conectar y administrar con DataGrip

Aunque **sqlcmd** es funcional, un cliente gráfico como **DataGrip** te dará una experiencia mucho más fluida y visual.

1. Abre **DataGrip**.  
2. Haz clic en el botón **+** en la parte superior izquierda y selecciona:  
   `Data Source > Microsoft SQL Server`.  
3. Ingresa los detalles de la conexión:  
   - **Host**: `localhost`  
   - **User**: `SA`  
   - **Password**: La contraseña que definiste en el paso 2.  
4. DataGrip te pedirá descargar el driver. Confirma la descarga.  
5. Haz clic en **Test Connection** para verificar que todo esté bien.  
6. Si la prueba es exitosa, haz clic en **OK** para conectar.  

---
¡Listo! Ya tienes **SQL Server** instalado, configurado y conectado a un cliente gráfico profesional.
