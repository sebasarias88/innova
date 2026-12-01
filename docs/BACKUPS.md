# Respaldos de la base de datos

Supabase Free no tiene respaldos descargables. Cada lunes a las 3:17 a. m. (hora Colombia),
el workflow `.github/workflows/db-backup.yml` hace un `pg_dump` de la base, lo cifra con
AES-256 y lo guarda en un repositorio privado aparte. Se conservan las últimas 26 semanas.

Incluye: productos, opciones, categorías, pedidos, citas, pagos, configuración, visitas,
usuarios del panel (con su doble factor) y la lista de imágenes. **No incluye los archivos
de las imágenes** (están en Storage/R2).

## Configuración (una sola vez)

1. Crear un repositorio **privado** vacío, por ejemplo `innova-db-backups`, con un README.
2. Crear un token *fine-grained* en GitHub → Settings → Developer settings → Personal access
   tokens → Fine-grained: acceso **solo** a `innova-db-backups`, permiso **Contents: Read and write**.
   Vencimiento máximo y anotar la fecha para renovarlo.
3. En Supabase → Connect → **Session pooler**: copiar la cadena de conexión (IPv4; la conexión
   directa es solo IPv6 y GitHub no la soporta) y reemplazar `[YOUR-PASSWORD]` por la contraseña
   de la base de datos.
4. Generar una frase secreta larga (por ejemplo `openssl rand -base64 48`) y **guardarla en un
   gestor de contraseñas**: sin ella los respaldos no se pueden abrir.
5. En el repo de la web → Settings → Secrets and variables → Actions → New repository secret:
   `SUPABASE_DB_URL`, `BACKUP_PASSPHRASE`, `BACKUP_REPO` (`usuario/innova-db-backups`) y
   `BACKUP_REPO_TOKEN`.
6. Probar: Actions → *Weekly database backup* → **Run workflow**. Debe aparecer un archivo en
   `dumps/` del repo de respaldos.

## Restaurar

```bash
# 1. Descifrar (pide la frase secreta)
gpg --decrypt innova-AAAA-MM-DD.dump.gpg > innova.dump

# 2. Ver qué contiene, sin tocar nada
pg_restore --list innova.dump | head

# 3. Restaurar en una base NUEVA o de pruebas (nunca directo sobre producción sin revisar)
pg_restore --no-owner --no-privileges --dbname "postgresql://...base-nueva..." innova.dump
```

Para recuperar solo una tabla: `pg_restore --data-only --table=products ...`.
