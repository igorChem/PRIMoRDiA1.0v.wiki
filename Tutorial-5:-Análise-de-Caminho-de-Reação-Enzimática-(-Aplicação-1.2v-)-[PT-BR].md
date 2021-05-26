Nesse tutorial vai ser trabalho um exemplo prático de como o PRIMoRDiA pode ser explorado para o estudo de sistemas biológicos e seus principais processos. A grande força do PRIMoRDiA está nos descritores modificados para macromoléculas que disponibiliza e na automatização do processamento dessas propriedades eletrônicas. Vamos entrar com a estrutura eletrônica de um fragmento de uma sistema enzimático para uma pequena trajetória de reação e sairemos com um resumo estatístico da evolução dos descritores nesse processo. 

Abaixo um gif da trajetória de reação do exemplo que vamos trabalhar aqui

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/tuto5_1_2_00.gif)

# Introdução

Reações enzimáticas são na verdade reações químicas catalisadas por proteínas, que fazem com que transformações químicas ocorram em um tempo hábil para o funcionamento do metabolismo de organismos vivos. Portanto, as enzimas são componentes importantíssimos para a manutenção da vida, participando desde a replicação de DNA até a decomposição do açúcar. 

O estudo do mecanismo dessas reações é muito importante para o desenvolvimento de drogas, entendimento de metabolismo, mecanismos de doenças e replicação de micro-organismos e aplicações industriais dessas enzimas. Em um dos estudos do nosso grupo, foi com o mecanismo da reação catalisada pela triose-fosfato-isomerase (TIM), mais especificamente a etapa mostrada no esquema abaixo

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img0.png)

Nós utilizamos esse enzima para testar a eficácia dos descritores de caracterizar teoricamente essa reação, descrevendo as principais forças, interações e efeitos do ambiente. A TIM é uma das enzimas mais caracterizadas na literatura, é uma enzima central no caminho glicolítico da interconversão do 3-fosfato D-gliceroldeído (GAP em inglês) para o fosfato dihidroxiacetona, com grande eficiência.

Nesse tutorial nós vamos calcular os descritores para esse sistema em uma trajetória de reação obtida por simulação de QM/MM.

# Arquivos, input e execução

Os arquivos necessários para os cálculos desse tutorial estão na pasta [data_test/tutorial_1_2/Tutorial_5](https://github.com/igorChem/PRIMoRDiA1.0v/tree/master/data_test/tutorials_1.2/Tutorial_5). São arquivos de ".aux" e ".pdb", para as etapas do caminho de reação. Esse caminho de reação engloba somente 110 átomos, feito dessa forma para obter arquivos mais leves para o tutorial. A trajetória do scan foi obtida como explicado no tutorial do [easyhybrid](https://sites.google.com/site/gtkdynamo/tutorials/6---enzyme-reaction).

Para fazer as análises especiais para a reação enzimática nós vamos outro método de execução, que é sinalizado no PRIMoRDiA pela keyword "reaction" depois de "#RT" na primeira linha, ou seja, o Run Type passa para o modo de reação. Na pasta já tem o arquivo de input, que agora possui vários elementos importantes de citar, e está mostrado na figura abaixo

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img1.png)

É possível perceber que tem varias outras linhas com keywords antes não usadas e somente uma entrada de arquivo ".aux"
para rodar com a opção 3 de cálculo. Como esse é um cálculo para reação química, o PRIMoRDiA entende aquela entrada como valendo para todos os auxs na pasta que tenham o sufixo sinalizado, nesse caso no nosso input foi o sufixo "sys", rodando de "sys0.aux" até "sys14.aux", obedecendo o parâmetro "dimX". 

Vamos analisar os outros parâmetros do input

1. Segunda linha 
 * #PR:     flag para sinalizar que serão dados parâmetros para o PRIMoRDiA 
 * eband:   keyword sinalizando que o próxima parâmetro é um inteiro com o valor de energia de corte para considerar os orbitais moléculares
 * Rscript: Keyword importante par gerar os scripts de análise dos descritores durante a trajetória de reação
 * pymols:  keyword para o output de scripts para o Pymol

2. Terceira linha 
 * #Reaction: flag para sinalizar que vai ser passado parâmetros para análise de coordenada de reação
 * RC1:       keyword sinalizando que vais ser passado o número dos átomos que compõem a coordenada de reação
 * 98:        número do átomo de carbono (C1) do GAP 
 * 107:       número do átomo de hidrogênio (H1) ligado ao DHAP
 * 51:        número do átomo de oxigênio (OE2) do GLU

3. Quarta linha
 * #Reaction: flag para sinalizar que vai ser passado parâmetros para análise de coordenada de reação
 * dimX     : keyword para sinalizar que o pŕoximo valor na linha da o número de etapas da trajetória
 * 15       : número de etapas da trajetória

4. Quinta linha
 * #TRJ     : flag sinalizando que nessa linha serão passadas parâmetros para análise de trajetórias
 * residues : keyword que sinaliza que os próximos valores passados na linha serão números dos residuos do PBD para monitorar as propriedades

5. Sexta linha
 * 3      : opção de cálculo do PRIMoRDiA para macromoléculas
 * sys.aux: nome base para os arquivos, antes do ponto o prefixo sem o número que indica o frame, e depois do ponto a extensão do arquivo
 * none   : keyword sinalizando que nenhum métodos de dureza local foi pedido para cálculo da representação volumétrica, o que já não seria feito já que o valor de grid é zero
 * 0      : finura do grid para representação volumétrica, sempre deixar em zero até uma nova atualização do software
 * 10     : número máximo de orbitais moleculares de fronteira para ser utilizado se o método de combinação de orbitais for BD
 * sys.pdb: nome base para os arquivos de pdb, mesma lógica para os arquivos que contém a estrutura eletrónica
 * mopac  : nome do programa de onde foi calculada a estrutura eletrónica
 * 0      : parâmetro não relevante com grid 0
 * 0      : parâmetro não relevante com grid 0
 * 0      : parâmetro não relevante com grid 0
 * 0      : parâmetro não relevante com grid 0
 * EW     : Keyword para o método de combinação de orbitais moleculares

Com o input explicado, é só executar ele com o seguinte comando

`/path/to/primordia/PRIMoRDiA_1.2v_LINUX64 -f primordia.input` 

O programa deve terminar os cálculos sem problemas. Vamos seguir para próxima etapa e visualizar os resultados.

# Análise de resultados

Para analisar todos os descritores e outras propriedades de energia, o PRIMoRDiA cria um script para executar no R para gerar automaticamente gráficos dessas quantidades variando em função das etapas. Depois da execução deve aparecer arquivos com sufixo ".R", um deles com nome "sys0_reaction_analysis.R" e outro "sys0_residuos_analysis.R". Vamos executar o primeiro com o Rscript, como no comando abaixo

`Rscript  sys0_reaction_analysis.R` 

Depois desse comando, o R deve produzir diversos arquivos de imagem com propriedades globais e locais para cada átomo da coordenada de reação. Na figura abaixo é mostrado um desses arquivos com as propriedades globais

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img2.png)

No primeiro gráfico da figura acima HOF é o calor de formação  (heat of formation) que o Mopac calcula, e é uma das melhores formas de variação de energia em uma reação química simulada com método semiempírico. Lembrando que todas essas propriedades são em referência ao primeiro valor, ou seja, cada ponto uma variação ao estado inicial. Nessas simulações uma estrutura que normalmente se deseja determinar é a estrutura de transição, que é determinada pelo ponto máximo de variação de energia, nesse caso na penúltima etapa. No entanto, nesse nosso calculo com PM6, a área quântica foi bem menor do que a utilizada no na nossa publicação e o HOF não foi um bom indicador do estado de transição. Já a energia eletrônica mostra um primeiro máximo no ponto zero da coordenada de reação, que é o momento que o próton está a mesma distância do carbono e do oxigênio. Em geral, os outros descritores globais indicam um aumento da moleza química (softness) e consequente diminuição da dureza (hardness), aumento do potencial químico e da eletrofilicidade total indicam que o sistema tende a receber transferência de elétrons.

Na figura a baixo podemos conferir a variação de energia para mesma reação calculada com diversos métodos, publicado em um artigo na Journal of Chemical Information Modeling [[ref]](https://pubs.acs.org/doi/10.1021/acs.jcim.9b00860)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img6.png)

Na análise que foi publicada, boa parte dos métodos apresenta um estado de transição perto de -0.025 da coordenada de reação, quase no ponto de igual distância da transferência do próton, depois há uma vale, denotando um estado intermediário e depois mais um aumento de energia até outro vale no qual o produto deve se acomodar. Como visto na imagem acima, o PM6 é o método mais discordante em relação ao calor de formação. Na figura seguinte, nós mostramos os descritores para o átomo de oxigênio do resíduo GLU. No script gerado pelo PRIMoRDiA nós analisamos 9 propriedade por átomo da coordenada de reação. Para o oxigênio é interessante ressaltar algumas, como o decréscimo na densidade eletrônica, atingindo um mínimo no estado de transição e depois retomando o valor nos produtos. A carga parcial aumenta também, indicando que há uma transferência de elétrons do oxigênio para o carbono, e que depois o o sistema em volta faz uma "devolução" de carga para o oxigênio, mas que no final ainda fica com menos, já que agora o grupo carboxilico que pertence está protonado e portanto neutro. Já para a dureza local esse átomo apresenta comportamentos diferentes para cada tipo de método de cálculo, para interpretar o que cada um significa é importante entender cada modelo. Brevemente, a dureza baseada no LCP tem mais correção com o descritor global de dureza, indicando que esse tinha a propensão de interagir por processo duro-duro e depois foi diminuindo esse comportamento conforme foi transferindo carga. 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img3.png)

Os descritores para o carbono C1 estão na próxima figura. Tem bastante coisa interessante para analisar nesse caso. Primeiro, é interessante como para dois métodos de dureza o valor máximo condiz com o estado de transição e perfila muito bem a reação. Já que a interação dominante para transferência de prótons é a duro-duro, o carbono assume o valor máximo para esse descritor, em dois métodos mepEE e LCP. O método de dureza baseado no potencial de Fukui da a força exercida nos núcleos em respeito da varição do número de elétrons, o que ten una interpretação mais diferente da geral sobre dureza comum. 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img4.png)

Os descritores para o átomo transferido, o hidrogênio do DHAP (H1), se encontra na figura de baixo. Os descritores baseados nos orbitais moleculares, como electrophilicidade, nucleofilicidade e netfilicidade mostraram variação mas com valores muito baixos. Agora é interessante como a densidade eletrônica vai diminuindo, se tornando cada vez mais um próton, um hidrogênio carregado positivamente. A dureza local com maior ligação com as interações eletrostáticas ( MEP EE ), foi a que apresentou maior coerência com o processo, com um aumento das interações eletrostáticas pŕoximo ao estado de transição, diminui e atinge o máximo nos produtos, onde a carga parcial atinge o máximo, sendo que esse átomo tende a ser transferido pelo mesmo tipo de interação.

Como no Tutorial 3, vamos gerar imagens do descritores para alguns pontos da trajetória. O PRiMoRDiA escreve para cada arquivo um script de Pymol para automatizar a visualização dos descritores. Abra o Pymol e execute o arquivo com o prefixo "sys0" e sufixo ".pym", como na figura abaixo. 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img5.png)

Na figura abaixo o descritor de susceptibilidade de ataque eletrofílico (EAS), e um comando para carregar um PDB que já tinha na pasta, 7TIM.pdb, que contém o toda a proteína.

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img7.png)

As pŕoximas figuras foram resultado do processo de renderização no pymol para o descritor de dureza local com o segundo método disponível no PRIMoRDiA. O objeto com a proteína inteira foi colorido com os carbonos em verde e escondido todas as outras representação que não fossem cartoon para não atrapalhar a visualização do objeto com o descritor. Para a paleta escolhida o comando utilizado foi 

` spectrum b, white_yellow_orange_red_black, minimum=0.1,maximum=0.2 `

Esses valores podem sofrer pequenos ajustar para melhorar o destaque dos átomo com o maior valor de dureza. Depois, com o comando "ray" seguido do "png" as imagens foram salvas. 


![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img8.png)

A imagem abaixo é a dureza local para a primeira etapa da coordenada

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img9.png)

A imagem abaixo é a dureza local para a sétima etapa da coordenada

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img10.png)

A imagem abaixo é a dureza local para a última etapa da coordenada

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img11.png)

O PRIMoRDiA também escreve scripts especiais do R para a análise dos descritores para residos específicos, indicados no input, produzindo gráficos de barra com a média e o desvio padrão, como na figura abaixo para o descritor de eletrofilicidade, o mesmo que o NAS.

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img12.png)

E na próxima figura para a nucleofilicidade, ou descritor EAS

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img13.png)

Também, é acompanhado a variação desses valores durante a trajetória com o cálculo de médias móveis, como na figura abaixo é mostrado para densidade eletrônica em cada resido 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img14.png)

Na figura abaixo é mostrado para o primeiro método de dureza local 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img15.png)

E em seguida as médias móveis para moleza local

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_5/wiki_images/img16.png)

Podemos ver como a densidade eletrônica e a moleza local no LIG, o substrato, aumenta. Nessa estrutura de transição formada no produto da nossa simulação, o substrato forma uma ligação dupla quando o próton é doado, e como os descritores indicam o carbono e a moléculas receberam doação de carga. O aumento da moleza pode significar que agora com a dupla formada essa molécula tem maior propensão de formar ligações covalentes através de sobreposição de orbitais moleculares e também transferir carga. 

Considerações finais

Há diversas análises que podemos fazer baseados nos descritores de reatividade, que por sua vez também são numerosos, para cada átomo envolvido e para cada resíduo. O PRIMoRDiA fornece uma forma automática de dispor todos esses resultados da forma mais pronta para análise possível. 


