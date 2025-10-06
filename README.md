# Controle de Estoque

Este projeto é um sistema simples de controle de estoque, desenvolvido como exercício de estudos e prática da linguagem Python. O objetivo principal é aplicar conceitos de programação, integração com banco de dados e interface gráfica.

## Funcionalidades

O sistema permite:

- **Adicionar Insumo:** Cadastra novos produtos no estoque, informando nome, quantidade, data de validade e lote.
- **Deletar Insumo:** Remove produtos do estoque pelo nome e lote, facilitando a gestão de itens descontinuados ou vencidos.
- **Consumir Insumo:** Atualiza a quantidade de um produto, registrando o consumo de unidades e mantendo o controle do saldo.
- **Visualizar Insumo:** Exibe informações detalhadas de um produto, como ID, nome, quantidade, validade e lote, auxiliando na consulta rápida dos itens armazenados.

## Utilidade

Este sistema é útil para pequenos negócios, laboratórios, ou qualquer ambiente que necessite controlar o estoque de insumos de forma simples e eficiente. A interface gráfica torna o uso intuitivo, permitindo que usuários sem conhecimento técnico possam operar o sistema.

## Tecnologias Utilizadas

- **Python:** Linguagem principal do projeto.
- **Tkinter:** Biblioteca para criação da interface gráfica.
- **SQLite (via ODBC):** Banco de dados local para armazenamento dos dados do estoque.
- **pyodbc:** Biblioteca para conexão com o banco de dados.

## Estrutura do Projeto

```
BD/
  Estoque.db
interface/
  janela/
    Projeto.py
    background.png
    img_textBox0.png
    img_textBox1.png
    img_textBox2.png
    img_textBox3.png
    img_textBox4.png
    img0.png
    img1.png
    img2.png
    img3.png
```

## Observações

- Este projeto foi desenvolvido para fins de aprendizado e prática de programação.
- As imagens da interface devem estar presentes na pasta indicada.
- O sistema utiliza SQLite via ODBC; certifique-se de que o driver está instalado.

---

Projeto de estudos e práticas da linguagem Python.
