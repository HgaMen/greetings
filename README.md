# Saludos en Go

Este pauite proporciona una forma simple de obtener saludos personalizados en Go.

## Instalación

Ejecuta el siguiente comando para instalar el paquete:

```bach
go get -u github.com/HgaMen/greetings
```

## Uso

Aquí tienes en ejemplo de cómo utilizar el paquete en tu código:

```go
package main

import (
    "fmt"
    "github.com/HgaMen/greetings"
)

func main() {
    message, err := greetings.Hello("Héctor")

    if err != nil {
        fmt.Println("Ocurrió un error:", err)
        return
    }

    fmt.Println(message)
}
```

Este ejemplo impirta el paquete github.com/HgaMen/gretings y llama a la función Hello para obtener un
saludo personalizado. Si ocurre un error, se imprime un mensaje de error.
