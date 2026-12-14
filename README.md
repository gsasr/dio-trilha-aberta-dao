# Trilha Aberta DAO

**Uma comunidade que decide coletivamente quais materiais gratuitos de Web3 produzir em português.**

> Projeto conceitual para o desafio de DAO da DIO. O desenho de governança, a votação e o orçamento descritos aqui são simulações.

## Missão

Reduzir a barreira de entrada para estudantes brasileiros que encontram materiais de Web3 dispersos, desatualizados ou disponíveis apenas em inglês. A comunidade reúne estudantes e mentores para priorizar dúvidas recorrentes, produzir atividades práticas e publicar seus resultados de forma aberta.

## Entregas de valor

| Para quem | Entrega | Critério para considerar a entrega concluída |
| --- | --- | --- |
| Iniciantes | Guia prático de carteiras e redes de teste | Guia revisado por duas pessoas, com exemplos reproduzíveis e instruções de segurança |
| Estudantes com dúvidas | Plantão mensal com mentores voluntários | Pauta, encontro aberto e resumo público com as dúvidas anonimizadas |
| Colaboradores e comunidade | Catálogo de trilhas e registro das decisões | Materiais versionados, propostas, resultados de votação e evidências de entrega vinculados entre si |

## Como a DAO funcionaria

```mermaid
flowchart TD
  A["Propor e discutir · 7 dias"] --> B["Votar · 5 dias"]
  B --> C{"Quórum de 40% e maioria favorável?"}
  C -->|Aprovada| D["Executar e prestar contas"]
  C -->|Rejeitada ou sem quórum| E["Registrar o resultado"]
```

- **Discord** seria o ponto de entrada. Os canais `#boas-vindas`, `#duvidas`, `#propostas`, `#oficinas` e `#prestacao-de-contas` teriam finalidades claras.
- **GitHub** receberia o catálogo, os materiais, as propostas e as atas públicas. Cada proposta teria um identificador ligado ao resultado e à entrega.
- **Snapshot** seria avaliado para votação off-chain, usando a lista de carteiras elegíveis do ciclo e peso igual por membro. A implantação dependeria de validar essa configuração em um ensaio.
- **Safe** seria avaliado para uma fase futura com tesouraria. Uma votação aprovada autorizaria a ação, e três dos cinco signatários teriam de conferir e assinar a transação.
- **Participação** daria direito a um voto por membro ativo. O piloto prevê adesão gratuita e validação comunitária. Uma credencial intransferível poderia ser estudada para uma fase futura, sem venda nem peso adicional de voto.

O [regulamento conceitual](docs/governanca.md) detalha entrada, quórum, papéis e transparência. A [proposta TA-001](docs/proposta-ta-001.md) mostra uma aprovação simulada, com cálculo de quórum e vínculo entre a votação e a execução.

## Roteiro proposto

| Período | Etapa | Evidência esperada |
| --- | --- | --- |
| Dias 1–30 | Organizar a comunidade, recrutar mentores e ensaiar a votação | Guia de entrada, lista de papéis e uma ata de simulação |
| Dias 31–60 | Priorizar e produzir o primeiro guia | Proposta votada, duas revisões e guia publicado |
| Dias 61–90 | Realizar um plantão e avaliar o piloto | Resumo do plantão, relatório de métricas e retrospectiva |

Metas do piloto de 90 dias: 20 membros ativos no fechamento, um guia revisado, um plantão realizado e atas públicas de 100% das votações encerradas. O relatório usaria o cadastro do ciclo, o histórico do GitHub e a ata do plantão.

## Referências

- [DAOs no ethereum.org](https://ethereum.org/en/dao/)
- [Documentação do Snapshot](https://docs.snapshot.box/)
- [Conceitos de contas Safe](https://docs.safe.global/advanced/smart-account-concepts)
- [Módulo 3 do desafio da DIO](https://academiapme-my.sharepoint.com/:f:/g/personal/kawan_dio_me/EsuVAg7PH8VPrNl5_P2pEiMBsZ-REWBjfH63DYOkuhPL8w?e=CLoMAP)
