# Comunicação — Projeto Explô

## Requisitos

* **Solução:** monitoramento do tempo gasto por professores da Educação Infantil e dos anos iniciais do Ensino Fundamental para planejar e estruturar atividades científicas investigativas (faixa inicial esperada: `0` a `180 minutos` por atividade, medida em `minutos` a partir de eventos marcados fisicamente com referência temporal do RTC DS3231).
* **Primeiro enlace:** `20 m` (estimativa interna na sala dos professores / ambiente escolar até o ponto de acesso Wi-Fi local, sujeito a ensaio de cobertura e atenuação por paredes).
* **Dispositivos:** `5 dispositivos` (placas ESP32 DevKit V1 com rádio integrado, representando um piloto escolar com 5 professores).
* **Payload por mensagem:** `12 bytes` (somente carga útil da aplicação; exclui cabeçalhos TCP/IP, TLS, quadros Wi-Fi, reconexões e retransmissões).
* **Formato do payload (12 bytes):**
  * `id_dispositivo` (`2 bytes`, `uint16`): identificador único da placa do professor.
  * `tipo_evento` (`1 byte`, `uint8`): código do evento (`1 = início`, `2 = pausa`, `3 = retomada`, `4 = término`, `5 = status periódico`).
  * `timestamp_rtc` (`4 bytes`, `uint32`): marca temporal Unix em segundos lida do DS3231.
  * `duracao_acumulada_s` (`2 bytes`, `uint16`): tempo efetivo acumulado na atividade em segundos (`0` a `65.535 s`, cobrindo até ~18,2 h).
  * `status_validade` (`1 byte`, `uint8`): indicador de integridade da leitura do RTC/botões e alerta de limite (`bit 0 = dado válido`, `bit 1 = alerta de tempo atingido`).
  * `contador_sequencia` (`2 bytes`, `uint16`): número sequencial da mensagem para detecção de perdas e deduplicação no servidor.
* **Intervalo de envio:** `300 s` (`5 minutos`, adotado como premissa de cálculo para envio periódico de consolidação/heartbeat durante o planejamento; eventos de botão podem ser enfileirados e enviados nessa janela ou sob demanda).
* **Alimentação:** bateria `3,7 V / 2.000 mAh` (com possibilidade de uso estacionário ligado à fonte USB `5 V` na mesa de planejamento). *Nota de coerência com a E4:* na E4, a autonomia estimada de `18,8 horas` (`85 mA` médios com `80%` de aproveitamento) considerou Wi-Fi e Bluetooth desligados; com rádio Wi-Fi ativo em ciclos de `300 s`, torna-se necessário ativar o rádio apenas na janela de transmissão (*modem-sleep* / *light-sleep*) para preservar a autonomia da bateria.
* **Mobilidade:** pontos semi-fixos / baixa mobilidade interna (dispositivo utilizado na mesa de trabalho da sala dos professores ou transportado entre salas dentro da mesma escola).
* **Infraestrutura disponível ou prevista:** rede local Wi-Fi escolar existente (`2,4 GHz`) com roteador/ponto de acesso energizado e saída para a internet; servidor em nuvem / aplicação web a ser provisionado para recepção e análise dos registros.
* **Acompanhamento:** contínuo ao longo do período letivo (sincronização automática a cada `300 s` quando conectado, sem depender de coleta manual por cabo).
* **Uso e prazo (atraso aceitável):** professores e coordenação pedagógica acompanham o tempo total gasto por atividade, as etapas com maior esforço e a incidência de pausas/retrabalho. Como o uso é analítico e de gestão pedagógica (e não controle crítico em tempo real), aceita-se atraso de atualização no painel de até `5 a 15 minutos` (`300 s` a `900 s`).
* **Prioridades declaradas (1 a 5):** alcance `2` (ambiente interno escolar curto), capacidade `3` (baixo volume por nó, mas flexível para metadados futuros), economia de energia `4` (operação em bateria na mesa do professor).

---

## Volume de payload

Premissas aplicadas: `5 dispositivos`, payload útil de `12 bytes/mensagem` e intervalo médio de envio de `300 s` (`1 dia = 86.400 s`).

* **Mensagens por dispositivo por dia:**
  $$\frac{86.400\text{ s/dia}}{300\text{ s/mensagem}} = 288\text{ mensagens/(dispositivo}\cdot\text{dia)}$$

* **Mensagens por dia (conjunto dos 5 dispositivos):**
  $$\frac{86.400\text{ s/dia}}{300\text{ s/mensagem}} \times 5\text{ dispositivos} = 1.440\text{ mensagens/dia em média}$$

* **Bytes de payload por dia (conjunto dos 5 dispositivos):**
  $$1.440\text{ mensagens/dia} \times 12\text{ bytes/mensagem} = 17.280\text{ bytes/dia}\text{ (ou } 0,01728\text{ MB decimais / } 17,28\text{ kB decimais)}$$

* **Taxa média útil de payload por dispositivo:**
  $$\frac{8\text{ bits/byte} \times 12\text{ bytes}}{300\text{ s}} = \frac{96\text{ bits}}{300\text{ s}} = 0,32\text{ bit/s por dispositivo}$$
  *(Para o conjunto dos 5 dispositivos, a taxa média agregada de payload útil é de `1,60 bit/s`.)*

> **Distinção importante:** os valores acima (`17.280 bytes/dia` e `0,32 bit/s`) referem-se **exclusivamente ao payload útil** da aplicação. O tráfego total real na rede será maior devido ao overhead de cabeçalhos HTTP/TCP/IP, negociação TLS, quadros IEEE 802.11, associações DHCP/Wi-Fi e eventuais retransmissões; da mesma forma, o armazenamento no banco de dados incluirá índices, metadados de registro e histórico consolidado.

---

## Escolha

* **Rádio / rede do primeiro trecho:** **Wi-Fi (`IEEE 802.11 b/g/n` em `2,4 GHz`)**, integrado nativamente no **ESP32 DevKit V1**.
* **Protocolo no trecho de aplicação:** **HTTPS (`HTTP/1.1` ou `HTTP/2` sobre TLS, método `POST` com payload JSON/binário)** entre a rede IP da escola e o servidor de aplicação do Projeto Explô.
* **Coerência com a E2/E4:** na E2/E4 foi selecionado o **ESP32 DevKit V1** justamente pela integração de processamento local e conectividade embarcada, dispensando módulos de rádio externos e mantendo o orçamento estimado (`R$ 89,69`).

### Justificativa (alcance, volume, energia e protocolo)

1. **Alcance e infraestrutura:** em ambientes escolares internos típicos, pontos de acesso Wi-Fi `2,4 GHz` cobrem raios de `20 m` a `30 m` com paredes internas (sujeito a ensaio no local), aproveitando a infraestrutura de rede IP já existente na escola sem custo adicional de gateway dedicado.
2. **Volume e capacidade:** a taxa útil de `0,32 bit/s` por dispositivo (`17.280 bytes/dia` no total) é irrisória frente à capacidade útil típica do Wi-Fi `802.11n` (dezenas de Mbit/s), garantindo folga ampla mesmo com sobrecarga de cabeçalhos TLS/HTTP e compartilhamento da rede escolar.
3. **Energia:** embora o Wi-Fi tenha picos de corrente elevados durante a transmissão (`~160–240 mA` segundo o datasheet do ESP32), o ciclo de trabalho é muito baixo (`1 envio a cada 300 s`, durando poucos segundos). Mantendo o rádio desligado entre envios e operando com *sleep* ou alimentação USB na mesa, o consumo médio permanece compatível com a operação diária.
4. **Protocolo de aplicação (`HTTPS` em vez de `MQTT`):** o padrão de troca principal do Projeto Explô é **transacional / envio de registros consolidados com confirmação de recebimento** (*request/response*: o dispositivo envia o lote de eventos/status e aguarda o código `200 OK` ou `201 Created` para liberar a fila local), não havendo necessidade de assinatura contínua de tópicos em tempo real ou fan-out para múltiplos consumidores simultâneos. Além disso, `HTTPS` atravessa firewalls escolares na porta `443` com muito mais facilidade do que portas MQTT (`1883`/`8883`), que frequentemente são bloqueadas em redes institucionais.

### Alternativa comparada sob os mesmos requisitos

* **Alternativa avaliada:** **BLE (`Bluetooth Low Energy 4.2/5.0`, também integrado no ESP32)** no primeiro enlace, utilizando um smartphone do professor ou um gateway BLE-Wi-Fi fixo na sala como intermediário, combinado com `HTTPS` até o servidor.
* **Por que não foi escolhida:**
  * **Alcance e infraestrutura:** embora o BLE tenha menor consumo energético em transmissão, ele não se conecta diretamente à rede IP da escola; exigiria instalar gateways intermediários dedicados em cada sala (elevando o custo e a manutenção) ou depender do smartphone pessoal de cada professor (introduzindo falhas de pareamento, aplicativo móvel adicional e dependência da presença/bateria do celular).
  * **Comparação sob os mesmos requisitos (`20 m`, `5 dispositivos`, `12 bytes` a cada `300 s`):** como a escola já possui Wi-Fi `2,4 GHz` e o intervalo de `300 s` permite manter o rádio Wi-Fi inativo na maior parte do tempo, o **Wi-Fi direto + HTTPS** elimina intermediários extras, reduz pontos de falha operacional e simplifica a implantação para os professores.

*Fontes técnicas consultadas (15/12/2026):* Espressif Systems — *ESP32 Series Datasheet* (especificações de rádio `IEEE 802.11 b/g/n` e correntes de operação); Analog Devices — *DS3231 Datasheet*.

---

## Caminho conceitual

```mermaid
flowchart LR
    A["Dispositivo Explô<br/>(ESP32 + DS3231 + Botões)<br/><i>Operado pelo Professor</i>"]
    -->|"1. Wi-Fi 2,4 GHz (802.11)<br/>Frames 802.11 / IP"| B["Roteador / AP Wi-Fi Escolar<br/><i>Operado pela TI / Gestão Escolar</i>"]
    -->|"2. Rede IP / Internet<br/>TCP + TLS (Porta 443)"| C["API Backend Explô (HTTPS)<br/>[Conversão: payload 12 B / JSON -> Registro SQL]<br/><i>Operado pela Equipe do Projeto Explô</i>"]
    -->|"3. Persistência e Consulta<br/>SQL / HTTPS"| D["Banco de Dados e Painel Web<br/><i>Consumido por Professores e Coordenação</i>"]
```

### Conversões e responsáveis por trecho

1. **Dispositivo Explô (ESP32 DevKit V1) — *Operado pelo Professor (uso) / Firmware da Equipe Explô*:**
   * **Conversão 1 (Física $\rightarrow$ Digital):** captura os acionamentos dos *push buttons* (início, pausa, retomada, término), consulta data/hora no RTC DS3231 via barramento `I²C`, calcula a duração efetiva e aciona o buzzer local quando o limite de tempo é atingido.
   * **Conversão 2 (Estrutura interna $\rightarrow$ Payload de rede):** empacota os `12 bytes` da mensagem e encapsula em requisição `HTTPS POST` sobre TCP/IP e quadros Wi-Fi `802.11`.
2. **Roteador / Ponto de Acesso Wi-Fi Escolar — *Operado pela TI / Administração da Escola*:**
   * **Conversão 3 (Enlace sem fio $\rightarrow$ Rede IP externa):** atua como ponte/roteador entre o meio sem fio `2,4 GHz` e o link de internet da escola (NAT/roteamento IP), sem inspecionar ou alterar o conteúdo criptografado do payload.
3. **Servidor de Aplicação / API Backend Explô — *Operado pela Equipe do Projeto Explô*:**
   * **Conversão 4 (Aplicação $\rightarrow$ Modelo de negócio e armazenamento):** autentica o dispositivo, decodifica o payload de `12 bytes` (ou JSON equivalente), valida o `contador_sequencia` e o `status_validade`, classifica tempo efetivo vs. pausas e grava os registros no banco de dados.
4. **Painel Web / Relatórios — *Consumido por Professores e Coordenação Pedagógica*:**
   * Consome os indicadores consolidados via navegador (`HTTPS`) para visualizar tempo médio por atividade, etapas críticas e retrabalho.

---

## Falha e recuperação

1. **O que funciona localmente sem conexão:**
   * A marcação de início, pausa, retomada e término pelos botões, a contagem precisa de tempo pelo **RTC DS3231** (alimentado por sua bateria de backup `CR2032` + bateria principal) e o alerta sonoro do **buzzer** continuam operando **100% offline**, pois dependem apenas do processamento local no ESP32.
   * Os registros gerados durante a queda de rede são armazenados em uma **fila circular na memória não volátil (NVS / Flash / LittleFS)** do ESP32.
2. **O que não atualiza durante a falha:**
   * O **painel web** dos professores e da coordenação não recebe novos eventos em tempo real e passa a exibir um indicador de **idade da última sincronização** (ex.: *"Última atualização há 25 min — aguardando sincronização do dispositivo"*), evitando que dados incompletos sejam interpretados como planejamento encerrado.
3. **Como ocorre a recuperação após o retorno da rede:**
   * Ao restabelecer a conexão Wi-Fi e a resposta `200 OK` da API `HTTPS`, o firmware descarrega em lote os registros pendentes da fila local em ordem cronológica (usando os timestamps originais do DS3231 e o `contador_sequencia`).
   * O servidor deduplica eventuais reenvios pelo par `(id_dispositivo, contador_sequencia)` e recalcula os totais da atividade sem perda de histórico (exceto se a fila local atingir o limite máximo configurado em quedas prolongadas de vários dias).

---

## Proteção e acesso

* **Identidades e papéis:**
  * **Dispositivo (`id_dispositivo`):** cada placa ESP32 possui identidade única e token/chave de API individual para envio (`write-only` no endpoint de telemetria).
  * **Professor:** acesso de leitura/análise aos seus próprios planejamentos e indicadores individuais no painel web.
  * **Coordenação Pedagógica:** acesso de leitura aos indicadores agregados e comparativos por etapa/turma, respeitando critérios de privacidade docente.
  * **Administrador / Equipe Técnica:** gestão de cadastro de dispositivos, revogação de credenciais e manutenção do servidor.
* **Trechos protegidos e permissões:**
  * **Enlace local Wi-Fi:** proteção com criptografia **WPA2-PSK** (ou WPA3/Enterprise conforme a rede da escola) para evitar captura passiva na rede sem fio.
  * **Trânsito na internet (Dispositivo $\rightarrow$ API e Painel $\rightarrow$ Usuário):** tráfego criptografado ponta a ponta via **TLS (`HTTPS`)**, garantindo confidencialidade e integridade dos dados em trânsito e validação do certificado do servidor.
  * **Autenticação e controle de acesso:** dispositivos enviam dados com *Bearer Token* exclusivo (com permissão restrita apenas a `POST /api/v1/eventos`); usuários acessam o painel mediante login individual com controle de acesso baseado em papéis (*RBAC*).

---

## Verificações pendentes

Todos os itens abaixo são **verificações planejadas** e ainda **não foram executados** em campo:

* **Cobertura e qualidade do sinal (planejado):** medir o RSSI (`dBm`) e a taxa de perda de pacotes na sala dos professores e salas de aula da escola alvo a `20 m` (e através de divisórias) para confirmar a estabilidade do Wi-Fi `2,4 GHz`.
* **Consumo energético com rádio ativo (planejado):** medir em bancada a corrente média real do conjunto (`ESP32 + DS3231 + buzzer`) com Wi-Fi ativado a cada `300 s` (usando *light-sleep* entre envios) e recalcular a autonomia da bateria de `3,7 V / 2.000 mAh` em comparação com os `18,8 h` estimados sem rádio na E4.
* **Acesso e regras de firewall escolar (planejado):** validar na rede Wi-Fi da escola se há portal cativo (*captive portal*), bloqueio de dispositivos IoT ou restrições de saída `HTTPS` na porta `443`.
* **Teste de fila offline e recuperação (planejado):** simular desconexão do roteador durante um ciclo de planejamento de `60 minutos` e verificar o descarregamento ordenado da fila armazenada na Flash/NVS do ESP32 após a reconexão.
* **Custo de conectividade e infraestrutura (planejado):** confirmar o custo de hospedagem do servidor/banco de dados em nuvem (`R$ 0,00` em camada gratuita educacional ou plano básico estimado em `R$ 25,00–50,00/mês`, considerando que o roteador Wi-Fi e o link de internet já existem na escola).

---

## Checklist

* [x] **1. Requisitos:** indiquei alcance pretendido (`20 m`, sujeito a ensaio), bytes por mensagem (`12 bytes`), intervalo (`300 s`), quantidade (`5 dispositivos`), mobilidade (semi-fixo/baixa mobilidade interna) e energia (`bateria 3,7 V / 2.000 mAh` ou USB `5 V`), todos com unidades.
* [x] **2. Volume:** calculei mensagens (`1.440 mensagens/dia`) e bytes de payload por dia (`17.280 bytes/dia` / `0,01728 MB` decimais; `0,32 bit/s` por dispositivo), distinguindo-os explicitamente do tráfego total com cabeçalhos/retransmissões e do armazenamento.
* [x] **3. Escolhas:** nomeei rádio (`Wi-Fi IEEE 802.11 b/g/n 2,4 GHz`) e protocolo de aplicação (`HTTPS`), situando cada um no trecho correto (rádio no primeiro enlace local; HTTPS na camada de aplicação sobre rede IP).
* [x] **4. Compromissos:** justifiquei alcance, capacidade e consumo e comparei uma alternativa (`BLE 4.2/5.0` com gateway/smartphone) sob os mesmos requisitos (`20 m`, `5 dispositivos`, `12 bytes`, `300 s`).
* [x] **5. Caminho:** desenhei intermediários (`Roteador/AP Wi-Fi Escolar`), serviços (`API Backend Explô`), consumidores (`Banco de Dados e Painel Web`) e as conversões necessárias com os respectivos responsáveis em cada salto.
* [x] **6. Falha:** expliquei funcionamento local offline (botões, RTC DS3231, buzzer e fila em NVS/Flash), ausência de atualização no painel com indicação de idade do dado e recuperação ordenada após reconexão.
* [x] **7. Proteção e pendências:** identifiquei papéis (`dispositivo`, `professor`, `coordenação`, `administrador`), permissões, trechos protegidos (`WPA2` e `TLS/HTTPS`) e marquei explicitamente como **planejados** todos os testes futuros de cobertura, energia, firewall e fila offline.