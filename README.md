# dust-mod

Fork personalizado de [bootandy/dust](https://github.com/bootandy/dust) compilado en Rust para Windows, con filtros rápidos y paleta semáforo.

## Flags personalizados
- `-H`, `--heavy`: Filtra elementos >= 50 MB ordenados de mayor a menor.
- `-K`, `--no-dev`: Excluye carpetas pesadas de compilación y dependencias (`target`, `node_modules`, `.git`, `dist`, `build`).
- `-O`, `--top`: Lista los 15 archivos individuales más pesados ordenados de mayor a menor.

## Interfaz visual
- **Barras geométricas:** Caracteres de bloque (`■`, `▪`, `▫`, `·`).
- **Paleta semáforo:** >= 50% rojo, 20%-49% amarillo, < 20% cian.

## Ejemplos
```powershell
dust -H C:\Users\Alex\proyectos
dust -K C:\Users\Alex\proyectos
dust -O C:\Users\Alex\proyectos
```
