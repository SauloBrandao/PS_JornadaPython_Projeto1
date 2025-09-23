# Automação - Jornada Python
Essa Automação foi desenvolvido por mim durante a Jornada Python conduzida pela Hashtag Treinamentos. Durante os primeiros 2 dias, refiz o código da aula e fiz alterações para melhor entendimento, além de estudar as tecnologias utilizadas na sua produção.

## Tecnologias Utilizadas

### Linguagem Usada
- Python
### Automação 
- Pyautogui (Biblioteca)
### Pausa entre os passos da automação
- Time (Modulo Python)
### Leitura e Organização de Arquivos
- Pandas (Biblioteca Python)

## Comando para Instalação de Tecnologias 
- (Opcional) caso queira criar uma venv: python -m venv venv
- pip install pyautogui, pandas

## Funcionalidades

- Automação de processo de cadastro de estoque
- Leitura de arquivos CSV

## Rodando a Aplicação

### Pré-Requisitos
- Todas as tecnologias anteriores instaladas
- Uma base CSV para leitura de contéudo

### Passo 1: Clonar o repositório

### Passo 2: Ajustar posição do Mouse e Navegador
Essa automação utiliza um código auxiliar chamado cursor.py. Ele serve para capturar a posição do mouse na tela. Para isso, basta rodar o código e deixar o mouse sobre o componente que você deseja capturar (exemplo: caixa de texto). Em seguida, no console aparecerá uma posição em X e Y. Copie essa posição e cole dentro das variáveis .click no main.py. (Alterar o navegador para o que você usa no primeiro .write)

### Passo 3: Rodando o código
Basta apenas executar o main.py, caso queira usar outro CSV basta refazer o Loop de leitura do Pandas.

---
Feito por: Saulo Pinto
