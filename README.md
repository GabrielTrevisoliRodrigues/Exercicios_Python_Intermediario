# 🐍 Bloco 2 — Python Intermediário

Segundo bloco do meu plano de estudos de Data Science, focado em escrever código organizado, reutilizável e menos suscetível a erros.

---

## 📚 Conteúdo estudado

| Tópico | Descrição |
|---|---|
| Funções complexas | `*args`, `**kwargs`, funções como objetos, `callable()` |
| Tratamento de erros | `try/except/else`, `ValueError`, `TypeError`, `ZeroDivisionError`, exceções customizadas |
| Leitura de arquivos | `open()`, context managers, `.txt`, `.csv`, `csv.DictReader` |
| Módulos e imports | `import`, `from ... import`, aliases, biblioteca padrão |
| Boas práticas | PEP 8, `snake_case`, docstrings, constantes, `if __name__ == '__main__'` |

---

## 📁 Estrutura do repositório

```
bloco-2-python-intermediario/
│
├── Funções_complexas.ipynb       # *args, **kwargs, funções como parâmetro
├── Exercícios_TryExcept.ipynb    # Tratamento de erros com try/except
├── Exercicios_Import.ipynb       # Uso de módulos da biblioteca padrão
├── Arquivos_txt_csv.ipynb        # Leitura e escrita de arquivos .txt e .csv
├── Boas_Práticas.ipynb           # Refatoração aplicando boas práticas
└── README.md
```

---

## 🔍 Destaques por notebook

### `Funções_complexas.ipynb`
- Função `ler_valores()` com `*args`, separador configurável, tipo de conversão e controle de erros
- Função `agregar_valores()` com operações flexíveis (`soma`, `media`, `max`, `min`) via dicionário de funções
- Função `criar_perfil()` com `**kwargs`, validação de tipos e validação de email
- Uso de `callable()` para verificar se um argumento é uma função antes de executá-lo

### `Exercícios_TryExcept.ipynb`
- Conversão segura de listas com dados mistos (`str`, `None`, valores inválidos)
- Loop interativo com tratamento de `ValueError` e `ZeroDivisionError`
- Criação de exceção customizada (`FormatacaoError`) para validar formato de entrada

### `Exercicios_Import.ipynb`
- Uso do módulo `random` para geração de listas e cálculo de estatísticas

### `Arquivos_txt_csv.ipynb`
- Leitura de CSV com `csv.DictReader` e cálculo de estatísticas (média, maior, menor)
- Leitura de `.txt` linha por linha com numeração
- Cálculo de total por produto e total geral a partir de CSV, com escrita em `.txt`

### `Boas_Práticas.ipynb`
- Refatoração do exercício de notas: organização em funções, docstrings, constantes e `if __name__ == '__main__'`

---

## 🛠️ Tecnologias

- Python 3.9
- Jupyter Notebook
- Biblioteca padrão: `csv`, `random`, `math`

---

## 📌 Observações

> Este repositório faz parte de um plano de estudos estruturado com foco em construir um portfólio para estágio em Data Science. O Bloco 2 representa a transição de scripts simples para código organizado e reutilizável.

**Próximo bloco:** Python para Data Science — `pandas`, `numpy` e `matplotlib`.
