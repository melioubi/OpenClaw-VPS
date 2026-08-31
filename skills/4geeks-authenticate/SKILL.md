---
name: 4geeks-authenticate
description: "Valida que el token de 4Geeks funciona consultando el perfil del estudiante."
user-invocable: true
---

# 4Geeks - Autenticar

Skill para validar autenticacion de estudiante en 4Geeks.

## Variables requeridas
- TOKEN_4GEEKS
- BREATHECODE_API_URL (ejemplo sugerido: https://breathecode.herokuapp.com)

## Responsabilidad unica
- Solo verifica autenticacion y sesion activa.

## Endpoint
- GET /v1/admissions/user/me

## Workflow
1. Construir URL: ${BREATHECODE_API_URL}/v1/admissions/user/me
2. Enviar request con header Authorization: Token ${TOKEN_4GEEKS}
3. Si status es 200: confirmar autenticacion valida y devolver id, email, first_name, last_name.
4. Si status es 401/403: informar token invalido o expirado.
5. No modificar recursos ni ejecutar acciones externas.

## Salida esperada
- Estado de autenticacion.
- Datos basicos de identidad del usuario.
- Recomendacion en caso de error de token.
