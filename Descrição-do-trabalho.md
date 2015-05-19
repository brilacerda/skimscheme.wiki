Obtenha o interpretador que está disponível no endereço
http://github.com/fernandocastor/skimscheme. Esse interpretador tem como
alvo um sub-conjunto mínimo da linguagem Scheme, um dialeto de LISP.
Para fazer o projeto, é necessário ter uma ideia geral sobre como
funciona a linguagem Scheme. Um tutorial introdutório muito útil sobre a
essa linguagem está disponível no endereço
http://www.cs.hut.fi/Studies/T-93.210/schemetutorial/. Além disso, há
vários implementações disponíveis na Web que podem ser usadas para
aprender o básico sobre a linguagem. Recomenda-se o uso do DrRacket
(http://racket-lang.org/download/) em modo R5RS ou R6RS. 

O interpretador que você usará como base consiste em quatro arquivos,
LispVal.hs, SSInterpreter.hs, SSParser.hs, SSPrettyPrinter.hs. Depois
que tiver se familiarizado com Scheme. Compile e execute o
interpretador, usando-o para rodar programas Scheme simples. Enquanto
fizer isso, estude cuidadosamente o funcionamento dos arquivos
LispVal.hs, SSPrettyPrinter.hs e SSInterpreter.hs (SSParser.hs não
precisa ser alterado ou mesmo entendido para fazer o projeto). Abaixo 
é apresentado um programa simples que pode ser executado por esse 
interpretador. 

(begin 
  (define f 
    (lambda (x) (+ x 10))
  ) 
  (define result 
    (f (car '(50 34 567 433 22 23 2345 "ok" (6 87 6))))
  ) 
  result
)

Esse programa funciona em três passos. Primeiro, cria uma função que
soma 10 ao argumento recebido quando é chamada e guarda o resultado na
variável chamada "f". Em seguida, o programa aplica a função guardada em
"f" ao argumento 50 e guarda o resultado dessa operação na variável
"result". Esse argumento, 50, é a cabeça de uma lista que contém
números, um string e uma lista de números como elementos. Finalmente, o
programa devolve o valor de "result". Pode ser executado pelo
interpretador da seguinte maneira (via linha de comando):

$ ./SSInterpreter "(begin (define f (lambda (x) (+ x 10))) (define result (f (car '(50 34 567 433 22 23 2345 \"ok\" (6 87 6))))) result)"
60
[("*",<native procedure>),("+",<native procedure>),("-",<native procedure>),("boolean?",<native procedure>),("car",<native procedure>),("cdr",<native procedure>),("f",lambda ((x) (+ x 10))),("list?",<native procedure>),("number?",<native procedure>),("result",60)]

Depois que o programa é executado, o resultado devolvido é impresso
(número 60) e, logo em seguida, é impresso o estado do programa, para
fins de depuração. Note que os valores de "f" e "result" aparecem como
elementos do estado. 

Com base nas ideias utilizadas na implementação desse interpretador,
estenda esse interpretador para implementar algumas funcionalidades
adicionais da linguagem Scheme. Onde aplicável, extensões devem se
comportar conforme definido pela especificação da linguagem Scheme R5RS
(http://www.schemers.org/Documents/Standards/R5RS/r5rs.pdf).
Especificamente, você deve implementar as seguintes construções:

   - Uma função condicional  "if", como o if-then-else de Haskell (Seção
   4.1.5 da especificação de Scheme). 

   - Chamadas recursivas de funções (Seção 4.1.3 da especificação de
   Scheme).

   - Variáveis locais usando a função "let". Como esperado, variáveis
   declaradas em escopos mais externos devem ser escondidas por
   variáveis locais homônimas declaradas em escopos mais internos. Você
   pode definir a função "let" tanto nativamente, em Haskell, quanto em
   Scheme, como se fosse uma função de biblioteca (Seção 4.2.2 da
   especificação de Scheme). 
 
   - Uma função "set!" para mudar o valor de uma variável pré-existente, 
     seja ela global ou local. A função deve falhar caso a variável ainda não 
     tenha sido definida, global ou localmente.
   
   - Comentários no código, fugindo um pouco da especificação de Scheme.
     É necessário apenas definir uma função "comment" que é ignorada 
     pelo interpretador em tempo de execução. 

   - A função "cons" para criar uma lista a partir de uma cabeça
   e de uma lista (analogamente ao operador ":" de Haskell). 

   - A função "lt?" que compara dois números e devolve true (ou
   #t) caso o primeiro seja menor que o segundo e #f (ou false) caso
   #seja maior ou igual.

   - Uma função "/" para realizar a divisão inteira entre
   números e uma função "mod" que forneça o resto da divisão inteira.
   Você pode definir essas funções tanto em Scheme quanto em Haskell.

   - Uma função eqv? para verificar equivalência entre valores. Veja
   Seção 6.1 da especificação de Scheme para ter uma noção sobre como
   ela funcionará. Tenha em mente, porém, que não é necessário fazer
   comparação por referência. Comparação por valor é suficiente.

   - Clausuras léxicas
   (http://en.wikipedia.org/wiki/Closure_(computer_science)). Por
   exemplo, considere o programa a seguir, que usa uma função que você
   precisará construir chamada make-closure:

(begin   
  (let ((i 1))
    (define f 
      (make-closure 
        (lambda (y) 
          (begin (set! i (+ i y)) i) 
        )
      )
    )
  )
  (define val1 (f 1))
  (define val2 (f 2))
  (+ val1 val2) 
)
  
No exemplo acima, o resultado da última linha (+ val1 val2) é o número
5. Uma clausura léxica é um lambda que captura variáveis locais
declaradas em escopos mais externos. Quando uma clausura é criada, é
devolvido um lambda junto com essas variáveis, o que garante que o
lambda pode ser executado mesmo que essas variáveis tenham saído de
escopo. No exemplo acima, a variável `i' é local mas a clausura criada
através da chamada a `make-closure' a captura e com o valor que ela 
tinha no momento em que `make-closure' é chamada. Isso significa que a
clausura devolvida mantém uma cópia interna dessa variável que pode
ser lida e receber atribuições. O valor de (+ val1 val2) é o número 5 porque a primeira chamada (f 1) muda o valor da variável `i' (interna à clausura guardada em `f') para 2. A segunda chamada aumenta o valor de `i', só que esse `i' é independente da primeira clausura, o que significa que o valor 2 (o argumento passado para a função devolvida pela invocação a `f') é somado ao valor inicial de `i'. Uma vez que a clausura seja criada, os valores das variáveis capturadas mudam independentemente das variáveis originais, se estas ainda estiverem em escopo.

Uma clausura léxica é análoga a um objeto que tem apenas um método e
cujo estado consiste em suas variáveis locais mais as variáveis
capturadas de escopos mais externos. A função `make-closure' recebe
como argumento um lambda e devolve uma clausura léxica que captura as
variáveis locais necessárias à execução dessa clausura.

Vale ressaltar que situação análoga pode ocorrer com lambdas
regulares, como no exemplo abaixo:

(begin   
  (let ((i 0))
    (define f 
      (lambda (y) 
        (begin (set! i (+ i y)) i) 
      )
    )
  )
  (define val1 (f 1))
  (define val2 (f 2))
  (+ val1 val2) 
)

Neste caso, a função `make-closure' para criação de clausuras 
não está sendo invocada. Logo, invocações a `f' devem produzir um
erro caso não haja uma variável global chamada `i' no momento da 
invocação (porque o lookup por `i' falhará). Caso contrário, usará o valor 
dessa `i' global.

Mais informações sobre como implementar clausuras podem ser
encontradas aqui. Para esta parte do projeto, não é uma boa ideia
recorrer à especificação de Scheme porque esta não fala sobre
closures, focando, ao invés disso, em continuações, um conceito mais
complexo e mais poderoso.


Além do interpretador, a equipe deve construir pelo menos dez
programas corretos e que testem todas as funcionalidades implementadas
pelo interpretador. Esses testes devem incluir situações onde várias
funcionalidades são combinadas. Os programas desenvolvidos devem estar
disponíveis no momento da apresentação do projeto. Pelo menos um
desses programas deve implementar o algoritmo Quicksort
recursivamente e pelo menos dois devem usar clausuras léxicas.