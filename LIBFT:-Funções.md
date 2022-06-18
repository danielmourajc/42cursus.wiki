## FUNÇÕES PARA MANIPULAÇÃO DE STRING:
#### FT_ITOA
>converte inteiro para string ASCII.

#### FT_ATOI
>converter string ASCII para inteiro.

#### FT_STRLEN
>encontrar o comprimento da string.

#### FT_STRDUP
salvar uma cópia de uma string (com malloc).

#### FT_STRCHR
localizar caractere na string (primeira ocorrência).

#### FT_STRRCHR
localizar caractere na string (última ocorrência).

#### FT_SPLIT
dividir a string, com o caractere especificado como delimitador, em uma matriz de strings.

#### FT_STRJOIN
concatenar duas strings em uma nova string com malloc.

#### FT_STRTRIM
apara o início e o fim da string com os caracteres especificados.

#### FT_STRNCMP
comparar strings (limitado por tamanho).

#### FT_STRITERI
Aloca com malloc e retorna uma nova string, que é o resultado da concatenação de 's1' e 's2'.

#### FT_STRLCPY
cópia de string limitada por tamanho.

#### FT_STRLCAT
concatenação de strings limitadas por tamanho.

#### FT_SUBSTR
extrair substring da string.

#### FT_STRMAPI
crie uma nova string a partir da modificação da string com a função especificada.

#### FT_STRNSTR
localizar uma substring em uma string (limitada por tamanho).

## FUNÇÕES PARA MANIPULAÇÃO DE MEMÓRIA:
#### FT_BZERO
escreve zeros em uma string de bytes.

#### FT_CALLOC
alocação de memória.

#### FT_MEMSET
escreve um byte em uma string de bytes.

#### FT_MEMCHR
localizar byte na cadeia de bytes.

#### FT_MEMCPY
área de memória de cópia.

#### FT_MEMMOVE
copiar cadeia de bytes.

#### FT_MEMCMP
comparar cadeia de bytes.

## FUNÇÕES PARA CLASSIFICAÇÃO DE CARACTERES:
#### FT_ISALPHA
teste de caracteres alfabéticos.

#### FT_ISDIGIT
teste de caractere de dígito decimal.

#### FT_ISALNUM
teste de caracteres alfanuméricos.

#### FT_ISASCII
teste para caracteres ASCII.

#### FT_ISPRINT
teste de caracteres de impressão (incluindo caracteres de espaço).

#### FT_TOUPPER
conversão de letras minúsculas para maiúsculas.

#### FT_TOLOWER
conversão de letras maiúsculas para minúsculas.

## FUNÇÕES DE ENTRADA E SAÍDA:
#### FT_PUTCHAR_FD
saída de um caractere para determinado arquivo.

#### FT_PUTNBR_FD
saída inteira para determinado arquivo.

#### FT_PUTSTR_FD
string de saída para determinado arquivo.

#### FT_PUTENDL_FD
string de saída para determinado arquivo com nova linha.

## FUNÇÕES DE LISTAS ENCADEADAS:
#### FT_LSTNEW
criar nova lista.

#### FT_LSTSIZE
contar elementos de uma lista.

#### FT_LSTLAST
encontre o último elemento da lista.

#### FT_LSTADD_BACK
adicionar novo elemento no final da lista.

#### FT_LSTADD_FRONT
adicionar novo elemento no início da lista.

#### FT_LSTDELONE
excluir elemento da lista.

#### FT_LSTCLEAR
exclua a sequência de elementos da lista de um ponto de partida.

#### FT_LSTITER
aplicar função ao conteúdo de todos os elementos da lista.

#### FT_LSTMAP
aplicar função ao conteúdo de todos os elementos da lista em nova lista.