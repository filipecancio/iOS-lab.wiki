### 1. O que são Loops? 

Imagine ter que exibir uma contagem de números de 1 a 100 usando apenas comandos `print`. Isso não seria nada eficiente. É aqui que entra a importância dos Loops. Eles são formas de automatizar repetições no nosso código.

```swift
import Foundation 
print(1) 
print(2) 
print(3) 
print(4) 
print(5) 
print(6) 
print(7) 
print(8) 
print(9) 
print(10) 
//... 
```

### 2. Loop `for` 

O loop `for` é utilizado quando sabemos o número exato de repetições que serão usadas.

```swift
var numero: Int 
for numero in 1...100 { 
    print("Numero: \(numero)") 
} 
```

### 3. Loop `while` 

O loop `while` continua rodando enquanto uma condição for verdadeira.

```swift
var contador = 5 
while contador > 0 { 
    print("Contagem: \(contador)") 
    contador -= 1 
} 
print("Fim da contagem!") 
```

### 4. Loop `repeat-while` 

O loop `repeat-while` funciona como o `while`, porém ele garante que o código contido na estrutura aconteça pelo menos uma vez, pois ele verifica a condição depois da primeira execução.

```swift
var numeroSorteado: Int 
repeat { 
    numeroSorteado = Int.random(in: 1...10) 
    print("O número sorteado foi: \(numeroSorteado)") 
} while numeroSorteado != 7 
print("Finalmente saiu o numero 7!") 
```

### Exercícios de fixação 

**Exercício 1: Percorrer um array**

**Enunciado:** Percorra um array de strings e exiba a lista de elementos.

**Solução:**

```swift
let frutas = ["Maça", "Pera", "Uva", "Banana", "Laranja"] 
for fruta in frutas { 
    print("Fruta dispopnível: \(fruta)") 
} 
```

**Exercício 2: Validar número positivo**

**Enunciado:** Faça um programa que solicita um número positivo e exibe uma mensagem de confirmação apenas quando a condição é atendida.

**Solução:**

```swift
var numero = -1 
while numero < 0 { 
    print("Insira um numero positivo") 
} 
print("Numero valido!") 
```

**Exercício 3: Simular dado**

**Enunciado:** Simule o lançamento de um dado até que tiremos um número maior que 4.

**Solução:**

```swift
var dado: Int 
repeat{ 
    dado = Int.random(in: 1...6) 
    print ("Dado rolado: \(dado)") 
} while dado <= 4 
print("Numero maior que 4 tirado!") 
```