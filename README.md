# Forno elétrico automatizado para tijolos

Protótipo de um forno elétrico que controla a temperatura, abre as portas e movimenta os tijolos em carrinhos. É o projeto das Atividades de Extensão do curso de Engenharia de Controle e Automação, em Chapecó (SC), feito por um grupo de quatro alunos.

A demanda veio da Olaria Modesto, de Humaitá (RS), que produz cerca de 30 mil tijolos por dia em fornos a carvão. O aquecimento desigual causa quebras e diferença de qualidade na mesma fornada.

<p align="center">
  <img src="midia/montagem/2025-12-17/teste_de_aquecimento_do_forno.jpeg" height="330" alt="Interior do forno com as resistências acesas">
  <img src="docs/img/forno_3d.jpg" height="330" alt="Projeto do forno em 3D, com trilhos, portas, IHM e painel elétrico">
</p>

[Relatórios e apresentações](docs/README.md) | [Peças em 3D](hardware/README.md) | [Firmware](firmware/README.md) | [Ensaios e controle](controle/README.md) | [Supervisório](supervisorio/README.md) | [Fotos da montagem](midia/README.md)

## Etapas

O projeto é dividido em cinco Atividades de Extensão (AE), uma por semestre.

| Etapa | Semestre | O que foi feito |
|---|---|---|
| AE I | 2025/1 | Levantamento com a olaria, requisitos, escolha da solução e primeiro modelo 3D |
| AE II | 2025/2 | Construção do forno, das portas, dos carrinhos e do painel elétrico |
| AE III | 2026/1 | Medição de temperatura, modelo matemático e controlador PI |
| AE IV | 2026/2 | Supervisório com banco de dados e receitas de temperatura (material parcial) |
| AE V | | Atualização do forno, ainda não iniciada |

## Como funciona

Um ESP32 lê a temperatura por um termopar tipo K e liga a resistência de níquel-cromo por um relé de estado sólido (SSR-40 DA). A potência é ajustada pelo tempo ligado dentro de ciclos de 10 segundos.

As portas sobem e descem com um motor de vidro elétrico de 12 V, acionado por uma ponte H L293N. Chaves de fim de curso informam a posição delas.

No projeto, os tijolos entram e saem em carrinhos, sobre trilhos. O firmware atual controla a temperatura. A sequência completa, com portas e carrinhos, está escrita no código, mas desativada.

<p align="center"><img src="midia/montagem/2025-12-17/painel_no_teste_de_aquecimento_do_forno.jpeg" width="520" alt="Painel elétrico com fonte, contatora, relé e ESP32"></p>

## Resultados

No primeiro acionamento, em 17 de dezembro de 2025, o forno chegou a 170 °C e mostrou vazamentos de calor. Depois de refazer a vedação das portas e pôr tijolos refratários no teto, passou de 30 a 320 °C em cerca de uma hora.

Na AE III, o controlador PI foi testado com degraus e rampas. O protótipo trabalha de 100 a 350 °C. A queima real de tijolos pede de 850 a 1050 °C.

| Ensaio | Referência | Medido |
|---|---|---|
| Validação do sensor | 125 °C | 124,8 °C |
| Validação do sensor | 180 °C | 175,4 °C |

<p align="center"><img src="docs/img/ensaio_rampa.png" width="680" alt="Temperatura seguindo uma rampa de 50 a 150 °C e potência aplicada"></p>

No ensaio acima, a temperatura (azul) segue uma rampa de 50 a 150 °C (laranja). O gráfico de baixo mostra a potência aplicada.

A meta de aquecer 15 °C por minuto não foi atingida, porque a rede monofásica limita a potência. O grupo recomenda alimentação trifásica e melhor isolamento.

## Arquivos

```
docs/           relatórios, apresentações, planilhas e diagramas de cada AE
hardware/       peças e montagens em SolidWorks, desenhos em PDF e STL
eletrica/       projeto no EPLAN, diagramas em PDF e simulações no PSIM
firmware/       programa do ESP32 e testes
controle/       ensaios do forno e projeto do controlador no MATLAB
supervisorio/   banco de dados, telas e máquina de estados
midia/          fotos da montagem, por data
```

Os arquivos grandes estão no Git LFS. Instale o [Git LFS](https://git-lfs.com) antes de clonar. Quem baixar o ZIP pelo GitHub pode receber só os atalhos no lugar dos modelos 3D e dos relatórios.

```bash
git lfs install
git clone https://github.com/JonHelrighel/Automated-brick-kiln.git
```

## Equipe

- Eduardo Paz Putti
- João Emiliano Helrighel Freitas ([@JonHelrighel](https://github.com/JonHelrighel))
- Gabriel Dettenborn
- Raian Lobato

Organizei este repositório a partir dos arquivos do grupo. O Eduardo mantém outra versão em [EduardoPaz01/AE-Tijolos](https://github.com/EduardoPaz01/AE-Tijolos).
