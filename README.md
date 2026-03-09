# DESFIO QA - BEEDOO 2026

## 📌 Descrição

Este repositório contém os **casos de teste e bug reports** realizados para validar o funcionamento de um sistema de **cadastro e gerenciamento de cursos**.

O objetivo dos testes foi verificar:

- Funcionamento do cadastro de cursos
- Validação de campos obrigatórios
- Validação de regras de negócio
- Exclusão de cursos
- Comportamento da interface
- Responsividade do layout

---

# 🔎 Escopo dos Testes

Foram realizados testes nas seguintes funcionalidades:

- Cadastro de cursos
- Validação de campos obrigatórios
- Validação de datas
- Validação de número de vagas
- Exclusão de cursos cadastrados
- Exibição da listagem de cursos
- Padronização de layout dos cards
- Responsividade da interface

---

# 📄 Documentação de Testes

Os artefatos de teste podem ser acessados nos links abaixo:

- 📋 **Casos de Teste**  
https://docs.google.com/spreadsheets/d/1oHTeQQvlKGf4fUmketFyzkdLkGATZRDj2qEbvtuavOw/edit?gid=0#gid=0
- 🐞 **Bug Reports**  
https://docs.google.com/spreadsheets/d/1oHTeQQvlKGf4fUmketFyzkdLkGATZRDj2qEbvtuavOw/edit?gid=2034009397#gid=2034009397

---

# 🐞 Bugs Encontrados

Durante a execução dos testes foram identificados **6 bugs**.

| ID | Descrição | Tipo | Prioridade |
|----|----------|------|------------|
| BUG 01 | Sistema permite cadastro com campos obrigatórios vazios | Validação | Alta |
| BUG 02 | Sistema permite data de fim anterior à data de início | Validação | Alta |
| BUG 03 | Sistema permite número de vagas negativo | Validação | Alta |
| BUG 04 | Sistema exibe mensagem de exclusão, mas não remove o curso da listagem | Funcional | Alta |
| BUG 05 | Texto longo no nome ou descrição quebra o layout do card | Interface / UI Layout | Alta |
| BUG 06 | Cards não mantêm tamanho padrão em telas menores | Interface / UI Layout / Responsividade | Média |

---

# 📷 Evidências

As evidências dos testes (imagens ou vídeos) estão disponíveis diretamente nos **Bug Reports**.

Cada bug report contém o link da evidência correspondente para demonstrar o comportamento identificado durante os testes.
