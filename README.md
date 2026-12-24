# Taller en clase — POO en Python

Actividad práctica de clase enfocada en **Programación Orientada a Objetos (POO)** en Python: clases, parámetros obligatorios y opcionales, herencia, `super()`, sobrescritura de `__str__` y comprobación con `isinstance`.  
No es una librería ni un proyecto en producción: es un repositorio de aprendizaje y práctica académica.

---

## Requisitos

- **Python 3.8 o superior** (no usa dependencias externas).
- No requiere instalar paquetes (`pip`) ni configurar variables de entorno.

## Cómo ejecutar

Desde la carpeta raíz del repositorio:

```bash
python taller_en_clase.py
```

En Windows, si `python` no funciona, usa `py taller_en_clase.py`.

El script no solicita entrada por teclado (`input`) y muestra en consola las instancias creadas y las verificaciones de herencia.

---

## Contenido del repositorio

| Archivo | Qué hace | Entrada (`input`) | Estado |
|---|---|---:|---|
| `taller_en_clase.py` | Define la clase padre `Articulo` (3 instancias), la clase hija `Electronico` (2 instancias) y verifica la herencia con `isinstance` | No | Funcional (con detalles menores)* |

### Conceptos aplicados en `taller_en_clase.py`

- **Clase padre (`Articulo`):** parámetros obligatorios (`nombre`, `precio`), parámetros opcionales (`marca="Genérica"`, `disponible=True`), *type hints*, *docstring* y método `__str__`.
- **Clase hija (`Electronico`):** hereda de `Articulo` usando `super().__init__()`, añade `garantia_meses` y `voltaje`, y sobrescribe `__str__`.
- **Verificación de tipos:** comprueba que una instancia de `Electronico` también es instancia de `Articulo` mediante `isinstance`.

---

## *Detalles conocidos (por ser ejercicio de clase)

El script se conserva tal como fue entregado en clase. Estos son los detalles menores a tener en cuenta:

- **Sin `if __name__ == "__main__":`:** si se importa el archivo desde otro módulo, crea las instancias y ejecuta los `print` automáticamente.
- **Sin validación de valores:** no restringe valores negativos en `precio`, `garantia_meses` o `voltaje`.
- **Formateo repetido en `__str__`:** `Electronico.__str__` reescribe el encabezado base en lugar de reutilizar `super().__str__()`.
- **Sin pruebas automatizadas:** al ser una actividad puntual de consola, no incluye suite de tests ni CI.
