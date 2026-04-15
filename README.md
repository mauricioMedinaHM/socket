# Practica Socket - Java
**Autor:** Mauricio Medina

Proyecto de practica sobre comunicacion mediante **Sockets TCP** en Java.
Implementa un esquema **cliente-servidor** donde ambos se comunican a modo de chat,
y el servidor resuelve comandos enviados por el cliente.

---

## Estructura del proyecto

```
SocketMauricioMedina/
└── src/
    ├── Servidor.java   <- Escucha conexiones y procesa comandos
    └── Cliente.java    <- Se conecta y envia mensajes al servidor
```

---

## Como funciona un Socket en Java (teoria rapida)

Un **Socket** es un canal de comunicacion bidireccional entre dos programas a traves de la red (o en la misma maquina).

```
CLIENTE                          SERVIDOR
  |                                  |
  |   new Socket("localhost", 6789)  |   new ServerSocket(6789)
  |--------------------------------->|   serverSocket.accept()  <- espera aqui
  |         conexion establecida     |
  |                                  |
  |   salida.println("mensaje")  --->|   entrada.readLine()
  |   entrada.readLine()         <---|   salida.println("respuesta")
  |                                  |
  |   salida.println("SALIR")    --->|   cierra el hilo del cliente
  |         conexion cerrada         |
```

Las clases clave de Java que se usan:

| Clase | Donde se usa | Para que sirve |
|---|---|---|
| `ServerSocket` | Servidor | Abre un puerto y espera conexiones entrantes |
| `Socket` | Ambos | Representa la conexion entre cliente y servidor |
| `PrintWriter` | Ambos | Envia texto por el socket (como escribir en un archivo) |
| `BufferedReader` | Ambos | Lee texto del socket linea por linea |
| `Thread` | Servidor y Cliente | Permite atender multiples clientes / leer y escribir a la vez |

---

## Comandos disponibles

Una vez conectado, el cliente puede enviar estos comandos al servidor:

### `RESOLVER "expresion"`
Resuelve una expresion matematica. Soporta `+`, `-`, `*`, `/` y parentesis.

```
[TU] > RESOLVER "45*23/54+234"
[SERVIDOR] Resultado de [45*23/54+234] = 253.16666666666666

[TU] > RESOLVER "(10+5)*2"
[SERVIDOR] Resultado de [(10+5)*2] = 30
```

### `CONTAR "texto"`
Cuenta las palabras, vocales y consonantes del texto.

```
[TU] > CONTAR "Hola como estas hoy en dia"
[SERVIDOR] Texto: "Hola como estas hoy en dia"
[SERVIDOR]   -> Palabras:     6
[SERVIDOR]   -> Vocales:      10
[SERVIDOR]   -> Consonantes:  11
```

### `PROVINCIAS`
Devuelve la lista de las 24 provincias de Argentina.

```
[TU] > PROVINCIAS
[SERVIDOR] Provincias de Argentina (24 en total):
[SERVIDOR]    1. Buenos Aires
[SERVIDOR]    2. Catamarca
...
```

### `SALIR`
Cierra la conexion del cliente con el servidor.

```
[TU] > SALIR
[SERVIDOR] Hasta luego! Conexion cerrada correctamente.
```

---

## Como ejecutarlo

> Siempre hay que iniciar el **Servidor primero**, y luego el **Cliente**.

### En NetBeans
1. Click derecho sobre `Servidor.java` → **Run File**
2. Abrir otra terminal o ventana de output
3. Click derecho sobre `Cliente.java` → **Run File**

### Desde la terminal (compilando a mano)
```bash
# Compilar
javac Servidor.java
javac Cliente.java

# Terminal 1: iniciar servidor
java Servidor

# Terminal 2: iniciar cliente
java Cliente
```

---

## Explicacion del codigo

### Servidor.java — partes importantes

```java
// 1. Abre el puerto y queda esperando conexiones
ServerSocket serverSocket = new ServerSocket(PUERTO);
Socket socketCliente = serverSocket.accept(); // se bloquea hasta que llegue alguien

// 2. Por cada cliente que llega, crea un nuevo hilo para atenderlo
//    Asi puede atender a varios clientes al mismo tiempo
new Thread(() -> manejarCliente(socketCliente)).start();

// 3. Dentro del hilo: lee mensajes del cliente en un bucle
while ((mensajeRecibido = entrada.readLine()) != null) {
    System.out.println("[LOG] " + mensajeRecibido); // log en consola
    String respuesta = procesarComando(mensajeRecibido);
    salida.println(respuesta);                       // responde al cliente
}
```

### Cliente.java — partes importantes

```java
// 1. Se conecta al servidor
Socket socket = new Socket(HOST, PUERTO);

// 2. Lanza un hilo separado solo para LEER respuestas del servidor
//    Sin este hilo, el cliente quedaria bloqueado esperando respuesta
//    y no podria escribir al mismo tiempo
Thread hiloLector = new Thread(() -> {
    while ((linea = entrada.readLine()) != null) {
        System.out.println("[SERVIDOR] " + linea);
    }
});
hiloLector.setDaemon(true); // el hilo muere cuando termina el programa principal
hiloLector.start();

// 3. El hilo principal se encarga de leer lo que escribe el usuario y enviarlo
do {
    input = scanner.nextLine();
    salida.println(input);          // envia al servidor
} while (!input.equalsIgnoreCase("SALIR"));
```

### Evaluador de expresiones matematicas (en Servidor.java)

El metodo `evaluar()` resuelve expresiones sin librerias externas.
Usa una tecnica llamada **analizador descendente recursivo**:

```
"45*23/54+234"
      |
      v
parseExpresion()          <- maneja + y -
  └── parseTerm()         <- maneja * y /
        └── parseFactor() <- maneja numeros, parentesis y signo
```

Cada nivel de la jerarquia tiene mayor precedencia que el anterior,
lo que garantiza que `*` y `/` se resuelvan antes que `+` y `-`.

---

## Flujo completo de una sesion

```
SERVIDOR arranca             CLIENTE arranca
    |                             |
    | ServerSocket(6789)          |
    | accept() <- espera...       |
    |                             | new Socket("localhost", 6789)
    |<====== CONEXION TCP ========|
    |                             |
    | envia mensaje bienvenida -->|
    |                             | muestra bienvenida
    |                             | usuario escribe: RESOLVER "2+2"
    |<--- "RESOLVER "2+2"" -------|
    | [LOG] RESOLVER "2+2"        |
    | evalua: 2+2 = 4             |
    |--- "Resultado = 4" -------->|
    |                             | muestra: [SERVIDOR] Resultado = 4
    |                             |
    |                             | usuario escribe: SALIR
    |<--- "SALIR" ----------------|
    | [LOG] SALIR                 |
    | cierra hilo del cliente     |
    |--- "Hasta luego!" --------->|
    |                             | programa termina
    | vuelve a accept()           |
    | (espera otro cliente)       |
```

---

## Conceptos clave para el parcial

- **Puerto**: numero que identifica a que programa va dirigido el mensaje (como un numero de apartamento). El servidor "escucha" en un puerto fijo, el cliente se conecta a ese puerto.
- **TCP**: protocolo que garantiza que los mensajes lleguen completos y en orden.
- **`accept()`**: metodo bloqueante — el servidor se queda esperando hasta que llegue un cliente.
- **Streams**: los sockets usan flujos de entrada/salida (`InputStream`/`OutputStream`), igual que cuando lees o escribis un archivo.
- **Hilos (`Thread`)**: permiten que el servidor atienda varios clientes al mismo tiempo, y que el cliente pueda leer y escribir de forma concurrente.
