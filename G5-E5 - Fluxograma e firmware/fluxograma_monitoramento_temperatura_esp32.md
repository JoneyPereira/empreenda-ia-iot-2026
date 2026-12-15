# Fluxograma — Monitoramento de temperatura com ESP32 e DHT22

## Objetivo

Representar o fluxo de execução do firmware que lê a temperatura e a umidade do sensor DHT22, valida a leitura e controla um LED conforme o limite de temperatura definido.

## Fluxo de funcionamento

1. **Início:** inicializar o ESP32 e configurar o LED como desligado.
2. **Leitura:** obter a temperatura e a umidade do sensor DHT22.
3. **Validação:** verificar se a leitura é válida.
   - **Não:** registrar `FALHA` e desligar o LED.
   - **Sim:** continuar para a decisão de temperatura.
4. **Decisão:** verificar se a temperatura é maior ou igual a `50 °C`.
   - **Sim:** ligar o LED.
   - **Não:** desligar o LED.
5. **Espera:** aguardar `2000 ms`.
6. **Repetição:** retornar à leitura do sensor e repetir o ciclo.

## Diagrama em Mermaid

```mermaid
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

## Resumo da regra de decisão

| Condição | Ação do LED |
|---|---|
| Leitura inválida | Desligar |
| Temperatura menor que 50 °C | Desligar |
| Temperatura igual ou maior que 50 °C | Ligar |

## Observação

Após a espera de `2000 ms`, o programa retorna à leitura do sensor. Assim, o monitoramento é contínuo.
