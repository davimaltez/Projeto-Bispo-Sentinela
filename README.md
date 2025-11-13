# Projeto Bispo-Sentinela

### Esse é um código que estimula a lógica de programação e ajuda a fixar os conhecimentos sobre a linguagem Python

## O Desafio:

### Dado um tabuleiro de xadrez 8×8, a posição de um bispo e as posições de n peças inimigas, determine quais peças podem ser capturadas pelo bispo em um único lance. O bispo move-se em diagonais e não pula casas. Em cada uma das quatro diagonais que partem do bispo, apenas a primeira peça (a mais próxima), se houver, pode ser capturada; qualquer peça atrás dela na mesma diagonal não pode ser capturada.

## Entrada: 

- Uma linha com a posição do bispo em notação algébrica (a1 a h8).
- Uma linha com o inteiro n (0 ≤ n ≤ 63), o número de peças inimigas.
- n linhas seguintes, cada uma com a posição de uma peça inimiga em notação algébrica.

## Restrições e Assunções

- Não há peças aliadas além do próprio bispo.
- Nenhuma peça inimiga ocupa a mesma casa do bispo e não há posições duplicadas.
- Notação válida: colunas a...h, linhas 1...8 (ex.: d5).
#### Exemplos: 
#### Exemplo 1 — Entrada

#### d5  #Posição do Bispo
#### 9   #Número de peças inimigas 
#### b7  #Posições das peças inimigas 
#### a8
#### e6
#### g8
#### b3
#### a2
#### f3
#### h1
#### h7

#### Exemplo 2 — Entrada
#### a1
#### 3
#### b2
#### c3
#### a8

## Saída

- Primeira linha: um inteiro k, a quantidade de peças que o bispo pode capturar em um único lance.
- Segunda linha (apenas se k > 0): as k posições capturáveis, ordenadas lexicograficamente (por coluna e depois por linha), separadas por espaço.
- Se k = 0, imprima apenas 0 na primeira linha.
- Uma Matriz 8x8 simbolizando a posição do Bispo e dos inimigos
#### Exemplos:
#### Exemplo 1 — Saída
#### 4    #Quantidade de peças inimigas capturáveis
#### b3 b7 e6 f3  #Posições das peças

#### Exemplo 2 — Saída
#### 1
#### b2
## Lógica

### Pensando sempre nas coordenadas de uma matriz, o bispo independente da posição dele, só poderia percorrer 4 diagonais: para cima e para direita/esquerda ou para baixo e pra direita/esquerda, variando da seguinte forma nas coordenadas: 

#### Posição das diagonais:

#### cima e direita = (x + 1, y + 1)
#### cima e esquerda = (x - 1, y + 1)
#### baixo e direita = (x + 1, y - 1)
#### baixo e esquerda = (x - 1, y -1)

# Código 

### Conversão de alfanumério para coordenada e vice-versa:
```py
def alf_to_coord(s):
    x = ord(s[0]) - ord('a')
    y = int(s[1]) - 1
    return x, y

def coord_to_alf(x, y):
    coluna = chr(x + ord('a'))
    linha = str(y + 1)
    return coluna + linha

```

### Entrada de dados:

```py
lista_posições_todos = []

bispo = input("Digite a posição do bispo: ").lower()
lista_posições_todos.append(bispo)
bispo = alf_to_coord(bispo)

peças = set() 

qtd_peças_inimigas = int(input("Digite a quantidade de peças inimigas: "))

while qtd_peças_inimigas < 0 or qtd_peças_inimigas > 63:
    print("O número tem que ser entre 0 e 63")
    qtd_peças_inimigas = int(input("Digite uma quantidade válida: "))

for i in range(qtd_peças_inimigas):
    posição_inimigo = input(f"Digite a posição do inimigo {i+1} em notação Algébrica: ").lower()
    
    while posição_inimigo in lista_posições_todos: #verificação de itens repetidos, e se não tá ocupando aa posição do bispo
        print("Já tem uma peça nessa casa!")
        posição_inimigo = input("Digite uma posição diferente: ").lower()
    
    lista_posições_todos.append(posição_inimigo)
    peças.add(alf_to_coord(posição_inimigo))

peças_capturaveis = set()
```
### Função para percorrer diagonais:

```py
def diagonais(dx, dy, bispo, peças):
    #cima e direita = (x + 1, y + 1)
    #cima e esquerda = (x - 1, y + 1)
    #baixo e direita = (x + 1, y - 1)
    #baixo e esquerda = (x - 1, y -1)
    
    x, y = bispo
    while 0 <= x <= 7 and 0 <= y <= 7: #enquanto ele não saiu do tabuleiro, contudo ele ainda pode sair depois da primeira condição
        x += dx
        y += dy
        if 0 <= x <= 7 and 0 <= y <= 7:
            if (x, y) in peças:#significa que tem uma peça naquela diagonal e o bispo pode comer ele
                peças_capturaveis.add(coord_to_alf(x, y))
                break
```

**Obs: sabemos que as funções criadas estão fazendo muitas coisas, o que não é indicado e tira a função do seu propósito principal, contudo só recebemos esse feedback após a entrega do projeto**

### Percorrer Diagonais:

```py
for i in range(4):
    if i == 0: #pra cima e pra direita
        dx = 1
        dy = 1
        diagonais(dx,dy,bispo,peças)
    elif i == 1: #pra cima e pra esquerda
        dx = -1
        dy = 1
        diagonais(dx,dy,bispo,peças)
    elif i == 2: #pra baixo e direita
        dx = 1
        dy = -1
        diagonais(dx,dy,bispo,peças)
    elif i == 3: #pra baixo e pra esquerda
        dx = -1
        dy = -1
        diagonais(dx,dy,bispo,peças)
```

### Print Final:

```py
if len(peças_capturaveis) == 0:
    print("\nNenhuma peça pode ser capturada(0);-;")
else:
    print(f"\n{len(peças_capturaveis)} peça(s) podem ser capturadas:")
    print(sorted(peças_capturaveis))
```

### Matriz/Tabuleiro:

```py 
#Mostrando o tabuleiro
print("\nTabuleiro (X = bispo, 0 = peça inimiga):\n")
print("  a    b    c    d    e    f    g    h")

#cria uma matriz 8x8
matriz = []
for l in range(8):
    matriz.append([])
    for c in range(8):
        matriz[l].append(" . ")

#pega as coordenadas das peças inimigas
for (x, y) in peças:
    matriz[y][x] = " 0 " #lembrar que na hora de chamar a matriz, tem que ser (coluna x linha) e não o contrário

#pega a coordenada do bispo novamente 
bx, by = bispo
matriz[by][bx] = " X "

#Imprime de forma invertida
for l in range(7, -1, -1): #queremos que imprima da linha 7 até a 0
    for c in range(8):
        print(f"[{matriz[l][c]:^3}]", end="")
    print()

```

## Código Completo Sem Matriz:

```py 
import os
os.system('cls')

# 1. Converte de Alfanumérico para Coordenada (string -> (x, y))
# !!!Lembrar que x = coluna e y = linha 
def alf_to_coord(s):
    x = ord(s[0]) - ord('a')
    y = int(s[1]) - 1
    return x, y

def coord_to_alf(x, y):
    coluna = chr(x + ord('a'))
    linha = str(y + 1)
    return coluna + linha

#Lista criada para fazer a verificação de itens repetidos
lista_posições_todos = []

bispo = input("Digite a posição do bispo: ").lower()
lista_posições_todos.append(bispo)
bispo = alf_to_coord(bispo)

peças = set() 

qtd_peças_inimigas = int(input("Digite a quantidade de peças inimigas: "))

while qtd_peças_inimigas < 0 or qtd_peças_inimigas > 63:
    print("O número tem que ser entre 0 e 63")
    qtd_peças_inimigas = int(input("Digite uma quantidade válida: "))

for i in range(qtd_peças_inimigas):
    posição_inimigo = input(f"Digite a posição do inimigo {i+1} em notação Algébrica: ").lower()
    
    while posição_inimigo in lista_posições_todos: #verificação de itens repetidos, e se não tá ocupando aa posição do bispo
        print("Já tem uma peça nessa casa!")
        posição_inimigo = input("Digite uma posição diferente: ").lower()
    
    lista_posições_todos.append(posição_inimigo)
    peças.add(alf_to_coord(posição_inimigo))

peças_capturaveis = set()

#Função pra percorrer todas as diagonais
def diagonais(dx, dy, bispo, peças):
    #cima e direita = (x + 1, y + 1)
    #cima e esquerda = (x - 1, y + 1)
    #baixo e direita = (x + 1, y - 1)
    #baixo e esquerda = (x - 1, y -1)
    
    x, y = bispo
    while 0 <= x <= 7 and 0 <= y <= 7: #enquanto ele não saiu do tabuleiro, contudo ele ainda pode sair depois da primeira condição
        x += dx
        y += dy
        if 0 <= x <= 7 and 0 <= y <= 7:
            if (x, y) in peças:#significa que tem uma peça naquela diagonal e o bispo pode comer ele
                peças_capturaveis.add(coord_to_alf(x, y))
                break

for i in range(4):
    if i == 0: #pra cima e pra direita
        dx = 1
        dy = 1
        diagonais(dx,dy,bispo,peças)
    elif i == 1: #pra cima e pra esquerda
        dx = -1
        dy = 1
        diagonais(dx,dy,bispo,peças)
    elif i == 2: #pra baixo e direita
        dx = 1
        dy = -1
        diagonais(dx,dy,bispo,peças)
    elif i == 3: #pra baixo e pra esquerda
        dx = -1
        dy = -1
        diagonais(dx,dy,bispo,peças)


if len(peças_capturaveis) == 0:
    print("\nNenhuma peça pode ser capturada(0);-;")
else:
    print(f"\n{len(peças_capturaveis)} peça(s) podem ser capturadas:")
    print(sorted(peças_capturaveis))
```

## Considerações Finais:
#### Foi um projeto bem legal e desafiador, o que agora vemos que foi essencial pro nosso amadurecimento em relação a programação, pois foi nosso primeiro contato com um projeto que demandava todos os conteúdos já vistos. Recebemos todos os Feedbacks dados pelo nosso orientador, e agora pretendemos colocar em prática todas as dicas e sugestões dadas por ele.
