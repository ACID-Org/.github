# Política de segurança da ACID

Esta política vale para todos os repositórios da ACID que não tenham uma política própria.

## Como reportar uma vulnerabilidade

**Não abra uma issue pública** e não publique detalhes antes de uma correção estar disponível.

Use um destes canais:

1. **Relato privado no GitHub** (preferido): na aba **Security** do repositório afetado, clique em **Report a vulnerability**.
2. **E-mail:** **thpaes.cybersec@gmail.com**.

Inclua:

- o repositório, a versão ou o commit afetados;
- uma descrição do problema e do impacto;
- os passos para reproduzir, se possível;
- se quer ser creditado.

## O que esperar

A ACID é mantida por voluntários, então os prazos abaixo são metas, não garantias:

- confirmação de recebimento em até **7 dias**;
- avaliação inicial em até **14 dias**;
- correção ou plano de correção comunicado conforme a gravidade; divulgação coordenada com você.

## Escopo

Dentro do escopo: código, workflows de CI e documentação dos repositórios da organização ACID (por exemplo, falhas nas ferramentas de `security-tools`, segredos expostos, workflows inseguros).

Fora do escopo: ataques a infraestrutura de terceiros (GitHub, YouTube, LinkedIn), engenharia social contra membros e testes de negação de serviço.

Os laboratórios usados nos estudos (OWASP Juice Shop, Hack The Box) são intencionalmente vulneráveis ou pertencem a terceiros: falhas neles **não** são vulnerabilidades da ACID.

## Pesquisa de boa-fé

Pesquisa feita de boa-fé, dentro deste escopo e sem acessar dados de outras pessoas, não será motivo de ação da ACID contra você.

## Versões suportadas

Apenas a versão mais recente da branch principal recebe correções de segurança.

## Segredos expostos

Se você encontrar uma senha, token ou chave nos nossos repositórios, reporte pelos canais acima. Não use a credencial.
