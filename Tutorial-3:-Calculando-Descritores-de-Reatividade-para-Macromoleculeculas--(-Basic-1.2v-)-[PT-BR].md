Assim como na aproximação de orbitais congelados, FOA, nesse tutorial vamos explorar dois métodos de combinação de orbitais de fronteira para o ajuste desses descritores para macromoléculas. Para os cálculos, vamos utilizar um polipeptdeo recorrente em testes, a TRP-cage, que teve a estrutura eletrônica obtida usando métodos semiempiricos implementados no MOPAC, incluindo o método de escalonamento linear MOZYME. 

Assuntos abordados nesse tutorial:
* Cálculo dos descritores usando nossos métodos de banda dos orbitais de fronteira.
* Uso de pacote gráfico do Pymol para visualização e geração de imagens de alta qualidade para os descritores condensados 
* Demonstração dos descritores condensados por resíduos
* Representação volumétrica para esses descritores, em especial para regiões limitadas definidas pelo usuário
* Análise de densidade de estados de energia

Abaixo uma imagem ilustrativa da dureza química ( método baseado no potencial químico local ) para a TRP-Cage. 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/cover.png)

Esse tutorial faz parte do conjunto básico feito para explorar as funcionalidades do lançamento estável 1.2v
Tutorial em desenvolvimento. Erros, instabilidades e dúvidas, por favor, mandar para barden.igor@gmail.com

Confira nossos trabalhos para saber mais sobre como esses descritores foram desenvolvidos e como podem ser aplicados em sistemas reais:

1. Grillo, I. B., Urquiza‐Carvalho, G. A., Chaves, E. J. F., & Rocha, G. B. (2020). Semiempirical methods do Fukui functions: Unlocking a modeling framework for biosystems. Journal of Computational Chemistry, 41(9), 862-873.

2. Grillo, I. B., Urquiza-Carvalho, G. A., Bachega, J. F. R., & Rocha, G. B. (2020). Elucidating Enzymatic Catalysis Using Fast Quantum Chemical Descriptors. Journal of Chemical Information and Modeling, 60(2), 578-591.
# Introdução

O PRIMoRDiA é um programa que foi desenvolvido desde o início para o cálculo de descritores de reatividade para grandes moléculas com relevância para sistemas biológicos, mais especificamente proteínas e fragmentos de DNA/RNA. Essas moléculas são biopolímeros e possuem tem uma estrutura eletrónica peculiar, com vários orbitais moleculares com energias similares as do HOMO e LUMO e com distribuição espacial relevante para processos químicos que envolvam esses sistemas. 

# Arquivos, input e execução

Os arquivos necessários para realizar o tutorial estão na pasta [data_test/tutorial_1_2/Tutorial_3](https://github.com/igorChem/PRIMoRDiA1.0v/tree/master/data_test/tutorials_1.2/Tutorial_3) deste repositório. Os arquivos correspondem a outputs programa mopac de cálculos feitos com método semi-empírico PM7, um com método de escalonamento linear mozyme [2jof_PM7_lmo.aux](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/2jof_PM7_lmo.aux), e sem esse método [2jof_PM7.aux](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/2jof_PM7.aux). Para cada um desses arquivos tem um arquivo de PDB, que são exatamente iguais em conteúdo e contém as informações relevantes ao biopolímero que vai ser utilizado pelo PRIMoRDiA para escrever descritores e representações especiais. Esses PDBs são baseados no que pode ser encontrado pelo código [2JOF](https://www.rcsb.org/structure/2JOF). A representação em cartoon desse polipeptideo se encontra abaixo

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img1.png)

Para gera facilitar a geração de input a partir desses arquivos vamos usar o seguinte comando

`/path/to/PRIMoRDiA/PRIMoRDiA_1.0v_LINUX64 -input -op 3 -p mopac -lh LCP`

Deve ser gerado um arquivo de nome primordia.input igual ao mostrado abaixo 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img2.png)

A primeira keyword encontrada no arquivo é "#RT normal" para indicar que o Run Type ( tipo de cálculo ) é do tipo comum esperado para a execução do PRIMoRDiA. O keyword "#PR" indica os que as próximas entradas na linha são parâmetros especiais, que no caso, por hora, é "eband" e "1", indicando que o limite para considerar orbitais moleculares em relação HOMO-LUMO é de 1eV. As duas linhas que começam com o inteiro "3", indicam a opção de cálculo do PRIMoRDiA especial para macromoléculas, e que contém argumentos posicionais obrigatórios explicado a baixo para a primeira linha

1. "3"           : Indica a opção de cálculo dos descritores para o PRIMoRDiA
2. "2jof_PM7.aux": Nome do arquivo de output que contém a informação de estrutura eletrônica
3. "LCP"         : Keyword para opção de dureza local para ser calculada na versão volumétrica 
4. "0"           : Granularidade dos arquivos de cube a serem gerados para os descritores volumétricos, zero indica que esses cálculos de grid não serão gerados.
5. "0"           : Número máximo de orbitais moleculares a ser utilizados pelo método BD
6. "2jof_PM7.pdb": Nome do PDB com as informações de referência
7. "0"           : Coordenada do eixo x para o centro da caixa a ser gerado para os descritores voluemétricos
8. "0"           : Coordenada do eixo y para o centro da caixa a ser gerado para os descritores voluemétricos
9. "0"           : Coordenada do eixo z para o centro da caixa a ser gerado para os descritores voluemétricos
10. "0"          : Tamanho do lado da caixa a ser gerada a partir do centro dado pelas coordenadas acima 
11. "EW"         : Keyword para sinalizar o método de cálculo de descritores para macromoléculas ponderado por energia

Para a produção de arquivos de cube, com dados volumétricos, é possivel limitar uma área de cálculo, para obter uma definição maior com menor custo computacional. Para isso é necessário definir um caixa onde o grid vai ser calculado, onde o centro e o tamanho é dado no arquivo de input, como foi indicado acima. 

O PRIMoRDiA tem implementado dois métodos para combinar esse orbitais moleculares:

1. Band Density ( BD: sigla e Keyword utilizada dentro do programa )
2. Energy weighted ( EW: sigla e Keyword utilizada dentro do programa )

O primeiro é inspirado no cálculo de densidade eletrónica, só que considerando uma parte limitada dos orbitais moleculares a partir do HOMO, para os ocupados, e LUMO para os virtuais. O segundo é uma combinação que é ponderada pela diferença de energia dos orbitais moleculares dos orbitais de fronteira HOMO-LUMO. Há um limite para considerar esses orbitais que é definido por um valor de corte de energia definido pelo usuário. 

Vamos editar o arquivo de input para que a primeira entrada rode com o método BD e a segunda rode com uma caixa definida para os descritores volumétricos. Nesse exemplo vamos definir o centro da caixa nas cordenadas do nitorgênio da cadeia lateral do resíduo TRP_6, como mostrado a baixo no arquivo PDB 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img3.png)

Vamos modificar manualmente o input com esses dados de coordenada e tamanho de caixa 10 angstroms, com o input ficando assim

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img4.png)

Finalmente, com esse input podemos colocar o programa para rodar com o seguinte cálculo 

` /path/to/PRIMoRDiA/PRIMoRDiA_1.0v_LINUX64 -f primordia.input `

O programa deve finalizar a sua execução sem erros e produzir vários arquivos no diretório, com extensão ".cube', ".pym", ".lrd" e etc. Vamos explicar os arquivos com os resultados de descritores e como analisa-los na próxima secção do tutorial.

# Análise de resultados

Dos resultados produzidos temos os descritores globais, locais em representação condensada ( arquivos ".lrd" ), locais em representação volumétrica ( arquivos ".cube" ) e locais condensados escritos em PDB (nas pastas "RD_PDB"). Para macromoléculas é interessante obervar os descritores globais mais por uma questão de acompanhamento da normalidade do cálculo quântico executado, pois os processos nesses sistemas tendem a ser somente locais, tendo pouca relevância a tendência de uma proteína inteira de transferir ou receber elétrons. Por isso vamos passar a análise do arquivo "primordia.global". 

Para esse lançamento estável do programa, PRIMoRDiA 1.2v, a principal modificação é a consolidação dos scripts de automatização de análise e produção de resultados com qualidade de publicação, usando o pacote gráfico Pymol e o pacote estatístico R. Por isso, nos próximos passos do tutorial vai ser focado a produção de imagens a partir desses scripts. 

## Descritores locais condensados

Descritores locais são funções matemáticas dependente de coordenadas espaciais, descrevendo as tendências de um certo ponto no espaço molecular. No caso dos descritores condensados, esses valores são particionados para cada centro atômico, simplificando a interpretação dos resultados, e para o caso de grandes sistemas, tornando a visualização mais clara, já que a representação volumétrica para sistemas de proteínas e afins pode ficar bem poluída. No entanto, esse tipo de representação pode ser bem complicada de trabalhar, já que é uma lista de valores por átomos, ou seja, uma tabela que pode ser significativamente grande para macromoléculas. Pensando em facilitar a análise dessas resultados, o PRIMoRDiA escreve um arquivo de PDB para cada descritor calculado com os valores no campo do b-factor, e assim podemos usar o pacote gráfico Pymol para visualizar os descritores colorindo os átomos com uma paleta customizada. Para operar o Pymol mais automaticamente possível, o PRIMoRDiA escreve um arquivo de script com o sufixo  "_pymols_pdb.pym", com um exemplo de sua estrutura mostrado abaixo. 

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img5.png)

Esse arquivo tem comandos para executar no Pymol, modificando parâmetros de visualização, e para carregar os PDBs com os descritores. Além disso ele já executa algumas paletas de cores, sendo que uma vai sobrepondo a outra, mas servem para o usuário pegar e escolher uma ou modificar seus parâmetros e cores. Abra o seu Pymol, e como na figura abaixo, execute o comando 

`@2jof_PM7_pymols_pdb.pym`

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img6.png)

E o resultado de ser como na figura seguinte, onde o Pymol vai carregar todas as estruturas e pintar os átomos baseados nos descritores usando o último comando desse script.

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img7.png)

Na próxima imagem nós mostramos o Pymol com somente um dos objetos ativos, o 2jof_PM7_EAS, e mostrando o comando a ser executado no terminal, que foi selecionado/copiado a partir de um daqueles que foi executado quando o script foi chamado.

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img8.png)

Depois de executar esse comando no Pymol o resultado é o da imagem seguinte, onde já é mostrado que os átomos de algumas cadeias laterais estão selecionados, já que somente a estrutura secundária está em evidência. com o seguinte comando no Pymol 

`show sticks, sele` 


![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img9.png)

Os átomos e ligações entre os mesmos serão mostrados na representação de sticks, resultando na figura seguinte, mostrando a estrutura pintada baseada nos valores de suscetibilidade a um ataque electrofílico, ou o mesmo que nucleofilicidade. Onde a cor azul está mais escuro é onde os valores são maiores, é possível alterar esses valores de máximo e mínimo bem como as cores também. Na figura abaixo é possível observar na área de execução de comandos do Pymol o comando "ray". Escreva o mesmo e execute.

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img10.png)

O resultado do comando "ray" aparece logo abaixo, com a estrutura renderizada e como mostra na figura, na área de execução de comandos tem "png trp_nucleophilicity.png" que escreve um arquivo de imagem do tipo png.

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img11.png)

A imagem resultante do comando anterior deve ser similar a figura seguinte

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img12.png)

Esse processo de colorir os átomos, renderizar e salvar essas imagens pode ser repetido para todos os outros descritores. Para os descritores de dureza local é interessante utilizar outros modos de ray tracing. Para próxima imagem mostrada, foi ativado no pymol o objeto 2jof_PM7_hardness_B, e executado os seguintes comandos no pymol

`set ray_trace_mode=1`

`show sticks`

`set spectrum b,white_yellow_orange_red_black,minimum=0.1,maximum=0.2`

`ray`

`png 2jof_hardneess_B.png`

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img13.png)


Dureza local mostra as regiões do sistema que estão mais propensas a interagir através de forças de natureza eletrostática. A aproximação utilizada foi a que é baseada na parte da interação eletron-eletron do hamiltoniano, ou seja, ligado diretamente com a contribuição energética das interações eletrostáticas que ocorrem em volta do ponto em que o descritor está sendo avaliado. 

Para imagem seguinte o "ray_trace_mode" foi configurado para o valor "0", novamente, para mostrar a carga parcial nos átomos da TRP, com os seguintes comandos dentro do Pymol,

`set ray_trace_mode=0`

`show sticks`

`set spectrum b,blue_white_red,minimum=-0.5,maximum=0.5`

`ray`

`png 2jof_mep.png`


![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img14.png)


## Descritores por resíduos

Para macromoléculas biológicas há diversas análises focadas em propriedades e estáticas em função dos monomeros que os compoem. Na grande maioria, esses sistemas são proteínas que são compostas de fragmentos de amino-ácidos, chamados de resíduos de amino-ácidos. Da mesma forma que já apresentamos os descritores condensados para os átomos, é interessante analisar esses valores para cada um desses fragmentos do sistema. PRIMoRDiA utiliza as informações do PDB para somar os descritores dos átomos por residuo e escrever em um arquivo formatado, como na figura abaixo

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img29.png)

Esses dados podem ser facilmente selecionados/copiados e transferidos para uma tabela de excel/libreoffice, como é exemplificado na figura seguinte. Para uma dada trajetória, de dinâmica molecular ou coordenada de reação, valores para residuos especificos podem ser reunidos e analisados durante esses processos. Mais sobre isso é exemplificado no Tutorial 5.  

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img30.png)

## Descritores locais Volumétricos 

Os descritores com representação volumétrica segue a mesma lógica de visualização que os outros dois últimos tutoriais. A diferença, no caso dos cálculos específicos para macro moléculas, através dos métodos BD e EW, é na seleção e combinação dos orbitais moleculares. Para automatizar a visualização dos descritores básicos em representação volumétrica, o PRIMoRDiA escreve um script semelhante ao da figura abaxo, que é para a entrada 2jof_PM7_lmo.aux

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img15.png)

Para a outra entrada, 2jof_PM7.aux, também foi escrito um script desses, que deve ser executado no Pymol, como na figura abaixo

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img16.png)

Depois da execução desse script, todos os arquivos cubes devem ser carregados, objetos de volume criado e as cores e opacidade ajustados. O resultado na tela pode parecer bem confuso, mas é possível desativar os objetos e deixar ativo somente o da estrutura da proteína, e os descritores de susceptibilidade a ataque eletrofilico (EAS sigla em inglês), e de suscpetibilidade ao ataque nucleofilico (NAS sgila em inglês), como mostrado na figura abaixo. 

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img17.png)

Ainda na última figura, é mostrado alguns átomos selecionados, aqueles em que os volumes foram renderizados, que é possivel selecionar clicando na região da cadeia principal. Usando os comandos para mostrar sticks para os objetos selecionados, como já feito nesse tutorial.
Nas próximas figuras é mostrado os comandos executados no pymol para renderizar (draw 1000, 900, antialias=2) e salvar a imamgem (png trp_dual.png)

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img18.png)

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img19.png)

A imagem resultante está mostrada a baixo, do descritor dual, ou também chamado nos nossos trabalhos de netfilicidade, pois denota a reatividade líquida local entre nucleofilicidade e eletrofilicidade.

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img20.png)

Para analisar a dureza local, calculada com o método LCP, baseado no potencial químico local, os outros objetos de volume devem ser desativados e o 2jof_PM7FOA_hardness, como na figura abaixo. Para ajustar as superfícies de renderização e suas opacidades, tem que clicar no 'volume' nos botões disponíveis na janela do Pymol que fica a direita da linha de comando. Vai aparecer uma janela com os pontos coloridos posicionados em um painel de duas coordenadas, a do valor e da opacidade. Com o mouse é possível mudar os valores e aprimorar a visualização do descritor. 

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img21.png)

Na figura abaixo é mostrado um exemplo de modificação, adicionando uma terceira superfície de cor magenta, com valores e opacidades modificadas. Esses valores podem ser configurados pela linha de comando, como é feito pelo script escrito pelo PRIMoRDiA. 

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img22.png)

Usando novamente o comando "draw" e "png", como nos exemplos anteriores, a imagem abaixo pode ser renderizada e salva. 

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img23.png)

A produção desses descritores tem um custo computacional que escala na terceira potencia com o tamanho do grid. E para sistemas moleculares bem maiores que moléculas orgânicas comuns, com até 30 a 50 átomos, o tamanho da caixa padrão faz com as voxels fique bem espaçadas, perdendo a resolução. A solução seria usar um tamanho de grid maior, que torna o cálculo computacionalmente bem custoso. 
Uma função que pode ser de grande utilidade para sistemas grandes, principalmente sistemas enzimáticos, é calcular esses descritores para uma caixa cubica de tamanho limitado para comprender uma região de interesse. Isso foi feito para a segunda entrada do input desse tutorial, 2jof_PM7_lmo.aux, com uma caixa de lado de 10 angstrons centrada no nitrogênio da cadeia lateral do residuo TRP-6. Os resultados podem ser visualizados no Pymol como no caso anterior, abrido o Pymol e executando na área de linha de comando do Pymol o seguinte comando

`@2jof_PM7_lmo_pymols.pym`

O resultado no Pymol pode ser conferido na figura abaixo

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img24.png)

Para demonstrar o limite da caixa, nós desativamos os objetos de volume e colorimos o objeto 2jof_PM7_lmoFOA_cube com a cor vermelha, resultando na figura abaixo

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img25.png)

Ativando somente o objeto de dureza local, é possível ver que o volume é renderizado somente dentro do volume da caixa. Para gerar uma imagem a partir dessa representação do descritor, desative o objeto cube, para sair a caixa vermelha, e selecione os residuos no qual o descritor está aparecendo sobre, como na figura abaixo

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img26.png)

Agora é só mostrar a representação de sticks para os residos selecionados, use o comando de "draw" com a resolução requerida e o comando "png" para salvar a imagem. O resultado desse processo deve ser similar ao da imagem abaixo

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img27.png)

Mesma coisa fizemos para o descritor dual, ou netfilicidade, que mostra ao mesmo tempo as tendencias de ataque eletrofilico e nucleofilico, e na região escolhida da caixa a susceptibilidade ao ataque eletrofilico domina, principalmente na cadeia lateral do resido TRP-6. O resultado de reenderização da imagem o resultado deve ficar como o mostrado na próxima imagem.

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img28.png)

## Análise de densidade de estados de energia

Uma das funcionalidades do PRIMoRDiA é escrever uma tabela de energia e um script para ser executado em R para a produção de um gŕafico de densidade de estados de energia. A análise desses dados é interessante para biopolimeros, devido a alta concentração de níveis de energia com a energia similar ao do HOMO e LUMO. Esse script é produzido quando a keyword "dos" é utilizada no campo de parametros do input e pode ser útil para avaliar o número de orbitais máximos utilizados ou a valor de corte de energia para contabilização dos orbitais moleculares. 

Na pasta desse tutorial, depois que o input foi executado, deve ter arquivos com final "DOS.R" e "DOS". Para gerar uma imagem automaticamente com o script é só executar o comando 

`Rscript  2jof_PM7_lmo_DOS.R` 

E na pasta deve aparecer uma imagem como a figura abaixo

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img31.png)

E o comando abaixo cria a figura da densidade de estados para a TRP calculada normalmente com o PM7

`Rscript  2jof_PM7_DOS.R` 

Resultando na proxima imagem

![Pymol Script](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_3/wiki_images/img32.png)
