# Amplificador Bluetooth 2x50W com ESP32

Reaproveitamento de alto-falantes de home theater (40W) em um amplificador
com recepção de áudio via Bluetooth controlado por ESP32.

## Arquitetura

| Bloco         | Componente                      | Função                                   |
|---------------|----------------------------------|--------------------------------------------|
| Alimentação   | Fonte chaveada 24V/4-5A + buck 5V | Potência pro ampli + lógica separada       |
| Recepção BT   | ESP32-WROOM (BT Classic)         | A2DP Sink via lib `BluetoothA2DPSink`      |
| Conversão     | DAC PCM5102A                     | I2S → áudio analógico L/R                  |
| Amplificação  | TPA3116D2 (classe D)             | 2x50W @ 4Ω, compatível com caixas de 40W   |
| Saída         | 2x alto-falantes 40W             | Canais L/R                                 |
| Opcional      | Display OLED I2C + botões/encoder | Volume, pareamento, standby                |

### Decisões técnicas chave

- ESP32 precisa ser **WROOM/WROVER clássico** — S3 e C3 não têm Bluetooth
  Classic (só BLE), logo não fazem A2DP sink.
- Sinal de áudio digital (I2S) só é convertido pra analógico depois do
  ESP32, via DAC dedicado — evita passar áudio bruto direto pro ampli.
- Alimentação do estágio de potência (24V) separada da lógica (5V) para
  reduzir ruído acoplado no áudio.
- **Alternativa mais simples** (sem ESP32 no áudio): módulo BT dedicado com
  DAC embutido (XY-WRBT/KCX-A60), deixando o ESP32 só como controlador
  periférico.

## Documentação

- [`docs/diagrama_amplificador_bt.mermaid`](docs/diagrama_amplificador_bt.mermaid) —
  diagrama de blocos do fluxo BT → ESP32 → DAC → TPA3116D2 → caixas.
- [`docs/esquematico_eletrico.md`](docs/esquematico_eletrico.md) —
  pinagem detalhada ESP32↔DAC↔ampli, desacoplamento e terra em estrela.
- [`docs/lista_de_compras.md`](docs/lista_de_compras.md) —
  lista de componentes com part numbers/referências de busca.

## Próximos passos

- [ ] Layout de PCB (ou placa perfurada) a partir do esquemático elétrico.
- [ ] Firmware ESP32 (A2DP Sink + I2S + controle de UI opcional).
- [ ] Testes de bancada: ruído de fundo, THD, temperatura do dissipador em uso contínuo.
