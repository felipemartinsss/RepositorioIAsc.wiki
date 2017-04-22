# Códigos em Prolog

**********
Instalação
**********

Se você está tentando executar o código-fonte do Prolog, não é difícil, as orientações abaixo 
são para instalar o GProlog no Ubuntu 14.04 e em seguida, carregar o programa.

$ sudo apt-get install gprolog

**********
 Execução
**********

Após instalar, abra o gprolog.

$ gprolog

Em seguida, baixe o código-fonte _kb_book_recommendations.pl_ do repositório, coloque-o na sua pasta de trabalho em que o gprolog foi aberto e digite o código a seguir:

| ?- consult('kb_book_recommendations.pl').

Feito isso, você já pode realizar consultas ao programa.

Por exemplo, quais livros eu recomendaria para a Regina:
| ?- recommend(felipe, regina, Book).

Book = 'Eu, robo' ? a

Book = 'Casais inteligentes enriquecem juntos'

no

Observe que o programa recomendou apenas dois livros porque eram os únicos que eu li e ela não.
Esse recomendador é bem simples, não considera quão parecidos somos, foi apenas para apresentar 
o que é o Prolog no blog IAsc.