# Peças e montagens

O projeto mecânico foi feito no SolidWorks. A versão atual está em `forno`, com uma pasta para cada conjunto:

| Pasta | Conjunto | Código das peças |
|---|---|---|
| [`FORNO`](forno/FORNO) | Câmara e montagem completa | FNR |
| [`PORTA FORNO`](forno/PORTA%20FORNO) | Portas e sistema de elevação | POR |
| [`TAMBOR`](forno/TAMBOR) | Tambor, criado na revisão da AE II | TAM |
| [`CARRINHO`](forno/CARRINHO) | Carrinho dos tijolos | CAR |
| [`MOVIMENTAÇÃO DO CARRINHO`](forno/MOVIMENTA%C3%87%C3%83O%20DO%20CARRINHO) | Transmissão que puxa o carrinho | CT, ESP, ENG, ETI e SUP |
| [`TRILHO`](forno/TRILHO) | Trilhos | TRI |
| [`MOTOR`](forno/MOTOR) | Motor de vidro elétrico e suporte | MTR |
| [`PAINEL ELÉTRICO`](forno/PAINEL%20EL%C3%89TRICO) | Caixa do painel | PNL |
| [`IHM`](forno/IHM) | Caixa da interface com o operador | IHM |
| [`MESA DE APOIO PRO FORNO`](forno/MESA%20DE%20APOIO%20PRO%20FORNO) | Mesa | MSA |

A montagem completa é `forno/FORNO/Montagens/FNR-00-04-01.SLDASM`, e a `FNR-00-00-01.SLDASM` é só a carcaça. Mantenha a estrutura das pastas, porque o SolidWorks procura as peças por ela.

Cada peça pode ter até três arquivos com o mesmo código: modelo (`.SLDPRT` ou `.SLDASM`), desenho técnico (`.SLDDRW`) e PDF do desenho.

## Outras pastas

| Pasta | Conteúdo |
|---|---|
| `caixa_eletronica` | Caixa do ESP32, base das pontes H e peças do fim de curso, da AE III, com STL para impressão |
| `apoio_ihm` | Apoio da IHM, com STL |
| `versoes_anteriores` | Modelos preliminares da AE I e o projeto da AE II antes da revisão |
