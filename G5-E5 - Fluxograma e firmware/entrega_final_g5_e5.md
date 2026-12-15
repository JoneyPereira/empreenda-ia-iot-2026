# Monitoramento de temperatura com ESP32 e DHT22

## Situação

Acompanhar a temperatura ambiente de uma cozinha didática e acionar um sinalizador luminoso (LED) quando a temperatura atingir ou ultrapassar o limite definido.

## Configuração

* **Plataforma e componentes:** ESP32 (`esp32-devkit-v1`); DHT22 no **GPIO 26** (`D26`); LED vermelho no **GPIO 14** (`D14`); intervalo de aquisição **2000 ms**.

* **Grandeza:** temperatura em `°C` (com leitura complementar de umidade relativa em `%` exibida no monitor serial).

* **LED ligado:** indica que a temperatura medida está igual ou acima do limite crítico (`>= 50.0 °C`).

* **Dependências:** `DHT sensor library for ESPx` (`<DHTesp.h>`) — *Pendente: registrar a versão exata exibida no Library Manager / `libraries.txt` do Wokwi*.

## Regra

* **Regra de decisão (comparação inclusiva):** se a leitura for válida e `temperatura >= 50.0 °C`, o LED no GPIO 14 é ligado (`HIGH`); se `temperatura < 50.0 °C`, o LED permanece desligado (`LOW`).

* **Falha (leitura inválida):** caso `!isnan(data.temperature)` seja falso ou `dht.getStatus() != DHTesp::ERROR_NONE`, o programa registra `FALHA` no monitor serial, desliga o LED (`LOW`) por segurança e aguarda o próximo ciclo de `2000 ms`.

* **Recuperação:** assim que uma nova leitura válida for obtida no ciclo seguinte, o firmware volta a exibir temperatura e umidade no monitor serial e reaplica normalmente a comparação `temperatura >= 50.0 °C`.

* **Justificativa:** o limite de `50.0 °C` está dentro da faixa permitida (`-39 °C` a `79 °C`), garante que os testes de fronteira ($\pm 1\text{ }^\circ\text{C}$) operem dentro da faixa do sensor DHT22 e o intervalo de `2000 ms` respeita o tempo mínimo de amostragem do sensor.

## Fluxo

Iniciar com o LED desligado (`LOW`) $\rightarrow$ ler temperatura e umidade do DHT22 $\rightarrow$ validar a leitura (`!isnan` e `ERROR_NONE`) $\rightarrow$ **se inválida:** imprimir `FALHA` no Serial e desligar o LED (`LOW`) $\rightarrow$ **se válida:** imprimir umidade e temperatura no Serial e decidir (`temperatura >= 50.0 °C` $\rightarrow$ ligar LED `HIGH`; senão $\rightarrow$ desligar LED `LOW`) $\rightarrow$ aguardar `2000 ms` $\rightarrow$ repetir o ciclo.

```
flowchart TD
    A([Início]) --> B[Inicializar ESP32<br/>e desligar LED]
    B --> C[Ler temperatura e umidade]
    C --> D{Leitura válida?}

    D -- Não --> E[Registrar FALHA]
    E --> F[Desligar LED]

    D -- Sim --> G{Temperatura >= 50 °C?}
    G -- Sim --> H[Ligar LED]
    G -- Não --> I[Desligar LED]

    F --> J[Aguardar 2000 ms]
    H --> J
    I --> J

    J --> C

```

## Alteração

* **Antes (projeto de referência):** limiar de temperatura inferior e execução sem validação explícita de falha / com intervalo reduzido (`250 ms` na versão inicial testada).

* **Depois (versão atual):** limite definido em `LIMITE_TEMP = 50.0` (`>= 50.0 °C`), intervalo padronizado em `INTERVALO_MS = 2000` (`2000 ms`), inicialização explícita do LED em `LOW` e tratamento de leitura inválida (`FALHA` + LED desligado).

* **Cenário cujo comportamento mudou:** em `49.9 °C` (ou em um limite anterior como `28 °C` / `30 °C`), um limiar menor acionaria o LED; com a nova regra (`>= 50.0 °C`), a `49.9 °C` o LED permanece desligado e passa a ligar exatamente a partir de `50.0 °C`. Além disso, em caso de erro de leitura do sensor, o sistema agora registra `FALHA` e garante o LED desligado em vez de operar com dado inválido.

## Projeto

https://wokwi.com/projects/483376414282191873

## Testes

| Entrada / Situação | Esperado | Observado | 
| ----- | ----- | ----- | 
| Abaixo do limite (`49.0 °C` / `49.9 °C`) | Exibir temperatura (`49.00` / `49.90`) e umidade no Serial; LED desligado (`LOW`) | Serial exibiu `Temperature is :49.90` e `Humidity is :40.00`; LED permaneceu desligado (`LOW`) | 
| Exatamente no limite (`50.0 °C`) | Exibir temperatura (`50.00`) e umidade no Serial; LED ligado (`HIGH`) pela regra inclusiva (`>=`) | Serial exibiu `Temperature is :50.00` e `Humidity is :40.00`; LED acendeu (`HIGH`) | 
| Acima do limite (`51.0 °C` / `51.1 °C`) | Exibir temperatura (`51.00` / `51.10`) e umidade no Serial; LED ligado (`HIGH`) | Serial exibiu `Temperature is :51.10` e `Humidity is :46.00`; LED aceso (`HIGH`) *(opcional: repetir em `51.0 °C` com umidade `40.0%` para manter o mesmo lote)* | 
| Leitura inválida (sensor desconectado / falha simulada) | Imprimir `FALHA` no Serial e manter LED desligado (`LOW`) | Pendente: desconectar temporariamente o pino de dados (`SDA`) na simulação, executar e registrar o resultado observado | 
| Recuperação (nova leitura válida após falha, ex.: `49.0 °C` ou `-1.0 °C`) | Voltar a exibir temperatura e umidade no Serial e aplicar a regra (`LED LOW` abaixo de `50.0 °C`) | Pendente: reconectar o sensor após o teste de falha, executar e registrar o resultado observado | 

## Checklist declarado pelo aluno

* \[x\] **1. Problema e regra:** descrevi a grandeza (`temperatura`), a unidade (`°C`), o limite (`>= 50.0 °C`) e o significado da saída (`LED ligado` = temperatura igual ou acima de `50.0 °C`).

* \[x\] **2. Fluxograma:** mostrei leitura, validação, dois caminhos da decisão, ação e repetição/intervalo (`2000 ms`).

* \[x\] **3. Projeto acessível:** incluí o link da versão final (`https://wokwi.com/projects/483376414282191873`), com código, montagem e dependências necessários *(conferir acesso em janela anônima)*.

* \[x\] **4. Alteração explicada:** identifiquei o valor ou regra anterior, o novo e um cenário cujo comportamento mudou.

* \[x\] **5. Testes de fronteira:** registrei esperado e observado abaixo (`49.9 °C`), exatamente no limite (`50.0 °C`) e acima dele (`51.1 °C`).

* \[ \] **6. Falha e recuperação:** registrei o que acontece sem leitura válida e após uma nova leitura válida *(marcar após executar e preencher as duas últimas linhas da tabela)*.

* \[x\] **7. Coerência:** conferi que desenho, pinos (`GPIO 26` e `GPIO 14`), intervalo (`2000 ms`), regra (`>= 50.0 °C`), código e resultados descrevem a mesma versão.

## Relação com a minha solução (Opcional)

A lógica de leitura periódica, validação de integridade do dado e comparação com um limiar crítico reproduz a estrutura de monitoramento local do projeto, usando temperatura em `°C` e intervalo de `2000 ms` como parâmetros didáticos do simulador Wokwi.