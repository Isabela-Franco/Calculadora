# Calculadora em Python + HTML

Calculadora web simples feita com Python (Flask) no back-end e HTML no front-end, desenvolvida como prática de desenvolvimento web.

## Funcionalidades

- Inserir dois números
- Escolher a operação: soma, subtração, multiplicação ou divisão
- Exibir o resultado do cálculo na página
- Mensagem de erro para divisão por zero e para entrada inválida

## Tecnologias

- Python 3
- Flask
- HTML

## Estrutura

```text
app.py            # Servidor Flask e lógica do cálculo (ponto de entrada)
templates/        # Página HTML da calculadora
```

## Como rodar

Instale o Flask:

```bash
pip install flask
```

Na pasta do projeto:

```bash
python app.py
```

Depois, abra no navegador:

```text
http://127.0.0.1:5000
```

## Exemplo de uso

Informe `10` e `4`, escolha a operação de divisão e envie o formulário: o resultado exibido é `2.5`.
