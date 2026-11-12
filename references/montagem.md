# Fase 1: montagem da campanha de Search

Um formulário por vez. Claude preenche, confere e avisa "pronto, pode salvar"; o dono salva. Os nomes de menu mudam de tempos em tempos: se não achar, ler a tela antes de clicar.

## 1. Objetivo e tipo

- **Nova campanha > Criar uma campanha sem orientação de meta** (ou o objetivo Leads ou Vendas, conferindo que nada extra veio marcado) **> Pesquisa**.
- Meta de conversão da campanha: só a ação primária criada na fase 0.
- Nome legível, com tipo e tema, minúsculo e sem acento (`search-<tema>`). Ele vai pra UTM.

## 2. Lances

- **Maximizar cliques**, com **"Definir um limite máximo de lance de CPC"** marcado e o valor escolhido pelo dono.
- Se a tela abrir focada em Conversões, trocar pra Cliques (às vezes o caminho é "Selecionar uma estratégia de lances diretamente").

## 3. Redes

- **Desmarcar "Parceiros de pesquisa do Google".**
- **Desmarcar "Rede de Display do Google".**
- Fica só a Rede de Pesquisa. Parceiros e Display trazem clique barato de site e app que quase nunca converte e, na largada, misturam o dado.

## 4. Locais

- Cidade, região ou raio onde o cliente de fato está.
- **Opções de local > Incluir: "Presença: pessoas que estão ou costumam estar nos locais segmentados".** O padrão "Presença ou interesse" precisa ser trocado. Às vezes "Opções de local" só abre com clique por coordenada.
- Excluir: deixar em Presença também.

## 5. Idioma e públicos

- Idioma: português (outro só se a LP tiver).
- Públicos: nada restringindo na largada. Se quiser acompanhar algum segmento, adicionar em **Observação**, nunca em Segmentação.

## 6. Recursos automáticos e IA

- Desligar na largada o que reescreve texto ou troca URL sem controle: **expansão de URL final**, **recursos criados automaticamente** e **AI Max** (quando aparecer na campanha de Pesquisa). Dá pra testar depois, com conversão rodando, comparando antes e depois.

## 7. Programação de anúncios

- **Mais configurações > Programação de anúncios.**
- Criar **7 linhas, uma por dia**: segunda, terça, quarta, quinta, sexta, sábado e domingo, cada uma das 00:00 às 24:00 (ou só no horário de atendimento, se o dono quiser limitar).
- Nada de "Todos os dias" ou "Segunda a sexta" numa linha só: o relatório de programação mostra o resultado por linha e o ajuste de lance também é por linha.

## 8. Orçamento

- Verba diária escolhida pelo dono. Avisar: o Google pode gastar até 2 vezes a verba diária num dia e compensa no mês (teto mensal perto de 30,4 × verba diária).

## 9. Grupo de anúncios e palavras

- 1 grupo por intenção (até 3 na largada), com nome legível.
- Palavras da lista "Entra", em **frase** (`"palavra"`) e **exata** (`[palavra]`).
- Se o Google puser ampla por padrão, trocar. Trocar a correspondência de uma palavra que já existe apaga a palavra e cria outra (o histórico some): adicionar a nova e pausar a antiga.

## 10. Anúncios (pelo menos 2 por grupo)

- 2 anúncios responsivos com **ângulos diferentes** (ex.: benefício principal × prova ou oferta).
- Cada um com **15 títulos** de até 30 caracteres e **4 descrições** de até 90, tirados das copies e da LP. Palavra-chave principal em alguns títulos. Cada título faz sentido sozinho (o Google combina em qualquer ordem).
- **Caminho de exibição** preenchido (2 campos de 15).
- Fixar no máximo 1 ou 2 títulos, só o que precisa aparecer sempre.
- Meta: força Boa ou Excelente nos dois.
- URL final: a da LP, **sem** UTM e com o sufixo do anúncio **vazio** (o sufixo vai na campanha).

## 11. UTM e rastreamento

Na campanha: **Configurações > Opções de URL da campanha > Sufixo do URL final**:

```
utm_source=google&utm_medium=cpc&utm_campaign=<nome-da-campanha>&utm_id={campaignid}&utm_content={creative}&utm_term={keyword}
```

- `<nome-da-campanha>` escrito à mão, igual ao nome da campanha (minúsculo, sem acento, com hífen). O id vai no `utm_id` e sobrevive a troca de nome.
- **Modelo de rastreamento vazio** em todos os níveis: `{lpurl}?utm...` no modelo soma por cima do sufixo e duplica a UTM.
- **Sufixo só na campanha.** Sufixo igual no anúncio e na campanha já saiu duplicado no clique real, e o "Testar" não mostrou.
- Conferir com **Testar** e, depois de publicado, abrindo a URL final com o sufixo preenchido à mão e vendo se a LP lê as UTMs.

## 12. Extensões (o máximo possível)

No nível da campanha. Tamanhos em `regras-google.md`.

| Extensão | Quantidade | Observação |
|---|---|---|
| Sitelinks | 6 a 8 | páginas que existem, com as 2 linhas de descrição preenchidas, textos diferentes entre si |
| Frases de destaque | 6 a 10 | curtas e concretas, verificáveis na LP |
| Snippet estruturado | 1 ou 2 cabeçalhos | 4 valores cada, que sejam exemplo do cabeçalho (Serviços, Tipos, Cursos, Marcas) |
| Nome da empresa | 1 | igual ao domínio ou ao anunciante verificado, sem texto promocional |
| Logo | 1 | quadrado 1200 × 1200 |
| Imagem | 2 a 4 | quadrada e horizontal, **sem texto e sem logo por cima** (reprova) |
| Ligação | 1, se houver telefone atendido | com programação no horário de atendimento |
| Local | se houver endereço | vincula o Perfil da Empresa; o dono do perfil aprova o pedido |
| Preço ou promoção | se a LP tiver | só o que está na LP |

## 13. Negativas

- Criar a lista compartilhada com `negativas-iniciais.md` (**Ferramentas > Biblioteca compartilhada > Listas de palavras-chave negativas**) e ligar à campanha.
- Somar as negativas que saíram do Planejador.

## 14. Revisão antes de publicar

Ler cada item na tela, nunca de memória:

- [ ] só Rede de Pesquisa (parceiros e Display desmarcados)
- [ ] Maximizar cliques com limite de CPC
- [ ] local em Presença
- [ ] programação com 7 linhas
- [ ] verba diária certa
- [ ] palavras em frase e exata
- [ ] 2 anúncios por grupo, força Boa ou Excelente
- [ ] sufixo do URL final na campanha, vazio no anúncio, modelo de rastreamento vazio
- [ ] extensões criadas
- [ ] lista de negativas ligada
- [ ] meta de conversão da campanha = ação primária
- [ ] recursos automáticos, expansão de URL e AI Max desligados

Publicar é do dono. Anúncio novo fica "Em análise" por algumas horas.
