<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works
El circuito se divide en tres secciones logicas principales:
  * Modulo Resta y comparación
      Realiza la operacion de resta binaria A-B utilizando un sumador completo de 4 bits
  * Complemento a dos
      El numero B es negado (complemento a uno) en las entradas del sumador y la entrada de acarreo inicial (Cin) se fuerza a 1 logico.
      Esta configuracion asegura que la operacion sea la suma del complemento a dos de B es decir A + (B' + 1) = A - B
  * Señal de control
      La salida de acarreo final de este restador (Co3) funciona como la bandera de comparación.
      Si A>B (La resta no resulta en negativo) Co3 = 1
      Si A<B (La resta resulta en negativo) Co3 = 0
  * Módulo MAX
      Este bloque funciona como un multiplexor 2-1 de 4 bits controlado directamente por la señal Co3
      Si Co3 = 1 (A es mayor que B) el multiplexor selecciona las entradas del numero A para la salida MAX
      Si Co3 = 0 (B es mayor que A) el multiplexor selecciona las entradas del numero B para la salida MAX
      Resultado: MAX = max(A,B)
  * Modulo MIN
      Este bloque funciona con un multiplexor 2-1 de 4 bits controlado por la señal negada de Co3 (Logica opuesta al modulo MAX)
      Si Co3 = 1 (A es mayor que B) El multiplexor selecciona las entradas del numero B para la salida MIN
      Si Co3 = 0 (A es menor que B) El multiplexor selecciona las entradas del numero A para la salida MIN
      Resultado: MIN = min(A,B)

## How to test

Para probar la funcionalidad del circuito, se deben de variar las entradasd binarias A (A3 a A0) y B (B3 a B0) y observar las salidas MAX y MIN.


## External hardware

Para probar este circuito se pueden utilizar dip switches o poulsadores para las entradas de 4 bits A y B y deberan conectarse leds para vizualizar las salidas MAX y MIN. O se pueden implementar arreglos logicos para vizualizarlos en un par de display de 7 segmentos.
