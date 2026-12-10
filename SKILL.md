---
name: primeira-campanha-search-google
description: "Sobe a primeira campanha de Pesquisa (Search) no Google Ads pelo Claude in Chrome, com o dono da conta salvando cada passo, e depois conduz a manutenção. Cobre o antes (copies e landing page prontas, conta no modo especialista, ação de conversão, Planejador de palavras-chave pra escolher palavras e CPC), a montagem (sem parceiros de pesquisa e sem Display, Maximizar cliques com CPC máximo, local por presença, programação com cada dia da semana separado, pelo menos 2 anúncios responsivos, UTM no sufixo da campanha, o máximo de extensões, negativas iniciais), a escada de lances (Maximizar cliques, Maximizar conversões com 15 ou mais conversões reais em 30 dias, CPA desejado com 30 ou mais, e a volta quando o volume cai) e a rotina de manutenção (anúncios e extensões sem conversão ou com CPA alto, termos de pesquisa, lances por dispositivo, local e dia, impressões perdidas por orçamento e por classificação, concorrentes). Use sempre que pedirem pra criar, subir, montar ou começar campanha no Google Ads, anunciar no Google pela primeira vez, usar o Planejador de palavras-chave, configurar campanha de pesquisa, ou revisar e otimizar uma campanha de Search que nasceu por este método, mesmo sem a palavra 'campanha'."
---

# Primeira campanha de Search no Google Ads

Método pra quem nunca anunciou no Google. Ponto de partida: **as copies e a landing page já existem.** A campanha começa comprando visita barata e controlada (Maximizar cliques com teto de CPC), aprende o que converte, e só passa pra Maximizar conversões quando tiver volume de conversão pra isso.

## Como trabalhar com o dono da conta

- **Claude lê e preenche; salvar, publicar, criar, remover e pagar é sempre o dono.** O acesso é pela extensão Claude in Chrome, com a conta já logada no Chrome dele. Antes de usar, ler a skill `chrome-browser` e carregar as ferramentas do Chrome numa chamada só do ToolSearch. Depois de preencher e conferir um formulário inteiro, avisar "pronto, pode salvar". O "pronto" só sai com tudo conferido: tem gente que salva no meio de uma seleção.
- **Faturamento, cartão, senha e criação de conta Google ficam com o dono.** Claude não digita dado de pagamento nem senha.
- **Verba e CPC máximo são decisão do dono.** Claude traz a conta feita (faixa do Planejador, cliques por dia que a verba compra) e recomenda; o dono escolhe o número.
- Recomendação com justificativa e número, em português. Bloco grande: mostrar o plano antes; aprovado, executar em sequência.
- O dono pode editar na mesma aba enquanto Claude preenche. Antes de sobrescrever um campo, ler o valor atual.
- Texto de anúncio e extensão sai **só das copies e da LP** que o dono passou. Nada de promessa, preço ou número que não esteja lá.

## Fases

| Fase | O que acontece | Quando passa pra próxima | Detalhe |
|---|---|---|---|
| 0. Antes | LP e copies conferidas, conta no modo especialista, conversão instalada e testada, Planejador de palavras-chave | conversão de teste registrada e lista de palavras aprovada | `references/antes-de-comecar.md` |
| 1. Montagem | campanha de Search configurada item a item | dono publicou | `references/montagem.md` |
| 2. Visitas | Maximizar cliques com CPC máximo; ajustar CPC até a campanha entrar no leilão e trazer visita | visitas chegando todo dia | `references/manutencao.md` |
| 3. Conversões | negativar lixo, melhorar anúncio e LP até a visita virar conversão | **15 ou mais conversões reais em 30 dias**, em 2 leituras seguidas | `references/escada-de-lances.md` |
| 4. Maximizar conversões | troca de estratégia de lance e **ao menos 30 dias rodando assim** sem mexer na estratégia | 30 ou mais conversões reais em 30 dias e CPA estável: CPA desejado | `references/escada-de-lances.md` |
| Manutenção | rotina semanal e mensal | contínua | `references/manutencao.md` |

## Regras que não podem faltar na montagem

Resumo; o passo a passo com onde clicar está em `references/montagem.md`.

1. **Redes:** desmarcar **Parceiros de pesquisa** e **Rede de Display**. Fica só a Rede de Pesquisa do Google.
2. **Lance:** **Maximizar cliques** com **limite máximo de lance de CPC** definido. O CPC tem que ser alto o bastante pra concorrer no leilão e trazer visita, e baixo o bastante pra verba render cliques (conta em `references/antes-de-comecar.md`).
3. **Local:** opção **Presença** ("pessoas que estão ou costumam estar nos locais segmentados"). O padrão do Google, presença ou interesse, entrega pra quem só pesquisou sobre o lugar.
4. **Programação de anúncios:** **uma linha por dia da semana** (segunda, terça, quarta, quinta, sexta, sábado, domingo). Com "Todos os dias" numa linha só, o relatório não detalha por dia e não dá pra ajustar lance por dia depois.
5. **Anúncios:** **pelo menos 2 anúncios responsivos** por grupo, com ângulos diferentes, 15 títulos e 4 descrições cada.
6. **UTM:** no **sufixo do URL final da campanha**; no anúncio o campo fica vazio. Sem modelo de rastreamento.
7. **Extensões:** **o máximo possível:** sitelinks (6 ou mais), frases de destaque, snippet estruturado, nome da empresa, logo, imagem, ligação e local quando fizer sentido.
8. **Conversão primária** instalada e testada antes de publicar. Sem ela a fase 3 não tem como ser medida.
9. **Negativas iniciais** já na largada (`references/negativas-iniciais.md`).

## Limites e políticas

`references/regras-google.md`: tamanho de título, descrição e extensões, imagem, política editorial e URL.

## Pegadinhas do Chrome

`references/chrome.md`. Ler antes da primeira digitação: texto digitado com o campo sem foco vira atalho de teclado do Google Ads e pode jogar fora uma edição inteira.

## Ao terminar cada sessão

Responder com: o que foi preenchido (tabela), o que o dono salvou, o que foi conferido depois de salvar (Testar na URL, lista de recursos, Histórico de alterações filtrado pelo dia de hoje), o que ficou pendente com ele, e a data da próxima olhada com o que medir nela.
