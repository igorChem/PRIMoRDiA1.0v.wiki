Nesse tutorial vamos demonstrar como utilizar o programa para obter os descritores de reatividade usando as informações dos orbitais moleculares de fronteira. Por ser o primeiro, vamos exemplificar o cálculo da molécula orgânica acroleína, calculada com os quatro pacotes de química computacional que é suportado pelo PRIMoRDiA. 

_Esse tutorial faz parte do conjunto básico feito para explorar as funcionalidades do lançamento estável 1.2v_

_Tutorial em desenvolvimento. Erros, instabilidades e dúvidas, por favor, mandar para barden.igor@gmail.com_

# Introdução

As teorias de reatividade sempre foram muito mais exploradas dentro da química orgânica através do estudo de orbitais moleculares de fronteira, os famigerados HOMO e LUMO. Esse estudo compreende a análise da distribuição especial desses orbitais nas moléculas e seus valores de energia. E por que esses orbitais são importantes? Primeiro, os orbitais moleculares servem para descrever a densidade de probabilidade de encontrar um elétron no espaço tridimensional; Segundo, durante as reações químicas são os elétrons que são transferidos e entre as moléculas e então os núcleos, e portanto as geometrias, são reorganizadas. Esses orbitais de fronteira, como HOMO (Highest Occupied Molecular Orbital) e LUMO (Lowest Unncupied Molecular Orbital), são os que descrevem a distribuição espacial do elétrons mais propensos a serem transferidos, ou dos níveis de energias virtuais mais propensos a receber elétrons. 

Quando as teorias de reatividade foram demonstradas através do tratamento matemático baseado na Teoria de Densidade Funcional (DFT), os orbitais de fronteira se tornaram uma aproximação para funções locais e valores de energia para os descritores de reatividade. Essa é a aproximação de Orbitais Congelados, Frozen Ortbial Approximation (FOA) em inglês. Toda a parte teórica dessa aproximação, parte concetual e derivação dos descritores de reatividade podem ser encontrados no nosso userguide e nas referências citadas lá. Essa aproximação tem algumas importantes vantagens, como ser mais rápida de obter via cálculo e a consolidação dos conceitos baseados nos orbitais moleculares. A principal desvantagem é que por algumas vezes os orbitais HOMO e LUMO não são os que melhor descrevem a reatividade do sistema.


Nesse tutorial vai ser demonstrado como calcular os descritores de reatividade/quânticos usando FOA, como gerar e analisar os resultados usando softwares gráficos e analisando as tabelas com valores para cada átomo. Também, por ser o primeiro tutorial da série, vai ser dado mais atenção a detalhes técnicos sobre o input e scripts gerados pelo programa, interpretação de descritores e explicação de conceitos que serão úteis para os próximos tutoriais.

# Arquivos, Input e Execução 

# Análise dos Resultados

## Descritores Globais 

## Descritores Locais Condensados 

## Descritores Locais Volumétricos 