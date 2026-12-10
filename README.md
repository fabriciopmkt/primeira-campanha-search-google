# Primeira campanha de Search no Google Ads

Skill do Claude Code pra subir a primeira campanha de Pesquisa no Google Ads pelo Claude in Chrome e cuidar da
manutenção depois. O Claude lê a conta, preenche os formulários e confere; quem salva, publica e paga é você.

Parte do pressuposto de que as copies e a landing page já existem.

## O caminho

1. **Antes:** conta no modo especialista, conversão instalada e testada, Planejador de palavras-chave pra escolher
   palavras e CPC máximo.
2. **Montagem:** só Rede de Pesquisa (sem parceiros e sem Display), Maximizar cliques com CPC máximo, local por
   presença, um dia da semana por linha na programação, pelo menos 2 anúncios por grupo, UTM e o máximo de extensões.
3. **Visitas:** ajustar o CPC até a campanha entrar no leilão e trazer visita todo dia.
4. **Conversões:** negativas, anúncios e LP até a visita virar conversão.
5. **Escada de lances:** Maximizar conversões com 15 ou mais conversões reais em 30 dias (duas leituras seguidas),
   CPA desejado com 30 ou mais e CPA estável depois de 30 dias, e a volta de degrau quando o volume cai.
6. **Manutenção:** anúncios e extensões sem conversão ou com CPA alto, termos de pesquisa, lances por dispositivo,
   local e dia, impressões perdidas por orçamento e por classificação, concorrentes.

## O que vem dentro

- `SKILL.md`: as fases, as regras que não podem faltar na montagem e como o Claude trabalha com o dono da conta.
- `references/antes-de-comecar.md`: LP e copies, conta nova, conversão, Planejador e a conta do CPC e da verba.
- `references/montagem.md`: a campanha item a item, com checklist antes de publicar.
- `references/manutencao.md`: fases de visitas e conversões, a virada de lance e a rotina semanal e mensal.
- `references/escada-de-lances.md`: quando sair de Maximizar cliques, quando definir CPA desejado e quando voltar um degrau.
- `references/negativas-iniciais.md`: lista de largada pra adaptar ao seu negócio.
- `references/regras-google.md`: limites de caracteres, extensões, imagens, política editorial e URL.
- `references/chrome.md`: pegadinhas do Google Ads quando o Claude preenche pelo Chrome.

## O que precisa

- Claude Code (app desktop ou terminal).
- Extensão Claude in Chrome, com o Chrome logado na sua conta do Google Ads.
- Copies e landing page prontas.

## Instalar

Clone direto na pasta de skills do Claude Code:

```bash
git clone https://github.com/fabriciopmkt/primeira-campanha-search-google ~/.claude/skills/primeira-campanha-search-google
```

No Windows a pasta fica em `%USERPROFILE%\.claude\skills\primeira-campanha-search-google` (o comando acima roda no
Git Bash).

Depois é só pedir: "quero subir minha primeira campanha no Google, a LP é <link> e as copies estão em <arquivo>".
A skill entra sozinha.

Pra atualizar:

```bash
git -C ~/.claude/skills/primeira-campanha-search-google pull
```

## Licença

MIT. Feito por Fabricio Pereira.

## In English

A Claude Code skill (written in Portuguese) that walks a first-time advertiser through launching a Google Ads Search
campaign via Claude in Chrome: keyword planning, Search-only network, Maximize Clicks with a max CPC cap, presence-only
location targeting, one ad schedule row per weekday, two responsive ads per ad group, UTM tracking and every asset
type available. It then climbs a bidding ladder (Maximize Conversions at 15+ real conversions in 30 days, Target CPA at
30+ with a stable CPA, and a step back down when volume drops) and covers ongoing maintenance. Claude fills in the forms; the account owner saves, publishes and pays.
Install with the `git clone` above. Claude answers in your language.
