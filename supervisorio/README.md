# Supervisório

Parte da AE IV. O operador define pontos de temperatura ao longo do tempo, e o sistema calcula a curva entre eles. Essa sequência é a receita, e ela serve para tijolos e para o tratamento térmico de outras peças.

<p align="center">
  <img src="../docs/img/tela_parametros.png" height="430" alt="Tela para definir os pontos da receita">
  <img src="maquina_de_estados.png" height="430" alt="Máquina de estados do supervisório">
</p>

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `telas/1_parametros.html` | Tela da receita para celular, a primeira de quatro previstas |
| `telas/Tela_IHM.html` | A mesma função em tela grande |
| `banco_de_dados/banco_forno.mwb` | Modelo do banco, no MySQL Workbench |
| `maquina_de_estados.drawio` | Máquina de estados, no draw.io |

As telas abrem direto no navegador. Elas ainda não se comunicam com o banco nem com o forno.

## Banco de dados

| Tabela | Guarda |
|---|---|
| `Receita` | Título da receita |
| `Ponto` | Tempo, temperatura e ordem de cada ponto da receita |
| `Ensaio` | Nome, data, receita usada e estado |
| `Medida` | Temperatura real e de referência ao longo do ensaio |
