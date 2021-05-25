Nesse tutorial vamos demonstrar como utilizar o programa para obter os descritores de reatividade usando as informações dos orbitais moleculares de fronteira. Por ser o primeiro, vamos exemplificar o cálculo da molécula orgânica acroleína, calculada com os quatro pacotes de química computacional que é suportado pelo PRIMoRDiA. 

_Esse tutorial faz parte do conjunto básico feito para explorar as funcionalidades do lançamento estável 1.2v_

_Tutorial em desenvolvimento. Erros, instabilidades e dúvidas, por favor, mandar para barden.igor@gmail.com_


![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img00.png)


# Introdução

As teorias de reatividade sempre foram muito mais exploradas dentro da química orgânica através do estudo de orbitais moleculares de fronteira, os famigerados HOMO e LUMO. Esse estudo compreende a análise da distribuição especial desses orbitais nas moléculas e seus valores de energia. E por que esses orbitais são importantes? Primeiro, os orbitais moleculares servem para descrever a densidade de probabilidade de encontrar um elétron no espaço tridimensional; Segundo, durante as reações químicas são os elétrons que são transferidos e entre as moléculas e então os núcleos, e portanto as geometrias, são reorganizadas. Esses orbitais de fronteira, como HOMO (Highest Occupied Molecular Orbital) e LUMO (Lowest Unncupied Molecular Orbital), são os que descrevem a distribuição espacial do elétrons mais propensos a serem transferidos, ou dos níveis de energias virtuais mais propensos a receber elétrons. 

Quando as teorias de reatividade foram demonstradas através do tratamento matemático baseado na Teoria de Densidade Funcional (DFT), os orbitais de fronteira se tornaram uma aproximação para funções locais e valores de energia para os descritores de reatividade. Essa é a aproximação de Orbitais Congelados, Frozen Ortbial Approximation (FOA) em inglês. Toda a parte teórica dessa aproximação, parte concetual e derivação dos descritores de reatividade podem ser encontrados no nosso userguide e nas referências citadas lá. Essa aproximação tem algumas importantes vantagens, como ser mais rápida de obter via cálculo e a consolidação dos conceitos baseados nos orbitais moleculares. A principal desvantagem é que por algumas vezes os orbitais HOMO e LUMO não são os que melhor descrevem a reatividade do sistema.


Nesse tutorial vai ser demonstrado como calcular os descritores de reatividade/quânticos usando FOA, como gerar e analisar os resultados usando softwares gráficos e analisando as tabelas com valores para cada átomo. Também, por ser o primeiro tutorial da série, vai ser dado mais atenção a detalhes técnicos sobre o input e scripts gerados pelo programa, interpretação de descritores e explicação de conceitos que serão úteis para os próximos tutoriais.

# Arquivos, Input e Execução 

Basicamente, o que o PRIMoRDiA faz é extrair as propriedades eletrónicas de arquivos de saída (outputs) de pacotes de métodos de química quântica, e com essas informações fazer o tratamento matemático necessário para obter os descritores de reatividade. Esses descritores podem ser globais, representando uma propriedade que vale para todo o sistema molecular considerado no cálculo quântico, ou descritores locais, que por sua vez descrevem tanto uma propriedade para um dado ponto no espaço tridimensional quanto para cada átomo. Os descritores locais para os átomos são chamados de condensados, onde a parte do resultado da função local calculada para os descritores é atribuída para os átomos individualmente, tornando essa quantidade ligada as cordeadas do núcleo desse átomo.

Para exemplificar o funcionamento e uso do programa, a estrutura eletrónica da molécula de acroleína foi calculada nos quatro pacotes de química quântica que são suportados pelo PRIMoRDiA, GAMESS, MOPAC, ORCA e Gaussian, cada um com método de cálculo diferente. A representação gráfica do arranjo molecular da acroleína é mostrado logo abaixo.


![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img0.png)

Os arquivos que o PRIMoRDiA precisa estão na pasta [data_teste/tutorials_1_2/Tutorial 1](https://github.com/igorChem/PRIMoRDiA1.0v/tree/master/data_test/tutorials_1.2/Tutorial%201). Além desses arquivos, é necessário um arquivo de texto para indicar ao PRIMoRDiA o que fazer, famoso arquivo de input. Para gerar esse arquivo automaticamente a partir do que estiver na pasta, basta rodar o programa com a flag "-input" e os parâmetros específicos para o cálculo que se queira executar. Vamos executar o comando a baixo, dentro do diretório com os arquivos mencionados.

'/path/to/primordia/PRIMoRDiA_1_2_LINUX64 -input -op 1 -p mopac -lh LCP -grid 40'

Depois de executar esse comando vai aparecer no diretório dois arquivos novos: primordia.input e primordia.log. Se isso não ocorrer como descrito ou houver alguma mensagem de erro verifique se o caminho para o executável está correto. Lembrando que é necessário trocar o "/path/to/primordia/" para o endereço da paste onde o executável está localizado. Abra o arquivo "primordia.input", o resultado deve ser o seguinte

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img1.png)

Depois do último comando, o programa listou os arquivos que tem a extensão compatível com a do MOPAC e criou o input baseado nas outras opções dadas ao programa. Esse comando é útil para quando há vários arquivos para serem calculados na pasta. Vamos entender as opções utilizadas juntamente com a flag

* -op: é a flag para indicar a opção de cálculo que vai ser passada no próximo argumento
* 1: é a opção de cálculo passada, ela indica que os descritores vão ser obtidos com FOA
* -p: é flag que para indicar o programa de origem dos arquivos de saída
* mopac: é a keyword que indica que o programa dos arquivos de saída na pasta vieram do pacote de química quântica MOPAC 
* -lh: é a flag para indicar qual método de dureza local vai ser adotado para descritores volumétricos. Para os condensados, todos os métodos de dureza local disponíveis são calculados. 
* LCP: método de dureza local requerido para a representação volumétrica. É a sigla de Local Chemical Potential. 
* -grid: flag que serve para indicar o finura do grid para os resultados dos descritores em representação volumétrica. Quanto maior o valor, maior a resolução, mas também maior o custo computacional que escala na terceira potência. 

Agora, para acomodar os arquivos do outros programas vamos editar o arquivo "primordia.input" para ficar como abaixo

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img2.png)

Na primeira linha do input tem "#RT" seguido de "normal", que é a flag para indicar qual o Run Type ( tipo de cálculo ) e o tipo de cálculo. 
Na segunda linha tem "#PR", flag para indicar que as próximas entradas na linha vão ser parâmetros para todos os cálculos feitos pelo PRIMoRDiA. O parâmetro "pymols" indica que queremos que o programa escreva scripts para automatizar a visualização dos resultados no Pymol, pacote gráfico para visualização e manipulação de sistemas moleculares. Todas as linhas no input que começarem com "#" não vão ser consideradas, ou seja, é possível escrever comentários começando a linha dessa forma.  Nas linhas que começarem com os inteiros, 1, 2 ou 3, serão consideradas para cálculo utilizando a opção correspondente. Na linha há argumentos posicionais/obrigatórios e argumentos não posicionais/opcionais.  

Para executar o PRIMoRDiA é muito simples, a partir do nosso input criado e editado é só rodar o seguinte comando

'/path/to/primordia/PRIMoRDiA_1_2_LINUX64 -f primordia.input'

A flag "-f" indica que o pŕoximo argumento é um arquivo de input formatada para o programa, o arquivo de input pode ter qualquer nome e não é necessário que tenha a extensão ".input". Depois de rodar esse comando o programa de indicar o tempo total de execução. No mesmo diretório onde os dados e o input se encontram, vários novos arquivos de vários tipos devem aparecer. Vamos explicar eles a analisar na próxima parte do tutorial. 

# Análise dos Resultados


## Descritores Globais 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img3.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img4.png)

## Descritores Locais Condensados 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img5.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img6.png)

## Descritores Locais Volumétricos 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img7.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img8.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img9.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img10.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img11.png)



