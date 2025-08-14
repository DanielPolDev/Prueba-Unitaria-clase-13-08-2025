# PRUEBA CON UNITTEST PARA PYTHON 3.12.3


## Creacion del entorno virtual
```
#creacion del entorno virtual
python -m venv venv
#Activar el entorno
venv/scripts/activate
```


## No es necesario instalar nada 
```
#debido a que Unittest viene con python al instalarlo.
```

## Crear archivo con las dependencias
```
pip freeze > requirements.txt
```

## Crear archivo __init__.py
```
#Es un archivo vacio.
```

## Crear archivo calculos.py
```
def sumar(a,b):
    return a+b 


def dividir(a,b):
    if b==0:
        raise ZeroDivisionError("no se puede dividir por 0")
    return a//b 
```
## Crear archivo test_calculos.py
```
import unittest
from app.calculos import sumar, dividir

class TestCalculos(unittest.TestCase):
    
    def setUp(self):
        self.a = 10
        self.b = 5

    def test_sumar_devuelve_resultado_correcto(self):
        
        a, b = self.a, self.b
        
        resultado = sumar(a, b)
        
        self.assertEqual(resultado, 15)

    def test_dividir_devuelve_resultado_correcto(self):
        resultado = dividir(10, 2)
        self.assertAlmostEqual(resultado, 5.0)

    def test_dividir_por_cero_lanza_excepcion(self):
        with self.assertRaises(ZeroDivisionError):
            dividir(5, 0)

if __name__ == "__main__":
    unittest.main()

```

## Ejecutar test_calculos.py
```
python -m unittest discover -s tests -v

```