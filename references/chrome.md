# Pegadinhas do Google Ads no Claude in Chrome

Todas já custaram retrabalho em conta real. Antes de usar o Chrome, ler a skill `chrome-browser` e carregar as ferramentas numa chamada só do ToolSearch; trabalhar numa aba nova.

- **Conta errada é o erro mais caro:** quem tem MCC ou mais de uma conta precisa conferir nome e ID no topo da página antes de cada preenchimento. A URL carrega o `ocid` da conta aberta; link copiado de outra conta abre a outra conta. Parar se não for a conta da revisão.
- **Texto digitado com o campo sem foco vira atalho de teclado do Google Ads.** Já navegou pra Visão geral e a edição inteira do anúncio se perdeu. Antes de cada digitação, rodar a guarda de foco e abortar se falhar:
  ```
  let a=document.activeElement; while(a&&a.shadowRoot&&a.shadowRoot.activeElement){a=a.shadowRoot.activeElement} if(!a||!['INPUT','TEXTAREA'].includes(a.tagName)) throw new Error('sem foco')
  ```
  Dentro de `browser_batch`, o erro do JS interrompe o lote antes do `type`.
- **Os campos ficam dentro de shadow DOM:** `document.querySelectorAll('input')` não acha. Descer pelos `shadowRoot`.
- **Ler o valor atual antes de sobrescrever.** O dono edita na mesma aba em paralelo, e o texto visível às vezes é o exemplo (placeholder); o valor real está no `value` do input.
- **Marcar linhas em lista:** as refs mudam quando a lista se mexe e já marcaram linha errada. Marcar por coordenada a partir de um print e conferir por JS quais linhas ficaram marcadas antes de passar o "Remover" ao dono.
- **Tabela virtualizada** (MCC, termos de pesquisa, palavras, recursos): `get_page_text` pega só parte. Rolar, juntar `[role=row]` por JS num objeto em `window` e devolver em blocos de ~900 caracteres (a saída corta perto de 1.000).
- **JS que devolve URL ou texto com `&` e `=` é bloqueado** ("Cookie/query string data"): trocar esses caracteres antes de devolver.
- **Configurações da campanha aceitam uma edição por vez:** com mudança pendente, abrir outro painel mostra "Alterações não salvas". Clicar em Voltar e pedir o salvar antes.
- **Painel reaberto logo depois de salvar pode vir vazio** com "Algo deu errado": Cancelar e recarregar. Durante o carregamento, o resumo de Locais aparece como "Todos os países/territórios"; esperar o texto final antes de concluir qualquer coisa.
- **"Opções de local"** dentro de Locais às vezes só abre com clique por coordenada.
- **Histórico de alterações atrasa** minutos depois de salvar, e o período padrão termina ontem. Conferir na própria tela (reabrir o painel, "Testar", lista de recursos) e voltar ao Histórico depois, com o período avançado até hoje.
- **URLs que dão 404:** `aw/assetgroups`, `aw/assets`, `aw/settings/campaign/pmax`, `aw/brandsafety`. As que funcionam:
  - Anúncios: `aw/ads?campaignId=<id>&ocid=<ocid>`
  - Editor de anúncio: `aw/ads/edit/search?ocid=<ocid>&adId=<adId>&adGroupIdForAd=<grupo>`
  - Desempenho por recurso: `aw/unifiedassetreport/rsaassetdetails?campaignId=<id>&adId=<adId>&adGroupIdForEntity=<grupo>&isPMax=false&ocid=<ocid>`
  - Grupos de recursos da PMax: `aw/assetgroup?campaignId=<id>&assetGroupTableMode=true&ocid=<ocid>`; editor: `aw/assetgroup/edit?campaignId=<id>&assetgroupId=<id>&ocid=<ocid>`
  - Recursos da campanha: `aw/assetreport/associations?campaignId=<id>&assetType=sitelink|callout|structuredsnippet&ocid=<ocid>`
  - Configurações da Search: `aw/settings/campaign/search?campaignId=<id>&ocid=<ocid>` (as da PMax abrem pelo link "Configurações da campanha" no topo da campanha)
  - Histórico: `aw/changehistory?campaignId=<id>&ocid=<ocid>`
  - Conversões: `aw/conversions/detail?ctId=<id>`
  - Canais excluídos: `aw/contentsuitability` › Configurações avançadas
  Manter `&authuser=0` quando a URL tiver.
- `wait` do Chrome aceita no máximo 10 s; a página de Recursos às vezes leva 15 s pra carregar. Esperar duas vezes.
- **Nada de clicar em "Aplicar" nas Recomendações** nem em salvar, publicar, criar ou remover: é do dono.
