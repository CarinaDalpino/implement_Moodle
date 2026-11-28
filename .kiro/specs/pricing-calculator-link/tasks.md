# Implementation Plan: pricing-calculator-link

## Overview

Substituir o link genérico da AWS Pricing Calculator pelo link da estimativa real em `docs/architecture-design.md` e conferir que os testes e o documento continuam corretos. Não rodar docker nem terraform.

## Tasks

- [x] 1. Atualizar o link da estimativa em docs/architecture-design.md
  - Na seção "Custo Estimado", trocar `https://calculator.aws/` por `https://calculator.aws/#/estimate?id=e80214867de46f9e298c5e06e178b210c21bfbbc` na linha "> Referência: ..."
  - Na linha "Estimativa gerada na AWS Pricing Calculator", usar o texto de link "estimativa no AWS Pricing Calculator", indicar a região `us-east-1` e usar o mesmo link da estimativa
  - Não alterar a tabela nem os valores (total 28,28)
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 2.1, 2.2_

- [x] 2. Conferir testes e ausência de pendências
  - Executar `cd tests && pytest -v` com o ambiente `~/.venvs/moodle` e confirmar que `test_architecture_template_sections.py` passa
  - Buscar `<!-- TODO` em `docs/architecture-design.md` e confirmar zero resultados
  - Buscar `https://calculator.aws/)` em `docs/architecture-design.md` e confirmar zero resultados
  - Commit sugerido: `docs(arquitetura): link da estimativa na AWS Pricing Calculator`
  - _Requirements: 3.1, 3.2, 3.3_

## Notes

- Nenhuma tarefa está marcada como concluída.
- Não rodar docker nem terraform.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1"] },
    { "id": 1, "tasks": ["2"] }
  ]
}
```
