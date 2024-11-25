# Trabajo Consulta

## Higher Order Functions
**Objetivos:**
- Aplicar los conocimientos sobre funciones de orden superior.
- Enviar una función como parámetro.

***

**Descripción:**

Uno de los métodos de integración numérica se denomina como Simpson 1/3 que se utiliza para aproximar una integral. Ese método estable lo siguiente:

![Captura de Pantalla 2024-11-19 a la(s) 15 44 23](https://github.com/user-attachments/assets/3a4fe501-e38e-4126-a454-9d15a26b53bb)

En donde:
![Captura de Pantalla 2024-11-19 a la(s) 15 53 17](https://github.com/user-attachments/assets/175648c3-72b3-4f43-afc8-d7496340ba86) corresponde a:
![Captura de Pantalla 2024-11-19 a la(s) 15 55 37](https://github.com/user-attachments/assets/a4e9b128-7f33-409d-8a1c-c9ba4787293d)

--**Ejemplo**:

![Captura de Pantalla 2024-11-19 a la(s) 16 00 43](https://github.com/user-attachments/assets/b3ea1bfd-dded-4562-a41b-fa22b861923d)

***

### 1. Crear una función con nombre (integración) que use el método de Simpson para calcular el valor aproximado de cualquier función. 

Se recomienda analizar lo siguiente:
1. El tipo de dato que devolverá la función integración.

La funcion devuelve un real

2. ¿Cuáles son los parámetros que recibe la función?.

Recibe una funcion y dos reales 

```scala
def integracion (funcion: Double => Double, a: Double, b: Double): Double = {
  val x1:Double = (a + b) / 2
  val f1:Double = a
  val f2:Double = b
  ((b-a) * (funcion(f1) + 4 * funcion(x1) + funcion(f2)))/6
}
```

***

### 2. Aproxima el valor de las siguientes integrales definidas usando la función integracion creada en el paso 1

![Captura de Pantalla 2024-11-19 a la(s) 16 28 46](https://github.com/user-attachments/assets/20bea6eb-cebf-43a1-ae03-5eae4a9b17cf)

```scala
val resultado: Double = integracion((x: Double) => -Math.pow(x, 2) + 8*x - 12, 3, 5)
``` 
```scala 
val resultado: Double = 7.333333333333333 
```

![Captura de Pantalla 2024-11-19 a la(s) 16 30 55](https://github.com/user-attachments/assets/d6ea46f5-b6a0-42d3-bb3c-5987245be1de)

```scala
val resultado2: Double = integracion((x: Double) => 3*Math.pow(x, 2) , 0, 2)
```
```scala
val resultado2: Double = 8.0
```
![Captura de Pantalla 2024-11-19 a la(s) 16 31 47](https://github.com/user-attachments/assets/a46ab2a4-a5ad-4256-86d3-c5cbbf8c3ed2)

```scala
val resultado3: Double = integracion((x: Double) => x + 2*Math.pow(x, 2) - Math.pow(x, 3) + 5*Math.pow(x, 4) , -1, 1)
```
```scala
val resultado3: Double = 4.666666666666667
```
![Captura de Pantalla 2024-11-19 a la(s) 16 32 04](https://github.com/user-attachments/assets/2ab4e82d-ac3d-4161-ba20-1e5fa961d1fe)

```scala
val resultado4: Double = integracion((x: Double) => (2*x + 1)/(Math.pow(x, 2) + x), 1, 2)
```
```scala
val resultado4: Double = 1.0999999999999999
```
![Captura de Pantalla 2024-11-19 a la(s) 16 32 17](https://github.com/user-attachments/assets/2eb1fb1e-240b-489a-a332-be6ad92712f5)

```scala
val resultado5: Double = integracion((x: Double) => Math.pow(2.71828, x), 0, 1)
```
```scala
val resultado5: Double = 1.7188604774611995
```
![Captura de Pantalla 2024-11-19 a la(s) 16 32 34](https://github.com/user-attachments/assets/d9fdeb2a-c796-4841-a648-491b4e8bcc2d)

```scala
val resultado6: Double = integracion((x: Double) => 1/Math.sqrt(x-1), 2, 3)
```
```scala
val resultado6: Double = 0.8288488508162422
```
![Captura de Pantalla 2024-11-19 a la(s) 16 33 03](https://github.com/user-attachments/assets/2cd71c34-5398-4929-be5c-99ca3e09fcfd)

```scala
val resultado7: Double = integracion((x: Double) => 1/(1+ Math.pow(x,2)), 0, 1)
```
```scala
val resultado7: Double = 0.7833333333333333
```
***
### 3. Calcula el error que se presenta en cada aproximación. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido, así:

|valorEsperado-valorObtenido|

Para calcular el error, elaborar una función que haga el cálculo respectivo.

```scala
def calculoError(valorEsperado: Double, valorObtenido: Double): Double = (valorEsperado - valorObtenido).abs
```

- Cálculo obtenido en cada integral 

```scala
//1.
val resp: Double = calculoError(1.733, 1.733)

//2
val resp2: Double = calculoError(8, 8)

//3
val resp3: Double = calculoError(3.333, 4.67)

//4
val resp4: Double = calculoError(1.09861, 1.0999)

//5
val resp5: Double = calculoError(1.71828, 1.71886)

//6
val resp6:Double = calculoError(0.828427, 0.828848)

//7
val resp7:Double = calculoError(0.785398, 0.7833)
```
- Respuestas obtenidas 
```scala
val resp: Double = 0.0


val resp2: Double = 0.0


val resp3: Double = 1.3369999999999997


val resp4: Double = 1.3369999999999997


val resp5: Double = 5.800000000000249E-4


val resp6: Double = 4.210000000000047E-4


val resp7: Double = 0.0020980000000000443
```