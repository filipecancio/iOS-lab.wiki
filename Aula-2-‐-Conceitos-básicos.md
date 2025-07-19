### 1. O que são variáveis? 
Variável é a estrutura mais básica do nosso programa.  Elas permitem que guardemos dados/informações temporárias no nosso programa. 
```swift
var greeting = "Hello, playground" 
````

### 2. O que são constantes? 

Assim como as variáveis, as constantes armazenam dados do nosso programa na memória, porém os dados declarados como constantes não podem ser alterados depois de declarados.  O Swift recomenda que se altere variáveis para constantes em casos que o valor da variável não muda. 

```swift
let greeting = "Hello, world" 
```

### 3. Boas práticas na escolha de nomes de variáveis 

* Use nomes descritivos e significativos. 
* Use nomes no singular e plural corretamente. 
* Use camelCase ou snake\_case. 
* Evite abreviações desnecessárias. 
* Evite usar números ou sufixos desnecessários. 
* Prefira nomes de variáveis em inglês. 

### 4. Tipos de dados 

Swift é uma linguagem tipada, ou seja, exige que os tipos de dados sejam declarados explicitamente durante a escrita do código. 

#### String e Integer

Usamos o tipo `String` para declarar textos e o tipo `Int` para declarar números inteiros. 

```swift
let name = "John" 
let age = 25 
```

#### Double e Bool

Utilizamos o tipo `Double` para declararmos números fracionários.  Já o tipo `Bool` guarda apenas dois valores: "true" e "false". 

```swift
var height = 1.83 
var isTall = true 
```

### 5. Type annotation 

A linguagem Swift pode inferir o tipo de dados que usamos, mas se quisermos podemos ser explícitos quanto às variáveis que criamos utilizando o type annotations. 

```swift
let album: String = "Alligator bites never heal" 
let year: Int = 2024 
let rate: Double = 7.0 
let isGreat: Bool = true 
```

### 6. Multiline String 

Podemos utilizar Multiline strings para declarar textos maiores.  Para isso, basta usarmos 3 aspas duplas para abrir e fechar a digitação do nosso texto.  É importante lembrar que as aspas são declaradas em suas próprias linhas. 

```swift
let text: String = """ 
This is 
a multiline string 
text example 
""" 
```

Caso utilize Multiline String apenas para visualização do código, mas não quer que o texto exibido contenha as quebras de linha, basta adicionar uma barra invertida ao final de cada linha. 

```swift
let text: String = """ 
This is \ 
a multiline string \ 
text example 
""" 
```

### 7. Concatenação 

Podemos juntar duas strings utilizando o operador `+`; chamamos este recurso de concatenação. 

```swift
let firstName: String = "Amy" 
let secondName: String = "Winehouse" 
print(firstName + secondName) 
```

### 8. Interpolação 

Podemos imprimir variáveis no meio de textos utilizando o recurso da interpolação.  Sinalizamos uma interpolação utilizando a barra invertida e parêntesis. 

```swift
let age = 17 
print("Hi! I'm Daniel and I'm \(age)") 
```

### 9. Operadores matemáticos 

Podemos utilizar os operadores básicos da matemática para realizar cálculos nos nossos programas: 

* + (Soma) 
* - (Subtração) 
* \* (Multiplicação) 
* / (Divisão) 
* % (Resto de divisão) 

<!-- end list -->

```swift
var number = 6 
number = number + 1 
number = number - 1 
number = number * number 
```

### 10. Operadores compostos 

Utilizar operadores compostos em Swift funciona como um "atalho".  Podemos utilizar o valor de uma variável, realizar uma operação e atualizar o valor dessa variável utilizando um operador composto.  Por exemplo, utilizando o símbolo `+=` acrescentamos ao valor que já existe na variável. 

```swift
var score = 6 
score += 4 
```

### 11. Operadores de comparação 

Swift possui alguns operadores de comparação que funcionam da mesma forma que na lógica matemática: 

* `==` (igual) 
* `!=` (diferente) 
* `>`, `>=` (maior que e maior ou igual que) 
* `<`, `<=` (menor que e menor ou igual que) 

<!-- end list -->

```swift
let firstScore = 6 
let secondScore = 4 
print(firstScore == secondScore) 
print(firstScore != secondScore) 
```

### Exercícios de fixação 

**1. Qual das opções cria uma variável?** 

* **Option 1:** `message "Good morning, Dave!"` 
* **Option 2:** `var operatingSystem = "macOS"` 

**Resposta:** Option 2. 

-----

**2. Qual das opções cria uma constante?** 

* **Option 1:** `let username = "twostraws"` 
* **Option 2:** `var status = "success"` 

**Resposta:** Option 1. 

-----

**3. Qual das opções cria um Double?** 

* **Option 1:** `var score: Double = 1000` 
* **Option 2:** `let month = 6` 

**Resposta:** Option 1. 

-----

**4. Qual das opções cria um Double?** 

* **Option 1:** `var average = 32.0` 
* **Option 2:** `let size = "14.0"` 

**Resposta:** Option 1. 

-----

**5. Qual das opções cria um Int?** 

* **Option 1:** `var speed = 88` 
* **Option 2:** `var age = "23"` 

**Resposta:** Option 1. 

-----

**6. Qual das opções usa corretamente a interpolação?** 

* **Option 1:** `var name = "\(firstName) \(lastName)"` 
* **Option 2:** `var versionString = "You're using v(version)"` 

**Resposta:** Option 1. 

-----

**7. Qual das opções usa corretamente a interpolação?** 

* **Option 1:** `var alert = "Error: \(message)!"` 
* **Option 2:** `var message = "Installation failed: {reason}."` 

**Resposta:** Option 1. 

-----

**8. Este código cria uma string em múltiplas linhas. Verdadeiro ou Falso?** 

```swift
var burns = """ 
The best laid schemes 
o' mice an' men 
gang aft agley 
""" 
```

**Resposta:** Verdadeiro. 

-----

**9. Este código cria uma string em múltiplas linhas. Verdadeiro ou Falso?** 

```swift
var eliot = "This is the way the world ends 
Not with a bang but with a whimper" 
```

**Resposta:** Falso. 

-----

**10. Este código cria uma string em múltiplas linhas. Verdadeiro ou Falso?** 

```swift
var coleridge = """Water, water, everywhere 
and not a drop to drink""" 
```

**Resposta:** Falso. 

-----

**11. Este código cria uma string em múltiplas linhas. Verdadeiro ou Falso?** 

```swift
var henley = """I am the master of my fate 
I am the captain of my soul""" 
```

**Resposta:** Falso. 

-----

**12. Qual das opções resulta corretamente no valor 5?** 

* **Option 1:** `var result = 11 % 6` 
* **Option 2:** `var result = 2 + 2 + 1.0` 

**Resposta:** Option 1. 

-----

**13. Qual das opções resulta corretamente no valor 5?** 

* **Option 1:** `let result = 11 - 6` 
* **Option 2:** `let result = 10 / 2.0` 

**Resposta:** Option 1. 

-----

**14. Qual das opções resulta corretamente no valor 10?** 

* **Option 1:**
  ```swift
  var result = 1 
  result *= 10 
  ```
* **Option 2:**
  ```swift
  let result = 20 
  result /= 2 
  ```

**Resposta:** Option 1. 