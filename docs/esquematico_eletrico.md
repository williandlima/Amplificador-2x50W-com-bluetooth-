# Esquemático elétrico — Amplificador BT 2x50W (ESP32 + PCM5102A + TPA3116D2)

Detalhamento de pinagem e ligações entre os blocos. Este documento serve de base
para desenhar o esquemático em uma ferramenta de ECAD (KiCad/EasyEDA); não
substitui a simulação/roteamento, mas define todas as conexões elétricas.

## 1. ESP32-WROOM ↔ DAC PCM5102A (barramento I2S)

O ESP32 clássico (WROOM/WROVER) tem periférico I2S mapeável em qualquer GPIO.
Pinagem sugerida (evita pinos de boot/strapping: GPIO0, 2, 5, 12, 15):

| Sinal I2S      | GPIO ESP32 | Pino PCM5102A | Observação                          |
|----------------|-----------|---------------|--------------------------------------|
| BCK (bit clock)| GPIO26    | BCK           |                                       |
| WS / LRCK      | GPIO25    | LCK           |                                       |
| DATA (SD)      | GPIO22    | DIN           |                                       |
| —              | —         | SCK           | Ligar ao **GND** (usa PLL interno do PCM5102A, sem clock mestre externo) |
| —              | —         | FMT           | GND = I2S padrão                     |
| —              | —         | XSMT          | Ligar a **3V3** (via resistor de pull-up 10k) — habilita saída; ligar a um GPIO se quiser mute por software |
| —              | —         | DEMP          | GND = de-emphasis off                |
| —              | —         | VIN           | **3V3** (regulador do próprio módulo aceita 5V, verificar breakout usado) |
| —              | —         | GND           | GND comum digital                    |

> Módulos PCM5102A "breakout" chineses geralmente já trazem regulador 3V3 e
> aceitam VIN de 5V. Confirmar no módulo específico antes de alimentar com 5V direto no VIN do chip.

## 2. DAC PCM5102A ↔ TPA3116D2 (áudio analógico)

| PCM5102A | TPA3116D2 (módulo) | Observação |
|----------|--------------------|------------|
| OUTL     | IN L (+)           | Acoplar via capacitor de 1–2,2 µF (a maioria dos módulos TPA3116D2 já traz o capacitor de entrada) |
| OUTR     | IN R (+)           | idem |
| AGND     | GND (entrada de sinal) | Referência comum — **não** ligar ao GND de potência (24V) no mesmo ponto; unir apenas no ponto de estrela da fonte |

Se o módulo TPA3116D2 usado tiver entrada diferencial (IN+/IN-), ligar o OUTL/OUTR
do DAC ao IN+ e o IN- ao AGND por resistor (ver datasheet do módulo específico).

## 3. TPA3116D2 — potência e saída

| Pino          | Ligação                                  |
|---------------|-------------------------------------------|
| PVCC          | 24V (saída direta da fonte chaveada)       |
| GND (potência)| GND da fonte 24V (retorno de potência)     |
| OUT L+/L-     | Alto-falante 40W esquerdo (4Ω)             |
| OUT R+/R-     | Alto-falante 40W direito (4Ω)              |
| MUTE          | Pull-up para 3V3 (ou GPIO ESP32 p/ mute controlado) |
| GAIN          | Configurar via resistor/jumper conforme datasheet do módulo (definir ganho ~20-32 dB conforme sensibilidade desejada) |

## 4. Alimentação

```
Rede AC ──► Fonte chaveada 24V/4-5A ──┬──► PVCC do TPA3116D2 (potência)
                                       └──► Buck 24V→5V ──► 5V lógica
                                                            ├─► ESP32 (VIN/5V)
                                                            └─► PCM5102A (VIN, se aceitar 5V)
```

- **Separação de terras**: usar topologia de terra em estrela. O GND de
  potência (24V/saída dos alto-falantes) e o GND de lógica/áudio (ESP32/DAC)
  devem se unir em **um único ponto**, próximo ao negativo da fonte 24V —
  nunca em múltiplos pontos, para evitar loops de terra e ruído acoplado no áudio.
- **Desacoplamento**:
  - Fonte 24V → TPA3116D2: capacitor eletrolítico 470–1000 µF/35V + cerâmico 100nF
    o mais próximo possível do pino PVCC do módulo.
  - Buck 5V → ESP32/DAC: capacitor eletrolítico 100 µF/16V na saída do buck +
    100nF cerâmico próximo a cada VIN (ESP32 e DAC).
  - PCM5102A: capacitores de desacoplamento 100nF + 10µF no VIN, conforme datasheet.
- **Fusível**: colocar fusível (ex. 5A) na entrada AC ou no barramento 24V, antes da fonte/PVCC.

## 5. Opcional — Display OLED + Encoder

| Sinal   | GPIO ESP32 sugerido |
|---------|----------------------|
| SDA     | GPIO21               |
| SCL     | GPIO22 *             |
| Encoder A | GPIO32             |
| Encoder B | GPIO33             |
| Encoder SW (botão) | GPIO27    |

\* **Atenção**: GPIO22 já está reservado para I2S DATA no item 1. Se for usar o
display OLED, realocar o DATA do I2S para outro GPIO livre (ex. GPIO23) para
não haver conflito.

## 6. Pontos de atenção de projeto

1. Confirmar se o módulo ESP32 usado é WROOM/WROVER (BT Classic) — módulos
   S3/C3/S2 **não** suportam A2DP sink.
2. Roteamento do sinal analógico (DAC→ampli) deve ser curto e, se possível,
   com par trançado/blindado, afastado dos condutores de 24V e das trilhas
   de PWM do TPA3116D2.
3. Dissipador obrigatório no TPA3116D2 para uso contínuo em 2x50W.
4. Validar a impedância real dos alto-falantes reaproveitados (4Ω vs 8Ω) —
   isso afeta a potência real entregue pelo TPA3116D2.
