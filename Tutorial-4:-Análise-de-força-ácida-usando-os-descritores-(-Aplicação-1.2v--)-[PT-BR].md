Esse tutorial segue a mesma lógica do Tutorial 1, mas focado na interpretação dos resultados. Como nesse primeiro, esse tutorial vamos demonstrar como utilizar o programa para obter os descritores de reatividade usando as informações dos orbitais moleculares de fronteira, opção 1 de cálculo do PRIMoRDiA. Vamos usar dados de calculo quânticos, usando métodos semiempiricos calculados no MOPAC, para quatro aminoácidos, para gerar descritores de reatividade que podem ser utilizados para explicar os locais preferenciais de protonação.  

Esse tutorial faz parte do conjunto básico feito para explorar as funcionalidades do lançamento estável 1.2v

Tutorial em desenvolvimento. Erros, instabilidades e dúvidas, por favor, mandar para barden.igor@gmail.com

_Imagem abaixo ilustrativa_ 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/cover.png)

# Introdução

Aminoácidos são moléculas orgânicas anfoteras, isto é, podem agir como ácidos e bases, devido ao grupo amina e carboxil. Além disso, alguns tem cadeias laterais que são considerados como ácidos ou bases, e quando estão na composição de uma proteína essa acidez/basicidade vai ser relevante para diversos processos e propriedades. 

A força ácida é medida pelo pKa, que é o negativo do log da constante de força ácida. De forma resumida, quando o pH está menor que o pKa de um grupo da molécula esse grupo tende a ficar protonado e se o pH for maior esse grupo fica sem o proton. Ou seja, quanto menor o pKa mais ácido e quanto maior mais básico. No entanto, as medidas de pKa mudam com o ambiente químico e a sua obtenção de forma teórica apresenta diversos desafios quando os sistemas envolvidos são proteínas.  

Os descritores podem ser úteis para identificar locais nas moléculas para sítios preferências para transferência de elétrons. Mais espeficificamente, a dureza local é o descritor ideal para transferência de prótons, que é um partícula pequena carregada e portanto dominado por interações de natureza eletrostática. Nesse tutorial, vamos calcular os descritores para uma cysteína, ácido aspártico, ácido glutâmico e uma lisina, e cruzar com dados de pKa e potencial de ionização, que são mostrados na tabela abaixo. 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img17.png)

# Arquivos, input e execução 

Os quatro aminoácidos foram calculados com o MOPAC usando método semiempirico AM1, e os arquivos com a estrutura eletrônica estão na pasta do tutorial [data_test/tutorial_1_2/Tutorial_4](https://github.com/igorChem/PRIMoRDiA1.0v/tree/master/data_test/tutorials_1.2/Tutorial_4). 

Para fazer o input para o PRIMoRDIA é só rodar o seguinte código

`/path/to/primordia/PRIMoRDiA_1_2v_LINUX64 -input -op 1 -p mopac -lh LCP -grid 40 `

Esse código deve gerar um arquivo como o mostrado a baixo

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img1.png)

O que aconteceu foi que o programa listou os arquivos que tem a extensão compatível com a do MOPAC e criou o input baseado nas outras opções dadas ao programa. Esse comando é útil para quando há vários arquivos para serem calculados na pasta. Vamos entender as opções utilizadas juntamente com a flag

* -op: é a flag para indicar a opção de cálculo que vai ser passada no próximo argumento
* 1: é a opção de cálculo passada, ela indica que os descritores vão ser obtidos com FOA
* -p: é flag que para indicar o programa de origem dos arquivos de saída
* mopac: é a keyword que indica que o programa dos arquivos de saída na pasta vieram do pacote de química quântica MOPAC 
* -lh: é a flag para indicar qual método de dureza local vai ser adotado para descritores volumétricos. Para os condensados, todos os métodos de dureza local disponíveis são calculados. 
* LCP: método de dureza local requerido para a representação volumétrica. É a sigla de Local Chemical Potential. 
* -grid: flag que serve para indicar o finura do grid para os resultados dos descritores em representação volumétrica. Quanto maior o valor, maior a resolução, mas também maior o custo computacional que escala na terceira potência. 

A primeira keyword encontrada no arquivo é "#RT normal" para indicar que o Run Type ( tipo de cálculo ) é do tipo comum esperado para a execução do PRIMoRDiA. O keyword "#PR" indica os que as próximas entradas na linha são parâmetros especiais, que no caso, por hora, é "eband" e "1", indicando que o limite para considerar orbitais moleculares em relação HOMO-LUMO é de 1eV. Mas por hora vamos tirar essa keyword que não é relevante para o cálculo de moléculas normais e vamos adicionar a keyword "pymols" para produzir scripts para automatizar a visualização dos descritores locais.  O input que vamos rodar é o que é mostrado abaixo

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img2.png)

e o comando para executar o PRIMoRDiA com esse input é o se

`/path/to/primordia/PRIMoRDiA_1_2v_LINUX64 -f primordia.input `

Depois de rodar esse comando o programa de indicar o tempo total de execução. No mesmo diretório onde os dados e o input se encontram, vários novos arquivos de vários tipos devem aparecer. Vamos explicar eles a analisar na próxima parte do tutorial.

# Análise de resultados 

Os descritores globais saem em arquivos com final ".GRD", mas é mais útil para visualização abrir o arquivo "primordia.global", como na figura abaixo que mostra o arquivo

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img3.png)

Os valores podem ser facilmente copiados e colados em uma tabela de excel/libreoffice, como mostrado na figura seguinte. Os descritores globais são propriedades para todo o sistema molecular calculado e normalmente é utilizado para comparar entre diferentes sistemas isolados. Na sua maioria, essas propriedades dizem respeito a facilidade com que o sistema tem em doar elétrons e seu impacto energético nesse processo de transferência de carga. O PRIMoRDiA aproveita que faz uma leitura da saída dos programs de mecânica quãntica e já separa também dados como energia eletrónica total e calor de formação (HOF).

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img4.png)

Os descritores locais condensados são valores dos descritores que são associados com os centros atomicos dos sistemas moleculares, e são utilizados para propor sitios de maior propensão de ocorrer determinado processo. São mais utilizados para comparação de reatividade intramolecular, mas há alguns que através de combinação com descritores globais também são utilizados para compara regiões das moléculas entre diferentes sistemas. Abaixo nós podemos ver a tabela de valores produzida para a entrada "asp.aux" do input utilizado. 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img5.png)

 Mais uma vez, esses valores podem ser selecinados/copiados e transferidos para uma tabela comum, como mostrado na figura seguinte

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img6.png)

Na próxima figura é possível ver a tabela com alguns valores de descritores separados para alguns dos átomos de interesse em relaão ao valor de pKa. Em verde mostra os maiores valores e em rosa os menores. Compare com os dados mostrados na primeira tabela desse tutorial

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img18.png)

Os descritores volumetricos são escritos em um tipo de arquivo bem conhecido, gaussian cube, que são arquivos formatados para conter dados de vizualização de campos escalares em um grid, sendo que cada ponto de valor é associado a uma voxel (versão 3D de um pixel). O interessante desses arquivos é que a maioria dos pacotes gŕaficos para visualização molécular conseguem ler eles e produzir algum tipo de representação dessa informação visual. Abaixo vemos um exemplo de um arquivo desses para um descritor calculado para o PRIMoRDiA

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img7.png)

Para gerar no Pymol a visualização desses descritores é só abrir o programa e executar o script que o PRIMoRDiA produziu para cada entrada, com o final "pymols.pym", como é feito na figura abaixo o ácido aspártico

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img8.png)

Depois da execução desse comando, todos os principais descritores vão ser carregados na tela, como mostrado na próxima figura

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img9.png)

Agora, no Pymol ainda, vamos selecionar somente os objetos de volume e a estrutura, rotacionar o sistema para obter uma boa visualização. Para salvar a imagem em alta resolução execute no Pymol o comando "draw  3000,2800,antialias=2", como mostrado na figura a baixo

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img10.png)

Em seguida é só salvar a imagem com um comando como esse

`png asp_dual.png`

E vai ser salva no seu diretório uma imagem como a mostrada abaixo

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img11.png)

Nessa imagem é possível observar as superfícies renderizadas na cor azul estão localizadas em átomos de oxigénio, e representa a tendência desses locais de receber um ataque eletrolítico, e portanto são nucleófilos, e em rosa e vermelho locais onde tendem a receber um ataque nucleofílico e portanto são eletrófilos. Para o ácido aspártico, quase todos os oxigênios de ácido carboxilico apresentam ser nucleófilos, mas com clara preferência para um dos oxigênios da cadeia lateral. Enquanto isso, no grupo amina apresenta ser um eletrófilo, com uma disposição esférica do descritor ao redor do grupo, sinalizando que qualquer proton pode ser retirado para que o par de eletrons desse nitrogênio carregado positivamente seja restaurado.

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img12.png)

Passando para a análise do descritor de duzera, nós destivamos os objetos de volume anteriores no Pymol e ativamos o último, "aspFOA_Hardness_vol", uma represetação volumétrica do descritor deve aparecer como mostrado na figura abaixo

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img13.png)

A janela que aparece ao lado da última figura é aberta clcando em "volume" no painel ao lado da área de execução de comandos do Pymol. clicando e movimentando os pontos nessa janela é possivel mudar as cores, os valores das iso-superfícies e suas opacidades. Também é possivel adicionar mais iso-superfícies. Na figura abaixo é mostrado uma modificação feita para o descritores de dureza local

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img14.png)

Repetindo o processo de renderização e de salvar as imagens para os outros sistemas, nós obtemos os descritores para quatro sistemas, como mostrada nas próximas duas figuras. 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img15.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials_1.2/Tutorial_4/wiki_images/img16.png)

# Considerações Finais

Juntando as informações que podemos observar dos descritores condensados e volumétricos, podemos ver que essas quantidades teóricas consegume localizar os as porções das moléculas onde transferências de protons podem ocorrer. O descritore de dureza química é o mais apropriado para esse tipo de processo, transferência de pequenos grupos carregados, e mostou uma relação com o pKa dos grupos amina, com a cisteina mostrando a maior dureza no nitrogênio e também o maior pKa. Obviamente, esse pequeno estudo está repleto de limitações e só tem intenção de mostrar uma relação prática dos resultados obtidos com o PRIMoRDiA e um problema de modelagem molecular comum. 



