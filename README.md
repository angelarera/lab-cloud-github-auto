# Laboratorio Cloud - Github Pages manual

Configuramos la ruta relativa en vite.config.ts con base: './'

Cambiamos el BrowserRouter del app.router.tsx por HashRouter, para que Github Pages pueda manejar de forma correcta las rutas relativas

Instalamos la librería gh-pages

Añadimos al package.json el comando "deploy" para usar gh-pages. El comando nos crea la rama gh-pages y nos deja el contenido del dist en ella

Creamos la carpeta .github/workflows con las GitHub actions en un archivo yml

Creamos una clave SSH

Configuramos la parte pública de nuestra clave SSH en los settings de nuestro repositorio de Github, dándole permisos de escritura para que se permita hacer el push con nuestras GitHub Actions.

La parte privada de nuestra clave SSH la configuramos en nuestras GitHub Actions, y la añadimos también en los settings de nuestro repositorio, en Actions secrets and variables.
