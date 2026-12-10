# Escada de lances

Régua de estratégia de lance da campanha: quando sair de Maximizar cliques, quando definir CPA desejado e quando voltar um degrau.

Régua em vigor desde 10/12/2026.

## Os três degraus

| Degrau | Estratégia de lance | Quando sobe pro próximo |
|---|---|---|
| 1 | **Maximizar cliques** com limite máximo de CPC | **15 ou mais conversões reais em 30 dias**, em 2 leituras seguidas (uma por semana) |
| 2 | **Maximizar conversões**, sem CPA desejado | **30 ou mais conversões reais em 30 dias**, **ao menos 30 dias** no degrau sem mexer na estratégia, e CPA semanal estável (as 4 últimas semanas dentro de 30% da média) |
| 3 | **Maximizar conversões com CPA desejado** | topo; daí em diante só se ajusta o alvo |

**Conversão real** é só a ação primária que passou na auditoria de conversões: formulário enviado, ligação de anúncio com duração mínima, lead qualificado importado do CRM. Clique em botão do WhatsApp, página vista e engajamento não contam pra régua, mesmo que estejam como primária. Se a única primária da campanha é clique no WhatsApp, a campanha não tem como subir de degrau: o problema é de medição, e a saída é criar a conversão certa primeiro.

**Performance Max** não tem Maximizar cliques: ela já nasce no degrau 2 ou 3. Na revisão, a pergunta da PMax é só "tem volume pra estar com CPA desejado?" e "a primária é real?".

## Antes de qualquer troca de degrau

1. Conferir a meta de conversão da campanha: só a ação real como primária (padrão da conta ou meta específica da campanha). A estratégia aprende com o que estiver como primária.
2. Contar as conversões reais dos últimos 30 dias pela coluna de conversões da ação primária, não pelo total de "Todas as conv.".
3. Ver o Histórico de alterações: mudança de primária, de verba acima de 20% ou de estratégia nos últimos 14 dias zera a comparação. Esperar.
4. Levar ao dono a tabela "saiu / entrou" com o número. Troca de estratégia é sempre aprovada e salva por ele.

## Como subir

- **1 → 2:** Configurações > Lances > Maximizar conversões, sem marcar CPA desejado. Avisar: a campanha entra em aprendizado por 7 a 14 dias e o CPA da primeira semana oscila. Nada de mexer em estratégia nesse período; verba só em degraus de até 20%.
- **2 → 3:** marcar "Definir um CPA desejado" com o **CPA real dos últimos 30 dias, ou até 10% acima dele**. Alvo abaixo do real logo de cara estrangula a entrega. Depois, baixar o alvo em passos de até 10%, um a cada 2 semanas, enquanto o gasto se mantiver perto da verba.

## Como descer (a escada tem volta)

| Sinal, em 2 leituras seguidas | O que propor |
|---|---|
| Degrau 3 gastando menos de 50% da verba por 7 dias | subir o CPA desejado 10% a 20%; se não destravar em 2 semanas, tirar o CPA desejado (volta pro 2) |
| Degrau 3 com conversões reais abaixo de 30 em 30 dias | tirar o CPA desejado (volta pro 2) |
| Degrau 2 com conversões reais abaixo de 15 em 30 dias | voltar pra Maximizar cliques com teto de CPC perto do CPC médio dos últimos 30 dias (volta pro 1) |
| Primária trocada ou quebrada | primeiro consertar a medição; a régua só vale com 14 dias de dado limpo |

Descer também reinicia o aprendizado: anotar a data no cartão ou na memória da conta.

## O que muda na manutenção por degrau

- **Degrau 1:** ajuste de lance em % por dispositivo, local e dia da semana funciona. CPC máximo é a alavanca principal.
- **Degraus 2 e 3:** ajuste de lance por dia, local e dispositivo é ignorado (só o -100% em dispositivo vale). Dia e local ruins viram decisão de programação ou exclusão.
- Em todos: negativas, anúncios e extensões seguem a rotina normal.

## Na revisão

Toda revisão registra, por campanha: degrau atual, conversões reais em 30 dias, CPA em 30 dias, desde quando está no degrau e o veredito: **fica**, **sobe** ou **desce**. "Sobe" e "desce" entram na tabela "saiu / entrou" como proposta, nunca como clique.
