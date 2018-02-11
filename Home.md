# Recursividad Factorial

Escribimos un programa recursivo, para realizar un popular cálculo matemático. Considere el factorial de un
entero positivo n, escrito como n! (y se pronuncia como “factorial de n”), que viene siendo el producto
n · (n – 1) · (n – 2) · … · 1
en donde 1! es igual a 1 y 0! se defi ne como 1. Por ejemplo, 5! es el producto 5 · 4 · 3 · 2 · 1, que es igual a 120.
El factorial del entero numero (en donde numero > 0) puede calcularse de manera iterativa (sin recursividad),
usando una instrucción for de la siguiente manera:
factorial = 1;


## Recursividad Factorial Codigo En Java:

* package calculofactorial;
* public class CalculoFactorial
*  {
* public long factorial( long numero )
*  {
* if ( numero <= 1 ) 
*  return 1; 
*  else 
*  return numero * factorial( numero - 1 );
*  } 
*  public void mostrarFactoriales()
*  {
*  for ( int contador = 0; contador <= 10; contador++ )
*  System.out.printf( "%d! = %d\n", contador, factorial( contador ) );
*  } 
* public static void main( String args[] )
*  {
*  CalculoFactorial calculoFactorial = new CalculoFactorial();
*  calculoFactorial.mostrarFactoriales();
*  } 
*  } 

### Resultado:
![](https://lh3.googleusercontent.com/-bdsQ60tKUkw/Wn-GgS78kSI/AAAAAAAAAGw/bMzgo7TLwhMksHvWpR517rsdLjCBymZpACL0BGAs/w530-d-h331-n/secuencia%2Bfactorial.png)


## Recursividad Factorial Codigo En Phyton:

* numACalcular = 6
* from math import factorial
* print(u"Calculo utilizando funcion built-in:{}".format(factorial(numACalcular)))

### Resultado:
![](https://lh3.googleusercontent.com/-Ey7JoEY8bJo/Wn-NEtmG1CI/AAAAAAAAAHk/T7_B7QKARwgYpU5Cw2_zXIRFMH89V8fowCL0BGAs/w530-d-h69-n/recursividad%2Bfactorial.png)




