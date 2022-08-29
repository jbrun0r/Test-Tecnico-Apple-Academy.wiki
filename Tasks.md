# Tasks

Pensamento base: Transforme os projeto grande e complexo em tasks menores.
Iremos redefinir o problema em pequenas tasks, priorizar tasks e definir como executar a task
#

### Linguagem Python - Google Colab - Jupyter Notebook
<img src="https://miro.medium.com/max/512/1*dWlg8C46t_ZJ9P8rc-RyWg.png" height="50px"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jupyter/jupyter-original-wordmark.svg" height="50px"/>

#
## Definir _id_ para Alunos - *_Task-1_*

### Contexto

Iremos manipular cada aluno agrupados em listas que definem ciclos Com o objetivo de facilitar esta manipulação da lista de alunos, usaremos id únicos para identifica-los e incorporar a lógica necessária trivial.

###### Exemplo: 
aluno ‘Bruno’ recebe id=161803 e aluno ‘João’ recebe id=6022

### Definição de Feito (DoD)

* Quando tivermos uma lista contendo os id de todos os alunos

###### Exemplo:
```py
lista_id = [
6022,     #João
161803,   #Bruno
]
```
#
## Obter _Ciclos_ identificando cada Aluno pelo _id_ - *_Task-2_*

### Contexto

Os alunos serão identificados pelo _id_ em formato int. Com o objetos de facilitar a leitura de cada ciclos, é necessário que os ciclos sejam compostos por _id_. Ademais irá facilitar a elaboração de funções.

###### Exemplo:  
O id de Teodoro = 1, Daiane = 2, Carlos = 3, João = 4.

```py
cicloX = [["Teodoro","Daiane"],
["Carlos","João"]]

cicloX_id = [[1, 2],
  [3, 4]]
```
Definição de Feito (DoD)

* Termos todos os ciclos com valores no formato _id_  de todos os alunos.
#
## Criar o método buscar _id_ na lista - *_Task-3_*

### Contexto
A Manipulação de listas é necessário, pois os alunos estão sendo identificados por _id_ e cada _ciclo_ é uma matriz de _id_. Com a objetivo de verificar se determinado _id_ está em uma determinada _lista_, nasce a função def busca, que fará uma buscas sequencial na _lista_.

###### Exemplo:  

```py
lista = [1,2,3]
buscar_id_na_lista(lista, id=1)
```
Definição de Feito (DoD)

* Quando o resultado esperado for expresso
```py
#Resultado Esperado
True    #Caso haja ocorrência, ou seja, id está na lista, retorna o bool True
False   #Caso NÃO haja a ocorrência, retorna o bool False
```
#
## Criar o método buscar _id_ no Ciclo - *_Task-3_*

### Contexto
Com o objetivo de saber se um determinado _id_ participou da mesma equipe que um outro determinado _id_, nasceu a busca no ciclo, na qual lista todos os _ids_ que não participaram da mesma equipe.

###### Exemplo:  

```py
ciclox = [[1,2],
          [3,4]
buscar_id_no_ciclo(ciclox, 2)
```
Definição de Feito (DoD)

* Quando o método retornar uma lista de _ids_ não são da mesma equipe
```py
#resultado esperado
[3, 4]
```
#
## Criar método de listar os _id_ que não participaram da mesma equipe no _ciclo 1_ nem no _ciclo 2_ - *_Task-4_*

### Contexto
Após obtivermos a lista de '_id_' que não participaram da mesma equipe no ciclo 1 e a lista de  '_id_' que não participaram da mesma equipe no ciclo 2, está função irá retornar a lista de '_id_' que não participaram na mesma equipe nem no ciclo 1 nem no ciclo 2, cruzando os '_id_' _possíveis.

###### Exemplo:  

```py
ciclo1 = [[1,2],
          [3,4],
          [5,6]]

ciclo2 = [[1,6],
          [5,4],
          [3,2]]
# Ex.: o 1 não fez equipe com 3
# nem com 5, nem com 4.
```
Definição de Feito (DoD)

* Quando o método retornar a lista de _id_ que não participaram na mesma equipe nem no ciclo 1 nem no ciclo 2, cruzando os '_id_' _possíveis.
#
## Método Calcula o Terceiro Ciclo - *_Task-5_*

### Contexto
Com a finalidade de dividir as equipes de maneira otimizada, de forma que cada aluno preferencialmente não trabalhe com um colega que já trabalhou em ciclos anteriores. O ciclo 3 será feito em duplas, com pair programming. Logo, nasceu o define ciclo 3.

Definição de Feito (DoD)

* Resultado Esperado
```py
#Resultado Esperado
Ciclo 3 :

[['Laura', 'Carlos'],
 ['Pedro', 'Daiane'],
 ['João', 'Daniela'],
 ['Vinicius', 'Carlos'],
 ['Maria', 'Leonardo'],
 ['Ana', 'Daniela'],
 ['Marcos', 'Wesley'],
 ['Luiza', 'Daiane'],
 ['Felipe', 'Teodoro'],
 ['Helena', 'Natalia']]
```
