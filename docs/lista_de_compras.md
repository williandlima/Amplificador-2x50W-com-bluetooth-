# Lista de compras — Amplificador BT 2x50W (ESP32)

Lista de componentes com part numbers/referências de busca. Preços variam
por fornecedor (AliExpress, Mercado Livre, distribuidoras nacionais como
Digi-Key/Mouser/Filipeflop/Robocore) — cotar antes de comprar.

## Núcleo do sistema

| Qtd | Item                                   | Part number / busca sugerida                         | Observação |
|-----|-----------------------------------------|--------------------------------------------------------|------------|
| 1   | ESP32-WROOM-32 (dev board)              | "ESP32 DevKit V1 WROOM-32" (ex. NodeMCU-32S)            | **Não** comprar ESP32-S3/C3/S2 — sem BT Classic |
| 1   | DAC I2S                                 | PCM5102A breakout board ("PCM5102A DAC I2S module")     | Verificar VIN aceito (3V3 ou 5V) |
| 1   | Módulo amplificador classe D            | TPA3116D2 2x50W (módulo com dissipador, ex. "TPA3116D2 2x50W stereo board") | Preferir versão com dissipador de alumínio incluso |
| 2   | Alto-falante 40W (reaproveitado)        | —                                                        | Já disponível (home theater) |

## Alimentação

| Qtd | Item                                   | Part number / busca sugerida                         | Observação |
|-----|-----------------------------------------|--------------------------------------------------------|------------|
| 1   | Fonte chaveada 24V/4-5A                 | "Fonte chaveada 24V 5A" ou fonte open-frame 24V 120W    | Dimensionar para pico de 2x50W + margem |
| 1   | Módulo buck 24V→5V                      | MP1584EN ou LM2596 step-down module                     | Ajustar trimpot para 5V antes de conectar à lógica |
| 1   | Fusível + porta-fusível                 | Fusível 5A 20mm + suporte                               | Proteção na entrada AC ou barramento 24V |
| 1   | Interruptor liga/desliga                | Chave gangorra 250V/6A                                  | |
| 1   | Cabo de força + plugue AC               | —                                                        | |

## Opcional — interface de usuário

| Qtd | Item                                   | Part number / busca sugerida                         | Observação |
|-----|-----------------------------------------|--------------------------------------------------------|------------|
| 1   | Display OLED I2C 0.96"                  | SSD1306 128x64 I2C                                       | |
| 1   | Encoder rotativo com botão              | KY-040                                                   | Volume/navegação/pareamento |

## Passivos e conectores

| Qtd | Item                                   | Especificação                                          |
|-----|-----------------------------------------|----------------------------------------------------------|
| 2   | Capacitor eletrolítico                  | 1000 µF / 35V (desacoplamento PVCC)                       |
| 4   | Capacitor cerâmico                      | 100 nF (desacoplamento geral, próximo a cada IC/módulo)   |
| 1   | Capacitor eletrolítico                  | 100 µF / 16V (saída do buck 5V)                           |
| 2   | Resistor pull-up                        | 10 kΩ (XSMT, MUTE se necessário)                          |
| 2   | Bornes/terminais parafuso                | Para saída dos alto-falantes (2 vias, passo 5mm)          |
| 1   | Conector de alimentação DC              | Jack ou bornes para 24V, compatível com a fonte           |
| —   | Fios                                     | 22-24 AWG para sinal/lógica; 18-20 AWG para alimentação/alto-falantes |
| 1   | Placa perfurada ou PCB                  | Para montagem definitiva (ou protoboard para testes)      |

## Mecânica

| Qtd | Item                                   | Observação |
|-----|-----------------------------------------|------------|
| 1   | Gabinete/caixa                          | Reaproveitar caixa do home theater ou gabinete novo com ventilação para o dissipador |
| —   | Parafusos, espaçadores, passa-fios      | Fixação das placas e dissipador |
| 1   | Dissipador adicional (se necessário)    | Caso o módulo TPA3116D2 não inclua dissipador suficiente para uso contínuo |

## Notas de compra

- Priorizar módulos TPA3116D2 com filtro de saída (indutores/ferrite) já
  presente na placa — reduz EMI e simplifica a montagem.
- Conferir se o breakout do PCM5102A já traz regulador de tensão e filtro
  analógico na saída (a maioria dos módulos comerciais já inclui).
- Cotar a fonte 24V com margem de corrente (ex. 5A) mesmo que o consumo
  médio seja menor — evita quedas de tensão em picos de potência.
