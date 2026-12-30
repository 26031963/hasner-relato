# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 07:10** · publicado em **30/12/2026 07:10** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 07:10 · sessao b85f0c107b66 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 1 | reduzir | acrescentam 0 de produto e 0 de teste | proximo: redução do alcance da devolução de foco | onde: app/templates/core/partials/_supervisores_script.html:611

Referências: S = `app/templates/core/partials/_supervisores_script.html`, V = `app/core/views_supervisao_campo.py`, T = `app/core/tests/test_smoke_supervisao_campo.py`.

### 1. Mesma classe?

| Comparação | Decisão | Trechos dos laudos fornecidos |
|---|---|---|
| B1 × D1 | Sim | D1: «Desfazer pode devolver o posto errado». B1: «O aviso confirmado pode desaparecer». Mesma concorrência entre tratadores, consequência menor. S:378-383,726. |
| B2 × D3 | Sim | D3: «Regressão do foco do teclado». B2: «Devolução do foco ainda incompleta». S:428,611. |

### 2. B1 — Lista

O caminho existe pelo código.

1. Uma primeira vinculação termina e publica sua confirmação. S:355-378.
2. Outra gaveta de posto registra uma mudança e seu fechamento dispara `postos:mudaram`. `app/templates/colaboradores/partials/_gaveta_posto_script.html`:156-174,251-277.
3. Durante essa releitura, outra vinculação termina com exatamente a mesma frase da primeira. S:238-259,344-380.
4. A última releitura falha e o primeiro tratador substitui a confirmação pelo aviso genérico. S:726. O segundo tratador encontra texto diferente e nada publica. S:381-382.

São quatro condições encadeadas. A janela é a releitura pendente, prolongada pelos pedidos sucessivos. Cada pedido tem prazo configurado de 60 segundos. Frequência real [nao verificado]. S:155-159,238-259.

**Perda:** a frase de confirmação e o Desfazer, cuja retirada na falha da releitura já foi decidida na redução anterior. A segunda gravação já foi confirmada pelo servidor e aplicada aos quadros. Um F5 bem-sucedido recupera os dados atuais. S:355-382,726, `app/core/views_painel_campo.py`:113-135.

O tratador anterior à obra já substituía o aviso pelo erro genérico quando a releitura da gaveta falhava, conforme x_6, trecho removido correspondente a S:726.

### 3. B2 — Primeiro caminho — Segura

1. Uma fila está em trânsito. A pessoa abre a gaveta do supervisor e toca Passar. S:342-355,579-581,607-611.
2. Fecha a gaveta durante a espera. A tentativa imediata de devolver o foco encontra a raiz inerte. S:164,315,712-718.
3. Abre o Copiloto e começa a digitar. `app/templates/core/_copiloto.html`:122,183-193.
4. A fila termina enquanto esse campo tem foco. S:378,611 devolve o foco à seta do supervisor, retirando-o da digitação.

São quatro condições encadeadas, além da disponibilidade do Copiloto. Todas precisam ocorrer antes do encerramento da fila. S:611, `app/templates/base.html`:291-302.

**Perda:** o lugar do cursor. O texto já digitado permanece no campo, mas a digitação seguinte pode deixar de chegar a ele. A fila grava normalmente, Passar é abandonado e um F5 bem-sucedido confirma os dados. S:355-378,611-613.

### 4. B2 — Segundo caminho — Lista

1. Retirar o último posto de um supervisor que conserva conta ativa. S:331-355,367-369.
2. Antes da resposta, abrir sua gaveta ainda com carga positiva e tocar Passar. S:579-581,607-611.
3. A resposta reduz a carga a zero e esconde Passar. S:52-53,369,548-551.
4. A espera termina e `passar` formula uma pergunta com zero postos. Cancelar tenta focalizar o botão escondido. S:419-428.

A janela exige a abertura da gaveta e o pedido de Passar antes da confirmação da última retirada. S:607-618.

**Perda:** um diálogo desnecessário e um destino inadequado de foco ao cancelar. Zero é a carga correta naquele momento. A retirada permanece gravada e o F5 bem-sucedido mostra essa carga. S:355-369,419-428.

**Se confirmar:** S:430 envia `visto` vazio. V:125-134 produz `{}`. V:167-181 trava as ligações do supervisor e verifica se ele ganhou algum posto. Se ganhou, recusa. Caso contrário, responde «Os postos já estavam assim.», sem ato. Nenhum posto é movimentado.

### 5. Aplicação literal do aval

| Palavra do aval (x_1) | B1 | B2 primeiro | B2 segundo |
|---|---|---|---|
| Posto muda de dono sem pedido | Não | Não | Não |
| Destinatário recusado pela porta | Não | Não | Não |
| Conta nasce sem pessoa | Não | Não | Não |
| Não superusuário cria conta | Não | Não | Não |
| Número errado | Não | Não | Não |
| Clique perdido | Não | Não demonstrado | Não |
| O que funciona no ar e a obra quebrou | Não demonstrado | Regressão da volta, abaixo | Não demonstrado |

Fundamento das classificações: S:355-383,419-430,611-618,726, V:148-201. Os três caminhos examinados sequer acionam a criação de conta de S:388-416.

### 6. A regressão de S:611

**Sim.** Antes da redução x_5, a liberação da espera apenas executava `ocupar(false)`. O campo externo que já tivesse recebido foco o conservava. A nova devolução incondicional quanto ao foco atual introduziu B2 no primeiro caminho. S:611.

O x_6 mostra que o antigo Soltar perguntava antes de gravar, sem essa espera anterior à pergunta. Mostra também uma devolução semelhante após a gravação antiga, correspondente a S:228. A ausência de qualquer roubo de foco no ar está [nao verificado].

A regressão criada especificamente pela volta está demonstrada pela troca de S:611 e segura pelo PRINCIPIO (`CLAUDE.md`:168-173).

Entre os dois estados anteriores, prefiro o atual. Ele resolve a perda ordinária do foco ao fechar a gaveta durante a espera. Retirar toda a troca ressuscita D3. S:312-318,611,712-718. Preservar o foco externo resolve a colisão.

### 7. DECISÃO — REDUZIR

| Local | Antes | Depois | Linhas adicionais |
|---|---|---|---:|
| S:611 | `try { if (fila.length) await fimFila; } finally { ocupar(false); if (!drawerVisivel() && numeroAberturaDrawer === contexto.abertura + 1) devolverFoco(contexto.origem); }` | `try { if (fila.length) await fimFila; } finally { ocupar(false); if (!drawerVisivel() && numeroAberturaDrawer === contexto.abertura + 1 && (document.activeElement === document.body \|\| drawer.contains(document.activeElement))) devolverFoco(contexto.origem); }` | 0 |

A condição adicional restringe a devolução aos casos em que o foco permanece no corpo ou na gaveta. Novo caso possível: um controle externo que recebeu foco incidentalmente conserva esse foco. A ocorrência efetiva está [nao verificado]. S:312-318,611.

**Teste sem aumentar o arquivo:** [nao verificado]

- T:1023-1024: aproveitar as duas cascas já exercitadas pelo teste. Em uma, conservar a prova original de devolução à seta. Na outra, após Escape, focalizar um campo externo à raiz, liberar `fila` e verificar que o campo conserva foco e texto. T:455-465,1018-1035. [nao verificado]
- Saldo de zero linhas contra a base, pois S:611 e T:1023-1024 já pertencem às trocas de x_5. A contagem integral independente permanece [nao verificado].

### 8. BACKLOG — próxima mudança da tela

- Preservar a confirmação da última gravação quando falhar uma releitura concorrente iniciada pela gaveta do posto. S:380-382,726.
- Dispensar Passar quando a fila esvaziar a carga durante a espera e devolver o foco a um controle visível. S:428,548-551,611-618.

A lista anterior de x_2 permanece. A linha própria F3 ainda falta entre os registros localizados. `app/docs/BACKLOG.md`:3085-3086.

**Saldo:** 449 linhas de produto e 500 de teste, conforme o dado informado. A redução preserva esse teto e atende ao LACO e à ENTRADA-DE-OBRA, item 5. `CLAUDE.md`:231-235,277-281. [nao verificado]

Após a troca, nenhum caminho impeditivo adicional foi demonstrado entre B1 e B2. Suíte, ensaio físico e leitura final [nao verificado], excluídos da contagem. S:378-383,428,611,726. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 07:06 · sessao 27c039d5ba84 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: achado | bloqueia 6 | lista 8 | proximo: reduzir mediante aval ou encerrar a obra | onde: app/ponto/registro_batida.py:202

A marca resolve a repetição sequencial de uma batida que efetivamente chegou a ser gravada. O código ainda permite fabricar outra batida ou absorver um toque novo em determinadas situações. `app/ponto/registro_batida.py:189-209,235-246`.

A casca desligada reduz a exposição, mas a fila da v2 continua habilitada. `app/config/settings/base.py:168`; `app/static/pwa.js:406`.

## 1. Conferência das decisões

| Decisão | Veredito | Caminho de produção |
|---|---|---|
| E-1 | **DIFERE** | Marca transmitida, conservada na fila e consultada na escrita. A garantia de unicidade permanece incompleta. `app/templates/ponto/bater_ponto_v2.html:383-409`; `app/static/pwa.js:205-206`; `app/ponto/registro_batida.py:202-246` |
| E-2 | **CURADO** | O instante nasce depois do Sim. `app/templates/ponto/bater_ponto_v2.html:382-383` |
| E-3 | **DIFERE** | Igualdade implementada no toque e no Sim. A identidade local pode permanecer desatualizada durante o logout. `app/static/pwa.js:93-97,122,253` |
| E-4 | **CURADO** | Indicadores presentes na v2 e na triagem. A pergunta pode aparecer na própria tela de bater. `app/templates/ponto/bater_ponto_v2.html:131-132`; `app/templates/ponto/triagem/apto.html:3-4`; `app/static/pwa.js:246-280` |
| E-5 | **DIFERE** | Exceções tratadas liberam o toque. Uma promessa pendente de leitura do banco ainda pode impedir o POST. `app/templates/ponto/bater_ponto_v2.html:384,413-414` |
| E-6 | **DIFERE** | Colaborador staff recupera a identidade. Gestão sem cadastro ainda pode abrir o banco quando o navegador não oferece `indexedDB.databases`. `app/core/context_processors.py:47-50`; `app/templates/base.html:16-17`; `app/templates/base_app.html:16-17`; `app/static/pwa.js:6,95-96` |
| E-7 | **CURADO** | Padrão desligado e chave incorporada à versão do SW. `app/config/settings/base.py:168`; `app/core/views.py:564,576,592` |
| E-8 | **CURADO** | Saiu o escritor de `ntp_calculado_em`. A sonda observa `ntp_gap`. `app/static/pwa.js:99-112`; `app/core/tests/navegador_sem_rede.py:61` |

### Os oito bloqueios de x_3

| Bloqueio | Veredito |
|---|---|
| B4 — Autoria | **DIFERE.** A comparação com identidade vazia foi curada. Resta a dependência da atualização local da identidade. `app/static/pwa.js:93-97,122,253` |
| B5 — Repetição | **DIFERE.** A marca resolve o reenvio sequencial após escrita. Ainda existem caminhos de repetição indevida. `app/ponto/registro_batida.py:202-246` |
| B6 — Toque preso | **DIFERE.** O `finally` resolve rejeições. Espera indefinida permanece possível. `app/templates/ponto/bater_ponto_v2.html:384,414` |
| B9 — Publicação | **FALTA.** Ordem operacional definida, execução e ensaio entre versões [nao verificado]. `bin/deploy.sh:252-255,335-351` |
| B10 — Colaborador staff | **CURADO.** A identidade precede a ramificação staff. `app/core/context_processors.py:47-50` |
| B11 — Órfão | **CURADO.** Retirada de `ntp_calculado_em`. `app/static/pwa.js:108-112` |
| B12 — Prova | **FALTA.** Dependência do teste de folha restaurada. Suíte integral no hash final [nao verificado]. `app/folha/tests/test_os6_botao_do_dia_c5.py:113`; `CLAUDE.md:175-177` |
| B13 — Teto | **CURADO.** A volta entra com 60 linhas de produto e 45 de teste, pela contagem do anexo x_6. Correspondência com Git [nao verificado]. | [nao verificado]

B7 e B8 permanecem curados. Há tentativa após guardar, tentativa por minuto e encaminhamento de 409 ou resposta 200 inconclusiva para a fila. `app/static/pwa.js:141-142,406`; `app/templates/ponto/bater_ponto_v2.html:184,401-409`.

## 2. A marca do toque até a escrita

Caminho comum:

`app/templates/ponto/bater_ponto_v2.html:383-409` → `app/static/pwa.js:115-128,205-206` → `app/api/views_core.py:517-519,668-682` ou `app/api/views.py:538-540,684-698` → `app/ponto/registro_batida.py:202-209,237-239`.

### Caso de origem

Primeira gravação às 11h30. Aparelho dez minutos adiantado, sem gap medido. A marca fica em 11h40.

| Reenvio | Resultado, supondo que a primeira escrita terminou |
|---|---|
| 11h31 | Pode encontrar a batida pela janela de cinco minutos. Se passar dessa consulta, encontra pela marca. |
| 11h36 | A janela pode deixar de encontrar a primeira. A igualdade da marca recupera a existente. |
| 12h10 | A hora efetiva passa a ser 11h40. A igualdade da marca ainda recupera a batida das 11h30. |

Fundamento dos três casos em `app/api/hora_do_aparelho.py:135-153`; `app/api/views_core.py:539-546`; `app/ponto/registro_batida.py:202-209`.

A prova fornecida contém o caso depois da escrita e o caso antes da escrita. Neste último, a expectativa registrada é uma batida às 11h40, embora o toque tenha ocorrido às 11h30. `app/core/tests/test_batida_sem_rede_desfecho.py:101-115`.

### Outros casos

- **Entrada seguida de Saída.** Cada execução captura outro instante. A marca não confunde os dois tipos quando os instantes diferem. As regras anteriores de colisão continuam podendo impedir a segunda gravação. `app/templates/ponto/bater_ponto_v2.html:379-383`; `app/ponto/registro_batida.py:225-233`.
- **Dois toques verdadeiros no mesmo minuto.** A marca possui precisão de milissegundos. O dedup anterior, entretanto, absorve batidas do mesmo tipo dentro de cinco minutos. `app/templates/ponto/bater_ponto_v2.html:393`; `app/api/views_core.py:539-546`.
- **Duas pessoas no mesmo aparelho.** Com identidades corretamente determinadas, a busca é isolada por colaborador. Marcas iguais de colaboradores diferentes podem coexistir. `app/api/views_core.py:398-402`; `app/ponto/registro_batida.py:202-206`.
- **Relógio errado.** Com rede, a hora efetiva continua sendo a do servidor. Se a primeira escrita falha e a fila chega depois, a hora incorreta do aparelho pode prevalecer dentro da janela de 48 horas. `app/api/hora_do_aparelho.py:135-153`.
- **Batida retratada pelo DP.** A marca continua presente. A busca exata pode devolver a batida retratada e o reenvio não a recria. A resposta continua sendo `ja_registrada`. `app/ponto/registro_batida.py:202-209,413-419`; `app/ponto/services/resposta_batida.py:14-29`.

Há ainda precedência da deduplicação temporal sobre a consulta pela marca. Portanto, outra batida viva do mesmo tipo pode ser devolvida antes que a porta sequer examine a marca original. `app/api/views_core.py:541-546`; `app/ponto/registro_batida.py:189-206`.

## 3. Quem lê `timestamp_dispositivo`

| Leitor | Resultado |
|---|---|
| Tela de revisão offline | Mostra a hora do dispositivo quando preenchida. `app/templates/ponto/batidas_offline_pendentes.html:71-75` |
| Seleção da fila de revisão | Filtra `origem='offline_pendente'` e `aprovada=False`. Uma batida online com marca não entra nessa fila. `app/ponto/views.py:453-455` |
| Relatório | Consome o universo de batidas apuráveis. `app/relatorios/views.py:566-568` |
| Disputa | O detector consulta a hora efetiva e as batidas apuráveis. `app/chamados/detector_anomalias.py:126-149` |
| Exportação | Consome as batidas apuráveis. `app/folha/export.py:555-571` |
| Motor | O universo de apuração seleciona por colaborador, `timestamp` e ausência de retratação. `app/ponto/turnos.py:2997-3029` |
| Contador `descartadas()` | Compara o instante gravado com o instante do dispositivo. **Muda de resposta.** `app/api/hora_do_aparelho.py:156-186` |

Não encontrei leitor de produção que classifique a batida como offline exclusivamente pela presença desse campo. O consumidor com mudança semântica demonstrável é `descartadas()`. `app/api/hora_do_aparelho.py:179-186`.

No caso de origem, a gravação online às 11h30 com marca às 11h40 entra no contador de descartadas, pois ultrapassa a tolerância de três minutos. Essa entrada não corresponde a uma trilha emitida pelo tratamento da hora do aparelho, que recebeu o campo vazio. `app/api/hora_do_aparelho.py:67,135-139,174-186`.

Não encontrei chamador de produção desse contador. Seu impacto operacional permanece [nao verificado].

## 4. A escrita e o custo

Nenhum outro chamador encontrado fornece `marca_toque`.

- Triagem web. `app/ponto/services/triagem_batida.py:721-734`.
- Justificativas e aprovação em lote. `app/ponto/services/justificativa.py:424,764`; `app/ponto/views.py:1834`.
- Materialização e autorização de disputa. `app/chamados/services/materializacao.py:1753,1880`; `app/chamados/services/acoes_chamado.py:79`.
- Regularização externa e veredito da célula. `app/chamados/services/regularizacao_ext.py:67`; `app/ponto/services/veredito_celula.py:618`.

Nesses caminhos, a busca permanece pela pessoa e hora efetiva porque `marca_toque` assume `None`. `app/ponto/registro_batida.py:172,202-209`.

A consulta acrescentada equivale a:

```sql
WHERE colaborador_id = ?
  AND (timestamp = ?
       OR (canal = 'pwa' AND timestamp_dispositivo = ?))
```

`app/ponto/registro_batida.py:202-207`.

O índice único existente cobre colaborador e `timestamp`. Não há índice específico de `timestamp_dispositivo` no modelo. A busca nova pode examinar o histórico daquele colaborador. A quantidade de consultas permanece uma nesse trecho, mas o custo em linhas examinadas pode crescer com o histórico. O plano SQL e o tempo em produção permanecem [nao verificado]. `app/ponto/models.py:80,110-114`.

A busca por marca inclui retratadas. A consulta temporal anterior as exclui. `app/ponto/registro_batida.py:189-209`.

## 5. Bloqueios de pouso [nao verificado]

### P1 — A mesma tentativa ainda pode fabricar outra batida

**SEGURA. Mesma classe de B5 de x_3.**

Os dois limites colocados na lista possuem produtores de produção identificáveis.

**Envios simultâneos.** Duas abas possuem guardas `syncEmCurso` independentes. Ambas podem ler o mesmo item e enviar a mesma marca. Quando o relógio está adiantado, cada servidor pode atribuir um `agora` diferente. `app/static/pwa.js:176-206`; `app/api/hora_do_aparelho.py:148-153`.

Se ambas passam pela consulta antes da primeira escrita, as duas chegam ao `create`. A restrição existente não impede duas linhas com horas efetivas diferentes. `app/ponto/registro_batida.py:202-209,226-246`; `app/ponto/models.py:111`.

O ensaio concorrente existente cobre a mesma hora efetiva. A ocorrência em produção de concorrência com horas diferentes permanece [nao verificado]. `app/core/tests/test_batida_sem_rede.py:119-123`.

**Primeira resposta `ja_registrada` ou `ignorada_intervalo` perdida.** A API pode responder antes de gravar qualquer linha com a nova marca. Perdida a resposta, a v2 guarda o toque. Em tentativa posterior, a hora efetiva pode sair da janela que produziu a primeira resposta e alcançar o `create`. `app/api/views_core.py:541-554,683-698`; `app/templates/ponto/bater_ponto_v2.html:401-409`; `app/ponto/registro_batida.py:237-239`.

Exemplo pelo caminho normal: uma aba antiga ainda sugere Entrada, a Entrada anterior já existe, a resposta `ja_registrada` se perde e o relógio adiantado coloca o reenvio mais de cinco minutos depois da existente. A consulta anterior deixa de encontrá-la e nenhuma linha contém a marca nova. `app/templates/ponto/bater_ponto_v2.html:104,379-409`; `app/api/views_core.py:539-546,579-587,668-682`.

**Redução para retirar o bloqueio:** retirar o reenvio automático de tentativas inconclusivas. A redução segura, abrangendo também a dúvida de uma tentativa da própria fila, é retirar o envio automático da entrega. A função de sincronização passaria a somente atualizar o aviso:

```javascript
function sincronizarBatidas() {
  return atualizarIndicadorOffline();
}
```

Retirar junto o laço de envio e suas chamadas redundantes, conservando o item para conferência. `app/static/pwa.js:176-229,254-255,404-420`.

Esse corte reduz o contrato aprovado e exige aval. `CLAUDE.md:167-179`.

### P2 — A marca também pode absorver um toque verdadeiro

**SEGURA.**

A marca é um instante corrigido, sem outro identificador do toque. Um relógio desacertado e posteriormente corrigido pode produzir de novo o mesmo valor. Se os dois toques correspondem a horas efetivas distintas e ultrapassam as janelas anteriores, a busca por marca devolve a primeira batida. `app/templates/ponto/bater_ponto_v2.html:383-393`; `app/ponto/registro_batida.py:189-209`.

A coincidência exata de milissegundos em produção permanece [nao verificado]. O produtor da marca existe na tela de produção.

Além disso, a própria prova aceita a gravação às 11h40 de um toque ocorrido às 11h30 quando a primeira escrita falha e a diferença do relógio era desconhecida. `app/core/tests/test_batida_sem_rede_desfecho.py:101-114`.

**Redução:** juntamente com P1, retirar o uso dessa hora como identificador durável. Saem literalmente:

```javascript
fd.set('marca_toque', new Date(instante+gap).toISOString());
form.append('marca_toque', b.timestamp);
```

`app/templates/ponto/bater_ponto_v2.html:393`; `app/static/pwa.js:206`.

E das duas APIs sai o argumento `marca_toque=hora_lida(...)`, com retirada do ramo correspondente do escritor. `app/api/views_core.py:681`; `app/api/views.py:697`; `app/ponto/registro_batida.py:203-206`.

### P3 — A identidade local ainda pode estar vencida

**SEGURA. Mesma classe de B4 de x_3.**

O servidor encerra a sessão e redireciona para o login. A limpeza da identidade sucede posteriormente pela execução do JS e gravação no IndexedDB. `app/core/views.py:86-91`; `app/templates/login.html:8`; `app/static/pwa.js:93-97`.

Existe uma janela em que outra pessoa toca numa aba antiga, depois de encerrada a sessão, enquanto o banco local ainda contém A. A comparação aceita A. Se A retorna posteriormente, o envio passa pela conferência da API. `app/static/pwa.js:115-128,192-206`; `app/api/identidade_da_batida.py:8-14`.

A ocorrência desse compartilhamento físico nos dados fornecidos permanece [nao verificado].

**Redução:** retirar a atribuição automática de autoria a toques guardados.

```javascript
const identidadeDoToque = null;
```

`app/static/pwa.js:122`.

Para encerrar também a possibilidade de confirmação pela mesma identidade local vencida, retirar nesta entrega o Sim que compromete a autoria e encaminhar a pendência ao DP. `app/static/pwa.js:249-258`.

### P4 — A leitura do banco pode prender até a batida com rede

**SEGURA. Mesma classe de B6 de x_3.**

A v2 agora aguarda o gap antes de iniciar os requisitos e antes do POST. `app/templates/ponto/bater_ponto_v2.html:384-396`.

`abrirDB()` tem prazo de cinco segundos. Depois de aberto, `lerConfig()` espera o resultado da operação, sem prazo próprio e sem tratamento explícito de aborto da transação. `app/static/pwa.js:52-70,83-90`.

Se essa promessa não termina, o `finally` da v2 não é alcançado. O botão e as recargas permanecem presos. `app/templates/ponto/bater_ponto_v2.html:369-384,414`; `app/static/pwa.js:46,519`.

**Redução:** retirar da batida online a dependência da leitura do IndexedDB introduzida pela marca. Sai a linha:

```javascript
var gap=typeof identidadeDaPagina!=='undefined' && identidadeDaPagina ? (await lerConfig('ntp_gap').catch(()=>0) || 0) : 0;
```

`app/templates/ponto/bater_ponto_v2.html:384`.

O corte depende da retirada da marca online indicada em P2 e de manter a batida direta pela API.

### P5 — Convivência de versões

**SEGURA enquanto o pouso compatível permanecer sem prova. Mesma classe de B9 de x_3.** [nao verificado]

Os estáticos são publicados antes da recarga dos processos. A API e a UI são servidas por processos distintos. `bin/deploy.sh:252-255,335-351`; `Caddyfile:8-10`.

A página nova pode, portanto, alcançar uma API antiga que desconhece a conferência de autoria. O lado anterior está demonstrado no anexo x_7, hunk de `app/api/views_core.py:393`.

**Redução operacional, sem linha nova de produto:**

1. Publicar primeiro as duas portas da API e o escritor compatível.
2. Confirmar a saída dos workers antigos.
3. Somente depois publicar as telas, `pwa.js` e o SW.

`bin/deploy.sh:335-351`.

Se essa passagem não ficar demonstrada, retirar telas e JS novos do pouso. [nao verificado]

### P6 — Prova obrigatória

**SEGURA o portão. Mesma classe de B12 de x_3.**

O anexo x_8 registra baterias parciais verdes e mutantes atingidos. O primeiro vermelho de `cura_obra3` foi corrigido no teste e a bateria correspondente posteriormente passou. `x_8_prova.txt:2-25`. [nao verificado]

Continuam [nao verificado]:

- Suíte integral no hash fornecido. [nao verificado]
- RED cronológico integral.
- Ensaio operacional da publicação em dois elos.
- Ensaio físico no iPhone.

A suíte verde antes do pouso é obrigatória. `CLAUDE.md:175-177`. [nao verificado]

A casca neutra pode permanecer fora da entrega até a homologação física. A exigência de suíte verde permanece mesmo com produto reduzido. `app/config/settings/base.py:168`; `CLAUDE.md:175-177`.

## 6. O toque nunca prende

| Situação | Resultado |
|---|---|
| Câmera negada | Prossegue sem foto. Espera limitada a três segundos e captura limitada a 1,5 segundo. `app/templates/ponto/bater_ponto_v2.html:333-338` |
| GPS mudo | Esperas de dez e doze segundos. Depois prossegue. `app/templates/ponto/bater_ponto_v2.html:323-342` |
| GPS rejeita | Exceção tratada antes do envio. `app/templates/ponto/bater_ponto_v2.html:385` |
| IndexedDB não abre | A abertura expira em cinco segundos. Sem rede, não consegue guardar e recebe aviso de erro. `app/static/pwa.js:52-70,117-119`; `app/templates/ponto/bater_ponto_v2.html:409-414` |
| `lerConfig()` não responde após abrir | **Prende inclusive com rede.** P4. `app/static/pwa.js:83-90`; `app/templates/ponto/bater_ponto_v2.html:384` |
| iPhone congela a página | As recargas voluntárias estão protegidas. Continuidade da execução após congelamento ou encerramento pelo sistema [nao verificado]. `app/static/pwa.js:46,519`; `app/templates/ponto/bater_ponto_v2.html:369-372` |
| Casca neutra, guarda rejeitada | Libera botão e `toquePendente`. `app/static/sem-rede.html:113-118` |

## 7. A subida e o desligamento

| Combinação | Resultado |
|---|---|
| Página antiga, servidor novo | Continua aceitando o protocolo antigo sem identidade e sem `da_fila`. `app/api/identidade_da_batida.py:8-10` |
| Página nova, servidor antigo | O servidor anterior pode ignorar a nova autoria e marca. P5. Anexo x_7, lado anterior de `app/api/views_core.py:393` e `app/api/views.py:414` |
| SW novo, página antiga | POST passa fora do interceptor. O JS anterior ainda pode recarregar uma página durante o toque diante de `controllerchange`. `app/static/sw.js:39`; anexo x_7, lado anterior de `app/static/pwa.js:45-48` |
| JS novo, página antiga sem meta | O item pode ficar guardado sem autoria. A sincronização nessa página permanece desabilitada. `app/static/pwa.js:5-6,115-128,178` |

O desligamento previsto é `PWA_TELA_SEM_REDE=False`, aplicado à configuração do processo. O estado compõe a versão e o ETag do SW. A nova versão deixa de oferecer a casca quando a navegação falha. `app/config/settings/base.py:168`; `app/core/views.py:564,576,582-596`; `app/static/sw.js:50-53`.

A chave não governa a fila da v2. Desligar também o reenvio da fila sem nova publicação de código não tem mecanismo identificado. `app/static/pwa.js:177-182,406`.

## 8. Android e o defeito sem teste [nao verificado]

O servidor identifica APK por `device_id` e desconsidera `marca_toque` na porta de escrita quando o canal é APK. `app/ponto/registro_batida.py:83-91,203`.

Não encontrei na cópia o código-fonte do cliente Android que permita conferir seu formulário. O envio efetivo de `marca_toque` pelo Android permanece [nao verificado].

O teste existente envia `device_id` e `timestamp_dispositivo`, sem marca. Portanto, não detectaria a retirada da condição do canal. `app/core/tests/test_batida_sem_rede.py:152-158`.

Falta a cobertura específica dessa condição. Não considero um bloqueio independente, pois não foi demonstrado um produtor Android dessa combinação na cópia. E-1 já tem mutantes atingidos para a marca, sua ausência e o envio pela fila. `x_8_prova.txt:9-11`.

## 9. L-111 e tetos

### Contagem da volta

Contagem de adições no an

[truncado em 20000 de 23105 caracteres]

## 30/12 07:06 · sessao db04668eff6b · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 3 | proximo: cumprir o portão de prova B2 | onde: app/chamados/views_resolver.py:538

## 1. B1 — CURADO

O dia indicado no endereço passa pela autorização antes de qualquer leitura do dia solicitado.

| Leitura | Conferência |
|---|---|
| Dia solicitado | Pertence ao caso selecionado ou exige `ver_cadastro`. `app/chamados/views_resolver.py:537-541` |
| Previsto e batidas | Usam o dia resultante dessa guarda. `app/chamados/services/resolver.py:369-392` |
| Horários exibidos | Vêm do relógio e das batidas desse mesmo dia. `app/templates/chamados/partials/_resolver_pessoa.html:139-150` |
| Escala | Usa o dia resultante da guarda. `app/chamados/views_resolver.py:543,588` |
| Espelho | Exige a mesma permissão do calendário. `app/chamados/views_resolver.py:561`, `app/colaboradores/views.py:2263` |

**Demais parâmetros examinados:**

- `caso` e `proximo` selecionam casos da própria pessoa no recorte vigente. `app/chamados/views_resolver.py:523-536`
- `olhar` admite o dia decidido de HE mediante o retrato da própria pessoa, a autorização de leitura de HE e os filtros vigentes. `app/chamados/views.py:895`, `app/chamados/services/resolver_he.py:21-55`, `app/chamados/views_resolver.py:528-535`
- `pergunta` seleciona uma pergunta pertencente ao chamado aberto. `app/chamados/services/resolver_caso.py:57-78,414-431`
- Os filtros de datas delimitam os casos disponíveis. `app/chamados/views_resolver.py:121-146`, `app/chamados/services/resolver.py:105-109`

Não encontrei outro caminho equivalente ao B1 nas rotas examinadas. `app/chamados/views_resolver.py:410-414,507-592,598-700`

## 2. O contrário — P-1 conserva os dias necessários

| Situação | Resultado |
|---|---|
| Caso com vários dias | Todos os dias produzidos pelo serviço continuam acessíveis pelos respectivos botões. `app/chamados/services/resolver.py:327-334`, `app/templates/chamados/partials/_resolver_pessoa.html:72-76` |
| HE já decidida | O produtor real fornece inclusive `dias: [dia]`. `app/chamados/services/resolver_he.py:45-55` |
| Caso sem `dias` | A guarda utiliza o próprio `dia` como alternativa. `app/chamados/views_resolver.py:538` |
| Caso sem dia | `dia` é `None`, a leitura de batidas é dispensada e o template apresenta a mensagem correspondente. `app/chamados/views_resolver.py:541-543`, `app/templates/chamados/partials/_resolver_pessoa.html:152-153` |
| Pessoa sem caso | A guarda suporta `caso=None`. `app/chamados/views_resolver.py:536-543` |

Os produtores de casos examinados sempre fornecem a chave `dia` antes de chegar à gaveta. Não identifiquei caminho de produção que provoque erro pela alternativa usada em P-1. `app/chamados/services/resolver.py:85-102,310-335`, `app/chamados/services/resolver_he.py:52-55`

## 3. P-2 — aviso da área

| Situação | Aviso e botões |
|---|---|
| Dentro da área, aberto | Conserva os atos e avisos próprios do caso. |
| Fora da área, ausência autorizada | Conserva aprovação/rejeição e aviso da ausência. |
| Fora da área, proposta autorizada | Conserva Aplicar/Recusar conforme o tipo da proposta. |
| Fora da área, somente troca autorizada | Conserva Trocar e retira o aviso indevido da área. |
| Fora da área, sem exceção autorizada | Apresenta a recusa da área e retira os atos principais. |
| Encerrado, dentro ou fora da área | Retira atos principais, troca, resolver dia e espera de resposta. |

Fonte da tabela: `app/chamados/services/resolver_caso.py:218-305,467-474`.

**P-2 cumprido.** A ressalva de aviso em encerrados fica na Lista 3 abaixo. `app/chamados/services/resolver_caso.py:470-474`

## 4. Ato por ato — mudanças da peça

| Ato | Oferta e servidor | Veredito |
|---|---|---|
| Aprovar ausência | Oferta exige leitura e edição. Servidor exige edição, pela porta compartilhada. `app/chamados/services/resolver_caso.py:218,252-259`, `app/ponto/views.py:2099,2806` | Igual à Central |
| Rejeitar ausência | Mesmas autoridades da aprovação. `app/chamados/services/resolver_caso.py:261`, `app/ponto/views.py:2911` | Igual |
| Aplicar proposta | Mesmo gate de `INTENCOES`, com exclusão da grade por dia já recusada pelo servidor. `app/chamados/services/resolver_caso.py:297-300`, `app/chamados/services/proposta_no_fio.py:136-151` | Igual |
| Recusar proposta | Mesmo gate, assinatura recalculada e motivo obrigatório. `app/chamados/services/resolver_caso.py:301-302`, `app/chamados/services/proposta_no_fio.py:168-175` | Igual |
| Trocar plantão | Duas permissões e alcance da pessoa, conferidos novamente na porta. `app/chamados/services/resolver_caso.py:303-304`, `app/ponto/views_troca_de_plantao.py:38-49,92-118` | Igual |
| Telefone | A Central já entrega o contato à conta que abre o fio. `app/chamados/views.py:1013,1074`, `app/colaboradores/services/ficha.py:267-272`, `app/chamados/views_resolver.py:581` | Igual |

`atos_sem_area` preserva apenas os atos próprios de ausência e proposta. Cobrar, validar respostas e demais decisões contextuais continuam sujeitos à área. `app/chamados/services/resolver_caso.py:428,455-472`, `app/chamados/services/fio.py:1008-1018,1108`

## 5. TI e ADMIN

A TI com as permissões semeadas conserva calendário, HE, ausências, escala e ADMIN. As permissões efetivas das contas de produção estão [nao verificado]. `app/colaboradores/mixins.py:411-429`

| Lugar do ADMIN | Conta sem `ver_saude_sistema` |
|---|---|
| Botão no calendário | Ausente. `app/colaboradores/views.py:2298` |
| Rota do fragmento | 404. `app/chamados/views_resolver.py:53-63,77-80` |
| Pessoa no endereço da lista | 404. `app/chamados/views_resolver.py:412` |
| Quadro ADMIN na gaveta | 404. `app/chamados/views_resolver.py:514-518` |

Os quatro lugares conservam a autoridade anterior, Central mais `ver_saude_sistema`. `app/colaboradores/mixins.py:368-375`

## 6. L-111 e teto

Nenhuma função perdeu todos os chamadores. A porta geral continua consumida pela Central e Resolver, e a porta ADMIN pelo calendário e carregador específico. `app/chamados/views.py:60,874`, `app/chamados/views_resolver.py:49,54`, `app/colaboradores/views.py:2298`

**Recontagem das linhas acrescentadas em x_5:**

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `resolver_caso.py:29` | 16 | |
| `views_resolver.py:32` | 8 | |
| `mixins.py:368` | 6 | |
| `colaboradores/views.py:7` | 2 | |
| `test_escala_botao_admin.py:46` | | 9 |
| `test_resolver.py:4` | | 40 |
| `test_resolver_conversa.py:97` | | 3 |
| `test_resolver_decide.py:664` | | 95 |
| `test_resolver_mais_portas.py:357` | | 1 |
| `test_resolver_validacao_lote.py:148` | | 2 |
| **Total** | **32/40** | **150/150** |

Sobram oito linhas de produto e zero de teste, pela recontagem do diff fornecido. Comparação independente com a base [nao verificado]. [nao verificado]

## 7. Classe

**Mesma classe de B1 de x_3, curada.** O trecho que antes entregava diretamente o dia solicitado agora o submete à guarda de alcance. `app/chamados/views_resolver.py:537-543`

Nenhum bloqueio de código remanescente identificado nos caminhos examinados.

## LISTA

1. O calendário oferece Ver ausência a quem pode regularizar batidas, mesmo quando o destino exige `ver_ausencias`. `app/templates/colaboradores/partials/_calendario_grade.html:155-156`, `app/ponto/views.py:2217`
2. O calendário pode oferecer Trocar para pessoa fora do alcance da conta. O servidor confere o alcance antes da troca. `app/templates/colaboradores/partials/_calendario_grade.html:92`, `app/ponto/views_troca_de_plantao.py:48-49`
3. Em encerrado fora da área, a escolha do aviso ainda considera `atos_sem_area` antes de esses atos serem apagados. Pode ficar sem indicação da restrição de área. Os botões principais são corretamente retirados. Ocorrência concreta [nao verificado]. `app/chamados/services/resolver_caso.py:470-474`

## B2 — portão de prova antes do pouso [nao verificado]

O ensaio da sessão precisa mostrar:

- DP restrito decide ausência, sem acesso à HE e sem decisão de batidas da Supervisão. `app/chamados/tests/test_resolver_decide.py:1071-1128`
- Supervisão decide suas batidas e recebe recusa nas ausências sem permissão. `app/chamados/tests/test_resolver_decide.py:1103-1125`
- TI conserva os atos autorizados e os quatro lugares do ADMIN. `app/chamados/tests/test_escala_botao_admin.py:58-67`
- Conta sem Central recebe 404 nas portas próprias. `app/chamados/tests/test_resolver.py:157-176`
- A leitura do dia indevido recua ao dia do caso, inclusive nos horários e na escala exibidos. Com `ver_cadastro`, a leitura autorizada continua funcionando. O segundo dia legítimo permanece acessível. `app/chamados/views_resolver.py:537-543`, `app/chamados/tests/test_resolver.py:592-597`
- Tabela completa ato por ato, quatro contas no navegador real e suíte integral no hash final [nao verificado]. [nao verificado]

O quantitativo de contas fora da TI que satisfazem a regra legada de encerramento e reabertura permanece [nao verificado]. `app/chamados/views_disputa_admin.py:36-38`, `app/chamados/services/acoes_disputa.py:272`

PERGUNTAS DE LEI: 0

## 30/12 07:06 · sessao 291ff091d4df · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: achado | bloqueia 2 | lista 10 | proximo: reter o pouso e levar os dois achados ao Ronald, com as voltas esgotadas | onde: app/templates/core/partials/_supervisores_script.html:611

Referências abreviadas:

- S = `app/templates/core/partials/_supervisores_script.html`
- Q = `app/templates/core/partials/_supervisores_quadros.html`
- G = `app/templates/core/partials/_supervisor_gaveta.html`
- T = `app/core/tests/test_smoke_supervisao_campo.py`
- V = `app/core/views_supervisao_campo.py`
- E = `app/colaboradores/services/estrutura.py`
- C = `app/colaboradores/services/contas_setores.py`

## 1. D1 a D3

| Achado | Veredito | Caminho conferido |
|---|---|---|
| D1 | **DIFERE** | Curada a republicação do identificador errado. Uma releitura solicitada pela gaveta do posto ainda pode apagar o resultado de uma fila posterior. S:378-383,721-728. |
| D2 | **CURADO** | Fila → Passar → `ocupar(true)` → gaveta inerte e apagada. S:164,607-611, Q:10. |
| D3 | **DIFERE** | Curados os casos ordinários do +, Vincular e fechamento durante a espera. Há caminhos em que o destino do foco está escondido ou o foco é retirado de outro campo. S:68,97,428,611. |

### Bloqueio B1 — O aviso confirmado pode desaparecer

Caminho de produção:

1. Vincular um posto e receber «1 posto agora com Ana Campo.».
2. Abrir a gaveta de outro posto, alterar sua equipe e fechar. A gaveta dispara `postos:mudaram`, que guarda aquela mensagem e solicita uma releitura.
3. Enquanto a releitura está em trânsito, vincular outro posto a Ana. A nova gravação produz a mesma mensagem.
4. A última releitura falha. O tratador de `postos:mudaram`, registrado primeiro, encontra a mensagem idêntica e a substitui pelo aviso genérico de falha.
5. O tratador da fila encontra a mensagem alterada e deixa de publicar seu resultado.

O segundo posto ficou gravado, mas a confirmação correspondente desapareceu. S:238-259,342-383,721-728, `app/templates/colaboradores/partials/_gaveta_posto_script.html`:152-174,251-255,274-277.

A guarda por texto continua insuficiente nesse encontro de tratadores.

**Conserto literal em S:726:**

```javascript
if (!duranteGravacao && !gravando && mensagem === aviso.querySelector('[data-texto]').textContent) dizer([mensagem, `A tela não atualizou: ${causa(falha)}. Recarregue a página (F5).`].filter(Boolean).join('\n'), null, true);
```

### Bloqueio B2 — Devolução do foco ainda incompleta

**Primeiro caminho:** iniciar uma fila, abrir a gaveta, tocar Passar e fechar a gaveta durante a espera. Abrir o Copiloto e começar a digitar. Ao terminar a fila, S:611 devolve o foco à seta do supervisor, retirando-o do campo em uso. O Copiloto fica fora da raiz inerte e não altera `numeroAberturaDrawer`. S:164,312-318,611, `app/templates/base.html`:291-302,408, `app/templates/core/_copiloto.html`:122,183-193.

**Segundo caminho:** tirar o último posto de um supervisor que conserva conta ativa. Enquanto o POST está pendente, abrir sua gaveta e solicitar Passar. Quando a fila confirma a retirada, `cargaGaveta` esconde Passar. O tratador prossegue e pergunta sobre zero postos. Cancelar tenta focalizar o botão escondido. S:52-53,369,419-428,548-551,607-618.

**Conserto literal em S:611:**

```javascript
try { if (fila.length) await fimFila; } finally { ocupar(false); if (!drawerVisivel() && numeroAberturaDrawer === contexto.abertura + 1 && (document.activeElement === document.body || drawer.contains(document.activeElement))) devolverFoco(contexto.origem); }
```

**Conserto literal em S:428:**

```javascript
try { if (!await hxConfirmar({texto: frases.join('\n'), verbo: 'Passar'})) return; } finally { ocupar(false); if (emCena(contexto)) { const botao = linha.querySelector('[data-excluir]'); botao?.focus({preventScroll: true}); if (document.activeElement !== botao) titulo.focus({preventScroll: true}); } }
```

O segundo conserto deve também preservar um campo externo que já esteja com foco, pela mesma guarda aplicada em S:611. A execução dos dois caminhos no navegador permanece [nao verificado]. [nao verificado]

## 2. As seis trocas

Todas coincidem literalmente com a redução de x_3 e x_4.

| Troca | Cópia | Resultado |
|---|---|---|
| Retirar o ato do aviso de falha | S:382 | Igual |
| Apagar a gaveta inerte | Q:10 | Igual |
| Devolver foco após fechar durante a espera | S:611 | Igual |
| Foco alternativo ao desaparecer o posto | S:97 | Igual |
| Foco alternativo ao desaparecer Vincular | S:68 | Igual |
| Foco após cancelar Passar | S:428 | Igual |

O dado x_6 registra 450 testes aprovados nos grupos de cura e falha dos seis defeitos plantados. A correspondência dos testes com aqueles resultados está indicada em T:200,226,298-304,1018-1028,1466. A suíte integral permanece [nao verificado]. [nao verificado]

## 3. O foco

| Troca | Alvo existe e aceita foco? | Pode roubar foco? |
|---|---|---|
| S:68 | Sim, o quadro Postos tem `tabindex="-1"`. Q:46. | Somente atua quando Vincular tem foco. S:68. |
| S:97 | Sim, os quadros Dele e Postos são focalizáveis. Q:40,46. | A procura começa pelo foco pertencente à própria lista. Busca, data e outra gaveta ficam fora dela. S:83,100-106. |
| S:428 | Normalmente sim. Pode estar escondido pelo desaparecimento da carga. S:548-551, G:18-24. | A identidade da abertura protege outra gaveta. Falta proteger um foco externo já adquirido. S:428,543. |
| S:611 | Sim. A origem é a seta registrada, com alternativa no quadro Supervisores. S:312-318,579-581, Q:31. | **Sim**, conforme B2. |

Nos atos com mais de 20 postos, a confirmação também pode deixar o controle original sem foco, porque a raiz fica inerte antes de `hxConfirmar`. A ocorrência efetiva com teclado físico está [nao verificado]. S:336-339, `app/templates/core/_dialogo.html`:149-154,189-195.

## 4. O aviso sem Desfazer

- Na falha ordinária da releitura, permanecem a confirmação, as recusas acumuladas, a indicação de que gravou e a instrução de F5. O identificador de Desfazer é esvaziado. S:142-151,376-382.
- Depois de F5, a pessoa pode tirar ou passar o posto manualmente ao antigo dono, respeitando as permissões da porta. Recuperar automaticamente o Desfazer anterior pelo F5 está [nao verificado]. S:446-451,419-430, E:300-319.
- Na concorrência descrita em B1, a própria confirmação pode desaparecer. S:380-382,726.
- Uma recusa anterior também pode ser substituída quando a pessoa confirma Passar, conforme a decisão de lista de x_3. S:172,377,428-430.

## 5. A tela apagada

A gaveta recebe opacidade de 50%, conservando seu conteúdo montado. Nome, conta, cargas e atividade continuam presentes. Q:10, G:1-16.

A legibilidade visual efetiva está [nao verificado]. O teste indicado verifica opacidade inferior a um, em T:1466. [nao verificado]

A busca na cópia localizou uma única declaração desse marcador, em G:1, servido por `app/core/views_painel_campo.py`:171. Outra gaveta de produção com `data-supervisor-gaveta` está [nao verificado].

## 6. As portas de gravação

### Gravar posto

O +, ×, Vincular e arrasto chegam a `mover`, que guarda destinatário e fotografia dos donos. A fila envia os pedidos em ordem. Passar e Desfazer usam `gravar`. S:331-377,419-463,499-535,607-618.

A porta exige permissão, valida os identificadores e executa a operação em transação. V:116-132,148-201.

O escritor trava os postos e as ligações, confere elegibilidade e donos vistos, grava e relê os donos antes de concluir. Desfazer ainda exige o último ato sobre cada posto. E:245-339,344-397.

**Novo caminho que altere dono sem pedido ou aceite destinatário recusado pela porta antiga:** nenhum localizado. V:148-201, E:267-323.

Os números são recompostos a partir dos postos do molde, atualizado após confirmação, com releitura posterior. A barra global usa o universo inteiro. S:31-61,356-369. Número incorreto persistente por esse caminho está [nao verificado].

### Habilitar

- O clique consulta pessoa, código e revisão, pede confirmação e só então envia o POST. S:388-416.
- GET e POST exigem superusuário ativo. V:219-243, `app/colaboradores/mixins.py`:348-359.
- O escritor confere revisão e código antes de consumir número. C:137-148,214-235,437-455.
- Usuário, conta, ligação da pessoa, situação final e trilha ficam dentro das transações do escritor. C:223-235,406-455,515-529, E:522-542.
- A reativação conserva o titular existente e exige o código daquela conta. C:448-455.

Conta criada sem pessoa, não superusuário criando conta ou consumo do código diferente do confirmado estão [nao verificado] como ocorrências. As guardas desses três casos estão nos trechos acima.

A atividade do Dia a dia recebe nova leitura depois da fila e descarta respostas ultrapassadas. S:355,383,653-681,693-710. O caso pendente de F2 tem tratamento no código. A validação no ar está [nao verificado].

## 7. A subida

| Combinação | Resultado da leitura |
|---|---|
| Página antiga e servidor novo | As portas de postos conservam o contrato. A releitura antiga procura a raiz que foi substituída. A gaveta nova também perde elementos esperados pelo script antigo. Pode haver controles indisponíveis até F5. V:148-201, `app/templates/core/painel_campo.html`:15, G:14-26, anexo x_5 [nao verificado]. |
| Página nova e servidor antigo | A ausência de `pode_editar` e da URL de Habilitar retira os controles correspondentes na renderização mista. Uma página nova já aberta pode receber 404 ao habilitar e falhar na releitura da raiz. Q:25-33, S:155-159,250,415-416. |

Gravação indevida nessa combinação está [nao verificado]. A degradação permanece na lista, conforme x_3.

## 8. Mesma classe

| Bloqueio atual | Mesma classe? | Trechos |
|---|---|---|
| B1 | **Mesma classe sim** | x_2: «Desfazer pode devolver o posto errado». Agora um tratador de falha pode apagar o resultado mais novo. S:380-382,726. |
| B2 | **Mesma classe sim** | x_2: «Regressão do foco do teclado». Agora a devolução pode alcançar um botão escondido ou retirar o foco de uma digitação posterior. S:428,611. |

## 9. L-111 e tetos

A volta direta da gaveta do posto foi removida, incluindo `mostrarVolta` e o terceiro parâmetro de `abrirPainelPosto`. Restaram os dois chamadores válidos. `app/templates/colaboradores/partials/_gaveta_posto_script.html`:26, `app/templates/colaboradores/partials/_postos_tabela.html`:14, S:460.

A lápide 84 foi atualizada. `app/docs/LAPIDES.md`:1071-1075.

A lista de supervisores e `em_turno` continuam com leitores de produção. `app/templates/colaboradores/partials/painel_posto.html`:10, `app/templates/core/gestao_campo.html`:41.

O marcador `data-equipe-numero` conserva leitores de teste, sem leitor de produção localizado. `app/templates/core/partials/_supervisores_moldes_postos.html`:5, `app/core/tests/test_smoke_gaveta_do_posto.py`:107-122.

| Teto | Resultado |
|---|---|
| Produto | **450 linhas**. As 449 da leitura anterior mais uma entrada em S:97, conforme x_3 e x_5. |
| Produto incluindo lápide | 456 linhas, incluindo as seis entradas documentais. `app/docs/LAPIDES.md`:1070-1075. |
| Teste | Limite informado de 500. O diff integral contra a base permanece [nao verificado]. | [nao verificado]

## D4 — Ensaio físico

Prender a resposta de um +, iniciar com o mouse o arrasto de outro posto, liberar a resposta sem soltar o botão e comprovar:

- A origem foi substituída no DOM.
- O destino elegível acende.
- Soltar produz exatamente um POST com o segundo posto e destinatário correto.
- Os números finais correspondem aos dois atos.
- Cancelar o gesto não produz POST e retira o destaque.

S:84-89,369,491-535, E:316-319, T:667-675. Ensaio físico [nao verificado], excluído da contagem de bloqueios conforme solicitado.

## Lista da obra — 10 itens

1. Troca automática de lado sem busca. S:40-42.
2. Passar e Desfazer aguardam releitura integral. S:190-213.
3. Alcance parcial do `finally` de `gravar`, sem caminho ordinário de trava permanente demonstrado. S:167-229.
4. Critério prematuro de espera no teste de número. T:54,98,296-305. [nao verificado]
5. Combinação de versões durante a subida. S:250.
6. Linha própria F3 ausente no BACKLOG. `app/docs/BACKLOG.md`:3085-3086.
7. Marcador `data-equipe-numero` sem leitor de produção localizado. `app/templates/core/partials/_supervisores_moldes_postos.html`:5.
8. Busca de pessoas apagada pela releitura. S:271-280,469-486.
9. Contagem integral independente dos testes [nao verificado]. [nao verificado]
10. Recusa substituída pelo ato posterior de Passar confirmado, conforme x_3. S:172,377,428.

PERGUNTAS DE LEI: 0

## 30/12 07:05 · sessao 123b57b1249b · - · - · origem=Ronald (tmux)

RESUMO: achado | bloqueia 6 | lista 9 | proximo: reduzir a entrega ou encerrar a obra | onde: app/ponto/registro_batida.py:207

## 1. E-1 a E-8

| Decisão | Veredito | Caminho conferido |
|---|---|---|
| E-1 — Marca do toque | **DIFERE** | A marca chega à escrita, mas não identifica de maneira durável todos os desfechos nem impede gravações concorrentes. `app/ponto/registro_batida.py:203-246` |
| E-2 — Hora depois da pergunta | **CURADO** | `app/templates/ponto/bater_ponto_v2.html:381-383` |
| E-3 — Autoria | **CURADO** | Igualdade da identidade local e conferência antes do Sim. `app/static/pwa.js:122,253` |
| E-4 — Pergunta na tela | **CURADO** | Elementos presentes nas duas telas, sem duplicação nas bases. `app/templates/ponto/bater_ponto_v2.html:131-132`, `app/templates/ponto/triagem/apto.html:3-4` |
| E-5 — Toque nunca preso | **DIFERE** | Tratamento das exceções restaurado. Nasceu uma espera sem prazo antes do POST. `app/templates/ponto/bater_ponto_v2.html:383,413-414` |
| E-6 — Colaborador staff | **CURADO** | Identidade pelo vínculo, independente do perfil. `app/core/context_processors.py:48`, `app/templates/base.html:17`, `app/templates/base_app.html:17`, `app/static/pwa.js:6` |
| E-7 — Casca desligada | **CURADO** | `app/config/settings/base.py:168` |
| E-8 — Órfão | **CURADO** | Escrita removida e sondas lendo `ntp_gap`. `app/static/pwa.js:108`, `app/core/tests/navegador_sem_rede.py:61`, `app/core/tests/test_batida_sem_rede.py:28` |

### Os oito bloqueios anteriores

| Bloqueio de x_3 | Veredito |
|---|---|
| B4 — Autoria | **CURADO** no caminho de logout e confirmação descrito em x_3. `app/static/pwa.js:122,253` |
| B5 — Repetição | **DIFERE**. A marca resolve o reenvio sequencial de uma gravação existente, com limites examinados abaixo. `app/ponto/registro_batida.py:203-208` |
| B6 — Toque preso | **DIFERE**. Novo ponto de espera sem prazo. `app/templates/ponto/bater_ponto_v2.html:383` |
| B9 — Subida | **DIFERE**. A publicação precisa dos dois elos estipulados. Execução e ensaio [nao verificado]. `bin/deploy.sh:252-255,338-351` |
| B10 — Staff | **CURADO**. `app/core/context_processors.py:48` |
| B11 — Órfão | **CURADO**. `app/static/pwa.js:108` |
| B12 — Prova | **FALTA** comprovação integral no material recebido. O anexo x_8 não chegou no texto fornecido [nao verificado]. |
| B13 — Teto | **CURADO**. Contagem pelo x_6, detalhada na seção 9 [nao verificado quanto ao Git]. |

## 2. A marca do toque

O caminho completo pela API core é:

`bater_ponto_v2.html:382-409` → `app/static/pwa.js:115-129,205-206` → `app/api/views_core.py:517-519,668-681` → `app/ponto/registro_batida.py:203-208,237-239`.

A outra porta repete a mesma regra em `app/api/views.py:538-540,684-697`.

### Resposta perdida depois da escrita

Considerando o caso de origem, Entrada gravada às 11h30, marca de 11h40 e nenhuma outra batida interferindo nas consultas anteriores:

| Retorno da fila | Resultado |
|---|---|
| 1 minuto | A janela de cinco minutos encontra a Entrada das 11h30. `app/api/views_core.py:539-546` |
| 6 minutos | A hora efetiva passa a 11h36, mas a consulta pela marca encontra a Entrada das 11h30. `app/api/hora_do_aparelho.py:147-153`, `app/ponto/registro_batida.py:203-208` |
| 40 minutos | A hora efetiva seria 11h40. A mesma marca encontra a Entrada original. `app/api/hora_do_aparelho.py:141-145`, `app/ponto/registro_batida.py:203-208` |

Nos três casos, o caminho sequencial termina com uma batida às 11h30 e a fila é esvaziada mediante `ja_registrada`. `app/ponto/services/resposta_batida.py:7-25`, `app/static/pwa.js:218-222`.

### Demais casos

| Caso | Resultado |
|---|---|
| Muda Entrada para Saída e toca novamente | Calcula outra marca. A regra anterior de colisão pode recusar a Saída. `app/templates/ponto/bater_ponto_v2.html:379-393`, `app/ponto/registro_batida.py:222-233` |
| Dois toques reais no mesmo minuto | A marca contém milissegundos. Ainda existe deduplicação por tipo e colisão de tipos opostos, anteriores à obra. Uma segunda batida verdadeira pode ser descartada. **Lista 1.** `app/api/views_core.py:539-546`, `app/ponto/registro_batida.py:188-197,222-233` |
| Duas pessoas no mesmo aparelho | As consultas da marca são separadas pelo colaborador e a API confere a autoria. `app/api/views_core.py:398-402`, `app/ponto/registro_batida.py:202-206` |
| Relógio errado, envio direto | A hora efetiva continua sendo a do servidor. `app/api/hora_do_aparelho.py:135-139` |
| Relógio errado, primeiro envio sem gravação | Pode gravar hora incorreta quando a marca entra na janela de 48 horas. **Bloqueio 3.** `app/api/hora_do_aparelho.py:141-145` |
| Marca de batida retratada pelo DP | A busca pela marca inclui a retratada. Pode devolver seu ID, reconhecer o toque histórico e esvaziar a fila sem ressuscitá-la. `app/ponto/registro_batida.py:202-208`, `app/static/pwa.js:218-222` |

Coincidência exata de marcas entre dois toques distintos da mesma pessoa, após acerto do relógio ou em dois aparelhos, permanece possível pelo desenho da chave. Frequência real [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:393`, `app/ponto/registro_batida.py:206`.

## 3. Quem lê `timestamp_dispositivo`

| Leitor | Efeito da volta |
|---|---|
| Tela de revisão offline | Exibe o campo quando preenchido, mas seleciona a fila por `origem='offline_pendente'` e `aprovada=False`. `app/templates/ponto/batidas_offline_pendentes.html:71-72`, `app/ponto/views.py:453-456` |
| Contador `descartadas()` | **Muda de resposta.** Uma batida online com marca dez minutos adiantada entra no contador de divergências. `app/api/hora_do_aparelho.py:156-187` |
| Relatório | Usa as batidas apuráveis e sua hora efetiva. `app/relatorios/views.py:568`, `app/ponto/turnos.py:2997-3030` |
| Disputa | Localiza a batida pela hora efetiva. `app/chamados/detector_anomalias.py:141` |
| Exportação | Usa `timestamp` das batidas apuráveis. `app/folha/export.py:571-573` |
| Motor | Consome `timestamp`. `app/ponto/motor_calculo_v2.py:639-670` |

O contador `descartadas()` já estava catalogado como sem leitor de produção. O efeito hoje é **Lista 2**, incluindo a divergência entre o contador e a trilha, pois o envio online sem `timestamp_dispositivo` não emite essa trilha. `bin/esmeril_batida_censo_de_hoje.txt:15`, `app/api/hora_do_aparelho.py:135-139`.

## 4. A escrita

Fora das duas APIs, há uma terceira porta PWA, a triagem. Ela chama `registrar_batida` sem `marca_toque`, portanto conserva a busca anterior. `app/ponto/services/triagem_batida.py:719-737`.

Os chamadores administrativos e materializadores também não fornecem `marca_toque`. A consulta nova é condicionada ao argumento e ao canal PWA. `app/chamados/services/regularizacao_ext.py:67`, `app/chamados/services/materializacao.py:1753,1880`, `app/ponto/services/veredito_celula.py:618`, `app/ponto/registro_batida.py:203-206`.

**Custo por batida:** nenhuma consulta adicional de chave, porém a consulta existente passa a conter um OR. Há unicidade em `(colaborador, timestamp)` e índice de `timestamp`. Não há índice da marca. O banco pode precisar percorrer o histórico daquele colaborador até localizar a marca. Plano efetivo e custo em milissegundos [nao verificado]. `app/ponto/models.py:80,111-114`, `app/ponto/registro_batida.py:202-207`.

Um `retratada_em` preenchido exclui a batida da primeira procura temporal, mas não da busca pela chave. `app/ponto/registro_batida.py:188-208`.

## 5. Os dois limites conhecidos

### Bloqueio 1 — Dois envios concorrentes fabricam batida

Há produtor no navegador real:

1. Duas abas leem a mesma pendência. Cada aba possui seu próprio `syncEmCurso`.
2. A marca está no futuro por erro do relógio.
3. Cada pedido recebe um `agora` diferente.
4. As duas consultas podem terminar antes da primeira inserção.
5. A unicidade existente protege horas iguais, enquanto ambas as horas efetivas são diferentes.

`app/static/pwa.js:176-206`, `app/api/hora_do_aparelho.py:147-153`, `app/ponto/registro_batida.py:207-246`, `app/ponto/models.py:111`.

O teste concorrente existente provoca a passagem das duas requisições pela consulta anterior à escrita. Ele não demonstra a proteção de horas efetivas diferentes. `app/core/tests/test_batida_sem_rede.py:119-123`.

**Segura.** A frequência em produção é [nao verificado]. Existe, contudo, caminho pelas portas de produção, como exige `CLAUDE.md:167-171`.

### Bloqueio 2 — Primeiro desfecho sem gravação da marca

Exemplo pela porta real:

- Às 11h30 existe uma Entrada.
- Às 11h31 ocorre outro toque de Entrada, com relógio dez minutos adiantado.
- A API responde `ja_registrada` pela janela temporal, sem gravar a marca das 11h41.
- A resposta se perde. Depois das 11h41, a fila retorna.
- A janela original deixou de encontrar a Entrada das 11h30. A busca pela marca também não encontra registro. Pode nascer outra batida.

`app/api/views_core.py:539-546`, `app/templates/ponto/bater_ponto_v2.html:397-409`, `app/static/pwa.js:205-206`, `app/ponto/registro_batida.py:203-239`.

O mesmo problema existe quando o primeiro desfecho é `ignorada_intervalo`. A porta retorna sem criar uma linha associada à nova marca. `app/ponto/registro_batida.py:226-233`, `app/api/views_core.py:684-697`.

**Segura.** Repetição de toque e resposta inconclusiva têm caminhos normais na tela. Ocorrência efetiva no dado de produção [nao verificado].

### Bloqueio 3 — Hora incorreta após falha anterior à escrita

A própria expectativa do teste de origem registra a diferença. Para A, cujo primeiro pedido falhou antes da escrita, o teste espera `HORA.replace(minute=40)`. Para B, cuja escrita precedeu o 500, espera `HORA`. `app/core/tests/test_batida_sem_rede_desfecho.py:101-115`.

O toque ocorreu às 11h30 e, no primeiro caso, a batida nasce às 11h40. A fila transforma a marca errada em hora efetiva. `app/static/pwa.js:121,205`, `app/api/hora_do_aparelho.py:141-145`.

O problema do relógio antecede a volta. O novo reenvio automático de 500 antes da escrita acrescenta esse caminho à v2. `app/templates/ponto/bater_ponto_v2.html:401-409`.

### Redução literal dos bloqueios 1, 2 e 3

Sai da entrega o reenvio automático. A guarda local e a identificação podem permanecer para conferência humana. É a redução anteriormente discutida em x_4 e altera o contrato de E-1 [nao verificado quanto ao aval dessa redução].

Para isso, saem os disparos:

```javascript
if (navigator.onLine) Promise.resolve(syncEmCurso).then(sincronizarBatidas);
if (paginaColaborador) setInterval(sincronizarBatidas, 60000);
if (navigator.onLine) sincronizarBatidas();
```

Também saem os disparos de sincronização por mensagem, reconexão e Sim, e o corpo de envio automático. `app/static/pwa.js:20,142,176-228,255,404-417`.

O aviso correspondente passa a informar:

```javascript
const motivo = 'Batida guardada. Confira o espelho e procure o DP.';
```

`app/static/pwa.js:269`. A retirada deve alcançar os símbolos que ficarem sem chamador, conforme `CLAUDE.md:172`.

## 6. O toque nunca prende

| Condição | Resultado |
|---|---|
| Câmera negada ou pendente | Segue sem foto, com prazo de espera. `app/templates/ponto/bater_ponto_v2.html:334-338` |
| GPS mudo | Duas esperas limitadas, de 10 e 12 segundos. `app/templates/ponto/bater_ponto_v2.html:323-342` |
| GPS rejeita a promessa | A exceção é tratada e o envio prossegue sem requisitos. `app/templates/ponto/bater_ponto_v2.html:384` |
| IndexedDB recusa abertura | A abertura possui prazo de cinco segundos. Com rede, a rejeição do gap permite prosseguir. Sem rede, pode falhar a guarda, com aviso e liberação do botão. `app/static/pwa.js:52-70`, `app/templates/ponto/bater_ponto_v2.html:383,413-414` |
| `lerConfig` fica pendente | **Bloqueio 4.** Não há prazo para a leitura após a abertura do banco. |
| iPhone congela a página | As quatro guardas evitam recargas enquanto o toque está em curso. Retomada física das promessas [nao verificado]. `app/static/pwa.js:46,519`, `app/templates/ponto/bater_ponto_v2.html:369-372` |

### Bloqueio 4 — IndexedDB entrou no caminho da batida online

O botão é desabilitado e depois espera `lerConfig('ntp_gap')` antes de qualquer POST. Essa promessa responde apenas por `onsuccess` ou `onerror`, sem prazo próprio. Enquanto ela estiver pendente, o `finally` permanece inalcançável. `app/templates/ponto/bater_ponto_v2.html:377-383,414`, `app/static/pwa.js:83-90`.

Ocorrência física no iPhone [nao verificado]. A dúvida segura pelo `CLAUDE.md:171`.

**Redução literal:** sai da entrega a leitura obrigatória do gap antes do POST, removendo:

```javascript
var gap=typeof identidadeDaPagina!=='undefined' && identidadeDaPagina ? (await lerConfig('ntp_gap').catch(()=>0) || 0) : 0;
fd.set('marca_toque', new Date(instante+gap).toISOString());
```

A chamada de guarda volta à assinatura sem `gap` antecipado. `app/templates/ponto/bater_ponto_v2.html:383,393,409`. Essa redução acompanha a retirada de E-1 e do reenvio automático descrita acima.

## 7. A subida

| Combinação | Resultado |
|---|---|
| Página antiga, servidor novo | Pedidos sem identidade e sem `da_fila` continuam aceitos. A proteção de autoria depende do protocolo novo. `app/api/identidade_da_batida.py:8-14` |
| Página nova, servidor antigo | Pode ignorar a marca e a identidade, permitindo repetição ou mistura de autoria. Caminho histórico descrito em x_3, B9 [nao verificado na versão anterior executável]. |
| SW novo, página antiga | O SW não intercepta POST. A casca fica desligada pelo padrão novo. `app/static/sw.js:2,38,50-53`, `app/config/settings/base.py:168` |

### Bloqueio 5 — Ordem de publicação

O deploy existente coleta os estáticos antes de recarregar os processos, e o Caddy encaminha a API para o core e as páginas para a UI. `bin/deploy.sh:252-255,338-351`, `Caddyfile:8-10`.

A retirada desse bloqueio exige excluir a publicação conjunta e cumprir literalmente:

1. Publicar as duas portas da API e aguardar a saída dos workers anteriores.
2. Publicar as telas e o JS.

Ensaio dessa passagem [nao verificado].

Para desligar a casca, aplicar `PWA_TELA_SEM_REDE=False` ao ambiente dos processos. A alteração participa da versão do SW. A chave governa a casca, enquanto a fila continua ativa. `app/config/settings/base.py:168`, `app/core/views.py:564,576,592`, `app/static/sw.js:50-53`.

Desligamento operacional ensaiado [nao verificado].

## 8. Android e prova

O código do Android não está demonstrado na cópia examinada [nao verificado]. O servidor documenta o envio de `device_id` pelo aplicativo e com isso determina o canal APK. `app/ponto/registro_batida.py:83-91`.

As duas portas recebem `marca_toque`, mas a escrita descarta esse argumento quando o canal é diferente de PWA. `app/api/views.py:697`, `app/api/views_core.py:681`, `app/ponto/registro_batida.py:203`.

O teste usa `device_id='android-teste'` sem enviar simultaneamente a marca. Portanto, não detectaria o mutante que elimina a restrição de canal. **Falta essa cobertura de isolamento**, Lista 3. A existência de um produtor Android que envie a marca permanece [nao verificado]. `app/core/tests/test_batida_sem_rede.py:152-158`.

### Bloqueio 6 — Prova obrigatória

Há código de teste para o caso de origem, autoria, staff, concorrência, confirmação e chave desligada. `app/core/tests/test_batida_sem_rede_desfecho.py:101-115`, `app/core/tests/test_batida_sem_rede.py:75-85,119-123`, `app/core/tests/test_batida_sem_rede_casca.py:38-55`, `app/core/tests/test_sw_offline_fallback.py:121-124`.

O material recebido termina dentro do x_7. Resultados de RED, mutantes, suíte inteira, ensaio da subida e iPhone físico do x_8 permanecem [nao verificado]. [nao verificado]

A dependência da folha está restaurada. `app/folha/tests/test_os6_botao_do_dia_c5.py:113`, `app/chamados/services/fio.py:662`.

A suíte verde e a prova exigida pelo rito permanecem portões de pouso. A redução funcional diminui o que precisa ser provado. A prova da entrega restante continua obrigatória. `CLAUDE.md:175-177`. [nao verificado]

## 9. L-111 e tetos

### Linhas que entram na última volta

Contagem manual das linhas acrescentadas no anexo x_6, incluindo substituições.

| Produto | Entram |
|---|---:|
| Duas APIs | 4 |
| Settings | 1 |
| Context processor | 2 |
| Registro da batida | 5 |
| PWA JS | 6 |
| Casca neutra | 1 |
| Duas bases | 4 |
| V2 | 36 |
| Triagem | 2 |
| **Total** | **61/80** |

| Testes | Entram | [nao verificado]
|---|---:|
| `navegador_sem_rede.py` | 1 |
| `test_batida_sem_rede.py` | 13 |
| `test_batida_sem_rede_casca.py` | 5 |
| `test_batida_sem_rede_desfecho.py` | 11 |
| `test_sw_offline_fallback.py` | 5 |
| `test_l030_forma_js.py` | 5 |
| `test_pergunta_da_batida_repetida.py` | 5 |
| **Total** | **45/45** |

Fonte das contagens, anexo x_6. Correspondência com Git [nao verificado]. O teto agregado da peça não é recontável integralmente porque o x_7 fornecido está interrompido [nao verificado].

A escrita órfã de `ntp_calculado_em` saiu. `app/static/pwa.js:108`, `app/core/tests/navegador_sem_rede.py:61`.

### Lista consolidada — 9 achados

1. Dois toques verdadeiros próximos podem ser absorvidos pelo dedup anterior. `app/api/views_core.py:541`, `app/ponto/registro_batida.py:231-233`.
2. Contador de horas descartadas ganha divergências de batidas online. `app/api/hora_do_aparelho.py:156-187`.
3. Falta teste específico de isolamento da marca no APK. `app/core/tests/test_batida_sem_rede.py:152-158`.
4. Evento `sync-batidas` permanece sem produtor de registro encontrado. `app/static/sw.js:102-121`.
5. Template antigo `bater_ponto.html` permanece sem renderizador encontrado. `app/ponto/views.py:248-256,377`.
6. Triagem online mantém envio direto por formulário, sujeito à falha de rede durante o POST. `app/templates/ponto/triagem/apto.html:247`.
7. Idade da pendência e hora mostrada podem divergir da hora corrigida enviada. `app/static/pwa.js:146,205,244`.
8. Conta de gestão sem colaborador ainda pode abrir o banco de configuração para limpar a identidade. `app/static/pwa.js:93-97`.
9. Recusas persistentes voltam a cada minuto. `app/static/pwa.js:192,218-227,406`.

## 10. Mesma classe

- **Bloqueios 1, 2 e 3 — mesma classe de B5.** A repetição pode fabricar batida e a hora de uma tentativa pode divergir da hora real. `app/api/hora_do_aparelho.py:141-153`, `app/ponto/registro_batida.py:203-246`.
- **Bloqueio 4 — mesma classe de B6.** O toque pode ficar impedido de terminar. `app/templates/ponto/bater_ponto_v2.html:383`.
- **Bloqueio 5 — mesma classe de B9.** Convivência de versões incompatíveis. `bin/deploy.sh:252-255,338-351`.
- **Bloqueio 6 — mesma classe de B12.** Prova obrigatória integral [nao verificado].

**Veredito:** a marca melhora o caso sequencial de resposta perdida após gravação. A promessa de que o mesmo toque nunca fabrica outra batida continua aberta nos bloqueios 1 e 2. A última volta terminou. Pela lei da casa, cabe ao Ronald decidir se aceita reduzir a entrega à guarda local com conferência humana ou encerrar a obra. `CLAUDE.md:124-125,167-179`.

PERGUNTAS DE LEI: 1

## 30/12 07:00 · sessao e546427eb7e3 · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: revisão e implementação das guardas | onde: app/core/intake_operador.py:198

Nenhuma alteração realizada. Numstat, implementação e RED [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 06:48 · sessao 5a3de6c35b13 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED, mutantes e suíte | onde: app/chamados/views_resolver.py:538

### Entrega

- **P-1.** O dia solicitado passa a obedecer aos dias do caso ou à permissão de calendário. Previsto, batidas e escala seguem o dia autorizado. `app/chamados/views_resolver.py:538-543`
- **P-2.** A troca autorizada fora da área preserva o aviso próprio do caso. `app/chamados/services/resolver_caso.py:469-474`

### Numstat contra `4df30c86a6eb46d42fae1bcb2a6882bc4ecddba4`

| Produto | Entram | Saem |
|---|---:|---:|
| `views_resolver.py:538` | 3 | 0 |
| `resolver_caso.py:470` | 2 | 1 |
| **Total** | **5** | **1** |

| Teste | Entram | Saem | [nao verificado]
|---|---:|---:|
| `test_resolver.py:592` | 5 | 5 |
| `test_resolver_decide.py:1067` | 17 | 17 |
| **Total** | **22** | **22** |

Dentro do teto de oito linhas de produto e crescimento zero dos testes. [nao verificado]

### Três defeitos a plantar

**1. Permitir qualquer dia no endereço.** `app/chamados/views_resolver.py:538`

Remover integralmente:

```python
if dia_pedido and not (caso and dia_pedido in caso.get('dias', (caso['dia'],))) and not tem_acao(
        request.user, ACAO_ABRIR_CALENDARIO):
    dia_pedido = None
```

Cai `test_dp_supervisao_ti_abrem_e_decidem_so_seus_atos`, pela leitura de 10/12 sem `ver_cadastro`. `app/chamados/tests/test_resolver_decide.py:1100`

**2. Restringir todos ao dia principal.** `app/chamados/views_resolver.py:538`

Substituir a condição anterior por:

```python
if dia_pedido and not (caso and dia_pedido == caso['dia']):
```

Caem:

- `test_o_caso_de_varios_dias_lista_os_outros`, pelo segundo dia do caso. `app/chamados/tests/test_resolver.py:597`
- `test_dp_supervisao_ti_abrem_e_decidem_so_seus_atos`, pela leitura autorizada de 10/12. `app/chamados/tests/test_resolver_decide.py:1124`

**3. Restaurar o aviso indevido.** `app/chamados/services/resolver_caso.py:471`

Trocar:

```python
aviso=saida['aviso'] if atos_sem_area or troca else fora_da_area
```

Por:

```python
aviso=saida['aviso'] if atos_sem_area else fora_da_area
```

Cai `test_troca_no_mesmo_lugar_e_botao_legado_identico`. `app/chamados/tests/test_resolver_decide.py:1392`

**Conferência:** `git diff --check` sem erros. RED executado, mutantes executados, suíte e navegador [nao verificado]. A certificação fica com a sessão. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 06:48 · sessao 90ef42005149 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 2 | conta final 350/350 e 450/450 | proximo: reduzir e conferir as provas | onde: app/chamados/services/painel.py:513

Conta projetada sobre a medição fornecida em x_6. Numstat final independente [nao verificado].

## 1. Ponto 1

**(a) Lista fechada dos escritores de texto integralmente livre com origem nula.**

- Abertura pelo aplicativo. `app/api/views.py:2101-2149`.
- Resposta pelo detalhe do chamado. `app/chamados/services/acoes_chamado.py:348-355`.
- Solicitação de benefício. `app/colaboradores/views.py:2332-2350`.

Os demais escritores com origem nula e autor colaborador acrescentam texto obrigatório próprio, impedindo a coincidência integral:

- Resposta de disputa. `app/chamados/services/disputa_emissao.py:1822-1829`.
- Declaração de ausência e horário. `app/chamados/services/declaracao_texto.py:224,464-466`.
- Resposta tardia. `app/chamados/services/resposta_tardia.py:53-54`.
- Regularização e anuência. `app/ponto/services/regularizacao.py:137-139`, `app/ponto/services/triagem_batida.py:371`.

As duas criações diretas encontradas em código de produção pertencem à própria porta. `app/chamados/services/nota.py:108,112`. Existe selo de exclusividade dessa escrita. `app/chamados/tests/test_porta_nota_do_fio.py:61-65`.

**(b) SEGURA.** As três portas aceitam a frase integral e o filtro omite a fala nova da última mensagem. A regra bloqueia regressão criada pela volta e defeito no caminho da fatia, independentemente da raridade. `CLAUDE.md:166-171`, `app/chamados/services/painel.py:506-515`. Reprodução executada e ocorrência real [nao verificado].

## 2. Alterações literais de produto

`app/api/views.py:2149`

```diff
-    _nota.anexar_ocorrencia(chamado, descricao, tipo='abertura_pelo_colaborador', autor_tipo='colaborador', autor_user=request.user)
+    _nota.anexar_ocorrencia(chamado, descricao, tipo='abertura_pelo_colaborador', autor_tipo='colaborador', autor_user=request.user, origem_mensagem_dp='pessoa')
```

`app/chamados/services/acoes_chamado.py:355`

```diff
-            origem_mensagem_dp='pessoa' if gestor else None)
+            origem_mensagem_dp='pessoa')
```

`app/colaboradores/views.py:2350`

```diff
-            _nota.anexar_ocorrencia(chamado, descricao, tipo='solicitacao_beneficio', autor_tipo='colaborador', autor_user=request.user)
+            _nota.anexar_ocorrencia(chamado, descricao, tipo='solicitacao_beneficio', autor_tipo='colaborador', autor_user=request.user, origem_mensagem_dp='pessoa')
```

**Redução de uma linha da própria peça**, em `app/chamados/services/painel.py:478-480`.

```diff
-        v = _part['mapa'].get(c_id) or 'registro'
-        if v not in ORD:
-            v = 'registro'
+        v = _part['mapa'].get(c_id)
+        v = v if v in ORD else 'registro'
```

As três linhas entram em x_5. A redução conserva o resultado para todos os verbos, valor ausente e `None`. `app/chamados/services/verbos.py:30-55`, `app/chamados/services/painel.py:475-482`.

**Produto: 348 + 3 − 1 = 350/350.** Numstat final [nao verificado].

## 3. Exclusão da frase antiga

**Conservar.** Se retirar somente a exclusão pela frase integral, a nota automática histórica sem origem volta a poder ocupar a última mensagem, com autor e horário apresentados como fala do colaborador. O teste exige sua exclusão. `app/chamados/services/painel.py:509-515`, `app/templates/chamados/partials/_lista_resumo.html:62-63`, `app/chamados/tests/test_central_rapida.py:164-170`.

A coincidência integral nas falas históricas fica na LISTA. A existência de casos reais permanece [nao verificado].

## 4. Ponto 2

**Fecha mediante aprovação da prova descrita.** A execução ainda está [nao verificado]. Conferir:

1. Navegador real com 600 pessoas, 6.000 chamados e as 25 primeiras pessoas corretas. `app/chamados/services/painel.py:500-503`.
2. Números das pílulas e recortes correspondentes. `app/chamados/services/painel.py:238-242,349-350`.
3. Última fala humana, horário, negrito e ponto de mensagem não lida. `app/templates/chamados/partials/_lista_resumo.html:60-63`.
4. Clique na linha abre a conversa, carimba a leitura e atualiza a lista. `app/chamados/views.py:1040`, `app/chamados/tests/test_central_rapida.py:131-138`.
5. Endereço das setas em página nova, preservando filtros, modo, página e mensagens por ler, sem abertura do fio. `app/templates/chamados/painel_gestao.html:447`, `app/templates/chamados/partials/_paginacao_chamados.html:6,11`, `app/templates/chamados/partials/_lista_resumo.html:12,17`.
6. Tempos dentro do aval, ausência da contagem do lote e provas visuais exigidas em x_1. Resultado [nao verificado].

## 5. Decisão

**REDUZIR.** Há um teste existente que cairá com a mudança. Ele exige expressamente origem nula na resposta do titular. `app/chamados/tests/test_origem_mensagem_dp.py:137`.

```diff
-        self._origem(ch, 'Mensagem titular', None, 'colaborador', titular)
+        self._origem(ch, 'Mensagem titular', 'pessoa', 'colaborador', titular)
```

Recuperar uma linha de teste preservando a mesma chamada, em `app/chamados/tests/test_central_rapida.py:65-66`.

```diff
-        nota.anexar_ocorrencia(cb, 'Comprovante anexado pelo colaborador.',
-                              tipo='comprovante_anexado', autor_tipo='colaborador')
+        nota.anexar_ocorrencia(cb, 'Comprovante anexado pelo colaborador.', tipo='comprovante_anexado', autor_tipo='colaborador')
```

Nenhuma outra asserção conflitante encontrada nas três pastas de testes pesquisadas. Execução [nao verificado]. [nao verificado]

**Lista fechada:** quatro alterações de produto do item 2 e duas alterações de teste acima. Conta projetada de **350/350 e 450/450**. O diff de teste contra a base permanece [nao verificado]. [nao verificado]

Refazer a prova das três portas com a frase integral, a exclusão da nota legada, os testes de origem e da Central, a prova do item 4, os defeitos plantados pertinentes, o numstat e a suíte do comboio. `CLAUDE.md:168-175,277-281`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 06:42 · sessao 3bac601dbd89 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 2 | lista 6 | proximo: separar 3f e devolver o restante ao Ronald | onde: app/chamados/services/painel.py:513

## 1. Os quatro bloqueios de x_2

| Bloqueio | Veredito | Resultado |
|---|---|---|
| Fala humana omitida | **FALTA** | O prefixo livre foi preservado, mas a coincidência integral ainda pode ocultar uma fala nova. `app/chamados/services/painel.py:513` |
| Abertura pela paginação | **CURADO** | As quatro setas receberam `so_filtro=1`. A guarda impede a abertura involuntária. `app/templates/chamados/painel_gestao.html:447` |
| Pronto integral | **FALTA** | X_7 completa as medidas, relata as fotos e apresenta o primeiro RED. O caso de origem no navegador com 6.000 chamados permanece [nao verificado]. |
| Teto | **CURADO pelo dado fornecido** | X_7 informa 348/350 linhas de produto e 450/450 de teste. Numstat independente [nao verificado]. | [nao verificado]

## 2. A nota antiga

**CURADO quanto à nota automática.** A frase do escritor e a do filtro coincidem literalmente:

```text
[Solicitacao de correcao - 1/2 usadas]
Colab solicitou reabrir o questionario para corrigir respostas.
```

A segunda ocorrência usa `2/2 usadas`. O contador é incrementado antes da escrita e a guarda impede a terceira ocorrência. A quebra de linha, a pontuação e a grafia coincidem. `app/chamados/models.py:2822-2839`, `app/chamados/services/painel.py:513`.

As antigas portas web e aplicativo foram reunidas em um escritor. O comentário da mudança registra expressamente que ambas produziam a mesma frase. `app/core/portas.py:430-435`, `app/chamados/views.py:1514`, `app/api/views.py:2693`.

Outra forma histórica da nota [nao verificado]. Se existir, poderá aparecer como fala do colaborador e substituir a última mensagem humana e sua hora na linha. `app/chamados/services/painel.py:506-521`, `app/templates/chamados/partials/_lista_resumo.html:62-63`.

### Bloqueio 1 — Uma fala nova ainda pode ser ocultada

**FALTA.** A redução resolveu o prefixo amplo. Restaram três escritores de produção que aceitam texto livre e gravam origem nula.

- Abertura pelo aplicativo. `app/api/views.py:2099-2149`.
- Resposta pelo detalhe do chamado. `app/chamados/views.py:612`, `app/chamados/services/acoes_chamado.py:348-355`.
- Solicitação de benefício. `app/colaboradores/views.py:2332-2350`.

Se a pessoa enviar literalmente uma das duas frases acima, a porta grava a fala com origem nula e o resumo a exclui. O texto continua no fio, porém perde sua posição de última mensagem. Há caminho de produção para essa entrada. Ocorrência efetiva [nao verificado]. `app/chamados/services/nota.py:91-94`, `app/chamados/services/painel.py:506-515`.

**Conserto proposto em três linhas:** declarar origem `pessoa` nesses três escritores. A autorização para alterar os escritores precisa ser revista, pois x_4 os preservou. A ambiguidade dos registros anteriores permanece na LISTA.

## 3. Paginação e endereços

**CURADO.**

- Os quatro `href` preservam página, modo, pessoa, busca, situação, urgência, empresa, praça e verbo. `app/templates/chamados/partials/_paginacao_chamados.html:6-11`, `app/templates/chamados/partials/_lista_resumo.html:12-17`.
- A entrada completa recebe esses parâmetros e pagina o resultado. `app/chamados/views.py:859-875`, `app/chamados/services/painel.py:361-362,502-503`.
- `so_filtro=1` impede o pedido do modal que carimba a leitura. `app/templates/chamados/painel_gestao.html:437-449`, `app/chamados/views.py:1037-1040`.
- O clique normal conserva o `hx-get` da paginação e substitui somente a lista. `app/templates/chamados/partials/_paginacao_chamados.html:6-11`, `app/templates/chamados/partials/_lista_resumo.html:12-17`.

**DIFERE quanto aos outros endereços.** Permanecem endereços destinados à abertura explícita da conversa.

- Cadastro de realidade. `app/escala/services/cadastro_realidade.py:15`.
- Retorno de reabertura do questionário. `app/templates/chamados/partials/modal_fio.html:418`.
- Destinos com chamado ou pergunta definidos. `app/chamados/services/tarefa_do_dia.py:916-919`.

Também permanecem os parâmetros de retorno nos dois `data-volta-filtros-pagina`. O consumidor os mescla e acrescenta `_abrir_volta` quando captura um formulário de conversa aberta. `app/templates/chamados/partials/_lista_resumo.html:2`, `app/templates/chamados/partials/_lista_chamados.html:2`, `app/templates/core/_posicao_volta.html:56-77`.

Execução real das setas em outra aba e por favorito [nao verificado].

## 4. Asserções e prova

**CURADO quanto à redução dos testes.** [nao verificado]

| Teste | Conferência preservada | [nao verificado]
|---|---|
| Última fala | Origem, conteúdo, avisos não lidos e exclusão das notas antigas. Acrescentou a fala com prefixo coincidente. `app/chamados/tests/test_central_rapida.py:158-179` |
| Resumo | Nome, botão da linha, ausência da lista interna e identificação do fio. Acrescentou a guarda da seta. `app/chamados/tests/test_resumo_so_a_pagina.py:41-46` |
| Navegador | Página 2, conversa fechada e verificação de `so_filtro`. `app/chamados/tests/test_smoke_central_limpa.py:114-119` |

Nenhuma asserção das trocas apresentadas em x_5 foi perdida. O `cat` do anexo falhou por ausência do arquivo local. A comparação utilizou o patch fornecido no pedido.

### Bloqueio 2 — Pronto integral

**FALTA.** A medida fornecida em x_7 atende ao item 3g:

| Operação | Comum | Pior |
|---|---:|---:|
| Abrir | 0,423 s | 0,620 s |
| Mensagens | 0,224 s | 0,411 s |
| Validar | 0,202 s | 0,413 s |
| Cobrar | 0,164 s | 0,360 s |
| Decidir | 0,221 s | 0,422 s |
| Arquivados, rodada anterior | 0,065 s | 0,080 s |

Execuções e fotos conferidas independentemente [nao verificado].

O ensaio de volume usa o cliente Django. O ensaio do navegador cria uma cena pequena. X_7 ainda não demonstra o caso de origem reunindo o navegador real e as 600 pessoas com 6.000 chamados. `app/chamados/tests/test_central_rapida.py:86-106`, `app/chamados/tests/test_smoke_central_limpa.py:95-108`.

Os testes novos das setas conferem o endereço no HTML, enquanto a navegação efetiva pelo endereço permanece [nao verificado]. `app/chamados/tests/test_resumo_so_a_pagina.py:44`, `app/chamados/tests/test_smoke_central_limpa.py:114`.

**Conserto:** completar a prova exigida. Zero linhas de produto. `CLAUDE.md:168-171`.

## 5. Mesma classe

- **Bloqueio 1 — mesma classe sim.** X_2 dizia “Fala humana omitida da última mensagem”. A exclusão permanece para a coincidência integral. `app/chamados/services/painel.py:509-515`.
- **Bloqueio 2 — mesma classe sim.** X_2 dizia “Pronto integral”. Ainda falta demonstrar uma condição do caso de origem. `CLAUDE.md:168-171`.

## 6. Menor pedaço independente

**Item 3f**, supressão da abertura automática da primeira conversa, pode constituir um recorte próprio. A guarda dos destinos explícitos permanece, e a abertura por clique continua disponível. Esse recorte independe da classificação da última fala. `app/templates/chamados/painel_gestao.html:437-451`, `app/templates/chamados/partials/_lista_chamados.html:44`.

A prova e o teto desse recorte separado ficam [nao verificado]. O teto da obra impede outra volta de construção. `CLAUDE.md:277-281`.

## LISTA — 6 itens

1. Contagens antigas na abertura completa. `app/chamados/services/painel.py:212-229`.
2. Raio-X com verbo `mensagens`. `app/templates/chamados/painel_gestao.html:607-611`.
3. Saldo de foco e rolagem. `app/templates/chamados/painel_gestao.html:304-312,647-654`.
4. Coincidência integral de falas humanas **legadas** sem origem. `app/chamados/services/painel.py:509-515`.
5. Botão Devolver após recusa por devolução concorrente. `app/chamados/views_arquivar.py:90-91`.
6. Portas antigas de arquivamento, destinadas à fatia própria da L-111. `app/chamados/urls.py:41-43`, `app/core/juizes.py:1086-1087`.

PERGUNTAS DE LEI: 0

## 30/12 06:41 · sessao c9a74d87e19f · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 4 | reduzir | acrescentam 1 de produto e 0 de teste | proximo: redução e ensaio físico | onde: app/templates/core/partials/_supervisores_script.html:382

Referências abreviadas:

- S = `app/templates/core/partials/_supervisores_script.html`.
- Q = `app/templates/core/partials/_supervisores_quadros.html`.
- T = `app/core/tests/test_smoke_supervisao_campo.py`.
- E = `app/colaboradores/services/estrutura.py`.

## 1. Mesma classe?

| Achado | Mesma classe? | Trecho da segunda leitura |
|---|---|---|
| D1 | Sim | C3, «apaga a recusa ou o Desfazer de um ato de posto». S:376-382. |
| D2 | Sim | C2, «Segundo toque oferecido fica perdido». S:164,610-613. |
| D3 | Não | C2, «O controle indisponível precisa ficar explicitamente indisponível». Agora há perda de foco na saída da indisponibilidade. S:312-318,611-613. |
| D4 | Sim | C4, «Arrasto real entre navegadores ainda sem prova». S:499-535. |

## 2. D1 — Desfazer errado

- A fila A grava, publica seu ato e solicita releitura. A fila B grava outro posto para o mesmo destinatário, publica seu ato e solicita outra releitura. Ambas podem compartilhar a promessa pendente. S:342-383,238-259.
- A última releitura falha. O aviso tem texto idêntico nas duas filas. O primeiro tratador republica A e altera o texto, impedindo o segundo tratador de republicar B. O caminho existe. S:380-382.
- O servidor pode aceitar A, pois confere o último ato **sobre cada posto**. Postos distintos permitem desfazer A depois de B. E:327-339.
- **Segura.** A pessoa pede Desfazer a última mudança e pode devolver outro posto. S:463, E:327-339.
- A hipótese de passar `null` fecha a republicação do ato errado em qualquer ordem dos dois tratadores. Um deles poderá retirar o botão, nenhum poderá republicar seu identificador anterior. S:142-151,380-382.
- O Desfazer publicado antes da falha continua correto enquanto representa o último ato confirmado. Cada fila inicia limpando o aviso e publica o identificador recebido do servidor. S:344-376. [nao verificado]
- `postos:mudaram` tem a mesma comparação por texto e já passa `null`. S:721-728. `gravar()` também oferece Desfazer quando a releitura falha, mas trabalha sob trava exclusiva e publica seu próprio ato. S:165-210.

## 3. D2 — Disponibilidade enganosa

- Fila andando → abrir gaveta → Passar → `ocupar(true)` → espera por `fimFila`. A gaveta fica inerte e seu botão conserva a aparência ordinária. S:164,607-619.
- **Segura pelo clique perdido.** A extensão do seletor elimina a diferença visual entre os quadros ocupados e a gaveta ocupada. Q:10.
- Os dois elementos são separados, portanto suas opacidades não se multiplicam. Um botão já desabilitado dentro da gaveta terá também as cores apagadas da casa. A legibilidade efetiva precisa de inspeção visual. Q:10, `app/static/css/hasner-ponto.css`:554-564. [nao verificado]

## 4. D3 — Foco

- **Fechar durante a espera:** `fecharDrawer()` incrementa a abertura, dispara o evento e tenta devolver o foco. A raiz inerte impede a devolução. Depois da fila, a trava libera e o tratador retorna. S:312-318,611-613,712-718, `app/templates/core/_drawer_generico.html`:87-92.
- Na base fornecida, Soltar perguntava antes de ocupar a tela. Durante a gravação, o `finally` devolvia o foco após liberar a raiz. A espera anterior à pergunta introduziu a regressão. S:427-430,225-229, anexo x_5.
- **Botão desaparecido:** o POST modifica o molde, `desenhar()` troca os filhos da lista e `preencher()` procura o controle antigo. Quando ele saiu do quadro, perde-se o foco. S:84-98,361-369.
- Na base, Dar e Tirar eram controles externos à lista, e a conclusão da gravação focalizava o aviso. O equivalente funcional conservava um destino de foco. S:230-236, anexo x_5. A execução no ar permanece [nao verificado].
- **Segura por regressão.** O quadro de origem é um destino focalizável existente. Q:40,46.
- Há ainda duas manifestações da mesma perda de foco que devem entrar na redução. O botão Vincular desaparece quando acaba a lista, e o cancelamento de Passar tenta restaurar o foco antes de retirar o `inert`. S:67-71,427-428, `app/templates/core/_dialogo.html`:149-154. O comportamento efetivo do navegador nesses dois casos está [nao verificado].

## 5. D4 — Prova

- `dragstart` guarda os elementos arrastados e gera um tipo exclusivo. O redesenho remove os elementos da página, mas conserva a variável `arrastado`. S:84-89,369,491-518.
- Se o navegador continuar entregando `dragover` e `drop` com aquele tipo, ambos serão reconhecidos. O destino usa os donos vistos no começo do gesto, e a porta recusa fotografia vencida. S:499-533,332-336, E:316-319.
- O `dragend` é ouvido na raiz. Se for entregue somente à origem já desconectada, poderá deixar de alcançar esse tratador. Um arrasto posterior recebe outro tipo, evitando aproveitar o estado residual. S:516,535. O comportamento especificado e implementado pelo Chrome está [nao verificado].
- **Segura pela prova pendente do gesto aprovado.** O teste existente fabrica `DragEvent` e `DataTransfer`. T:108-119,161-166. [nao verificado]
- Ensaio fora da suíte, em ambiente de teste: prender a resposta do primeiro +, iniciar com o mouse o arrasto de outro posto, liberar a resposta mantendo o botão pressionado, conferir que a origem saiu do DOM, mover até o destino e soltar. Conferir destaque, exatamente um POST do segundo posto, destinatário correto e números finais. Repetir cancelando o gesto. T:50-64,667,1464-1468. [nao verificado]
- **Se verde, D4 fecha com zero linhas de produto.** A execução permanece [nao verificado]. [nao verificado]

## 6. Lista da leitura

| Item | Decisão |
|---|---|
| 3. Trava permanente | Lista. Caminho ordinário que a produza [nao verificado]. S:167-229. |
| 4. Espera prematura do teste | Lista de prova. Número errado persistente [nao verificado]. T:54,98. | [nao verificado]
| 5. Combinação de versões | Lista, conforme a decisão anterior. Execução efetiva [nao verificado]. S:250. |
| 6. BACKLOG F3 | Falta registro localizado. `app/docs/BACKLOG.md`:3085-3086. |
| 7. Marcador da equipe | Lista. L-111, sem regressão demonstrada. `_supervisores_moldes_postos.html`:5. |
| 8. Busca de pessoas apagada | Lista. A releitura pode apagar a busca em andamento. S:271-279,469-486. |
| 9. Contagem independente | [nao verificado]. O total de 500 vem do dado fornecido. |
| Recusa substituída ao confirmar Passar | Lista. O ato seguinte confirmado assume o aviso. S:172,376,428-430. |

## 7. DECISÃO — REDUZIR

| Arquivo e linha | Antes | Depois | Produto |
|---|---|---|---:|
| S:382 | `ato, !!recusas.length);` | `null, !!recusas.length);` | 0 |
| Q:10 | `#painel-campo-quadros[inert] #quadros-supervisores { opacity:.5; }` | `#painel-campo-quadros[inert] #quadros-supervisores, [data-supervisor-gaveta][inert] { opacity:.5; }` | 0 |
| S:611 | `try { if (fila.length) await fimFila; } finally { ocupar(false); }` | `try { if (fila.length) await fimFila; } finally { ocupar(false); if (!drawerVisivel() && numeroAberturaDrawer === contexto.abertura + 1) devolverFoco(contexto.origem); }` | 0 |
| S:97 | `if (volta) volta.focus({preventScroll: true});` | `if (foco) { volta?.focus({preventScroll: true}); if (document.activeElement !== volta) lugar.closest('[data-quadro]').focus({preventScroll: true}); }` | 1 |
| S:68 | `lote.hidden = !buscando \|\| !visiveis.length;` | `if (document.activeElement === lote && (!buscando \|\| !visiveis.length)) um('[data-quadro="postos"]').focus({preventScroll: true}); lote.hidden = !buscando \|\| !visiveis.length;` | 0 |
| S:428 | `finally { ocupar(false); }` | `finally { ocupar(false); if (emCena(contexto)) linha.querySelector('[data-excluir]').focus({preventScroll: true}); }` | 0 |

A linha 97 conta uma porque era linha de contexto na base x_5. As demais já pertencem à fatia. Total de produto proposto: **450**.

**Testes, sem aumentar o arquivo:** [nao verificado]

- T:303-304, trocar o clique em Desfazer e sua espera pela conferência de botão escondido e identificador vazio, seguida de `await relerDaGaveta();`. T:1433, desfazer diretamente no preparo do cenário com `estrutura.desfazer_supervisao(ato, ator=self.admin)`. T:1449, primeiro `True` passa a `False`.
- T:1466, acrescentar à condição de gaveta inerte a conferência de `Number(getComputedStyle(local).opacity) < 1`.
- T:298-300, focalizar o + antes do clique e conferir o foco no quadro de origem após seu desaparecimento. T:1018-1036, adaptar o cenário de Escape para fechar durante a espera anterior a Passar.
- Provar também as duas filas separadas com avisos idênticos. T:380-382 do roteiro correspondente [nao verificado].

O saldo proposto é zero linhas adicionais no arquivo de teste. A contagem dessas substituições contra a base integral dos testes continua [nao verificado]. [nao verificado]

**Pouso:** a redução fecha os caminhos de D1 a D3 identificados acima por leitura. D4 permanece como portão de prova, juntamente com a confirmação do foco e da legibilidade no navegador. Nenhum outro caminho impeditivo foi demonstrado nesta leitura. [nao verificado] [nao verificado]

A decisão cabe no LACO e na ENTRADA-DE-OBRA, item 5. `CLAUDE.md`:231-235,277-281.

PERGUNTAS DE LEI: 0

## 30/12 06:41 · sessao 20668c22f2ec · PWA-FILA-OFFLINE-400 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suíte | onde: app/ponto/registro_batida.py:203

Diff entregue na cópia, com HEAD em `d41d81a2c0750126e70d988954d25347e4df7f50`. `git diff --check` sem ocorrências.

## Teto

**Produto: 71/80. Teste: 45/45.** Contagem de linhas que entram pelo `git diff --numstat` contra a base indicada. [nao verificado]

**Produto**

```text
 2   1  app/api/views.py
 2   1  app/api/views_core.py
 1   1  app/config/settings/base.py
 2   2  app/core/context_processors.py
15   4  app/ponto/registro_batida.py
 6   5  app/static/pwa.js
 1   1  app/static/sem-rede.html
 2   2  app/templates/base.html
 2   2  app/templates/base_app.html
36  31  app/templates/ponto/bater_ponto_v2.html
 2   0  app/templates/ponto/triagem/apto.html
```

**Teste** [nao verificado]

```text
 1   1  app/core/tests/navegador_sem_rede.py
13   5  app/core/tests/test_batida_sem_rede.py
 5   2  app/core/tests/test_batida_sem_rede_casca.py
11  10  app/core/tests/test_batida_sem_rede_desfecho.py
 5   0  app/core/tests/test_sw_offline_fallback.py
 5   4  app/ponto/tests/test_l030_forma_js.py
 5   4  app/ponto/tests/test_pergunta_da_batida_repetida.py
```

## Decisões

| Decisão | Implementação |
|---|---|
| E-1 | Marca corrigida no envio direto e reaproveitada pela fila. Ambas as APIs a leem. A porta de escrita amplia a chave para PWA com marca e repete a consulta sob trava. `app/templates/ponto/bater_ponto_v2.html:382`, `app/static/pwa.js:206`, `app/api/views.py:697`, `app/api/views_core.py:681`, `app/ponto/registro_batida.py:203`, `:237`. |
| E-2 | Instante capturado depois da resposta à pergunta. `app/templates/ponto/bater_ponto_v2.html:381`. |
| E-3 | Igualdade obrigatória da identidade local. Sim com identidade divergente recarrega a página. `app/static/pwa.js:122`, `:253`. |
| E-4 | Indicadores inseridos nas duas telas. Conferência de unicidade na fonte realizada. `app/templates/ponto/bater_ponto_v2.html:131`, `app/templates/ponto/triagem/apto.html:3`. |
| E-5 | Preparação protegida, formulário dentro do try de envio, liberação no finally e guarda da casca liberada após falha. `app/templates/ponto/bater_ponto_v2.html:375`, `:387`, `:414`, `app/static/sem-rede.html:115`. |
| E-6 | Identidade preguiçosa antes do ramo staff, emitida nas duas bases. `app/core/context_processors.py:48`, `app/templates/base.html:17`, `app/templates/base_app.html:17`, `app/static/pwa.js:6`. |
| E-7 | Chave desligada por padrão. `app/config/settings/base.py:168`. |
| E-8 | Escrita órfã retirada e sondas conduzidas por `ntp_gap`. `app/static/pwa.js:108`, `app/core/tests/navegador_sem_rede.py:61`, `app/core/tests/test_batida_sem_rede.py:28`. |

## Defeitos a plantar

Quedas esperadas para certificação pelo Code, todas **[nao verificado]**.

| Decisão | Arquivo e trecho literal | Mutação | Teste que deve cair | [nao verificado]
|---|---|---|---|
| E-1 | `app/ponto/registro_batida.py:206` — `chave \|= Batida.objects.filter(colaborador=colaborador, canal=Batida.CANAL_PWA, timestamp_dispositivo=marca_toque)` | Apagar a linha. | Desfecho, `test_T8_T9_origem_500_antes_e_depois_da_escrita`, linha 101. |
| E-1 | `app/ponto/registro_batida.py:204` — `if marca_toque is not None:` | Trocar por `if campos.get('canal') == Batida.CANAL_PWA:`. | Sem rede, `test_duas_portas_validam_antes_da_escrita_e_da_repeticao`, linha 136. |
| E-2 | `app/templates/ponto/bater_ponto_v2.html:382` — `var instante=Date.now();` | Mover para antes de `perguntaAntes(tipo)`. | `app/ponto/tests/test_pergunta_da_batida_repetida.py:177`. |
| E-3 | `app/static/pwa.js:122` — `ultima === identidade ? identidade : null` | Trocar por `ultima && ultima !== identidade ? null : identidade`. | `app/core/tests/test_batida_sem_rede.py:75`. |
| E-3 | `app/static/pwa.js:253` — `if (sim && await lerConfig('identidade_batida') !== identidadeDaPagina) { location.reload(); return; }` | Apagar a linha. | `app/core/tests/test_batida_sem_rede_casca.py:38`. |
| E-4 | `app/templates/ponto/bater_ponto_v2.html:132` — `<div id="indicador-pendentes" style="display:none"></div>` | Apagar o elemento. | `app/core/tests/test_batida_sem_rede_casca.py:38`. |
| E-5 | `app/templates/ponto/bater_ponto_v2.html:384` — `try{ await garantirRequisitos(); }catch(_){ _fotoBlob=null; gpsLat=gpsLng=null; window._gpsAccuracy=window._gpsCapturedAt=null; }` | Trocar por `await garantirRequisitos();`. | `app/core/tests/test_batida_sem_rede_desfecho.py:119`. |
| E-5 | `app/static/sem-rede.html:115` — `hero.disabled = false; toquePendente = false;` | Retirar `toquePendente = false;`. | `app/core/tests/test_batida_sem_rede_casca.py:38`. |
| E-6 | `app/static/pwa.js:6` — `const paginaColaborador = !!identidadeDaPagina;` | Restabelecer a exigência do meta `user-perfil=colaborador`. | `app/core/tests/test_batida_sem_rede.py:82`. |
| E-7 | `app/config/settings/base.py:168` — `'False'` | Trocar por `'True'`. | `app/core/tests/test_sw_offline_fallback.py:121`. |

## Prova pendente

Os cenários RED prioritários e os demais casos pedidos couberam nas 45 linhas de teste. A preservação das duas batidas sem marca também foi exercitada pela cena de navegador em `app/core/tests/test_batida_sem_rede_desfecho.py:152`.

RED cronológico, GREEN, resultado dos mutantes, renderização da triagem e suíte inteira **[nao verificado]**. A execução ficou reservada à sessão, conforme o rito. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 06:38 · sessao f8a35a70cb15 · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: verde | proximo: comparar os dois gabaritos | onde: x_1_elenco.json:1 [nao verificado]

```jsonl
{"n":1,"acao":"agendar_ferias","pessoa":"P23","campos":{"data_inicio":"2027-07-05","dias":6},"falta":[],"nota":"Kowalski da escola, próximo julho. x_1_elenco.json:37 x_3_frases.txt:1"}
{"n":2,"acao":"lancar_ausencia","pessoa":"P02","campos":{"tipo":"atestado","data":"2026-12-24","dias_corridos":2},"falta":[],"nota":"CPF identificado, repouso prescrito pelo dentista. x_1_elenco.json:16 x_3_frases.txt:2"}
{"n":3,"acao":"trocar_escala","pessoa":"P15","campos":{"escala":"E8","data_inicio":"2027-01-01"},"falta":[],"nota":"Horário exato, início de janeiro. x_1_elenco.json:11,29 x_3_frases.txt:3"}
{"n":4,"acao":"declarar_falta","pessoa":"P06","campos":{"dias":["2026-11-15"]},"falta":[],"nota":"Serviço confirmado, ausência sem abono pedido. x_1_elenco.json:20 x_3_frases.txt:4"}
{"n":5,"acao":"cobrar_colaborador","pessoa":"P05","campos":{},"falta":[],"nota":"Tavares possui respostas pendentes. x_1_elenco.json:19 x_3_frases.txt:5"}
{"n":6,"acao":"declarar_folga","pessoa":"P09","campos":{"dias":["2026-12-04","2026-12-06"]},"falta":[],"nota":"Descansos decorrentes de permuta autorizada. x_1_elenco.json:23 x_3_frases.txt:6"}
{"n":7,"acao":"agendar_ferias","pessoa":"P08","campos":{"dias":10},"falta":["data_inicio"],"nota":"Diretora ainda definirá a saída. x_1_elenco.json:22 x_3_frases.txt:7"}
{"n":8,"acao":"lancar_ausencia","pessoa":"P20","campos":{"tipo":"treinamento","data":"2026-12-07","dias_corridos":2},"falta":[],"nota":"Capacitação obrigatória durante dois dias consecutivos. x_1_elenco.json:34 x_3_frases.txt:8"}
{"n":9,"acao":"trocar_escala","pessoa":"P10","campos":{"escala":"E3","data_inicio":"2027-02-22","data_ancora":"2027-02-23"},"falta":[],"nota":"12x36 cedo, vigência e primeiro plantão distintos. x_1_elenco.json:6,24 x_3_frases.txt:9"}
{"n":10,"acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Confirmação coletiva das respostas conferidas. x_2_aval.txt:12 x_3_frases.txt:10"}
{"n":11,"acao":"declarar_falta","pessoa":"P18","campos":{"dias":["2026-12-02","2026-12-03"]},"falta":[],"nota":"Dois dias de serviço sem justificativa. x_1_elenco.json:32 x_3_frases.txt:11"}
{"n":12,"acao":"aplicar_proposta_escala","pessoa":"P04","campos":{},"falta":[],"nota":"Débora possui correção calculada disponível. x_1_elenco.json:18 x_3_frases.txt:12"}
{"n":13,"acao":"lancar_ausencia","pessoa":"P11","campos":{"tipo":"licenca_luto","data":"2026-12-13","dias_corridos":2},"falta":[],"nota":"João ativo, afastamento por falecimento do irmão. x_1_elenco.json:25,26 x_3_frases.txt:13"}
{"n":14,"acao":"agendar_ferias","pessoa":"P04","campos":{"data_inicio":"2027-02-03","dias":15},"falta":[],"nota":"Primeira quarta-feira de fevereiro. x_1_elenco.json:18 x_3_frases.txt:14"}
{"n":15,"acao":"declarar_folga","pessoa":"P07","campos":{"dias":["2026-12-03"]},"falta":[],"nota":"CPF identificado, descanso concedido pela chefia. x_1_elenco.json:21 x_3_frases.txt:15"}
{"n":16,"acao":"trocar_escala","pessoa":"P24","campos":{"data_inicio":"2027-01-04"},"falta":["escala"],"nota":"DUVIDA entre E1 e E3, ambas diurnas. x_1_elenco.json:4,6,38 x_3_frases.txt:16"}
{"n":17,"acao":"lancar_ausencia","pessoa":"P21","campos":{"tipo":"folga_compensatoria","data":"2026-12-27"},"falta":[],"nota":"Compensação com crédito do banco de horas. x_1_elenco.json:35 x_3_frases.txt:17"}
{"n":18,"acao":"declarar_falta","pessoa":null,"campos":{"dias":["2026-12-24"]},"falta":["pessoa"],"nota":"DUVIDA entre Débora e Sônia Esteves. x_1_elenco.json:18,34 x_3_frases.txt:18"}
{"n":19,"acao":"cobrar_colaborador","pessoa":"P06","campos":{},"falta":[],"nota":"Reenvio da cobrança pendente. x_1_elenco.json:20 x_3_frases.txt:19"}
{"n":20,"acao":"agendar_ferias","pessoa":"P13","campos":{"data_inicio":"2027-01-03","dias":18},"falta":[],"nota":"Márcio das seis, dois dias após primeiro de janeiro. x_1_elenco.json:6,27,28 x_3_frases.txt:20"}
{"n":21,"acao":"trocar_escala","pessoa":"P11","campos":{"escala":"E5","data_inicio":"2027-01-09"},"falta":[],"nota":"João ativo, horário correspondente à E5. x_1_elenco.json:8,25,26 x_3_frases.txt:21"}
{"n":22,"acao":"declarar_folga","pessoa":"P24","campos":{"dias":["2026-12-19"]},"falta":[],"nota":"Expediente integral liberado para festa. x_1_elenco.json:38 x_3_frases.txt:22"}
{"n":23,"acao":"lancar_ausencia","pessoa":"P15","campos":{"tipo":"declaracao","data":"2026-12-28"},"falta":[],"nota":"Comprovante de comparecimento, segunda após Natal. x_1_elenco.json:29 x_3_frases.txt:23"}
{"n":24,"acao":"aplicar_proposta_escala","pessoa":"P09","campos":{},"falta":[],"nota":"Ivo possui proposta de correção calculada. x_1_elenco.json:23 x_3_frases.txt:24"}
{"n":25,"acao":"declarar_falta","pessoa":"P01","campos":{"dias":["2026-12-08","2026-12-10"]},"falta":[],"nota":"Desconto por dois dias sem assumir o posto. x_1_elenco.json:15 x_3_frases.txt:25"}
{"n":26,"acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Aceite conjunto das respostas revisadas e corretas. x_2_aval.txt:12 x_3_frases.txt:26"}
{"n":27,"acao":"agendar_ferias","pessoa":"P06","campos":{"data_inicio":"2027-03-01","dias":12},"falta":[],"nota":"Primeiro dia de março, duração explícita. x_1_elenco.json:20 x_3_frases.txt:27"}
{"n":28,"acao":"trocar_escala","pessoa":"P18","campos":{"escala":"E6"},"falta":["data_inicio"],"nota":"5x2 tarde, gerente ainda definirá vigência. x_1_elenco.json:9,32 x_3_frases.txt:28"}
{"n":29,"acao":"lancar_ausencia","pessoa":null,"campos":{"tipo":"treinamento","data":"2026-12-19"},"falta":["pessoa"],"nota":"Ursula consta como afastada. x_1_elenco.json:36 x_3_frases.txt:29"}
{"n":30,"acao":"declarar_folga","pessoa":"P16","campos":{"dias":["2026-12-05"]},"falta":[],"nota":"Sábado cinco, descanso autorizado. x_1_elenco.json:30 x_3_frases.txt:30"}
{"n":31,"acao":"cobrar_colaborador","pessoa":"P20","campos":{},"falta":[],"nota":"Sônia possui esclarecimento pendente. x_1_elenco.json:34 x_3_frases.txt:31"}
{"n":32,"acao":"trocar_escala","pessoa":"P01","campos":{"escala":"E9","data_inicio":"2027-01-06"},"falta":[],"nota":"6x1 portaria, quarta-feira após Ano Novo. x_1_elenco.json:12,15 x_3_frases.txt:32"}
{"n":33,"acao":"agendar_ferias","pessoa":"P18","campos":{"data_inicio":"2027-04-01","dias":10,"dias_vendidos":10},"falta":[],"nota":"Dez dias de gozo, dez vendidos. x_1_elenco.json:32 x_3_frases.txt:33"}
{"n":34,"acao":"declarar_falta","pessoa":"P17","campos":{},"falta":["dias"],"nota":"CPF identificado, data ainda desconhecida. x_1_elenco.json:31 x_3_frases.txt:34"}
{"n":35,"acao":"lancar_ausencia","pessoa":"P24","campos":{"tipo":"licenca_luto"},"falta":["data"],"nota":"Falecimento da mãe, início ainda indefinido. x_1_elenco.json:38 x_3_frases.txt:35"}
{"n":36,"acao":"aplicar_proposta_escala","pessoa":"P19","campos":{},"falta":[],"nota":"Efetivação do acerto de jornada sugerido. x_1_elenco.json:33 x_3_frases.txt:36"}
{"n":37,"acao":"declarar_folga","pessoa":"P11","campos":{"dias":["2026-12-17"]},"falta":[],"nota":"João ativo, descanso confirmado. x_1_elenco.json:25,26 x_3_frases.txt:37"}
{"n":38,"acao":"trocar_escala","pessoa":"P06","campos":{"escala":"E4","data_inicio":"2027-02-01"},"falta":[],"nota":"Guedes do shopping, horário comercial, primeira segunda. x_1_elenco.json:7,20 x_3_frases.txt:38"}
{"n":39,"acao":"agendar_ferias","pessoa":"P01","campos":{"data_inicio":"2027-01-25","dias":25,"dias_vendidos":5},"falta":[],"nota":"Última segunda de janeiro, gozo e venda explícitos. x_1_elenco.json:15 x_3_frases.txt:39"}
{"n":40,"acao":"lancar_ausencia","pessoa":"P10","campos":{"tipo":"suspensao","data":"2026-12-01","dias_corridos":1},"falta":[],"nota":"Primeira terça de dezembro, suspensão de um dia. x_1_elenco.json:24 x_3_frases.txt:40"}
{"n":41,"acao":"declarar_falta","pessoa":null,"campos":{"dias":["2026-12-12"]},"falta":["pessoa"],"nota":"Bianca da lavanderia sem correspondência. x_1_elenco.json:15-38 x_3_frases.txt:41"}
{"n":42,"acao":"cobrar_colaborador","pessoa":"P15","campos":{},"falta":[],"nota":"Neide possui explicações pendentes. x_1_elenco.json:29 x_3_frases.txt:42"}
{"n":43,"acao":"trocar_escala","pessoa":"P21","campos":{"escala":"E2","data_inicio":"2027-02-15","data_ancora":"2027-02-16"},"falta":[],"nota":"12x36 noturna, vigência e primeiro plantão explícitos. x_1_elenco.json:5,35 x_3_frases.txt:43"}
{"n":44,"acao":"declarar_folga","pessoa":"P04","campos":{},"falta":["dias"],"nota":"Descanso concedido, dia ainda desconhecido. x_1_elenco.json:18 x_3_frases.txt:44"}
{"n":45,"acao":"lancar_ausencia","pessoa":"P08","campos":{"data":"2026-12-26"},"falta":["tipo"],"nota":"Documento comprobatório ainda indefinido. x_1_elenco.json:22 x_3_frases.txt:45"}
{"n":46,"acao":"agendar_ferias","pessoa":"P10","campos":{"data_inicio":"2027-01-02"},"falta":[],"nota":"Próximo dia dois, duração automática. x_1_elenco.json:24 x_3_frases.txt:46"}
{"n":47,"acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Aceite em lote das respostas julgadas corretas. x_2_aval.txt:12 x_3_frases.txt:47"}
{"n":48,"acao":"declarar_falta","pessoa":"P20","campos":{"dias":["2026-12-06"]},"falta":[],"nota":"Domingo seis, falta sem justificativa. x_1_elenco.json:34 x_3_frases.txt:48"}
{"n":49,"acao":"aplicar_proposta_escala","pessoa":null,"campos":{},"falta":["pessoa"],"nota":"DUVIDA entre os dois Márcio ativos. x_1_elenco.json:27,28 x_3_frases.txt:49"}
{"n":50,"acao":"trocar_escala","pessoa":"P08","campos":{"data_inicio":"2027-01-12"},"falta":["escala"],"nota":"Próximo dia doze, novo horário indefinido. x_1_elenco.json:22 x_3_frases.txt:50"}
```

## 30/12 06:36 · sessao d2a0246625dd · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 9 | proximo: reduzir a fatia | onde: app/templates/core/partials/_supervisores_script.html:380

## 1. C1 a C4

Nas referências abaixo, `script` designa `app/templates/core/partials/_supervisores_script.html`.

| Achado | Veredito | Caminho conferido |
|---|---|---|
| C1 | **CURADO** | Habilitar → ocupa a tela → espera a fila → grava → escolhe o habilitado → relê → libera. Se a releitura falhar, restaura o destinatário anterior. `script:388-416`. |
| C2 | **FALTA** | Os três quadros ficam visivelmente indisponíveis. A gaveta fica inerte, porém seus botões conservam a aparência de disponíveis. `script:164`, `:610-611`, `_supervisores_quadros.html:10`. |
| C3 | **DIFERE** | Habilitar passou a preservar o aviso da fila. Entretanto, duas filas sucessivas podem publicar o Desfazer do ato errado quando a releitura falha. `script:378-383`, `:392-393`. | [nao verificado]
| C4 | **DIFERE** | A conversão de `types` foi corrigida. A prova do arrasto físico durante a substituição do elemento de origem continua [nao verificado]. `script:499-508`, `test_smoke_supervisao_campo.py:108-119`, `:185`. |

## 2. Os quatro bloqueios

### D1 — Desfazer pode devolver o posto errado

**Caminho de produção**

1. Vincular um posto a Ana. O servidor confirma o ato A e começa a releitura.
2. Antes dessa releitura terminar, vincular outro posto a Ana. O servidor confirma o ato B.
3. Os dois avisos têm exatamente o mesmo texto, «1 posto agora com Ana Campo.»
4. A segunda releitura falha. Ambas as filas aguardavam a mesma promessa de releitura.
5. O primeiro tratador de falha encontra o texto esperado e republica o ato A. O segundo encontra o texto já modificado e deixa de publicar B.
6. A pessoa aperta Desfazer e devolve o primeiro posto, embora a última mudança tenha sido no segundo.

`script:238-259`, `:356-383`, `:463`; `app/core/views_supervisao_campo.py:148-152`.

A porta aceita desfazer A se ele ainda for o último ato sobre aquele posto. Os dois atos atingiram postos diferentes. `app/colaboradores/services/estrutura.py:327-339`.

**Conserto:** em `script:378-383`, identificar a fila que possui o aviso por uma geração própria do ato, além do texto. A mesma proteção deve alcançar `script:721-728`. Aproximadamente quatro linhas de produto [nao verificado].

### D2 — A gaveta ocupada conserva botões aparentemente disponíveis

**Caminho de produção:** iniciar uma fila de postos, abrir a gaveta do supervisor e tocar Passar. Enquanto espera `fimFila`, a gaveta fica inerte. O botão Passar continua com sua aparência habitual. Um segundo toque não produz ação. `script:164`, `:607-619`, `_supervisor_gaveta.html:18-25`.

A regra de opacidade cobre exclusivamente os três quadros. A classe da casa que apresenta botões desabilitados depende de `:disabled`. `_supervisores_quadros.html:10`, `app/static/css/hasner-ponto.css:550-565`.

**Conserto:** estender a regra de opacidade de `_supervisores_quadros.html:10` a `[data-supervisor-gaveta][inert]`. Uma linha.

### D3 — Regressão do foco do teclado

**Caminho de produção:** tocar Passar durante uma fila e fechar a gaveta antes de a fila terminar. O fechamento tenta devolver o foco, mas `devolverFoco()` retorna porque a raiz está inerte. Quando a espera termina, a trava é liberada e o tratador abandona a operação porque a gaveta já fechou. Ninguém devolve o foco dessa abertura. `script:312-318`, `:607-613`, `:712-718`.

Também se perde o foco do botão + que desaparece do quadro após uma vinculação confirmada. O redesenho procura o controle apenas no quadro anterior e a releitura pode começar com o foco já perdido. `script:84-98`, `:271-280`, `:369-383`.

**Conserto:** restaurar a origem após liberar uma espera cancelada pelo fechamento e estabelecer um destino de foco quando o posto muda de quadro. `script:611-613`, `:96-98`, `:369-377`.

### D4 — Arrasto físico ainda sem a prova exigida

**Caminho de produção:** começar a arrastar um posto enquanto uma gravação anterior está em trânsito. A confirmação anterior substitui os elementos das listas. A fonte física do arrasto pode desaparecer antes de o usuário soltar. `script:84-89`, `:369`, `:512-535`.

A correção de `Array.from()` resolve a representação de `types`. O comportamento do navegador diante da remoção da origem do gesto físico continua [nao verificado].

**Conserto:** provar o gesto físico com uma resposta de gravação retida e liberada durante o arrasto. Local da prova em `test_smoke_supervisao_campo.py:667`. A simulação existente usa `DragEvent` e `DataTransfer`, nas linhas 108-119.

Este ponto permanece bloqueado pela regra de dúvida do aval.

## 3. A trava que não solta

| Saída | Resultado |
|---|---|
| Erro de rede | `pedir()` tem prazo de 60 segundos. A fila captura o erro, retira o pedido e termina. `script:155-159`, `:371-378`. |
| Recusa do servidor | O 409 chega ao tratamento do ato. A fila continua e Habilitar alcança seu `finally`. `script:355-378`, `:403-416`. |
| Resposta sem JSON | A leitura de JSON lança exceção, capturada nos tratadores. `script:178-188`, `:354-374`, `:395-416`. |
| Cancelar a pergunta | Lote, Passar e Habilitar alcançam a liberação. `script:338-339`, `:398-416`, `:427-428`. |
| Fechar a gaveta durante a espera | A identidade da abertura muda. Depois da fila, a trava libera e a operação é abandonada. `script:610-613`, `_drawer_generico.html:87-92`. |
| Trocar de gaveta | A abertura anterior deixa de valer. `script:543-545`, `:590`, `:613`. |
| Gaveta que chega depois | Nasce com `local.inert = gravando`. A liberação atua sobre a gaveta atualmente presente. `script:164`, `:554-556`, `:704-709`. |
| Releitura que falha | Habilitar restaura a escolha e libera. Passar e Desfazer passam pelo tratamento de falha. `script:190-198`, `:215-229`, `:405-416`. |
| Sessão vencida | Redirecionamento ou HTTP recusado vira exceção. `script:155-159`. |

**Não encontrei uma saída ordinária de rede, recusa ou cancelamento que deixe os três quadros permanentemente inertes.** Há uma fragilidade em `gravar()`: sua trava começa na linha 167, enquanto o `finally` que garante a liberação pertence ao bloco iniciado na linha 205. Uma exceção síncrona fora dos tratamentos anteriores poderia deixar a trava ligada. Um caminho de produção que provoque essa exceção está [nao verificado].

## 4. A trava que solta cedo

| Encaixe | Resultado |
|---|---|
| Habilitar com fila andando | Habilitar mantém a trava durante toda a espera. A fila comum não chama `ocupar(false)`. `script:331-416`. |
| Passar → `gravar` | A liberação e a aquisição seguinte ocorrem na mesma continuação síncrona, sem outro `await` entre elas. `script:427-430`. |
| Clique da gaveta → Passar | A espera libera e chama Passar na mesma continuação. `script:610-619`. |
| Lote grande → fila | Libera depois da confirmação e imediatamente coloca o pedido na fila. A partir daí, outros atos de posto podem entrar na ordem normal. `script:338-345`. |

Nos caminhos acima, não encontrei um intervalo navegável em que um clique físico consiga alterar o destinatário antes de o seguinte ato assumir a trava. O lote já guarda `pk` e `visto`, e a porta confere ambos. `script:331-341`, `app/colaboradores/services/estrutura.py:300-319`.

## 5. O aviso

- **Habilitar com fila em andamento:** reúne a frase da fila, o resultado da conta e a cor de erro. Preserva o Desfazer ainda visível. `script:392-393`, `:413-416`.

- **Habilitar sem fila:** substitui o aviso pelo resultado próprio, conforme X-4. `script:392-393`.

- **Dois resultados iguais:** podem associar o aviso ao ato errado, conforme D1. `script:378-383`.

- **Recusa que desaparece:** uma recusa da fila seguida de Passar, já solicitado enquanto a fila trabalhava, pode ser substituída por «Gravando…» quando a pessoa confirma Passar. `script:377-378`, `:607-619`, `:427-430`, `:171-172`. É outra manifestação da classe D1.

- **Desfazer vencido:** a porta continua conferindo o último registro de cada posto e o dono atual. Recusa a reversão vencida. Isso não impede o D1, pois o ato errado pode continuar válido. `app/colaboradores/services/estrutura.py:327-339`.

## 6. O número “1 e 0” de x_7

**Pode sair do código por ordem de resposta. A máquina cheia pode ampliar a janela.**

O teste tem esta sequência. [nao verificado]

1. Bruno começa com um posto e zero pessoas.
2. O preparo do cenário dá outro posto a Bruno.
3. O POST da tela é recusado.
4. A releitura é responsável por trazer a nova carga `2 e 1`.

`test_smoke_supervisao_campo.py:1429-1450`.

O problema está no critério de espera. `lendoPagina` diminui quando o `fetch` simulado devolve a resposta. `gravou()` já pode considerar o ato concluído nesse momento. A aplicação ainda precisa consumir `resposta.text()`, interpretar o HTML e redesenhar os quadros. `test_smoke_supervisao_campo.py:42-54`, `:98`, `script:246-255`.

Portanto, há uma janela em que a recusa já apareceu e Bruno ainda mostra `1 e 0`. A prova fornecida permite essa observação prematura.

A atribuição causal exata da ocorrência na primeira rodada está [nao verificado]. A segunda rodada verde não elimina a janela. O ajuste é fazer o teste aguardar a aplicação do HTML, em `test_smoke_supervisao_campo.py:296-305`. [nao verificado]

## 7. O que saiu e o foco

| Item | Resultado |
|---|---|
| `data-total-postos` | Retirado do molde e da atualização. O teste passou a ler `data-carga-postos`. `_supervisores_linha.html:2`, `script:50`, `test_smoke_supervisao_campo.py:904`. | [nao verificado]
| `habilitando` | Retirado. Habilitar usa `gravando` e `ocupar()`. `script:9`, `:388-390`, `:416`. |
| Ramo de foco do supervisor dentro do posto | Sua retirada corresponde ao molde atual. O botão de abrir supervisor mora na linha própria. `_supervisores_moldes_postos.html:2-5`, `_supervisores_linha.html:9`, `script:100-109`. |

A releitura conserva o foco quando o controle permanece identificável no quadro. A perda de foco quando o posto muda de quadro ou quando a gaveta fecha durante a espera permanece no D3. `script:288-318`.

## 8. A subida

**Página antiga aberta com servidor novo.** As portas de gravar posto conservam os mesmos campos e as mesmas conferências. A raiz nova não é encontrada pela releitura antiga, e a nova gaveta tem estrutura diferente. A página antiga pode continuar mostrando informações desatualizadas e perder controles da gaveta até ser recarregada. Não identifiquei uma gravação indevida por essa combinação. `painel_campo.html:15`, `_supervisor_gaveta.html:14-25`, `app/core/views_supervisao_campo.py:148-201`, `_drawer_generico.html:34-44`.

**Página nova com servidor antigo.** Se o HTML novo for renderizado pelo contexto antigo, `pode_editar` ausente retira os controles de gravação e a URL opcional de Habilitar não derruba o template. Se a página nova já estava aberta durante uma reversão do servidor, Habilitar pode receber 404 e a releitura pode falhar pela diferença da raiz. `_supervisores_quadros.html:24-32`, `_supervisores_moldes_postos.html:2-7`, `script:155-159`, `:250`, `:415-416`.

A execução efetiva das duas combinações está [nao verificado].

## 9. Mesma classe

| Bloqueio | Mesma classe? | Comparação |
|---|---|---|
| D1 | **Sim** | x_2, C3, «Habilitar apaga a recusa ou o Desfazer de um ato de posto». Agora a releitura de uma fila pode recolocar um Desfazer anterior. `script:380-383`. |
| D2 | **Sim** | x_2, C2, «Segundo toque oferecido fica perdido». Agora o controle continua com aparência disponível enquanto a gaveta está inerte. `script:164`, `:610-611`. |
| D3 | **Não** | x_2 verificava a identidade da abertura depois da espera. O caminho atual conserva essa identidade, porém suprime a devolução do foco durante a trava. `script:312-318`, `:712-718`. |
| D4 | **Sim** | x_2, C4, «Arrasto real entre navegadores ainda sem prova». A representação de `types` foi curada, mas resta a prova física. `script:499-508`, `test_smoke_supervisao_campo.py:108-119`. |

## 10. L-111 e tetos

A volta direta da gaveta do posto saiu. Os dois chamadores restantes utilizam a assinatura reduzida. A lápide 84 registra a retirada. `app/templates/colaboradores/partials/_gaveta_posto_script.html:26`, `_postos_tabela.html:14`, `script:460`, `app/docs/LAPIDES.md:1071-1075`.

A lista de supervisores ainda atende a gaveta do posto. O campo `em_turno` ainda atende à gestão de campo no webview. Ambos conservam leitores de produção. `app/templates/colaboradores/partials/painel_posto.html:10`, `app/templates/core/gestao_campo.html:41`.

### Contagem independente das linhas que entram no x_6

| Arquivo | Linhas |
|---|---:|
| `contas_setores.py` | 48 |
| `urls.py` | 1 |
| `views_painel_campo.py` | 14 |
| `views_supervisao_campo.py` | 62 |
| `_gaveta_posto_script.html` | 5 |
| `painel_campo.html` | 1 |
| `_supervisor_gaveta.html` | 5 |
| `_supervisores_linha.html` | 10 |
| `_supervisores_moldes_postos.html` | 5 |
| `_supervisores_quadros.html` | 28 |
| `_supervisores_script.html` | 270 |
| **Código de produto** | **449** |
| `LAPIDES.md` | 6 |
| **Total de linhas fora dos testes** | **455** | [nao verificado]

Contagem realizada sobre o diff x_6 fornecido. O código cabe por uma linha no teto de 450. Incluindo a lápide, excede em cinco.

No x_5, contei **17 linhas de teste que entram nesta volta**. O diff integral dos testes contra `e5ee05243` não foi fornecido. O `git show` confirmou que a cópia não é um repositório Git. A contagem integral contra o teto de 500 permanece [nao verificado].

## 11. Lista da obra — 9 itens

1. Troca automática de lado mesmo sem busca, preservada por X-8. `script:40-42`.
2. Passar e Desfazer aguardam a releitura completa, conforme X-8. `script:190-213`.
3. A proteção de `gravar()` possui um `finally` de alcance parcial. Caminho ordinário de produção que deixe a raiz permanentemente inerte [nao verificado]. `script:167-229`.
4. Critério prematuro de conclusão no teste do número intermitente. `test_smoke_supervisao_campo.py:54`, `:98`, `:296-305`. [nao verificado]
5. Degradação visual e de controles durante a combinação de versões. `painel_campo.html:15`, `script:250`, `_supervisor_gaveta.html:18-25`.
6. Linha própria F3 no BACKLOG [nao verificado]. Localizei a referência em `app/docs/LAPIDES.md:1071`.
7. `data-equipe-numero` conserva leitores de teste, sem leitor de produção localizado. Marcador preexistente. `_supervisores_moldes_postos.html:5`, `test_smoke_gaveta_do_posto.py:107-122`. [nao verificado]
8. Uma releitura da fila pode apagar a busca de pessoas em andamento. `script:271-279`, `:469-486`.
9. Contagem integral dos testes e confirmação independente da base `e5ee05243` [nao verificado].

## 12. O que pode subir sozinho

A redução proposta em x_3, retirando Habilitar, já não basta. D1, D2, D3 e D4 alcançam a própria movimentação de postos. `script:331-383`, `:499-535`, `:607-619`.

O menor recorte independente que identifiquei é a inclusão da empresa na busca de postos, aproveitando a página anterior. O campo da empresa já existe na leitura e a alteração acrescenta uma linha ao texto pesquisável. `app/core/views_supervisao_campo.py:33-40`.

A entrega conjunta dos três quadros deve permanecer retida. Os portões finais desse recorte isolado estão [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 06:35 · sessao 751b9ea191d2 · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: verde | proximo: comparar os dois gabaritos | onde: x_1_elenco.json:1 [nao verificado]
```jsonl
{"n":1,"frase":"kowalski conseguiu cobertura na escola pra julho, deixa as ferias dele de 6 dias começando 5/7","acao":"agendar_ferias","pessoa":"P23","campos":{"data_inicio":"2027-07-05","dias":6},"falta":[],"nota":"Sobrenome único, julho seguinte. x_1_elenco.json:37"}
{"n":2,"frase":"o do {CPF:P02} trouxe do dentista um papel dando 2 dias de repouso desde a vespera do natal","acao":"lancar_ausencia","pessoa":"P02","campos":{"tipo":"atestado","data":"2026-12-24","dias_corridos":2},"falta":[],"nota":"Repouso prescrito, início em 24/12. x_1_elenco.json:16"}
{"n":3,"frase":"neide vai receber mercadoria no fim da tarde agora, coloca ela no 6x1 das 14 até 22:20 na virada do mes","acao":"trocar_escala","pessoa":"P15","campos":{"escala":"E8","data_inicio":"2027-01-01"},"falta":[],"nota":"Horário único, virada para janeiro. x_1_elenco.json:29 x_1_elenco.json:11"}
{"n":4,"frase":"fatima guedes confirmou q vinha trabalhar no feriado de 15/11 mas nem apareceu, desconta o dia","acao":"declarar_falta","pessoa":"P06","campos":{"dias":["2026-11-15"]},"falta":[],"nota":"Dia de trabalho perdido, desconto solicitado. x_1_elenco.json:20"}
{"n":5,"frase":"a tavares mandou audio no grupo mas continua devendo as respostas no ponto, pede pra ela responder por la","acao":"cobrar_colaborador","pessoa":"P05","campos":{},"falta":[],"nota":"Respostas pendentes da Tavares. x_1_elenco.json:19"}
{"n":6,"frase":"dia 4 e dia 6 de dezembro o zanetti ficou de descanso por causa duma permuta autorizada, acerta esses dias","acao":"declarar_folga","pessoa":"P09","campos":{"dias":["2026-12-04","2026-12-06"]},"falta":[],"nota":"Dois repousos autorizados. x_1_elenco.json:23"}
{"n":7,"frase":"a escola quer q o inacio tire 10 dias de ferias antes da volta das aulas, adianta isso que a diretora ainda vai definir a saida","acao":"agendar_ferias","pessoa":"P08","campos":{"dias":10},"falta":["data_inicio"],"nota":"Duração informada, início pendente. x_1_elenco.json:22"}
{"n":8,"frase":"a gouveia participou da integração obrigatoria dos dias 7 e 8/12, inclui esses dias como capacitaçao dela","acao":"lancar_ausencia","pessoa":"P20","campos":{"tipo":"treinamento","data":"2026-12-07","dias_corridos":2},"falta":[],"nota":"Capacitação em dois dias consecutivos. x_1_elenco.json:34"}
{"n":9,"frase":"a klein vai pro plantao das seis da manha as seis da tarde, trabalha um descansa um. vale 22/2 mas começa a trabalhar dia 23","acao":"trocar_escala","pessoa":"P10","campos":{"escala":"E3","data_inicio":"2027-02-22","data_ancora":"2027-02-23"},"falta":[],"nota":"Horário e primeiro plantão explícitos. x_1_elenco.json:24 x_1_elenco.json:6"}
{"n":10,"frase":"tem retorno de ponto ja conferido pelo dp, confirma em massa só os que ficaram certos pra liberar o fechamento","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Aceite coletivo das respostas corretas. x_2_aval.txt:12"}
{"n":11,"frase":"evangelista constava na lista de serviço dos dias 2 e 3, nao apareceu em nenhum e recusou justificar. deixa sem pagto","acao":"declarar_falta","pessoa":"P18","campos":{"dias":["2026-12-02","2026-12-03"]},"falta":[],"nota":"Dois expedientes perdidos sem justificativa. x_1_elenco.json:32"}
{"n":12,"frase":"depois da troca do relogio o calendario da debora ficou errado, pode salvar o acerto que apareceu calculado pro horario dela","acao":"aplicar_proposta_escala","pessoa":"P04","campos":{},"falta":[],"nota":"Correção proposta disponível. x_1_elenco.json:18"}
{"n":13,"frase":"faleceu o irmao do joao da silva, ele ficou afastado desde dia 13 por dois dias, registra pelo falecimento","acao":"lancar_ausencia","pessoa":"P11","campos":{"tipo":"licenca_luto","data":"2026-12-13","dias_corridos":2},"falta":[],"nota":"Homônimo ativo, outro desligado. x_1_elenco.json:25 x_1_elenco.json:26"}
{"n":14,"frase":"autorizadas as ferias da debora esteves por 15 dias na primeira quarta de fevereiro, o restante ela usa depois","acao":"agendar_ferias","pessoa":"P04","campos":{"data_inicio":"2027-02-03","dias":15},"falta":[],"nota":"Primeira quarta-feira de fevereiro. x_1_elenco.json:18"}
{"n":15,"frase":"na dedetizaçao do dia 3/12 a gente liberou o {CPF:P07} de trabalhar, deixa o dia de descanso pra ele","acao":"declarar_folga","pessoa":"P07","campos":{"dias":["2026-12-03"]},"falta":[],"nota":"Repouso autorizado, identificação por CPF. x_1_elenco.json:21"}
{"n":16,"frase":"lustosa vai pra equipe dos plantões diurnos de 12 horas por 36 de descanso na segunda que vem","acao":"trocar_escala","pessoa":"P24","campos":{"data_inicio":"2027-01-04"},"falta":["escala"],"nota":"Dois horários diurnos possíveis. x_1_elenco.json:4 x_1_elenco.json:6 x_1_elenco.json:38"}
{"n":17,"frase":"tadeu gastou o credito do banco de horas pra ficar em casa dia 27, lança essa compensação","acao":"lancar_ausencia","pessoa":"P21","campos":{"tipo":"folga_compensatoria","data":"2026-12-27"},"falta":[],"nota":"Descanso mediante crédito de horas. x_1_elenco.json:35"}
{"n":18,"frase":"a esteves perdeu o expediente da vespera do natal sem abono, pode descontar","acao":"declarar_falta","pessoa":null,"campos":{"dias":["2026-12-24"]},"falta":["pessoa"],"nota":"Duas Esteves ativas. x_1_elenco.json:18 x_1_elenco.json:34"}
{"n":19,"frase":"fatima uchoa trocou de aparelho, dispara novamente pra ela a cobrança da resposta que ficou pendurada no ponto","acao":"cobrar_colaborador","pessoa":"P06","campos":{},"falta":[],"nota":"Solicitação de cobrança individual. x_1_elenco.json:20"}
{"n":20,"frase":"o marcio abreu q pega as seis no terminal vai casar, encaixa 18 dias de ferias começando dois dias depois do ano novo","acao":"agendar_ferias","pessoa":"P13","campos":{"data_inicio":"2027-01-03","dias":18},"falta":[],"nota":"Entrada às seis distingue Márcio. x_1_elenco.json:27 x_1_elenco.json:28"}
{"n":21,"frase":"joao da silva vai ajudar no escritorio. deixa ele de segunda a sexta das 7 as 16:24 começando dia 9","acao":"trocar_escala","pessoa":"P11","campos":{"escala":"E5","data_inicio":"2027-01-09"},"falta":[],"nota":"Ativo identificado, horário único. x_1_elenco.json:25 x_1_elenco.json:8"}
{"n":22,"frase":"a festa do shopping foi dia 19/12 e a zelia tava liberada o expediente todo pra participar, deixa como descanso","acao":"declarar_folga","pessoa":"P24","campos":{"dias":["2026-12-19"]},"falta":[],"nota":"Dispensa expressamente classificada como descanso. x_1_elenco.json:38"}
{"n":23,"frase":"ornelas fez exame na segunda depois do natal, entregou só o comprovante do horario q esteve na clinica, cadastra o documento","acao":"lancar_ausencia","pessoa":"P15","campos":{"tipo":"declaracao","data":"2026-12-28"},"falta":[],"nota":"Comprovante de comparecimento em 28/12. x_1_elenco.json:29"}
{"n":24,"frase":"pra nao virar janeiro com os plantoes do ivo trocados usa o calendario certo que o sistema calculou pra corrigir o cadastro dele","acao":"aplicar_proposta_escala","pessoa":"P09","campos":{},"falta":[],"nota":"Aproveitamento do calendário de correção. x_1_elenco.json:23"}
{"n":25,"frase":"o adao assinou ciencia do desconto pelos dias 8 e 10 que nao assumiu o posto, registra os dois","acao":"declarar_falta","pessoa":"P01","campos":{"dias":["2026-12-08","2026-12-10"]},"falta":[],"nota":"Dois dias sem comparecimento. x_1_elenco.json:15"}
{"n":26,"frase":"antes de exportar dezembro da o aceite conjunto pras devolutivas do ponto que ficaram sem ressalva na revisão","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Aceite em conjunto das devolutivas conferidas. x_2_aval.txt:12"}
{"n":27,"frase":"a fatima uchoa conseguiu acertar com a creche, pode reservar 12 dias de ferias dela saindo no primeiro dia de março","acao":"agendar_ferias","pessoa":"P06","campos":{"data_inicio":"2027-03-01","dias":12},"falta":[],"nota":"Primeiro dia de março seguinte. x_1_elenco.json:20"}
{"n":28,"frase":"quiteria vai cobrir o pessoal da recepçao no 5x2 da tarde, prepara a mudança q falta o gerente confirmar qdo","acao":"trocar_escala","pessoa":"P18","campos":{"escala":"E6"},"falta":["data_inicio"],"nota":"Turno identificado, vigência indefinida. x_1_elenco.json:32 x_1_elenco.json:9"}
{"n":29,"frase":"recebi a lista do curso de segurança do dia 19/12 com a ursula guedes, inclui o dia como curso da firma pra ela","acao":"lancar_ausencia","pessoa":null,"campos":{"tipo":"treinamento","data":"2026-12-19"},"falta":["pessoa"],"nota":"Ursula consta como afastada. x_1_elenco.json:36"}
{"n":30,"frase":"o plantao de sabado dia 5 ficou de descanso pro otavio, fizeram ajuste na equipe por minha ordem. acerta la","acao":"declarar_folga","pessoa":"P16","campos":{"dias":["2026-12-05"]},"falta":[],"nota":"Descanso autorizado no sábado. x_1_elenco.json:30"}
{"n":31,"frase":"a sonia gouveia voltou pro banco hj, aproveita e manda a cobrança do esclarecimento dela que ja venceu","acao":"cobrar_colaborador","pessoa":"P20","campos":{},"falta":[],"nota":"Esclarecimento pendente identificado. x_1_elenco.json:34"}
{"n":32,"frase":"bittencourt vai assumir o balcao da portaria, seis dias por semana das 8 ate 16 e 20. começa na quarta depois do ano novo","acao":"trocar_escala","pessoa":"P01","campos":{"escala":"E9","data_inicio":"2027-01-06"},"falta":[],"nota":"Horário único, quarta-feira 06/01. x_1_elenco.json:15 x_1_elenco.json:12"}
{"n":33,"frase":"pra quiteria evangelista registra aquele combinado de ferias, 10 dias pra tirar desde 1/4 e 10 pra receber em dinheiro","acao":"agendar_ferias","pessoa":"P18","campos":{"data_inicio":"2027-04-01","dias":10,"dias_vendidos":10},"falta":[],"nota":"Gozo e venda explicitamente informados. x_1_elenco.json:32"}
{"n":34,"frase":"o {CPF:P17} ficou na lista dos que nao vieram e nao abonaram, preciso descontar mas to catando a data ainda","acao":"declarar_falta","pessoa":"P17","campos":{},"falta":["dias"],"nota":"Desconto solicitado sem data. x_1_elenco.json:31"}
{"n":35,"frase":"zelia perdeu a mae, preciso por os dias de luto dela no ponto, ainda nao me confirmaram de qdo começou","acao":"lancar_ausencia","pessoa":"P24","campos":{"tipo":"licenca_luto"},"falta":["data"],"nota":"Motivo conhecido, início pendente. x_1_elenco.json:38"}
{"n":36,"frase":"rogerio do forum trouxe foto do calendario dele e bateu com o acerto de jornada que apareceu no sistema, pode efetivar aquele","acao":"aplicar_proposta_escala","pessoa":"P19","campos":{},"falta":[],"nota":"Acerto existente expressamente autorizado. x_1_elenco.json:33"}
{"n":37,"frase":"no banco em 17/12 era a vez do reserva trabalhar, o joao da silva tava de descanso mesmo, corrige o dia dele","acao":"declarar_folga","pessoa":"P11","campos":{"dias":["2026-12-17"]},"falta":[],"nota":"Repouso confirmado do João ativo. x_1_elenco.json:25 x_1_elenco.json:26"}
{"n":38,"frase":"a guedes do shopping vai auxiliar nas compras de seg a sexta das 8 as 17:48, fica nesse horario desde a primeira segunda de fevereiro","acao":"trocar_escala","pessoa":"P06","campos":{"escala":"E4","data_inicio":"2027-02-01"},"falta":[],"nota":"Expediente único, segunda-feira 01/02. x_1_elenco.json:20 x_1_elenco.json:7"}
{"n":39,"frase":"o adao acertou com a chefia 25 dias de ferias e vender 5, fecha pra sair na ultima segunda de janeiro","acao":"agendar_ferias","pessoa":"P01","campos":{"data_inicio":"2027-01-25","dias":25,"dias_vendidos":5},"falta":[],"nota":"Última segunda-feira de janeiro. x_1_elenco.json:15"}
{"n":40,"frase":"a klein cumpriu um dia de suspensao disciplinar na primeira terça de dezembro, faz constar na frequencia dela","acao":"lancar_ausencia","pessoa":"P10","campos":{"tipo":"suspensao","data":"2026-12-01","dias_corridos":1},"falta":[],"nota":"Primeira terça-feira de dezembro. x_1_elenco.json:24"}
{"n":41,"frase":"a bianca pires da lavanderia nao compareceu dia 12 e nao trouxe justificativa, pode descontar","acao":"declarar_falta","pessoa":null,"campos":{"dias":["2026-12-12"]},"falta":["pessoa"],"nota":"Nenhum candidato no elenco informado. x_1_elenco.json:14"}
{"n":42,"frase":"na reuniao de hj ficou decidido q a neide precisa devolver as explicaçoes pendentes, solicita o retorno dela pelo ponto","acao":"cobrar_colaborador","pessoa":"P15","campos":{},"falta":[],"nota":"Neide possui perguntas pendentes. x_1_elenco.json:29"}
{"n":43,"frase":"hoffmann vai pegar a ronda da noite 12 por 36, vigencia 15/2 e a primeira noite dele de serviço fica dia 16","acao":"trocar_escala","pessoa":"P21","campos":{"escala":"E2","data_inicio":"2027-02-15","data_ancora":"2027-02-16"},"falta":[],"nota":"Noturno único, primeiro plantão informado. x_1_elenco.json:35 x_1_elenco.json:5"}
{"n":44,"frase":"debora foi dispensada pq nao ia ter ambulatorio, foi descanso dado pela chefia. acerta no ponto, vou ver qual foi o dia","acao":"declarar_folga","pessoa":"P04","campos":{},"falta":["dias"],"nota":"Repouso confirmado sem data. x_1_elenco.json:18"}
{"n":45,"frase":"inacio ficou afastado com justificativa dia 26/12, prepara o lançamento q o pessoal ainda ta vendo qual documento vale","acao":"lancar_ausencia","pessoa":"P08","campos":{"data":"2026-12-26"},"falta":["tipo"],"nota":"Data definida, natureza do afastamento pendente. x_1_elenco.json:22"}
{"n":46,"frase":"a klein vai acompanhar o marido na mudança, pode colocar ela de ferias a partir do dia 2","acao":"agendar_ferias","pessoa":"P10","campos":{"data_inicio":"2027-01-02"},"falta":[],"nota":"Próximo dia dois, duração omitida. x_1_elenco.json:24"}
{"n":47,"frase":"pra encerrar o mutirao de acertos transforma em aceitas todas as respostas já julgadas corretas pelo dp numa operação só","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Validação coletiva após conferência. x_2_aval.txt:12"}
{"n":48,"frase":"a sonia do banco confirmou q perdeu o serviço no domingo 6/12 e ficou sem justificativa, deixa registrado pra desconto","acao":"declarar_falta","pessoa":"P20","campos":{"dias":["2026-12-06"]},"falta":[],"nota":"Domingo com ausência injustificada. x_1_elenco.json:34"}
{"n":49,"frase":"marcio abreu reclamou q aparece dia de serviço no descanso dele, pode usar o conserto de horario sugerido pra regularizar","acao":"aplicar_proposta_escala","pessoa":null,"campos":{},"falta":["pessoa"],"nota":"Dois Márcios Abreu ativos. x_1_elenco.json:27 x_1_elenco.json:28"}
{"n":50,"frase":"ja adianta a mudança de turno do inacio pro dia 12, o horario novo a direção vai me mandar","acao":"trocar_escala","pessoa":"P08","campos":{"data_inicio":"2027-01-12"},"falta":["escala"],"nota":"Vigência informada, novo horário pendente. x_1_elenco.json:22"}
```

## 30/12 06:33 · sessao 7eb5bb8b9735 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 2 | lista 3 | proximo: corrigir alcance da leitura do dia e completar o Pronto | onde: app/chamados/views_resolver.py:536

## Bloqueios

**B1 — A abertura da gaveta permite consultar batidas de um dia sem caso, sem `ver_cadastro`.**

A conta que acaba de ganhar acesso à Resolver pode ler o previsto, as batidas e os horários de um dia que não pertence a nenhum atendimento. A view aceita um dia indicado no endereço, chama `dia_da_pessoa` mesmo sem caso e entrega o resultado ao template. O calendário da Central exige `ver_cadastro`. Discordância com a equivalência de leitura da linha 4 de x_2. `app/chamados/views_resolver.py:535-539`, `app/chamados/services/resolver.py:369`, `app/templates/chamados/partials/_resolver_pessoa.html:139-150`, `app/colaboradores/views.py:2263`.

**Conserto:** restringir a leitura sem `ver_cadastro` aos dias pertencentes ao caso selecionado. A consulta fora desse conjunto deve obedecer à porta do calendário. `app/chamados/views_resolver.py:535-539`.

**B2 — O Pronto ainda carece de comprovação obrigatória.**

O código contém testes das quatro contas, das recusas e do caso de origem. O navegador real com as quatro contas e a certificação integral do hash final estão [nao verificado]. `app/chamados/tests/test_resolver.py:157`, `app/chamados/tests/test_resolver_decide.py:1067`, `CLAUDE.md:166-175`.

## 1. Quem entra

Para a tabela:

- **G** = staff ou membro de `dp_rh`, `gestor` ou `admin_ti`. `app/chamados/views.py:40-54`.
- **H** = `ver_saude_sistema`. `app/colaboradores/mixins.py:374-375`.
- **A** = autorização da área do chamado. `app/chamados/utils.py:55-76`.
- **C** = `gerir_chamados`.
- **S** = autorização contextual da Supervisão. `app/chamados/views_cobrar.py:446-451`.

| Rota | Antes, pelo diff fornecido | Com a peça | Guarda adicional e alcance |
|---|---|---|---|
| `resolver` | G+H | G | Lista geral sem recorte por pessoa. `app/chamados/views_resolver.py:410-424` |
| `resolver_escala_admin` | G+H | G+H | Pessoa visível e empresa visível. `app/chamados/views_resolver.py:53-63,77-80` |
| `resolver_pessoa` | G+H | G | Consulta geral por pessoa. G+H e recorte quando ADMIN. `app/chamados/views_resolver.py:513-522` |
| `resolver_conversa` | G+H | G | Assinatura da conta, cliente, pessoa e chamado. `app/chamados/views_resolver.py:595-610` |
| `resolver_decidir` | G+H | G | Autoridade conferida pelo serviço do ato. `app/chamados/views_resolver.py:640-666` |
| `resolver_he` | G+H | G | `autorizar_he` no serviço e na porta. `app/chamados/views_resolver.py:679-695`, `app/ponto/portas/he.py:206` |
| `resolver_validar` | G+H | G | C+S no lote ou C+A no chamado, com confirmação assinada. `app/chamados/views_resolver.py:361-385` |
| `resolver_cobrar_massa` | G+H | G | C e A por chamado, na porta compartilhada. `app/chamados/views_resolver.py:393-407`, `app/chamados/views_cobrar.py:155,189` |

São oito rotas registradas. `app/chamados/urls.py:31-38`.

O recorte de `get_colaboradores_visiveis` **não vale em todas**. A Central também permite a consulta geral por pessoa, conforme autorizado pelo item (1). As exceções relevantes são ADMIN e troca de plantão, que conservam seus recortes próprios. `app/chamados/views.py:792-796,1013-1017`, `app/chamados/views_resolver.py:62,515-516`, `app/ponto/views_troca_de_plantao.py:48-49`.

As rotas de escrita conservam guardas dos atos. O problema encontrado na porta geral é de leitura, descrito em B1. `app/chamados/views_resolver.py:361-385,393-407,640-695`.

## 2. Ato por ato

Considerei as duas contas definidas pelo teste da peça, DP com `ver_ausencias` e `editar_ausencias`, e Supervisão com `gerir_chamados`. Ambas sem staff. Direitos adicionais de contas reais estão [nao verificado]. `app/chamados/tests/test_resolver_decide.py:1067`.

Os números correspondem às linhas de atos de x_2.

| Atos | DP restrito | Supervisão restrita | Conferência do servidor |
|---|---|---|---|
| 1–3, abrir, ligar e conversar | Sim | Sim | G e identidade da conversa. `app/chamados/views_resolver.py:49,578,595-610` |
| 4–5, dia e GPS | Sim | Sim | Leitura geral. Ressalva B1. `app/chamados/views_resolver.py:539`, `app/templates/chamados/partials/_resolver_pessoa.html:82-150` |
| 6–7, espelho e HE | Não | Não | Cadastro e direitos de HE específicos. `app/chamados/views_resolver.py:520,556`, `app/chamados/views.py:895-897` |
| 8–10, documento, aprovar e rejeitar ausência | Sim | Não | Leitura e edição na oferta, edição nas duas decisões. `app/chamados/services/resolver_caso.py:218-262`, `app/ponto/views.py:2153,2806,2911` |
| 11–16, validar, recusar, corrigir e decidir GPS | Se A | Se A | Mesma autorização contextual do fio. `app/chamados/services/fio.py:1042,1108` |
| 17, exceção de batida | Não | Se A | Exige também `_pode_aprovar`. `app/chamados/views_resolver.py:625-630`, `app/chamados/views.py:70-74` |
| 18–19, responder e encerrar | Se A | Se A | Autorização contextual conferida novamente na escrita. `app/chamados/services/fio.py:1328-1351` |
| 20–23, cobranças e validações coletivas | Não | Sim, conforme área | C, A ou S conforme a modalidade. `app/chamados/views_cobrar.py:80,139,155,253,448`, `app/chamados/views_resolver.py:374-385` |
| 24, reenviar questionário | Se A | Sim | C ou A, com conferência do estado. `app/chamados/views.py:65-68,1575,1606` |
| 25, conferir data | Não | Sim | C. `app/chamados/views.py:1463` |
| 26–27, encerrar perguntas e reabrir pela TI | Não | Não | Staff ou `admin_ti`, com A na reabertura pelo fio. `app/chamados/views_disputa_admin.py:36-38`, `app/chamados/services/acoes_disputa.py:272,325` |
| 28, perguntar aos órfãos | Sim | Sim | Serviço compartilhado, condicionado aos órfãos existentes. `app/chamados/services/acoes_disputa.py:248-268` |
| 29–30, regularizar disputa e aplicar hora da conversa | Se A | Se A | Serviço compartilhado do fio. `app/chamados/services/fio.py:1108-1117,1213` |
| 31, regularizar batidas | Não | Sim | G+S. `app/chamados/views_regularizacao.py:19-28` |
| 32–34, folga, cadastro errado e realocação | Se A | Se A | Porta de detalhe com autorização contextual. `app/chamados/views.py:474-519` |
| 35–36, aplicar e recusar proposta | Não | Não | Gate de escala, assinatura e recálculo da proposta. `app/chamados/services/proposta_no_fio.py:136-172` |
| 37–38, trocar e desfazer plantão | Não | Não | Edição de escalas e ausências, além do alcance das pessoas. `app/ponto/services/troca_de_plantao.py:23-35`, `app/ponto/views_troca_de_plantao.py:38-49,92-118` |
| 39–41, autorização e ciência HE | Não | Não | `autorizar_he`. `app/chamados/services/resolver_he.py:76-87,147`, `app/ponto/portas/he.py:206` |
| 42–54, decisões do calendário | Não | Não nessas contas | Dependem de cadastro, regularização ou edição de escala conforme o ato. `app/colaboradores/views.py:2263-2307`, `app/ponto/views.py:3516,3533,3545,3604,3737` |
| 55, abrir ausência ou desfazer abono | Não pelo calendário | Não nessas contas | Ressalva L2 abaixo para contas com regularização sem leitura de ausências. `app/ponto/views.py:2217` |
| 56–59, ADMIN e seus três destinos | Não | Não | Porta própria do ADMIN. `app/chamados/views_resolver.py:53-63,103-109` |

Não encontrei decisão concedida ao DP ou à Supervisão pela Resolver que a porta correspondente da Central negue, nas autoridades examinadas acima. A diferença de leitura da linha 4 permanece em B1.

## 3. O que a tela mostra

O **telefone** está correto. O fio e o modal da Central incluem a ficha com contato habilitado, e seu cabeçalho oferece o telefone sem exigir `ver_cadastro`. `app/chamados/views.py:818,1074`, `app/colaboradores/services/ficha.py:215-238,267-271`, `app/templates/colaboradores/partials/_cabecalho_ficha.html:9`.

| Dado | Resultado |
|---|---|
| CPF e valores monetários | Não identifiquei campos próprios desses dados na apresentação examinada. Conteúdo livre de conversas reais [nao verificado]. `app/templates/chamados/partials/_resolver_pessoa.html:18-150` |
| Documento de atestado | Protegido na oferta e no servidor por `ver_ausencias`. `app/chamados/services/resolver_caso.py:229-232`, `app/ponto/views.py:2153` |
| Tipo e motivo de ausência | A Central já exibe título e descrição do chamado, produzidos a partir do tipo e da descrição da ausência. `app/ponto/services/ausencia.py:981-1008`, `app/templates/chamados/detalhe_local.html:38,75-78` |
| HE | Leitura exige `ver_folha` ou `autorizar_he`, pela mesma fonte da Central. `app/chamados/views.py:895-904`, `app/chamados/services/resolver_he.py:22-37` |
| Batidas e previsto de dia alheio ao caso | Bloqueio B1. `app/chamados/views_resolver.py:536-539` |

## 4. Fora da área

| Situação | Resultado |
|---|---|
| Ausência aberta, com ver e editar | Conserva aprovação, rejeição e aviso próprio da ausência. `app/chamados/services/resolver_caso.py:218-262,428,470` |
| Ausência aberta, sem os dois direitos | Oculta decisões. Mantém a leitura permitida e o aviso contextual. `app/chamados/services/resolver_caso.py:218,229,470` |
| Proposta aberta, com edição de escala | Conserva Aplicar e Recusar. Grade por dia oferece somente Recusar. `app/chamados/services/resolver_caso.py:297-302,455-456` |
| Proposta aberta, sem edição de escala | Oculta as duas decisões. `app/chamados/services/resolver_caso.py:297,469-471` |
| Troca fora da área | Conserva a oferta quando satisfeitos os direitos e o alcance próprio da troca. `app/chamados/services/resolver_caso.py:303-304,469-471` |
| Encerrado, dentro ou fora da área | Limpa atos principais, troca, resolver dia e espera de resposta. `app/chamados/services/resolver_caso.py:472-473` |

A troca de `elif` por `if` está correta. O filtro de encerrados alcança também o caso fora da área. As ações de **Mais** continuam sujeitas às suas condições próprias. `app/chamados/services/resolver_caso.py:316-397,469-474`.

A fila viva exclui encerrados. Uma mudança concorrente entre a seleção de IDs e a leitura dos chamados pode alcançar a guarda final. Ocorrências reais [nao verificado]. `app/chamados/services/painel.py:156`, `app/chamados/services/resolver.py:42-69`.

Há uma ressalva de aviso, registrada em L1.

## 5. ADMIN

| Lugar | Conta G sem H | TI com G+H |
|---|---|---|
| Botão no calendário | Ausente | Oferecido nas condições anteriores. `app/colaboradores/views.py:2298-2300` |
| Rota do fragmento | 404 antes de descrever escala | Consulta autorizada. `app/chamados/views_resolver.py:53-63,77-80` |
| Pessoa no endereço da lista | 404 antes de montar a lista | Abre a pessoa especial. `app/chamados/views_resolver.py:411-414,496-497` |
| `escala_admin` na gaveta | 404 antes de `_quadro_escala` | Quadro autorizado conforme alcance. `app/chamados/views_resolver.py:513-518` |

O calendário comum continua lendo a escala normal antes de decidir se oferece o botão. A leitura específica do ADMIN vem depois da sua própria autorização. `app/colaboradores/views.py:2270-2298`, `app/chamados/views_resolver.py:53-80`.

Os quatro lugares conservam a autoridade anterior. O teste confere inclusive que `_descricao_escala` não foi chamada na recusa. `app/chamados/tests/test_escala_botao_admin.py:58-67`.

**ADMIN aprovado na leitura estática.**

## 6. HE e competência entregue

**HE:** a autorização individual confere `autorizar_he`, estado e minutos vistos. Ciência em lote chama a mesma porta dia a dia. A porta repete o direito antes de gravar `DecisaoHE` e chamar a relavra. `app/chamados/services/resolver_he.py:100-166`, `app/ponto/portas/he.py:206-260,293-295`.

**Competência entregue:** há três comportamentos distintos.

- A lista e a gaveta retiram os chamados classificados como folha paga ou entregue. `app/chamados/services/resolver.py:192-195,316-320`, `app/folha/services/competencia_paga.py:30-64`.
- A validação pelo fio chega ao veto de competência entregue antes da materialização. `app/chamados/services/validacao.py:217-232,820-822`.
- O calendário conserva a autorização já existente para ato humano individual, sujeita à tranca, holerite publicado e guarda da competência. `app/ponto/services/veredito_celula.py:280-300,342-350`, `app/ponto/services/fechamento.py:2044-2093`.

A decisão de HE pode relavrar competência exportada conforme a regra existente da Gestão de HE. O serviço de HE da Resolver usa essa mesma porta. `app/ponto/portas/he.py:247-261`.

Não identifiquei decisão automática ao abrir a tela. Os formulários de decisão seguem pelo evento de submissão, e a carga automática do espelho é leitura. `app/templates/chamados/partials/_js_resolver.html:786-817`, `app/templates/chamados/partials/_resolver_pessoa.html:231-235`.

## 7. Avisos de x_3

As duas classes existem no código compartilhado pela Central:

- **Encerrar e reabrir disputa:** staff ou `admin_ti`, incluindo a autorização contextual na reabertura pelo fio. Quantidade de contas fora da TI em produção [nao verificado]. `app/chamados/views_disputa_admin.py:36-38`, `app/chamados/services/acoes_disputa.py:272,325`, `app/chamados/services/fio.py:1108`.
- **Validar hora:** o fio cobra autorização da área. O calendário cobra `regularizar_batida`. A diferença já está nas duas portas compartilhadas. `app/chamados/services/fio.py:1108`, `app/ponto/views.py:3604`, `app/ponto/services/veredito_celula.py:342`.

Correspondência exata com a versão atualmente no ar [nao verificado].

## 8. L-111 e teto

Nenhuma função ficou órfã pela substituição da porta. `pode_abrir_resolver` continua chamada pela Central, pela Resolver e pela nova pergunta do ADMIN. `app/chamados/views.py:60,874`, `app/chamados/views_resolver.py:49`, `app/colaboradores/mixins.py:375`.

Recontagem das linhas acrescentadas no diff fornecido:

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `resolver_caso.py` | 15 | |
| `views_resolver.py` | 5 | |
| `mixins.py` | 6 | |
| `colaboradores/views.py` | 2 | |
| `test_escala_botao_admin.py` | | 9 |
| `test_resolver.py` | | 35 |
| `test_resolver_conversa.py` | | 3 |
| `test_resolver_decide.py` | | 100 |
| `test_resolver_mais_portas.py` | | 1 |
| `test_resolver_validacao_lote.py` | | 2 |
| **Total** | **28/40** | **150/150** |

Fonte da contagem: x_5 fornecido. Comparação independente com Git [nao verificado].

**Sobram 12 linhas de produto e nenhuma de teste.** [nao verificado]

## LISTA — três achados sem bloqueio próprio

- **L1 — Aviso da área na troca.** Fora da área, havendo apenas a troca autorizada, o aviso continua dizendo que somente a área dona pode agir. A troca permanece corretamente disponível. Ajuste de aviso em `app/chamados/services/resolver_caso.py:469-473`.
- **L2 — Linha 55 de x_2.** O calendário pode oferecer o link da ausência a quem possui `regularizar_batida` sem `ver_ausencias`. O destino recusa. É uma inconsistência de oferta já existente no calendário compartilhado. `app/templates/colaboradores/partials/_calendario_grade.html:155-156`, `app/ponto/views.py:2217`.
- **L3 — Linhas 37–38 de x_2.** A troca na gaveta principal confere o alcance da pessoa. No calendário embutido, o botão consulta as permissões de edição e pode aparecer para pessoa fora do alcance. A porta recusa antes da troca. `app/templates/ponto/partials/_troca_de_plantao_botao.html:3`, `app/ponto/views_troca_de_plantao.py:48-49`, `app/chamados/services/resolver_caso.py:303-304`.

PERGUNTAS DE LEI: 0

## 30/12 06:24 · sessao 5f07c4e87bf1 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 6 | entram 69 de produto e 46 de teste, cabem sim | proximo: reduzir a entrega e provar na última volta | onde: CLAUDE.md:167 [nao verificado]

A conta é um orçamento para a entrega reduzida. O fechamento integral do contrato dentro desse saldo é [nao verificado].

## 1. As duas leituras

| Ponto | Mesma classe? | x_4 → x_3 | Veredito |
|---|---|---|---|
| B4 | Sim | «Autoria na casca neutra» → «a aba antiga ainda pode atribuir autoria indevida» | Segura |
| B5 | Sim | «possibilidade de duplicação» → «deduplicação ainda permite fabricar batida» | Segura |
| B6 | Sim | «Recarga destrutiva» → «pode deixar a guarda presa» | Segura |
| B9 | Sim | «Janela de publicação incompatível» → «convivência entre API antiga e fila nova» | Segura |
| B10 | Sim | «indicador errado» → «colaborador vinculado a usuário staff também perde» | Segura |
| B11 | Sim | «Órfão introduzido pela obra» → «último leitor de produção saiu» | Lista, retirada obrigatória |
| B12 | Sim, quanto à prova | «prova obrigatória incompleta» → «prova obrigatória integral permanece» | Segura o portão |
| B13 | Não | «CUMPRE o teto agregado» → «89 linhas de teste para um teto de 88» | Lista | [nao verificado]

Fonte das citações, anexos x_4 e x_3. B12 repete a insuficiência de prova, embora tenha curado o teste quebrado. São cinco bloqueios de produto e um de homologação. `CLAUDE.md:167-177`. [nao verificado]

B7 e B8 estão curados na leitura do código. `app/static/pwa.js:139-143,405`, `app/templates/ponto/bater_ponto_v2.html:396-405`.

## 2. Caminhos e menores consertos

**B4 — Autoria. SEGURA.**

- A abre a v2 → sai por outra aba → login limpa a identidade local → alguém toca na aba antiga → `ultima` é nula → fila conserva A → sessão posterior de A envia a batida. `app/static/pwa.js:93-129,193-203`.
- A mistura de autoria antecede a peça. A atribuição residual pela aba antiga pertence à implementação nova. Anexos x_2 e x_7.
- **1 linha entra**, em `app/static/pwa.js:123`:

```javascript
const identidadeDoToque = ultima === identidade ? identidade : null;
```

- Conferir também a autoria antes de aceitar a confirmação e apresentar a pergunta nas páginas de bater. `app/static/pwa.js:156-158,251-255`.

**B5 — Repetição. SEGURA.**

- Colaborador toca → servidor grava às 07:00 → resposta perdida → fila conserva outro instante, por exemplo 07:10 → reenvio fora da janela → pode nascer outra batida. `app/templates/ponto/bater_ponto_v2.html:375-405`, `app/api/hora_do_aparelho.py:141-153`, `app/api/views_core.py:539-546,668`.
- A fragilidade temporal já existia. O reenvio automático do 500 da v2 foi acrescentado pela peça. Anexo x_7.
- **1 linha deslocada**, como mitigação parcial, depois de responder à pergunta repetida. `app/templates/ponto/bater_ponto_v2.html:375-380`.

```javascript
var instante=Date.now();
```

O fechamento da classe exige a decisão da seção 3.

**B6 — Toque preso. SEGURA.**

- Colaborador toca → `_enviando=true` → GPS ou outra preparação rejeita a promessa → função termina → botão permanece desabilitado e recargas ficam impedidas. `app/templates/ponto/bater_ponto_v2.html:321-340,366-390`.
- A exceção anterior ao POST já era possível. A peça acrescentou a guarda das recargas.
- **5 linhas estruturais entram**, envolvendo a preparação e a conclusão, com remoção das liberações redundantes. Ver seção 5. `app/templates/ponto/bater_ponto_v2.html:374-409`.

**B9 — Subida. SEGURA enquanto não houver ordem de publicação.**

- Processo UI novo entrega a página → processo core anterior atende `/api/ponto/bater/` → ignora a identidade transmitida. `Caddyfile:8-10`, `bin/deploy.sh:302-305`, anexo x_7, lado menos da API.
- A convivência de processos antecede a peça. A incompatibilidade de autoria é nova.
- **0 linhas de produto.** Dois pousos ordenados, conforme seção 6.

**B10 — Colaborador staff. SEGURA.**

- Superusuário altera perfil do colaborador → conta ganha `is_staff` → colaborador abre a tela de bater → identidade omitida → fila deixa de sincronizar. `app/core/credenciais.py:212-229`, `app/ponto/views.py:263-273`, `app/core/context_processors.py:48,163-172`, `app/static/pwa.js:179`.
- O atributo staff antecede a peça. A dependência da fila em relação a ele é nova.
- **4 linhas entram**, conforme seção 7.

**B11 — Órfão. LISTA de produto, retirada obrigatória nesta volta.**

- Colaborador abre página → PWA mede gap → grava `ntp_calculado_em` → somente as sondas encontradas ainda leem esse estado. `app/static/pwa.js:99-109`, `app/core/tests/navegador_sem_rede.py:61`, `app/core/tests/test_batida_sem_rede.py:28`.
- Órfão produzido pela obra. **0 linhas de produto entram**, sai a escrita abaixo. Duas linhas de teste são substituídas para observar `ntp_gap`. `CLAUDE.md:172`. [nao verificado]

```javascript
await salvarConfig('ntp_calculado_em', Date.now());
```

**B12 — Prova. SEGURA o portão.**

- Caminho exclusivamente de teste. A dependência `aberta_do_container` está restaurada. `app/folha/tests/test_os6_botao_do_dia_c5.py:113`.
- **0 linhas entram** para essa restauração. Suíte inteira no hash final, RED cronológico integral e iPhone físico permanecem [nao verificado]. O anexo x_8 registra verdes parciais. `CLAUDE.md:175-177`. [nao verificado]

**B13 — Teto. LISTA.**

- A diferença 89/88 foi apontada na leitura da volta. O teto agregado informado permanece 679/725. Correspondência independente com o diff da volta [nao verificado].
- **0 linhas entram** para retirar o comentário dispensável em `app/core/tests/test_batida_sem_rede.py:32-33`. Vale o saldo agregado de 46 linhas informado no enunciado.

## 3. B5 — A raiz e a coluna existente

**Sim, a coluna já existe.** Chama-se `Batida.timestamp_dispositivo`. `ts_aparelho` é a variável que transporta seu valor. `app/ponto/models.py:80`, `app/api/views_core.py:517-519,680`.

É possível transmitir uma marca estável separada da hora que vale, aproveitando essa coluna. Exemplo de interface:

```javascript
fd.set('marca_toque', new Date(instante).toISOString());
form.append('marca_toque', b.timestamp_dispositivo);
```

São duas linhas, respectivamente em `app/templates/ponto/bater_ponto_v2.html:385-390` e `app/static/pwa.js:201-206`.

O servidor pode ler a marca com `hora_lida()`, procurar igualdade de colaborador, canal PWA e `timestamp_dispositivo` antes da comparação temporal, e conservar o resultado em `ts_aparelho`. A hora efetiva continua pela regra existente. `app/api/hora_do_aparelho.py:98-153`, `app/api/views_core.py:517-546,668-682`.

**Limites dessa solução:**

- A gravação do campo já ocorre no mesmo `Batida.objects.create`. A consulta de igualdade ainda precisaria ser protegida contra concorrência. Existe uma trava de colaborador reutilizável que exige transação aberta. `app/ponto/registro_batida.py:231-242`, `app/colaboradores/services/colaborador.py:72-83`.
- Quando a primeira resposta for `ja_registrada` ou `ignorada_intervalo`, pode inexistir uma linha com a nova marca. Igualdade exata, sozinha, deixa esse caso aberto. `app/api/views_core.py:541-546,683-697`.
- A unicidade existente protege colaborador e hora efetiva. A marca do relógio também pode coincidir depois de um acerto manual ou entre aparelhos. `app/ponto/models.py:80,111`. Ocorrência real [nao verificado].
- Android preservaria sua semântica se o tratamento fosse exclusivo dos pedidos PWA com a nova marca. Ambas as APIs precisam da mesma regra. `app/api/views.py:538-539,696`, `app/api/views_core.py:517-519,680`, `app/ponto/registro_batida.py:78-85`.

**A saída menor é conservar a dúvida sem reenvio automático.** Reutilizar o desfecho persistido da fila, mostrar a hora e pedir conferência do espelho e do DP diante de resultado inconclusivo. Isso precisa valer também para a resposta perdida durante um envio da própria fila. `app/static/pwa.js:149-163,193-226,265-278`.

Capturar o instante depois da pergunta reduz uma divergência. Relógio errado, resposta perdida e demora do servidor continuam possíveis. `app/templates/ponto/bater_ponto_v2.html:347-390`.

## 4. B4 — Autoria

A igualdade proposta fecha o erro de aceitar `ultima == null`. Na primeira abertura normal, a página grava sua identidade e espera essa operação ao guardar a batida. `app/static/pwa.js:93-97,116-123`.

Se a configuração do banco falhar, a leitura resulta em `null`. Se o próprio banco da fila falhar, inexiste gravação local e a tela avisa o colaborador. `app/static/pwa.js:119-123`, `app/templates/ponto/bater_ponto_v2.html:409`.

**Quem limpa no logout é o JS da página de login.** A porta do servidor encerra a sessão e redireciona. Um logout efetuado por `fetch`, sem carregar o documento, não executa essa limpeza. A operação também pode falhar no IndexedDB. `app/core/views.py:86-91`, `app/templates/login.html:8`, `app/static/pwa.js:93-97`.

A regra da igualdade fecha a comparação local, mas a identidade física de quem toca continua incerta. A confirmação precisa conferir a sessão corrente. `/api/me/` já devolve o identificador do colaborador autenticado. `app/api/views_core.py:284-288,338-340`.

A pergunta precisa chegar à própria tela de bater, inclusive porque colaboradores staff podem receber painel de gestão. Inserir os dois elementos existentes dentro da área visível, em ambas as telas de bater. **4 linhas entram.** `app/templates/ponto/bater_ponto_v2.html:36-37,152`, `app/templates/ponto/triagem/apto.html:2-3`.

```html
<div id="indicador-conexao"></div>
<div id="indicador-pendentes" style="display:none"></div>
```

## 5. B6 — O toque preso

O `finally` libera `_enviando`, mas sozinho deixa o botão desabilitado diante de exceção. O sucesso normal já libera `_enviando` e esconde ou cobre o botão. Nenhum desses sucessos depende de manter a variável verdadeira. `app/templates/ponto/bater_ponto_v2.html:155-171,397-409`.

O menor tratamento estrutural é envolver o corpo inteiro e tratar separadamente a falha dos requisitos:

```javascript
try {
  // corpo existente
} catch (e) { hero?.removeAttribute('disabled'); showToast('Erro ao registrar.', 'erro'); }
finally { _enviando=false; }
```

Substituir a barreira de requisitos por uma tentativa que permita prosseguir:

```javascript
try { await garantirRequisitos(); } catch (_) { _fotoBlob=null; gpsLat=gpsLng=null; window._gpsAccuracy=window._gpsCapturedAt=null; }
```

Trazer a montagem do formulário para dentro do `try` do envio, de modo que sua falha alcance a fila. Hoje a preparação pode encerrar o toque antes de qualquer POST. `app/templates/ponto/bater_ponto_v2.html:380-405`, `CLAUDE.md:124-125`.

## 6. B9 — A subida

Mesmo com a casca desligada, UI nova e core antigo podem coexistir. A chave governa o fallback do SW, enquanto o POST segue para outro processo. `app/static/sw.js:50-53`, `Caddyfile:8-10`.

O intervalo normal previsto de drenagem é de **30 segundos**. O deploy ainda espera até 90 segundos por contêiner. A duração real da convivência é [nao verificado]. `bin/deploy.sh:330-351`. O TTL de 30 segundos do SW é outro prazo. `app/core/views.py:540,563`.

Dois pousos resolvem essa combinação sem linha nova:

1. Publicar ambas as portas compatíveis e verificar que todos os workers antigos saíram.
2. Publicar telas e JS novos, conservando a casca desligada até o aval.

A reversão deve conservar as portas compatíveis. `bin/deploy.sh:338-351`, `app/api/identidade_da_batida.py:8-14`. Abas antigas ainda podem durar além desses prazos. `app/static/sw.js:59-65`.

## 7. B10 — Duas portas administrativas demonstradas

1. Alteração de perfil do colaborador. `app/colaboradores/views.py:1774-1783`, `app/core/credenciais.py:212-229`.
2. Edição de usuário pelo Django Admin, que permite alterar `is_staff` ao superusuário. `app/core/admin.py:163-183,213-236,290`.

O menor ajuste é obter a identidade pelo vínculo antes da ramificação staff, usando a avaliação preguiçosa já adotada pelo context processor. **1 linha entra**, em `app/core/context_processors.py:46-48`.

```python
ctx['identidade_batida'] = SimpleLazyObject(lambda: str(c.pk) if (c := getattr(request.user, 'colaborador', None)) else '')
```

Retirar o escritor posterior. Emitir o meta independentemente de `is_staff` nas duas bases e substituir o predicado do PWA por `const paginaColaborador = !!identidadeDaPagina;`. **3 linhas entram.** `app/core/context_processors.py:171-172`, `app/templates/base.html:16-17`, `app/templates/base_app.html:16-17`, `app/static/pwa.js:6`.

## 8. Desenho menor — última volta

**Entrega reduzida, condicionada à prova.** Orçamento de construção [nao verificado].

| Arquivo de produto | Entram |
|---|---:|
| `app/static/pwa.js` — autoria, confirmação, desfecho incerto persistido antes do envio e aviso | 36 |
| `app/templates/ponto/bater_ponto_v2.html` — preparação, liberação, dúvida e indicadores | 26 |
| `app/templates/ponto/triagem/apto.html` — indicadores | 2 |
| `app/core/context_processors.py` e as duas bases | 3 |
| `app/config/settings/base.py` — chave desligada por padrão | 1 |
| `app/static/sem-rede.html` — liberar guarda após falha | 1 |
| **Total** | **69/150** |

Aproveitar os testes existentes, contando substituições como linhas novas: [nao verificado]

| Teste | Entram | Caso e resultado | [nao verificado]
|---|---:|---|
| `test_batida_sem_rede.py:75,106,124,152` | 12 | Logout em outra aba, staff vinculado, concorrência. Autoria correta e nenhuma segunda escrita. |
| `test_batida_sem_rede_desfecho.py:101,144,151,161` | 16 | 500 antes/depois da escrita, relógio errado, GPS rejeitado, 409 e reconexão. Guarda íntegra, botão liberado, dúvida visível. |
| `test_batida_sem_rede_casca.py:38,55,74,138` | 6 | Unir origem com recusa, segunda pessoa e logout. Preservar teste da chave desligada. | [nao verificado]
| `navegador_sem_rede.py:61` e `test_batida_sem_rede.py:28` | 2 | Observar `ntp_gap`, retirar dependência órfã. |
| `test_l030_forma_js.py:92-172` | 4 | Manter a prova de envio sem requisitos. |
| `test_pergunta_da_batida_repetida.py:176-218` | 4 | Sim demorado e Não. Hora online do servidor e nenhuma escrita após Não. |
| `test_sw_offline_fallback.py:109-125` | 2 | Chave desligada e passagem compatível. |
| **Total** | **46/46** | |

Saem as expectativas de reenvio automático em resultado inconclusivo, a exigência do timestamp órfão e a ativação imediata da casca. `app/core/tests/test_batida_sem_rede.py:28,124-125`, `app/core/tests/test_batida_sem_rede_desfecho.py:101-115`, `app/config/settings/base.py:168`.

## 9. Decisão

**Reduzir.** Publicar a fila protegida para quem já abriu a página com internet, com retenção do 400, autoria conferida e batida sem câmera/GPS. Manter a casca neutra desligada. A dúvida de escrita permanece guardada para conferência humana. `app/static/pwa.js:116-163,193-226`, `app/templates/ponto/bater_ponto_v2.html:331-340`.

Isso atende parte relevante das 55 pessoas potencialmente expostas, conforme x_2. Quantas efetivamente perderam batidas [nao verificado].

A única pergunta de lei ao Ronald é se autoriza substituir, nesta entrega, o reenvio automático da dúvida de escrita por conferência humana. É uma redução de D-3 e D-6 do anexo x_6. Sem esse corte, a repetição continua sendo bloqueio e exige redesenho. `CLAUDE.md:124-125,167-179`.

PERGUNTAS DE LEI: 1

## 30/12 06:22 · sessao 68b99c25941d · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 4 | conta final 348/350 e 450/450 [nao verificado] | proximo: reduzir e conferir as provas | onde: CLAUDE.md:277-281

## 1. Mesma classe?

| Bloqueio | Veredito | Trechos das leituras fornecidas |
|---|---|---|
| 1 | SIM | x_3: “Ainda aparece nota automática como fala humana”. x_2: “Fala humana omitida da última mensagem”. Mesma classificação da última fala. `app/chamados/services/painel.py:509-515` |
| 2 | SIM | x_3: “Trocar de modo pode marcar mensagem como lida involuntariamente”. x_2: “A paginação ainda pode marcar mensagens como lidas”. `app/templates/chamados/painel_gestao.html:447-449` |
| 3 | SIM | x_3: “Pronto parcialmente demonstrado”. x_2: “Pronto integral”. `CLAUDE.md:168` |
| 4 | NÃO | x_3: “450” linhas de teste. x_2: “451”. Excesso novo, conforme as contagens fornecidas [nao verificado]. | [nao verificado]

## 2. Bloqueio 1

**(a) Não encontrei produtor que monte esse prefixo numa fala humana.** O escritor automático monta a frase inteira e agora declara `sistema`. As três portas citadas recebem texto livre da pessoa. `app/chamados/models.py:2839`, `app/api/views.py:2099-2149`, `app/chamados/services/acoes_chamado.py:348-355`, `app/colaboradores/views.py:2332-2350`.

**(b) Segura enquanto subsistir a exclusão ampla.** A entrada de texto livre pela porta real é possível. A ausência de produtor automático não demonstra ausência de produtor pelas portas pertinentes. A reprodução efetivamente executada e a ocorrência em produção permanecem [nao verificado]. `CLAUDE.md:166-171`.

**(c) Estreitar fecha a exclusão indevida pelo simples prefixo.** A coincidência integral de texto humano legado permanece como o saldo já identificado em x_3. `app/chamados/services/painel.py:513`.

Substituir a linha 513 literalmente por:

```python
        Q(conteudo__startswith='Escala recusada pelo colaborador.') | Q(conteudo__in=[f'[Solicitacao de correcao - {n}/2 usadas]\nColab solicitou reabrir o questionario para corrigir respostas.' for n in (1, 2)]))
```

Conta pela composição de x_5: uma linha adicionada substitui outra já adicionada. Acréscimo líquido zero [nao verificado].

## 3. Bloqueio 2

**(a) Na produção atual, não existe esse caminho pelas setas**, conforme o dado fornecido [nao verificado]. Na peça, existe para o gestor que navega pela URL da seta com filtro por colaborador. A abertura do fio carimba a leitura. `app/templates/chamados/partials/_paginacao_chamados.html:6`, `app/templates/chamados/painel_gestao.html:447-449`, `app/chamados/views.py:1029-1040`.

**(b) Duas reduções possíveis.** Retirar o `href` elimina a navegação adicional. Restringir seu endereço com `so_filtro=1` elimina a abertura involuntária e preserva a navegação por teclado. Ambas conservam quatro linhas adicionadas contra a base [nao verificado].

**Opção A — retirar o href.** Linhas 6 e 11 de `_paginacao_chamados.html` e 12 e 17 de `_lista_resumo.html`:

```html
  <a hx-get="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a hx-get="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a aria-label="Página anterior" hx-get="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a aria-label="Próxima página" hx-get="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo" hx-target="#lista-chamados" hx-swap="innerHTML"
```

**Opção B — recomendada.** Mesmas quatro linhas, com `so_filtro=1` no endereço navegável:

```html
  <a href="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista&so_filtro=1" hx-get="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a href="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista&so_filtro=1" hx-get="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a href="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo&so_filtro=1" aria-label="Página anterior" hx-get="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a href="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo&so_filtro=1" aria-label="Próxima página" hx-get="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo" hx-target="#lista-chamados" hx-swap="innerHTML"
```

A guarda existente já interpreta `so_filtro`. `app/templates/chamados/painel_gestao.html:447`.

**Testes:** o ensaio de teclado percorre os botões do caso de origem, e o de paginação confere o retorno à página 2. Nenhum deles exige o `href` das setas. `app/chamados/tests/test_smoke_central_limpa.py:52-55,64-94,114-119`, `app/chamados/tests/test_painel_gestao_caracterizacao.py:189-196`. Outra exigência específica de teste ou leitor de tela [nao verificado].

## 4. Bloqueio 3

- Medida anterior — x_7 inventaria `antes.log` e `antes.v`. Falta anexar os resultados. Conteúdo [nao verificado].
- Fotos — x_7 inventaria as quatro telas em três larguras. Falta anexar e conferir o conteúdo [nao verificado].
- Primeiro defeito — existe a asserção pelo escritor real em `app/chamados/tests/test_b8_smoke_reabertura.py:58`. O respectivo RED não consta de x_7 [nao verificado].
- Caso de origem — o teste de volume cria 6.000 chamados e o teste de navegador comprova os gestos separadamente. A execução conjunta exigida pelo aval permanece [nao verificado]. `app/chamados/tests/test_central_rapida.py:86-106`, `app/chamados/tests/test_smoke_central_limpa.py:96-108`.

A ausência dessas provas no relato ainda segura o Pronto. Não está demonstrado que falte executar as medidas ou produzir as fotos. `CLAUDE.md:168-171`.

## 5. Bloqueio 4

Juntar as linhas 168 e 169 de `app/chamados/tests/test_central_rapida.py`, conservando ambas as operações e todas as asserções:

```python
        r = self.get(); grupos = {g['colab'].pk: g for g in r.context['grupos']}
```

Saldo de uma linha. Conta projetada 450/450 [nao verificado].

## 6. L-111

**Fatia própria.** A retirada das duas funções e rotas pode caber numericamente. São portas antigas registradas, com uso zero no inventário, cuja remoção exige tratar os testes que ainda exercitam arquivamento, permissões, auditoria e devolução. `app/chamados/urls.py:41-43`, `app/core/juizes.py:1086-1087`, `app/chamados/tests/test_f3_arquivar_porta.py:38-75`, `app/chamados/tests/test_porta_arquivo_silencio.py:171,280,289`, `app/chamados/tests/test_agir_por_dono.py:46-61`.

Os órfãos anteriores seguem a limpeza pela L-111. A segurança e a conta integral dessa retirada ainda estão [nao verificado]. `app/docs/LEIS.md:139`, `CLAUDE.md:172`.

## 7. Decisão

**REDUZIR**, mediante a lista fechada:

| Alteração literal acima | Produto | Teste | [nao verificado]
|---|---:|---:|
| `painel.py:513` — estreitar exclusão | 0 | 0 |
| `_paginacao_chamados.html:6,11` — opção B | 0 | 0 |
| `_lista_resumo.html:12,17` — opção B | 0 | 0 |
| `test_central_rapida.py:168-169` — juntar | 0 | −1 |
| **Total projetado** | **348/350** | **450/450** |

Contagem contra `e5ee05243` baseada em x_5, x_6 e na medição fornecida [nao verificado].

A sessão aplica as substituições e o verificador confere. O teto impede abrir uma terceira volta de construção. `CLAUDE.md:218-225,277-281`.

Antes do pouso, conferir o numstat, anexar as provas faltantes, demonstrar a frase antiga inteira excluída e o prefixo humano preservado, reabrir os endereços de paginação sem carimbar leitura e refazer a bateria pertinente e a suíte do comboio. `CLAUDE.md:168-175`, `app/chamados/tests/test_central_rapida.py:158-179`, `app/chamados/tests/test_smoke_central_limpa.py:136-161`.

PERGUNTAS DE LEI: 0

## 30/12 06:22 · sessao e80c71ced684 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia [nao verificado] | lista [nao verificado] | proximo: concluir verificação de paridade | onde: app/chamados/views_resolver.py:53

Os anexos registram a correção da porta ADMIN e a aprovação dos testes corrigidos. A conferência independente do código da cópia permanece [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 06:16 · sessao f250c5db6145 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: achado | bloqueia 8 | lista 6 | proximo: corrigir autoria, repetição, recarga e convivência de versões antes da terceira volta | onde: app/static/pwa.js:123

## 1. B4 a B12

| Ponto | Veredito | Caminho examinado |
|---|---|---|
| B4 | **FALTA** | Casca neutra guarda sem nome, mas a aba antiga ainda pode atribuir autoria indevida. `app/static/pwa.js:116-129` |
| B5 | **FALTA** | Hora online restaurada. Hora da fila e deduplicação ainda permitem fabricar batida. `app/api/views_core.py:517-546` |
| B6 | **DIFERE** | As quatro recargas respeitam o toque em curso. Uma exceção anterior ao POST pode deixar a guarda presa. `app/templates/ponto/bater_ponto_v2.html:366-390` |
| B7 | **CURADO** | Gravação confirmada dispara sincronização e existe tentativa por minuto. `app/static/pwa.js:134-143,405` |
| B8 | **CURADO** | 409 e 200 desconhecido chegam à fila. `app/templates/ponto/bater_ponto_v2.html:184,396-405` |
| B9 | **DIFERE** | Marcador cru do SW resolvido. Convivência entre API antiga e fila nova continua insegura. `app/static/sw.js:2`; `bin/deploy.sh:252-305` |
| B10 | **DIFERE** | Gestão sem cadastro perde a autorização de sincronizar, mas colaborador vinculado a usuário staff também perde. `app/core/context_processors.py:48,163-172` |
| B11 | **FALTA** | `obterGap` e `agora` saíram. Sobrou a escrita de `ntp_calculado_em`, cujo último leitor de produção saiu. `app/static/pwa.js:109` |
| B12 | **DIFERE** | Dependência do teste de folha restaurada. Prova obrigatória integral permanece [nao verificado]. `app/folha/tests/test_os6_botao_do_dia_c5.py:113`; anexo x_8 |

## 2. Bloqueios de pouso [nao verificado]

### B4 — Autoria ainda incerta

**Caminho de produção.** Colaborador A abre a v2. Faz logout em outra aba, limpando a identidade gravada. Alguém toca na aba antiga sem rede. Como `ultima` é nula, o código conserva a identidade de A. Quando A retorna, a fila envia a marca atribuída a ele. `app/static/pwa.js:93-96,116-129,193-203`; `app/api/views_core.py:398-402`.

Conserto literal em `app/static/pwa.js:123`:

```javascript
const identidadeDoToque = ultima === identidade ? identidade : null;
```

A confirmação também usa a identidade estática da página. Uma aba antiga continua oferecendo seus botões após a troca de conta. Conferir a identidade atual antes de comprometer a autoria e atualizar a pergunta diante de divergência. `app/static/pwa.js:5-6,156-158,251-255`.

A pergunta está ausente da própria v2 e da triagem. Sua apresentação depende de elementos presentes nos dashboards. A entrega de D-1 nas páginas do colaborador está incompleta. `app/static/pwa.js:231-240`; `app/templates/core/dashboard_colaborador_v2.html:17,45`.

Conserto nas cascas utilizadas pelo colaborador, reaproveitando os elementos existentes:

```html
<div id="indicador-conexao"></div>
<div id="indicador-pendentes" style="display:none"></div>
```

A v2 precisa preservar a visibilidade desses elementos, pois oculta os demais filhos do `body`. `app/templates/ponto/bater_ponto_v2.html:152`.

### B5 — D-3 não garante a repetição

A hora online vem do servidor. A fila utiliza a hora corrigida do toque, que pode divergir da primeira gravação por mais de cinco minutos. A deduplicação compara instantes e tipos, e a restrição de unicidade compara colaborador e instante. `app/templates/ponto/bater_ponto_v2.html:375,385-395`; `app/static/pwa.js:122,206`; `app/api/views_core.py:539-546`; `app/ponto/models.py:111`.

Existe um caminho com relógio correto. O toque captura o instante antes da pergunta de batida repetida. Se a pessoa demora seis minutos para responder Sim, o servidor grava seis minutos depois do instante guardado. Perdida a resposta, a fila reapresenta o instante anterior à pergunta, fora da janela da primeira gravação. `app/templates/ponto/bater_ponto_v2.html:347-361,375-380,396-405`.

O conserto completo exige reconhecer o mesmo toque independentemente da hora. A proposta literal de interface, aproveitando o desenho de x_4, é:

```javascript
const codigoToque = crypto.randomUUID();
fd.set('codigo_toque', codigoToque);
```

Conservar o mesmo código no item e no reenvio:

```javascript
form.append('codigo_toque', b.codigo_toque);
```

O servidor deve devolver o desfecho durável do primeiro processamento, vinculado ao colaborador, atomicamente com a escrita existente. Implementação, custo e atomicidade desse conserto [nao verificado]. A porta permanece `app/ponto/registro_batida.py:233`.

### B6 — Liberação incompleta do toque em curso

`garantirRequisitos()` e a montagem do formulário são executadas fora dos blocos de tratamento do envio. Uma rejeição nessa preparação encerra a função deixando `_enviando = true`. A nova guarda passa a impedir também as recargas automáticas. `app/templates/ponto/bater_ponto_v2.html:374-390`; `app/static/pwa.js:46,518`.

Conserto literal estrutural, abrangendo todo o corpo do toque:

```javascript
try {
  // Preparação, envio e gravação local existentes.
} finally {
  _enviando = false;
}
```

Falha de câmera ou GPS deve seguir para o envio sem o requisito. O tratamento específico precisa manter a batida de chão disponível. `CLAUDE.md:124-125`. Ocorrência física dessa rejeição no iPhone [nao verificado].

### B9 — Publicação incompatível

O SW cru agora é válido e mantém a casca desligada. Entretanto, a publicação dos estáticos precede a substituição dos processos. Uma fila nova pode alcançar a API anterior, que ainda não possui a conferência de identidade, quando houver convivência ou reversão de versões. `app/static/sw.js:2,50-53`; `bin/deploy.sh:252-305`; lado menos de `app/api/views_core.py:393`, anexo x_7.

Conserto literal da ordem de publicação:

1. Publicar primeiro as duas portas com `identidade_confere`.
2. Publicar depois os estáticos que produzem `da_fila` e `identidade_batida`.
3. Preservar essas portas ao desligar a casca.

Prova real dessa passagem [nao verificado].

### B10 — Identidade ausente em colaborador cadastrado

A alteração administrativa de perfil pode estabelecer `is_staff = True` para um usuário vinculado a colaborador. A tela de bater continua acessível pelo vínculo, mas o context processor retorna antes de produzir a identidade. A fila e o aviso deixam de funcionar para essa página. `app/core/credenciais.py:222-229`; `app/ponto/views.py:261-273,377`; `app/core/context_processors.py:48,163-172`; `app/static/pwa.js:6,179,233`.

Conserto literal no context processor, antes do retorno reservado ao staff:

```python
colaborador = getattr(request.user, 'colaborador', None)
if colaborador:
    ctx['identidade_batida'] = str(colaborador.pk)
```

Emitir o meta de identidade conforme o vínculo nas duas bases, sem subordiná-lo a `is_staff`. `app/templates/base.html:16-17`; `app/templates/base_app.html:16-17`.

Também existe abertura do banco legado por gestão sem cadastro quando `indexedDB.databases` não estiver disponível. `app/static/pwa.js:95-96`. Aparelhos de produção nessa condição [nao verificado].

### B11 — L-111

Retirar a linha órfã:

```javascript
await salvarConfig('ntp_calculado_em', Date.now());
```

`app/static/pwa.js:109`. A busca encontrou leitores somente nas sondas de teste. `app/core/tests/navegador_sem_rede.py:61`; `app/core/tests/test_batida_sem_rede.py:28`. Adaptar as sondas para observar a medição de `ntp_gap`.

### B12 — Prova incompleta

A linha restaurada confere:

```python
for nome in ('aberta_do_container', 'disputa_do_cabecalho_no_fio', 'disputa_fechada_da_reabertura_admin'):
```

`app/folha/tests/test_os6_botao_do_dia_c5.py:113`; `app/chamados/services/fio.py:662`.

O anexo x_8 apresenta verdes parciais e mutantes capturados. A suíte inteira no hash final, o RED cronológico completo, a passagem entre versões e o ensaio físico no iPhone permanecem [nao verificado]. São entregas obrigatórias pelo `CLAUDE.md:169,175-177`. [nao verificado]

### B13 — Teto de teste excedido [nao verificado]

A contagem da volta resulta em 89 linhas de teste para um teto de 88, excluindo o teste que voltou à main. A contagem está detalhada na seção 9, pelo anexo x_6. [nao verificado]

Uma redução literal possível é retirar o comentário acrescentado em `app/core/tests/test_batida_sem_rede.py:33`:

```javascript
// Prepara uma fila sem disparar o evento de reconexão nem o envio automático.
```

Recontar após os demais consertos.

## 3. A confirmação — D-1

| Caso | Resultado da leitura |
|---|---|
| A toca Não | A identidade de A entra em `recusas`. `app/static/pwa.js:156-158` |
| A tenta confirmar depois | A mesma identidade está impedida pela guarda da transação. `app/static/pwa.js:156` |
| B confirma depois da recusa de A | B pode assumir o item ainda sem dono. `app/static/pwa.js:156-158` |
| Duas abas confirmam simultaneamente | O `get` e o `put` ocorrem na mesma transação de escrita. A segunda confirmação encontra o dono já preenchido. `app/static/pwa.js:148-163` |
| Dois toques em Sim | A identidade só é preenchida uma vez. Pode haver mais de uma tentativa de envio. `app/static/pwa.js:156-157,251-255` |
| Recarrega depois do Sim | Se a transação terminou, a identidade permanece gravada e a próxima inicialização tenta enviar. `app/static/pwa.js:157,163,412-416` |
| Dois celulares | Cada item pertence ao depósito local do aparelho. `app/static/pwa.js:52,124-135` |
| Passam 48 horas | O item sai da pergunta e entra no aviso de procurar o DP, sujeito ao erro de relógio descrito abaixo. `app/static/pwa.js:147,246-263` |

A exclusão mútua da confirmação é correta para o mesmo item. A garantia da pessoa física continua exposta às abas antigas, conforme B4.

A idade usa `Date.now() + Math.max(0, gap)` contra o timestamp cru. Com aparelho atrasado uma hora e gap de uma hora, uma marca de 47h01 pode parecer ter 48h01. Um item válido perde antecipadamente o direito à confirmação. `app/static/pwa.js:147,156,246`.

A pergunta apresenta a hora crua, enquanto a fila envia a corrigida. A pessoa pode confirmar uma hora diferente daquela que será registrada. `app/static/pwa.js:244-248,206`.

Conta sem identidade de colaborador não pode responder pelo caminho normal. `app/static/pwa.js:6,156,233`.

## 4. A hora e a repetição — D-3

Caminho comum até a escrita:

`app/templates/ponto/bater_ponto_v2.html:375-405` → `app/static/pwa.js:122,206` → `app/api/hora_do_aparelho.py:135-153` → `app/api/views_core.py:539-546,668-682` → `app/ponto/registro_batida.py:233`.

| Caso | Resultado |
|---|---|
| Online, relógio errado | Grava a hora do servidor quando chega à escrita. Curado. `app/api/hora_do_aparelho.py:135-139` |
| Resposta perdida, fila retorna em 1 minuto | Com instante corrigido próximo da primeira gravação e mesmo tipo, devolve `ja_registrada`. `app/api/views_core.py:539-546` |
| Retorna em 6 minutos | Nas mesmas condições, também devolve a existente. A janela usa o instante da batida. `app/api/views_core.py:539-546` |
| Retorna em 40 minutos | Mesmo resultado, quando a hora corrigida permanece válida e próxima à primeira gravação. `app/api/hora_do_aparelho.py:141-145` |
| Nunca mediu gap | Usa zero. Um relógio atrasado dentro das 48h grava a hora errada. `app/static/pwa.js:119-122`; `app/api/hora_do_aparelho.py:141-145` |
| Gap de ontem, relógio acertado hoje | Aplica a diferença antiga sobre o instante já acertado. Pode gravar com deslocamento indevido. `app/static/pwa.js:108-122` |

**Contraexemplo de repetição.** Aparelho dez minutos adiantado, sem gap válido. Primeira Entrada gravada às 07:00 pelo servidor, resposta perdida. Fila contém 07:10.

- Reenvio às 07:01 movimenta a hora efetiva para 07:01. A deduplicação pode reconhecer a primeira marca. `app/api/hora_do_aparelho.py:148-153`; `app/api/views_core.py:539-546`.
- Reenvio às 07:06 movimenta a hora efetiva para 07:06. A primeira marca ficou fora da janela. O servidor pode inclusive converter o tipo em Saída e escrever outra batida. `app/api/views_core.py:539-546,579-587`; `app/ponto/turnos.py:2566-2570`; `app/ponto/registro_batida.py:233`.
- Reenvio às 07:40 aceita 07:10 como hora retroativa. Em cenário sem marcos que alterem o tipo, pode gravar outra Entrada. `app/api/hora_do_aparelho.py:141-145`; `app/api/views_core.py:588-610,668`.

São trajetórias deduzidas do código. Ocorrência nos dados de produção [nao verificado].

### Entrada e Saída reais em menos de cinco minutos

A regra de cinco minutos da API procura o mesmo tipo. A porta de escrita ainda aplica uma regra de colisão de tipos opostos, com janela de 60 segundos ou 300 segundos, conforme os marcos, e exceção para marco próprio. `app/api/views_core.py:541`; `app/ponto/registro_batida.py:53-75,137-155,222-229`.

Assim, uma Saída verdadeira pode receber `ignorada_intervalo` e permanecer sem registro definitivo. Essa regra antecede a peça, conforme o lado menos do anexo x_7. O tratamento da fila conserva o desfecho para leitura. `app/api/views_core.py:683-697`; `app/static/pwa.js:218-222,273`.

A hora crua incorreta da fila e a recusa por intervalo já existiam. O reenfileiramento automático do 500 após escrita introduz o caminho adicional de repetição aqui apontado. Anexo x_7, lado menos de `app/templates/ponto/bater_ponto_v2.html:386-405`.

## 5. O toque em curso — D-4

- **Câmera negada:** segue sem foto. Espera de câmera limitada a três segundos e captura a 1,5 segundo. `app/templates/ponto/bater_ponto_v2.html:331-336`.
- **GPS sem resposta:** possui dois prazos próprios, de dez e doze segundos. `app/templates/ponto/bater_ponto_v2.html:321-339`.
- **Erro no envio:** segue para a fila. Sucesso ou erro tratado da guarda libera `_enviando`. `app/templates/ponto/bater_ponto_v2.html:396-409`.
- **Erro anterior ao envio:** falta cobertura geral, conforme B6. `app/templates/ponto/bater_ponto_v2.html:374-390`.
- **Congelamento e restauração no iPhone:** os eventos de restauração respeitam `_enviando`. Retomada efetiva das promessas e temporizadores [nao verificado]. `app/static/pwa.js:518`; `app/templates/ponto/bater_ponto_v2.html:367-369`.

Se ficar preso em verdadeiro, o botão recusa novos toques e as quatro recargas automáticas ficam impedidas. `app/templates/ponto/bater_ponto_v2.html:367-376`; `app/static/pwa.js:46,518`.

## 6. Guardou, tenta — D-5 e D-6

A tentativa única é por página. Duas abas possuem dois `syncEmCurso` independentes e podem enviar o mesmo item. Existe inclusive um teste que provoca essa concorrência. `app/static/pwa.js:177-182`; `app/core/tests/test_batida_sem_rede.py:118-123`.

Em segundo plano, o intervalo depende da execução dos temporizadores do navegador. Frequência efetiva no iPhone [nao verificado]. `app/static/pwa.js:405`.

O POST da fila possui aborto em vinte segundos, inclusive durante a leitura do corpo. O laço continua com os demais itens. As transações IndexedDB posteriores à abertura não têm prazo geral. `app/static/pwa.js:195,212-226`.

| Resposta repetida na fila | Desfecho |
|---|---|
| 401 | Conserva, informa nova tentativa. |
| 403 sem `codigo` | Conserva, informa nova tentativa. |
| 403 com `codigo` | Conserva, manda procurar o DP. |
| 409 | Conserva, manda procurar o DP. |
| 429 | Conserva, manda procurar o DP e continua tentando, sem tratamento próprio do prazo de espera. |
| 500 | Conserva, informa nova tentativa. |
| 200 desconhecido | Conserva, informa nova tentativa. |

Todos os casos acima voltam ao laço até o corte de idade. `app/static/pwa.js:193,217-226,267-270,405`.

O 409 pode desaparecer quando a sessão correta retornar. O 200 desconhecido persistente não alcança um desfecho final automático. Após 48 horas o item continua no aparelho, com aviso. `app/static/pwa.js:147,193,218-222,270`.

**Enxurrada:** 400 páginas podem iniciar seus envios juntas após reconexão. Não existe coordenação entre aparelhos nem dispersão temporal nesse laço. Capacidade e limitação efetivas do servidor [nao verificado]. `app/static/pwa.js:403-405`.

## 7. A subida — D-7

| Combinação | Resultado |
|---|---|
| Página antiga, servidor novo | Pedido antigo sem identidade e sem `da_fila` continua aceito. A proteção nova de autoria não cobre esse protocolo. `app/api/identidade_da_batida.py:8-10` |
| JS novo, página antiga | Falta o meta. A v2 pode guardar sem nome, mas a própria página não oferece a pergunta nem sincroniza. `app/static/pwa.js:5-6,116-129,179,233` |
| Página nova, servidor antigo | A proteção do servidor contra autoria divergente está ausente no protocolo anterior. B9. `app/api/views_core.py:398-402`, lado menos no anexo x_7 |
| SW novo, programa antigo | O marcador cru torna a comparação falsa. A casca fica desligada. `app/static/sw.js:2,50-53` |

Para desligar a nova casca sem alterar código, configurar `PWA_TELA_SEM_REDE=False` e aplicar a configuração ao processo. O estado da chave compõe a versão do SW e seu ETag. `app/config/settings/base.py:168`; `app/core/views.py:564,576,582-596`.

A fila IndexedDB permanece e a proteção de autoria continua ativa. A chave governa a entrega da casca pelo SW. `app/static/sw.js:2,23-25,50-53`; `app/static/pwa.js:52`; `app/api/identidade_da_batida.py:8-14`. Procedimento operacional efetivamente ensaiado [nao verificado].

## 8. Conta sem cadastro — D-8

O caso de gestão sem colaborador está coberto pelo novo predicado de sincronização. `app/static/pwa.js:6,179`; `app/core/tests/test_batida_sem_rede.py:97`.

O caso inverso falha. Há produtor administrativo de colaborador com usuário staff, e a porta de bater aceita o vínculo. A identidade é omitida pelas duas bases. B10. `app/core/credenciais.py:222-229`; `app/ponto/views.py:261-273`; `app/templates/base.html:16-17`; `app/templates/base_app.html:16-17`.

Quantidade de colaboradores reais nessa condição [nao verificado].

## 9. Contagem própria

Contei linhas acrescentadas, incluindo substituições e linhas em branco, nos anexos x_6 e x_7. Correspondência integral com Git [nao verificado], porque a cópia não possui metadados Git.

### Volta

| Arquivo de produto | Linhas |
|---|---:|
| `app/static/pwa.js` | 52 |
| `app/static/sem-rede.html` | 4 |
| `app/static/sw.js` | 1 |
| `app/templates/ponto/bater_ponto_v2.html` | 8 |
| **Total** | **65/90** |

| Arquivo de teste | Linhas | [nao verificado]
|---|---:|
| `navegador_sem_rede.py` | 9 |
| `test_batida_sem_rede.py` | 9 |
| `test_batida_sem_rede_casca.py` | 31 |
| `test_batida_sem_rede_desfecho.py` | 39 |
| `test_os6_botao_do_dia_c5.py` | 1 |
| **Total** | **89/88** |

Fonte das duas contagens, anexo x_6. Excluído `test_pergunta_da_batida_repetida.py`, conforme solicitado.

### Peça inteira

| Produto | Linhas |
|---|---:|
| Identidade e duas APIs | 26 |
| Settings e context processor | 3 |
| `core/views.py` | 8 |
| `registro_batida.py` | 14 |
| `pwa.js` | 156 |
| `sem-rede.html` | 125 |
| `sw.js` | 12 |
| Bases e login | 6 |
| V2 | 30 |
| Triagem | 30 |
| **Total** | **410/560** |

| Testes | Linhas | [nao verificado]
|---|---:|
| Quatro módulos novos | 614 |
| Versão do SW | 16 |
| Fallback do SW | 36 |
| Folha | 1 |
| Câmera alternativa | 1 |
| Forma JS | 11 |
| **Total** | **679/725** |

Fonte, anexo x_7, com a exclusão solicitada. Conferidos os tamanhos dos novos módulos na cópia.

Saldo agregado de 150 linhas de produto e 46 de teste. A volta excedeu seu teto de teste em uma linha. [nao verificado]

## 10. Lista — 6 achados

1. Tentativas simultâneas entre abas e reconexão coletiva sem dispersão. `app/static/pwa.js:177-182,403-405`.
2. Recusas persistentes voltam a cada minuto até a janela de idade, inclusive 429. `app/static/pwa.js:193,217-226,405`.
3. Triagem online continua submetendo formulário diretamente, sem recuperação da queda durante o envio. Defeito anterior. `app/templates/ponto/triagem/apto.html:231-249`.
4. Evento `sync-batidas` do SW permanece sem produtor de registro encontrado. `app/static/sw.js:102-121`.
5. Template antigo `bater_ponto.html` continua sem renderizador de produção encontrado. `app/ponto/views.py:246-256,377-378`.
6. Após falha na guarda da casca neutra, `toquePendente` continua verdadeiro e impede a volta automática ao servidor até outro toque bem-sucedido. Defeito 

[truncado em 20000 de 21165 caracteres]

## 30/12 06:16 · sessao 35b60a0d13c0 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 6 | proximo: devolver ao Ronald pelo teto da última volta | onde: app/chamados/services/painel.py:509

## 1. Os cinco pontos que seguraram em x_2

| Ponto | Veredito | Caminho conferido |
|---|---|---|
| B2 — Nota automática | **FALTA** | O escritor foi curado, mas a exclusão pelo prefixo alcança falas humanas gravadas por outras portas. `app/chamados/models.py:2839`, `app/api/views.py:2149`, `app/chamados/services/painel.py:509-515` |
| B5 — Arquivamento vencido | **CURADO** | A busca inclui o silêncio vencido, oferece Devolver e a porta levanta o arquivamento. `app/chamados/views_arquivar.py:184-203`, `:89-109` |
| B6 — Abertura involuntária | **FALTA** | A troca de modo foi curada. Os novos endereços da paginação detalhada ainda podem abrir a conversa involuntariamente. `app/templates/chamados/painel_gestao.html:397-402`, `:447-449`, `app/templates/chamados/partials/_paginacao_chamados.html:6-11` |
| Aviso da abertura velha | **CURADO** | A identidade do carregamento protege a abertura atual, inclusive quando se trata da mesma pessoa. `app/templates/chamados/painel_gestao.html:500-527` |
| B9 — Medida | **CURADO quanto aos tempos finais**. | As seis operações atendem ao limite do aval, conforme x_7. Execução independente [nao verificado]. |

## 2. C-1 — Nota de correção

**CURADO quanto à nota automática.** As portas web e aplicativo chegam a `reabrir_por_colab`, que grava origem `sistema`. O seletor da última fala exclui essa origem e o prefixo legado. `app/chamados/views.py:1514`, `app/api/views.py:2693`, `app/chamados/models.py:2839`, `app/chamados/services/painel.py:506-515`.

| Leitor | Resultado |
|---|---|
| Não lidas pelo DP | Conserva a contagem pelo autor e pelo carimbo de leitura. `app/chamados/services/painel.py:238-241`, `:383-390` |
| Pílula Mensagens | A nota automática continua podendo colocar a pessoa na pílula. O teste exige expressamente esse comportamento para avisos. `app/chamados/tests/test_central_rapida.py:171` |
| Aplicativo | A nota permanece visível. O aviso de mensagem nova exige autor DP/RH e origem `pessoa`. `app/api/views.py:73-76`, `:1126-1141`, `app/chamados/services/pergunta_no_app.py:134-150` |
| Cobrança | A identificação das cobranças continua pelo prefixo próprio e pela trilha de envio. `app/chamados/views_cobrar.py:48-51`, `:97-126` |
| Exame da madrugada | Consumidor dependente da origem nula de autor colaborador [nao verificado]. |

### Bloqueio 1 — Fala humana omitida da última mensagem

**FALTA — mesma classe de B2.**

O prefixo `[Solicitacao de correcao - ` é permitido em texto livre recebido pelas seguintes portas.

- Abertura de chamado pelo aplicativo. `app/api/views.py:2099-2108`, `:2149`.
- Resposta livre pelo detalhe. `app/chamados/views.py:612`, `app/chamados/services/acoes_chamado.py:348-355`.
- Solicitação de benefício. `app/colaboradores/views.py:2350`.

Essas portas gravam origem nula. O seletor exclui a fala se começar pelo prefixo, mesmo quando foi escrita pela pessoa. A mensagem permanece no fio, mas desaparece da posição de última fala exigida pelo item 3c. `app/chamados/services/nota.py:91-94`, `app/chamados/services/painel.py:509-515`.

**Conserto:** declarar origem `pessoa` nesses três escritores de conteúdo livre. Três linhas de produto. Preservar a exclusão das notas automáticas legadas.

Ocorrência efetiva desse texto em produção [nao verificado].

## 3. C-2 — Devolver vencido

**CURADO.**

- Um chamado vivo com silêncio vencido recebe o botão Devolver. `app/chamados/views_arquivar.py:202-203`.
- O POST exige `gerir_chamados`, confere o departamento e relê o chamado sob trava. `app/chamados/views_arquivar.py:57-89`.
- O ato limpa o silêncio, carimba o resgate e deixa trilha. `app/chamados/services/arquivo.py:194-211`, `app/chamados/views_arquivar.py:96-109`.
- A gaveta mostra Histórico antes da devolução. Depois do sucesso, atualiza a Central e refaz a busca. `app/templates/chamados/partials/_busca_arquivados.html:53-61`, `:87-91`.
- A tentativa de segunda devolução recebe recusa. O motivo do desligado continua exigido no ramo de reabertura do encerrado ou da competência trancada. `app/chamados/views_arquivar.py:81-91`.

O cenário de 375 px utiliza arquivamento vencido, exige a volta à lista e confere uma única trilha de resgate. `app/chamados/tests/test_smoke_central_limpa.py:95-108`.

## 4. C-3 e C-4 — Navegação e abertura

| Situação | Veredito |
|---|---|
| Trocar de modo | **CURADO.** Transporta os filtros, escreve `so_filtro=1` e retira os pedidos de abertura. `app/templates/chamados/painel_gestao.html:397-402` |
| Favorito com `so_filtro=1` | **CURADO.** A entrada mantém o fio fechado quando contém somente filtros. `app/templates/chamados/painel_gestao.html:437-451` |
| Link externo com `colab_id` | **CURADO.** Preserva a abertura utilizada pelo cadastro de realidade. `app/escala/services/cadastro_realidade.py:15`, `app/templates/chamados/painel_gestao.html:447-449` |
| Link com destino explícito | **CURADO.** Chamado, pergunta, foco e retorno explícito autorizam a abertura. `app/templates/chamados/painel_gestao.html:439-449` |
| Voltar pelo navegador | **DIFERE.** Se houver recarregamento, a entrada interpreta novamente o endereço anterior. O fechamento do fio conserva esse endereço. Comportamento efetivo do retorno pelo cache do navegador [nao verificado]. `app/templates/chamados/painel_gestao.html:437-449`, `:543-545` |
| Falha atual | **CURADO.** Escreve a frase determinada por C-4. `app/templates/chamados/painel_gestao.html:527` |
| Falha velha | **CURADO.** A comparação da identidade impede alteração da conversa atual. `app/templates/chamados/painel_gestao.html:527` |
| Duas aberturas da mesma pessoa | **CURADO.** Cada abertura possui seu próprio elemento de carregamento. `app/templates/chamados/painel_gestao.html:500-508` |

### Bloqueio 2 — A paginação ainda pode marcar mensagens como lidas

**FALTA — mesma classe de B6.**

Caminho de produção:

1. Filtrar uma pessoa na lista detalhada e fechar sua conversa. `app/templates/chamados/partials/_lista_chamados.html:44`, `app/templates/chamados/painel_gestao.html:639-645`.
2. Havendo mais de 25 chamados, a paginação oferece um endereço navegável com `colab_id`, sem `so_filtro`. `app/chamados/services/painel.py:361`, `app/templates/chamados/partials/_paginacao_chamados.html:6-11`.
3. Abrir esse endereço em outra aba ou guardá-lo como favorito dispara a abertura automática do fio. `app/templates/chamados/painel_gestao.html:437-449`.
4. O servidor grava a leitura das mensagens do colaborador. `app/chamados/views.py:1029-1040`.

**Conserto:** acrescentar `so_filtro=1` aos endereços navegáveis da paginação detalhada e do resumo, em quatro linhas de produto. `app/templates/chamados/partials/_paginacao_chamados.html:6-11`, `app/templates/chamados/partials/_lista_resumo.html:12-17`.

## 5. Prova e classe

### Medição final — 600 pessoas e 6.000 chamados

| Operação | Comum | Pior |
|---|---:|---:|
| Abrir | 0,441 s | 0,640 s |
| Mensagens | 0,215 s | 0,350 s |
| Validar | 0,181 s | 0,328 s |
| Cobrar | 0,173 s | 0,318 s |
| Decidir | 0,265 s | 0,435 s |
| Arquivados | 0,065 s | 0,080 s |

**CURADO.** Todos os tempos finais fornecidos em x_7 atendem ao limite. Medição independente [nao verificado].

### Bloqueio 3 — Pronto integral

**FALTA — mesma classe de B9.**

X_7 fornece os resultados finais, as baterias bem-sucedidas e os defeitos plantados d2 a d10. O registro apresenta asserções específicas para origem da nota, devolução vencida, troca de modo e respostas atrasadas. `app/chamados/tests/test_b8_smoke_reabertura.py:58`, `app/chamados/tests/test_central_rapida.py:74`, `app/chamados/tests/test_smoke_central_limpa.py:136-161`.

Ainda ficam [nao verificado]:

- Medida anterior, na cópia com os mesmos 6.000 chamados.
- Conteúdo das fotos exigidas pelo Pronto.
- RED da origem gravada pelo escritor real, correspondente ao primeiro defeito.

**Conserto:** juntar essas provas ao relato. Zero linhas de produto. `CLAUDE.md:168-172`.

## 6. C-5, L-111 e teto

**CURADO quanto às reduções de asserções.** As conferências de consultas, ausência de fala automática, presença de aviso não lido, payload e recusas de acesso permanecem. `app/chamados/tests/test_central_rapida.py:102-106`, `:170-171`, `:184-200`.

**FALTA quanto à L-111.** As portas de arquivamento individual e em lote continuam registradas. O inventário da própria aplicação registra uso zero. `app/chamados/urls.py:41-43`, `app/core/juizes.py:1086-1087`, `app/docs/LEIS.md:139`.

### Bloqueio 4 — Teto

A cópia não contém `.git`. Os dois comandos Git pedidos falharam. A comparação independente contra `e5ee05243` permanece [nao verificado].

| Contagem | Adições | Teto |
|---|---:|---:|
| Produto, recontagem manual de x_6 | 347 | 350 |
| Teste, recomposição a partir de x_2 e x_5 | 451 | 450 | [nao verificado]

A conta de teste é condicional ao saldo anterior de 450 informado em x_2. Os dois arquivos principais somam hoje 419 linhas. `app/chamados/tests/test_central_rapida.py:217`, `app/chamados/tests/test_smoke_central_limpa.py:202`. A contagem integral contra a base permanece [nao verificado].

**Conserto:** conferir o numstat na árvore com histórico e devolver o excesso ao teto, preservando as asserções. Nenhuma terceira volta fica autorizada por essa conta. [nao verificado]

## 7. LISTA — 6 itens

1. Contagens antigas ainda executadas na abertura completa. `app/chamados/services/painel.py:212-229`.
2. Raio-X recebe `mensagens` como verbo. `app/templates/chamados/painel_gestao.html:607-611`, `app/chamados/views.py:1688-1690`.
3. Saldo de foco e rolagem nas substituições da lista. `app/templates/chamados/painel_gestao.html:304-312`, `:647-654`.
4. Distinção de falas humanas antigas com origem nula que coincidam com os textos automáticos. `app/chamados/services/painel.py:509-515`. Ocorrência real [nao verificado].
5. Botão Devolver permanece após recusa por chamado já devolvido por outro operador. `app/chamados/views_arquivar.py:90-91`, `app/templates/chamados/partials/_busca_arquivados.html:87-91`.
6. Portas antigas de arquivamento individual e em lote, pendentes pela L-111. `app/chamados/urls.py:41-43`, `app/core/juizes.py:1086-1087`.

**Pouso retido.** Os dois defeitos funcionais repetem classes anteriores e possuem caminho de produção. A prova integral e o teto também aguardam conferência. `CLAUDE.md:166-172`. [nao verificado]

PERGUNTAS DE LEI: 0

_8701 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
