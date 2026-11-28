# Requirements Document

## Introduction

A seção "Custo Estimado" de `docs/architecture-design.md` cita a AWS Pricing Calculator apenas com o link genérico `https://calculator.aws/`, em duas linhas. A rubrica de avaliação pede o link gerado pela calculadora para a estimativa específica do projeto. Esta feature substitui o link genérico pelo link da estimativa real, sem alterar a tabela de custos nem os valores.

Estimativa real: `https://calculator.aws/#/estimate?id=e80214867de46f9e298c5e06e178b210c21bfbbc`. Total mensal de US$ 28,28 (EC2 t3.micro + EBS gp3 20 GB = 9,19; RDS PostgreSQL db.t3.micro Single-AZ gp2 20 GB = 15,44; 1 IPv4 público = 3,65), igual ao total já presente na tabela.

## Glossary

- **Documento_Arquitetura**: o arquivo `docs/architecture-design.md`.
- **Secao_Custo**: a seção "## Custo Estimado" do Documento_Arquitetura.
- **Link_Estimativa**: a URL `https://calculator.aws/#/estimate?id=e80214867de46f9e298c5e06e178b210c21bfbbc`.
- **Link_Generico**: a URL `https://calculator.aws/`, sem identificador de estimativa.
- **Tabela_Custos**: a tabela Markdown de serviços e custos dentro da Secao_Custo.
- **Teste_Template**: o arquivo `tests/test_architecture_template_sections.py`.

## Requirements

### Requirement 1: Link da estimativa

**User Story:** Como avaliadora, quero abrir o link da estimativa específica na AWS Pricing Calculator, para conferir os valores de custo do projeto.

#### Acceptance Criteria

1. THE Documento_Arquitetura SHALL conter o Link_Estimativa na linha de referência que começa com "> Referência:" da Secao_Custo.
2. THE Documento_Arquitetura SHALL conter o Link_Estimativa na linha "Estimativa gerada na AWS Pricing Calculator" da Secao_Custo.
3. THE Documento_Arquitetura SHALL exibir, na linha "Estimativa gerada", o texto de link "estimativa no AWS Pricing Calculator".
4. WHERE a data da estimativa e a região fazem parte da linha "Estimativa gerada", THE Documento_Arquitetura SHALL indicar a região `us-east-1` nessa linha.
5. THE Documento_Arquitetura SHALL conter zero ocorrências do Link_Generico como destino de link na Secao_Custo.

### Requirement 2: Tabela inalterada

**User Story:** Como aluna, quero manter a tabela de custos inalterada, para que os valores já validados continuem corretos.

#### Acceptance Criteria

1. THE Tabela_Custos SHALL manter o total estimado de 28,28 USD por mês.
2. THE Documento_Arquitetura SHALL manter todas as linhas da Tabela_Custos idênticas ao conteúdo anterior à alteração.

### Requirement 3: Verificação

**User Story:** Como mantenedora, quero confirmar que a alteração não quebra os testes nem deixa pendências, para entregar o documento completo.

#### Acceptance Criteria

1. WHEN o comando `pytest -v` é executado no diretório `tests` com o ambiente virtual `~/.venvs/moodle`, THE Teste_Template SHALL passar sem falhas.
2. THE Documento_Arquitetura SHALL conter zero ocorrências da sequência `<!-- TODO`.
3. THE Teste_Template SHALL continuar verificando somente `docs/architecture-design-template.md`, sem depender do Documento_Arquitetura.
