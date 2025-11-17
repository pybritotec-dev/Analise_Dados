# 📊 Análise de Cruzamento de Dados - CBOs e CNAEs Restritos

Projeto de análise de dados para identificar e filtrar registros com base em listas de CBOs e CNAEs restritos.

## 📝 Descrição

Este projeto realiza o cruzamento de dados entre uma base principal (Matriz) e listas de restrições de:
- **CBOs** (Classificação Brasileira de Ocupações)
- **CNAEs** (Classificação Nacional de Atividades Econômicas)

O objetivo é filtrar e remover da base principal todos os registros que contenham códigos presentes nas listas de restrição.

## 🎯 Funcionalidades

- ✅ Carregamento de múltiplos arquivos Excel
- ✅ Análise exploratória dos dados
- ✅ Filtragem por CBOs restritos
- ✅ Filtragem por CNAEs restritos (classe e subclasse)
- ✅ Visualização estatística dos resultados
- ✅ Exportação dos dados filtrados

## 📦 Requisitos

```bash
pandas
numpy
openpyxl
matplotlib
```

## 🚀 Como Usar

1. Instale as dependências:
```bash
pip install pandas numpy openpyxl matplotlib
```

2. Prepare seus arquivos:
   - `Dados_Matriz.xlsx` - Base de dados principal
   - `cbo.xlsx` - Lista de CBOs restritos
   - `CNAE.xlsx` - Lista de CNAEs restritos

3. Execute o notebook `tratamento_excel.ipynb`

## 📊 Estrutura do Projeto

```
Cruzamento de Dados/
│
├── tratamento_excel.ipynb    # Notebook principal com toda a análise
├── .gitignore                 # Arquivos ignorados (dados sensíveis)
└── README.md                  # Este arquivo
```

## ⚠️ Importante

Os arquivos de dados (`.xlsx`, `.csv`) não estão incluídos neste repositório por conterem informações sensíveis.

## 📈 Resultados

O notebook gera:
- Estatísticas detalhadas de filtragem
- Gráficos comparativos
- Arquivo Excel com dados filtrados
- Relatórios de registros removidos

## 👨‍💻 Autor

**Tech Brito**

## 📅 Data

Novembro de 2025
