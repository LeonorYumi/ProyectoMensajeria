# Taller: Mensajería en Tiempo Real con Socket.io

Aplicación de mensajería en tiempo real desarrollada con **Node.js + Socket.io**, que permite registrar usuarios, visualizar conexiones activas, y enviar mensajes globales y privados.

---

## Descripción

El proyecto consiste en una app web que permite:

- Registrar nombre de usuario al conectarse
- Ver la IP y Socket ID de cada usuario conectado
- Actualizar la tabla de usuarios conectados en tiempo real
- Enviar mensajes globales (broadcast a todos)
- Enviar mensajes privados a un usuario específico

> Los usuarios se almacenan en memoria (sin base de datos).

---

## Tecnologías Utilizadas

| Capa | Tecnología |
|------|-----------|
| Backend | Node.js + Express + Socket.io |
| Frontend | HTML + CSS + JavaScript |

---

## Estructura del Proyecto

```
proyecto-mensajeria/
├── server.js
├── package.json
└── public/
    └── index.html
```

---

## Instalación y Uso

### 1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/proyecto-mensajeria.git
cd proyecto-mensajeria
```

### 2. Instalar dependencias

```bash
npm install
```

### 3. Iniciar el servidor

```bash
node server.js
```

### 4. Abrir en el navegador

```
http://localhost:3000
```

---

## Dependencias

```json
{
  "dependencies": {
    "express": "^4.x",
    "socket.io": "^4.x"
  }
}
```

Instalar con:

```bash
npm install express socket.io
```

---

## Eventos Socket.io

### Servidor → Cliente

| Evento | Descripción |
|--------|-------------|
| `usuarios_actualizados` | Envía la lista actualizada de usuarios conectados |
| `mensaje_global` | Transmite un mensaje a todos los clientes |
| `mensaje_privado` | Envía un mensaje a un socket específico |

### Cliente → Servidor

| Evento | Descripción |
|--------|-------------|
| `registrar_usuario` | Registra el nombre del usuario con su socket y IP |
| `enviar_global` | Emite un mensaje a todos los conectados |
| `enviar_privado` | Emite un mensaje a un usuario en particular |

---

## Funcionalidades Principales

### Tabla de usuarios conectados
Muestra en tiempo real el nombre, IP y Socket ID de cada usuario activo. Se actualiza automáticamente al conectarse o desconectarse alguien.

### Mensajes globales
Cualquier usuario puede enviar un mensaje visible para todos los conectados.

### Mensajes privados
Seleccionando un usuario de la tabla, se puede enviar un mensaje que solo él recibirá.

---
### Capturas de la ejecucion

## Prueba 1: Registro

- Pestaña 1: Registro de Juan

<img width="644" height="437" alt="image" src="https://github.com/user-attachments/assets/f2c1e1fc-a11d-4a7b-9b2d-cb34d93b07dc" />


- Pestaña 2: Registro de Maria

<img width="959" height="479" alt="image" src="https://github.com/user-attachments/assets/dfd03a4e-5612-4460-889e-33de458544c1" />


- Pestaña 3: Registro de Pedro

<img width="959" height="478" alt="image" src="https://github.com/user-attachments/assets/90170286-b869-4176-a462-2066de0d8bb1" />


## Prueba 2: Mensaje Global

- Desde Juan escribe “Hola a todos”.
  
<img width="642" height="442" alt="image" src="https://github.com/user-attachments/assets/629ad7b7-5849-4218-86b3-0d89a178f323" />


- Todos deben recibir el mensaje.

<img width="959" height="478" alt="image" src="https://github.com/user-attachments/assets/de69793e-0031-4601-9cba-2bca73bd538b" />

<img width="959" height="478" alt="image" src="https://github.com/user-attachments/assets/f246327c-7e53-42d8-9f24-47f2904453b1" />

  
## Preuba 3: Mensaje privado

- Desde Juan selecciona a Pedro.
  
  <img width="638" height="437" alt="image" src="https://github.com/user-attachments/assets/6fb38da2-9ca4-417d-a81c-8299c1779806" />

- Escribe “Hola Pedro”.

<img width="644" height="436" alt="image" src="https://github.com/user-attachments/assets/a48dd500-7bdb-436f-9780-5f76190b8ed0" />

<img width="636" height="261" alt="image" src="https://github.com/user-attachments/assets/4f4b170c-be9d-4846-b1c5-2be237f5a213" />

- Solo Pedro debe recibirlo.

<img width="959" height="476" alt="image" src="https://github.com/user-attachments/assets/29c64c76-9c6c-4566-b583-49a6b0fb33e3" />

<img width="959" height="476" alt="image" src="https://github.com/user-attachments/assets/f5def1b7-ed6f-4263-bab6-b1ce155d5256" />

### Discucion
## ¿Es mejor enviar un mensaje privado por IP o por Socket ID?

Para el envío de mensajes privados, resulta más eficaz y preciso utilizar el Socket ID en lugar de la dirección IP. La dirección IP no es un identificador fiable debido a que múltiples dispositivos pueden compartir la misma IP, además de que las IPs suelen ser dinámicas. Por el contrario, el Socket ID representa un identificador único generado por el servidor para cada conexión activa, permitiendo una comunicación dirigida y segura hacia un usuario en específico.

## Autores

- Concepcion Arequipa
- Camila Bueno
- Leonor Yumi

---

