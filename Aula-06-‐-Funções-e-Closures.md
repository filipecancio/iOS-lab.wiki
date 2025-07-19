> Pense em uma função como uma receita de bolo. Você segue os passos para fazer a massa, cobertura e recheio.  Sempre que quiser fazer o mesmo recheio para diferentes tipos de bolo (executar a mesma tarefa), basta chamar esta receita (chamar a função). 

### 1\. O que é Função?

Funções são blocos reutilizáveis de código que executam uma tarefa específica.  Elas ajudam a organizar o código, evitar repetições e tornar a manutenção mais fácil. 

```swift
func saudacao() {
    print("Olá, bem-vindo à nossa aula de Swift!") 
}

saudacao() // Chamada da função 
```

### 2\. Parâmetros e retorno de função

Parâmetros permitem que a função receba dados para que sejam utilizados.  Além disso, uma função pode devolver um valor, como o resultado de uma operação, o que chamamos de retorno da função. 

**Função com parâmetro:**

```swift
func exibirMensagem(nome: String) {
    print("Olá, \(nome), seja bem-vindo!") 
}
exibirMensagem(nome: "Lucas") 
```

**Função com parâmetros e retorno:**

```swift
func soma(a: Int, b: Int) -> Int {
    return a + b 
}
let resultado = soma(a: 5, b: 3) 
print("O resultado da soma é \(resultado)") 
```

### 3\. Nomenclatura externa e interna de parâmetros

A linguagem Swift permite que utilizemos dois nomes para cada parâmetro de função.  Um dos nomes é utilizado externamente (na chamada da função) e o outro nome é utilizado internamente (na implementação da função), o que permite uma melhor legibilidade do código. 

```swift
func apresentarMensagem(para nome: String) {
    print("Olá, \(nome)!") 
}
apresentarMensagem(para: "Maria") 
```

### 4\. Valores padrão de parâmetros

É permitido definir valores padrões para os parâmetros das funções, assim é possível passar valores opcionalmente. 

```swift
func boasVindas(nome: String = "Aluno") {
    print("Bem-vindo, \(nome)!") 
}
boasVindas() 
boasVindas(nome: "João") 
```

-----

### Exercícios de fixação (Funções)

1.  Crie uma função `exibirMensagem()` que imprime uma mensagem de boas-vindas e a chame. 
2.  Crie uma função `apresentar(nome: String)` que imprime a mensagem "Olá\! [nome]". 
3.  Crie uma função `calcularDobro(numero: Int) -> Int` que retorna o dobro do número passado. 
4.  Crie a função `enviarMensagem(para pessoa: String, comTexto mensagem: String)` que exibe uma saudação personalizada. 
5.  Crie a função `configurarPerfil(usuário: String = "Convidado")` que exibe o nome do usuário. 

-----

### Desafios (Funções)

#### Desafio Bronze: Conversor de temperatura

Crie uma função que recebe um valor em graus Celsius e retorna sua conversão para Fahrenheit. 

#### Desafio Prata: Caixa eletrônico

Crie uma função que lida com as operações de um caixa eletrônico.  A função recebe 3 valores como parâmetro: saldo (da conta), valor (da operação) e operação (depósito ou saque), e exibe uma mensagem com as informações bancárias ao fim da operação. 

#### Desafio Ouro: Sistema escolar

Crie uma função que calcula a média das notas de um aluno e retorna "Aprovado" se a média for $\\ge7$ e "Reprovado" caso contrário. 

-----

## Closures

### 5\. Closures / Funções anônimas

Uma closure é uma função sem nome, usada para passar como parâmetro ou armazenar em uma variável.  Dessa forma, é possível criar funções e atribuí-las a variáveis, chamar a função através da variável e até passar funções como parâmetros de outras funções. 

```swift
let dirigir = {
    print("Eu estou dirigindo meu carro") 
}
dirigir() 
```

### 6\. Passando parâmetros em Closures

Mesmo que uma closure não apresente um espaço claro para a passagem de valores como parâmetros, ainda é possível escrever esses parâmetros. 

```swift
let dirigir = { (lugar: String) in
    print("Eu estou indo para \(lugar) com meu carro") 
}
dirigir("São Paulo") 
```

### 7\. Retornando valores de Closures

Também é possível retornar valores de uma closure, basta definir o retorno dentro da closure, assim como com os parâmetros. 

```swift
let multiplicar = { (a: Int, b: Int) -> Int in
    return a * b 
}
print(multiplicar(4, 5)) 
```

### 8\. Closures como parâmetros

Como closures podem ser atribuídas a variáveis, é possível passá-las como parâmetros de outras funções. 

```swift
let dirigir = {
    print("Eu estou dirigindo meu carro") 
}

func viagem(acao: () -> Void) {
    print("Eu estou me preparando para sair") 
    acao() 
    print("Eu cheguei ao meu destino") 
}

viagem(acao: dirigir)
```

-----

### Exercícios de fixação (Closures)

1.  Crie uma closure que recebe um número e retorna o triplo desse número. 
2.  Crie uma closure que recebe dois números e retorna a soma deles. 
3.  Crie a função `executarCalculo(operacao: (Int, Int) -> Int, num1: Int, num2: Int)` que recebe uma closure como parâmetro e executa a operação. 

-----

### Desafios (Closures)

#### 🥉 Desafio Bronze: Contador de pares

Crie uma closure que recebe um array de números e retorna apenas os números pares. 

#### 🥈 Desafio Prata: Processador de texto

Crie uma função `processarTexto(texto: String, operacao: (String) -> String)` que recebe uma string e uma closure que pode modificar o texto, por exemplo, para maiúsculas. 

* **Dica:** Utilize a função `.uppercased()`. 

#### 🥇 Desafio Ouro: Filtrar valores

Crie uma função `filtrarValores(valores: [Int], condicao: (Int) -> Bool)` que recebe um array de números e uma closure que define a condição para quais valores devem ser mantidos no array. 

* **Dica:** Utilize a função `.filter()`. 