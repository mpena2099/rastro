# Rascunhos de discussões

Textos das [Discussões](https://github.com/mpena2099/rastro/discussions), todos publicados. Uma seção por discussão, na ordem de publicação. A categoria vai na linha abaixo do título.

## Treino: casos que pareceram ambíguos

Categoria: Q&A

O treino mostra casos de resposta conhecida: anãs já catalogadas, estrelas comuns e fontes que a Fase 3 rejeitou por artefato ou por movimento fraco. A resposta vem do catálogo, mas nem sempre ela é a leitura mais natural das imagens.

Quero saber onde o gabarito parece errado. Uma anã conhecida que não se mexe na animação, um rejeitado que parece um movimento limpo, uma contraparte no Gaia que não bate com a fonte do recorte. O número do caso e a posição (RA, Dec) bastam: são fontes públicas do CatWISE.

Se o gabarito estiver errado, o caso sai do treino. Se a pista estiver fraca, ela melhora. Os dois ajudam mais do que qualquer caso novo.

Perguntas: qual caso te deixou em dúvida, e o que as imagens mostravam?

## Qual campo do céu rodar depois

Categoria: Ideas

O `python -u pipeline.py --proximo` escolhe sozinho o próximo campo, por `src/campos.py`. O céu é dividido em blocos de 5 x 5 graus alinhados ao primeiro campo (RA 148 a 153, Dec +18 a +23), e a ordem é a distância a ele. Pula bloco já feito e bloco com latitude galáctica abaixo de 20 graus, onde a confusão de fontes é grande demais.

A ordem atual é geográfica, não científica. Uma região muito estudada já teve as anãs mais fáceis catalogadas. Um campo longe do plano tem menos estrelas de fundo, mas também menos anãs por grau quadrado.

Perguntas: qual região você rodaria primeiro, e por quê? Vale a pena priorizar pela cobertura das listas de anãs, pela profundidade do CatWISE ou por algo que o Backyard Worlds já varreu?

## Listas de anãs que faltam na Fase 4

Categoria: Ideas

A Fase 4 descarta quem já é conhecido. Depois do SIMBAD, cruza os candidatos com 11 listas de anãs frias do VizieR (Karpov+2025, Kirkpatrick+2021 e 2024, Meisner+2020, Best+2018, Reylé 2018, Smart+2019, Skrzypek+2016, Carnero Rosell+2019) e com as 3.086 candidatas L/T de Schneider+2026, que ainda não estão no VizieR. A lista fica em `CATALOGOS_ANAS`, no `config.py`.

Ela cresceu por necessidade. O melhor candidato da primeira varredura já estava publicado como L5 fotométrica em Karpov+2025, que o SIMBAD ainda não tinha absorvido, e a lista entrou no cruzamento. Deve haver outras assim.

O que serve: o identificador da tabela no VizieR e a época das posições. Lista que ainda não está no VizieR também serve, se tiver nome, RA e Dec.

Perguntas: qual lista você sente falta? Alguma já te fez perder tempo com um candidato conhecido?

## Para onde mandar um candidato confirmado

Categoria: Q&A

O app já monta tudo para enviar um candidato: a conferência "Pode enviar", o resumo em inglês e o registro da resposta. Falta o destino.

Os projetos Backyard Worlds (Planet 9, Cool Neighbors e Binaries) estão hoje sem dados no Zooniverse, e não sei se aceitam achados feitos fora do site. As outras saídas que vejo são perguntar no fórum Talk do projeto ou escrever direto a um autor de lista recente, como Karpov et al. (2025) ou Schneider et al. (2026).

Perguntas: você já mandou um candidato a anã marrom para alguém de fora? Para quem, e o que pediram junto?

## Apresente-se

Categoria: General

Este espaço é para quem chegou agora. Conte o que te trouxe ao projeto: curiosidade por anãs marrons, vontade de aprender Python com um problema de verdade, ou os dois.

Também vale dizer o que você usa: sistema operacional, se já rodou o pipeline, se só abriu o treino online. Isso ajuda a saber onde o projeto trava para quem chega.

Perguntas: de onde você veio, e o que gostaria de ver no projeto?
