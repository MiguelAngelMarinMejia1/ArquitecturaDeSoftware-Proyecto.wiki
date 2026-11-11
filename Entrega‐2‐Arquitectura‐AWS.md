# Entrega 2: Arquitectura en AWS, Microservicios e Integraciones

En la Entrega 2 el monolito de Django pasó a ser un sistema híbrido. Una parte de la
funcionalidad se movió a microservicios Flask con el **Strangler Pattern**. Nginx es el
único punto de entrada (**API Gateway**), y todo el sistema corre en contenedores Docker
sobre una instancia **EC2 de AWS Academy**.

- **Sitio web:** http://3.209.8.117
- **API pública:** http://3.209.8.117/api/v1/rooms/

## Diagrama de arquitectura

```mermaid
(pegar aquí el diagrama)
```

## 1. Infraestructura (AWS + Docker)

| Elemento | Detalle |
|---|---|
| Nube | AWS Academy, EC2 con Amazon Linux 2023 e IP elástica `3.209.8.117` |
| Orquestación | Docker Compose con 9 contenedores en una red interna |
| Puerto público | Solo el 80 (Nginx). PostgreSQL, Redis y los servicios Flask no están expuestos |
| Servidor WSGI | Django y los Flask corren con **gunicorn**, no con el servidor de desarrollo |
| Configuración | `DEBUG=False`; los secretos, `ALLOWED_HOSTS` y `CSRF_TRUSTED_ORIGINS` se leen de `.env`, que no se sube al repositorio |
| Estáticos | `collectstatic` agrupa CSS, JS y fotos al construir la imagen, y **WhiteNoise** los sirve comprimidos y con caché. Nginx sirve `/media/` |

Para desplegar: `git clone`, crear `.env` a partir de `.env.example` y ejecutar `docker compose up -d --build`.

## 2. Strangler Pattern: microservicios Flask

| Microservicio | Puerto | Ruta | Datos | Qué reemplaza en Django |
|---|---|---|---|---|
| `catalog_service` | 5001 | `/api/v1/rooms/`, `/api/v1/rooms/available/` | Lee `hotelmdj` con un rol de solo lectura | Catálogo y disponibilidad |
| `payment_service` | 5002 | `/api/v2/pagos/` | Base propia `payments` | Pasarela de pago simulada |
| `notification_service` | 5003 | `/api/v2/notificaciones/` | Base propia `notifications` | Notificador por consola o correo |
| `pricing_service` | 5000 | `/api/v2/cotizacion/` | Sin base de datos | Cálculo de tarifas e IVA |

Las URLs de `/api/v1/rooms/` eran de Django y hoy las responde Flask **con el mismo contrato
JSON**. Los clientes no notaron el cambio, que es la idea central del Strangler Pattern.
Django llama a pagos, notificaciones y catálogo **a través de Nginx**, con adapters HTTP.
Los `POST` internos exigen la cabecera `X-Internal-Token`.

## 3. Nginx como API Gateway

| Ruta | Destino |
|---|---|
| `/api/v1/rooms/...` | Flask catálogo (con CORS de solo lectura para el equipo aliado) |
| `/api/v2/pagos/` · `/api/v2/notificaciones/` · `/api/v2/cotizacion/` | Flask correspondiente |
| `/api/v1/...` (resto) | Django (crear y consultar reservas, reportes) |
| `/media/` | Nginx, directo desde el volumen |
| `/` (web, admin, i18n) | Django |

## 4. Integraciones (Patrón Adapter)

- **Servicio que exponemos:** `GET /api/v1/rooms/?page=1&page_size=12` devuelve en JSON las
  habitaciones y su tipo: cama sencilla, doble, dos camas dobles y king, con precio,
  capacidad e imágenes.
- **Servicio del equipo aliado: MeetU2.** `ExperiencesClient` (`reservation/infra/experiences.py`)
  consume `/api/v1/integracion/experiencias-publicas/` y las muestra en `/experiencias/`.
- **API de terceros: API-Colombia.** `TourismClient` (`reservation/infra/tourism.py`) consume
  `/api/v1/TouristicAttraction` y lo muestra en `/lugares/`.

Cada adapter traduce el JSON externo a objetos internos propios (dataclasses). Así las vistas
no dependen del formato del proveedor (**inversión de dependencias**). Si la API externa
falla, la página muestra un mensaje y el resto del sitio sigue funcionando.

## 5. Comunicación asíncrona (Redis + Celery)

- **Notificaciones:** al confirmar una reserva, Django publica la tarea en Redis y responde de
  inmediato. El worker de Celery la entrega al microservicio de notificaciones y reintenta
  con espera exponencial si el servicio está caído.
- **Reportes:** `POST /api/v1/reports/occupancy/` encola el reporte de ocupación y responde
  202 con un `task_id`, que se consulta en `GET /api/v1/reports/<task_id>/`.

## 6. Usabilidad e internacionalización (i18n)

- Sitio bilingüe **español / inglés** con `gettext`: `LocaleMiddleware`, la ruta
  `/i18n/setlang/` y el selector ES/EN en el encabezado.
- Plantillas con `{% translate %}` y `{% blocktranslate %}`, con plurales. El código Python
  usa `gettext` y `gettext_lazy` en modelos, excepciones, servicios y API.
- El catálogo `locale/en/LC_MESSAGES/django.po` tiene 314 mensajes traducidos y está
  compilado en `django.mo`.
- Nueva identidad visual: logo, paleta verde y latón, tipografías Cormorant Garamond y
  Manrope, un solo llamado a la acción en la portada, formularios con validación visible,
  foco accesible y diseño adaptable a móvil.

## 7. Tecnologías

Python 3.11 · Django 5.2 · DRF · Flask 3.1 · gunicorn · Nginx 1.30 · PostgreSQL 17 ·
Redis 8 · Celery 5.7 · WhiteNoise · Docker Compose · AWS EC2


<img width="1174" height="743" alt="image" src="https://github.com/user-attachments/assets/3ec4a707-85ef-4859-9f27-6e6768eec5a7" />
