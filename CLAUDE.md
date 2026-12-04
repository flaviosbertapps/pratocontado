# Prato Contado — contexto e decisões

Este arquivo é o contexto do projeto para cada sessão nova. **Atualize-o a cada alteração**, no mesmo commit, adicionando a decisão ao log no fim.

## Regras de trabalho

- **Toda alteração vai direto para `main` na hora**: commit no branch de trabalho, merge em `main` e push dos dois, sem PR. O usuário autorizou isso em 2026-12-02.
- Toda alteração no `index.html` também é republicada no artifact, na **mesma URL**: https://claude.ai/artifact/B4rNRgNgTksmCCtBmgERHz
  - Em sessão nova, publique passando `url` com esse link e `file_path` apontando para `index.html` deste repo. Leia o artifact antes (`action: "read"`). Sem a `url`, o publish cria outro artifact.
  - Capabilities declaradas: `{"db": {}, "user": {}, "sample": {"images": true}}`. Omita `capabilities` no republish para mantê-las.
- Antes de publicar, rode uma checagem de sintaxe do `<script>` (`node --check`).
- O usuário quer contestação, não concordância: aponte falhas antes de executar.

## O que é

App de rastreamento de calorias publicado como **artifact do claude.ai**, num único arquivo: `index.html`. Ele não roda fora do claude.ai: a análise de foto e texto (`sample`) e o armazenamento (`db`) vêm da plataforma. O arquivo não tem `<!doctype>`/`<html>`/`<head>`/`<body>`, porque o publish adiciona esse esqueleto.

## Decisões de produto

1. **A estimativa da IA é rascunho, nunca o valor final.** A estimativa por foto erra de 20 a 40% (óleo escondido, porção, densidade). Toda análise abre uma tela de revisão onde o usuário corrige as gramas. As calorias e os macros são reescalados na proporção das gramas (exceto em itens manuais).
2. **A meta não usa a "descrição do corpo" no cálculo.** A base é Mifflin-St Jeor. Se houver cintura e pescoço (e quadril, para mulheres), estima o % de gordura pela fórmula da Marinha dos EUA e faz a média com Katch-McArdle. A descrição só gera um aviso quando contradiz as medidas.
3. **Metas**: déficit = ritmo × 7700 / 7 (máximo de 1000 kcal; superávit máximo de 500). Piso de 1500 kcal (homens) e 1200 kcal (mulheres). Proteína: 2,2 g/kg de massa magra se o % de gordura for conhecido; senão 1,8 g/kg (perda) ou 1,6 g/kg. Gordura: 27% das kcal. Carboidrato: o restante.
4. **A meta se ajusta pelo resultado real.** Com 14 dias ou mais de pesagens e refeições registradas em pelo menos 70% dos dias, o gasto real = consumo médio − (Δ média de 7 dias do peso × 7700 / dias). O app oferece aplicar esse valor (salvo como `tdeeObserved`) quando ele difere da estimativa em mais de 100 kcal.
5. **Peso**: o gráfico mostra as pesagens e a média móvel de 7 dias. Salvar o perfil registra o peso do dia.
6. **Entrada de refeição** (pela aba Foto):
   - foto + texto opcional explicando o que a foto não mostra;
   - **só texto** (desde 2026-12-02): "comi um iogurte desnatado e um pão francês com manteiga" é separado em itens, com porções padrão brasileiras quando a quantidade não é dita (confiança "media");
   - manual ("Adicionar sem foto"): uma linha em branco para preencher.
7. **Resumo da refeição** (desde 2026-12-02): tocar numa refeição registrada abre um modal (`<dialog>`) com os nutrientes em destaque (kcal, proteína, carbo, gordura e o % da meta diária de cada), a divisão das calorias entre os macros e, abaixo, a tabela de itens com gramas e macros.
8. **Sugestão para o resto do dia** (desde 2026-12-02): um card em "Hoje" aparece quando há pelo menos 1 refeição registrada e meta definida. As refeições "que faltam" são os tipos (Café da manhã, Almoço, Lanche, Jantar) ainda sem registro hoje, não um número fixo. O card mostra o que falta para as metas. A IA só é chamada no clique (gasta a cota do usuário) e sugere uma opção por refeição, com gramas, perto do restante (±10% kcal), priorizando a proteína e evitando repetir o que já foi comido. "Registrar esta refeição" leva a sugestão para a tela de revisão. A sugestão some quando os registros do dia mudam. Com menos de 150 kcal restantes ou meta estourada, mostra um aviso no lugar do botão. Cada item sugerido vem com **medida caseira** ("3 ovos", "4 colheres de sopa") e o peso em gramas entre parênteses; os nutrientes são calculados a partir da medida arredondada. A medida é salva no item (campo `medida`) e aparece no resumo da refeição; se o usuário mudar as gramas na revisão, a medida é descartada, porque deixaria de corresponder.
9. **Histórico** (desde 2026-12-03): uma aba nova, entre Foto e Peso, com períodos de 7, 14 ou 30 dias. Tem dois gráficos de barras (calorias e proteína por dia), cada um com a meta como linha tracejada. Dias com menos de 2 refeições, e o dia de hoje, são "incompletos": aparecem desbotados e ficam fora das médias, porque um dia registrado pela metade parece um ótimo déficit e distorce a média. Os quadros mostram a média de calorias, a média de proteína, os dias na meta de calorias (perder: até 105% da meta; ganhar: pelo menos 95%; manter: ±10%) e os dias com proteína ≥ 90% da meta. A meta não tem histórico: todos os dias são comparados com a meta atual.
10. **De onde veio cada nutriente** (desde 2026-12-03): em "Hoje", tocar em "Consumido" (calorias) ou em proteína, carboidrato ou gordura abre uma janela com os itens ordenados pela contribuição, cada um com o valor, o % do total e uma barra. **Hoje** mostra cada item com a refeição e a medida (ou as gramas). **7 dias** junta o mesmo alimento pelo nome (ignorando maiúsculas) e mostra quantas vezes e em quantos dias ele apareceu. A comparação da semana é a média por dia registrado contra a meta diária (não o total contra meta × 7, que faria dias sem registro parecerem abaixo da meta). Quando 3 itens somam 50% ou mais (com 4 ou mais itens na lista), aparece um aviso dizendo que é neles que uma troca tem mais efeito. Limitação: a gordura de preparo pode vir somada ao alimento, sem aparecer como item próprio.
11. **Predefinições do usuário** (desde 2026-12-03), num card na aba Perfil, em dois tipos:
   - **Regras** de preparo e compra, em texto livre (até 20, de até 200 caracteres cada), como "grelhados levam azeite em spray" ou "banana é sempre prata". Vão na instrução enviada à IA, que as aplica quando o alimento corresponder e devolve no campo `aplicado` qual regra usou.
   - **Meus alimentos** (até 40), com nome, medida, gramas da porção e kcal/P/C/G do rótulo. A IA só identifica o alimento (campo `cadastrado`) e estima as gramas; **o app substitui os nutrientes pelos do rótulo** (`applyFoods`, proporcional às gramas), porque um valor exato não deve passar pela estimativa da IA.
   - O checkbox **"Comi fora de casa"** desliga as duas e avisa a IA para considerar preparo de restaurante. As regras de casa subestimariam justamente a gordura de restaurante. Ele volta a ficar desmarcado depois de cada registro.
   - Na revisão, um item com rótulo mostra o selo "rótulo", um item com regra mostra o selo destacado (passe o mouse para ver a regra), e a nota lista as predefinições usadas.
   - Ficam no documento `data/users/<uid>/settings` (campo `prefs: {rules, foods}`), separado do perfil, porque o `set` do perfil sobrescreve o documento inteiro. Sem `db`, ficam no `localStorage` (`pc_prefs`).
12. **Dicas** (desde 2026-12-04): card em "Hoje", com as visões **Hoje** e **7 dias**, que gera no máximo 3 dicas. **Os fatos são calculados pelo app** (`tipFacts`: meta, consumido, macros por refeição; na visão de 7 dias, médias por refeição e as 5 maiores fontes de kcal, carbo, gordura e proteína) e a IA só redige. Cada dica tem que citar refeição, alimento e quantidade, e se apoiar num número dos dados, mostrado como "Baseado em: ...". As trocas priorizam os alimentos cadastrados. Se o período estiver na meta, a IA diz isso em vez de inventar problema. Sem suplementos, remédios, jejum ou conselho médico. A visão de 7 dias exige 3 ou mais dias completos (2 ou mais refeições, sem contar hoje). A IA só é chamada no clique; o resultado fica guardado em memória por visão e é descartado quando os registros mudam.
13. **Câmera**: usa `<input type=file capture="environment">`. Não há capability de câmera. A imagem é reduzida para 1280 px (JPEG) antes de ir para a IA, e uma miniatura de 160 px é salva com a refeição.

## Decisões técnicas

- **Armazenamento**: no capability `db`, na área privada do usuário: o documento `data/users/<uid>/profile` (campo `p` = perfil + `calc`), com as subcoleções `meals` (id, day `YYYY-MM-DD`, ts, type, items[], thumb) e `weights` (id = dia, `{day, kg}`). Se o `db` não estiver disponível, usa `localStorage` (prefixo `pc_`) e mostra o aviso "salvo só neste navegador".
- **Permissão de escrita** (desde 2026-12-03): ao conectar, o app consulta `user.can("data.write")`; `false` põe o app em modo só leitura. Como `null` não quer dizer "não pode", toda gravação também passa por `guarded()`: qualquer rejeição que não seja transitória (`unavailable`, `resource_exhausted`, `quota_exceeded`) também ativa o modo só leitura. Nesse modo aparece um aviso pedindo acesso de Editor e os botões de salvar ficam desativados. Sem conta conectada (`db` ou `uid` nulos), um aviso diz que os dados ficam só neste navegador.
- **Compartilhamento**: quem usa precisa de conta no claude.ai e de convite por e-mail como **Editor**; Viewer, Commenter e link público não gravam. Cada pessoa tem dados privados (nem o dono vê os dos outros), e a IA gasta a cota de quem usa. Editor também pode publicar versões da página: se alguém publicar, o próximo publish daqui dá conflito e é preciso juntar as mudanças.
- **Migração futura** (avaliada em 2026-12-03, não iniciada): Vercel (página + função que guarda a chave da API) + Supabase (login por e-mail, Postgres com RLS, storage). Só vale se alguém não tiver conta no Claude, se a cota do plano apertar ou se for abrir para mais gente. Custo estimado (não medido), com 4 fotos + 1 sugestão por dia: ~US$ 0,10/mês por usuário com Haiku 5.5, ~US$ 1,80 com Sonnet 5.5, ~US$ 3,60 com Opus 5.5. Antes de escolher o modelo, testar a precisão com 10 a 20 fotos reais pesadas na balança.
- **Dados de exemplo**: aparecem na primeira visita para mostrar o app, marcados como "Exemplo", nunca são gravados e somem quando chega dado real.
- **IA**: `sample.json(prompt, {images?, modelTier:"default"})`. O formato de resposta é compartilhado (`fmtSpec`): `{"itens":[{nome,gramas,kcal,proteina,carbo,gordura,confianca}],"observacao"}`, com os campos `aplicado` e `cadastrado` nos itens. Os erros por código (`not_granted`, `rate_limited`, `images_unavailable`, `image_rejected`) mostram mensagens próprias.
- **Visual**: fontes Bricolage Grotesque (títulos), Figtree (texto) e JetBrains Mono (números); acento verde; tema claro e escuro por tokens; layout mobile-first com barra de abas embaixo (Hoje, Foto, Histórico, Peso, Perfil). A regra `[hidden]{display:none!important}` está no próprio CSS para o arquivo também funcionar quando aberto direto (é assim que o teste local roda).

## Limitações conhecidas

- Botões que dependem da IA (`sugBtn`, `tipBtn`) são habilitados em `render()`. Como o `sample` chega depois do primeiro render, o carregamento do `sample` chama `render()` de novo (corrigido em 2026-12-04; antes podiam ficar desabilitados).

- Não houve teste com uso real (nenhuma foto analisada, nenhum dado salvo pelo app).
- Os dados de uma sessão sem `db` (só no navegador) não migram para o `db`.
- Sem notificações, sem modo offline e sem app nativo.
- **Câmera no app do Claude (Android)**: o app do Claude ignora o `capture="environment"` e abre só a seleção de fotos existentes (relato do usuário, 2026-12-04). Não dá para abrir a câmera dentro do app, porque o ambiente do artifact bloqueia o acesso direto e não há permissão de câmera para este app. A recomendação é abrir o link no Chrome, logado na mesma conta. Separar os botões em "Tirar foto" e "Galeria" foi descartado: não muda o pedido feito ao sistema.

## Log de alterações

- **2026-12-01**: v1 do app (perfil, metas, foto com revisão, diário, peso, ajuste da meta). Artifact publicado.
- **2026-12-02**: criado este arquivo de decisões; definida a regra de merge imediato em `main`.
- **2026-12-02**: refeição a partir só de descrição em texto, com separação em itens e revisão, sem precisar de foto.
- **2026-12-02**: resumo de nutrientes ao tocar numa refeição; sugestão de refeições para os tipos que faltam no dia.
- **2026-12-02**: sugestões com medida caseira (unidades, colheres, conchas) além das gramas.
- **2026-12-03**: detecção de permissão de escrita; aviso para acesso só leitura e para uso sem conta conectada.
- **2026-12-03**: aba Histórico com gráficos de calorias e proteína por dia, médias só com dias completos.
- **2026-12-03**: calorias e macros do dia clicáveis, mostrando de onde vieram (hoje ou 7 dias).
- **2026-12-03**: predefinições do usuário (regras de preparo em texto + alimentos com valores de rótulo), com a opção "Comi fora de casa".
- **2026-12-04**: dicas (hoje ou 7 dias) com fatos calculados pelo app; correção dos botões da IA que podiam ficar desabilitados.
- **2026-12-04**: registrada a limitação da câmera no app do Claude para Android (abrir pelo Chrome).
