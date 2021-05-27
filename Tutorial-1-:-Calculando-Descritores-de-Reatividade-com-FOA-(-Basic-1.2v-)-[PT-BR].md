Nesse tutorial vamos demonstrar como utilizar o programa para obter os descritores de reatividade usando as informações dos orbitais moleculares de fronteira. Por ser o primeiro, vamos exemplificar o cálculo da molécula orgânica acroleína, calculada com os quatro pacotes de química computacional que é suportado pelo PRIMoRDiA. 

_Esse tutorial faz parte do conjunto básico feito para explorar as funcionalidades do lançamento estável 1.2v_

_Tutorial em desenvolvimento. Erros, instabilidades e dúvidas, por favor, mandar para barden.igor@gmail.com_

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img00.png)

# Introdução

As teorias de reatividade sempre foram muito mais exploradas dentro da química orgânica através do estudo de orbitais moleculares de fronteira, os famigerados HOMO e LUMO. Esse estudo compreende a análise da distribuição especial desses orbitais nas moléculas e seus valores de energia. E por que esses orbitais são importantes? Primeiro, os orbitais moleculares servem para descrever a densidade de probabilidade de encontrar um elétron no espaço tridimensional; Segundo, durante as reações químicas são os elétrons que são transferidos e entre as moléculas e então os núcleos, e portanto as geometrias, são reorganizadas. Esses orbitais de fronteira, como HOMO (Highest Occupied Molecular Orbital) e LUMO (Lowest Unncupied Molecular Orbital), são os que descrevem a distribuição espacial do elétrons mais propensos a serem transferidos, ou dos níveis de energias virtuais mais propensos a receber elétrons. 

Quando as teorias de reatividade foram demonstradas através do tratamento matemático baseado na Teoria de Densidade Funcional (DFT), os orbitais de fronteira se tornaram uma aproximação para funções locais e valores de energia para os descritores de reatividade. Essa é a aproximação de Orbitais Congelados, Frozen Ortbial Approximation (FOA) em inglês. Toda a parte teórica dessa aproximação, parte conceitual e derivação dos descritores de reatividade podem ser encontrados no nosso userguide e nas referências citadas lá. Essa aproximação tem algumas importantes vantagens, como ser mais rápida de obter via cálculo e a consolidação dos conceitos baseados nos orbitais moleculares. A principal desvantagem é que por algumas vezes os orbitais HOMO e LUMO não são os que melhor descrevem a reatividade do sistema.


Nesse tutorial vai ser demonstrado como calcular os descritores de reatividade/quânticos usando FOA, como gerar e analisar os resultados usando softwares gráficos e analisando as tabelas com valores para cada átomo. Também, por ser o primeiro tutorial da série, vai ser dado mais atenção a detalhes técnicos sobre o input e scripts gerados pelo programa, interpretação de descritores e explicação de conceitos que serão úteis para os próximos tutoriais.

# Arquivos, Input e Execução 

Basicamente, o que o PRIMoRDiA faz é extrair as propriedades eletrônicas de arquivos de saída (outputs) de pacotes de métodos de química quântica, e com essas informações fazer o tratamento matemático necessário para obter os descritores de reatividade. Esses descritores podem ser globais, representando uma propriedade que vale para todo o sistema molecular considerado no cálculo quântico, ou descritores locais, que por sua vez descrevem tanto uma propriedade para um dado ponto no espaço tridimensional quanto para cada átomo. Os descritores locais para os átomos são chamados de condensados, onde a parte do resultado da função local calculada para os descritores é atribuída para os átomos individualmente, tornando essa quantidade ligada as cordeadas do núcleo desse átomo.

Para exemplificar o funcionamento e uso do programa, a estrutura eletrônica da molécula de acroleína foi calculada nos quatro pacotes de química quântica que são suportados pelo PRIMoRDiA, GAMESS, MOPAC, ORCA e Gaussian, cada um com método de cálculo diferente. A representação gráfica do arranjo molecular da acroleína é mostrado logo abaixo.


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

Os descritores de reatividade são calculados como quantidades globais, propriedades de todo o sistema em consideração, e locais, que é um mapeamento da reatividade sobre a topologia do sistema molecular. O PRIMoRDiA escreve arquivos com extensão ".GRD" para os descritores globais de cada entrada do sistema, e ".lrd" para os locais condensados e ".cube" para os locais volumétricos. Também escreve um arquivo com o final ".global", onde todos os descritores globais calculados são reunidos. 

Se abrirmos esse arquivo, primordia.global encontraremos dados como mostrado na próxima

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img3.png)

Esses dados podem ser selecionados e transferidos facilmente para uma tabela de excel/libreoffice, como mostrado na figura abaixo 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img4.png)

Para o Potencial de Ionização (IP), os valores ficaram em torno de 10 eV, com exceção dos resultados calculados a partir da saída GAUSSIAN, que utilizou o método DFT e apresentou 7 eV. Este valor é a energia necessária para extrair um elétron do sistema e é a base para outros descritores de reatividade junto com a afinidade eletrônica (EA), que é a mudança de energia quando o sistema recebe um elétron. O Potencial Químico Eletrônico (ECP) é o descritor do DFT conceitual que mede a propensão de um sistema molecular para doar elétrons, o que é muito semelhante entre os métodos ab intio/DFT usados ​​aqui para a acroleína, mostrando a molécula mais propensa a doar elétrons quando os descritores provêm do cálculo semi-empírico. O ECP frequentemente é um valor negativo que vem da derivada da energia eletrônica em relação ao número de elétrons, ou seja, os sistemas requerem energia para doar elétrons. Assim, interpretamos esses resultados como os menos negativos, pois requerem menos energia para doar elétrons e, assim, reagir por meio do processo de transferência de carga.

A dureza é a segunda derivada da energia eletrônica em relação ao número de elétrons e portanto a derivada do ECP em relação ao número de elétrons. Esses descritores indicam a resistência do sistema em doar elétrons, e um sistema com maior dureza é mais estável quimicamente. Os maiores valores de dureza calculados para a acroleína foram com os métodos Hartree-Fock e o azul-petróleo com DFT. Assim, podemos concluir que o método DFT indicou a acroleína com maior propensão em doar seus elétrons e participar de uma reação química fazendo isso. A dureza sendo a derivada do ECP indica como ela mudará conforme a densidade do elétron se move do sistema. Assim, um sistema pode ter um alto ECP, mas a alta dureza tornará a transferência da densidade do elétron mais difícil.

Energia de estabilização de um sistema para receber todos os elétrons possíveis é medida pela eletrofilicidade total. O número máximo correspondente de elétrons que o sistema pode receber é dado pelo descritor nMax e, finalmente, a diferença entre os orbitais moleculares da fronteira, HOMO e LUMO, 'gap' é o último descritor da lista. Para o método FOA, o gap e a dureza são a mesma quantidade, embora, para o método de aproximação por diferenças finitas, isso não é verdade e as duas informações possam ser relevantes.

## Descritores Locais Condensados 

Agora, vamos analisar e interpretar os descritores locais calculados, que são quantidades que são atribuídas a um ponto no espaço tridimensional. Existem duas maneiras comuns de representar os descritores locais para moléculas, que são implementadas no PRIMoRDiA. O primeiro é o condensado em átomo, onde os valores são atribuídos a cada átomo e são enviados como uma lista. Todas as entradas do arquivo de entrada produzem um '.lrd', especificamente para métodos FOA (opção 1 no arquivo de entrada), o sufixo do arquivo 'FOA.lrd'. Portanto, devemos ter quatro desses arquivos em nosso diretório, como podemos verificar usando o comando 'ls' no terminal Linux. Na imagem abaixo, as informações desses arquivos foram transferidas para uma tabela do libreoffice calc. 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img5.png)

Esses valores são mapeados para as coordenadas de cada núcleo atômico, conforme mostrado na figura acima, apresentando o oxigênio da acroleína como o mais reativo para receber um ataque eletrofílico, pois EAS significa susceptibilidade ao ataque eletrofílico. Os átomos de carbono da dupla ligação também apresentam valores significativos de EAS. O valor mais alto de NAS (susceptibilidade ao ataque nucleofílico) é do carbono 3. Existem muitos outros descritores que podem ser acessados ​​e a reatividade dos sistemas moleculares, e outras propriedades eletrônicas, podem ser mapeados para átomos específicos. Este tipo de representação fornece um meio de comparação quantitativa, intermolecular e intramolecular. Outros descritores serão explorados nos tutoriais avançados.

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img6.png)

## Descritores Locais Volumétricos 

O outro tipo de representação é volumétrico, onde os arquivos de cubo gerados são usados ​​para renderizar seu campo escalar contido. Nas próximas imagens, mostraremos como gerar esta representação gráfica para os descritores de reatividade mais utilizados utilizando o software Pymol. Você pode baixar Pymol do repositório (para Linux). Recomendamos fortemente que você faça os [tutoriais](https://pymol.org/dokuwiki/doku.php?id=tutorials) básicos do Pymol, especialmente se desejar usá-lo para gerar suas figuras científicas, como fizemos várias vezes em nossas publicações. Os próximos passos consistem em gerar a renderização de volume em Pymol, um objeto que representa graficamente o campo escalar no espaço tridimensional, atribuindo a cada [voxel](https://en.wikipedia.org/wiki/Voxel) de uma certa cor de valor e uma opacidade. A opacidade é um recurso importante, pois você precisa definir pelo menos dois níveis, cada um com uma cor diferente. Se esses dois ou mais níveis tiverem a mesma opacidade, apenas o mais próximo das bordas dos limites da grade aparecerá. 

O PRIMoRDiA escreve scripts para automatizar a visualização desses arquivos no Pymol, vamos executar um deles para a acroleina calculada com semiempirico. Abra o Pymol e digite o comando que ta em destaque na figura abaixo.  

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img7.png)

Depois da execução desse comando, todos os arquivos cube vão ser carregados, como mostrado na figura abaixo 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img8.png)

Se selecionarmos o objeto acroleinFOA_EAS_vol, mostraremos somente o descritores de susceptibilidade a ataque eletrofìlico. Usando o comando 

` draw 1000,800,antialias=2` 

se renderiza uma imagem com resolução 1000X800 pixels, e com parâmetro para aumentar a qualidade da imagem. seguido do comando de 

`png acrolein_eas.png`

salva a imagem em um arquivo em formato png na pasta, como mostrada abaixo 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img9.png)

O mesmo processo pode ser repetido para os outros objetos de volume. Também é possível usar a interface do Pymol para alterar os valores de superfície, cores e opacidades. Abaixo, a dureza loca é objeto desse exemplo

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img10.png)

Na figura abaixo mostramos os descritores para a acroleína para todos os métodos de cálculo estados, mostrando os lugares suscetíveis da molécula para receber ataques eletrofílicos (azul) e nucleofílicos ( rosa ).  

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_1/wiki_images/img11.png)



