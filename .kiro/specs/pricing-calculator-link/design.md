# Design Document

## Overview

A mudança é uma edição de texto em duas linhas da seção "Custo Estimado" de `docs/architecture-design.md`. Nenhum código, Terraform ou Docker é alterado. A linguagem detectada no workspace é Python (apenas nos testes); não há código novo.

## Architecture

Documento Markdown estático. A Secao_Custo tem este fluxo: texto introdutório, Tabela_Custos, linha de referência, linha de estimativa gerada.

## Components and Interfaces

Linhas a alterar em `docs/architecture-design.md` (por volta das linhas 202 e 204):

Linha de referência, antes:

```markdown
> Referência: [AWS Pricing Calculator](https://calculator.aws/) — use o link para obter valores atualizados e gerar um link compartilhável da sua estimativa.
```

Depois:

```markdown
> Referência: [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=e80214867de46f9e298c5e06e178b210c21bfbbc) — estimativa do projeto, que pode ser aberta para conferir valores atualizados.
```

Linha de estimativa gerada, antes:

```markdown
Estimativa gerada na AWS Pricing Calculator: [link da estimativa](https://calculator.aws/)
```

Depois:

```markdown
Estimativa gerada na AWS Pricing Calculator (região `us-east-1`): [estimativa no AWS Pricing Calculator](https://calculator.aws/#/estimate?id=e80214867de46f9e298c5e06e178b210c21bfbbc)
```

A tabela e os valores não mudam. O total da calculadora (28,28) já coincide com a tabela.

## Data Models

Não se aplica.

## Error Handling

Se o texto das linhas não corresponder ao esperado na hora da edição, reler a seção e localizar as linhas pela URL `https://calculator.aws/` antes de editar. O link da estimativa precisa ser copiado sem quebras de linha.

## Testing Strategy

Esta mudança é só de documentação, então não há propriedades de correção testáveis por geração de entradas. A verificação usa conferências de exemplo:

- `cd tests && pytest -v`, com o ambiente `~/.venvs/moodle`. O Teste_Template lê apenas `docs/architecture-design-template.md`, então a edição não o afeta.
- Busca por `<!-- TODO` em `docs/architecture-design.md`, esperando zero resultados.
- Busca por `calculator.aws/)` na Secao_Custo, esperando zero resultados, e por `estimate?id=e80214867de46f9e298c5e06e178b210c21bfbbc`, esperando duas ocorrências.
