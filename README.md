# Learning_Python

Este repositório contém materiais e notebooks para aprender Python, cobrindo desde conceitos básicos (variáveis, condicionais, operadores relacionais) até manipulação de listas e matrizes.

## Estrutura

- `aulas/` : Notebooks didáticos por tema (variáveis, listas, matrizes, OO, etc.)
- `data/` : Conjuntos de dados usados nos exemplos
- `projects/` : Pequenos projetos e exercícios práticos
- `requirements.txt` : Dependências úteis (se houver)

> Nota: os notebooks principais podem estar dentro de `Learning_Python/aulas/`.

## Conteúdo principal

- Conceitos básicos: variáveis, tipos, operadores
- Condicionais: `if`, `elif`, `else`, `match` (Python 3.10+)
- Operadores relacionais e lógicos
- Listas e operações (append, extend, slicing, comprehensions)
- Matrizes (listas de listas), operações e iteração
- Exemplos práticos e exercícios com soluções
- Testes simples com `pytest` (quando aplicável)

## Requisitos

- Python 3.8+ (recomendado 3.10+)
- Recomenda-se criar um ambiente virtual:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Instale o `pytest` para rodar os testes (se houver):

```bash
pip install pytest
```

## Como abrir e executar os notebooks

- No VS Code: abra a pasta `Learning_Python` e abra o arquivo `.ipynb`. Use o botão "Run All" ou execute células individuais.
- No Jupyter Lab: execute:

```bash
jupyter lab
```

## Rodando testes (exemplo)

Se houver testes incluídos em notebooks ou arquivos `.py`, execute:

```bash
pytest -v
```

Para testar notebooks (opcional), instale `pytest` e `nbval` e rode:

```bash
pip install nbval
pytest --nbval nome_do_notebook.ipynb
```

## Contribuições

Contribuições são bem-vindas. Para propor correções ou novas aulas:

1. Faça um fork
2. Crie uma branch com sua mudança
3. Abra um pull request descrevendo as alterações

## Contato

Se tiver dúvidas, abra uma issue ou entre em contato via e-mail.

---

README gerado automaticamente — revise e ajuste conforme seu gosto.
