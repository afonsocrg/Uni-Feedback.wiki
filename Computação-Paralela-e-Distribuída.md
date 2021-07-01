Fenix: [Pre-MEPP](https://fenix.tecnico.ulisboa.pt/cursos/meic-a/disciplina-curricular/283003985068072) | [Pos-MEPP](https://fenix.tecnico.ulisboa.pt/cursos/meic-a/disciplina-curricular/564478961778795)

---
Históricamente, esta cadeira sobre algoritmos paralelos tem dificuldade em arranjar bons problemas para paralelizar.
Há uns anos tentaram meter o sudoku paralelo (hint: dá merda, e todas as formas série são mais rápidas). Este ano, a parte "paralela" era o ser uma árvore, fora isso tinha muito pouco.
Em termos daquilo que ensinam (OpenMP e MPI) são coisas antiquíssimas.
O OpenMP foi completamente ultrapassado por coisas de work-stealing threadpools (see: rayon or Cilk).
O MPI não conheço propriamente substitutos. Contudo, o meio parece ter avançado para soluções mais especializadas, mas ainda relevantes e genéricas.
Em particular, é criminoso não ser abordado MapReduce. Eu pessoalmente defendo penas de prisão. Há décadas de investigação (e prática de indústria) sobre este tipo de abordagens, que são ideias que generalizam para além de coisas básicas de "queremos escalar isto". O MPI é uma cena demasiado flexivel para escalar como deve de ser (aside: o nosso projeto sem MPI fazia 4 alocações, com MPI fazia 50K, what's up with that).
Fiz a cadeira numa lógica de "vai ser um merda, mas eu conheço a merda e por isso dá pouco trabalho". Fazer CMU ou CNV acredito que seria igualmente mau, mas não conheço tão bem.