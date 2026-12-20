# Ensaios e controle

O modelo do forno veio de ensaios em malha aberta, com potência fixa. O System Identification Toolbox do MATLAB ajustou uma função de primeira ordem, com 84% de aderência aos dados:

```
G(s) = 0,2207 / (s + 0,0001859)
```

A constante de tempo é de cerca de 5400 segundos, ou uma hora e meia.

<p align="center"><img src="../docs/img/identificacao.png" width="560" alt="Curva medida e curva do modelo"></p>

Com esse modelo, o grupo comparou três controladores. O PID oscilava com o ruído da medição. Entre os dois PI, o que não cancela o polo da planta foi um pouco mais rápido na simulação e é o escolhido. Os scripts de `projeto_do_controlador` usam um ajuste feito com o sinal filtrado, `G(s) = 0,1858 / (s + 0,0001438)`.

## Pastas

| Pasta | Conteúdo |
|---|---|
| `identificacao` | Ensaios em malha aberta com 25% e 50% de potência, e o ajuste do modelo |
| `projeto_do_controlador` | Os três controladores, com scripts, sessões do Control System Designer e diagramas do Simulink |
| `ensaios_malha_fechada` | Dados dos ensaios no forno, com referências de 100 a 600 °C e rampas, e a calibração do termopar |
| `filtro_termopar` | Filtro digital para o sinal do termopar |
| `simulacao_esp32` | Dados simulados para testar o programa |

Os nomes dos arquivos de dados indicam o controlador e a referência. `CONTROLE_PI_REF_150_SEM_FILTRO.txt`, por exemplo, é o ensaio do PI em 150 °C, sem filtro no sinal.

Os scripts usam variáveis que estão nos arquivos `.mat`. Carregue no MATLAB o `.mat` da mesma pasta antes de rodar o script.
