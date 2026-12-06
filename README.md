# Catálogo local de documentos

Aplicación demostrativa con frontend Nginx y API Flask, administrada mediante Docker Compose.

## Requisitos
- Docker Desktop con Docker Compose
- Git (opcional para clonar/versionar)
- Navegador web

## Ejecutar
1. Copie `.env.example` a `.env` si desea definir variables localmente. El `.env` real no se versiona.
2. En la raíz del proyecto, ejecute:

   ```bash
   docker compose config
   docker compose up --build -d
   ```

3. Abra <http://localhost:8080>.

## Validación
```bash
docker compose ps
docker compose logs api frontend
curl http://localhost:8080/health
curl http://localhost:8080/api/documentos
```

La API no se publica directamente en el host; las peticiones del navegador pasan por Nginx. En la red interna, Nginx resuelve la API mediante el nombre `api`.

## Detener
```bash
docker compose down
```

## Pruebas unitarias de API
```bash
docker compose exec api python -m unittest discover -s tests
```
