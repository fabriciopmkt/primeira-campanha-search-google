# Fase 0: antes de montar a campanha

Tudo aqui acontece antes de abrir o formulário de campanha nova. Pular esta fase é o jeito mais comum de queimar a primeira verba.

## 1. Conferir LP e copies

- **LP:** abre no celular, carrega rápido, tem um único objetivo (formulário, WhatsApp, compra) e o botão aparece sem rolar muito. Anotar a URL final exata.
- **Copies:** separar o que vai virar título (até 30 caracteres), descrição (até 90), sitelink, frase de destaque e snippet. Tudo tirado da LP: benefício, oferta, prova, diferencial. Se a LP não fala, o anúncio não fala.
- **Páginas pros sitelinks:** listar de 6 a 8 páginas que existem (ou âncoras da LP com conteúdo diferente). Sitelink pra página que não existe reprova.

## 2. Conta no modo especialista

- Conta nova abre um assistente de "campanha inteligente" (Smart). **Não seguir o assistente.** Procurar "Mudar para o modo especialista" (ou "Criar conta sem campanha", conforme a tela). Campanha inteligente não deixa escolher palavra, rede nem lance.
- Fuso horário e moeda são definidos na criação da conta e **não mudam depois**. Conferir com o dono antes de ele confirmar.
- Faturamento: o dono cadastra. Claude não digita cartão.
- Em **Recomendações > Aplicar automaticamente**, deixar tudo desligado. Recomendação aplicada sozinha muda lance, palavra e anúncio sem ninguém ver.

## 3. Ação de conversão (antes de publicar)

- Definir com o dono **o que é a conversão**: envio do formulário com sucesso, compra, ligação. Clique em botão de WhatsApp mede intenção (a conversa pode nunca começar): serve como secundária, ou como primária só se não houver nada melhor, combinado com o dono.
- Criar em **Metas > Conversões > Nova ação de conversão > Site**. Contagem **"Uma"** pra lead (a mesma pessoa mandando duas vezes conta uma); "Todas" pra compra. Janela e atribuição no padrão.
- Instalar a tag por um caminho só (direto na LP, pelo Google Tag Manager ou importando do GA4), pra não contar em dobro. Disparar **depois do envio com sucesso**, nunca no carregamento de uma página de obrigado que qualquer um abre.
- **Testar:** fazer uma conversão de teste e ver o status da ação sair de "Não verificada". Pode levar algumas horas.
- Ativar a **codificação automática** (Configurações da conta): o `gclid` liga a conversão ao clique.

## 4. Planejador de palavras-chave

Caminho: **Ferramentas > Planejamento > Planejador de palavras-chave > Descobrir novas palavras-chave**.

- Entrar com 3 a 10 termos do jeito que o cliente pesquisa (o produto, o problema, o serviço + cidade) e também com a URL da LP.
- Ajustar **local e idioma iguais aos da campanha** antes de ler os números. Planejador no Brasil inteiro com campanha numa cidade só engana o volume.
- Pra cada palavra, ler: **média de pesquisas mensais**, **concorrência** e **lance da parte superior da página (faixa baixa e faixa alta)**.
- Montar a lista em 3 baldes:
  - **Entra:** intenção de compra ou contratação, ligada ao que a LP oferece.
  - **Talvez:** intenção boa mas genérica. Fica de fora na largada; entra quando a verba subir.
  - **Negativa:** pesquisa de quem nunca compra (emprego, curso sobre o assunto, grátis, definição). Vai pra `negativas-iniciais.md`.
- **Começar enxuto:** 10 a 20 palavras num grupo (ou 2 a 3 grupos se houver intenções bem diferentes). Muita palavra com pouca verba espalha o clique e nenhuma aprende.
- **Correspondência:** na largada, **frase** e **exata**. Ampla só depois, com conversão rodando e verba sobrando; ampla com Maximizar cliques compra muita pesquisa solta.

## 5. Conta do CPC máximo e da verba

Ponto de partida; o número final é do dono.

1. Pegar as 5 a 10 palavras principais da lista "Entra" e anotar a faixa baixa e a alta do lance da parte superior da página.
2. **CPC máximo inicial:** entre a faixa baixa e a alta dessas palavras. Abaixo da faixa baixa o anúncio quase não entra no leilão; perto da alta, a verba compra poucos cliques.
3. **Verba diária:** pelo menos **10 cliques por dia** no CPC máximo (verba ≥ 10 × CPC). Com menos, a campanha leva semanas pra mostrar qualquer padrão.
4. **Conta da fase 3:** com a taxa de conversão esperada da LP (sem histórico, usar 2% a 5% como hipótese), quantos cliques por semana a verba compra e quantas conversões isso dá. Mostrar ao dono quanto falta pra chegar a 15 conversões reais em 30 dias (régua em `references/escada-de-lances.md`); com verba pequena isso pode levar meses, e a campanha segue em Maximizar cliques enquanto isso.
5. Levar ao dono uma tabela: CPC máximo, verba diária, cliques por dia estimados, conversões por semana estimadas.

## Checklist pra sair da fase 0

- [ ] URL final e copies separadas por tipo de recurso
- [ ] 6 a 8 páginas pros sitelinks
- [ ] conta no modo especialista, aplicar automaticamente desligado
- [ ] faturamento feito pelo dono
- [ ] ação de conversão criada, tag instalada, teste registrado
- [ ] codificação automática ligada
- [ ] lista de palavras (Entra, Talvez, Negativa) aprovada
- [ ] CPC máximo e verba diária escolhidos pelo dono
