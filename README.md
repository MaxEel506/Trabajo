# API GraphQL con MongoDB Atlas

## Requisitos

- Node.js 22.18 o posterior.
- Un clúster de MongoDB Atlas y un usuario de base de datos.

## Configuración

1. Instala las dependencias:

   ```sh
   npm install
   ```

2. Crea tu archivo local de variables de entorno:

   ```powershell
   Copy-Item .env.example .env
   ```

3. Edita `.env` y reemplaza los valores de ejemplo. En `MONGODB_URI`, cambia el marcador por la contraseña del usuario de Atlas, codificando caracteres especiales de URL (por ejemplo, `@` como `%40`). No compartas ni subas `.env`.

   `JWT_SECRET` debe ser aleatorio y tener al menos 32 caracteres. Puedes generar uno con:

   ```sh
   node -e "console.log(require('node:crypto').randomBytes(48).toString('hex'))"
   ```

   Elige también el correo, nombre de usuario y contraseña del administrador. La contraseña inicial debe tener al menos 12 caracteres.

4. Si necesitas el administrador inicial de la primera fase, créalo (si ya existe, el comando lo conserva) y arranca el servidor:

   ```sh
   npm run seed:admin
   npm run dev
   ```

   El servidor GraphQL queda en `http://localhost:4000/`.

## Pruebas de registro e inicio de sesión

Abre `http://localhost:4000/` en el navegador para usar Apollo Sandbox.

1. Comprueba que una contraseña corta se rechaza como `BAD_USER_INPUT`:

   ```graphql
   mutation {
     register(email: "alguien@example.com", password: "12345") {
       token
       user { email role }
     }
   }
   ```

2. Registra una cuenta con una dirección de correo nueva y una contraseña de al menos seis caracteres:

   ```graphql
   mutation {
     register(email: "alguien@example.com", password: "ClaveSegura123") {
       token
       user { username email role }
     }
   }
   ```

   Si omites `username`, se obtiene de la parte anterior a `@` del correo. La respuesta incluye el token y `role: "USER"`.

3. Prueba primero una contraseña incorrecta y luego la correcta:

   ```graphql
   mutation {
     login(email: "alguien@example.com", password: "incorrecta") {
       token
       user { email role }
     }
   }
   ```

   La respuesta incorrecta incluye el código `UNAUTHENTICATED`. Para el inicio exitoso, repite la operación con la contraseña usada al registrarte.

Cada intento de `login` guarda en la colección `AccessLog` su estado (`FAILED` o `SUCCESS`), mensaje, correo, fecha y dirección IP. No se guardan contraseñas ni tokens. La colección se crea automáticamente con el primer intento de inicio de sesión.

Puedes comprobar el proyecto con `npm test` y `npm run check`.

## Fase 3: perfil y roles

Usa el token obtenido al registrar/iniciar sesión con una cuenta normal. En Apollo Sandbox abre **Headers** y agrega:

```json
{
  "Authorization": "Bearer PEGA_AQUI_TU_TOKEN"
}
```

Reemplaza `PEGA_AQUI_TU_TOKEN` por el token real, sin comillas adicionales alrededor de `Bearer ...`.

1. Consulta tu sesión y perfil:

   ```graphql
   query {
     me {
       username
       email
       role
       profile { firstName lastName phone }
     }
   }
   ```

2. Actualiza el apellido o el teléfono:

   ```graphql
   mutation {
     updateMyProfile(lastName: "Lopez", phone: "555-0101") {
       username
       profile { firstName lastName phone }
     }
   }
   ```

3. Vuelve a ejecutar `me` para comprobar los cambios. Con el mismo token de usuario normal, ejecuta:

   ```graphql
   query {
     users { username email role }
   }
   ```

   Debe responder `FORBIDDEN` con `Admin access required.`. Solo una cuenta con rol de administrador puede consultar la lista.

En Atlas, limita **Network Access** a tu IP cuando sea posible. `0.0.0.0/0` permite conexiones desde cualquier dirección y no debería dejarse habilitado sin una necesidad específica.

## Fase 4: privilegios de administrador y borrado lógico

Arranca el servidor y abre Apollo Sandbox. Primero inicia sesión con el correo y la contraseña de administrador configurados en `.env`:

```graphql
mutation {
  login(email: "ADMIN_EMAIL", password: "ADMIN_PASSWORD") {
    token
    user { role }
  }
}
```

Copia ese token en **Headers** como `Authorization: Bearer TOKEN`. Con el token de administrador, lista las cuentas normales y copia el `id` de la cuenta que vas a desactivar:

```graphql
query {
  users { id username email role isActive deletedAt }
}
```

Desactiva esa cuenta usando su id:

```graphql
mutation {
  deactivateUser(userId: "ID_DEL_USUARIO") {
    id
    username
    isActive
    deletedAt
  }
}
```

La respuesta debe mostrar `isActive: false` y una fecha en `deletedAt`. El usuario no se elimina de MongoDB.

Después cambia **Headers** al token anterior del usuario desactivado y ejecuta:

```graphql
query {
  me { username email role }
}
```

Debe responder con el código `UNAUTHENTICATED`. Para comprobar también el bloqueo del inicio de sesión, ejecuta `login` con el correo y la contraseña correctos de esa cuenta; debe responder `FORBIDDEN` y `User account is deactivated.`.

La desactivación solo está permitida con el token de administrador. El estado activo se comprueba en la base de datos al consultar `me`, por lo que un token antiguo deja de servir inmediatamente después de la desactivación.
