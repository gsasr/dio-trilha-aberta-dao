# Governança da Trilha Aberta DAO

[Voltar ao projeto](../README.md)

## Entrada, participação e responsabilidades

1. A pessoa entraria no canal de boas-vindas, leria as regras e faria uma atividade de integração, como revisar um trecho de guia ou participar de um plantão.
2. Duas pessoas da moderação validariam a atividade e checariam duplicidade no cadastro, limitado a uma conta comunitária e uma carteira de votação por pessoa. Recursos seriam analisados por dois outros membros sem conflito de interesse.
3. Membros com uma contribuição registrada nos últimos 90 dias seriam considerados ativos. A lista de elegíveis e as carteiras associadas seriam fixadas no início de cada votação. Trocas de carteira e novas adesões passariam a valer nas votações seguintes.
4. Antes de vincular uma carteira, a pessoa receberia orientação sobre a visibilidade de endereços, assinaturas e votos. A lista pública de elegibilidade poderia usar endereços de votação com consentimento. O cadastro de moderação guardaria apenas os dados mínimos para validar a participação.

| Papel | Responsabilidade |
| --- | --- |
| Membros ativos | Propor, discutir e votar |
| Moderação | Validar adesões, publicar a lista elegível e registrar a decisão |
| Responsável pela proposta | Conduzir a execução, reunir evidências e publicar o resultado |
| Revisores | Conferir as entregas segundo os critérios da proposta |
| Signatários futuros | Conferir orçamento, destinatário e decisão antes de aprovar um pagamento |

Dois moderadores seriam escolhidos para um mandato inicial de 90 dias. Uma votação comunitária escolheria as próximas pessoas. Quem tiver interesse financeiro direto na proposta deve declará-lo e se abster de votar. Sua carteira segue no total de elegíveis para cálculo de quórum. Signatários nessa situação também se abstêm de assinar o pagamento.

## Ciclo de decisão

1. **Proposta.** Um membro ativo abre uma issue com problema, entrega, responsável, prazo, custo, riscos e critérios de aceite.
2. **Discussão.** A comunidade tem sete dias corridos para comentar. A moderação registra a versão final. Uma alteração substancial depois da abertura da votação exige nova discussão e nova votação.
3. **Votação.** A comunidade vota por cinco dias corridos com as opções **Sim**, **Não** e **Abstenção**. Cada membro elegível tem um voto. A moderação publica os horários de abertura e encerramento e a lista congelada de elegíveis.
4. **Apuração.** O mínimo de votos válidos é 40% dos membros elegíveis, arredondado para cima. Abstenções contam para o quórum. Com quórum, a aprovação exige mais votos **Sim** que **Não**. Empate e votação apenas com abstenções rejeitam a proposta. Sem quórum, a proposta pode voltar à discussão e ser submetida a uma nova votação.
5. **Execução e prestação de contas.** A ata registra o identificador, a versão votada, os totais, a decisão, o responsável e o prazo aprovado. O responsável publica a evidência de entrega ou justifica eventual atraso. Revisores registram o aceite e a moderação encerra a proposta.

## Ferramentas e implantação

| Etapa | Configuração planejada | Verificação |
| --- | --- | --- |
| Comunidade | Discord com canais públicos de discussão, regras, moderação e papéis de membro e mentor | Uma pessoa recém-chegada consegue encontrar as regras, o catálogo e a fila de propostas |
| Registro | Issues do GitHub para propostas e diretório público de atas e entregas | Uma ata aponta à versão votada, ao resultado e à evidência correspondente |
| Votação | Testar uma estratégia compatível com lista de carteiras autorizadas e peso unitário no Snapshot | Confirmar que uma carteira autorizada vota, que uma não elegível é bloqueada e que a exportação permite reproduzir a apuração |
| Alternativa de votação | Enquanto a configuração do Snapshot não for validada, coletar votos por conta comunitária verificada em issue pública | Dois moderadores conferem elegibilidade, unicidade e total em um ensaio |
| Tesouraria futura | Configurar Safe com cinco signatários distintos e limiar de três assinaturas | Ensaiar uma transação em rede de teste, documentar troca de signatários e conferir os dados antes de qualquer uso real |

## Orçamento e salvaguardas

O piloto seria planejado com orçamento de **R$ 0**, materiais públicos e trabalho voluntário. Uma fase com recursos dependeria de uma proposta própria para definir origem dos fundos, limites, custódia e política de pagamentos.

Um gasto futuro exigiria proposta aprovada com teto, destinatário, finalidade e critérios de aceite. Cada signatário verificaria a rede, o destinatário e o valor diretamente na interface de assinatura. Alterações de destinatário, escopo ou aumento de teto exigiriam nova votação. Se o mínimo de assinaturas não puder ser alcançado, o pagamento fica suspenso. O registro público vincularia o gasto à ata, ao comprovante e ao hash da transação, quando aplicável.

| Risco | Resposta prevista |
| --- | --- |
| Contas duplicadas | Validação por duas pessoas, uma carteira por membro e canal de recurso |
| Baixa participação | Lembretes durante a votação e reapresentação quando faltar quórum |
| Concentração de decisões | Mandatos, declaração de conflitos, voto de peso unitário e atas abertas |
| Perda de acesso de signatário | Carteiras independentes, ensaio de substituição e suspensão de pagamentos diante de suspeita de comprometimento |
