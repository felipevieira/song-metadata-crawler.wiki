# Projeto - Metodologia Científica 2020.1
Este documento descreve as principais diretrizes a serem seguidas durante o desenvolvimento do projeto da disciplina de Metodologia Científica do curso de Ciência da Computação (UFCG).

## Visão Geral
O projeto da disciplina visa o exercício das práticas de metodologia científica discutidas dentro e fora de sala de aula durante o curso da disciplina. Em especial, espera-se que os alunos sejam capazes de realizar análises descritivas e inferenciais sobre um conjunto de dados previamente coletado, de forma que sejam respondidas perguntas de pesquisa escolhidas pelos próprios alunos. Ao final da análise, deseja-se ainda que os resultados obtidos durantes as etapas anteriores sejam reportados em forma de artigo científico.

## Objetivos
O desenvolvimento desse projeto possui os seguintes objetivos específicos:

* Compreensão do contexto geral no qual os dados analisados se encontram (dados musicais);
* Coleta de um subconjunto dessas informações, sendo esta auxiliada por uma ferramenta (_crawler_) disponibilizada aos alunos;
* Definição de perguntas de pesquisa a serem respondidas mediante análise;
* Aplicação de técnicas de análise descritiva e inferencial, visando a obtenção de respostas para as perguntas de pesquisa;
* Escrita de um artigo científico reportando os resultados encontrados.

## Coleta de Dados
A coleta dos dados será auxiliada pelo [Song Metadata Crawler](https://github.com/felipevieira/song-metadata-crawler). Esta ferramenta, uma vez devidamente configurada de acordo com sua documentação, permite que sejam obtidos metadados de músicas armazenadas no [MusicBrainz](https://musicbrainz.org/), uma das maiores enciclopédias abertas para informações musicais.

Muito embora sejam fornecidos [alguns exemplos de amostras de dados obtidos mediante manipulação do crawler](https://github.com/felipevieira/song-metadata-crawler/tree/master/samples), recomenda-se que os próprios alunos manipulem a ferramenta (e seus filtros suportados - ver documentação do crawler) para criar suas próprias bases de dados personalizadas. **Importante!** Após realizar o crawling dos seus dados personalizados, certifiquem-se que um número razoável de músicas foi obtido, pois a base de dados MusicBrainz ainda possui poucas informações sobre contextos musicais específicos, como é o caso da própria música brasileira. Um número muito reduzido de músicas pode resultar em uma fraca generalização das respostas encontradas para as perguntas de pesquisa.

## Perguntas de Pesquisa
Os dados escolhidos para análise devem servir como base para a definição das perguntas de pesquisa. Os alunos devem fazer uso de técnicas de análise estatística para buscar respostas para questionamentos como:

1. Quais foram os **tons mais usados** por artistas de **pop/rock** durante os **anos 80**? Houve diferença da **década de 1980** para a **década de 1990**?
2. O **BPM** (beats per minute) de uma **música eletrônica** exerce influência sobre o quão dançável (**danceability**) essa música é?
3. Pode-se afirmar que as músicas de **heavy metal** ficaram mais **energéticas** com o passar das décadas?
4. Uma vez conhecidas as **características acústicas** de uma música, é possível **estimar** o quão viva (**liveness**) uma música é?

Essa lista de perguntas não é exaustiva e deve se adaptar à natureza dos dados coletados por cada grupo. Espera-se que cada projeto responda de 4 a 6 perguntas de pesquisa.

## Análise
As perguntas de pesquisa definidas por cada grupo devem ser respondidas por intermédio da aplicação de técnicas de análise estatística descritivas e inferenciais. A análise descritiva resume-se à sumarização de uma amostra populacional e pode ajudar a responder a perguntas como a #1 sugerida na seção anterior. Por outra lado, o objetivo da análise inferencial é generalizar comportamentos de uma população, tendo como base a maneira como uma amostra dessa mesma população se comporta. No nosso caso, analisando-se uma amostra de músicas eletrônicas, podemos verificar como a influência BPM-danceability se comporta, podendo então generalizar esse mesmo comportamento para todas as outras músicas, respondendo assim a pergunta #2.

Sendo assim, é esperado que os alunos usem métodos estatísticos (e.g., estatística descritiva, intervalos de confiança, regressão linear) para responder suas perguntas de pesquisa. 
**Importante**! Grupos que optarem pela aplicação de técnicas de regressão linear devem verificar também a eficácia dos modelos criados. Isso implica na utilização de alguma métrica de erro (e.g., MAE - _Mean Average Error_, MSE - _Mean Squared Error_, RMSE - _Root Mean Square Error_) que consiga medir o quão as estimativas geradas pelos modelos estão próximas da linha de regressão (i.e., o quão bem o modelo é capaz de estimar variáveis de saída).

## Escrita de Artigo

Todos os resultados obtidos durante o desenvolvimento do projeto devem ser reportados na forma de um artigo científico. Os alunos devem utilizar a experiência adquirida durante as atividades da disciplina de Metodologia Científica para discernirem sobre a melhor estrutura que documento deve ter. Além de estudos relacionados à temática escolhida, espera-se que os alunos descrevam as perguntas de pesquisa e toda a metodologia de análise empregada, incluindo aí tanto a natureza dos dados análisados quanto os métodos estatísticos empregados. Por fim (e não menos importante), devem ser elencadas todas as respostas encontradas durante a fase de análise, seguidas de uma breve conclusão a respeito do estudo realizado.

Os ramos da Computação Musical e Recuperação de Informações Musicais (MIR) possuem algumas conferências bastante influentes e cujas publicações podem ser usadas como modelos de artigo científicos. Abaixo segue uma lista não-exaustiva dessas conferências (lista completa pode ser encontrada [aqui](http://conferences.smcnetwork.org/)):

* [The International Society for Music Information Retrieval (ISMIR)](https://www.ismir.net/) 
* [Sound and Music Computing](http://www.smcnetwork.org)
* [Simpósio Brasileiro de Computação Musical](https://www.sbc.org.br/2-uncategorised/1811-sbcm-simposio-brasileiro-de-computacao-musical)

## Avaliação

Os projetos serão avaliados de acordo com a qualidade dos resultados reportados. Isso inclui, dentre outros fatores:

* Coleções de dados personalizadas e grandes o bastante para permitir a generalização dos resultados;
* Perguntas de pesquisa bem concebidas, e cujas respostas despertem discussões frutíferas;
* Análises completas e coerentes. Devem ser escolhidos os métodos estatísticos corretos para cada natureza de pergunta;
* Artigos científicos bem escritos, reportando de maneira objetiva todas atividades desenvolvidas.