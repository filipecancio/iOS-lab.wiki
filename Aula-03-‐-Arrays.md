Arrays são coleções de valores armazenadas no nosso código como um valor único. Eles podem ser declarados como arrays mutáveis (`var`) ou imutáveis (`let`).

```swift
let john = "John Lennon" 
let paul = "Paul McCartney" 
let george = "George Harrison" 
let ringo = "Ringo Starr" 
let beatles = [john, paul, george, ringo] 
```

Dizemos que arrays são coleções de dados ordenadas, o que significa que os valores contidos nele estão organizados na ordem conforme foram incluídos. O valor armazenado em um array pode ser acessado através da sua posição no índex. O primeiro elemento do índex ocupa a posição 0 e os outros elementos ocupam as posições em sequência sucessivamente.

```swift
let john = "John Lennon" 
let paul = "Paul McCartney" 
let george = "George Harrison" 
let ringo = "Ringo Starr" 
var beatles = [john, paul, george, ringo] 

beatles[2] = "Elvis Presley" 
print(beatles[0]) 
```

### 2. Métodos comuns 

Existem alguns métodos nativos da linguagem Swift que são de grande ajuda para manipulação de arrays. Aqui estão alguns deles:

* `.append()`: adiciona um item ao final do array.
* `.remove(at:)`: remove um item em uma posição específica.
* `.contains()`: verifica se um valor esta contido no array.
* `count`: retorna a quantidade de itens no array.

<!-- end list -->

```swift
var frutas = ["Maçã", "Banana", "Morango"] 
frutas.append("Uva") 
frutas.remove(at: 1) 
print(frutas.contains("Laranja")) 
print(frutas.count) 
print(frutas) 
```

### 3. Sets 

Sets são coleções de dados assim como os arrays, porém um set possui 2 características fundamentais que o diferencia:

* Sets são coleções de dados desordenadas, logo, os itens são acessados de forma aleatória.
* Sets possuem o princípio da unicidade, o que garante que os elementos dentro de um set só aparecem uma vez. Mesmo que sejam incluídos manualmente 2 valores iguais em um set, ele só retornará o elemento uma vez.

<!-- end list -->

```swift
let colors = Set(["red", "green", "blue", "red", "blue"]) 
print(colors) 
```

### 4. Tuplas 

Tuplas são coleções de dados que permitem armazenar valores relacionados em uma variável ou constante. Não é possível adicionar ou remover itens de uma tupla, e os tipos de dados não podem ser alterados depois de criados. Podemos acessar os itens de uma tupla usando sua posição numérica, ou seu nome.

```swift
let personagem = ("Aragorn", 87, "Guerreiro") 
print(personagem.0) // "Aragorn" 
print(personagem.1) // 87 
print(personagem.2) // "Guerreiro" 
```

### 5. Dicionários 

Dicionários são coleções de dados muito úteis que armazenam valores associados seguindo a ideia de chave e valor , assim como em uma lista telefônica onde um número de telefone (valor) sempre está associado a um nome (chave).

Caso tente acessar um valor que não existe em um dicionário, Swift retornará o valor nulo (nil). Podemos lidar com isso determinando um valor padrão para o dicionário.

```swift
var capitais = ["Brasil": "Brasília", "França": "Paris", "Japão": "Tóquio"] 
print("A capital do Brasil é \(capitais["Brasil"]!)") 
print("A capital da França é \(capitais["França"]!)") 
print("A capital da Alemanha é \(capitais["Alemanha", default: "Desconhecida"])") 
```

### 6. Empty collections 

Durante a codificação é bem comum querer utilizar coleções de dados que são construídas conforme a necessidade, por isso é possível criar coleções vazias para que sejam iteradas e preenchidas ao longo da sua rotina.

```swift
var listaCompras: [String] = [] 
var alunosAprovados: Set<String> = [] 
var placar: [String: Int] = [:]
```



### 7. Enums 

Enums são estruturas que permitem criar grupos de valores associados que podem facilitar a criação de estruturas lógicas no seu código.

```swift
enum Dificuldade { 
    case facil 
    case medio 
    case dificil 
} 
let nivel = Dificuldade.medio 
print("Nível escolhido: \(nivel)") 
```

#### Associated values 

Enums possuem a capacidade de armazenar valores associados aos elementos da sua estrutura, permitindo a criação de estruturas mais refinadas.

```swift
enum Activity { 
    case bored 
    case running(destination: String) 
    case talking(topic: String) 
    case singing(volume: Int) 
} 

let talking = Activity.talking(topic: "football") 
print(talking) 
```

#### Raw values 

Enums também possuem a característica dos raw values. Ao criar um Enum, Swift vai automaticamente associar os valores que você criou a números, assim, também é possível acessar os itens de um enum através desses números.

```swift
enum Planet: Int { 
    case mercury 
    case venus 
    case earth 
    case mars 
} 

let earth = Planet(rawValue: 2) 
```