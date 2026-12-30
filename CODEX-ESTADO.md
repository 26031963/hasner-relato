# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 14:51** · publicado em **30/12/2026 14:52** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 14:51 · sessao 0dcffe845354 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: registrar a conferencia e abrir o construtor | onde: CLAUDE.md:277 [nao verificado]

- O novo teto e a volta adicional resolvem o impedimento do laço anterior. x_1_aval.txt:1 (anexo); CLAUDE.md:277-281.
- Os quatro consertos respeitam o contrato do arquivo mensal. app/docs/CORTES.md:3991.
- A devolução individual permanece reservada à peça posterior. app/docs/CORTES.md:4063.

**Observações**

1. Registrar a conferência verde pelo escritor existente. CLAUDE.md:239-242. [nao verificado]
2. Manter o censo de leitores e escritores obrigatório. CLAUDE.md:177.
3. Conferir importações tardias antes da volta e os censos de cada elo antes da suite. app/docs/CORTES.md:2443-2445,4061.
4. Na leitura de produção, conferir se são as mesmas duas regularizações que continuam esperando. x_1_aval.txt:1 (anexo).
5. Contrato das 01:02, migration 0066, peça pronta e estado atual do GPS ausentes da conferência local [nao verificado].

## 30/12 14:48 · sessao 1c00be35de88 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e mutantes | onde: app/escala/services/escala_descreve.py:57

Diff pronto na cópia, incluindo o parcial novo.

**H-1 a H-7**

| H | Entrega | Referência |
|---|---|---|
| 1 | Quadro ADMIN extraído para parcial reutilizável. | `_resolver_pessoa.html:26`, `_resolver_quadro_escala.html:1` |
| 2 | Rota GET protegida, com resposta vazia em falha de leitura. | `views_resolver.py:119`, `urls.py:34` |
| 3 | Carga assíncrona acima dos casos HE, Batida e Escala. | `views_resolver.py:614`, `_resolver_pessoa.html:29` |
| 4 | Aviso para quem não dispõe dos três botões. | `_resolver_quadro_escala.html:10` |
| 5 | Contagem do deslocamento das duas pontas, respeitando o dia do turno. | `escala_descreve.py:57` |
| 6 | Frase escolhida no servidor pela maioria estrita. | `views_resolver.py:98` |
| 7 | Testes dos casos solicitados, incluindo navegador em 1366 e 375. | `test_smoke_resolver_portas.py:250` | [nao verificado]

**RED e mutantes previstos**

| Caso | Defeito que o teste deve pegar | Referência | [nao verificado]
|---|---|---|
| a | Suprimir a contagem dos 12 dias deslocados. | `test_escala_descreve.py:43` |
| b | Acender o quadro com escala correta. | `test_escala_botao_admin.py:124` |
| c | Trocar `>` por `>=` na maioria. | `test_escala_botao_admin.py:133` |
| d | Desancorar os marcos do dia do turno. | `test_escala_descreve.py:43,63` |
| e | Trocar o limite de 60 minutos por `>= 60`. | `test_escala_descreve.py:43` |
| f | Suprimir a comparação dos sentidos. | `test_escala_descreve.py:43` |
| g | Omitir o aviso ao DP ou liberar botão indevido. | `test_escala_botao_admin.py:144` |
| h | Consultar o juiz dentro da abertura ou da decisão, ou propagar falha de leitura. | `test_resolver_gaveta.py:134` |
| i | Carregar o quadro para GPS ou Ausência. | `test_resolver_gaveta.py:58,165` |
| j | Suprimir o quadro, colocá-lo abaixo dos casos ou impedir Autorizar. | `test_smoke_resolver_portas.py:250` |

**Apetite medido pelo numstat**

- Produto: **53/60**, incluindo 12 linhas do parcial novo.
- Testes: **110/110**. [nao verificado]
- Sintaxe Python conferida por AST e `git diff --check` limpo.
- Execução do RED, mutantes, suíte e navegador: **[nao verificado]**. Certificação a cargo do Code. [nao verificado]

LEI-AKITA: origem=escala/services/escala_descreve.py:19, testemunha=escala_descreve_a_pessoa, RED=test_escala_descreve e test_escala_botao_admin, quem-mais-le=gaveta e ADMIN, juizes novos=0, padrao=Single Source of Truth

PERGUNTAS DE LEI: 0

## 30/12 14:46 · sessao 45b1431181db · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir confirmação do chat e preservar a fila offline | onde: app/core/views_ia.py:950, app/static/pwa.js:173

**1. Junção das peças**
- Somente as peças 4 e 5 compartilham arquivo e função. A 5 substitui a revisão final dos vãos introduzida pela 4. As demais são independentes pelos diffs fornecidos. `app/ponto/turnos.py:1567`

**2. Janela entre merge e recarga**
- P1 — Processo antigo continua sem a pílula. Importação tardia da view nova com serviço antigo em memória pode falhar. `app/colaboradores/views.py:35`
- P2 — Template novo aceita resposta antiga sem botões. Processo antigo pode receber proposta nova e ignorar sua identidade. `app/templates/core/_copiloto.html:160`, `app/core/views_ia.py:950` (anexo 2).
- P3 — Template novo pode usar JavaScript antigo durante a troca de cache. `app/static/sw.js:49`
- P4 — Comando novo com `turnos` antigo em memória falha pelo argumento novo `batidas`. `app/ponto/calculador/dia_e_pares.py:76`
- P5 — A mudança permanece dentro do ramo v3, sem nova interface. `app/ponto/turnos.py:1567`
- Nenhuma nova tela identificada no saas_core. `app/config/urls_core.py:5`, `app/api/urls_core.py:7`

**3. Uniformes**
- Sem `ver_postos`, zero consultas de Uniformes e nenhuma pílula. A contagem corresponde à lista filtrada por `pedido`. `app/colaboradores/services/uniformes.py:34,142,166`, `app/colaboradores/views_uniformes.py:44`
- FILA 1 — A verificação de conta de campo faz consulta ao banco. Zero consultas totais não se confirma. `app/colaboradores/mixins.py:340`

**4. Chat**
- A versão nova trava a sessão e registra o consumo antes da escrita. Repetição da mesma identidade encontra a trava ou o registro anterior. `app/core/views_ia.py:250`
- BLOQUEIO 1 — Confirmação digitada pode atingir proposta de outra aba. O servidor aceita texto sem identidade, e `respondeu` indica qualquer resposta anterior. Durante a troca de processos, a versão antiga também ignora o consumo novo. `app/core/views_ia.py:950`, `app/templates/core/_copiloto.html:178`
- BLOQUEIO 2 — A tela de ausência restringe pessoas a ativo/afastado. O chat verifica visibilidade e chama o escritor sem essa restrição. `app/ponto/views.py:2525,2554`, `app/core/views_ia.py:1076`, `app/ponto/services/checar_ausencia.py:43`
- FILA 2 — O botão anterior de validar lote continua usando outra rota, sem o consumo da proposta e sem o recorte novo. `app/templates/core/_copiloto.html:249`, `app/chamados/views_cobrar.py:342`

**5. Batida**
- JavaScript novo conserva recusas e retira automaticamente somente `ok` ou `ja_registrada`. A retirada manual exige confirmação local do acerto com o DP. `app/static/pwa.js:174,228`
- BLOQUEIO 3 — JavaScript antigo ainda apaga HTTP 400 e qualquer HTTP 200, inclusive `ignorada_intervalo`. Página nova com cache antigo pode perder a batida definitivamente. `app/static/pwa.js:155` (anexo 3, versão anterior), `app/api/views_core.py:682`
- Página antiga com JavaScript novo conserva as recusas e oferece link quando existe indicador. A renovação do cache é automática. `app/static/pwa.js:209`, `app/core/views.py:551`
- FILA 3 — Reenvio após resposta perdida continua possível. A deduplicação depende do instante efetivo, que muda quando a marca ultrapassa 48h. `app/static/pwa.js:170`, `app/api/hora_do_aparelho.py:142`, `app/api/views_core.py:532`

**6. O280**
- O caminho padrão conserva os argumentos e decisões anteriores pela leitura dos diffs. Igualdade numérica em folha, tela, PDF e exportação [nao verificado]. `app/ponto/turnos.py:1193,1567`, `app/ponto/motor_calculo_v2.py:563`
- Único chamador v3 identificado é o comando diagnóstico de leitura. `app/ponto/calculador/dia_e_pares.py:35`, `app/ponto/management/commands/diff_calculador.py:79`

**7. Volta**
- P1, P2 e P3 são independentes das superiores. Voltar P3 reintroduz perda das recusas locais. P4 depende de retirar P5 primeiro. Revert efetivo [nao verificado]. `app/static/pwa.js:174`, `app/ponto/turnos.py:1567`

**8. Selos**
- A cópia não contém `.git` nem os cinco diffs como arquivos. Usei os anexos fornecidos. Mensagens e cinco linhas LEI-AKITA [nao verificado].
- Suites, reprodução em produção e dados reais [nao verificado]. Bloqueios classificados pela dúvida sobre escrita indevida e perda de dados, conforme `CLAUDE.md:166-171`.

## 30/12 14:43 · sessao 6ee25eddf5b7 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED-CERTO e mutantes | onde: app/templates/chamados/resolver.html:27

Diff pronto na cópia, sem commit. [nao verificado]

| Item | Alteração | Referência |
|---|---|---|
| H-1 | Atualização alinhada à direita do título. | `resolver.html:27-33` |
| H-2 | Contagem e explicação junto ao botão, inclusive no lado Cobrar e sem botão. | `resolver.html:75-92` |
| H-3 | Quebra responsiva dos textos. | `resolver.html:27-29,75-90` |
| H-4 | Campos e condições dos formulários preservados. | `resolver.html:76-101` |
| H-5 | Smoke de geometria em 1366 e 375, nos dois lados. | `test_smoke_resolver.py:29-57` |

**Conta contra a BASE**

- Produto — **14/15** linhas.
- Teste — **30/30** linhas. [nao verificado]
- `git diff --check` sem erros.

**RED e mutantes para a sessão**

- BASE — deve falhar na geometria do título e atualização.
- Remover o flex do título — deve falhar na linha 44 do teste. [nao verificado]
- Remover o flex da faixa dos botões — deve falhar na linha 52.
- Impedir a quebra dos textos em 375 — deve falhar na linha 55.

Execução do navegador, RED e mutantes [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 14:43 · sessao 7447d4db80ce · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | bloqueia 4 | saldo 4 | cabe nao | saida C | proximo: retirar a peca do comboio e registrar pendencias | onde: CLAUDE.md:277

**1. MESMA CLASSE? SIM.**

- Antes: “O julgamento GPS permanece o anterior”. Agora: B4 permite alterar o posto entre o segundo julgamento e o fechamento. `x_3_laco_anterior.md:§3`, `x_1_verificador.md:28`.
- Antes: “misturar dado em silêncio”. Agora: B2 conserva o posto novo e devolve a empresa velha. `x_3_laco_anterior.md:§4`, `app/colaboradores/services/colaborador.py:169–178`.
- Antes: decisão sobre conjunto diferente do apresentado. Agora: B1 produz essa divergência durante a construção do token. `x_3_laco_anterior.md:§6`, `app/chamados/services/resolver_caso.py:215,444–448`.
- B3 acrescenta outro defeito, a escolha do posto usado no julgamento. `app/ponto/models.py:103–105`, `app/ponto/services/geofence.py:433–451`.

**2. B1 — BLOQUEIA**

- **Regressão da volta.** O token passou a consultar novamente as batidas depois de a gaveta montar o quadro. `app/chamados/services/acoes_chamado.py:35–41`, `app/chamados/services/resolver_caso.py:215,444–448`.
- Porta real: administrador retira ou restaura uma batida pelo Espelho durante a abertura da gaveta. Dos 237 chamados, 175 agregam batidas. Frequência da corrida [nao verificado]. `app/ponto/views.py:3530–3549`, `app/docs/CORTES.md:4013`.
- A confirmação passa com conjunto diferente do mostrado. Pode gravar fechamento, advertência ou retratação e nota com quantidade diferente. Há auditoria do ato efetivamente gravado. Reversão integral [nao verificado]. `app/chamados/services/fio.py:986–990`, `app/chamados/services/acoes_chamado.py:226–286,347–365`.
- Regra: “regressao criada pela volta”. `CLAUDE.md:167`.
- Conserto literal em `app/chamados/services/acoes_chamado.py:35,39` e `app/chamados/services/resolver_caso.py:215`:

```python
def contexto_visto(chamado, batidas=None):
    # No ramo GPS, substituir a montagem do contexto por:
    contexto = [contexto, [b.pk for b in (_batidas_de_pe(chamado) if batidas is None else batidas)]]
# Em _do_gps:
visto = {'contexto_visto': acoes_chamado.contexto_visto(chamado, batidas)}
```

- **+2 adições ao diff de produto; +9 teste proposto.** Intercalar retirada e restauração dentro de `_do_gps`, antes do token, e reutilizar `conferir_gps_mudou` para verificar os três atos. `app/chamados/tests/test_resolver_atos.py:206–233`. Execução [nao verificado].

**3. B2 — BLOQUEIA**

- **Regressão da volta sobre defeito herdado.** Se o POST carregou o colaborador antes da transferência, antes devolvia empresa e posto velhos. Agora devolve somente a empresa. `app/colaboradores/services/colaborador.py:169–178`, diff `x_4_gps.diff`, hunk `-166,6`.
- Se a transferência ocorreu entre abrir o formulário e enviar o POST, a mistura já era possível anteriormente. A view carrega novamente o colaborador e recebe a empresa antiga do formulário. `app/colaboradores/views.py:1520,1598`.
- Porta real: editar cadastro simultaneamente com transferência entre CNPJs. Foram 493 trocas e 160 edições em 90 dias. Interseção, transferências entre CNPJs e frequência da corrida [nao verificado]. `x_2_medida.txt:6–7`.
- Grava empresa incompatível com o posto e pode direcionar a folha ao CNPJ errado. A transferência registra histórico, inclusive mudança de CNPJ. A correção cadastral é possível, seus efeitos posteriores na folha [nao verificado]. `app/colaboradores/views.py:1693–1706`, `app/folha/services/gestao_fechamento.py:124–145`.
- Regra: “mistura dado em silencio” e “regressao criada pela volta”. `CLAUDE.md:166–170`.
- **Reservar `{'posto', 'empresa'}` na mesma linha quebra a edição intencional.** A operação `cadastro` não contém empresa em `OPERACOES`, mas o formulário e testes existentes permitem alterá-la. `app/colaboradores/services/colaborador.py:35–48`, `app/templates/colaboradores/editar.html:81–84`, `app/colaboradores/tests/test_empresa_corte_com_arquivo.py:73–75`.
- Conserto na origem, seguindo a confirmação já existente do CPF. Acrescentar `empresa_mostrada=None` à assinatura e, após a releitura dos reservados, inserir em `app/colaboradores/services/colaborador.py:156,170`:

```python
if operacao == 'cadastro' and empresa_mostrada is not None:
    enviada = str(colab.empresa_id)
    colab.refresh_from_db(fields=['empresa'])
    if enviada != empresa_mostrada:
        if str(colab.empresa_id) != (empresa_mostrada or enviada):
            raise EmpresaAlterada('Empresa alterada. Recarregue o formulário. Nada foi gravado.')
        colab.empresa_id = enviada
```

- Acrescentar `class EmpresaAlterada(ValueError)`, passar e tratar a exceção na view, preservar `empresa_mostrada` na reexibição e inserir `<input type="hidden" name="empresa_mostrada" value="{{ empresa_mostrada }}">`. `app/colaboradores/views.py:1540,1634–1660`, `app/templates/colaboradores/editar.html:48`.
- Assim, cadastro sem mudança de empresa conserva a gravada. Mudança intencional com formulário atual funciona. Conflito exige recarga. Chamadores diretos mantêm sua assinatura compatível. **+18 produto, pelo menos +12 teste.** Testar transferência, formulário antigo, troca intencional e formulário sem confirmação. `app/colaboradores/tests/test_colab_views_s109.py:167–188`. Execução [nao verificado].

**4. B3 — BLOQUEIA**

- **Herdado, com exposição nova.** O produtor julga pelo posto efetivo da batida. A reavaliação já julgava pelo posto da pessoa. A peça acrescenta a reavaliação a cada transferência. `app/ponto/services/geofence.py:258,433–451`, `app/ponto/signals.py:337–350`.
- Porta real: batida do aplicativo durante substituição, seguida de transferência da pessoa. Zero dos 237 vivos têm substituição e zero batidas apresentaram posto efetivo divergente em 90 dias. Chance futura [nao verificado]. `app/api/views_core.py:562–568,662–675,775–777`, `x_2_medida.txt:3–4`.
- Pode encerrar acusação ainda válida. Deixa nota e auditoria de fechamento e pode atingir justificativas e perguntas vinculadas. Volta automática pelo evento inexiste. `app/chamados/reconciliador.py:645–669`, `app/ponto/services/geofence.py:473–477`, `app/ponto/signals.py:342–350`.
- Regra: “bug provado no caminho da fatia”. O aval proíbe expressamente encerrar chamado com batida ainda acusando. `CLAUDE.md:167–170`, `app/docs/CORTES.md:4029`.
- Substituir a consulta e o julgamento de `app/ponto/services/geofence.py:438–449` por:

```python
dados = {str(b.pk): b for b in Batida.objects.filter(pk__in=[b for b, _la, _lo in occ if b])
         .select_related('posto_efetivo')}
occ = [(dados.get(str(b)), la, lo) for b, la, lo in occ
       if str(b) not in dados or dados[str(b)].retratada_em is None]
if not occ:
    continue
locais = [(b, la, lo, b.posto_efetivo if b and b.posto_efetivo_id else posto) for b, la, lo in occ]
if any(p.latitude is None or p.longitude is None for _, _, _, p in locais):
    continue
acusam = sum(classificar_posicao(calcular_distancia(la, lo, p.latitude, p.longitude),
                                b.gps_accuracy if b else None, raio_do_posto(p)) == 'fora'
             for b, la, lo, p in locais)
```

- **12 linhas substituem sete adições do diff, saldo +5 produto; cerca de +12 teste**, passando pelo produtor real e transferindo a pessoa para perto da batida. O chamado deve continuar vivo. `app/ponto/tests/test_reconciliar_geofence.py:141–157`. Execução [nao verificado].
- Resta conferir a edição da cerca do próprio posto efetivo, pois o evento atual filtra pelo posto cadastral da pessoa. `app/ponto/signals.py:338–348`.

**5. B4 — BLOQUEIA**

- **Herdado, com exposição nova.** Edição de coordenadas ou raio grava independentemente da trava do colaborador. O segundo julgamento da volta ainda permite essa corrida. `app/colaboradores/views.py:1056–1079`, `app/colaboradores/services/estrutura.py:157–176`, `app/ponto/services/geofence.py:461–468`.
- Frequência de edição de coordenadas, raio e concorrência [nao verificado]. `x_2_medida.txt:7`.
- **O evento só fecha.** Seleciona `VIVOS`, executa com `aplicar=True` depois do commit. Um chamado encerrado por engano fica fora da próxima seleção. `app/ponto/signals.py:342–350`.
- O cron das 07:24 usa `--alarme`, consulta vivos, sinaliza candidatos e sai com código 2. Também não reabre fechados. `app/config/crons.py:554`, `app/ponto/management/commands/reconciliar_geofence.py:27–43`.
- Regra: “bug provado no caminho da fatia” e “Duvida bloqueia”. `CLAUDE.md:168–170`.
- Conserto de origem: travar também os postos usados no julgamento, **antes** do colaborador. Há portas que já seguem essa ordem. `app/colaboradores/services/feriado_do_posto.py:348–373`.
- Desenho literal para `app/ponto/services/geofence.py:461–463`, importando `Posto`:

```python
def _postos_do_chamado(ch):
    from ponto.models import Batida
    ids = [b for b, _, _ in ocorrencias_do_chamado(ch.contexto_json) if b]
    return ({ch.colaborador.posto_id} | set(Batida.objects.filter(pk__in=ids)
            .values_list('posto_efetivo_id', flat=True))) - {None}
# Antes da trava do colaborador, dentro do atomic:
travados = set(Posto.objects.select_for_update(no_key=True).filter(
    pk__in=_postos_do_chamado(ch)).order_by('pk').values_list('pk', flat=True))
# Depois do refresh:
atual = reavaliar_chamados_geofence([ch]) if _postos_do_chamado(ch) <= travados else []
```

- **Cerca de +10 produto e +27–29 teste.** Duas conexões, edição real do posto entre julgamento e fechamento, exigindo que a edição espere pela trava. Censo completo da ordem das travas e execução [nao verificado]. [nao verificado]

**6. SAÍDAS**

| Saída | Produto | Teste | Resultado | [nao verificado]
|---|---:|---:|---|
| A. Inteira, corrigida | ~198/165 | ≥280/220 | Não cabe no desenho encontrado |
| B. Gaveta | 112/165 | ~132/220 | Cabe no desenho, mas contraria a prioridade do aval |
| C. Encerrar pelo item (3) | 0/165 | 0/220 | Cabe |

- **A:** conta proposta `165+2+18+5+10−2=198`. Os dois cortes identificados são ligar diretamente o consumidor do sinal, aceitando `**kwargs`, e unir a atribuição de `distancia` ao seu teste de nulidade. `app/ponto/apps.py:10–11`, `app/ponto/signals.py:337`, `app/chamados/services/acoes_chamado.py:346–348`. Cortes equivalentes adicionais suficientes [nao verificado].
- **B:** saem 55 adições dos hunks de `colaboradores/models.py`, `services/colaborador.py`, `sinais.py`, `ponto/apps.py`, `signals.py` e `services/geofence.py`. Ficam quadro, mapa, dois postos, recusa, auditoria, textos e correção B1. `x_4_gps.diff`, `app/chamados/services/resolver_caso.py:188–229`, `app/templates/chamados/partials/_resolver_pessoa.html:84–97`.
- B retira a regressão B2 e a exposição nova de B3/B4. Os defeitos herdados continuam na produção atual. Os testes da gaveta ficam. `app/chamados/tests/test_resolver_gaveta.py:68–86`, `app/chamados/tests/test_resolver_atos.py:206–268`, `app/core/tests/test_smoke_resolver_portas.py:312–359`.
- Conta de teste B estimada em `220−97+9=132`, retirando o bloco de evento e reavaliação. O diff de teste não foi fornecido, logo a conta exata é [nao verificado]. `app/ponto/tests/test_reconciliar_geofence.py:123–219`.
- B cumpre os itens (3) a (5), mas o aval manda subir primeiro (1), (2) e (5). O aval intermediário confirma essa ordem. `app/docs/CORTES.md:4028,4059`.

**DECIDIDO PELA LEI CLAUDE.md:277–281 — C | contestável.**

A única volta adicional autorizada já foi usada. O corte manda, estourado o teto, reduzir ao que cabe ou encerrar pela saída do item (3). `x_5_aval_teto.txt:1`, `CLAUDE.md:269–281`.

Retirar a peça do comboio. Registrar aviso ao DP dos candidatos do estoque para conferência pela porta existente, sem aplicar fechamento automático. `app/docs/CORTES.md:4018`, `app/ponto/management/commands/reconciliar_geofence.py:27–43`.

**Lista do que falta:** B1–B4, evento e estoque, quadro completo, recusa individual, contagem e os quatro saldos do verificador — publicação mista, raiz legada, aceite com zero batidas e contador `recusados_mudou`. Registrar em RELATO/BACKLOG. `x_1_verificador.md:31–34`, `CLAUDE.md:171–174,281`.

Leitura exclusivamente da cópia e dos anexos fornecidos. Sem diff de testes, execução, acesso a banco ou logs; essas verificações permanecem [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 14:43 · sessao e31e47b82b85 · - · - · origem=Ronald (tmux)

- **B3 BLOQUEIA.** Herdado, com exposição nova pela troca de posto. A porta de cobertura cria ordem ativa (`ponto/urls.py:51`, `ponto/views.py:3286–3297`, `ponto/services/cobertura.py:70–116`). A batida usa posto efetivo (`api/views_core.py:562–568,662–675,775–777`, `ponto/models.py:103–105`), mas a reavaliação usa posto cadastrado (`ponto/services/geofence.py:433–449`). Zero substituições nos 237 vivos e zero postos efetivos divergentes em 90 dias não demonstram ausência de produtor (`x_2_medida.txt:3–4`). Bloqueia por bug provado pela porta de produção (`CLAUDE.md:168–170`).
- **B4 BLOQUEIA.** Herdado, janela reduzida pela segunda leitura e exposição ampliada pelo evento da transferência. A edição do posto grava sem a trava do colaborador (`colaboradores/views.py:1056–1079`, `colaboradores/services/estrutura.py:157–176`), podendo invalidar o julgamento antes do fechamento (`ponto/services/geofence.py:461–468`). Frequência [nao verificado].
- Ambos podem fechar indevidamente chamado, rejeitar justificativas, resolver perguntas e deixar nota/auditoria de retratação (`chamados/reconciliador.py:645–669`, `ponto/services/geofence.py:473–477`). O evento só seleciona vivos (`ponto/signals.py:342–350`). O cron diário 07:24 só alarma, sem gravar, com saída 2 se encontra premissa morta (`config/crons.py:554`, `ponto/management/commands/reconciliar_geofence.py:27–43`). Nova batida pode criar outro chamado (`ponto/services/geofence.py:361–369`). Reabertura efetiva do GPS antigo [nao verificado].
- B3, julgar individualmente pelo `posto_efetivo` quando preenchido, usando o posto atual nos demais, o mesmo `classificar_posicao` e o raio do posto julgado. Desenho transmitido ao pai, +5 produto e +12 teste. [nao verificado]
- B4, travar primeiro os postos relevantes por PK com `select_for_update(no_key=True)`, depois colaborador e chamado. Refrescar e rejeitar se surgiu posto não travado; nunca tomar trava de Posto em ordem inversa à porta de feriado (`colaboradores/services/feriado_do_posto.py:348–373`). Desenho +9 produto e +27–29 teste estimados [nao verificado].
- Somente B3/B4 levariam 165/220 a 179/259–261, estimativa sem execução [nao verificado]. B elimina a exposição nova, mas inverte a prioridade explícita de redução do aval. C é a saída compatível com o teto e a volta consumida (`x_5_aval_teto.txt:1`, `x_6_aval_da_peca.txt`, `CLAUDE.md:269–281`).

## 30/12 14:41 · sessao f757f1501feb · - · - · origem=Ronald (tmux)

- **A:** há 2 cortes de produto demonstráveis sem perder comportamento, em `app/ponto/apps.py:10–11` e `app/chamados/services/acoes_chamado.py:346–348`. Compensação integral dos quatro consertos [nao verificado].
- **B:** reversão dos hunks de `colaboradores/{models.py,services/colaborador.py,sinais.py}` e `ponto/{apps.py,signals.py,services/geofence.py}` retira 55 adições do diff fornecido. Com B1, fica em **111/165**. Removeria o bloco de testes de evento/reavaliação em `app/ponto/tests/test_reconciliar_geofence.py:123–219`, com 97 linhas físicas. A contagem exata das adições de testes [nao verificado], pois o diff anexado contém somente produto.
- B entrega os itens (3), (4) e (5), mas inverte a prioridade expressa do aval e deixa pendente seu PRONTO de troca de posto e estoque. `app/docs/CORTES.md:4018–4030,4059`.
- **C:** retirar a peça do comboio, 0/165 e 0/220, registrar aviso e usar a porta administrativa existente. O relatório do estoque pode orientar a revisão, sem aplicar fechamentos. Preservar a peça e registrar o quadro/recusa como pendência estrutural. `CLAUDE.md:166–172,269–281`, `app/docs/CORTES.md:4018,4024,4028–4030`.
- B2 não admite simplesmente reservar empresa: o teste existente troca deliberadamente a empresa pela porta cadastro. `app/colaboradores/tests/test_empresa_corte_com_arquivo.py:73–74`, `app/templates/colaboradores/editar.html:81–84`.
- Decisão pela saída C, diante do teto cheio, da prioridade do aval e da compensação integral de A [nao verificado]. `CLAUDE.md:277–281`.

## 30/12 14:41 · sessao 06ff7344a30b · - · - · origem=Ronald (tmux)

**B2 bloqueia.** A linha acrescentada conserva o posto atual, mas permite devolver a empresa anterior quando a transferência ocorre entre a carga e a gravação do cadastro. Regra de mistura silenciosa e regressão da volta. `app/colaboradores/services/colaborador.py:163–178`, `CLAUDE.md:166–170`.

Uma troca na linha 169 que reserve também `empresa` impediria a alteração intencional pelo cadastro. Existem testes que dependem dessa alteração. `app/templates/colaboradores/editar.html:81–84`, `app/colaboradores/tests/test_empresa_corte_com_arquivo.py:73–75`.

A menor solução completa que encontrei repete a confirmação existente do CPF para a empresa, comparando empresa mostrada, enviada e gravada sob a trava existente. São 18 linhas acrescentadas ou substituídas de produto e pelo menos 12 de teste, conforme desenho enviado ao agente principal. Execução [nao verificado]. [nao verificado]

A redução à gaveta permite retirar a linha 169 junto com o evento de transferência. O defeito cadastral anterior segue para o ESMERIL, conforme `CLAUDE.md:171–174`.

## 30/12 14:38 · sessao 2cf3453fd0eb · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | peca 1 197/298 | peca 2 13/28 | cabe nao | proximo: RED dos itens (1) e (2), peca 2 independente | onde: app/chamados/views_resolver.py:516

Estimativas de linhas de construção e teste [nao verificado]. O arquivo `x_1_aval.txt` foi fornecido no pedido. A cópia não contém esse arquivo nem `.git`. Identidade do hash [nao verificado]. [nao verificado]

Conferência do aval sem divergência encontrada em `CLAUDE.md:14-31`, `.claude/skills/cura-e-selos/SKILL.md:12-20`, `.claude/skills/front-ui/SKILL.md:12-17` e `app/docs/CORTES.md:3665-3682,3843-3856`.

## 1. Mapa

| Item | Existe | Falta |
|---|---|---|
| 1 | Quadro ADMIN, juiz e três permissões | Carga separada na gaveta comum. `views_resolver.py:86-108,516` |
| 2 | Contagem de dias incompatíveis | Contar deslocamento das duas pontas. `app/escala/services/escala_descreve.py:43-61` |
| 3 | Formulários e portas de decisão | Frase individual de efeito. `resolver_caso.py:44-49`, `_resolver_pessoa.html:174-224` |
| 4 | Frase compartilhada entre lista viva e gaveta | Tradução também na lista lavrada, botão, resposta e aviso. `resolver_caso.py:156-185`, `resolver_lavrado.py:174-180` |
| 5 | Textos e contadores existentes | Reorganizar as duas linhas. `resolver.html:27-32,73-93` |

**Caminho do quadro**

- A lista chama `chamados:resolver_pessoa`, rota `resolver/<int:colaborador_id>/`. `app/chamados/urls.py:36`, `resolver.html:109`.
- O espelho recebe URL `colaboradores:calendario_ponto`, com semana para HE e competência para os outros motivos previstos. `views_resolver.py:555-566`, `app/colaboradores/urls.py:32`.
- Depois que a gaveta entra no DOM, `htmx.process` dispara `hx-trigger="load"` do espelho. `_drawer_generico.html:40`, `_resolver_pessoa.html:235-239`.
- Na releitura posterior à decisão, o mesmo processamento ocorre em `_js_resolver.html:548`. Falha do espelho limpa sua carga e informa que a decisão segue valendo, em `_js_resolver.html:984-994`.
- Recomendo rota GET própria `resolver/<id>/quadro-escala/`, com as guardas existentes de `_exige_acesso` e `_pessoa_escala_admin`. Facilita distinguir o pedido nos testes de quantidade de aberturas. `views_resolver.py:47-62`, `test_smoke_gaveta_carrega_uma_vez.py:156-202`. [nao verificado]
- Extrair o quadro de `_resolver_pessoa.html:25-36` para um parcial. Carregar no alto quando o caso escolhido for HE, Batida ou Escala, e conservar a entrada ADMIN inclusive sem casos. `views_resolver.py:492-493,516,536-544`.
- Reutilizar `_quadro_escala` integralmente, inclusive proposta, vínculo, Folgas e permissões. Se falhar qualquer leitura do fragmento, retornar vazio. Exibir “Daqui você não altera a escala. Avise o DP.” quando nenhum botão for permitido. `views_resolver.py:64-69,86-108`.
- O GET do quadro fica fora do processamento de abertura e decisão. Tempos reais e eventual concorrência de consultas [nao verificado].

## 2. Conta do deslocado

- `escala_descreve.py:21` acrescenta `deslocado=0` ao resultado inicial. Linha 43 inicializa o contador.
- Linhas 45-55 já selecionam os dias válidos e suas duas pontas observadas. Linhas 56-57 incrementam `ruim`.
- Dentro desse mesmo laço, contar um deslocado somente quando **ambas** as distâncias forem `> 60` e os dois desvios tiverem o mesmo sinal.
- `distancia_do_marco` devolve distância circular absoluta, preservando segundos. Não fornece sinal. `app/escala/regua_defesa.py:393-437`.
- A casa fornece o lado com `-minutos_ate_o_marco(a, hi, d)` e `minutos_apos_o_marco(b, marco_de_saida(b, hi, hf, a, d))`. Ambos positivos indicam atraso do marco e ambos negativos antecipação. `app/ponto/janela_he.py:41-69,139-147`.
- O marco de saída usa o dia do turno e avança quando cruza meia-noite, inclusive `hi == hf`. `janela_he.py:41-61`, `app/escala/servico_jornada.py:104-112`.
- Preservar os limites pela distância circular atual. Acrescentar somente a contagem em `resultado.update` da linha 58. Exibir frase especial se `2 * deslocado > ruim`, com denominador `n`. `aceso` mantém `n >= 8 and ruim/n > .20`. `escala_descreve.py:56-61`.
- Leitores diretos são `_descricao_escala`, botão ADMIN e `_quadro_escala`. Testes também leem início, moda, contagens e limiares. `views_resolver.py:64-108`, `test_escala_descreve.py:28-74`, `test_escala_botao_admin.py:28-56`. [nao verificado]

## 3. Botão por botão

Referências abreviadas nesta tabela. `resolver_caso.py`, `resolver_he.py`, `fio.py`, `validacao.py`, `acoes_chamado.py`, `acoes_disputa.py` e `materializacao.py` ficam em `app/chamados/services/`.

HTML comum em `app/templates/chamados/partials/_resolver_pessoa.html`. Direto grava na linha 191, passo abre na 192 e grava na 184. Mais abre na 198 e grava na 224. A confirmação integral fica nas linhas 160-168.

| Botão e origem | Porta e gravação | Frase proposta |
|---|---|---|
| Autorizar, `resolver_he.py:79` | `resolver_he` → `ponto/portas/he.py:46-111,187-260`. DecisaoHE autorizada, minutos, autor, motivo e trilha | Passa a contar como hora extra na folha. |
| Dar ciência neste dia ou em N dias, `resolver_he.py:82-89` | Mesma porta, DecisaoHE `nao`, trilha por dia. `resolver_he.py:114-145` | Não conta como hora extra. As batidas ficam como estão. |
| Confirmar hora, inclusive assim mesmo, `resolver_caso.py:114-124` | `resolver_decidir` → `fio.py:1073-1122`, `validacao.py:860-968`. Validação, batida ou reaproveitamento, trilha | Grava a entrada/saída às HH:MM no espelho. Se já existe, encerra a pendência. Se for o par, grava as duas horas. |
| Confirmar data e hora | `materializacao.py:1864-1935`. Batida de entrada da âncora, trilha | Grava a primeira entrada confirmada. A fase ainda precisa ser declarada no vínculo. |
| Confirmar escolha | `materializacao.py:1937-1956`. Validação e fechamento do destino | Valida a escolha e encerra a pendência, sem nova batida. |
| Confirmar declaração de falta ou folga | `materializacao.py:1108-1140`, `validacao.py:515-650` | Registra a ausência para decisão do DP. Ou declara o dia como folga, conforme a resposta. |
| Confirmar escolha de posto/escala | `materializacao.py:2257-2279`, `app/chamados/catalogo/respostas.py:22-29` | Confirma a resposta apresentada. Essa escolha não cria batida. |
| Outro horário, `resolver_caso.py:126-128` | Passo **Gravar este horário**. `acoes_disputa.py:423-546`. Resposta, validação, nota original e trilha | Tenta registrar a hora que você escrever. Se aceita, a resposta da pessoa fica guardada. |
| Não aceitar, `resolver_caso.py:129-131` | Passo **Não aceitar e perguntar de novo**. `validacao.py:1084-1131`. Recusa, reabertura, nota e envio | Nada muda no espelho. A pergunta volta para a pessoa com o seu texto. |
| Aceitar a batida/as N, `resolver_caso.py:218` | `acoes_chamado.py:223-288`. Fecha chamado, nota e trilha | As batidas continuam valendo e o chamado se encerra. |
| Aceitar com advertência, `resolver_caso.py:219-221` | Passo de advertência, mesma porta. Grava também Advertencia | As batidas continuam valendo, o chamado se encerra e fica uma advertência no histórico da pessoa. |
| Recusar a batida, `resolver_caso.py:225` | Passo de motivo. `acoes_chamado.py:312-364`, `ponto/registro_batida.py:399-405`. Retratação, reprovação, fechamento e trilha | A batida escolhida sai da conta. Se faltar marcação, o dia volta a ser cobrado. |
| Aprovar a batida, `resolver_caso.py:471` | `views_resolver.py:618-636`, `acoes_chamado.py:57-135`. Registra tentativa, justificativa, autor, nota e fechamento | Registra a batida da tentativa no espelho e encerra o chamado. |
| Aprovar/Aprovar assim mesmo, `resolver_caso.py:282` | `ponto:aprovar_ausencia`, `ponto/views.py:2797-2875`. Aprovação, período e recalculo | Aprova a ausência e aplica o abono ou desconto previsto para o tipo. |
| Rejeitar, `resolver_caso.py:286` | `ponto:rejeitar_ausencia`, `ponto/views.py:2905-2952` | Rejeita a ausência. Ela deixa de produzir o efeito na folha. |
| Aceitar folga, `resolver_caso.py:300` | `detalhe_local`, `chamados/views.py:483-488`, `limbo_folgas.py:80-157`. Altera folga fixa do template | Grava a folga fixa na escala de todos que usam esse cadastro. |
| Confirmar cadastro errado, `resolver_caso.py:306` | `detalhe_local`, `chamados/views.py:490-506`, `escala/regua_defesa.py:648-677`. Suspensão, carimbos e trilha | Suspende a cobrança de furos deste vínculo até corrigir o cadastro. |
| Realocar, `resolver_caso.py:310` | `detalhe_local`, `escala/regua_defesa.py:283-335`. Vínculo, células, nota e trilha | Vincula a pessoa à escala indicada a partir de hoje. |
| Aplicar proposta, `resolver_caso.py:322` | `fio.py:946-960`, `escala/services/propositor.py:730-786`. Decisão aceita, template/fase, regeneração | Corrige a escala desde a data proposta e retira cobranças que perderem o motivo. |
| Recusar proposta, `resolver_caso.py:323` | Passo de motivo. `escala/services/propositor.py:705-719`. DecisaoProposta recusada | Guarda a recusa da proposta com seu motivo. |
| Responder e encerrar, `resolver_caso.py:231-232` | `fio.py:1215-1310`. Mensagem, status, envio e trilha | Envia sua mensagem e encerra o chamado. |
| Só responder, `resolver_caso.py:231-232` | Mesma porta, sem transição de status | Envia sua mensagem e mantém o chamado aberto. |
| Cobrar, `resolver_caso.py:493` | `chamados/views_cobrar.py:67-150`. Reserva diária, envio, nota e trilha | Envia uma cobrança ao colaborador e registra o envio. |
| Validar todas, `_resolver_pessoa.html:160-168` | `resolver_validar`, `views_resolver.py:359-384`. Validação em lote | Valida as respostas apresentadas e grava as marcações que puderem entrar no espelho. |
| Mais – Reenviar questionário, `resolver_caso.py:353` | `chamados/views.py:1551-1668`. Reabre ou cobra perguntas, renova prazo, nota e envio | As respostas voltarão para correção. Ou as perguntas sem resposta serão cobradas de novo. |
| Mais – Conferir data, `resolver_caso.py:366` | `validacao.py:1133-1202`. Data conferida, autor, justificativa | Confirma a data do fato e libera a pergunta para decidir. |
| Mais – Encerrar perguntas sem resposta, `resolver_caso.py:377` | `app/chamados/views_disputa_admin.py:51-98`. Encerramento escolhido, motivo e trilha | Encerra as perguntas escolhidas sem gravar batidas. |
| Mais – Regularizar batidas, `resolver_caso.py:386` | Link GET para `regularizacao_painel` | Abre a tela de regularização das batidas. |
| Mais – Perguntar ao colaborador, `resolver_caso.py:393` | `fio.py:993-1011`, `acoes_disputa.py:251-270`. Disputa, perguntas e trilha | Envia as perguntas dos atendimentos mostrados ao colaborador. |
| Mais – Reabrir pela TI, `resolver_caso.py:402` | `acoes_disputa.py:314-412`. Reabre disputa, chamado, nova pergunta e trilha | Reabre o atendimento e pede nova confirmação ao colaborador. |
| Mais – Regularizar disputa, `resolver_caso.py:412` | `fio.py:1151-1214`. Materialização das respostas prontas e eventual fechamento | Grava as respostas prontas que puderem entrar no espelho e encerra o atendimento se ficar resolvido. |
| Mais – Aplicar hora da conversa, `resolver_caso.py:418` | `declaracao_texto.py:686-768`. Pergunta, resposta, validação e plantio | Registra a hora declarada na conversa no espelho, se puder ser gravada. |

**AVISO — correções ao texto do aval**

- Confirmar pode reaproveitar batida, gravar intervalo em par ou sofrer recusa. Outro horário pode ter o ato desfeito integralmente. Por isso as frases precisam acompanhar esses estados. `materializacao.py:1026-1093`, `views_resolver.py:653-666`.
- GPS já informa as outras batidas aceitas no próprio rótulo, em `resolver_caso.py:440-446`, atualizado pelo clique em `_js_resolver.html:848-857`. A linha adicional explica somente a retirada e eventual cobrança.
- `estado_aplicacao_pergunta` já é chamado **uma vez para a pergunta escolhida**, quando respondida e ainda não validada. `resolver_caso.py:101-112,458-461`, `fio.py:468-485`. Reaproveitamento do resultado acrescenta **zero consultas**. Custo absoluto atual [nao verificado].
- Autorizar e Responder já têm formulário aberto. Horário implausível, correção, recusa, advertência, recusa GPS, ausência parcial e recusa de proposta abrem passos. Os formulários de Mais têm seus campos no próprio painel. `_resolver_pessoa.html:174-224`.
- Resolver o dia abre a célula do espelho, que já explica Trabalhou, Faltou, Justificado, Cobrar e Abono. `_js_resolver.html:877-884`, `app/templates/ponto/partials/_veredito_dia.html:6-83`.
- Trocar abre confirmação ou desfazimento. As portas registram as cartas aprovadas e a permuta dos plantões ou desfazem a troca com motivo. `ponto/views_troca_de_plantao.py:92-132`, `ponto/services/troca_de_plantao.py:107-147`. Apresentação complementar deve respeitar o limite do aval sobre `ponto/`.

## 4. Texto cru

- Lista viva usa `frase_do_caso`; lista lavrada relê `assunto or titulo` diretamente. `resolver_caso.py:156-185,527-575`, `resolver_lavrado.py:174-180`.
- Gaveta usa o título ou resposta no botão de caso. Cabeçalho contém `data-nome`. `_resolver_pessoa.html:9,57-63`.
- A coluna Resposta usa `resposta_lista`, construída a partir da resposta vigente. `resolver.py:228-232,270-279`, `resolver.html:114-115`. Preservar o valor usado na conferência em `views_resolver.py:343`.
- A emissão usual grava primeiro motivo como subcategoria. Há emissões manuais e por declaração. O JSON `motivos` e a subcategoria admitem valores livres. `disputa_emissao.py:629-630,684-688,746-753,1263,1522`, `app/chamados/models.py:60,1992-1995`.

Motivos conhecidos e suas frases, conforme `app/chamados/models.py:1968-1985` e `app/chamados/catalogo/motivos.py:33-50`:

| Código | Português |
|---|---|
| orfao_14h | Turno aberto há mais de 14 horas |
| saida_sem_entrada | Saída sem entrada registrada |
| colisao_escala | Escalas conflitantes ativas |
| ordem_substituicao_invalida | Ordem de substituição inválida |
| posto_desativado | Posto inativo |
| sem_posto | Sem posto atribuído |
| em_ferias | Período de férias vigente |
| batida_fora_escala_grave | Batida mais de 30 minutos fora da escala |
| gps_ausente | GPS ausente na batida |
| foto_ausente | Foto ausente na batida |
| gps_mock | GPS de localização alternativa detectado |
| device_comprometido | Aparelho diferente do registrado |
| liveness_indisponivel | Verificação de presença indisponível |
| ancora_ausente | Âncora do ciclo ausente, falta a primeira entrada |
| intervalo_saida | Saída para intervalo não registrada |
| intervalo_volta | Volta do intervalo não registrada |

- `declaracao_colab` e `declaracao_texto` são outras subcategorias conhecidas. “Declaração de horário”. Para motivo desconhecido, “Disputa de supervisão”. `declaracao_texto.py:397-398,716-717`.
- ADESAO vira “Nunca bateu ponto”. `app/chamados/services/adesao.py:78`.
- “Turno aberto há mais de 24 horas, falta a saída.” `app/ponto/management/commands/processar_alertas_avancados.py:140`.
- Função única de apresentação em `resolver_caso.py`, reutilizada na página viva, lavrada, botão, coluna e aviso. Aplicar aos três assuntos especificados, preservar os demais e o texto livre. Acrescentar `subcategoria` ao `.only()` da lista lavrada para evitar uma consulta por pessoa. `resolver_lavrado.py:69-70`.
- O aviso cru vem de `_da_pergunta` e do materializador. Traduzir os estados, tipos E/S e remover números internos na apresentação. Para o crivo, usar a frase literal do aval com a hora recebida. `resolver_caso.py:110-117`, `materializacao.py:725-734,1029-1093`, `_resolver_pessoa.html:142`.
- Prova da separação proposta. `frase_origem='assunto'` guarda referência e `frase_calculada=None`, em `resolver_caso.py:160-162`, `lista_resolver_lavrada.py:176-177`. Nenhuma atribuição ao chamado ou chamada de escrita será necessária.
- `traduzir_recusa` é usado para gravar ocorrência e motivo de recusa. Deve permanecer como está. `materializacao.py:1971,1998-2007`, `app/chamados/catalogo/recusa.py:96-109`.

## 5. Peça 2

- `app/templates/chamados/resolver.html:27-32`. Agrupar título e atualização em flex com quebra de linha, atualização à direita.
- Linhas 73-93. Agrupar botão existente e os dois textos de contagem na mesma linha. Manter formulário de cobrança e formulário de validação com seus respectivos campos e condições.
- Resolver usa Validar várias. Cobrar usa Cobrar todos. Sem botão, contagem permanece alinhada à direita. Em 375px, permitir quebra e largura máxima de 100%. `resolver.html:76-93`.
- Preservar `#resolver-atualizacao`, `data-total-pessoas` e `data-plural-pessoas`. O JS verifica os seletores e decrementa total e plural após a saída da pessoa. `_js_resolver.html:157-161,483-485`.
- GPS acrescentou a frase dos números. Há teste literal em `test_resolver_gaveta.py:85`, além de `test_smoke_resolver.py:99`, `test_smoke_resolver_portas.py:45`, `test_resolver_validacao_lote.py:130,145`. [nao verificado]

## 6. Censo e comboio

- Quadro ADMIN tem testes de foto, direitos, consulta e recorte que hoje esperam presença síncrona. Adaptar para o fragmento. Juiz até 8 consultas, botão ADMIN até 20, incremento do espelho até 1. `test_escala_botao_admin.py:28-51,71-115`. [nao verificado]
- Gaveta tem teto de 75 consultas e custo constante com 1/9 casos. Lista lavrada exige exatamente 8 consultas. `test_resolver_decide.py:458-478`, `test_resolver.py:589-654`, `test_resolver_lavrado_leitura_pagina.py:59-76`.
- Contratos de juiz e escala ativa em `app/core/juizes.py:1349`, `app/escala/tests/test_contract_juiz_escala.py:168`, `test_semselo5_ativo_nao_responde_por_dia.py:135,348-353`.
- Nova rota e parcial entram no censo de sessão e templates. `test_rota_pede_sessao.py:255-268,307-318`, `test_contract_template_bem_formado.py:162-186`.
- Atomicidade coberta em `test_resolver_decide.py:251`, `test_resolver_atos.py:323`, `test_resolver_conversa.py:209,304`, `test_resolver_validacao_lote.py:415-443`.
- Import tardio e direção dos imports. `bin/tests/test_import_tardio_contra_o_ar.sh:23-44`, `test_contract_import_local_resolve.py:59,97`, `test_contract_direcao_a16.py:112-118`.
- GPS compartilha `resolver_caso.py:188-230,440-451`, `_resolver_pessoa.html:92-96,184,191`, `_js_resolver.html:848-857`, `resolver.html:74` e `test_resolver_gaveta.py:68-85`.
- Uniformes, chat, batida recusada e O280 constam do comboio c58 em `app/docs/RELATO.md:30246,30316-30333`. Interseções exatas das quatro árvores [nao verificado].
- Folha etapa 4 compartilha a rota `resolver_pessoa` e extrai o JS da gaveta. A carga deve funcionar nas duas cascas. `app/docs/CORTES.md:3780`. Testes que leem ou renderizam diretamente o JS em `test_resolver_decide.py:1307-1311,1484,1604`.
- Limite específico de tamanho dos arquivos tocados [nao verificado]. A extração da Folha tem parada de teto registrada em `app/docs/RELATO.md:9,30386`.

## 7. RED antes do produto

Casos propostos, ainda não executados [nao verificado]. Usar as cenas existentes em `test_escala_descreve.py:20-41`, `test_escala_botao_admin.py:13-115` e `test_resolver.py:35-121`.

| Cadastro, batidas e caso | Esperado antes do teste | Defeito a plantar | [nao verificado]
|---|---|---|
| 10–22, doze dias 07–19, HE pendente | Quadro antes dos casos, deslocado 12 de 12, Autorizar disponível | Suprimir quadro comum ou contar só uma ponta |
| 10–22, doze dias 10–22 | Nenhum quadro | Acender com escala certa |
| 10–22, quatro dias ruins, dois deslocados e dois com uma ponta | Frase comum | Trocar maioria estrita por metade |
| 19–07, oito dias 22–10, saída D+1 | Deslocado 8 de 8 | Ancorar saída no dia errado |
| Oito dias com desvios de exatamente 60 minutos | Contagem antiga preservada | Usar `>= 60` |
| Escala deslocada, conta Resolver sem direitos de escala | Quadro, frase DP e zero botões de escala | Liberar Aplicar sem direito |
| Mesmo cadastro, erro na leitura do juiz ou lavra | Gaveta e decisões disponíveis, sem quadro | Fazer abertura esperar ou falhar |
| HE, batida ausente com resposta 08:00, GPS com três batidas, ausência e proposta | Cada frase da tabela do item 3 junto do respectivo botão final | Trocar duas frases, omitir Mais ou repetir “aceitar outras” |
| Pessoa

[truncado em 20000 de 23435 caracteres]

## 30/12 14:35 · sessao b1d8f1f61ae3 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | canal gravado nao | proximo: rodar a sonda | onde: app/chamados/services/materializacao.py:725

**1. Canal da resposta**

- A pergunta guarda `resposta_colab` e `respondida_em`. A sequência de decisões guarda autor, instante e texto. Nenhuma delas distingue site de aplicativo. `entrada_origem` distingue ato de estoque. (`app/chamados/models.py:3079`, `:4886`, `:4933`)
- O fio recebe a mesma nota pelas duas portas. (`app/chamados/services/disputa_emissao.py:1777`)
- O melhor indício é `LogAuditoria`, ação `resp_pergunta_ok`, exclusiva da API. A ação `resp_pergunta_gravada` é comum às duas portas e à correção administrativa. (`app/api/views.py:2633`, `app/chamados/services/disputa_emissao.py:1764`)
- A ausência do primeiro registro permite estimar o canal site, pois a auditoria pode falhar. A API também aceita autenticação por sessão. (`app/core/auditoria.py:23`, `app/config/settings/base.py:34`)

**2. SONDA**

Recorte pelo instante da resposta vigente, agrupado pela competência do fato, respeitando o corte da empresa. (`app/chamados/models.py:5184`, `app/ponto/janelas.py:72`)

A estimativa substitui somente os marcos consultados pelo crivo, em memória, pelos horários observados do juiz da escala acesa. As demais guardas continuam podendo recusar. (`app/escala/services/escala_descreve.py:57`, `app/chamados/services/materializacao.py:725`)

Script e correlação temporal de cinco minutos ainda não executados. Tenant `juliani` adotado conforme `app/tenants/models.py:8`. [nao verificado]

SONDA-INICIO
import django; django.setup()
from django_tenants.utils import schema_context
from django.db import connection, transaction
from django.utils import timezone
from datetime import date, timedelta
from collections import Counter, defaultdict
from unittest.mock import patch
from chamados.models import PerguntaDisputa, DecisaoPergunta
from chamados.juizes import pergunta_respondida
from chamados.services import materializacao as mat
from core.models import LogAuditoria
from escala.services.escala_descreve import escala_descreve_a_pessoa
from ponto.janelas import janela_atual
from ponto.turnos import batidas_do_dia_turno
import logging
logging.disable(logging.CRITICAL)

def crivo(p, observado=None):
    # Derivador real. materializacao.py:689,725
    erros = []
    if observado is None:
        ts, _ = mat._ts_tipo_do_plantio(p.disputa, p, erros)
    else:
        with patch.object(mat, '_marcos_da_regua', return_value=set(observado)):
            ts, _ = mat._ts_tipo_do_plantio(p.disputa, p, erros)
    return any('e o default do relogio e nao casa marco do dia' in e for e in erros), ts

def canal(p, r, c):
    # Correlacao por PK, resposta e instante. api/views.py:2633
    t, texto = r.respondida_em, r.resposta_colab.strip()
    logs = list(LogAuditoria.objects.filter(
        modelo='PerguntaDisputa', objeto_id=p.pk,
        criado_em__range=(t, t + timedelta(minutes=5)),
        acao__in=['resp_pergunta_ok', 'resp_pergunta_gravada',
                  'corrigir_resposta_admin']))
    api = [l for l in logs if l.acao == 'resp_pergunta_ok' and
           l.descricao.startswith(f'HX-LOG-RESPOSTA colab={c.pk}: resposta {texto!r} gravada')]
    core = [l for l in logs if l.acao == 'resp_pergunta_gravada' and
            f' resposta={texto!r}' in l.descricao]
    admin = [l for l in logs if l.acao == 'corrigir_resposta_admin' and
             f' para {texto} (antes:' in l.descricao]
    if len(core) > 1 or len(api) > 1 or (api and admin):
        return 'indeterminado'
    if admin:
        return 'admin_indicio'
    if api:
        return 'app_indicio'
    if core and c.usuario_id and core[0].usuario_id == c.usuario_id:
        return 'site_estimado'
    return 'indeterminado'

with schema_context('juliani'), transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute('SET TRANSACTION READ ONLY')
    grupos, pessoas = defaultdict(Counter), defaultdict(set)
    escalas, batidas = {}, {}
    hoje = timezone.localdate()
    qs = PerguntaDisputa.objects.filter(tipo_resposta='hora').exclude(
        resposta_colab='').select_related(
        'disputa__colaborador__empresa', 'chamado_destino', 'celula'
    ).prefetch_related('decisoes')
    for p in qs.iterator(chunk_size=500):
        if p.resposta_colab.strip() not in mat.RELOGIO_NAO_TOCADO:
            continue
        r = DecisaoPergunta.composta(p)
        if not pergunta_respondida(r) or timezone.localdate(r.respondida_em) < date(2026, 9, 1):
            continue
        recusada, _ = crivo(p)
        if not recusada:
            continue
        c = p.disputa.colaborador
        dia = mat._dia_da_resposta_hora(p.disputa, p)
        comp = janela_atual(dia, c.empresa)[1].strftime('%Y-%m')
        if c.pk not in escalas:
            escalas[c.pk] = escala_descreve_a_pessoa(c, hoje)
        e = escalas[c.pk]
        passa, slot = False, None
        if e['aceso'] and e['observado']:
            recusa_estimada, slot = crivo(p, e['observado'])
            passa = not recusa_estimada
        chave = (c.pk, dia)
        if chave not in batidas:
            batidas[chave] = bool(batidas_do_dia_turno(c, dia))
        origem = canal(p, r, c)
        for k in (comp, 'TOTAL'):
            grupos[k].update({'recusadas': 1, origem: 1,
                'estimativa_passa_crivo': int(passa),
                'estimativa_slot_derivavel': int(passa and slot is not None),
                'sem_batida_no_dia': int(not batidas[chave])})
            pessoas[k].add(c.pk)
        print('PK pergunta, colab', p.pk, c.pk)
    for k, v in sorted(grupos.items()):
        print(k, dict(v), 'pessoas', len(pessoas[k]))
    print('DIFERENCA respostas, pessoas',
          grupos['TOTAL']['recusadas'] - 63, len(pessoas['TOTAL']) - 28)
SONDA-FIM

**3. Outro horário**

Sim. Se o administrador escrever 07:00, o horário estiver fora dos marcos e a pergunta chegar ao crivo, será recusado. A correção administrativa fornece a hora ao mesmo escritor de resposta e chama `validar_pergunta`. (`app/chamados/services/acoes_disputa.py:518`, `:533`, `app/chamados/services/materializacao.py:725`)

- Antes da decisão, a Resolver mostra o motivo da invalidade, retira Confirmar e oferece Outro horário e Não aceitar. (`app/chamados/services/resolver_caso.py:109`, `:126`)
- Ao corrigir, mostra “A gravacao recusou” seguido do erro da porta. A transação da Resolver desfaz a correção, a nota, a validação e qualquer plantio. Resta a resposta anterior e sai o registro da recusa no log. (`app/chamados/services/acoes_disputa.py:545`, `app/chamados/views_resolver.py:660`, `app/core/respostas.py:165`, `app/core/recusa_critica.py:70`)
- No detalhe e no fio legado, a correção pode ficar gravada com sua trilha, embora a batida seja recusada. No calendário, a correção recusada também sofre rollback. (`app/chamados/views.py:596`, `app/chamados/services/fio.py:1147`, `app/ponto/services/veredito_celula.py:340`)

**4. Menor conserto proposto**

- **Aplicativo primeiro.** Exigir `resposta_tocou=1` na API para respostas de hora, como o site, preservando os escapes. Produto em `app/api/views.py:2622`, referência em `app/chamados/views.py:1440`. Testes em `app/api/tests/test_hx_api_estado.py:43` e `app/chamados/tests/test_hx_simetria_toque.py:66`. Teto estimado de 15 linhas de servidor e 50 de teste. Cliente nativo e seu teto [nao verificado].
- Piora dessa opção. Clientes antigos podem deixar de enviar horas até a atualização, e as respostas legítimas de 07:00 fora da escala continuam barradas, inclusive as antigas. (`app/api/views.py:2628`, `app/chamados/services/materializacao.py:725`)
- **Administrador passar.** Em novo aval, registrar a confirmação explícita da hora no ato de resposta da correção administrativa e fazê-la chegar ao derivador compartilhado, inclusive nas leituras históricas. `ato_por` e `ato_motivo` são campos existentes. Produto em `app/chamados/services/acoes_disputa.py:518`, `app/chamados/services/disputa_emissao.py:1742`, `app/chamados/services/materializacao.py:725`, `app/chamados/juizes.py:452`. Teto proposto de 60 linhas de produto e 120 de teste. [nao verificado]
- Piora dessa opção. Uma liberação abrangente poderia plantar respostas de relógio intocado. A exceção deve pertencer à correção explícita daquela resposta. Testes de regressão em `app/chamados/tests/test_hx_crivo_relogio.py:83`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:296`.

**Leitores afetados pelo segundo conserto**

- `_slot_esperado` pode passar de `PLANTIO_SEM_TS` para `SLOT`, alterando o julgamento de lastro. (`app/chamados/juizes.py:455`, `:833`)
- O par do intervalo pode passar a derivar a metade antes recusada. Permanecem as guardas de ordem e paridade. (`app/chamados/services/materializacao.py:242`, `:250`)
- O vigia pode reclassificar `slot_nao_derivavel`, inclusive para a rotina de reparo do passivo. (`app/chamados/services/vigia_carimbo.py:65`, `app/chamados/services/passivo_validado.py:499`)
- Resolver, fio, calendário e explicador passam a refletir a admissibilidade da resposta corrigida pela mesma autoridade. (`app/chamados/services/resolver_caso.py:109`, `app/chamados/services/fio.py:473`, `app/colaboradores/services/calendario.py:164`, `app/chamados/services/explicador.py:129`)

**5. AVISO AO RONALD**

O aval informa 63 respostas de 28 pessoas. A conferência ainda falta. [nao verificado]  
Aplicativo [___], site estimado [___], canal indeterminado [___]. [nao verificado]  
Com a escala acertada, estimamos que [___] passariam pelo crivo. [nao verificado]  
Ainda há [___] respostas em dias sem batida. [nao verificado]  
Hoje até o Outro horário do administrador pode recusar 07:00. (`app/chamados/services/materializacao.py:725`)  
Proponho primeiro exigir o toque no aplicativo e avaliar a liberação da correção explícita. [nao verificado]

Nenhum arquivo alterado. Sonda e testes não executados. O anexo fornecido substituiu o arquivo `x_1_aval.txt`, ausente na cópia. [nao verificado] [nao verificado]

## 30/12 14:35 · sessao f54e97ed1327 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: corrigir e repetir a verificação | onde: CLAUDE.md:166–170

**1. Os três bloqueios anteriores**
- (a) Fechado. Trava, releitura e novo julgamento antes de encerrar. `app/ponto/services/geofence.py:460–470`
- (b) Fechado quanto ao posto antigo. Resta a mistura entre empresas descrita abaixo. `app/colaboradores/services/colaborador.py:169–178`
- (c) Fechado para alterações posteriores à abertura da gaveta. O token inclui os IDs, mas resta uma corrida durante sua construção. `app/chamados/services/acoes_chamado.py:35–41`

**2–3. Travas**
- Ordem colaborador → disputa → chamado → pergunta. A anotação de batida também começa pelo colaborador. `app/chamados/models.py:3325–3368`, `app/ponto/registro_batida.py:353–355`
- `verificar_geofence` trava o colaborador antes de procurar o chamado vivo. A fusão trava também o chamado. Se o fechamento ganhar primeiro, nasce outro chamado. `app/ponto/services/geofence.py:358–369`, `app/chamados/services/contexto.py:160–163`, `app/chamados/models.py:541`
- Nenhuma espera circular demonstrada nessas portas. Demais caminhos [nao verificado].
- Evento após commit. O comando solta as travas a cada chamado, quando executado sem transação externa. `app/ponto/signals.py:349–350`, `app/ponto/services/geofence.py:459–471`, `app/ponto/management/commands/reconciliar_geofence.py:34`

**4–6. Cadastro, consultas e releitura**
- Chamadas de produção de `salvar_inteiro`: vincular (`posto`), editar (`cadastro`) e transferir (`posto`). As demais operações preservam o posto existente. `app/colaboradores/views.py:443,1634,1694`, `app/colaboradores/services/colaborador.py:35–48,169`
- O token acrescenta uma consulta por GPS. Existe chamada em laço em `fio.py:883`, mas GPS do produtor normal fica fora dos órfãos regularizáveis. `app/chamados/services/disputa_emissao.py:818–827,878–889`, `app/chamados/models.py:4658–4675`
- Teto de 75 permanece. Teste de 3 contra 33 batidas exige custo constante. Execução [nao verificado]. `app/chamados/tests/test_resolver.py:653–654`, `app/chamados/tests/test_resolver_gaveta.py:76–80`
- Sim. O `refresh_from_db()` integral invalida a relação carregada e a recursão consulta novamente o posto. `app/ponto/services/geofence.py:433,462–463`

**7. GPS inteiro**
- Quadro em lote, retiradas riscadas, posto atual e posto de nascimento. Seleção altera mapa, rótulo e ID enviado. `app/chamados/services/resolver_caso.py:188–209`, `app/templates/chamados/partials/_resolver_pessoa.html:84–97`, `app/templates/chamados/partials/_js_resolver.html:848–858`
- Aceite das oito distintas, recusa da escolhida com trilha individual e seleção da vigésima têm testes. Resultados [nao verificado]. `app/chamados/tests/test_resolver_decide.py:98–118`, `app/chamados/tests/test_resolver_atos.py:234–258`, `app/core/tests/test_smoke_resolver_portas.py:312`

**8. Bloqueios pelos caminhos de produção**
- **B1.** A gaveta lê as batidas, o Espelho altera o conjunto e só depois o token consulta novamente. O administrador recebe o quadro antigo com token novo, que passa na confirmação. `app/chamados/services/resolver_caso.py:444–448,215`, `app/ponto/views.py:3530–3549`, `app/chamados/services/fio.py:986`
- **B2.** Transferência entre CNPJs grava posto e empresa novos. Cadastro antigo devolve a empresa anterior e agora conserva o posto novo. A folha lê essa empresa. `app/colaboradores/views.py:1598,1634,1693–1694`, `app/colaboradores/services/colaborador.py:169–178`, `app/folha/services/gestao_fechamento.py:124–145`
- **B3.** Batida de substituição acusa pelo posto efetivo. Transferir a pessoa para perto dessa batida pode encerrar a acusação ainda válida pelo posto da substituição. `app/api/views_core.py:567,662,777`, `app/ponto/models.py:103–105`, `app/ponto/services/geofence.py:258,433–451`
- **B4.** A edição das coordenadas ou raio do próprio posto pode gravar depois do segundo julgamento e antes do fechamento. A trava do colaborador não cobre essa escrita. `app/colaboradores/views.py:1056–1079`, `app/colaboradores/services/estrutura.py:157–176`, `app/ponto/services/geofence.py:461–468`

**9. Processo antigo e fila**
- Sinal aditivo, assinaturas públicas preservadas. O processo antigo pode transferir sem disparar o evento e renderizar template novo sem `gps_batidas`. Ocorrência durante publicação [nao verificado]. `app/colaboradores/models.py:453`, `app/ponto/apps.py:10–11`, `app/templates/chamados/partials/_resolver_pessoa.html:93`, `bin/deploy.sh:2–15`. Fila 1.
- Fila 2. Raiz descartada na reavaliação quando existe lista. `app/ponto/services/geofence.py:409–414`
- Fila 3. Aceite oferecido com zero batidas de pé. `app/chamados/services/resolver_caso.py:216–219`
- Fila 4. Comando omite a nova contagem `recusados_mudou`. `app/ponto/services/geofence.py:470–472`, `app/ponto/management/commands/reconciliar_geofence.py:46–48`

Anexos examinados pelo texto fornecido. Reprodução em execução, frequência em produção e resultado da pista [nao verificado].

## 30/12 14:34 · sessao ba7b79b7fe24 · - · - · origem=Ronald (tmux)

- `app/chamados/tests/test_escala_botao_admin.py:28-51,71-115` — tetos de consultas, igualdade dos totais, escopo e botões. O teste da presença síncrona do quadro precisa acompanhar a carga separada.
- `app/core/tests/test_smoke_escala_botao_admin.py:11-28` — quadro sem caso, nas duas cascas.
- `app/chamados/tests/test_resolver_decide.py:458-478` e `test_resolver.py:589-654` — teto de 75 consultas.
- `app/chamados/tests/test_resolver_gaveta.py:68-85` — GPS com 3 e 33 batidas, custo constante e texto dos contadores.
- `app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:59-76` — exatamente oito consultas.
- `app/templates/chamados/partials/_js_resolver.html:80-101,157-161,483-485,493-501` — atualização integral da lista, seleção dos elementos obrigatórios, decremento do contador/plural e troca dos textos após decisão.
- `app/chamados/tests/test_resolver_decide.py:1307-1311,1484,1604` — contratos de fonte e renderização direta do JS. A Folha precisa preservar esses comportamentos na extração prevista em `app/docs/CORTES.md:3780`.
- `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:156-202` — exatamente duas aberturas da gaveta, duas cargas do espelho e um POST, em ordem. A carga do quadro precisa ser identificável separadamente.
- `app/chamados/tests/test_resolver_decide.py:251`, `test_resolver_atos.py:323`, `test_resolver_conversa.py:209,304` e `test_resolver_validacao_lote.py:415-443` — atomicidade e tratamento de falhas.
- `app/core/tests/test_contract_direcao_a16.py:112-118`, `test_contract_import_local_resolve.py:59,97`, `bin/tests/test_import_tardio_contra_o_ar.sh:23-44` — imports e compatibilidade com código no ar.
- `app/core/tests/test_rota_pede_sessao.py:255-268`, `test_contract_template_bem_formado.py:162-186` — nova rota e fragmento entram nos censos existentes.
- `app/docs/RELATO.md:30246,30316,30318,30328,30331,30333` identifica Uniformes, chat, batida recusada e O280 no c58. Interseção exata dos arquivos dessas árvores [nao verificado]. GPS compartilha `resolver_caso.py:188-230,451`, `_resolver_pessoa.html:92-96,184,191`, `resolver.html:74` e o teste `test_resolver_gaveta.py:68-85`.
- Limite de tamanho específico por arquivo [nao verificado]. A Folha tem 498 linhas movidas além das 192 novas e espera decisão sobre teto em `app/docs/RELATO.md:9,30386`.
- Aval compatível com `CLAUDE.md:14-31`, `.claude/skills/cura-e-selos/SKILL.md:12-20`, `.claude/skills/front-ui/SKILL.md:12-17`, `.claude/skills/fila-e-dossie/SKILL.md:33-38` e os cortes expressamente emendados de `app/docs/CORTES.md:3665-3682,3843-3856`. Testes executados [nao verificado].

## 30/12 14:33 · sessao 41b9d7cd7134 · FOLHA-GESTAO-ETAPA-4 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suíte | onde: app/templates/chamados/partials/_js_resolver_gaveta.html:1

**Diff entregue na cópia, dentro do teto.**

| Linhas | Entregues | Teto |
|---|---:|---:|
| Produto efetivamente novo | 156 | 200 |
| Testes | 295 | 300 | [nao verificado]
| Movimentadas com recuo idêntico | 410 | Isentas |

Contagem contra a BASE, incluindo o novo arquivo `app/templates/chamados/partials/_js_resolver_gaveta.html:451`.

### H-1 a H-8

| Item | Implementação | Referência |
|---|---|---|
| H-1 | Gaveta compartilhada. As 41 funções nomeadas da BASE estão presentes, sem repetição. | `app/templates/chamados/partials/_js_resolver_gaveta.html:447` |
| H-2 | Preservação da coordenação da lista, dos contadores e do avanço. | `app/templates/chamados/partials/_js_resolver.html:559` |
| H-3 | Competência pelo corte da empresa da pessoa, sem filtros adicionais. | `app/chamados/views_resolver.py:514` |
| H-4 | Zero caso com espelho da competência e gaveta aberta. | `app/chamados/views_resolver.py:571` |
| H-5 | Nome abre Resolver conforme permissão. Ficha disponível conforme direito existente. | `app/templates/folha/_gestao_lista.html:35`, `app/templates/folha/_gestao_colunas.html:17`, `app/folha/views_gestao.py:231` e `:340` |
| H-6 | Marca temporária por pessoa e competência, reaplicada após troca HTMX. | `app/templates/folha/gestao.html:51` |
| H-7 | Fechamento devolve o foco ao nome. | `app/templates/folha/gestao.html:71` |
| H-8 | Testes de navegador, fonte, competência, permissões e preservação da lista. | `app/core/tests/test_smoke_resolver_portas.py:249`, `app/folha/tests/test_smoke_gestao_folha.py:627`, `app/chamados/tests/test_resolver_decide.py:1314` |

### Mutantes para certificação

| Teste | Mutante a matar | [nao verificado]
|---|---|
| `test_folha_usa_competencia_da_pessoa_sem_filtros` | Usar o período padrão ou o corte de outra empresa. `app/chamados/tests/test_resolver_gaveta.py:175` |
| `test_folha_zero_caso_carrega_espelho_e_sem_folha_preserva_gaveta` | Retirar o espelho de zero caso, perder `folha` na releitura ou aceitar competência malformada. `app/chamados/tests/test_resolver_gaveta.py:195` |
| `test_folha_zero_respeita_direito_de_abrir_calendario` | Retirar a guarda do calendário. `app/chamados/tests/test_resolver_gaveta.py:217` |
| `test_nome_resolver_respeita_a_mesma_porta_na_lista_e_colunas` | Liberar o nome incondicionalmente ou omitir a permissão no parcial. `app/folha/tests/test_gestao_folha.py:337` |
| `test_nome_abre_resolver_na_competencia_e_marca_ultima_decisao` | Retirar a marca, sua reaplicação ou a devolução do foco. `app/folha/tests/test_smoke_gestao_folha.py:627` |
| `test_conversa_cobranca_e_resposta_incerta_com_zero_nao_marcam` | Marcar após conversa, cobrança ou resposta perdida. `app/folha/tests/test_smoke_gestao_folha.py:714` |
| `test_extracao_conserva_funcoes_sem_repetir` | Apagar ou duplicar uma função da BASE. `app/chamados/tests/test_resolver_decide.py:1314` |
| `test_gaveta_decide_atualiza_contador_avanca_e_fecha` | Retirar a atualização dos contadores ou o avanço. Este é o teste de preservação que deve passar também na BASE. `app/core/tests/test_smoke_resolver_portas.py:249` |

A conferência estática encontrou as 41 funções da BASE e nenhuma repetição. Os tetos existentes de consultas foram preservados nos testes. `app/folha/tests/test_gestao_folha.py:512`

**Certificação pendente:** RED, mutantes, navegador, suíte e contagem efetiva de consultas [nao verificado]. [nao verificado]

**RELATO:** quantidade de pessoas do Admin com zero caso por motivo e empresa [nao verificado].

LEI-AKITA: origem=app/templates/chamados/partials/_js_resolver_gaveta.html, testemunha=chamados:resolver_pessoa, RED=test_smoke_gestao_folha e test_resolver_gaveta, quem-mais-le=tela Resolver, juizes novos=0, padrao=Single Source of Truth.

## 30/12 14:32 · sessao 23cb8383066d · - · - · origem=Ronald (tmux)

Item 3 concluído e encaminhado ao agente principal, com referências das portas, efeitos, frases, formulários intermediários e tratamento de GPS. A leitura de `estado_aplicacao_pergunta` já existe e pode ser reaproveitada com zero consultas adicionais. Nenhum arquivo foi alterado e nenhuma medição de banco foi executada.

## 30/12 14:32 · sessao 406ab7adadde · - · - · origem=Ronald (tmux)

Item (4) investigado e entregue ao agente principal, incluindo a lista de 16 motivos, fontes de apresentação, diferença entre lista viva e lavrada, risco de consulta por pessoa e preservação das notas gravadas. Também entreguei a análise estática do crivo de 07:00. Contagens de produção e testes executados [nao verificado]. [nao verificado]

## 30/12 14:29 · sessao db58c61a40fb · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: dossiê das duas peças | onde: CLAUDE.md:175 [nao verificado]

**1. Regra viva**

- Itens (1) e (2) compatíveis com as emendas expressas sobre o quadro da escala, preservando as permissões dos botões. app/docs/CORTES.md:3671,3848.
- Itens (3) a (6) podem seguir nos limites do aval. O rito atende ao CLAUDE.md:175-178 e à .claude/skills/cura-e-selos/SKILL.md:53.

**2. Registro do juiz**

- A autoridade já está declarada e selada. Não precisa de novo registro de juiz. app/core/juizes.py:1348, app/escala/tests/test_contract_juiz_escala.py:168.
- **Observação 1:** registrar no dossiê fonte, unidade, universo e exclusões da nova contagem, conforme .claude/skills/cura-e-selos/SKILL.md:15.
- **Observação 2:** a maioria é sobre os dias ruins, enquanto M é o total contado. A direção do deslocamento precisa respeitar a distância circular. app/escala/services/escala_descreve.py:43-58, app/escala/regua_defesa.py:393-414.

**3. Textos dos botões**

- **Observação 3:** Confirmar pode apenas encerrar uma pendência quando a batida já existe, ou gravar duas batidas do intervalo. app/chamados/services/materializacao.py:1047-1079.
- **Observação 4:** Outro horário pode sofrer recusa, inclusive pelo crivo dos horários padrão. A porta guarda a resposta original na trilha quando a correção é efetivada. app/chamados/services/acoes_disputa.py:513-546, app/chamados/services/materializacao.py:725-734.
- Autorizar, Dar ciência, Não aceitar e os três atos de GPS estão coerentes com os efeitos descritos. app/chamados/services/resolver_he.py:143-181, app/chamados/services/validacao.py:1087-1130, app/chamados/services/acoes_chamado.py:222-342.

**4. Motivos da disputa**

O catálogo declarado em `DisputaSupervisao.MOTIVOS_CHOICES` contém 16 valores (app/chamados/models.py:1963-1980):

- `orfao_14h`, `saida_sem_entrada`, `colisao_escala`, `ordem_substituicao_invalida`
- `posto_desativado`, `sem_posto`, `em_ferias`, `batida_fora_escala_grave`
- `gps_ausente`, `foto_ausente`, `gps_mock`, `device_comprometido`
- `liveness_indisponivel`, `ancora_ausente`, `intervalo_saida`, `intervalo_volta`

**Demais observações**

- **Observação 5:** preservar a distinção entre horário recebido e resposta considerada válida pelo crivo. app/chamados/services/materializacao.py:717-734.
- **Observação 6:** os selos de apresentação devem cobrir as duas cascas. .claude/skills/front-ui/SKILL.md:16.
- **Observação 7:** medidas de produção, origem das 63 respostas, tempos e situação efetiva do GPS no ar [nao verificado].

## 30/12 14:27 · sessao 0ec2341dda37 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e suíte | onde: app/ponto/services/geofence.py:459

- **H-1** — Releitura integral sob a trava, novo julgamento pelo mesmo juiz e registro de `recusados_mudou`. `app/ponto/services/geofence.py:459–478`
- **H-2** — Cadastro antigo preserva o posto vigente. `app/colaboradores/services/colaborador.py:169`
- **H-3** — Token GPS inclui os IDs ordenados das batidas de pé. `app/chamados/services/acoes_chamado.py:35–41`
- **H-4** — Três cenários RED escritos, com os mutantes descritos abaixo.
- **H-5** — Variável intermediária eliminada e asserções agrupadas preservando as verificações. `app/chamados/services/resolver_caso.py:224`, `app/chamados/tests/test_resolver_atos.py:257–268`
- **H-6** — Nenhuma expectativa conflitante encontrada nas chamadas examinadas. `app/colaboradores/tests/test_empresa_corte_com_arquivo.py:73–74`, `app/core/tests/test_chave_contas.py:671–678`, `app/chamados/tests/test_resolver_decide.py:1801–1802`

### RED-CERTO

| Teste | Falha esperada na BASE e mutante | [nao verificado]
|---|---|
| `test_reconciliar_geofence.py:174` | Fechamento indevido após entrada da nova ocorrência. Restaurar o encerramento pelo julgamento anterior. |
| `test_reconciliar_geofence.py:159` | Cadastro antigo devolve o posto. Remover a inclusão de `posto` nos reservados. |
| `test_resolver_atos.py:206` | Troca de batidas com quantidade igual permite decisão pela gaveta antiga. Remover os IDs de pé do token. |

Execução dos REDs e mutantes **[nao verificado]**, conforme o rito solicitado.

### Teto medido contra `06e2a58b`

| | Entradas | Teto |
|---|---:|---:|
| Produto | 165 | 165 |
| Testes | 220 | 220 | [nao verificado]

Diff pronto na cópia, sem commit. Sintaxe conferida por AST nos seis arquivos alterados e `git diff --check` sem ocorrências. Suíte pendente de certificação. [nao verificado]

**PERGUNTAS DE LEI: 0.**

## 30/12 14:21 · sessao 240a1c9cceb7 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | bloqueia 4 | saldo 1 | cabe nao | proximo: encerrar pelo item (3) | onde: CLAUDE.md:277-281

**1. B1 — Pergunta ressuscitada após transferência**

- **Antigo:** o C20 já consulta a empresa atual. A novidade é o arquivo guardar uma pergunta cujo silêncio pode desaparecer antes da devolução. `app/chamados/juizes.py:1224,1232`.
- **Produtor:** editar cadastro permite mudar empresa mesmo com disputa aberta. Transferir posto tem guarda de disputa. A medida encontrou zero vínculos cruzados e zero trilhas recentes. `app/colaboradores/views.py:1517-1524,1598,1634,1692`; `x_2_medida.txt:5-6`.
- **Estrago:** pergunta de disputa mista reaparece como pendente no aplicativo. Pode voltar a receber resposta. Dinheiro alterado [nao verificado]. `app/chamados/services/pergunta_no_app.py:127`.
- **BLOQUEIA:** existe porta de produção pertinente. Aplica-se também “Duvida bloqueia”. `CLAUDE.md:169-171`.

**Cura proposta — 18 linhas de produto:**

Em `app/chamados/juizes.py:1208`, inserir seis linhas:

```python
    guardados = {}
    ids = {getattr(p, 'pk', None) for p in perguntas or ()} - {None}
    if ids and not acervo:
        for em, pks in CompetenciaArquivada.objects.filter(arquivado_em__isnull=False).values_list('arquivado_em', 'alcance__perguntas'):
            for pk in ids.intersection(pks or ()):
                guardados[pk] = max(em, guardados.get(pk, em))
```

- `:1232` inserir `guardado = guardados.get(getattr(perguntas[i], 'pk', None)) if perguntas else None` e trocar `(fechado, arquivado)` por `(fechado, arquivado, guardado)`. **2 linhas.**
- `:1368` trocar `dias_trancados(pares)` por `dias_trancados(pares, perguntas=perguntas)`. **1 linha.**
- `app/chamados/services/carga_pergunta_viva.py:78` acrescentar os imports `dias_trancados, _dia_de_turno_da_pergunta`. Em `:88` trocar a atribuição por `self._dias_trancados = dict(zip((p.pk for p in perguntas), dias_trancados(` e a continuação `[(p.disputa.colaborador, _dia_de_turno_da_pergunta(p)) for p in perguntas], perguntas=perguntas)))`. Em `:146` trocar o retorno por `return self._dias_trancados[p.pk]`. **4 linhas.**
- `app/chamados/services/raiox.py:165` importar `JSONArray` de `django.db.models.functions`. Em `:168-170`, substituir o EXISTS por:

```python
        arquivo = Exists(CompetenciaArquivada.objects.filter(arquivado_em__isnull=False).alias(mes_absoluto=F('ano') * 12 + F('mes')).filter(
            Q(empresa_id=OuterRef('disputa__colaborador__empresa_id'), mes_absoluto__gte=mes_civil, mes_absoluto__lte=mes_civil + 1) |
            Q(alcance__perguntas__contains=JSONArray(OuterRef('pk')))))
```

- `:175` acrescentar `perguntas=candidatas` à chamada. **5 linhas em raiox.**
- RED: no cenário misto de `app/chamados/tests/test_arquivo_competencia.py:142-162`, trocar empresa pelo POST de cadastro, conferir empresa gravada, C6 avulso, lote, aplicativo e créditos, retornar à empresa original e continuar a prova. **13 linhas propostas.** Execução, dublês e custo adicional [nao verificado]. A cura isolada já excede as sete linhas disponíveis.

**2. B2 — Dois arquivos capturam o mesmo chamado**

- **Novo:** o fechamento antigo recalcula a competência, mas a duplicação de alcance gravado nasce nesta peça. `app/chamados/services/competencia_trancada.py:107,197,281`.
- **Produtor:** arquivar novembro enquanto outro administrador confirma outubro antes de terminar o encerramento. A medida encontrou 19 chamados com perguntas vivas em mais de um mês arquivável. Frequência da corrida [nao verificado]. `x_2_medida.txt:3`; `app/chamados/services/competencia_trancada.py:242,290`.
- **Estrago:** dois alcances guardam o mesmo PK. Devolver um mês pode deixar o chamado retido pelo outro. Há trilha dos atos. `app/chamados/juizes.py:2703-2706`; `app/chamados/services/competencia_trancada.py:286,405`.
- **BLOQUEIA:** “mistura dado em silencio”. `CLAUDE.md:166-167`.

Cura na origem, `app/chamados/services/competencia_trancada.py`, **2 linhas que entram**.

- `:196` trocar a atribuição de `ativos` por `ativos = {(a, m): al.get('chamados', {}) for a, m, al in CompetenciaArquivada.objects.filter(empresa_id=empresa_id, arquivado_em__isnull=False).values_list('ano', 'mes', 'alcance')}`.
- `:204` trocar `if chave not in ativos or calado:` por `if (chave not in ativos or calado) and not any(str(ch.pk) in ids for outra, ids in ativos.items() if outra != chave):`.
- RED: em `app/chamados/tests/test_arquivo_competencia.py:110`, acrescentar pergunta de outubro à disputa. Substituir `:114` por seis linhas que suspendem o disparo, arquivam novembro e outubro, conferem ausência do PK no alcance de outubro e executam o encerramento da geração de novembro. Preservar a prova de devolução em `:124-126`. **7 entram, 1 sai.** Execução [nao verificado].

**3. B3 — Seletor de status devolve chamado individual**

- **Antigo:** a transição humana permite reabrir chamado. A regressão é permitir furar a devolução mensal obrigatória. `app/chamados/models.py:158-174`; `app/chamados/views_arquivar.py:82-83`.
- **Produtor:** seletor do detalhe pelo [nome]. Há 18 trocas históricas, três para aberto. Quantas envolveriam arquivados [nao verificado]. `app/templates/chamados/detalhe_local.html:393`; `app/chamados/catalogo/motor.py:151-157`; `x_2_medida.txt:10`.
- **Estrago:** apaga via e carimbo de encerramento, deixando o estado incompatível com o arquivo. Há trilha. `app/chamados/models.py:290-296,340-347`.
- **BLOQUEIA:** “entrega obrigatoria [...] da fatia nao cumpridos”. `CLAUDE.md:168`.

Inserir após `app/chamados/models.py:162`, **2 linhas**:

```python
            if self.via_encerramento == 'competencia_arquivo':
                raise ValueError('Este chamado saiu com o mês inteiro. Devolva o mês.')
```

RED: em `app/chamados/tests/test_arquivo_competencia.py:214`, acrescentar quatro linhas, login de superusuário, POST em `chamados:detalhe_local` com `novo_status='aberto'`, conferência da recusa no `HX-Trigger` e da via preservada. Execução [nao verificado].

**4. B4 — Arquivar produz escrita financeira**

- **Antigo:** o encerramento pela tranca já dispara o mesmo ouvinte. `app/chamados/services/competencia_trancada.py:338`; `app/chamados/signals.py:143-158`.
- **Produtor:** duas regularizações confirmadas sem batida, ambas de pessoas com disputa aberta. Arquivar a última disputa aberta pode liberar a materialização. `x_2_medida.txt:7-8`; `app/chamados/services/regularizacao_ext.py:117-125,214-228`.
- **Estrago:** cria, corrige ou remove batidas, recompõe turnos e pode recalcular competência exportada. A devolução do arquivo não desfaz isso. `app/chamados/services/regularizacao_ext.py:67-94,133-156`; `app/ponto/registro_batida.py:201-236`; `app/ponto/services/fechamento.py:707-713`; `app/chamados/services/competencia_trancada.py:389-423`.
- **BLOQUEIA:** entrega obrigatória da regra (b) do contrato. Alteração monetária efetiva [nao verificado]. `x_4_contrato.md`, seção 6; `CLAUDE.md:166-168`.

**Cura direta — duas linhas:**

- `app/chamados/signals.py:143` trocar `if raw or created or not instance.fechada_em:` por `if raw or created or not instance.fechada_em or getattr(instance, 'motivo_fechamento', '') == 'competencia_arquivo':`.
- `app/chamados/services/becos.py:22` acrescentar `and getattr(ch, 'via_encerramento', '') != 'competencia_arquivo'` ao retorno. O beco pode fechar ordinariamente antes do encerramento da disputa pelo arquivo. `app/chamados/models.py:358`; `app/chamados/services/becos.py:58-63`.

**Ao devolver:** C6 vivo reabre a disputa e o futuro fechamento ordinário retoma a regularização. Se C6 deixou de estar vivo, a regularização pode ficar confirmada sem novo gatilho. As portas de confirmação procuram estado `aguardando`. Incidência [nao verificado]. `app/chamados/services/competencia_trancada.py:420`; `app/chamados/views_regularizacao.py:201-205`.

**Há outros caminhos**, que exigem fechar mais quatro linhas:

- `app/chamados/signals.py:167` aplicar a mesma guarda de motivo do `:143`. S144 pode materializar carimbos e emitir evento indireto. `app/chamados/services/materializacao.py:2610-2637`.
- `app/chamados/signals.py:388` trocar `if raw or created:` por `if raw or created or instance.via_encerramento == 'competencia_arquivo':`. O filho encerrado pode acordar reconciliação financeira. `app/chamados/reconciliador.py:647-668`.
- `app/chamados/signals.py:202` trocar a leitura por `instance._b5_status_antes, instance._b5_via_antes = ChamadoColaborador.objects.filter(pk=instance.pk).values_list('status_local', 'via_encerramento').first() or (None, None)`.
- `:224` trocar `if candidato:` por `if candidato and getattr(instance, '_b5_via_antes', '') != 'competencia_arquivo':`. O evento da devolução pode chegar ao reconciliador depois do cartório calado. `app/chamados/reconciliador.py:1698-1712,1780-1804`.

RED direto: ampliar `app/chamados/tests/test_arquivo_competencia.py:241-257` com regularização confirmada e item de batida. Confirmar arquivo, executar callbacks entre encerramento do chamado e disputa, conferir motivo, zero batidas, regularização confirmada e disputa reaberta ao devolver. **16 entram, 2 saem.** Provas adicionais das demais cascatas [nao verificado].

**5. B5 — Mistura de versões no pouso** [nao verificado]

- **Novo:** importação tardia antiga passa a exigir modelo novo e a gaveta exige rota nova. `app/chamados/services/competencia_trancada.py:37`; `app/ponto/services/fechamento.py:1812,1832`; `app/chamados/urls.py:44`.
- **SALDO de código, zero linhas.** Falta recibo do degrau 1 nas três cascas já aquecidas, inclusive saída dos avulsos sobreviventes. O protocolo informado cobre essa necessidade. Resultado efetivo [nao verificado]. `bin/deploy.sh:302-307,330-351`; `CLAUDE.md:167-168`.

**6. Fila 3 — O teste cai** [nao verificado]

A diferença exigida de uma chamada fica zero, pois as portas chamam `_marcos_do_periodo`. Execução [nao verificado]. `app/chamados/tests/test_e4b_c4_orm.py:135-138`; `app/chamados/juizes.py:1227`.

Trocar em `app/chamados/tests/test_e4b_c4_orm.py`, **6 linhas**:

- `:48,158` — `from ponto.services import fechamento` → `from chamados import juizes`.
- `:57,174` — `fechamento.periodo_trancado` → `juizes._marcos_do_periodo`.
- `:95,187` — `mock.patch.object(fechamento, 'periodo_trancado', side_effect=periodo)` → `mock.patch.object(juizes, '_marcos_do_periodo', side_effect=periodo)`.

**Conta e decisão**

Em `app/chamados/tests/test_arquivo_competencia.py`, identifiquei 16 linhas recuperáveis sem retirar asserções:

- B2 — quatro linhas vazias `:4,10,21,25` e reunir as asserções `:100-101,118-119`. Economiza 6.
- B3 — reunir as asserções de `:115-117,125-126,155-156`. Economiza 4.
- Fila 3 — reunir em tuplas as asserções de `:169-170,233-234,387-388,401-402,404-406`. Economiza 6.
- B1 e B4 — cortes equivalentes restantes, preservando todas as provas, [nao verificado].

**Produto:** 393 + 18 + 2 + 2 + 6 = **421/400**.  
**Teste:** 500 + 46 − 3 − 16 = **527/500**, antes das provas adicionais de B4. Certificação final [nao verificado]. [nao verificado]

**DECISÃO:** encerrar esta peça pela saída do item (3). Usar a gaveta existente e a lista ao DP. A operação dos 166 chamados pela tranca antiga já tem aval próprio. `CLAUDE.md:270-281`; `app/chamados/views_arquivar.py:60,185`; `x_3_aval.txt:1`.

PERGUNTAS DE LEI: 0

## 30/12 14:20 · sessao 6bd093bdaab5 · - · - · origem=Ronald (tmux)

**B4 bloqueia.** Arquivar fecha disputa e dispara a materialização de regularizações confirmadas. A via antiga da tranca já tinha esse efeito. Há duas regularizações potencialmente alcançáveis na medida fornecida. O cruzamento efetivo com os meses arquiváveis permanece [nao verificado]. `app/chamados/services/competencia_trancada.py:338`, `app/chamados/signals.py:135-158`, `app/chamados/services/regularizacao_ext.py:214-232`.

O conserto direto exige duas linhas de produto.

- `signals.py:143`: acrescentar `or getattr(instance, 'motivo_fechamento', '') == 'competencia_arquivo'` à guarda.
- `services/becos.py:22`: acrescentar `and getattr(ch, 'via_encerramento', '') != 'competencia_arquivo'` ao predicado `_resolv`.

A segunda linha impede que a relavra S2 feche a disputa por `veredito` entre o encerramento do chamado e o da disputa, escapando da primeira guarda. `app/chamados/models.py:357-366`, `app/chamados/veredito_lavrado.py:288`, `app/chamados/signals.py:255-266`, `app/chamados/services/becos.py:58-63`.

Ao devolver, a disputa reabre se houver pergunta viva. O posterior fechamento ordinário retoma a regularização. Se nenhuma pergunta continuar viva, existe risco de regularização confirmada permanecer sem gatilho. As três portas de confirmação exigem estado `aguardando`. `app/chamados/services/competencia_trancada.py:419`, `app/chamados/models.py:2738-2745`, `app/chamados/views_regularizacao.py:201`, `app/api/views.py:2997`, `app/api/views_core.py:1302`.

Outras cadeias condicionais incluem reconciliação do pai, carimbos S144 e evento da célula emitido na devolução. Sua incidência real está [nao verificado]. Suprimir também essas cadeias exigiria pelo menos quatro entradas adicionais. `app/chamados/signals.py:162-181,219-243,386-405`, `app/chamados/reconciliador.py:647-668,1698-1712`.

O RED pelas portas existentes, incluindo captura dos callbacks entre fechamento do chamado e disputa, foi entregue ao agente principal. Execução [nao verificado].

## 30/12 14:18 · sessao 2e2905379fd7 · - · - · origem=Ronald (tmux)

**B1 — BLOQUEIA.** A tranca antiga já julgava pela empresa atual, mas o novo arquivo guarda perguntas que deveriam continuar caladas até a devolução. O cadastro permite trocar empresa inclusive com disputa aberta (`app/colaboradores/views.py:1517-1524,1598,1634`). A pergunta de disputa mista pode retornar como pendente (`app/chamados/juizes.py:1224,1644,1717-1718`, `app/chamados/services/pergunta_no_app.py:127`). Zero casos observados no dado fornecido não demonstra ausência do produtor. Aplica-se `CLAUDE.md:167-171`.

A correção proposta ao pai alcança o C20 avulso e em lote, a carga C6 e o crédito da Central, com 18 linhas de produto e 13 de teste. Execução e custo [nao verificado]. [nao verificado]

**B3 — BLOQUEIA.** A transição antiga permite reabrir chamado fechado pelo [nome]. O arquivo novo exige a devolução do mês inteiro (`app/chamados/catalogo/motor.py:151-157`, `app/chamados/views_arquivar.py:82-83`). A porta do detalhe apaga a via e o carimbo de encerramento (`app/chamados/models.py:158-174,290-296`), com trilha (`:340-347`). A regra aplicável é a entrega obrigatória da fatia (`CLAUDE.md:168`).

Inserir duas linhas em `app/chamados/models.py` após a linha 162:

```python
            if self.via_encerramento == 'competencia_arquivo':
                raise ValueError('Este chamado saiu com o mês inteiro. Devolva o mês.')
```

O teste pelo POST real, com superusuário, exige quatro linhas e foi entregue ao pai. A devolução mensal continua usando `reabrir`, porta distinta. Execução [nao verificado]. [nao verificado]

_8832 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
