### 1\. O que são estruturas condicionais?

São estruturas que permitem que o código execute determinada instrução baseado em condições.

```swift
if (condition){ 
    // Executa determinado código 
} else { 
    // Executa determinado código 
} 
```

### 2\. Estrutura if / else e else if

Esta estrutura avalia uma ou mais condições para direcionar o fluxo do programa.

**Exemplo 1: Verificando o tempo**

```swift
var chovendo: Bool = true 
if (chovendo) { 
    print("Esta chovendo lá fora. Se for sair, leve um guarda-chuva") 
} else { 
    print("Não esta chovendo agora. Pode sair despreocupado.") 
} 
```

**Exemplo 2: Descontos por idade**

```swift
var idade: Int = 22 
var desconto: Int 
if (idade <= 12) { 
    desconto = 50 
} else if (idade <= 17) { 
    desconto = 25 
} else if (idade < 60) { 
    desconto = 0 
} else { 
    desconto = 30 
} 
print("Para a idade \(idade) o desconto do ingresso é de \(desconto)%") 
```

### 3\. Operador ternário

Um operador ternário é uma espécie de abreviação da estrutura condicional if/else. Com ele é possível declarar uma condicional em apenas uma linha.

`// condicao ? valor_se_verdadeiro: valor_se_falso` 

**Exemplo:**

```swift
let idade = 20 
// IF-ELSE 
var status: String 
if idade >= 18 { 
    status = "Maior de idade" 
} else { 
    status = "Menor de idade" 
} 
print(status) 

// OPERADOR TERNÁRIO 
let statusTernario = idade >= 18 ? "Maior de idade" : "Menor de idade" 
print(statusTernario) 
```

### 4\. Switch

`Switch` é uma estrutura condicional perfeita para casos de múltiplas condições. É importante que o Switch cubra todos os casos possíveis.

**Exemplo:**

```swift
let nota = "B" 
switch nota { 
case "A": 
    print("Excelente!") 
case "B": 
    print("Bom trabalho!") 
case "C": 
    print("Pode melhorar!") 
case "D": 
    print("Atenção!") 
default: 
    print("Nota inválida!") 
} 
```

### 5\. Range Operators

Trata-se de operadores relacionados a intervalos de valores. Existem 2 operadores de intervalo principais: `...` para intervalos fechados (inclui o último número) e `..<` para intervalos semiabertos (não inclui o último número).

**Exemplo:**

```swift
let fase = 3 
switch fase { 
case 1...3: 
    print("Fase inicial") 
case 4...6: 
    print("Fase intermediária") 
case 7...10: 
    print("Fase avançada") 
default: 
    print("Fase inexistente") 
} 
```

### Exercícios de fixação

**1. Simulação de Saque Bancário**

* O aplicativo verifica se o saldo é suficiente para o saque.
* Se aprovado, o saque é realizado e o novo saldo é exibido.
* Se reprovado, exibe uma mensagem de saldo insuficiente.

<!-- end list -->

```swift
var saldo = 500.0 
var valorSaque = 200.0 
if saldo >= valorSaque { 
    saldo = saldo - valorSaque 
    print("Saque aprovado! Novo saldo: R$\(saldo)") 
} else { 
    print("Saldo insuficiente para o saque.") 
} 
```

**2. Descontos de Academia por Idade**

* Menores de 12 anos: 50% de desconto.
* De 12 a 18 anos: 30% de desconto.
* Mais de 18 anos: sem desconto.
* Mais de 60 anos: 40% de desconto.

<!-- end list -->

```swift
let idade = 65
var desconto: String
if idade < 12 {
    desconto = "Desconto de 50%"
} else if idade <= 18 {
    desconto = "Desconto de 30%"
} else if idade <= 60 {
    desconto = "Sem desconto"
} else {
    desconto = "Desconto de 40%"
}
print("Você tem \(idade) anos e seu benefício é: \(desconto)")
```



**3. Verificação de Frete Grátis**

* Compra igual ou superior a R$100: frete grátis.
* Caso contrário: paga R$15 de frete.
* Utilize operador ternário.

<!-- end list -->

```swift
let valorCompra = 80.0 
let valorFinal = valorCompra >= 100 ? valorCompra : valorCompra + 15 
print("Valor total da compra: R$\(valorFinal)") 
```

**4. Sistema de Pedidos de Comida**

* 1 - Pizza 
* 2 - Hambúrguer 
* 3 - Salada 
* 4 - Sushi 
* Qualquer outra opção é inválida.

<!-- end list -->

```swift
var codigoPrato = 3 
var prato: String 
switch codigoPrato { 
case 1: 
    prato = "Pizza" 
case 2: 
    prato = "Hambúrguer" 
case 3: 
    prato = "Salada" 
case 4: 
    prato = "Sushi" 
default: 
    prato = "Opção inválida" 
} 
print("Você escolheu: \(prato)") 
```

**5. Classificação de Pontuação de Jogador**

* 0 a 10 pontos: Novato 
* 11 a 50 pontos: Intermediário 
* 51 a 100 pontos: Avançado 
* Mais de 100 pontos: Lendário 

<!-- end list -->

```swift
let pontuacao = 75 
var nivel: String 
switch pontuacao { 
case 0...10: 
    nivel = "Novato" 
case 11...50: 
    nivel = "Intermediário" 
case 51...100: 
    nivel = "Avançado" 
default: 
    nivel = "Lendário" 
} 
print("Seu nível no jogo é: \(nivel)") 
```

### Desafios 

#### Desafio Bronze: Simulador de Previsão do Tempo 

O programa recebe a temperatura atual e informa a condição climática, sugerindo o que vestir.

* **Regras:** 
    * Menor que 10°C: "Muito frio\! Vista um casaco pesado".
    * Entre 10°C e 19°C: "Clima fresco\! Um moletom deve bastar".
    * Entre 20°C e 29°C: "Tempo agradável\! Uma roupa leve é ideal".
    * 30°C ou mais: "Muito quente\! Use roupas leves e beba bastante água".

#### Desafio Prata: Gerenciador de Estoque de Loja Online 

O sistema classifica o status do estoque de um produto para facilitar a reposição.

* **Regras:** 
    * 0 unidades: "Produto fora de estoque".
    * 1 a 5 unidades: "Estoque baixo".
    * 6 a 20 unidades: "Estoque médio".
    * 21 unidades ou mais: "Estoque alto".
    * Se o estoque for baixo ou zerado, exiba um alerta recomendando a reposição.

#### Desafio Ouro: Gerador de NPCs para o jogo RPG 

O sistema gera NPCs, classificando-os por idade e definindo uma função aleatória.

* **Regras de Idade:** 
    * 1 a 12 anos: "Criança".
    * 13 a 17 anos: "Adolescente".
    * 18 a 64 anos: "Adulto".
    * 65 anos ou mais: "Idoso".
* **Funções Aleatórias:** 
    * Mercador 
    * Guerreiro 
    * Curandeiro 
    * Ladrão 
* **Dica:** Use a função `Int.random(in:)` para gerar números aleatórios.