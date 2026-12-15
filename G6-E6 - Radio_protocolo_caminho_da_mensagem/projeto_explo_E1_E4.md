# Projeto Explô --- Material das atividades E1 a E4

> Documento consolidado para estudo e continuidade do projeto. Reúne a
> definição do problema, a ficha da grandeza, a arquitetura em quatro
> camadas, os componentes, a estimativa energética e a evidência inicial
> de programação.
>
> **Nota de validação:** valores de faixa, custos, consumo e autonomia
> apresentados como estimativas devem ser confirmados em testes e nas
> fichas técnicas dos componentes efetivamente adquiridos.

------------------------------------------------------------------------

## E1 --- Problema e ficha da grandeza

### 1. Descrição do problema

Os professores da Educação Infantil e dos anos iniciais do Ensino
Fundamental enfrentam dificuldades e gastam tempo considerável para
planejar e estruturar atividades científicas investigativas. Essa
situação acontece no ambiente escolar, durante a preparação das aulas,
quando precisam pesquisar conteúdos, selecionar materiais, adaptar
experiências à faixa etária dos alunos e organizar perguntas que
estimulem a investigação. A dor é sentida principalmente pelos
professores, que precisam conciliar o planejamento com outras atividades
pedagógicas e administrativas. Para compreender melhor esse problema, é
necessário observar o tempo efetivamente gasto em cada etapa do
planejamento, a quantidade de ajustes realizados e o retrabalho
necessário até que uma atividade esteja pronta para aplicação.

### 2. Ficha da grandeza

  -----------------------------------------------------------------------
  Campo                               Definição
  ----------------------------------- -----------------------------------
  Grandeza a observar                 Tempo gasto pelo professor para
                                      planejar e estruturar uma atividade
                                      investigativa

  Unidade                             Minutos (min)

  Faixa inicial esperada              0 a 180 minutos por atividade ---
                                      hipótese para orientar a
                                      observação, ainda sem baseline
                                      validado

  Frequência de medição               Em cada planejamento, registrando
                                      início e término; repetir em
                                      diferentes professores e atividades

  Principal ameaça                    Confiabilidade da medição:
                                      identificar início e fim, pausas,
                                      interrupções e retomadas sem
                                      distorcer o tempo efetivo
  -----------------------------------------------------------------------

### 3. Por que medir o tempo?

A medição transforma a percepção subjetiva de que o planejamento consome
muito tempo em uma informação objetiva, comparável e capaz de demonstrar
a dimensão do problema. A faixa de 0 a 180 minutos é uma hipótese
inicial, não um resultado comprovado. É necessário observar professores
reais e estabelecer um baseline.

------------------------------------------------------------------------

## Exercício --- Conversão de tensão em leitura ADC

**Enunciado:** um sensor analógico entrega 0,825 V --- exatamente um
quarto de 3,3 V --- a um pino do ADC de 12 bits do ESP32 (0 a 4095).
Qual número, aproximadamente, o código vai receber?

O valor idealizado é:

\[ ADC = `\frac{0,825}{3,3}`{=tex} `\times 4095`{=tex} \]

\[ ADC = 0,25 `\times 4095`{=tex} = 1023,75 \]

**Resposta aproximada: 1024.**

Dica: um quarto da tensão de referência corresponde a aproximadamente um
quarto da escala do ADC. Na prática, a leitura real também depende da
configuração e das características do ADC do ESP32.

------------------------------------------------------------------------

## E2 --- Componentes: percepção e atuação

### 1. Conceito da montagem

A grandeza definida na E1 é o tempo gasto no planejamento. Para uma
montagem experimental, a referência temporal é fornecida por um módulo
RTC (*Real Time Clock*), enquanto dois botões marcam os eventos físicos
de início e término. A duração é calculada pela diferença entre os
horários registrados.

**Distinção técnica:** o DS3231 não é um sensor ambiental de tempo. É um
relógio de tempo real que fornece uma referência de data e hora. Os
botões detectam os eventos de início e término; a duração é obtida pelo
cálculo entre esses eventos.

### 2. Tabela de peças

  -----------------------------------------------------------------------
  Componente              Modelo / identificação  Função
  ----------------------- ----------------------- -----------------------
  Controlador             ESP32 DevKit V1         Receber eventos,
                                                  consultar o RTC,
                                                  calcular duração e
                                                  comandar o atuador

  Referência de tempo     RTC DS3231              Fornecer data e hora
                                                  para registrar os
                                                  eventos

  Entrada 1               Push button             Marcar o início do
                                                  planejamento

  Entrada 2               Push button             Marcar o término do
                                                  planejamento

  Atuador                 Buzzer ativo compatível Emitir alerta quando o
                          com a tensão de         tempo atingir o limite
                          acionamento             configurado

  Conexões                Jumpers e protoboard    Permitir a montagem e
                                                  interligação dos
                                                  componentes
  -----------------------------------------------------------------------

### 3. Especificação do DS3231

  -----------------------------------------------------------------------
  Especificação                       Característica
  ----------------------------------- -----------------------------------
  Componente                          DS3231 --- relógio de tempo real

  Grandeza relacionada                Tempo / data e hora de referência

  Faixa de temperatura para a         0 °C a 40 °C
  especificação de precisão citada    

  Precisão                            ±2 ppm entre 0 °C e 40 °C

  Resolução temporal                  1 segundo

  Período de leitura proposto         1 segundo

  Interface                           I²C

  Alimentação                         Depende do módulo comercial;
                                      verificar a documentação do módulo
                                      e os níveis lógicos antes de
                                      conectar
  -----------------------------------------------------------------------

A precisão de ±2 ppm equivale aproximadamente a 0,173 segundo por dia,
dentro da faixa de temperatura especificada. A faixa de temperatura não
deve ser confundida com a faixa de duração do planejamento (0 a 180
minutos).

**Datasheet oficial:** [Analog Devices / Maxim Integrated ---
DS3231](https://www.analog.com/media/en/technical-documentation/data-sheets/DS3231.pdf).

**Ruído:** o datasheet não apresenta o parâmetro como ruído de medição
de um sensor analógico. Para esta aplicação, devem ser avaliadas a
estabilidade da referência temporal, a qualidade dos registros e a
precisão efetiva do módulo utilizado.

### 4. Atuador e fechamento do ciclo

**Atuador:** buzzer ativo compatível com a tensão e a corrente
disponíveis.

O buzzer emite um sinal sonoro quando o planejamento atinge um limite
definido. Por exemplo, se o professor configurar 60 minutos, poderá ser
emitido um alerta ao alcançar esse período. O valor é ilustrativo e deve
ser validado com os professores.

### 5. Instalação e calibração

  -----------------------------------------------------------------------
  Etapa                               Procedimento
  ----------------------------------- -----------------------------------
  Instalação                          Posicionar os botões em local
                                      acessível e conectar o RTC ao
                                      controlador pela interface I²C

  Configuração inicial                Ajustar data e horário do RTC
                                      usando uma referência confiável

  Verificação                         Comparar o relógio com uma
                                      referência durante um intervalo
                                      conhecido

  Teste funcional                     Realizar testes de 10, 30 e 60
                                      minutos e comparar os intervalos
                                      registrados

  Validação                           Confirmar o registro correto dos
                                      eventos e o acionamento do alerta
                                      no limite configurado
  -----------------------------------------------------------------------

### 6. Estimativa de custos das peças

Os valores abaixo são estimativas preliminares usadas no planejamento,
não cotações verificadas em tempo real. Devem ser atualizados com os
preços e modelos efetivamente comprados.

  Peça                      Quantidade   Valor estimado
  ----------------------- ------------ ----------------
  ESP32 DevKit V1                    1        R\$ 45,00
  RTC DS3231                         1        R\$ 24,20
  Push buttons                       2         R\$ 6,40
  Buzzer ativo                       1         R\$ 4,59
  Jumpers                        1 kit         R\$ 3,00
  Protoboard 400 pontos              1         R\$ 6,50
  **Total estimado**                      **R\$ 89,69**

Não inclui frete, fonte USB, bateria ou ferramentas de montagem.
Confirmar se o preço dos botões corresponde ao par e se o kit de jumpers
atende à montagem.

------------------------------------------------------------------------

## E3 --- Arquitetura em quatro camadas

### 1. Objetivo da arquitetura

A arquitetura representa o caminho desde a observação dos eventos
físicos do planejamento até a apresentação de informações úteis. O foco
é registrar quanto tempo o professor gasta, quais etapas exigem mais
esforço e onde ocorre retrabalho.

### 2. Diagrama das quatro camadas

``` mermaid
flowchart TB
    subgraph P["1. PERCEPÇÃO — Mundo observado"]
        A["Professor realizando planejamento"]
        B["Início e término de cada etapa"]
        C["Pausas, interrupções e retrabalho"]
    end

    subgraph R["2. REDE — Transporte das informações"]
        D["Registros das observações"]
        E["Transmissão dos dados coletados"]
    end

    subgraph PR["3. PROCESSAMENTO — Interpretação"]
        F["Organização dos registros"]
        G["Cálculo do tempo por atividade"]
        H["Identificação de pausas e retrabalho"]
        I["DECISÃO PRINCIPAL"]
    end

    subgraph AP["4. APLICAÇÃO — Uso da informação"]
        J["Tempo gasto no planejamento"]
        K["Etapas que consomem mais tempo"]
        L["Indicadores para professores e coordenação"]
    end

    A --> B
    A --> C
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    F --> H
    G --> I
    H --> I
    I --> J
    I --> K
    I --> L
```

### 3. Componentes por camada

  -----------------------------------------------------------------------
  Camada                              Componentes relacionados ao
                                      problema
  ----------------------------------- -----------------------------------
  Percepção                           Professor, atividade de
                                      planejamento, início e término das
                                      etapas, pausas e retrabalho

  Rede                                Informações coletadas sobre as
                                      etapas e transporte dos registros

  Processamento                       Organização dos dados, cálculo da
                                      duração, identificação de
                                      interrupções e comparação entre
                                      atividades

  Aplicação                           Indicadores de tempo gasto,
                                      identificação de gargalos e
                                      acompanhamento do planejamento
  -----------------------------------------------------------------------

### 4. Onde mora a decisão principal?

**A decisão principal está na camada de processamento.**

É nessa camada que os registros deixam de ser apenas horários e passam a
representar informações relevantes sobre o planejamento pedagógico. A
regra central é definir como os períodos serão classificados e
contabilizados: tempo efetivo de planejamento, pausas, interrupções e
retrabalho.

Exemplo meramente ilustrativo:

-   Uma atividade levou 90 minutos para ser planejada.
-   Desse período, 20 minutos foram consumidos por interrupções.
-   A estruturação das perguntas investigativas exigiu 30 minutos.
-   A adaptação para a faixa etária exigiu outros 25 minutos.

A decisão arquitetural é estabelecer critérios consistentes para
classificar esses períodos e identificar onde está o maior esforço do
professor.

### 5. Justificativa arquitetural

Se a equipe definir incorretamente o que deve ser contabilizado como
tempo de planejamento, os indicadores poderão apresentar uma realidade
distorcida. A percepção precisa registrar os eventos relevantes; a rede
deve transportar os registros; o processamento deve interpretá-los
conforme critérios definidos; e a aplicação deve apresentar informações
confiáveis.

Alterar posteriormente a regra de contabilização pode exigir mudanças na
coleta, nos registros históricos, nos cálculos e nos indicadores. Por
isso, essa decisão deve ser definida e validada cedo.

**Nota:** esta é uma arquitetura conceitual. A escolha de sensores
específicos, protocolos de comunicação, placas e linguagens deve
acompanhar a validação dos requisitos de cada camada.

------------------------------------------------------------------------

## E4 --- Plataforma, energia e evidência do Blink

### 1. Plataforma escolhida: ESP32 DevKit V1

**Justificativa pela missão:** o ESP32 atende à necessidade de receber
os eventos de início e término do planejamento, consultar o relógio
DS3231, calcular o tempo decorrido e acionar o buzzer quando necessário.
Também oferece possibilidade de expansão para comunicação e
acompanhamento dos dados coletados.

A escolha considera a integração entre percepção, processamento e
atuação, e não apenas a conectividade.

### 2. Conta de energia

Estimativa preliminar de corrente média por componente:

  Componente                                 Corrente média estimada
  ------------------------------- ----------------------------------
  ESP32 DevKit V1                                              80 mA
  RTC DS3231                                                  0,2 mA
  Buzzer --- uso intermitente                                   1 mA
  Botões                            Desprezível para esta estimativa
  **Total calculado**                                    **81,2 mA**
  **Valor arredondado adotado**                            **85 mA**

As correntes são premissas de cálculo, não medições. O consumo real
depende da placa, do regulador, dos periféricos, da atividade do rádio e
do ciclo de operação. O consumo do buzzer pode ser significativamente
maior enquanto estiver acionado; a média depende do tempo de uso.

#### Premissas da autonomia

-   Bateria considerada: 3,7 V e 2.000 mAh.
-   Corrente média adotada: 85 mA.
-   Capacidade efetivamente aproveitável: 80%.
-   Wi-Fi e Bluetooth desligados nesta estimativa.

Cálculo:

\[ Autonomia = `\frac{Capacidade}{Corrente}`{=tex} \]

\[ Autonomia = `\frac{2000\ mAh}{85\ mA}`{=tex} `\approx 23`{=tex},52 h
\]

Aplicando 80% de capacidade aproveitável:

\[ Autonomia ajustada = 23,52 `\times 0`{=tex},8 `\approx 18`{=tex},82 h
\]

**Autonomia estimada: aproximadamente 18,8 horas.**

Essa estimativa precisa ser validada por medição de corrente e teste
real de descarga. Também é necessário verificar se a bateria e o
circuito de alimentação fornecem as tensões adequadas à placa e aos
módulos.

### 3. Evidência do Blink --- Wokwi

O primeiro teste de programação consiste em controlar o LED integrado do
ESP32, modificando os intervalos do Blink:

-   LED ligado por 250 ms.
-   LED desligado por 750 ms.
-   Período total do ciclo: 1.000 ms.
-   Proporção: 25% ligado e 75% desligado.

Código para `sketch.ino`:

``` cpp
#define LED_PIN 2

void setup() {
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_PIN, HIGH);
  delay(250);

  digitalWrite(LED_PIN, LOW);
  delay(750);
}
```

**Projeto Wokwi:** [Abrir projeto ESP32 no
Wokwi](https://wokwi.com/projects/new/esp32).

**Importante sobre a evidência:** o endereço acima abre um projeto novo,
não um projeto já salvo com a alteração. Para entregar a evidência, cole
o código no Wokwi, execute a simulação e use a opção **Share** para
gerar o link permanente do projeto. O link compartilhado deverá ser
inserido aqui:

`[INSERIR LINK DO PROJETO WOKWI COMPARTILHADO]`

### 4. Fechamento da E4

  -----------------------------------------------------------------------
  Requisito                           Definição
  ----------------------------------- -----------------------------------
  Plataforma                          ESP32 DevKit V1

  Referência de tempo                 RTC DS3231

  Corrente média estimada             85 mA

  Bateria considerada                 3,7 V / 2.000 mAh

  Autonomia estimada                  18,8 horas

  Evidência de programação            Blink com temporização modificada;
                                      link permanente ainda precisa ser
                                      gerado
  -----------------------------------------------------------------------

**Justificativa final:** a plataforma foi escolhida pela capacidade de
integrar os componentes da solução. A estimativa energética permite
avaliar se a autonomia atende ao uso esperado. O Blink é a primeira
evidência de controle de uma saída física por programação.

------------------------------------------------------------------------

## Pendências de validação

-   [ ] Observar professores reais e medir o tempo de planejamento para
    estabelecer o baseline.
-   [ ] Validar se a faixa de 0 a 180 minutos representa adequadamente
    os casos observados.
-   [ ] Definir critérios para separar planejamento efetivo, pausas,
    interrupções e retrabalho.
-   [ ] Confirmar modelos, tensões, correntes e datasheets dos
    componentes adquiridos.
-   [ ] Atualizar os custos com cotações reais.
-   [ ] Medir o consumo efetivo da montagem e testar a autonomia da
    bateria.
-   [ ] Executar o Blink no Wokwi e inserir o link permanente
    compartilhado.
-   [ ] Validar com professores se o alerta sonoro e o limite de tempo
    fazem sentido no contexto de uso.

## Referências técnicas

-   Analog Devices / Maxim Integrated. **DS3231: Extremely Accurate
    I²C-Integrated RTC/TCXO/Crystal**. [Datasheet
    oficial](https://www.analog.com/media/en/technical-documentation/data-sheets/DS3231.pdf).
-   Espressif Systems. **ESP32 Series Datasheet**. [Documentação
    oficial](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf).
-   Wokwi. **ESP32 Simulator**. [Ambiente de
    simulação](https://wokwi.com/projects/new/esp32).
