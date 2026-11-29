# Kontia — backend

API de **Kontia**, un SaaS de punto de venta y ERP multiempresa para pequeñas y medianas
empresas colombianas: ventas y cotizaciones, inventario con kárdex, compras, clientes y
proveedores, contabilidad (asientos, centros de costo, estados financieros), nómina y
facturación electrónica ante la DIAN a través del proveedor Factus.

**Stack:** Java 21 · Spring Boot · Spring Cloud Gateway · JPA + MySQL · Gradle · Docker ·
arquitectura limpia (dominio → casos de uso → adaptadores), verificada con ArchUnit.

Frontend: [kontia-frontend](https://github.com/JosephParedesk/kontia-frontend).

## Arquitectura

El sistema nació como microservicios y está migrando a un **monolito modular**. Las dos
formas conviven en este repo:

```
gateway/                  Spring Cloud Gateway: rutas, empresa activa y permisos por rol
monolito-modular/         todos los módulos en un solo proceso (forma actual)
  app/                      arranque y pruebas de arquitectura (ArchUnit)
  auth/ empresa-service/ subscription-service/
  inventario/ categoria/ proveedor/ cliente-service/
  compra/ venta-service/ contabilidad-service/ nomina/ facturacion-service/
auth/ inventario/ …        los mismos módulos como microservicios (forma anterior)
```

Cada módulo separa `domain` (modelos, *gateways* como puertos, casos de uso) de
`infraestructure` (JPA, clientes HTTP, Factus, controladores REST). Cuando un módulo necesita
a otro lo hace a través de un puerto del dominio, así que pasar de una llamada HTTP entre
servicios a una llamada en proceso no toca la lógica de negocio. El detalle de la migración
está en [`MIGRACION-MONOLITO-MODULAR.md`](MIGRACION-MONOLITO-MODULAR.md).

## Correr

Con Docker (MySQL nuevo y vacío, no toca ninguna base real):

```bash
cp .env.example .env   # y completa los valores
docker compose up --build
```

El gateway queda en `http://localhost:8090` y el monolito en `http://localhost:9000`.

Pruebas:

```bash
cd monolito-modular && ./gradlew test
```

`AppApplicationTests` levanta el contexto completo y necesita un MySQL accesible con las
variables `DB_USERNAME` / `DB_PASSWORD`; el resto de las pruebas no tocan la base.
