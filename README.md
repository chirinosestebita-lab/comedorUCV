# Comedor UCV

Aplicación web estática para el control del servicio del Comedor UCV.

## Publicar con GitHub Pages

1. Abre **Settings → Pages** en este repositorio.
2. En **Build and deployment**, elige **Deploy from a branch**.
3. Selecciona la rama **main** y la carpeta **/(root)**.
4. Pulsa **Save** y espera a que GitHub termine la publicación.

La página quedará disponible en:

https://chirinosestebita-lab.github.io/comedorUCV/

## Uso

- Abre `index.html` desde un navegador moderno o usa la URL publicada.
- La primera persona que abra la app configura la cuenta de propietario y crea su PIN.
- No hay PIN predeterminado.
- Registra personas, entradas, bandejas, salidas, inventario, comandas, mensajes y rangos desde la interfaz.
- Haz exportaciones de respaldo con regularidad.

## Importante sobre los datos

Esta versión estática guarda los registros en el almacenamiento del navegador (IndexedDB y, como respaldo, localStorage). Los datos **no se sincronizan entre distintos dispositivos o navegadores**. GitHub Pages aloja los archivos, pero no proporciona una base de datos compartida ni autenticación de servidor. Para uso institucional multiusuario desde varios dispositivos, hace falta conectar un backend centralizado y proteger los endpoints antes de introducir datos reales.

## Privacidad y despliegue

El repositorio es público y el código fuente puede ser consultado por cualquiera. No publiques datos personales reales ni respaldos con información de estudiantes en el repositorio.
