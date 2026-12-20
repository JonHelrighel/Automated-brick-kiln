# Firmware

O programa atual é o `forno_esp32`, em C, para ESP32 com ESP-IDF. Ele lê a temperatura uma vez por segundo e controla a resistência com um PI.

## Compilação

Com o ESP-IDF instalado:

```bash
cd forno_esp32
idf.py set-target esp32
idf.py build flash monitor
```

Os arquivos `CMakeLists.txt` e `sdkconfig` desse projeto foram copiados da versão de malha aberta. O projeto ainda não foi compilado com essa organização de pastas.

## Pinos

| GPIO | Função |
|---|---|
| 2 | Botão de ligar |
| 14 | Botão de iniciar |
| 4 e 16 | Motor da porta |
| 5 | Relé da resistência |
| 25 | Termopar, já condicionado (ADC2, canal 9) |
| 26 | Fim de curso das portas (ADC2, canal 8) |

O ADC2 do ESP32 não funciona junto com o Wi-Fi. Para ligar o forno à rede na AE IV, será preciso mudar essas duas entradas para o ADC1.

## Controle

A referência está fixa em 600 °C na variável `ref` do `main.c`. O relatório limita o protótipo a 350 °C, então mude esse valor antes de ligar o forno. Os ganhos são `kp = 0,01654` e `ti = 6954 s`.

O alarme acima de 400 °C e o desligamento acima de 450 °C, previstos no projeto, não estão neste programa. Não deixe o forno ligado sem alguém por perto.

A máquina de estados, com portas e carrinhos, está no `main.c` como comentário.

## Pastas

| Pasta | Conteúdo |
|---|---|
| `forno_esp32` | Programa atual, com controle PI |
| `versoes_anteriores/maquina_de_estados` | Primeira versão, com a sequência do processo |
| `versoes_anteriores/ensaio_malha_aberta` | Potência fixa, para levantar a curva do forno |
| `testes/leitura_adc` | Leitura do conversor analógico |
| `testes/fim_de_curso` | Acionamento da porta com fim de curso |
| `testes/entradas_saidas_v1` e `v2` | Teste de pinos |
| `coolterm` | Configuração do terminal serial usado nos ensaios |
