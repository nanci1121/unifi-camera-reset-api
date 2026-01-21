# Resetear Cámaras UniFi Protect - API y Web

Esta aplicación permite reiniciar cámaras UniFi Protect de forma masiva o individual mediante una API y una interfaz web protegida por contraseña. Incluye registro de accesos en una base de datos PostgreSQL.

## Características
- Interfaz web protegida por login (contraseña configurable por variable de entorno)
- Registro de todos los accesos (IP, navegador, host, éxito/fallo, fecha)
- Backend en Python (Flask)
- Ejecución de script Python para reinicio de cámaras UniFi Protect
- Base de datos PostgreSQL para registro de accesos
- Despliegue sencillo con Docker y Docker Compose

## Requisitos
- Docker y Docker Compose instalados
- (Opcional) pgAdmin para administración de la base de datos

## Instalación y despliegue

1. **Clona el repositorio o copia los archivos en tu servidor**

2. **Configura el archivo `.env` en la raíz del proyecto:**

Copia el archivo `.env.example` a `.env` y completa con tus credenciales:

```bash
cp .env.example .env
```

Edita el archivo `.env` con tus valores:

```env
UFP_ADDRESS=your_unifi_protect_ip
UFP_PORT=443
UFP_USERNAME=your_username
UFP_PASSWORD=your_password
UFP_SSL_VERIFY=False
WEB_PASSWORD=your_web_password
```

3. **(Opcional) Modifica el puerto de PostgreSQL si ya tienes uno local:**

En `docker-compose.yml`:
```
    ports:
      - "5433:5432"
```

4. **Levanta los servicios con Docker Compose:**

```sh
docker-compose up --build -d
```

5. **Accede a la web:**

Abre tu navegador en `http://<IP_DEL_SERVIDOR>:5000` (ejemplo: `http://192.168.1.100:5000`)

Si accedes desde el mismo servidor, usa: [http://localhost:5000](http://localhost:5000)

6. **Login:**

Introduce la contraseña definida en `WEB_PASSWORD`.

7. **Reinicia cámaras desde la web o vía API:**

- Web: botón en la página principal
- API: POST a `/ejecutar-unifi-script`

8. **Consulta los accesos:**

Conéctate a la base de datos PostgreSQL (puerto 5433, usuario y contraseña `postgres`, base de datos `mydatabase`) y consulta la tabla `accesos`.

## Estructura del proyecto

```
mi_api_unifi/
├── app/
│   ├── main.py
│   ├── resetearCamarasUnifi.py
│   ├── templates/
│   │   ├── index.html
│   │   └── login.html
│   └── static/
│       ├── style.css
│       └── app.js
├── requirements.txt
├── DockerFile
├── docker-compose.yml
├── .env
└── README.md
```

## Notas
- El nombre del PC cliente no se puede obtener directamente por HTTP estándar, solo la IP, navegador y host.
- Puedes personalizar el login, los estilos y la lógica según tus necesidades.
- Para producción, usa HTTPS y cambia la clave secreta de Flask.

## Licencia
MIT
