# Arbol BST Empresarial en C++

## Datos del proyecto
- Asignatura: Estructura de Datos
- Tema: Arboles en C++
- Tipo: Trabajo Individual

## Objetivo
Implementar un Arbol Binario de Busqueda (BST) en C++ para organizar empleados de una empresa utilizando un codigo numerico como clave, permitiendo inserciones, busquedas y recorridos eficientes.

## Integrante
- Nombre: [Tu Nombre Completo]

## Funcionalidades
| Funcionalidad | Estado |
|---------------|--------|
| Insertar empleados | SI |
| Buscar empleados por codigo | SI |
| Mostrar raiz del arbol | SI |
| Recorrido inorden | SI |
| Recorrido preorden | SI |
| Recorrido postorden | SI |
| Calcular altura del arbol | SI |
| Mostrar nodos hoja | SI |

## Datos de prueba insertados
| Codigo | Nombre | Cargo |
|--------|--------|-------|
| 50 | Empresa UTA | Raiz |
| 30 | Gerente Ventas | Nodo interno |
| 70 | Gerente Finanzas | Nodo interno |
| 20 | Emp 1 | Hoja |
| 40 | Emp 2 | Hoja |
| 60 | Emp 3 | Hoja |
| 80 | Emp 4 | Hoja |

## Capturas de ejecucion

1. <a href="Capturas/Captura1_menu.PNG" target="_blank">Menu principal</a>
2. <a href="Capturas/Captura2_insersion.PNG" target="_blank">Insercion de empleados</a>
3. <a href="Capturas/Captura2_busqueda.PNG" target="_blank">Busqueda de empleado</a>
4. <a href="Capturas/Captura3_raiz.PNG" target="_blank">Mostrar raiz</a>
5. <a href="Capturas/Captura4_inorden.PNG" target="_blank">Recorrido Inorden</a>
6. <a href="Capturas/Captura5_preorden.PNG" target="_blank">Recorrido Preorden</a>
7. <a href="Capturas/Captura6_postorden.PNG" target="_blank">Recorrido Postorden</a>
8. <a href="Capturas/Captura7_altura.PNG" target="_blank">Altura del arbol</a>
9. <a href="Capturas/Captura8_hojas.PNG" target="_blank">Nodos hoja</a>

## Conceptos clave
| Concepto | Explicacion | Ejemplo en el arbol |
|----------|-------------|---------------------|
| Raiz | Primer nodo del arbol | Codigo 50 - Empresa UTA |
| Nodo interno | Nodo con al menos un hijo | Codigos 30 y 70 |
| Hoja | Nodo sin hijos | Codigos 20, 40, 60, 80 |
| Nivel | Distancia desde la raiz | Raiz nivel 0, hijos nivel 1 |
| Altura | Maximo numero de niveles | Altura = 3 |

## Como compilar y ejecutar

### Compilar:
```bash
g++ src/Nodo.cpp src/ArbolBST.cpp src/main.cpp -o arbol
