# Projeto C114 - Atividade 2

Este repositório contém a **Atividade 2** da disciplina **C114**.  
O objetivo do projeto é praticar o uso de **Python**, gerenciamento de dependências utilizando **Poetry** e versionamento com **Git/GitHub**.

## ✨ Sobre o Projeto

Este projeto é uma ferramenta de linha de comando (CLI) feita em Python, utilizando as bibliotecas [Typer](https://typer.tiangolo.com/) e [Rich](https://rich.readthedocs.io/).  
Ela permite exibir saudações estilizadas e calcular estatísticas simples de uma lista de números.

## 🚀 Começando

Siga os passos abaixo para rodar o projeto localmente.

### Pré-requisitos

- Python 3.10+
- Poetry
- Git

### Instalação

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/nome-do-repositorio.git
   cd nome-do-repositorio
   ```

2. Instale as dependências:
   ```bash
   poetry install
   ```

### Uso

Execute o CLI com Poetry:
```bash
poetry run python src/meu_projeto/cli.py hello --name "Seu Nome"
```

Para calcular estatísticas:
```bash
poetry run python src/meu_projeto/cli.py stats-cmd --numeros 1 2 3 4 5
```

### Exemplos

- Saudação:
  ```
  poetry run python src/meu_projeto/cli.py hello --name "Maria"
  ```

- Estatísticas:
  ```
  poetry run python src/meu_projeto/cli.py stats-cmd --numeros 10 20 30
  ```

## 🛠️ Tecnologias

- Python
- Typer
- Rich
- Poetry

## 📄 Licença

Este projeto está sob a licença MIT.

## 🙋‍♂️ Créditos

Projeto desenvolvido para fins educacionais na disciplina C114.

roger-inatel
