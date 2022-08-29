# Métodos
<img src="https://miro.medium.com/max/512/1*dWlg8C46t_ZJ9P8rc-RyWg.png" height="50px"/>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jupyter/jupyter-original-wordmark.svg" height="50px"/>

## Busca
A Manipulação de listas é necessário, pois os alunos estão sendo identificados por _id_ e cada _ciclo_ é uma matriz de _id_. Com a objetivo de verificar se determinado _id_ está em uma determinada _lista_, nasce a função def busca, que fará uma buscas sequencial na _lista_.

#### Function:
```py
####### - Função para verificar a ocorrência de um 'id' dada uma 'lista' ####### 
def busca(lista, id):               #Parâmetros - busca recebe uma lista e um id

  # Laço que irá percorrer toda a 'lista'
  for i in range(len(lista)):  #Para o começo da lista até o tamanho dela, faÇa: 
    cont = 0                     #Var que será incrementada caso haja ocorrência

    if(lista[i]==id):#Se o conteúdo da lista for igual ao 'id'(parâmetro), faça:
      cont = 1                           #faça Var 'count' ter valor igual a '1'
      break
      
  if(cont==1):                                #Se houve ocorrência, retorne True
    return True
  else: return False                                #Se não houve, retorne False
```
###### Declaração:
```py
busca(lista, id)
```

###### Parâmetro:
```py
lista = []     #Array que deseja verificar
id         #int que será verificado a ocorrência
```

##### Retorno
```py
return True    #Caso haja ocorrência, ou seja, id está na lista, retorna o bool True
return False   #Caso NÃO haja a ocorrência, retorna o bool False
```
#

## Busca no Ciclo 
Com o objetivo de saber se um determinado _id_ participou da mesma equipe que um outro determinado _id_, nasceu a busca no ciclo, na qual lista todos os _ids_ que não participaram da mesma equipe.

#### Function:
```py
####### - Função para listar quais id(s) disponível(is) no ciclo para determinado id
def busca_ciclo(matriz, id, lx, cx):#Parâmetros - recebe uma matriz(ciclo), 'id' (int)
                                  #Parâmetros - 'lx' = qtd linhas e 'cx' = qtd colunas  
  saida = []                 #lista saída da função contendo os id(s) disponível(is)

  # Laço duplo para percorrer todas as linhas e colunas da matriz
  for l in range(0, lx):                 #Percorre todas as linhas(var 'lx') da matriz
    for c in range(0, cx):              #Percorre todas as colunas(var 'cx') da matriz
      # caso o conteúdo da matriz, não seja igual a 'id' parâmetro, ele irá fazer 
      # uma busca pela aquela linha, que representa a equipe.
      if(matriz[l][c]!=id):            #Verifica se o conteúdo é igual ao id passado
        # Chama a função busca, passa a linha atual, e o 'id' parâmetro
        # A função busca com esses parâmetros irá verificar se aquele id ocorre
        # Em outras palavras, irá verificar se os 'id' participaram da mesma equipe
        # na qual a equipe represente a linha atual da matriz.
        # Guarda o resultado se os 'id' participaram da mesma equipe em 'var'
        var = busca(matriz[l], id)

        if(var==False):          #Caso não os 'ids' não participaram da mesma equipe
          saida.append(matriz[l][c])#Adiciona o 'id' atual a lista de ids disponível

  #Retorna a lista de 'ids' que não participaram da mesma equipe do 'id' parãmetro
  return saida       
```
###### Declaração:
```py
busca_ciclo(matrizciclo, id, linhas, colunas)
```

###### Parâmetros:
```py
ciclo = [[]]     #Matriz de 'ids' que representa o ciclo irá ser verificado
id               #int que será verificado a ocorrência
l                #int que representa a quantidade de linhas da matriz
c                #int que representa a quantidade de colunas da matriz
```

##### Retorno
```py
return saida     #Retorna a lista de 'ids' que não participaram da mesma equipe do 'id' parâmetro

```
#
## Possíveis
Após obtivermos a lista de '_id_' que não participaram da mesma equipe no ciclo 1 e a lista de  '_id_' que não participaram da mesma equipe no ciclo 2, está função irá retornar a lista de '_id_' que não participaram na mesma equipe nem no ciclo 1 nem no ciclo 2, cruzando os '_id_' _possíveis.

#### Function:
```py
####### - Função que irá gerar a lista de 'ids' que não participaram da mesma equipe nos dois ciclos
#Parâmetros - recebe 'id'
#Parâmetros - recebe a lista de ids que não participaram da mesma equipe no ciclo 1: buscaciclo1
#Parâmetros - recebe a lista de ids que não participaram da mesma equipe no ciclo 2: buscaciclo2
#Parâmetros - recebe os tamanhos das matrizes do ciclo 1 e 2
def possiveis(buscaciclo1, buscaciclo2, id, l1, c1, l2, c2):
  #Guarda em list1 a lista de ids que não participaram da mesma equipe no ciclo 1
  list1 = busca_ciclo(buscaciclo1, id, l1, c1)
  #Guarda em list2 a lista de ids que não participaram da mesma equipe no ciclo 2 
  list2 = busca_ciclo(buscaciclo2, id, l2, c2)

  listconc = list1 + list2                                                 #Concatena as duas listas  
  listunic = set(listconc)   #Gera uma lista de ids que não aparecem duas vezes na lista concatenada        

  #Será atribuido a list3 somente que aparecem duas vezes
  #Se um 'id' aparece duas vezes na concatenação,
  #significa que este 'id' não fez parte da mesma equipe nem no ciclo 1 e nem ciclo 2
  list3 = [x for x in listunic if listconc.count(x) > 1]  #Se ocorrer o 'id' ocorrer mais de uma vez

  #Retorna a lista de 'ids' que não particparam da mesma equipe nos dois ciclos.
  return list3  
```
###### Parâmetros:
```py
id          #int 'id' que será verificado as ocorrências
buscaciclo1 #lista de ids que não participaram da mesma equipe no ciclo 1
l1          #qtd de linhas que o ciclo 1 possui
c1          #qtd de colunas que o ciclo 1 possui
buscaciclo2 #lista de ids que não participaram da mesma equipe no ciclo 2
l2          #qtd de linhas que o ciclo 2 possui
c2          #qtd de colunas que o ciclo 2 possui
```

##### Retorno
```py
#Retorna a lista de 'ids' que somente não participaram da mesma equipe nos dois ciclos do 'id' parâmetro
return list3

```
#
## Convert
Converte a Lista, atualmente um array em formato Ciclo (Matriz).

#### Function:
```py
####### - Função que convete a lista possível ciclo 3 em matriz
def convert(lista, lista_str, ciclo3):
  lista3 = []
  for i in range(len(lista)):
    lista3.append(lista_str[int(lista[i])])
  i = 0
  for l in range(0, 10):
    for c in range(0, 2):
      ciclo3[l][c]=lista3[i]
      i=i+1
  return ciclo3
```
#
## Define 3° ciclo
Com a finalidade de dividir as equipes de maneira otimizada, de forma que cada aluno preferencialmente não trabalhe com um colega que já trabalhou em ciclos anteriores. O ciclo 3 será feito em duplas, com pair programming. Logo, nasceu o define ciclo 3.

#### Function:
```py
####### - Função que irá calcular o ciclo 3, consumindo a lista de todos os alunos, ciclo 1 e 2    
def define_ciclo3():

  #lista de 'ids' que agrupados em 2, formam um par de alunos que não participaram da mesma equipe
  ciclo3_id = []                                                           #Lista inialmente vazia
  
  for i in range(len(lista_id)):        #Loop que irá percorrer  a quantidade de alunos existentes

    ciclo3_id.append(lista_id[i])                    #Adciona o primeiro aluno da lista ao ciclo 3

    #Irá guardar em 'p' a lista dos alunos que não participaram da mesma equipe no ciclo 1 e 2
    #Em em comparação ao aluno da lista de alunos na posicação atual(lista_id[i]).
    p = possiveis(ciclo1_id, ciclo2_id, lista_id[i], 5, 4, 7, 3)

    for j in range(len(p)):            #O loop irá percorrer a lista dos possíveis para formar par

      #var = o bool que afirmará se o aluno atual possível já foi ADiCIONADO ao 'ciclo 3' ou NÃO
      var = busca(ciclo3_id, p[j])
      # var = True -> já foi adicionado, var = False -> ainda não foi adicionado

      if(var==False):                              #Se o aluno disponivel atual não foi adicionado
        ciclo3_id.append(p[j])                                                         #Adicione-o
        var = True
        print(i+1,'° interação ',ciclo3_id)       
        break
                                                                               #Próxima instrução
  #Após define_ciclo3 ficar em loop até que todos os alunos da lista de todos os alunos ser
  #alocados no ciclo 3, retornará o ciclo 3
  print()
  print('Ciclo 3 :')
  print()
  return convert(ciclo3_id, lista_str, ciclo3)                             #Irá retorna o ciclo 3
```
###### Declaração:
```py
define_ciclo3(lista, id)
```

##### Retorno
```py
return 
```