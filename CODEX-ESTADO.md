# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 14:35** · publicado em **18/12/2026 14:35** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 14:35 · sessao c559b9036b38 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 2 | proximo: aplicar os diffs e repetir os REDs | onde: app/ponto/motor_calculo_v2.py:750

- **c65:** defeito preexistente na main. A expectativa de 15/11 está correta. (`app/ponto/motor_calculo_v2.py:750`, `app/docs/LEIS.md:119`).
- **c72 D16:** erro na comparação das chaves do teste. As demais asserções se sustentam pela leitura do código. (`app/ponto/turnos.py:1616`, `app/ponto/tests/test_intervalo_pre_assinalado.py:1551`).

## 1. Caminho do c65

### Atas e reivindicação

Os dois registros são S gravadas em 16/11, às 04h e 08h. Ambas as atas reconhecem essas batidas como entrada e saída. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1187–1189,957–969`).

| Ata | Marcos | Distâncias em minutos | L-084 |
|---|---|---:|---|
| 15/11 | 23:00–10:00 | 300 / 120 | Mantém os papéis |
| 16/11 | 00:00–12:00 | 240 / 240 | Cala os papéis |

Fonte: `app/ponto/tests/test_intervalo_pre_assinalado.py:1170–1189`, `app/ponto/motor_calculo_v2.py:2371–2375`.

A segunda ata sai no PASSO 1. A primeira publica `{16/11 04:00: E, 16/11 08:00: S}`. O conjunto `atas_recusadas` fica vazio, pois nenhuma segunda ata chegou a disputar aqueles minutos. (`app/ponto/turnos.py:1711–1723,1742–1746,1812–1819`).

### Pareamento e mudança do dia

| Etapa | Resposta |
|---|---|
| Juiz inicial | Mapa vazio. `_dia_do_turno` publica entradas gravadas E, e o lote contém duas S. (`app/ponto/motor_calculo_v2.py:981–994`) |
| Pareamento alimentado pela ata | E04–S08, período fechado de 240 minutos. (`app/ponto/turnos.py:873–894,1390,1428,1497`) |
| Dia geométrico | 15/11. A entrada 04h é anterior a 10h e a distância modular até 23h é 1.140 minutos, superior a 90. A saída 08h cabe no envelope da véspera, encerrado às 14h de 16/11. (`app/ponto/turnos.py:78–88,234–237,308–315`) |
| Alimentação do mapa | `04:00 → 15/11`, publicada pela cura. (`app/ponto/motor_calculo_v2.py:582–590`) |
| Releitura da ata | `_periodos_pelo_marco` enumera as datas civis das batidas. Examina somente 16/11. (`app/ponto/motor_calculo_v2.py:639–640,672`) |
| Aceitação indevida | A consulta informa somente as recusas por colisão. A segunda ata está fora desse conjunto e o leitor devolve seu período completo. (`app/ponto/motor_calculo_v2.py:677`, `app/ponto/juiz_batida.py:415–425`) |

**O dia vira 16/11 exatamente na linha 750:**

```python
_dmap[ent] = dia
```

A linha 755 também registra o aceite integral do par como pertencente ao dia 16. O laço mensal lê essa atribuição na linha 2865, grava-a na linha 3069 e entrega o mapa na linha 3301. (`app/ponto/motor_calculo_v2.py:745–760,2865,3069,3301`).

### Vínculo e limites da chamada

- O teste instancia o motor do primeiro vínculo, encerrado em 15/11, e chama `calcular_mes` abrangendo 15–16/11. Ambos os dias passam pelos limites inclusivos da chamada. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1176–1178,971–985,1190–1191`, `app/ponto/motor_calculo_v2.py:2926–2929`).
- A releitura da segunda ata seleciona sua geradora. Além disso, `eh_dia_trabalho` e `marcos_do_dia` consultam a célula do colaborador pela data solicitada, inclusive quando o vínculo recebido pelo motor é o primeiro. (`app/ponto/juiz_batida.py:319–329`, `app/escala/alimentacao.py:285–301`, `app/escala/models.py:1234–1243,1264–1282`).
- Com o dia errado já atribuído, a L-084 diária julga os marcos de 16/11. Os 240 minutos passam pelo ramo legado, abaixo do gatilho de 360 minutos, com desconto e indenização zerados. (`app/ponto/motor_calculo_v2.py:2961–2985,2120–2146,3344–3351`).

### O que faria a main

A main também entregaria **16/11, 240 trabalhados, desconto zero e indenização zero**, por um caminho ligeiramente diferente.

O lado removido de x_5 mostra que ela já descartava a segunda ata pela L-084 antes da disputa. Porém, a alimentação do mapa com a entrada gravada S ainda não existia. A releitura da ata de 16/11 conservava o período e a atribuição mensal recaía na data civil pela ausência da entrada no mapa. (`x_5`, lado removido, `app/ponto/turnos.py:1708–1718`, `app/ponto/motor_calculo_v2.py:571–580,729–736,2655–2666,3050–3096`).

Execução independente da main [nao verificado].

### A resposta pela regra

- **L-084:** 300/120 mantém a primeira ata apta a publicar papéis. 240/240 silencia a segunda. (`app/docs/LEIS.md:118`, `app/ponto/turnos.py:1703–1714`).
- **L-085:** o período pertence ao plantão reconhecido de 15/11. (`app/docs/LEIS.md:119`, `app/ponto/turnos.py:308–315`).
- **L-132:** protege o novo par após a troca de vínculo. Nesta fixture existe um único par. O ramo de virada exige um par anterior fechado e a confirmação dos dois juízos. (`app/docs/LEIS.md:155`, `app/ponto/motor_calculo_v2.py:2826–2827,2871–2901`).
- **Reivindicação:** a primeira ata que publica conserva os minutos que reivindicou. (`app/ponto/turnos.py:1803–1819`).

**Veredito: 15/11, 240 minutos, desconto zero, indenização zero.** A falha expõe o defeito da main que permaneceu na releitura da ata. A correção de D16 na publicação dos papéis está certa. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1193–1206`, `app/ponto/motor_calculo_v2.py:2182–2221`).

## 2. Falha c72 D16

`papel_por_minuto_da_ata` publica chaves `datetime` locais, sem fuso, truncadas ao minuto. O teste compara timestamps com fuso, produzidos por `instante()` e `localizar()`. (`app/ponto/turnos.py:1616–1617`, `app/ponto/tests/test_intervalo_pre_assinalado.py:17–18,1551`, `app/ponto/motor_calculo_v2.py:73–79`).

Corrigida a chave, a leitura sustenta todas as asserções seguintes:

| Asserção | Fundamentação |
|---|---|
| `atas_recusadas == set()` | A primeira ata tem distâncias 300/210 e sai pela L-084. A segunda, 60/0, publica os papéis. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1530–1552`, `app/ponto/turnos.py:1711–1714,1812–1819`) |
| Um período 04–08 | A ata de 16 recupera os instantes das batidas e aceita o par integral. (`app/ponto/motor_calculo_v2.py:663–760`) |
| Dia 16/11 | A entrada gravada S recebe a data da ata efetivamente aceita. (`app/ponto/motor_calculo_v2.py:745–755,2865,3069`) |
| Medidas `(240, 0, 0)` | Janela desligada. Duração declarada, ausência de pausa batida e bruto de exatamente 240 minutos acionam a guarda de jornada curta. (`app/ponto/tests/test_intervalo_pre_assinalado.py:915–918`, `app/ponto/motor_calculo_v2.py:2182–2221,3344–3351`) |
| Lista CxR vazia | A lista reinicia vazia. O julgamento diário 60/0 é negativo e a pontualidade conserva essa resposta. (`app/ponto/motor_calculo_v2.py:2719,1686–1694,2488,2652,2414–2444,3303`) |
| Partição | Previsto de 300 minutos, trabalhado de 240, HE zero e pendente zero. `240 + 0 + 0 = 240`. (`app/escala/utils.py:2421–2435`, `app/ponto/motor_calculo_v2.py:3401–3420`, `app/ponto/tests/test_intervalo_pre_assinalado.py:1383–1388`) |

Execução das asserções posteriores à falha da chave [nao verificado].

## 3. Correções mínimas

### Teste — D16 [nao verificado]

Normalizar a chave esperada conforme o contrato do publicador. (`app/ponto/turnos.py:1616–1617`).

```diff
diff --git a/app/ponto/tests/test_intervalo_pre_assinalado.py b/app/ponto/tests/test_intervalo_pre_assinalado.py
--- a/app/ponto/tests/test_intervalo_pre_assinalado.py
+++ b/app/ponto/tests/test_intervalo_pre_assinalado.py
@@ -1548,7 +1548,9 @@
         # D-1: |04-23|=300 e |08-11:30|=210. D: |04-03|=60 e 0.
         papeis = papel_por_minuto_da_ata(self.colab, vespera, DIA,
                                        celulas={vespera: ata1, DIA: ata2}, batidas=lote)
-        self.assertEqual({lote[0].timestamp: 'E', lote[1].timestamp: 'S'}, papeis)
+        self.assertEqual({
+            localizar(b.timestamp).replace(tzinfo=None, second=0, microsecond=0): papel
+            for b, papel in zip(lote, ('E', 'S'))}, papeis)
         self.assertEqual(set(), papeis.atas_recusadas)
         motor = self.motor(segundo)
         # 240 minutos fechados, duração declarada de 60, sem batida de pausa:
```

### Produção — c65

Transportar a autoria dos minutos no próprio resultado da publicação dos papéis. O leitor posterior consulta essa resposta antes de substituir o período. Isso também permite que uma ata de 16/11 efetivamente aceita corrija a geometria da véspera, conforme o controle c64 e D16. (`app/ponto/turnos.py:1812–1819`, `app/ponto/tests/test_intervalo_pre_assinalado.py:987–1022,1523–1563`).

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -46,8 +46,9 @@
 class _TurnosComAta(list):
-    def __init__(self, turnos, recusadas, batidas):
+    def __init__(self, turnos, recusadas, batidas, dia_por_minuto=None):
         super().__init__(turnos)
         self.atas_recusadas = recusadas
         self.batidas = batidas
+        self.dia_por_minuto = dia_por_minuto or {}
 
 def data_local(ts):
     """Data LOCAL (TZ do projeto) de um ts aware; None-safe. Publico:
@@ -1508,7 +1509,8 @@
     turnos = _fechar_aberto_na_pausa_sem_volta(turnos, bs, marcos_por_dia, cont_max_s, ultima_batida)
     # O partido (intra_max_s=0) usa os marcos internos como bordas de blocos.
     recusadas = getattr(papel_por_minuto, 'atas_recusadas', ()) if intra_max_s else ()
-    return _TurnosComAta(turnos, recusadas, batidas)
+    dia_por_minuto = getattr(papel_por_minuto, 'dia_por_minuto', None)
+    return _TurnosComAta(turnos, recusadas, batidas, dia_por_minuto)
 
 def marcos_do_template(te):
     """(marcos_intervalo, marcos_borda) com que o juiz pareia os turnos de um TipoEscala: o par de intervalo
@@ -1556,6 +1558,7 @@
 class _PapeisDaAta(dict):
     def __init__(self):
         super().__init__()
         self.atas_recusadas = set()
+        self.dia_por_minuto = {}
 
 
@@ -1816,6 +1819,8 @@
             continue
         for _m in _orfas:
             out[_m] = 'X'
+            out.dia_por_minuto[_m] = _d
         out.update(_reiv)
+        out.dia_por_minuto.update(dict.fromkeys(_reiv, _d))
         # A ATA DECLARA A PAUSA (R2b, aval Ronald 27/09 21:2x; LEI-AKITA 2 -- celula soberana).
         # Ate aqui as luzes de INTERVALO (`hii`/`hfi`) sairam deste mapa MUDAS: o juiz as devolve sem
@@ -1841,6 +1846,7 @@
         if len(_iv_distintas) >= 2:
             for _m in _iv_distintas:
                 out[_m] = 'Xi'
+                out.dia_por_minuto[_m] = _d
     return out
 
 
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -589,10 +589,11 @@
                     and (getattr(entrada, 'tipo', '') or '').upper()[:1] != 'E'):
                 mapa.setdefault(localizar(entrada.timestamp), turno.data_turno)
     trio = periodos_de_turnos(turnos)
-    return _periodos_pelo_marco(motor, batidas, trio)
+    return _periodos_pelo_marco(motor, batidas, trio,
+                               dia_por_minuto=getattr(turnos, 'dia_por_minuto', None))
 
 
-def _periodos_pelo_marco(motor, batidas, trio):
+def _periodos_pelo_marco(motor, batidas, trio, *, dia_por_minuto=None):
     """O MARCO manda, nunca o tipo gravado (E3 completa, ordem Ronald 26/09).
 
     O PROBLEMA, com nome e numero: em 23/09 o col369 bateu 07:01 E, 13:00 S, 13:59 S e 14:59 E. A
@@ -694,6 +695,12 @@
         ent, sai = resp.get('entrada'), resp.get('saida')
         if not ent or not sai:
             continue
+        # A releitura não pode tomar minutos já publicados por outra ata. [nao verificado]
+        if dia_por_minuto and any(
+            dia_por_minuto.get(_minuto(p['instante_luz']).replace(tzinfo=None), dia) != dia
+            for p in resp.get('papeis', ()) if p.get('acesa') and p.get('instante_luz')
+        ):
+            continue
         ent, _ok_e = _instante_real(ent)
         sai, _ok_s = _instante_real(sai)
         if not (_ok_e and _ok_s):
```

A correção conserva a distinção entre silêncio pela L-084 e recusa por colisão. Essa distinção importa porque o adaptador exclui períodos associados às recusas publicadas. (`app/ponto/turnos.py:1713,1812–1819`, `app/ponto/adaptador_motor.py:54–78`).

### Quem mais lê o sítio

- Montagem dos períodos nos motores (`app/ponto/motor_calculo_v2.py:3333,3442,3699,3993`).
- Pareamento do colaborador e turno vivo (`app/ponto/turnos.py:1904,1957–1960,2303–2310`).
- Fechamento por fatia e reaproveitamento dos papéis no ato (`app/ponto/services/fechamento.py:394–418`, `app/ponto/juiz_batida.py:270–279`).
- Vigia da autoridade (`app/ponto/management/commands/vigiar_motor_autoridade.py:65`).

### RED e controles

| Caso | Resultado exigido |
|---|---|
| RED c65 | 15/11, 240/0/0, recusadas vazias e mapa da entrada em 15. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1193–1206`) |
| D16 | 16/11, 240/0/0, CxR vazia. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1551–1563`) |
| c64 — ata prevalece sobre geometria | Ata aceita de 16 conserva seu dia. (`app/ponto/tests/test_intervalo_pre_assinalado.py:987–1022`) |
| c64 — mapa vazio | Ata completa recupera o período mesmo sem entrada reconhecida pelo pareador. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1031–1054`) |
| c65 — duas atas aceitas | Cada par conserva seu próprio dia. (`app/ponto/tests/test_intervalo_pre_assinalado.py:1131–1163`) |

**Validação:** ambos os blocos passaram por `git apply --check` na cópia, sem aplicação dos patches. Execução Django, suíte pós-correção e impacto em produção [nao verificado]. [nao verificado]

## 18/12 14:34 · sessao ee979034f442 · ORFAS-VOLTOU · verificador · origem=Code

RESUMO: vermelho | proximo: completar a estratificação e o contrato do passivo | onde: app/docs/CORTES.md:713

**A. Conferência**

- A obra consta em `app/docs/BACKLOG.md:2247`. O vigia e a ausência de predicado seco conferem em `app/chamados/management/commands/reconciliar_chamados.py:132`.
- 4.758 perguntas, 215 colaboradores, novembro 1.454, dezembro 964, crescimento, 209 indefinidas, 99 furos, 4 validadas e perguntas 72012–72015 com as quatro horas indicadas: [nao verificado]. Não impedem reconhecer o defeito de origem.
- x_2 corrige adequadamente os 353 para 269 respondidas e 84 sem texto, conforme L-130. As quantidades permanecem [nao verificado]. Os 44 são sem pai ativo encontrado. Os 171 e os 44 permanecem [nao verificado]. `app/chamados/juizes.py:1783–1793`; `app/chamados/services/disputa_emissao.py:2223–2228`.
- Existência do PROXIMO.md e identidade Git do hash: [nao verificado].

**B. Escopo**

F1, F2 e F4 cabem no aval. F3 restringe o residual pela L-099 e L-129, corretamente. Preservar conversas legítimas também procede. Nenhum PROIBIDO é contrariado pelo plano. `app/docs/LEIS.md:124,151`; `app/chamados/models.py:3443–3451,3674–3685`; `app/chamados/services/validacao.py:777–842`.

**C. Leis vivas**

Dois pontos pendentes:

- A estratificação obrigatória por causa e colab-dia, com falsos positivos e negativos zerados, ainda carece de prova. `app/docs/CORTES.md:713`; `CLAUDE.md:234–238`.
- Os 84 pares ilegais exigem tratamento pela L-130, com trilha e autorização própria quando aplicável à competência entregue. F4 deve respeitar C7 e a proteção da competência guardada. `app/docs/LEIS.md:153,161`; `app/docs/CORTES.md:638,448`.

**D. PRONTO**

Verificável por:

- RED dos nascimentos sem destino, preservando batida e ação alcançável. `app/chamados/tests/test_emissao_reata_orfa.py:102–109`.
- Tela e POST das quatro respostas pela validação existente. `app/chamados/views.py:516–535`.
- Série do mesmo contador, preservando seu universo. `app/chamados/reconciliador.py:1842–1863`.
- DIFF financeiro por dia antes do pouso e certificação pela bateria. `app/ponto/services/dia_pago.py:160`; `app/docs/LEIS.md:159`.

Testes e DIFF executados: [nao verificado]. [nao verificado]

perguntas de lei: 0

## 18/12 14:33 · sessao bc312154c043 · ORFAS-VOLTOU · leitura · origem=Code

RESUMO: vermelho | proximo: RED da validacao das quatro respostas pelo fio administrativo | onde: app/chamados/services/fio.py:260

## 1. Caso de origem

As quatro perguntas pertencem à disputa 8979, aberta, com chamado-pai 45261, também aberto. Todas estão respondidas, sem validação e sem chamado de destino, no dia 11/12. Fonte: anexo `x_3_x_2_medida.txt.txt:16–19`.

| Pergunta | Motivo | Resposta | Marco cobrado |
|---|---|---|---|
| 72012 | `saida_sem_entrada` | 08:00 | `hi` |
| 72013 | `intervalo_saida` | 12:00 | `hii` |
| 72014 | `intervalo_volta` | 13:00 | `hfi` |
| 72015 | `orfao_14h` | 17:00 | `hf` |

O mapa dos motivos para seus respectivos marcos está em `app/chamados/juizes.py:1034–1039`.

### Por onde o admin chega

| Tela | O que acontece com as quatro | Onde |
|---|---|---|
| Central de Chamados, cartão do dia | **Somem.** A ausência do destino faz `chamado_que_lista` atribuir as quatro ao pai 45261. | `app/chamados/services/fio.py:98–118,331–347` |
| Central de Chamados, cartão do pai | O crédito pelas respostas pode produzir o verbo VALIDAR e abrir a validação inline. A disputa efetivamente eleita está [nao verificado]. | `app/chamados/services/raiox.py:150–175`; `app/chamados/views_cobrar.py:145–172,205–226`; `app/templates/chamados/partials/_lista_chamados.html:82–84` |
| Modal do fio | Aparece no cartão do pai se a carga incluir a disputa 8979 e as guardas permitirem validar. | `app/chamados/services/fio.py:260–276,380–386`; `app/templates/chamados/partials/modal_fio.html:285–322` |
| Detalhe local do pai | Existe formulário de validação. Depende da disputa carregada e do estado de aplicação da pergunta. | `app/chamados/services/acoes_chamado.py:351–381`; `app/templates/chamados/partials/_pergunta_card.html:105–111` |
| **Fio completo do colaborador** | **Some a porta de validação.** A view carrega as perguntas e aceita o POST do fio, mas o template não apresenta o formulário correspondente. | `app/chamados/views.py:694–715`; `app/templates/chamados/fio_colaborador.html:171–298` |
| Disputas administrativas | As quatro aparecem na disputa aberta. O formulário oferece encerramento motivado. A resposta sem veredito impede seu encerramento por silêncio. | `app/chamados/views_disputa_admin.py:43–77`; `app/templates/chamados/disputa_admin.html:16–35`; `app/chamados/models.py:2274–2287` |
| Calendário, Resolver dia | Respondidas vivas ficam fora de `_perg_aberta` e impedem o último recurso. Se forem as únicas perguntas vivas do dia, a oferta desaparece. A existência de outras perguntas está [nao verificado]. | `app/colaboradores/services/calendario.py:96–103,177–182,570–611,854,892` |
| Fora da Folha | A tarefa pode encaminhar ao cartão do pai. O destino é reconferido quanto ao dia, pergunta, vitalidade, formulário e permissão. A retenção efetiva desse dia está [nao verificado]. | `app/chamados/services/tarefa_do_dia.py:150–183,997–1061`; `app/chamados/services/fio.py:405–445` |
| Validação em lote | As perguntas respondidas vivas entram no universo global. A apresentação individual do lote depende da classe A e do limite de 200. Classe e posição das quatro estão [nao verificado]. | `app/chamados/juizes.py:2009–2014`; `app/chamados/services/validacao.py:1308–1344,1382–1407` |

### O menor conserto

Há um ponto de perda adicional no produtor dos cartões. `_carga_disputas_do_fio` inclui no corpo apenas as disputas abertas eleitas. Uma segunda disputa aberta do mesmo pai pode retirar todas as suas perguntas do fio administrativo. `app/chamados/services/fio.py:137–183,260–276,331–349`.

**Fatia independente proposta:**

- Fazer a carga administrativa entregar as respostas vivas ancoradas no pai, inclusive quando pertencem a uma aberta diferente da eleita para o cabeçalho. `app/chamados/services/fio.py:260–276,298–358`.
- Fazer o fio completo e a tela Disputas oferecerem acesso ao cartão administrativo existente. `app/templates/chamados/fio_colaborador.html:171–298`; `app/templates/chamados/disputa_admin.html:16–35`.
- Conservar o POST existente, que identifica a pergunta, confere sua âncora e chama a validação. `app/chamados/services/fio.py:845–882`; `app/chamados/services/validacao.py:705–842`.

O RED deve incluir uma disputa concorrente no pai, exigir os quatro IDs no GET administrativo e exercer o POST legítimo de cada pergunta. Para as duas metades do intervalo, deve conservar a guarda do par e da competência. `app/chamados/tests/test_validar_pergunta_listada.py:61–81`; `app/chamados/tests/test_materializar_sem_destino.py:23–43`; `app/chamados/services/validacao.py:214–240`.

**Pode pousar antes da cura do nascimento.** A porta de validação já admite pergunta sem destino ancorada no pai. A materialização correspondente também possui teste próprio. `app/chamados/services/fio.py:845–882`; `app/chamados/tests/test_materializar_sem_destino.py:23–43`.

Qual desses filtros retirou as quatro especificamente da sessão administrativa de produção permanece [nao verificado].

---

## 2. Contrato do nascimento

### A brecha

`_derivar_chamado_destino` devolve `None` quando não encontra candidato inequívoco. O emissor chama o escritor da pergunta e tenta o reate depois do INSERT. Uma tentativa recusada deixa a pergunta órfã gravada. `app/chamados/services/disputa_emissao.py:195–248,466–501`.

O escritor único do nascimento é `PerguntaDisputa._nascer`, alcançado por `abrir` e `abrir_conversa`, através de `_sob_contrato`. `app/chamados/models.py:3424–3469`.

### Contrato proposto para o escritor

1. Abranger as perguntas de fato dos quatro motivos de `MOTIVOS_DO_DIA_SEM_FECHAR`, com `conversa=False`. O contrato próprio da conversa está em `app/chamados/models.py:3443–3451,4659–4660`.
2. Determinar a resolvedora admissível antes do nascimento. Reutilizar a seleção do emissor e o mapa real `motivos_atendidos`. `app/chamados/services/disputa_emissao.py:195–248`; `app/chamados/juizes.py:2481–2493`.
3. Conferir colaborador, fato, motivo e estado do destino sob a trava do escritor. `resolvedora_valida` isoladamente admite destino nulo e desconhecimento do dia. `app/chamados/models.py:3488–3506,3538–3549`; `app/chamados/juizes.py:2593–2627`.
4. Recusar o INSERT mediante o retorno regular da porta. Propagar a recusa até `identidades_recusadas`, que já permite desfazer a criação de uma disputa vazia. `app/chamados/models.py:3464–3469`; `app/chamados/services/disputa_emissao.py:480–483,747–763`.
5. Tratar o reuso de uma órfã legada segundo seu estado efetivo. O reuso atual pode conservar a FK nula. `app/chamados/models.py:3628–3666`.
6. Certificar a cobrança remanescente antes de liberar a recusa para cada classe de dia. L-088 exige que o furo permaneça em aberto, e L-129 atribui o dia ao colaborador quando existe resposta exigível e alcançável. `app/docs/LEIS.md:122,151`; `app/docs/CORTES.md:567`.

Há um detalhe importante: `_costura_nao_mata_o_fio` declara expressamente que o nascimento com destino terminal escapa à guarda aplicada na costura posterior. A garantia precisa entrar na origem, sob a mesma trava. `app/chamados/services/fio.py:1023–1068`.

### O que sobra quando a pergunta não nasce

A tarefa do dia distingue quatro situações fundamentais.

- Marco cumprido, dispensado, ainda não vencido, dia sem trabalho, isenção ou ausência aprovada podem retirar a exigência. `app/chamados/services/tarefa_do_dia.py:226–267,307–337`.
- Ausência aguardando documento possui ação do colaborador. Ausência pendente possui ação administrativa. `app/chamados/services/tarefa_do_dia.py:329–337`.
- Marco vencido, apagado e sem pergunta recebe `PERGUNTAR`, atribuído ao SISTEMA, pela `_tarefa_pura`. `app/chamados/services/tarefa_do_dia.py:347–350`.
- A rota do colaborador exige uma pergunta alcançável no app. A ação SISTEMA/PERGUNTAR, sozinha, deixa o marco sem cobrança humana. `app/chamados/services/tarefa_do_dia.py:811–853`.

### Matriz dos quatro motivos × nove vereditos

Cada célula indica a cobertura remanescente para o marco específico. As letras remetem às funções publicadoras e às condições detalhadas abaixo. A associação dos motivos aos quatro marcos vem de `app/chamados/juizes.py:1034–1039`.

| Veredito | Saída sem entrada (`hi`) | Órfão 14h (`hf`) | Intervalo saída (`hii`) | Intervalo volta (`hfi`) |
|---|---|---|---|---|
| `furo` | F | F | F + I | F + I |
| `indefinida` | D | D | D | D |
| `nunca_bateu` | N | N | N | N |
| `concorde` | C | C | C | C |
| `discordante` | R | R | R | R |
| `fato_sem_previsao` | P | P | P | P |
| `fato_em_ausencia` | A | A | A | A |
| `cobrado` | B | B | B | B |
| `sem_celula` | S | S | S | S |

O veredito representa o dia. A exigibilidade representa cada marco. Por isso a mesma linha pode ter, por exemplo, entrada cumprida e retorno do intervalo ainda exigível. `app/chamados/services/tarefa_do_dia.py:298–350`; `app/chamados/juizes.py:1042–1063`.

| Código | Cobrança que sobra e função publicadora | [nao verificado]
|---|---|
| **F** | Chamado diário emitido pelo cartório e pelo detector de ausências, condicionados ao protesto cobrador e aos demais vetos. Régua degenerada tem encaminhamento cadastral por `vetar_cobranca_se_degenerada`. `app/ponto/services/cartorio.py:2046–2159`; `app/ponto/management/commands/detectar_ausencias.py:607–725`; `app/escala/regua_defesa.py:36–80`. |
| **I** | A exigência adicional da L-033. O furo exclusivamente de intervalo é pagável e a pergunta deve continuar aberta. `app/docs/LEIS.md:83`. |
| **D** | Parcial sem período e reclassificação sem fato novo têm lista administrativa decidida. Limbo exportado tem Pauta DP por `pauta_dp_do_limbo_exportado`. A C11 atual exige pergunta viva, portanto pode desaparecer com a supressão. `app/docs/CORTES.md:495,499`; `app/ponto/services/cartorio.py:424–455`; `app/chamados/services/fabrica_da_celula.py:212–233,270–289`; `app/escala/services/cadastro_realidade.py:535–608`. |
| **N** | A fábrica cala a pergunta. `_nunca_bateu` publica C5, limitada à sua janela, situação cadastral e dias elegíveis. O tratamento administrativo é adesão ou ausência do dia. `app/chamados/services/fabrica_da_celula.py:105–106,185–186`; `app/escala/services/cadastro_realidade.py:140–176,206–245,772–775`. |
| **C** | A fábrica dispensa a emissão em veredito que não acusa. Se a lâmpada comprova cumprimento ou dispensa, a cobrança termina pela própria autoridade do dia. `app/chamados/services/fabrica_da_celula.py:120–121`; `app/chamados/services/tarefa_do_dia.py:307–337`. |
| **R** | C9, C10 e C12 podem publicar divergência e ação administrativa por `_porta_pelo_dono`. O resultado depende da assinatura e do dono efetivamente reconhecidos. `app/escala/services/cadastro_realidade.py:431–489,827–841`. |
| **P** | `_previsto_cego` publica a pendência cadastral C3/C14 quando aplicável. Passado sem turno previsto possui `pauta_cadastro_sem_turno`. `app/escala/services/cadastro_realidade.py:704–744`; `app/chamados/services/fabrica_da_celula.py:202–207,370–396`. |
| **A** | `_tarefa_pura` pode oferecer VALIDAR ao admin em dia sem trabalho com fato em ausência. A oferta sem pergunta e sem âncora pode ficar sem rota, dependendo do calendário. `app/chamados/services/tarefa_do_dia.py:376–383,816–861`. |
| **B** | Pode sobrar o cartão de chamado alcançável com seu verbo administrativo. A publicação é `_portas_da_tarefa`. `app/chamados/services/tarefa_do_dia.py:798–861`. |
| **S** | `_tarefa_pura` devolve desconhecimento. `_chamado_dia_sem_grade` pode publicar cadastro quando o detector alcança o caso. `app/chamados/services/tarefa_do_dia.py:248–259`; `app/ponto/management/commands/detectar_ausencias.py:505–545,642–676`. |

A oferta residual de Resolver dia também precisa passar pelo calendário. O último recurso atual exige condições de competência, estado do dia e ausência de resposta viva. `app/colaboradores/services/calendario.py:93–103,177–182`.

### Combinações em que nada pode sobrar

As seguintes condições alcançam **as quatro colunas** da matriz. O dado fornecido não contém cruzamento motivo × veredito × protesto × porta, portanto a quantidade de cada residual está [nao verificado].

| Combinação sem outra porta | Lei ou lacuna |
|---|---|
| **Furo** com chamado vetado pelo piso, pré-adoção, protesto ou outra guarda | L-088 exige preservar o fato em aberto. CADASTRO/BATIDA têm lista administrativa pela L-099. O destino específico do fato exigível que perde a pergunta e permanece sem dono é **LACUNA 1**. `app/docs/LEIS.md:122,124`; `app/chamados/reconciliador.py:998–1100`. |
| **Furo exclusivamente de intervalo** | L-033 manda conservar a pergunta aberta. Substituí-la exclusivamente por lista administrativa exige decidir a exceção. **LACUNA 2.** `app/docs/LEIS.md:83`. |
| **Indefinida**, sem C11 depois da recusa, sem outra assinatura e fora das hipóteses já destinadas à Pauta DP | A lei manda cobrar o limbo exigível e entregar divergências de CADASTRO/BATIDA ao admin. A ausência de um juiz que reconheça e destine aquele residual é **LACUNA 1**. `app/docs/CORTES.md:502,536,648`; `app/escala/services/cadastro_realidade.py:549–599`. |
| **Nunca bateu**, fora da janela C5, ainda com fato exigível | **LACUNA 3**, relativa ao horizonte do tratamento administrativo do estoque. `app/escala/services/cadastro_realidade.py:140–245`. |
| **Concorde**, com marco efetivamente cumprido ou dispensado | A lei já responde. Encerramento pela lâmpada. `app/docs/LEIS.md:97`; `app/chamados/services/tarefa_do_dia.py:307–337`. |
| **Concorde**, com marco ainda exigível e sem porta | Incoerência a ser curada na autoridade da lavra. Destino do dia de CADASTRO/BATIDA pela L-099. Se o dono ficar indeterminado, **LACUNA 1**. `app/docs/LEIS.md:97,124,159`. |
| **Discordante ou cobrado**, sem ação publicada | CADASTRO/BATIDA → lista. ESTRUTURA → cura da classe pelo sistema. Se nenhuma causa/dono responde pelo fato exigível, **LACUNA 1**. `app/docs/LEIS.md:124,159`; `app/docs/CORTES.md:648`. |
| **Fato sem previsão**, com vínculo ausente ou régua degenerada | Destino administrativo cadastral decidido. A emissão automática é vetada. `app/docs/LEIS.md:113`; `app/docs/CORTES.md:533,541`. |
| **Fato sem previsão**, com fato que ainda exige decisão e sem pendência cadastral publicada | A lei do dono destina o caso quando a causa é conhecida. Residual sem dono → **LACUNA 1**. `app/docs/CORTES.md:648`. |
| **Fato em ausência**, sem âncora para a oferta VALIDAR e sem Resolver dia | **LACUNA 4**, alcance da decisão administrativa, inclusive nas competências em que o código restringe a oferta. `app/chamados/services/tarefa_do_dia.py:376–383,816–825`; `app/docs/CORTES.md:510`. |
| **Sem célula**, sem chamado cadastral, sem Pauta e sem fonte suficiente para determinar a exigência | **LACUNA 5**, tratamento do desconhecimento. `app/chamados/services/tarefa_do_dia.py:248–259`; `app/ponto/management/commands/detectar_ausencias.py:642–676`. |

### Decisões necessárias nas lacunas

| Lacuna | Opção A | Opção B |
|---|---|---|
| **1 — Fato exigível sem dono/porta** | Obter resolvedora legítima pela emissão existente, preservando a cobrança ao colaborador. Custo: ajustar a origem e provar admissibilidade diante das guardas. | Entregar pela lista ao admin após julgamento de dono. Custo: ampliar a cobertura da publicação e transferir a carga de decisão. `app/docs/CORTES.md:439,502,567,648`. |
| **2 — Intervalo exclusivamente furado** | Preservar pergunta aberta com destino regular, cumprindo L-033. | Autorizar expressamente destino administrativo na impossibilidade de emissão regular. Custo: alterar a regra vigente da cobrança de intervalo e sua entrega ao colaborador. `app/docs/LEIS.md:83`. |
| **3 — Nunca bateu fora da C5** | Manter o horizonte de adesão atual, com dispensa expressa do passivo abrangido. Custo: perder a cobrança histórica eventualmente exigível. | Ampliar a entrega ao admin dos dias ainda devidos. Custo: volume e revisão da janela administrativa. `app/escala/services/cadastro_realidade.py:140–245`. |
| **4 — Fato em ausência inalcançável** | Tornar alcançável a decisão existente de Resolver dia. | Entregar o caso à lista administrativa/Pauta DP, com decisão posterior. Custo: ampliar a publicação e tratar a competência correspondente. `app/chamados/services/tarefa_do_dia.py:376–383,856–861`; `app/docs/CORTES.md:664`. |
| **5 — Sem prova da exigência** | Entregar o defeito de cadastro/grade à porta administrativa existente até restaurar a fonte. | Dispensar explicitamente a cobrança automática enquanto não houver fonte apta a julgar. Custo: o caso aguarda a recuperação da grade. `app/docs/LEIS.md:97,124`; `app/ponto/management/commands/detectar_ausencias.py:642–676`. |

A L-099 e o corte do dono do dia já decidem o destino quando o juiz consegue reconhecer CADASTRO ou BATIDA. As lacunas acima estão nos residuais condicionais cuja exigibilidade ou destinação ainda não está demonstrada. `app/docs/LEIS.md:124`; `app/docs/CORTES.md:648`.

**Conclusão do nascimento:** recusar simplesmente a FK nula estanca o contador, mas pode eliminar simultaneamente a pergunta alcançável do colaborador e a entrada C11 do admin. O RED da recusa deve provar a destinação remanescente no mesmo pouso. `app/chamados/services/tarefa_do_dia.py:347–350,790–861`; `app/escala/services/cadastro_realidade.py:549–599`.

---

## 3. A batida deve sobreviver à recusa

O caminho existente permite isolar a recusa do nascimento.

```text
Entrada PWA / API
    │
    ├── registrar_batida
    │       └── grava a Batida
    │
    └── criar_ou_atualizar_disputa [atomic próprio]
            ├── abre/agrega disputa
            ├── gerar_perguntas_disputa
            │       └── PerguntaDisputa._sob_contrato [savepoint]
            │               └── _nascer → recusa regular
            │
            └── identidades_recusadas sem filho admissível
                    └── rollback da emissão → return None
```

A triagem web grava a batida antes de chamar a emissão. A API e seu kernel correspondente seguem a mesma ordem. `app/ponto/services/triagem_batida.py:715–773`; `app/api/views.py:661–763`; `app/api/views_core.py:648–751`.

A escrita da batida passa por `registrar_batida`. O recálculo correspondente possui seu encaminhamento pós-commit e tratamento de falhas. `app/ponto/registro_batida.py:210–278`; `app/ponto/services/fechamento.py:2210–2289`.

Há também a emissão durante o julgamento disparado pelo registro da batida.

```text
Batida criada
    → signal
    → cartorio.julgar_celula
    → fabrica_da_celula.perguntar_pela_celula
    → criar_ou_atualizar_disputa [atomic próprio]
    → recusa da pergunta
```

`app/ponto/signals.py:97–116,167–172`; `app/ponto/services/cartorio.py:1159–1173,2397–2506`; `app/chamados/services/fabrica_da_celula.py:161–177,206–225`.

A recusa deve retornar regularmente da emissão, alimentando `identidades_recusadas`. Uma exceção nova escapando da porta poderia produzir falha na resposta HTTP. Os chamadores atuais esperam o resultado normal de `criar_ou_atualizar_disputa`. `app/chamados/services/disputa_emissao.py:480–483,698–763`; `app/api/views.py:748–763`.

O perfil SaaS da cópia não habilita `ATOMIC_REQUESTS`. Um eventual chamador externo que envolva batida e emissão em uma transação maior precisa conservar a contenção da recusa no savepoint da emissão. `app/config/settings/saas.py:83–92`; `app/chamados/models.py:3455–3469`.

**RED obrigatório:** batida persistida, resposta de sucesso, pergunta recusada ausente, nenhum push referente a filho recusado e nenhuma disputa vazia. Cobrir PWA, API, kernel correspondente, signal do cartório e repetição da operação. Execução [nao verificado]. [nao verificado]

---

## 4. Ordem das fatias

| Ordem | Fatia, arquivos e RED |
|---|---|
| **1** | **Acesso à validação do caso de origem.** `app/chamados/services/fio.py`, `views.py`, `views_cobrar.py`, templates administrativos existentes. RED das quatro perguntas, pai aberto, disputa concorrente e POST pelo cartão correto. Base em `app/chamados/tests/test_validar_pergunta_listada.py:61–81` e `test_materializar_sem_destino.py:23–43`.

[truncado em 20000 de 52421 caracteres]

## 18/12 14:32 · sessao 1af581113a2a · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | proximo: abrir F1 com RED por sitio | onde: app/ponto/services/esmeril_espelho.py:181

**A. Conferência.** São **48 sítios, 34 fora e 14 no motor**. A divergência de x_1 está corrigida em x_2 pela contagem dos ordinais J (`app/ponto/tests/test_contract_no_batida_date.py:153-380,431-445`). A célula permanece vermelha (`app/core/contratos_estruturais.py:225-230`).

O c25, o smoke e a32 constam em `app/docs/BACKLOG.md:1925`. A confirmação em produção é [nao verificado], sem alteração da decisão.

**B. Escopo.** x_2 respeita o aval. A rejeição de `resultado.dia_da_jornada` procede (`app/ponto/motor_calculo_v2.py:2663-2691`). F1 precisa provar a identidade da PK, inclusive com timestamps coincidentes (`app/ponto/adaptador_motor.py:71-81`, `app/ponto/turnos.py:3043-3044`).

**C. Leis.** A execução proposta é compatível com L-001, L-002, L-004, L-011 e L-085 (`app/docs/LEIS.md:59-69,119`). O ! do motor está limitado aos 14 sítios (`CLAUDE.md:189-192`).

Correção de referência em x_2, o corte do sítio 11 está em `app/docs/CORTES.md:599`, e a conversão civil em `app/chamados/services/materializacao.py:454`. Sua preservação é obrigatória. A solução técnica para baixar esse sítio permanece [nao verificado].

**D. PRONTO verificável.**

- Dívida zero e registro consistente (`app/ponto/tests/test_contract_no_batida_date.py:445,466-472`).
- Célula verde, exceções vazias e placar oficial 20/20 (`app/core/tests/test_selo_contratos_estruturais.py:81-96`, `app/core/contratos_estruturais.py:1068-1069`).
- RED, mutantes, suíte verde e DIFF de impacto das competências 10, 11 e 12 antes de cada pouso do motor (`CLAUDE.md:171-174`, `app/docs/LEIS.md:138,159`). Resultados [nao verificado].

perguntas de lei: 0

## 18/12 14:32 · sessao db4db21f7f4d · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o item 4 de x_2 e reconferir | onde: app/docs/CORTES.md:567

**A. Conferência**

- **Item 1:** confere. O toggle desligado conserva tipos com uso zero no posto. `PROMPTS.md:1524`, `test_o122_etapa2_filtro_em_tipos.py:314`.
- **Item 2:** confere. A dona é UI-SETAS-CLASSE. O link transmite os três parâmetros, mas ambas as views os ignoram. `BACKLOG.md:3380`, `fechamento.html:86`, `folha/views.py:87-100,458-475`.
- **Item 4:** correta a distinção entre responsável pela tarefa e defeito cadastral. O código já publica aviso cadastral separado. `LEIS.md:124,151`, `retrato_folha.py:1189-1220`.

**B. Escopo:** x_2 respeita os dois PROIBIDOS, mas amplia indevidamente a atribuição ao admin quando inexiste pergunta alcançável. `x_2_texto_da_sessao.md:3-4`.

**C. Divergência:** o admin só recebe o fio quando possui ação alcançável. Sem porta, permanece explicitamente sem porta, inclusive quando o defeito é CADASTRO. `CORTES.md:567`, `test_f3_beco1_folga_na_lista.py:74-89`. A L-099 e a L-129 são compatíveis.

**D. PRONTO verificável:**

- Item 1: smoke do toggle conforme `test_o122_etapa2_filtro_em_tipos.py:314`.
- Item 2: clique real e conferência dos três seletores, incluindo revisão dos testes existentes. `test_volta_do_fechamento.py:125-147`. [nao verificado]
- Item 4: sondar os dois dias e a frota de dezembro, conferindo fio, aviso cadastral e igualdade entre resumo e detalhe. `fora_da_folha.py:80-96`.

Laudo visual, competências e datas em produção, confirmação dos itens 3/5/7 e contraprova do 6: [nao verificado]. Podem alterar o aceite individual, mas o conflito de lei permanece.

perguntas de lei: 0

## 18/12 14:32 · sessao 2c5566951434 · - · - · origem=Ronald (tmux)

**C65 é defeito preexistente da main.** A c72 restaura corretamente a precedência na publicação dos papéis, mas o leitor posterior da ata permite que a segunda ata silenciosa pela L-084 tome o período da primeira. `app/ponto/turnos.py:1711-1714,1811-1819`, `app/ponto/motor_calculo_v2.py:639-640,672-677,745-760`.

- Na c72, a geometria atribui 15/11 ao período 04–08, e o mapa recebe essa resposta antes do adaptador. O dia muda para 16/11 em **`motor_calculo_v2.py:750`**, ao aceitar a segunda ata. A main chegava a 16 por ausência da entrada S no mapa e consequente data civil. `turnos.py:292-316`, `motor_calculo_v2.py:582-590,981-992,2865`, anexo x_5, hunks de `motor_calculo_v2.py:571,729,985,2655`.
- L-084 deixa a primeira ata (300/120) publicar e silencia a segunda (240/240). L-085 conserva a jornada de 15/11. L-132 exige novo par após troca de vínculo, enquanto o caso tem um único par reivindicado pela ata da véspera. `app/docs/LEIS.md:118-119,155`, `turnos.py:1811-1819`, `test_intervalo_pre_assinalado.py:1170-1195`, `motor_calculo_v2.py:2826-2827,2871-2901`.
- A chamada direta abrange 15–16/11 com o motor do primeiro vínculo. A escolha já feita do dia controla a seleção do DNA e da geradora. Os limites da chamada admitem os dois dias. `test_intervalo_pre_assinalado.py:971-985,1190-1191`, `motor_calculo_v2.py:2065-2088,2926-2929`, `escala/models.py:1234-1243,1264-1280`.

A correção estrita é transportar, separadamente das recusas por colisão, as datas silenciadas pela L-084 que tentavam reivindicar minuto publicado por uma ata aceita. O leitor `_periodos_pelo_marco` deve respeitar essa resposta existente. Isso preserva o controle de ata aceita prevalecendo sobre a geometria, inclusive com mapa vazio, e conserva a asserção de `atas_recusadas` vazio. `turnos.py:1711-1714,1811-1844`, `motor_calculo_v2.py:592,672-677`, `test_intervalo_pre_assinalado.py:987-1054,1193-1206`. [nao verificado]

O RED é o próprio c65 em `test_intervalo_pre_assinalado.py:1193`; os 240 minutos esperados decorrem do par fechado de quatro horas sem pausa batida, com duração declarada e desconto/indenização zerados. `motor_calculo_v2.py:2174-2186,2211-2221,3344-3351`.

A execução da proposta permanece [nao verificado].

## 18/12 14:32 · sessao 3f5583972020 · - · - · origem=Ronald (tmux)

**c65: defeito preexistente na main.** A cura restabeleceu a precedência correta no mapa de papéis, mas o leitor que reconstrói o período pela ata continua podendo atribuí-lo à ata calada pela L-084 (`app/ponto/turnos.py:1711`; `app/ponto/motor_calculo_v2.py:677,750`).

- 15/11 declara 23h–10h, distâncias 300/120 min. 16/11 declara 00h–12h, distâncias 240/240 min. Ambas reconhecem 04h e 08h, gravadas S/S (`app/ponto/tests/test_intervalo_pre_assinalado.py:1170–1190`). Só a primeira publica E/S. A segunda sai antes da disputa, logo `atas_recusadas` fica vazio (`app/ponto/turnos.py:1711–1723,1812–1819`).
- O mapa inicial de `_dia_do_turno` está vazio, pois só contém E gravadas (`app/ponto/motor_calculo_v2.py:978–994`). O pareamento alimentado pela ata abre 04h e fecha 08h (`app/ponto/turnos.py:1390,1428,1497`), atribuindo 15/11 pelo envelope da véspera, cujo fim é 16/11 às 14h (`app/ponto/turnos.py:78–88,234–237,308–314,1290–1292`). A cura insere esse dia no mapa em `app/ponto/motor_calculo_v2.py:590`.
- `_periodos_pelo_marco` percorre somente datas civis das batidas, portanto 16/11 (`app/ponto/motor_calculo_v2.py:639`). Sua consulta passa as recusas por colisão, deixando a segunda ata apta (`app/ponto/motor_calculo_v2.py:677`; `app/ponto/juiz_batida.py:415–419`). Em **`app/ponto/motor_calculo_v2.py:750`** muda a data para 16/11. Na main, pelo lado removido do x_5, o mapa inicial permanecia vazio e a atribuição recaía igualmente na data civil em `app/ponto/motor_calculo_v2.py:2866`.
- O vínculo primeiro, passado ao motor, lê a célula do colaborador na data solicitada, inclusive a célula criada pelo segundo vínculo (`app/escala/models.py:1235–1243,1268–1282`). Os limites da chamada incluem ambos os dias (`app/ponto/tests/test_intervalo_pre_assinalado.py:983–985,1191`). A regra exclui somente jornadas fora desses limites (`app/ponto/motor_calculo_v2.py:2921–2924`).
- A L-084 rejeita a resposta da segunda ata sobre aquele horário e conserva o trabalhado. A L-085 atribui a jornada ao dia do plantão reconhecido. A L-132 protege o segundo par após troca de vínculo, quando existe jornada anterior, caso ausente nesta fixture (`app/docs/LEIS.md:118–119,155`; `app/ponto/motor_calculo_v2.py:2869–2903`). Esperado pela regra: 15/11, 240 minutos.

Correção proposta: transportar o dia proprietário dos minutos efetivamente publicados em `_PapeisDaAta`, do sítio `out.update(_reiv)` (`app/ponto/turnos.py:1559,1819`) pelo resultado do pareamento (`app/ponto/turnos.py:47–50,1511`) até `_periodos_pelo_marco` (`app/ponto/motor_calculo_v2.py:592,595`). Antes da substituição de período, impedir a ata de tomar minuto reivindicado por outra data. A alteração permite a D16, cuja segunda ata é a verdadeira proprietária. O conjunto de recusas por colisão permanece com seu significado atual porque seus leitores inclusive descartam períodos do pareamento (`app/ponto/adaptador_motor.py:54–78`; `app/ponto/juiz_batida.py:273,415`).

RED existente: c65 em `app/ponto/tests/test_intervalo_pre_assinalado.py:1193`, com controles de duas atas aceitas e D16 em `:1129,1523`. Demais consumidores do mapa em `app/ponto/services/fechamento.py:404`, `app/ponto/turnos.py:1904,2303`, `app/ponto/motor_calculo_v2.py:552`. Aplicação e execução [nao verificado].

## 18/12 14:31 · sessao 794f7dc3f088 · - · - · origem=Ronald (tmux)

**D16 tem erro de chave no teste.** `papel_por_minuto_da_ata` publica datetimes locais sem fuso, truncados ao minuto. A fixture entrega timestamps com fuso. (`app/ponto/turnos.py:1616-1617,1655-1658`; `app/ponto/tests/test_intervalo_pre_assinalado.py:17-18,941-948`; `app/ponto/motor_calculo_v2.py:73-79`).

```diff
diff --git a/app/ponto/tests/test_intervalo_pre_assinalado.py b/app/ponto/tests/test_intervalo_pre_assinalado.py
--- a/app/ponto/tests/test_intervalo_pre_assinalado.py
+++ b/app/ponto/tests/test_intervalo_pre_assinalado.py
@@ -1548,7 +1548,9 @@
         # D-1: |04-23|=300 e |08-11:30|=210. D: |04-03|=60 e 0.
         papeis = papel_por_minuto_da_ata(self.colab, vespera, DIA,
                                        celulas={vespera: ata1, DIA: ata2}, batidas=lote)
-        self.assertEqual({lote[0].timestamp: 'E', lote[1].timestamp: 'S'}, papeis)
+        self.assertEqual({
+            localizar(b.timestamp).replace(tzinfo=None, second=0, microsecond=0): papel
+            for b, papel in zip(lote, ('E', 'S'))}, papeis)
         self.assertEqual(set(), papeis.atas_recusadas)
         motor = self.motor(segundo)
         # 240 minutos fechados, duração declarada de 60, sem batida de pausa:
```

As demais asserções se sustentam pela leitura.

- A primeira ata sai por L-084 (300 e 210). A segunda passa (60 e 0). Publica E/S sem colisão. `app/ponto/turnos.py:1711-1714,1742-1751,1812-1819`.
- A ata de 16/11 recupera os instantes originais, publica o dia da entrada gravada S e registra o par integral aceito. `app/ponto/motor_calculo_v2.py:663-706,721-760`.
- O período único pertence a 16/11, dentro dos limites da chamada. `app/ponto/motor_calculo_v2.py:2862-2873,2926-2929,3065-3069,3301`.
- Com janela desligada, são 240 minutos brutos. Até 240 minutos sem pausa batida e com intervalo por duração, devido, desconto e indenização são zero. `app/ponto/tests/test_intervalo_pre_assinalado.py:915-918,1535-1537`; `app/ponto/motor_calculo_v2.py:1556-1557,2182-2186,2203-2214,3335-3351`.
- O previsto é 300 minutos pelos marcos sem pausa posicionada. HE zero. `app/escala/utils.py:2421-2435,2452-2481`; `app/ponto/motor_calculo_v2.py:3401-3420`.
- A lista CxR reinicia vazia. A pergunta do dia resulta falsa, a janela fica desativada e a pontualidade compara 60/0, conservando a lista vazia. `app/ponto/motor_calculo_v2.py:2719,1686-1694,2483-2488,2652,2414-2444,3303`.

Execução pós-correção [nao verificado].

## 18/12 14:31 · sessao cf693d22d3a9 · ORFAS-VOLTOU · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a classificação das respostas e explicitar o dono do residual | onde: app/chamados/juizes.py:1783

**A. Conferência**

- BACKLOG.md:2247 identifica corretamente a obra. O universo da sonda corresponde ao vigia, inclusive à ausência de predicado seco para o reate. `app/chamados/reconciliador.py:1842–1863`
- Os 44 foram corretamente ressalvados por x_2. A função devolve vazio para pai inexistente, resolvido ou fechado. `app/chamados/services/disputa_emissao.py:2223–2228`
- **Divergência restante:** x_2 chama de respondidas as 353 perguntas agrupadas pelo instante. L-130 exige também texto não vazio. `app/docs/LEIS.md:153`, `app/chamados/juizes.py:1783–1792`
- Todos os números, horários e IDs de produção estão [nao verificado]. Isso não impede a reabertura, mas impede certificar a classificação do passivo.

**B. Escopo**

F1–F4 cabem no aval, preservadas as conversas legítimas, as portas existentes e a validação humana. A brecha do nascimento está confirmada. `app/chamados/tests/test_b2_data_conversa.py:14–24`, `app/chamados/services/disputa_emissao.py:466–501`

O PROXIMO.md continua sendo entrega obrigatória pelo aval. O contrato_f1 está [nao verificado].

**C. Lei viva**

F3 precisa respeitar L-099 e L-129. CADASTRO e BATIDA vão ao admin, ESTRUTURA pertence ao sistema e resposta exigível e alcançável pertence ao colaborador. A entrega indiscriminada do residual contrariaria essas leis. `app/docs/LEIS.md:124,151`

O fecho conjunto deve preservar C7, a batida de chão e o histórico protegido. `app/chamados/models.py:2137–2146`, `app/docs/LEIS.md:78,94`

**D. PRONTO verificável**

- RED do nascimento, incluindo destino ausente ou ambíguo e preservação da ação exigível. `app/chamados/tests/test_emissao_reata_orfa.py:51–109`
- Quatro respostas alcançáveis pela tela e pelo POST existente. `app/chamados/views.py:516–535`
- Ausência de novos nascimentos órfãos e queda do mesmo contador do vigia. `app/chamados/management/commands/reconciliar_chamados.py:113–114`
- DIFF financeiro antes do pouso, preservadas as guardas de exportação. `app/ponto/services/diff_frota.py:45–85`, `app/docs/LEIS.md:144,159–160`

Execução e resultados dos testes [nao verificado]. [nao verificado]

**perguntas de lei: 0**

## 18/12 14:30 · sessao df6b8100ce2d · BO-ROTULO-TERCEIRO-VOCABULARIO · leitura · origem=Code

RESUMO: achado | proximo: unificar a publicação do dono cadastral por dia e garantir sua entrada na lista do admin | onde: app/folha/retrato_folha.py:1213

## 1. Tela e origem da divergência

A tela identificada é a **gaveta do colaborador aberta pelo Retrato da Folha**, no bloco **O que fazer · folha**. Os textos literais do relato não foram localizados, mas os geradores encontrados reproduzem a contradição descrita. `app/folha/urls.py:31`, `app/colaboradores/urls.py:48`, `app/templates/folha/_retrato_o_que_fazer.html:27-48`

### Caminho do detalhe

| Passo | Sítio |
|---|---|
| Seleciona os dias retidos por `espelho_indefinida` | `app/folha/retrato_folha.py:1189-1198` |
| Carrega o vínculo correspondente à data | `app/folha/retrato_folha.py:1200-1205` |
| Consulta `defeito_folga_nao_definida` | `app/folha/retrato_folha.py:1206-1212` |
| Consulta `dono_da_divergencia`, que devolve `CADASTRO` | `app/folha/retrato_folha.py:1213-1215` |
| Gera a frase sobre cadastro de folga pendente e Plano de Folgas | `app/folha/retrato_folha.py:1216-1220` |
| Grava o aviso dentro da linha do Retrato | `app/folha/retrato_folha.py:1263`, `app/folha/retrato_folha.py:1310-1311` |
| Acrescenta o aviso ao rótulo da data na gaveta | `app/folha/retrato_folha.py:1057-1060` |
| Exibe data e rótulo | `app/templates/folha/_retrato_o_que_fazer.html:92-96` |

### Caminho do resumo

| Passo | Sítio |
|---|---|
| Obtém os dias que retêm o colaborador | `app/folha/fora_da_folha.py:129-165` |
| Consulta a tarefa do dia e sua porta | `app/folha/fora_da_folha.py:70-77` |
| Decide o fio operacional, incluindo responder, validar e decidir | `app/chamados/services/tarefa_do_dia.py:811-877` |
| Publica fio, dono e ação por data | `app/folha/portas_retencao.py:328-352` |
| Agrega os fios dos dias no grupo da pessoa | `app/folha/fora_da_folha.py:98-116`, `app/folha/fora_da_folha.py:253-274` |
| Grava o fio agregado na chave `dono` | `app/folha/retrato_folha.py:1276-1299` |
| Converte o fio gravado em responsável da interface | `app/folha/retrato_folha.py:477-490`, `app/folha/retrato_folha.py:509-537` |
| Produz **Depende de** e **O que destrava** | `app/folha/retrato_folha.py:1104-1139` |
| Exibe o resumo na gaveta | `app/templates/folha/_retrato_o_que_fazer.html:33-41` |

O texto equivalente a mandar validar no chamado tem duas origens possíveis.

- A frase `o colaborador responder a pergunta; depois o admin valida`, em `app/folha/fora_da_folha.py:50`.
- O botão **Validar no fio**, em `app/chamados/services/tarefa_do_dia.py:917-923`.

**O defeito está comprovado no código.** O aviso cadastral é acrescentado depois de produzidos o dono e as ações do Retrato, sem reconciliar essas respostas. `app/folha/retrato_folha.py:1057-1060,1261-1263,1276-1299,1310-1311`

Há inclusive um [teste de coexistência:140](/home/ronald/codex_ws/8338ce24e2c14ab2e3f58f189c28b35baa405b70/app/folha/tests/test_bo_deise_destrava.py:140) que verifica o fio `colab` junto ao aviso cadastral e aceita a frase que manda o colaborador responder.

A ocorrência específica em 13/12/2026 e 16/12/2026 permanece [nao verificado].

## 2. Autoridade registrada

| Pergunta | Autoridade |
|---|---|
| De quem é a divergência do dia, pela L-099? | `dono_da_divergencia`, em `app/ponto/management/commands/e6_oraculo.py:53-110` |
| Quais ações estão exigíveis, de quem e por qual porta? | C19, `tarefa_do_dia`, registrado em `app/docs/JUIZES.md:86-101`, `app/core/juizes.py:152-158,313` |
| Qual o destino de CADASTRO e BATIDA? | Lista do admin, conforme `app/docs/LEIS.md:124` e `app/docs/CORTES.md:648` |

A regra da L-099 é inequívoca para esta classe. **Folga não definida implica CADASTRO, inclusive quando há batidas ímpares.** Essa condição tem precedência no próprio juiz. `app/ponto/management/commands/e6_oraculo.py:77-83,98-110`

O C19 também tem contrato explícito. Uma resposta efetivamente devida e alcançável no app dá o fio ao colaborador, conforme L-129. `app/docs/LEIS.md:151`, `app/docs/CORTES.md:539,567`

**O resumo não consulta o dono da divergência da L-099.** Ele consulta o C19. O detalhe consulta a L-099 especificamente para o aviso de folga. `app/folha/fora_da_folha.py:70-95`, `app/folha/retrato_folha.py:1213-1218`

A obra `JUIZ-DE-DONO-DO-DIA` já registra a questão geral de encaminhamento dos dias de perguntas pela L-099. Para a classe de folga indefinida, a autoridade necessária existe e já possui leitores de produção. `app/docs/BACKLOG.md:1239`, `app/docs/CORTES.md:648`, `app/escala/services/cadastro_realidade.py:592-598`

## 3. Tabela dos estados

O aviso cadastral exige dia retido como `espelho_indefinida`, vínculo encontrado e defeito de folga confirmado. A vida da pergunta, o chamado aberto e a existência de resposta ficam fora desse predicado. `app/folha/retrato_folha.py:1189-1221`

Considerando um dia retido, os estados possíveis são:

| Célula indefinida | Defeito de folga | Pergunta viva | Chamado/porta | Resposta | Detalhe | Publicação diária atual |
|---|---|---|---|---|---|---|
| Não | Sim | Qualquer | Qualquer | Qualquer | Sem aviso desta classe | C19 |
| Sim | Não | Qualquer | Qualquer | Qualquer | Sem aviso desta classe | C19 |
| Sim | Sim | Sim | Ação alcançável no app | Não | CADASTRO | **Colab** |
| Sim | Sim | Sim | Validação alcançável na Central | Sim | CADASTRO | **Admin / Validar no fio** |
| Sim | Sim | Sim | Sem âncora ou âncora terminal, sem porta | Sim | CADASTRO | Sem ação disponível ou ação direta do DP, conforme o C19 |
| Sim | Sim | Não | Chamado residual com verbo `decidir` | — | CADASTRO | **Admin / Decidir no fio** |
| Sim | Sim | Não | Sem rota anterior, ação cadastral ofertada | — | CADASTRO | Admin / Plano de Folgas |
| Sim | Sim | Qualquer | Leitura inconclusiva, sem ação alcançável | Qualquer | CADASTRO | Sem leitura ou sem ação disponível |

Fontes da tabela: `app/folha/retrato_folha.py:1189-1221`, `app/chamados/services/tarefa_do_dia.py:150-205,775-785,811-877`, `app/folha/portas_retencao.py:14-30,112-131`

Há três agravantes:

- `aberto` sozinho é insuficiente para determinar o responsável. O C19 verifica a ação exigível, a disponibilidade da porta e a participação na fila. `app/chamados/services/tarefa_do_dia.py:800-850`
- O resumo é agregado por pessoa. Um dia com fio `colab` pode influenciar o responsável apresentado para toda a linha, incluindo outros dias de cadastro. `app/folha/fora_da_folha.py:98-116`
- O resumo lê o fio da foto gravada, enquanto os destinos dos botões podem ser consultados novamente no instante de abertura da gaveta. Isso permite divergência adicional por atualização temporal. `app/folha/retrato_folha.py:477-490,1041-1056`, `app/folha/portas_retencao.py:281-305`

## 4. Censo dos leitores

### Leitores da autoridade L-099

| Leitor | Fonte |
|---|---|
| Aviso cadastral do Retrato | `app/folha/retrato_folha.py:1213-1218` |
| Cadastro x Realidade, C5/C9/C10/C11/C12/C14 | `app/escala/services/cadastro_realidade.py:1198-1267` |
| Lista do teto do dia | `app/ponto/services/teto_na_lista.py:19,103-106` |
| Lista das divergências publicadas pelo motor | `app/ponto/services/cxr_na_lista.py:17,135-138` |
| Censo da fase 12x36 | `app/ponto/management/commands/censo_fase_12x36.py:284-313` |
| Previsto cego | `app/escala/services/previsto_cego.py:121,155` |
| Pautas dos discordantes | `app/ponto/management/commands/pautas_discordantes.py:70-102` |
| Listagem de férias com batida | `app/ferias/management/commands/listar_ferias_com_batida.py:2-22` |
| Vigia que consulta a mesa do admin | `app/chamados/services/vigia_fio.py:197-221` |

### Leitores do C19

| Leitor | Fonte |
|---|---|
| `fora_da_folha` e `o_que_segura` | `app/folha/fora_da_folha.py:70-95,307-353` |
| Retrato, dono, LED, filtros e pílulas | `app/folha/retrato_folha.py:509-537,560-576,632-634,948-956` |
| PDF e Raio-X do Retrato | `app/folha/views_retrato.py:425-461,529-550` |
| Destinos por data na gaveta | `app/folha/portas_retencao.py:281-305` |
| Calendário, ação de resolver dia | `app/colaboradores/services/calendario.py:141-164` |
| API das perguntas, campo `aguarda_admin` | `app/api/views.py:2506-2533` |
| Vigia de alcance e fio | `app/chamados/services/vigia_fio.py:310,391,545,644` |
| Furo sem canal | `app/chamados/services/furo_sem_canal.py:51,90-98` |
| Beco C11 da lista admin | `app/escala/services/cadastro_realidade.py:527,558` |
| Pauta dos dias sem fio | `app/ponto/services/pautas_dos_discordantes.py:46-55` |

### Leitores com critérios próprios ou de outras autoridades

Estes pontos precisam entrar na análise de impacto da cura, especialmente quando apresentam uma ação sobre o mesmo dia.

| Leitor | Autoridade ou regra atual |
|---|---|
| Central de Atendimento e pílulas | Natureza e partição dos chamados por verbo. `app/chamados/services/painel.py:229-230,382-384`, `app/chamados/catalogo/natureza.py:41-75` |
| Modal do fio e desenlace | Estado da pergunta, lastro e pendência administrativa. `app/chamados/services/fio.py:98-147,560-572`, `app/chamados/services/desenlace.py:84-101` |
| Pílula do titular | Leitura da pergunta e da oferta de formulário. `app/chamados/views.py:224-237`, `app/chamados/services/fio.py:226-251` |
| Badge de chamados do admin | Contagem de validar e decidir. `app/core/management/commands/lavrar_badge_navbar.py:68-76` |
| App, pendências, avisos e contadores | C6, resposta e disputa aberta. `app/chamados/services/pergunta_no_app.py:45-78,107-152` |
| API de chamados do app | Estado do chamado e permissão de resposta por `ENCERRADOS`. `app/api/views.py:1114-1154` |
| API `/me` e dashboard do colaborador | Contagem das perguntas do app. `app/api/views.py:322-326,366-367`, `app/api/views_core.py:307-311,351-352`, `app/core/views.py:248-251` |
| Ficha do colaborador | Mapeamento de responsáveis e próximas ações pelos verbos. `app/colaboradores/services/ficha.py:153-196` |
| API mensageria, pendências e validação | Fila por verbo e respostas a validar. `app/api/views_mensageria.py:403-436,537-565` |
| API mensageria, dia do colaborador | Leitura de fatos, ata e perguntas daquele dia. `app/ponto/services/dia_do_colab.py:8-164` |
| Fila por causa | Escada própria de causas, donos e ações. `app/chamados/services/fila_por_causa.py:92-112,214-292` |
| API mensageria, cadastro pendente | Consulta de 6x1 ativo sem calendário, com recomendação de cadastrar folga. `app/api/views_mensageria.py:1221-1284` |
| Relatório Pendências de Cadastro/Espelho | Receitas por classificação da escala. `app/relatorios/pendencias.py:10-33` |
| Relatório de Furos | Detecção de LIMBO e recomendação cadastral. `app/relatorios/furos.py:70-118` |
| Ranking Quem Cobrar | Classificação por furos e batidas no período. `app/escala/services/furos_diarios.py:258-287` |
| Esmeril e respectivas pautas | Assinaturas A1–A11, incluindo LIMBO. `app/ponto/services/esmeril_espelho.py:14-27,96-101`, `app/ponto/services/pautas_do_esmeril.py:14-40` |
| Gestão de HE | Autoridade própria sobre limite e decisão de HE. `app/ponto/services/gestao_he.py:32-40,360-361` |
| Ausências | Estado documental e decisão do DP. `app/ponto/services/ausencia.py:998-1016` |
| Cobrança efetiva | Perguntas pendentes no app e C6. `app/chamados/services/cobranca.py:47-48,225-242` |
| Cobrança pela mensageria | Consumo da fila do servidor por verbo. `mensageria/nucleo/management/commands/cobrar.py:2-17,50` |

Completude de leitores em clientes externos ao código disponível [nao verificado].

## 5. O dia já entra na lista do admin?

**Pode entrar, mas não existe garantia de que todo dia com o aviso de folga apareça individualmente na lista.** O aviso do Retrato e a assinatura C11 possuem condições distintas. `app/folha/retrato_folha.py:1189-1221`, `app/escala/services/cadastro_realidade.py:538-598`

Para entrar pela C11, todas estas condições precisam valer:

1. Empresa ativa, competência atual ou anterior ainda não entregue, com data até ontem. `app/escala/services/cadastro_realidade.py:612-641`
2. Colaborador ativo, célula `indefinida` e protesto `PREVISTO_COM_DIA_INDEFINIDO`. `app/escala/services/cadastro_realidade.py:538-542`
3. Pergunta viva e `porta_da_tarefa(...) is None`. `app/escala/services/cadastro_realidade.py:546-560`
4. Alguma pergunta viva sob âncora terminal, ou todas as vivas sem âncora e respondidas. `app/escala/services/cadastro_realidade.py:575-585`
5. Folga não definida no vínculo e mês civil daquele dia. `app/escala/services/cadastro_realidade.py:585`, `app/escala/models.py:1388-1397`

A existência de uma porta `colab` ou `admin` no C19 já exclui o dia da C11. `app/escala/services/cadastro_realidade.py:558-560`

O dia também pode aparecer por C12, caso o motor tenha publicado a divergência, ou por outra assinatura datada. A assinatura A11 indica LIMBO da pessoa de forma agregada. `app/escala/services/cadastro_realidade.py:129-134,1041-1047,1141-1147,1278-1300`

O que retira o dia da C11:

- Correção da folga no cadastro.
- Mudança do veredito ou protesto da célula.
- Extinção da pergunta viva.
- Surgimento de porta alcançável.
- Saída da janela de competência aberta.

`app/escala/services/cadastro_realidade.py:538-585,612-641`

A presença real de cada um dos dois dias relatados deve ser verificada com `dias_na_lista(lista(...))`, que identifica o dia individualmente. `app/escala/services/cadastro_realidade.py:1278-1300`

## 6. Contrato de cura da classe

### Sítios

| Sítio | Contrato proposto |
|---|---|
| `app/folha/fora_da_folha.py:247-274` | Publicar o dono da divergência junto ao dia antes da agregação do resumo. |
| `app/folha/portas_retencao.py:328-352` | A publicação de uma retenção cadastral deve carregar a ação cadastral correspondente. |
| `app/folha/retrato_folha.py:1189-1221` | O aviso consume a mesma resposta diária que alimenta o resumo. |
| `app/folha/retrato_folha.py:1027-1139` | Resumo, detalhe e botões leem a publicação coerente, respeitando permissões. |
| `app/folha/retrato_folha.py:983-990` | Na união de linhas, impedir que o dono da primeira linha seja imputado aos dias das demais. |
| `app/escala/services/cadastro_realidade.py:501-641,1278-1300` | Garantir a entrada datada dos dias CADASTRO desta classe pelo mecanismo existente da lista admin. |
| `app/chamados/services/tarefa_do_dia.py:775-785,925-950` | Reutilizar a porta existente Plano de Folgas para o tratamento cadastral. |

O contrato reaproveita `InsumosDoDono.dono`, `dono_da_divergencia`, a publicação diária do Retrato e a lista Cadastro x Realidade. `app/ponto/management/commands/e6_oraculo.py:113-125,182-195`, `app/folha/portas_retencao.py:328-352`, `app/escala/services/cadastro_realidade.py:1278-1300`

A C11 também alimenta o procedimento de reatar perguntas a chamados LIMBO. Qualquer ampliação da cobertura precisa preservar o predicado específico desse procedimento. `app/escala/services/cadastro_realidade.py:596-607`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:51-54`

### Casos RED exigidos

| Caso | Resultado esperado |
|---|---|
| Indefinida, folga ausente, pergunta pendente no app | Pendência cadastral apresentada como CADASTRO/Admin nas duas partes e dia na lista admin. `app/docs/LEIS.md:124`, `app/folha/retrato_folha.py:1213-1218` |
| Idem, com resposta aguardando validação | A ação indicada para corrigir a folga é Plano de Folgas. `app/folha/portas_retencao.py:14-30,53` |
| Idem, sem chamado ou com chamado terminal | Encaminhamento cadastral continua disponível. `app/escala/services/cadastro_realidade.py:575-607` |
| Folga ausente e quantidade ímpar de batidas | CADASTRO. `app/ponto/management/commands/e6_oraculo.py:98-110` |
| Folga já cadastrada no mês do dia | Cessa o aviso desta classe. `app/folha/retrato_folha.py:1206-1212` |
| Dois dias CADASTRO e um terceiro com resposta legítima devida | Cada data conserva seu próprio responsável, respeitando L-129. `app/docs/LEIS.md:151`, `app/folha/fora_da_folha.py:98-116` |
| Vínculo trocado durante a competência | Plano de Folgas corresponde ao vínculo e mês civil históricos do dia. `app/folha/retrato_folha.py:1200-1210`, `app/escala/services/cadastro_realidade.py:799-804` |
| Retrato antigo, várias linhas ou usuário sem acesso ao Plano de Folgas | Dono consistente e indisponibilidade da porta explicitada. `app/folha/retrato_folha.py:983-990,1041-1060` |
| Competência exportada | Preservação do gravado, conforme L-092. `app/docs/LEIS.md:127` |

### Dinheiro e cobrança

- **Dinheiro:** a cura da publicação e do encaminhamento é de leitura. O juiz que determina retenção e entrada no TXT permanece sendo `classificar_export`. A igualdade financeira precisa ser aferida no DIFF da implementação. `app/folha/export.py:879-900`
- **Cobrança:** existe impacto potencial se a implementação também retirar do app as perguntas atribuídas ao defeito cadastral. A cobrança efetiva consulta as perguntas pendentes. O corte que registrou essa questão é `app/docs/CORTES.md:503`, e a cobrança utiliza `app/chamados/services/cobranca.py:47-48,225-242`.

Recomenda-se que a implementação comprove separadamente a divergência de apresentação e a existência de cobrança indevida, preservando o contrato das perguntas legítimas da L-129. `app/docs/LEIS.md:151`

## 7. Sonda somente de leitura

O script abaixo consulta a foto gravada que a gaveta lê, a derivação atual em memória, o C19, o dono da L-099 e a lista admin. Usa as funções reais de `app/folha/retrato_folha.py:992,1027,1079,1224`, `app/chamados/services/tarefa_do_dia.py:1264` e `app/escala/services/cadastro_realidade.py:1278`.

Conta pares distintos `(colaborador_id, data)` com aviso CADASTRO e publicação diária incompatível com a ação cadastral. Também conta quando o resumo agregado atribui a pendência ao colaborador. Essas métricas preservam a distinção entre o dia e a agregação da pessoa. `app/folha/fora_da_folha.py:98-116`, `app/folha/portas_retencao.py:328-352`

Mede tanto a competência 12/2026 quanto dezembro civil, pois o corte da competência depende da empresa. `app/ponto/janelas.py:20-44,66-76`

**Como achar o ID:** pela matrícula interna, que possui restrição de unicidade. `app/colaboradores/models.py:302-305`

```python
from colaboradores.models import Colaborador

matricula = int(input("Matrícula interna: "))
print(list(
    Colaborador.objects.filter(matricula_hasner=matricula)
    .values_list("pk", flat=True)
))
```

Para a sonda completa, cole o código no shell aberto com `python -B manage.py shell`. A transação PostgreSQL é configurada como somente leitura, de acordo com o backend de produção em `app/config/settings/prod.py:9-11`.

```python
from datetime import date
from collections import defaultdict
from types import SimpleNamespace
from contextlib import redirect_stdout, redirect_stderr
from io import StringIO
import logging

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from colaboradores.views import (
    _pode_ver_retratos_na_gaveta,
    _pode_abrir_porta_do_retrato,
)
from folha.models import RetratoFolha
from folha.retrato_folha import (
    linha_do_colab,
    linhas_por_colab_do_retrato,
    montar_linhas,
    dono_da_linha,
    portas_e_dias_da_linha,
    o_que_fazer,
)
from folha.fora_da_folha import o_que_segura
from chamados.services.tarefa_do_dia import (
    tarefa_do_dia,
    porta_da_tarefa,
)
from escala.services.cadastro_realidade import (
    lista,
    dias_na_lista,
)
from ponto.management.commands.e6_oraculo import InsumosDoDono
from ponto.services.cxr_na_lista import cxr_lavrado
from ponto.janelas import janela_atual


# Preencher com os IDs reais.
PARES = [
    # (123, "2026-12-13"),
    # (123, "2026-12-16"),
]

ADMIN_ID = int(input("ID do admin que abre a gaveta: "))

INI = date(2026, 12, 1)
FIM = date(2026, 12, 31)

saida = []


def emitir(*campos):
    saida.append(campos)


def publicacoes(linha, dia):
    return [
        p for p in linha.get("tarefas_retencao") or ()
        if 

[truncado em 20000 de 31040 caracteres]

## 18/12 14:29 · sessao 01970209ff8e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado 12 | proximo: certificar a retirada das derivações civis, sítio por sítio | onde: app/ponto/tests/test_contract_no_batida_date.py:445

Há caminhos de alteração real do código para os 12 sítios examinados. A dificuldade é que o juiz já calcula o dia físico e o dia da jornada internamente, mas sua interface pública devolve apenas o mapa do dia atribuído à jornada. `app/ponto/turnos.py:3027-3054`, `app/ponto/turnos.py:3187-3191`, `app/ponto/turnos.py:3226-3232`.

Os exemplos abaixo são contracasos construídos a partir do código. Sua ocorrência em produção, os REDs executados e os impactos financeiros estão [nao verificado].

## Exame individual

### 04 — Plantio na hora do slot

`app/chamados/juizes.py:283`

1. **Pergunta e efeito da troca.** Busca uma marca plantada a até 20 minutos do horário ajustado. Sem `data_evento`, utiliza o dia físico desse instante e o seguinte. Exemplo: E dia 10 às 19h, S dia 11 às 07h. A busca atual examina os dias 11 e 12. Usando o dia da jornada, examinaria 10 e 11, podendo selecionar uma plantada anterior, do dia 10 às 07h, pelo menor PK. `app/chamados/juizes.py:261-294`.
2. **Lei.** O slot deve conservar o instante ajustado e a âncora forte quando existente. L-061, L-085 e corte LEIS-AGRUPA-87, item 2. `app/docs/LEIS.md:97`, `app/docs/LEIS.md:119`, `app/docs/CORTES.md:690`.
3. **Saída.** Quando há `data_evento`, conservar a construção atual dos dois instantes. Quando inexiste, usar diretamente `localtime(ts)` e esse instante acrescido de um dia civil, preservando a hora local e `fold`. Aplicar as mesmas janelas de 20 minutos. Desaparece `_local.date()`. `app/chamados/juizes.py:279-294`.

### 06 — Data física da entrada

`app/chamados/services/disputa_emissao.py:790`

1. **Pergunta e efeito da troca.** Compara o dia físico da entrada com o da saída. Exemplo: jornada prevista do dia 10, E dia 11 às 00h10, S dia 11 às 07h50, ambas reclamadas pelo dia 10. Hoje `de == ds` e o predicado retorna `False`. Substituir apenas `de` pelo dia julgado produz `True`. `app/chamados/services/disputa_emissao.py:783-795`, `app/ponto/turnos.py:264-308`.
2. **Lei.** A jornada pertence ao dia julgado. A guarda existente também protege a supressão de falsos órfãos com contexto legado, inclusive quando o contexto informa a data física. `app/docs/LEIS.md:119`, `app/chamados/tests/test_guard_cross_meianoite.py:30-48`.
3. **Saída.** Construir os limites de meia-noite do `dref` já recebido do juiz `dia_do_fato`. Substituir `de` por `entrada_no_dia = inicio <= entrada.timestamp < fim`. O predicado passa a ser `entrada_no_dia != (ds == dref)`. A equivalência decorre da condição original `de != ds and dref in (de, ds)`. `app/chamados/services/disputa_emissao.py:790-792`, `app/chamados/services/disputa_emissao.py:859-861`.

### 07 — Data física da saída

`app/chamados/services/disputa_emissao.py:791`

1. **Pergunta e efeito da troca.** Determina se uma saída fechou fisicamente um turno atravessando a meia-noite. E dia 10 às 22h, S dia 11 às 06h, jornada julgada dia 10. Hoje retorna `True`. Substituindo apenas `ds` pelo dia do turno, retorna `False`, perdendo a guarda do par fechado. `app/chamados/services/disputa_emissao.py:783-795`, `app/chamados/tests/test_cross_meianoite_nucleo.py:39-45`.
2. **Lei.** O fechamento pertence ao dia 10. A cobertura de contextos legados da saída física também tem teste próprio. `app/docs/LEIS.md:119`, `app/chamados/tests/test_guard_cross_meianoite.py:30-48`.
3. **Saída.** Substituir `ds` por `saida_no_dia = inicio <= saida.timestamp < fim`. Depois da baixa do 06, a condição completa fica `entrada_no_dia != saida_no_dia`. Preserva exatamente o predicado físico, usando o dia recebido. `app/chamados/services/disputa_emissao.py:790-795`.

**Pendência de lei dos sítios 06 e 07.** Uma órfã independente do dia 11 pode encontrar a guarda satisfeita pelo par fechado do dia 10. Trocar tudo por `t.data_turno == dref and t.cross_meianoite` quebraria a proteção do contexto legado. A identificação inequívoca da órfã quando falta PK está [nao verificado]. A retirada das duas derivações pode anteceder essa decisão de negócio. `app/chamados/services/disputa_emissao.py:783-795`, `app/chamados/tests/test_guard_cross_meianoite.py:30-48`, `app/ponto/turnos.py:329`.

### 09 — Borda inferior da semana muda

`app/chamados/services/limbo_folgas.py:158`

1. **Pergunta e efeito da troca.** Houve comparecimento apurável desde o primeiro dia da janela? Janela 8–14/12, E dia 7 às 22h e S dia 8 às 02h, sem outras marcas. Hoje `semana_muda=False`. Pela jornada do dia 7, a saída seria excluída e `semana_muda=True`, impedindo o silenciamento. `app/chamados/services/limbo_folgas.py:145-170`.
2. **Lei.** A pergunta é presença apurável em dias corridos. L-025 e LEIS-AGRUPA-87, item 4. `app/docs/LEIS.md:76`, `app/docs/CORTES.md:690`.
3. **Saída.** Receber `ini`, já calculado, construir sua meia-noite local e utilizar `batidas_apuraveis(colab, inicio)`. Manter a borda superior nesta primeira alteração. Desaparece `timestamp__date__gte`. `app/ponto/turnos.py:2992-3025`.

### 10 — Borda superior da semana muda

`app/chamados/services/limbo_folgas.py:158`

1. **Pergunta e efeito da troca.** Houve comparecimento até o último dia civil? Janela 8–14/12, E dia 15 às 00h10 e S às 05h, reclamadas pelo plantão previsto do dia 14. Sem outras marcas, hoje `semana_muda=True`. Pela jornada, admitiria as marcas e passaria a `False`. `app/chamados/services/limbo_folgas.py:145-170`, `app/ponto/turnos.py:57-61`.
2. **Lei.** Preservar o comparecimento efetivo dentro dos sete dias corridos e excluir retratadas. `app/docs/LEIS.md:76`, `app/docs/CORTES.md:690`.
3. **Saída.** Usar `timestamp__lt=fim_exclusivo`, sendo esse limite a meia-noite do dia seguinte a `data`. A consulta continua sendo de existência, incluindo o último dia inteiro. `app/chamados/services/limbo_folgas.py:155-158`, `app/ponto/turnos.py:3017-3024`.

### 11 — Plantio sem pergunta

`app/chamados/services/materializacao.py:454`

1. **Pergunta e efeito da troca.** Qual célula deve fornecer os furos para um plantio sem pergunta? Plantão do dia 21, plantios às 01h e 02h do dia 22, célula 21 com furo e 22 de folga. Hoje consulta 22 e recusa a absolvição. Usando 21, poderia absolver pelo furo da véspera. Esse contracaso está escrito em teste. `app/chamados/services/materializacao.py:453-461`, `app/chamados/tests/test_bug_par_sem_banco.py:52-80`.
2. **Lei.** O corte preserva expressamente o dia civil do plantio sem pergunta. Quando há pergunta, prevalecem a célula dona e a âncora forte. `app/docs/CORTES.md:599`, `app/docs/CORTES.md:690`.
3. **Saída.** Receber `dia_civil` pronto como argumento obrigatório no ramo sem pergunta e selecionar `data=dia_civil`. Todos os três chamadores diretos de produção localizados já fornecem `pergunta`. Outra possibilidade é delegar a normalização à função existente `core.filtro.dia_de(loc)`. `app/chamados/services/materializacao.py:236`, `app/chamados/services/materializacao.py:1032`, `app/chamados/services/materializacao.py:1607`, `app/core/filtro.py:118-138`.

A inexistência de chamador dinâmico sem pergunta está [nao verificado].

### 13 — Destino da sobra da grade

`app/escala/utils.py:1965`

1. **Pergunta e efeito da troca.** Em qual linha civil colocar provisoriamente uma marca ainda não consumida pela grade? Existe o caso E 03/10 18h55, S 22h, E 23h e S 04/10 08h59. O juiz fecha o turno de 03/10. A reconciliação recolhe a saída inicialmente posicionada em 04/10. Trocando isoladamente pelo dia julgado, a sobra iria para 03/10 e a reconciliação continuaria procurando em 04/10. `app/escala/tests/test_saida_valida_cross_meia_noite.py:60-92`, `app/escala/utils.py:2121-2159`.
2. **Lei.** A atribuição final é do juiz. A sobra genuinamente sem reclamante fica no dia físico. A saída posicional reconhecida deve ser conservada. L-085, L-115 e PDF-SEM-REGRA-PROPRIA. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:158`, `app/docs/CORTES.md:361`.
3. **Saída.** Construir os intervalos civis das linhas já conhecidas em `_idx_por_data`, usando `_aware(d, time.min)`. Localizar a sobra pelo intervalo que contém seu instante e recuperar a própria data da linha. Preservar a reconciliação posterior pelo turno julgado. Desaparece `locs[_k][0].date()`. `app/escala/utils.py:1421-1422`, `app/escala/utils.py:1961-1983`, `app/escala/utils.py:2107-2159`.

### 14 — Marca dentro de férias

`app/folha/export.py:518`

1. **Pergunta e efeito da troca.** Houve marca apurável fisicamente dentro das férias? E dia 10 às 22h, S dia 11 às 02h, férias iniciando dia 11. Hoje retém pelo dia civil 11 e informa separadamente a jornada 10. A substituição pelo dia do turno eliminaria a retenção. `app/folha/export.py:478-531`, `app/folha/export.py:999-1010`.
2. **Lei.** Conservar o universo apurável e a atribuição da jornada ao seu início. O contrato do export exige o cruzamento físico com as férias. `app/docs/LEIS.md:76`, `app/docs/LEIS.md:119`, `app/folha/export.py:478-496`. Corte específico adicional sobre essa retenção [nao verificado].
3. **Saída.** Usar as datas já fornecidas pelas faixas de férias para construir intervalos de instantes. Acumular a data da faixa que contém cada marca e conservar suas PKs. O mapa de jornadas continua vindo de `dia_das_batidas`, como hoje. `app/folha/export.py:502-531`.

Também é possível publicar, pela própria autoridade existente, o mapa `dias_civis` que ela já calcula junto do mapa julgado. `app/ponto/turnos.py:3187`, `app/ponto/turnos.py:3226-3232`.

### 17 — Competência fechada

`app/ponto/janelas.py:96`

1. **Pergunta e efeito da troca.** A correção alcança alguma competência fechada? Corte 21, E 20/10 às 22h, S 21/10 às 02h, jornada do dia 20. Competência 10 aberta e 11 aprovada. Hoje bloqueia pela competência 11. Usando exclusivamente o dia do turno, liberaria a correção. `app/ponto/janelas.py:96-105`.
2. **Lei.** Competência pelo corte cadastrado da empresa, conforme L-026, L-090 e K8. `app/docs/LEIS.md:77`, `app/docs/LEIS.md:125`, `app/docs/CORTES.md:392`.
3. **Saída.** Obter diretamente a competência física com `periodo_apuracao_atual(_tz.localtime(timestamp), corte)[1]`. A função existente já opera sobre `day`, `month` e `year`. Obter separadamente a competência de `data_turno` quando fornecida, conservando ordem, deduplicação e guarda dos fechamentos. `app/ponto/janelas.py:36-45`, `app/ponto/janelas.py:96-105`.

### 30 — Alimentação física da fatia

`app/ponto/services/fechamento.py:253`

1. **Pergunta e efeito da troca.** Quais marcas entram na carga física da fatia e de suas bordas? Fatia do dia 21/10, pad 20–22, E dia 19 às 22h e S dia 20 às 02h. Hoje a S entra na borda. Atribuí-la ao dia julgado 19 retiraria essa marca da carga. A geometria também pode perder a quantidade mínima de marcas para examinar a virada. `app/ponto/services/fechamento.py:253-261`, `app/ponto/services/fechamento.py:317-318`, `app/ponto/services/fechamento.py:349-357`, `app/ponto/services/fechamento.py:395-397`.
2. **Lei.** A geometria necessita da carga física. O julgamento da jornada deve respeitar seu início e a troca de vínculo. L-085 e L-132. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155`.
3. **Saída.** Trabalhar com o lote apurável e recortar por intervalos de instantes dos dias já fornecidos pela fatia, da virada e das bordas. Preservar ordem, identidade das marcas e o julgamento que já ocorre em `_turnos_do_juiz`. A comparação por instantes tem precedente explícito. `app/ponto/services/fechamento.py:349-418`, `app/ponto/services/vigia_pareador_celula.py:32-33`, `app/ponto/services/vigia_pareador_celula.py:84-89`.

A equivalência integral desse recorte e seu DIFF financeiro estão [nao verificado].

### 33 — Normalização de datetime aware

`app/ponto/services/fechamento.py:1958`

1. **Pergunta e efeito da troca.** Qual a data civil do instante do evento? E 20/10 às 22h, S 21/10 às 02h, turno do dia 20. A revisão reúne os dias 20 e 21, alcançando competências 10 e 11. Substituir a data física por 20 eliminaria a competência 11 da revisão. `app/ponto/services/fechamento.py:1947-1959`, `app/ponto/services/fechamento.py:2355-2360`.
2. **Lei.** Normalizar no fuso local e identificar competências pelo corte cadastrado. L-080, L-026 e L-090. `app/docs/LEIS.md:109`, `app/docs/LEIS.md:77`, `app/docs/LEIS.md:125`.
3. **Saída.** Delegar o corte civil à função já existente `core.filtro.dia_de(timezone.localtime(quando))`. Preservar a união com `dias_do_fato`, que contém os dias julgados fornecidos ao evento. `app/core/filtro.py:118-138`, `app/ponto/services/fechamento.py:2355`.

### 34 — Normalização de datetime naive

`app/ponto/services/fechamento.py:1958`

1. **Pergunta e efeito da troca.** Qual data veio no datetime sem informação de fuso? A saída anterior, entregue como `datetime` naive de 21/10 às 02h, hoje devolve 21/10. Forçar o dia da jornada devolveria 20/10. O mesmo normalizador recebe extremos de intervalos de ausência, que podem atravessar várias competências. `app/ponto/services/fechamento.py:1947-1989`.
2. **Lei.** Preservar as competências atravessadas pelo fato inteiro, seguindo L-026 e L-090. `app/docs/LEIS.md:77`, `app/docs/LEIS.md:125`.
3. **Saída.** Delegar a normalização do datetime naive a `core.filtro.dia_de(quando)`, preservando o retorno original para entradas que não sejam datetime. A função existente contempla ambos os tipos de datetime. `app/core/filtro.py:118-138`, `app/ponto/services/fechamento.py:1956-1959`.

Chamador de produção que forneça especificamente uma batida naive e comportamento com objetos de fuso inválidos [nao verificado].

## Limite literal do corte

As mudanças propostas removem derivações locais reais. Algumas reformulam a pergunta em termos de instantes e datas já fornecidas. Outras reutilizam a normalização civil existente. O mapa público de `dia_das_batidas` continua sendo o responsável pela atribuição da jornada. `app/ponto/turnos.py:3027-3054`, `app/core/filtro.py:118-138`.

**SEM SAIDA PELA LEI**, caso se exija substituir toda resposta civil exclusivamente pelo valor de jornada devolvido pelo juiz. Nesse entendimento há duas opções.

- Conservar as respostas civis legítimas, com a retirada das derivações demonstrada acima. O custo é explicitar que essas perguntas podem consumir limites físicos ou a projeção civil já calculada pela autoridade.
- Impor o dia da jornada em todos os sítios. O custo é alterar materialização, cobrança, retenção de férias e competências, conforme os contracasos 04, 06, 07, 09, 10, 11, 13, 14, 17, 30, 33 e 34. Isso colide com as respectivas regras e com a proibição de mudar cálculo durante a troca. `x_1_corte_dia.md.txt:1`, `app/docs/LEIS.md:119`, `app/docs/CORTES.md:599`, `app/docs/CORTES.md:690`.

## Trocar J por P ou E afrouxaria a allowlist?

**Sim, para uma ocorrência que permanecesse no código.** A sequência documental sustenta essa conclusão.

| Marco | Evidência |
|---|---|
| 27/10 | O corte original determina três classes, registro motivado por sítio e célula vermelha enquanto persistir juízo paralelo. `app/docs/PROMPTS.md:1535-1536`, `app/docs/BACKLOG.md:1925` |
| 26/11 | A célula volta a vermelho com a introdução da catraca, então declarada com 102 J. `app/core/placar_estrutural.py:445-448` |
| 06/12 | Censo de 87 J e agrupamento por pergunta. Corte das sete perguntas da C1 pelo juiz existente. `app/docs/PROMPTS.md:3599-3601`, `app/docs/CORTES.md:690` |
| 11/12 | Registro de 38 baixas dos 87, restando 49. `app/docs/PROMPTS.md:3782`, `app/docs/BACKLOG.md:1925` |
| 16/12 | Determinação expressa de que `DIVIDA_DIA_DA_BATIDA` só desce. `app/docs/BACKLOG.md:3370` |
| 18/12 | Alvo zero e proibição de afrouxar catraca ou allowlist. `x_1_corte_dia.md.txt:1` |

O mecanismo atual torna a adulteração particularmente simples:

- A identidade registrada inclui arquivo, função, expressão AST e ordinal. `app/ponto/tests/test_contract_no_batida_date.py:110-129`.
- A classe fica no valor associado à chave. A catraca filtra somente os valores J. `app/ponto/tests/test_contract_no_batida_date.py:426-445`.
- O selo de cobertura compara as **chaves** dos sítios existentes e registrados. Uma mera troca J → P/E conserva a chave e reduz artificialmente a dívida. `app/ponto/tests/test_contract_no_batida_date.py:452-472`.

Portanto, a baixa legítima exige desaparecer a ocorrência que originou a dívida, com a retirada correspondente do registro. Há precedente dessa modalidade na migração da adesão pós-vínculo e seu mutante de retorno das duas chaves. `app/ponto/tests/test_contract_no_batida_date.py:146-149`, `app/ponto/tests/test_contract_no_batida_date.py:559-569`.

O histórico completo de alterações individuais do registro por commits e a identidade da baixa de 49 para 48 estão [nao verificado]. [nao verificado]

## L-111 — retirada por ausência de chamador

Nenhuma das funções integrais dos 12 sítios está comprovadamente órfã.

| Sítio | Chamador localizado |
|---|---|
| 04 | `app/chamados/juizes.py:853` |
| 06 | `app/chamados/services/disputa_emissao.py:861` |
| 07 | `app/chamados/services/disputa_emissao.py:861` |
| 09 | `app/chamados/services/limbo_folgas.py:167` |
| 10 | `app/chamados/services/limbo_folgas.py:167` |
| 11 | `app/chamados/services/materializacao.py:236` |
| 13 | `app/ponto/management/commands/reconciliar_grade.py:118` |
| 14 | `app/folha/export.py:1000-1009` |
| 17 | `app/ponto/registro_batida.py:208` |
| 30 | `app/ponto/services/fechamento.py:991` |
| 33 | `app/ponto/services/fechamento.py:2355` |
| 34 | `app/ponto/services/fechamento.py:1984-1985` |

O sítio **11** é o candidato mais próximo de código sem uso localizado. Entretanto, o ramo sem pergunta possui proteção explícita em corte e testes próprios. Sua retirada pela L-111 exigiria resolver essa proteção. `app/docs/CORTES.md:599`, `app/chamados/tests/test_bug_par_sem_banco.py:52-80`, `app/docs/LEIS.md:139`.

A L-111 estabelece a retirada da função órfã, dos testes que a sustentam e do pendente no mesmo ato. **Baixas comprovadas por L-111 nesta leitura: zero.** `app/docs/LEIS.md:139`, `app/docs/CORTES.md:417`.

## Conclusão

A catraca permanece em **48 J**, com a célula turno/marcos declarada vermelha. Os 12 sítios têm propostas de alterações reais, condicionadas à certificação da equivalência e à resolução dos casos ambíguos identificados. `app/ponto/tests/test_contract_no_batida_date.py:445`, `app/core/contratos_estruturais.py:225-231`.

Nenhum arquivo foi alterado. Execução dos REDs, placar efetivo 20/20 e DIFF das competências 10, 11 e 12 [nao verificado].

## 18/12 14:28 · sessao da6276027950 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a fonte da F1 e resolver os sítios civis | onde: app/ponto/motor_calculo_v2.py:2663

**A. Conferência do aval**

- **48 sítios: 34 fora + 14 no motor.** x_2 corrige a contagem de 49 pelos ordinais do registro. A meta zero permanece. `app/ponto/tests/test_contract_no_batida_date.py:150-380,431-445`
- BACKLOG confirma o registro do c25, pouso `1bed50241`, smoke verde e a32 no ar. A execução em produção e a cura efetiva de col673 estão [nao verificado]. Isso não altera a divergência encontrada no código. `app/docs/BACKLOG.md:1925`
- `dia_das_batidas` é a autoridade existente, com resposta por PK e histórico. `app/ponto/turnos.py:3027-3054`

**B. Escopo**

- F1 tem os dois sítios indicados. Contudo, o mapa publicado pelo motor ainda recebe derivação civil e herança de jornada próprias. Usá-lo como resposta do mesmo juiz exige comprovar sua proveniência. `app/ponto/services/esmeril_espelho.py:175-191`, `app/ponto/motor_calculo_v2.py:2663-2691,2744,3011`
- O próprio teste existente prevê dias distintos entre o leitor do par e o mapa final. `app/ponto/tests/test_ramo2_heranca_vao.py:846-851`
- O limite dos 14 sítios do motor e o DIFF previsto em x_2 respeitam o aval fornecido. `app/ponto/tests/test_contract_no_batida_date.py:333-344`

**C. Leis vivas**

- L-001/L-002 exigem leitura da autoridade. A ressalva da F1 precisa ser resolvida antes da baixa. `app/docs/LEIS.md:59-60`
- Há incompatibilidade literal no sítio 11. O corte vigente preserva expressamente o dia civil do plantio sem pergunta. x_2 adia esse sítio, deixando seu destino pendente para alcançar zero. `app/docs/CORTES.md:599`, `app/chamados/services/materializacao.py:453-454`
- O aval explícito satisfaz a exigência de autorização para tocar o motor. Permanecem RED pela regra, mutante e DIFF de impacto. `CLAUDE.md:118-119,171-175`, `app/docs/LEIS.md:138,159`

**D. PRONTO verificável**

- Catraca zero e `test_registro_por_sitio` verde. `app/ponto/tests/test_contract_no_batida_date.py:445,466-472`
- Célula verde, exceções vazias e `linha_do_placar()` retornando literalmente `contratos_estruturais: 20/20 verdes`. `app/core/tests/test_selo_contratos_estruturais.py:81-96`, `app/core/contratos_estruturais.py:1068-1069`
- REDs, mutantes e DIFF das competências 10, 11 e 12 ainda [nao verificado].

perguntas de lei: 0

A lei escrita resolve a autoridade e a preservação do dia civil. Falta ajustar a execução e o escopo literal para cumprir ambas. `app/docs/LEIS.md:59-62`, `app/docs/CORTES.md:599`

## 18/12 14:28 · sessao 8f9482744730 · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: vermelho | proximo: ajustar item 4 à L-129 | onde: app/docs/LEIS.md:151

**A. Conferência**

- **Item 1 — Confere.** Com o toggle desmarcado, aparecem tipos com uso zero. O teste exige precisamente esse comportamento. Fecha pelo smoke. `app/docs/PROMPTS.md:1524`, `app/escala/views.py:259`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:314`.
- **Item 2 — Bug confirmado pelo código.** O link transmite empresa, mês e ano, mas a chegada ignora os parâmetros. A dona é UI-SETAS-CLASSE. `app/templates/ponto/fechamento.html:86`, `app/folha/views.py:87`, `app/docs/BACKLOG.md:3380`.
- **Item 4 — Ressalva.** O aviso cadastral lê `dono_da_divergencia`, enquanto a responsabilidade pela próxima ação lê o fio da tarefa. O teste existente exige a coexistência dessas duas informações. x_2 ainda precisa explicitar essa distinção. `app/folha/retrato_folha.py:1214`, `app/folha/tests/test_bo_deise_destrava.py:157-164`.

**B. Escopo.** A execução proposta cabe nas obras nomeadas e respeita os PROIBIDOS, condicionada à ressalva do item 4. `CLAUDE.md:29`, `app/docs/LEIS.md:124`.

**C. Lei viva.** A L-129 exige manter a responsabilidade do colaborador quando existe pergunta alcançável. A L-099 destina o defeito cadastral ao admin. Ambas devem ser respeitadas. `app/docs/LEIS.md:124`, `app/docs/LEIS.md:151`, `app/docs/CORTES.md:567`.

**D. PRONTO verificável**

- 1 — Smoke com toggle ligado e desligado.
- 2 — RED invertendo a expectativa atual dos seletores, verificando empresa autorizada e competência preservada. `app/folha/tests/test_volta_do_fechamento.py:125`.
- 4 — RED de concordância entre resumo e detalhe, preservando a L-129. `app/folha/tests/test_bo_deise_destrava.py:140`.

Produção: confirmações 3, 5 e 7, item 6 pendente, competências 11/12, dias 13 e 16 e alcance da frota [nao verificado]. A ausência da medição impede fechar o item 4. `CLAUDE.md:27`.

perguntas de lei: 0

## 18/12 14:28 · sessao 5a97b2e4bdcf · - · - · origem=Ronald (tmux)

**Censo e prova do caso**

A tela é fortemente identificada como a gaveta do colaborador, bloco “O que fazer” do Retrato da Folha. O teste existente verifica expressamente que a mesma gaveta imprime um aviso cadastral por dia e a instrução de o colaborador responder para o admin validar. Evidência em `app/folha/tests/test_bo_deise_destrava.py:25-27,82-88,140-164`. Os literais exatos do relato em produção permanecem [nao verificado].

| Leitor | Fonte e classificação |
|---|---|
| Retrato, LED, pílulas, filtros, PDF e Raio-X | Fio agregado de C19, com projeções de `dono_da_linha`. `app/folha/retrato_folha.py:509-537,563-576,632-634,948-956`, `app/folha/views_retrato.py:425-461,529-550`. |
| Gaveta por data | C19 para destinos vigentes. E6 para aviso cadastral, anexado posteriormente. `app/folha/portas_retencao.py:281-305`, `app/folha/retrato_folha.py:1057-1060,1189-1221`. |
| Calendário, Resolver dia | C19 para opções por pergunta, com guardas de competência e oferta. `app/colaboradores/services/calendario.py:142-164`. |
| API de perguntas do app | Face por pergunta de C19 para `aguarda_admin`. `app/api/views.py:2506-2533`, `app/chamados/services/tarefa_do_dia.py:504-535`. |
| API chamados v2 | Estado cru e mapa próprio de exibição, permissão de resposta por encerramento. `app/api/views.py:1114-1154`. |
| Cartão de furo e regularização pela supervisão | Projeção própria da porta de declaração por marco. `app/chamados/services/declaracao_texto.py:456-515,528-559`, `app/chamados/services/fio.py:635-638`, `app/api/views.py:1070-1077`. |
| Central de Chamados, pílulas de verbo | Natureza do chamado e créditos de perguntas. `app/chamados/services/painel.py:229-230,382-384`, `app/chamados/services/verbos.py:30-61`, `app/chamados/catalogo/natureza.py:41-56,72-75`. |
| Badge admin da navbar | Soma Validar + Decidir da mesma partição de chamados. `app/core/management/commands/lavrar_badge_navbar.py:68-76`, `app/core/context_processors.py:79-90`. |
| Badge “Responder DP”, dois `/me`, dashboard e painel colaborador | C6, C21, disputa aberta e chamado não lido. `app/chamados/services/pergunta_no_app.py:70-78,107-152`, `app/api/views.py:322-326,366-367`, `app/api/views_core.py:307-311,351-352`, `app/core/views.py:248-251`, `app/colaboradores/views.py:1046-1047`. |
| Modal do fio e explicador | Natureza do chamado, estado da pergunta, pendência admin, lastro e slot. `app/chamados/services/fio.py:560-572,644-670`, `app/chamados/services/explicador.py:98-145`, `app/chamados/services/desenlace.py:50-101`. |
| Rótulo da espera do titular | C6 e espera do texto, formatação por `rotulo_para_pessoa`. `app/chamados/views.py:224-237`, `app/chamados/services/fio.py:226-251,602-603`, `app/chamados/services/verbos.py:162-178`. |
| Relatório pendências de disputa | C7 e `aguarda_o_colaborador`. `app/chamados/relatorios_disputa.py:11-30`, `app/colaboradores/views.py:3177`. |
| Ficha do colaborador e API correspondente | Verbo → dono, mais proposta, validação e resposta por alavanca. `app/colaboradores/services/ficha.py:153-196`, `app/api/views_mensageria.py:1128`. |
| APIs mensageria pendências, sinais, decidir, validar | Partição de verbos ou fila de respostas a validar. `app/api/views_mensageria.py:403-436,466,537-565,1153-1168`. |
| Fila por causa, donos, próxima ação e toques | Tabela e classificação próprias por chamado/dia. `app/chamados/services/fila_por_causa.py:92-112,214-292`, `app/api/views_mensageria.py:1602-1618`. |
| API Dia do Colaborador | Fatos, ata, C6 e veredito próprio. `app/api/views_mensageria.py:1949-1992`, `app/ponto/services/dia_do_colab.py:8-106,110-164`. |
| Cadastro x Realidade, C11 | E6 para o dono, C19 para presença de porta. `app/escala/services/cadastro_realidade.py:527,558,585-598`. |
| Vigia do fio | C19 e dono lavrado da lista admin. `app/chamados/services/vigia_fio.py:197,218,272-274,310,391,545,644`. |
| Furo sem canal | C19 para porta. `app/chamados/services/furo_sem_canal.py:51,90-98`. |
| Pautas dos discordantes | C19 e E6. `app/ponto/services/pautas_dos_discordantes.py:52-55`, `app/ponto/management/commands/pautas_discordantes.py:70,102`. |
| Vigia de retidos calados | Balde agregado de `dono_da_linha`. `app/folha/vigia_retido_calado.py:78`. |
| Censos teto, motor, fase, previsto cego | E6. `app/ponto/services/teto_na_lista.py:19,103-106`, `app/ponto/services/cxr_na_lista.py:17,135-138,168-172`, `app/ponto/management/commands/censo_fase_12x36.py:284-313`, `app/escala/services/previsto_cego.py:121,155`. |
| Relatório Furos | Regra LIMBO por previsão de dois dias, encaminha a cadastro. `app/relatorios/furos.py:70-118`, `app/templates/relatorios/furos.html:23`. |
| Quem cobrar | Regra própria por 100% de furos e existência de batidas na janela. `app/escala/services/furos_diarios.py:258-287`, `app/templates/relatorios/ranking_furos.html:45-48`. |
| Esmeril, pautas e placar | Tabela própria de assinaturas, donos e ações por colaborador/período. `app/ponto/services/esmeril_espelho.py:14-27`, `app/ponto/services/pautas_do_esmeril.py:14-40`. |
| Gestor HE | Juiz específico `acima_do_limite`, dono admin/sistema. `app/ponto/services/gestao_he.py:32-40,298-310,360-361`. |
| Ausência pendente | Estado de documento ou decisão, com respectivos donos. `app/ponto/services/ausencia.py:998-1016`, `app/ponto/services/dia_decidido.py:264-267`. |

**Contrato da cura**

- Unificar a publicação diária, antes de compor o grupo agregado e o aviso. Os campos de identidade, ação, dono e destino já existem em `app/folha/portas_retencao.py:313-352` e são consumidos em `app/folha/fora_da_folha.py:247-284`.
- Testar união de várias linhas, pois a rotina copia escalares da primeira linha e une listas de todas as linhas. `app/folha/retrato_folha.py:974-994`.
- Substituir a expectativa de coexistência contraditória do teste mencionado por uma expectativa de concordância do dono, incluindo os perfis DP e editor. `app/folha/tests/test_bo_deise_destrava.py:140-191`.
- O retentor e o dinheiro pertencem ao juiz separado de elegibilidade do TXT. A cobrança possui seus próprios leitores de C6 e espera de resposta. Uma correção restrita à publicação do dono e encaminhamento no Retrato é de apresentação e roteamento. `app/folha/export.py:879,1098,1414,1432`, `app/chamados/services/cobranca.py:47-48,227-242`.

**Sonda**

`app/folha/management/commands/sondar_botoes_do_retrato.py:20-24,39-73,85-102` fornece o padrão de leitura por IDs, universo dos dias e retratos. A sonda pedida deve chamar `portas_e_dias_da_linha` sem `somente_estados=True`, pois esse modo retorna antes da incorporação dos avisos cadastrais. `app/folha/retrato_folha.py:1054-1060`.

A execução em produção, identificação do colaborador dos dias relatados e contagem de divergências de dezembro permanecem [nao verificado]. Nenhum arquivo foi alterado.

## 18/12 14:27 · sessao 0772357fb8b2 · - · - · origem=Ronald (tmux)

**Ordem proposta das fatias**

1. **Caso de origem, independente.** RED da navegação e validação das quatro perguntas pelo pai, incluindo o par de intervalo. Arquivos `services/fio.py`, `views.py`, `views_cobrar.py`, templates existentes e `services/validacao.py`. Controles existentes em `app/chamados/tests/test_validar_pergunta_listada.py:79,145–163`. Expor a porta não planta batida. O ato de validação pode recalcular o dia mesmo sem plantar. `app/chamados/services/validacao.py:777–842`
2. **Nascimento e cobrança remanescente juntos.** RED dos quatro motivos, nove vereditos, vetos adicionais, destino único ou ambíguo, reuso, conversa, ausência de filho e preservação da batida. Arquivos `models.py`, `services/disputa_emissao.py`, `services/fabrica_da_celula.py`, `services/tarefa_do_dia.py`, `cadastro_realidade.py` e triagem. A expectativa atual de nascer órfã precisa ser invertida. `app/chamados/tests/test_emissao_reata_orfa.py:102–109`
3. **Passivo mudo e lista.** RED de absolvição, lâmpada própria, teto, tranca, CSF, S128, C1, resposta protegida, trilha e repetição. Arquivos `reconciliador.py`, `models.py`, `services/disputa_emissao.py`, `services/tarefa_do_dia.py`, `cadastro_realidade.py`. O carimbo acorda eventos da célula, portanto o efeito monetário indireto precisa de DIFF. `app/chamados/models.py:3915–3935,4010–4063`
4. **Pai e disputa.** RED dos dois sentidos do fechamento, falha do signal, reabertura, resposta sem veredito e competência trancada. Arquivos `models.py`, `signals.py`, `services/disputa_emissao.py`, `services/competencia_trancada.py`. C7 é a autoridade existente, mas os receivers admitem falha independente. `app/chamados/models.py:2137–2146,2389–2407,2655–2689`; `app/chamados/signals.py:20–55,91–128`
5. **Certificação e DIFF.** Vigia no mesmo universo, retenção, valores e competência entregue. `app/chamados/reconciliador.py:1842–1863`; `app/folha/export.py:1356–1394,1422–1492`; `app/docs/LEIS.md:144,159,161`

**Correções que importam ao dossiê**

- Exportadas fora da `GUARDA_COMPETENCIA` recalculam genericamente pela L-113, com DIFF e aviso ao DP quando mudarem. A única guarda explícita na cópia é 09/2026, para empresas que exportaram. `app/docs/LEIS.md:161`; `app/ponto/services/fechamento.py:30–53,773–805`
- O encerramento explícito administrativo lista todas as perguntas das disputas abertas, inclusive órfãs, pelo acesso no fio do colaborador. Ele exige escolha e motivo e preserva respostas sem veredito. É uma decisão humana, cuja possibilidade não demonstra resolução prévia do fato. `app/templates/chamados/fio_colaborador.html:13`; `app/chamados/views_disputa_admin.py:38–77`; `app/templates/chamados/disputa_admin.html:15–35`; `app/chamados/models.py:2410–2420`
- A trilha `pergunta_emitida` permite agrupar as órfãs atuais pela semana de emissão, mas omite o chamado de destino no nascimento. Quantas realmente nasceram nulas [nao verificado]. `app/chamados/models.py:3689–3699`; `app/core/models.py:295–307`
- Tratar 44 pais sem retorno como pais todos resolvidos é [nao verificado]. `app/chamados/services/disputa_emissao.py:2223–2228`

**Leitores para a sonda**

- Absolvição por `perguntas_absolvidas_pela_celula(colab, agora=agora, estrito=True)`. `app/chamados/reconciliador.py:798–862`
- Lâmpada por `_orfas_abertas([cid])` e `veredito_orfa(p, agora)`, somente nos dois motivos elegíveis. `app/chamados/reconciliador.py:1247–1314`
- CSF por `consultar_csf_da_premissa_morta` ou `pode_executar_csf`, respeitando universo efetivo dos chamados e ancoragem no pai. `app/chamados/reconciliador.py:609–644,1792–1828`; `app/ponto/supra_juiz.py:648–688,777–788`
- C1 e S128 não possuem predicado seco integral. A sonda pode medir candidatas pelas guardas de leitura e deve declarar a recusa posterior do escritor [nao verificado]. `app/chamados/reconciliador.py:343–419`; `app/chamados/services/disputa_emissao.py:2369–2412`; `app/chamados/models.py:3840–3935`
- Lista e Pauta DP por `dias_na_lista` e `dias_da_pauta_dp`, sobre a mesma saída de `lista`, com empresas visíveis. `app/escala/services/cadastro_realidade.py:945–1061,1278–1313`; `app/colaboradores/queries.py:78–87`
- Rota ordinária do dia por `porta_da_tarefa(tarefa_do_dia(...))`, distinguindo rota ausente de desconhecimento. `app/chamados/services/tarefa_do_dia.py:1198–1219,1259–1276`
- Competência pela composição real `competencia_do_dia_entregue(dia, empresa, memo=...)`. `app/chamados/services/vigia_fio.py:839–859`

Nenhum arquivo criado, editado ou removido. Execução da sonda e dos REDs [nao verificado].

## 18/12 14:27 · sessao 49140cae063b · - · - · origem=Ronald (tmux)

**Nascimento bloqueado na recusa sem destino humano.** O escritor único é `PerguntaDisputa._nascer`, alcançado pelas duas portas sob `_sob_contrato`. A proteção deve abranger a criação datada dos quatro motivos de `MOTIVOS_DO_DIA_SEM_FECHAR`, preservando o contrato de conversa e o tratamento das identidades existentes. `app/chamados/models.py:3424–3506,3628–3685,4659–4660`

A recusa regular deve retornar `(None, False, None)` e alcançar o rollback da emissão vazia. A tentativa atual de reate sucede o INSERT. A resolvedora deve ser admissível pelo motivo, dia do fato, colaborador e estado vivo sob trava. `resolvedora_valida` isoladamente admite `None` e desconhecimento do dia. `app/chamados/services/disputa_emissao.py:195–248,466–501,698–763`; `app/chamados/juizes.py:2481–2493,2593–2627`; `app/chamados/services/fio.py:1023–1068`

Os quatro motivos identificam `hi`, `hf`, `hii`, `hfi`, respectivamente para saída sem entrada, órfão 14h, saída e volta do intervalo. A matriz depende da lâmpada específica do marco. A ausência da pergunta elimina sua ação RESPONDER. A tarefa ainda pode publicar PERGUNTAR/SISTEMA, sem porta humana. `app/chamados/services/declaracao_texto.py:44–47`; `app/chamados/juizes.py:1034–1039`; `app/chamados/services/tarefa_do_dia.py:298–350,811–825`

| Veredito | Cobrança remanescente nos quatro motivos |
|---|---|
| `furo` | Chamado diário nos protestos cobradores e demais guardas, por `cartorio` e `detectar_ausencias._abrir_chamado`. Régua degenerada encaminha cadastro por `vetar_cobranca_se_degenerada`. Pré-adoção não cobra do colaborador; destino residual sem porta é LACUNA. `app/ponto/services/cartorio.py:2046–2159`; `app/escala/regua_defesa.py:36–80`; `app/ponto/supra_juiz.py:34–51` |
| `indefinida` | C11 exige pergunta viva, logo pode desaparecer com a recusa. Parcial sem período ou reclassificação sem fato novo tem destino administrativo decidido. Limbo exportado vai à Pauta DP. Residual de limbo exigível sem porta é LACUNA. `app/escala/services/cadastro_realidade.py:535–608`; `app/docs/CORTES.md:495,499,536`; `app/chamados/services/fabrica_da_celula.py:212–233,270–289` |
| `nunca_bateu` | C5 lista dias da competência corrente ou anterior, até ontem, excluindo desligados. Fora desse universo e sem outra porta, LACUNA. `app/escala/services/cadastro_realidade.py:140–176,206–245`; `app/chamados/services/fabrica_da_celula.py:105–106,185–186` |
| `concorde` | A fábrica cala. Marco cumprido ou dispensado tem destino pela própria lâmpada. Se houver marco ainda exigível, LACUNA de incoerência da lavra. `app/chamados/services/fabrica_da_celula.py:120–121`; `app/chamados/services/tarefa_do_dia.py:307–337`; `app/docs/LEIS.md:97` |
| `discordante` | C9/C10/C12 podem publicar dia e dono, conforme insumos. Ausência de assinatura e porta humana deixa LACUNA. `app/escala/services/cadastro_realidade.py:431–489,827–841` |
| `fato_sem_previsao` | C3/C14 ou Pauta cadastral, conforme a causa. Sem vínculo vigente, a lei veta cobrança automática e destina cadastro. `app/escala/services/cadastro_realidade.py:704–744`; `app/docs/CORTES.md:533,541`; `app/docs/LEIS.md:113` |
| `fato_em_ausencia` | `tarefa_do_dia` publica VALIDAR/ADMIN se não exportada, sem trabalho e sem pergunta viva. Sem âncora, essa ação pode ficar inalcançável. LACUNA residual para competência corrente/exportada sem outra porta. `app/chamados/services/tarefa_do_dia.py:376–383,816–825` |
| `cobrado` | Verbo residual do chamado pode conferir porta administrativa. Sem chamado alcançável, LACUNA. `app/chamados/services/tarefa_do_dia.py:798–861` |
| `sem_celula` | `_chamado_dia_sem_grade` publica pendência de cadastro quando o emissor de ausência passa pela sua guarda. Passado sem turno previsto tem Pauta DP. Fora dessas condições, cobertura não demonstrada. `app/ponto/management/commands/detectar_ausencias.py:505–545,642–676`; `app/docs/CORTES.md:541` |

Para cada LACUNA com fato exigível, as alternativas são obter a resolvedora legítima pela emissão existente, preservando a cobrança do colaborador, ou publicar o dia com o dono administrativo conforme L-099, ampliando a cobertura da lista e a carga de decisão. O furo apenas de intervalo exige tratamento adicional porque a L-033 determina que a pergunta permaneça aberta sem reter a folha. `app/docs/LEIS.md:83,122,124`; `app/docs/CORTES.md:439,502,567`

A lei do dono alcançável impede classificar o dia como dívida do colaborador quando a pergunta não nasceu. A competência exportada também não constitui veto geral à emissão. A L-113 altera a L-092 quanto ao recálculo, preservando fotografia anterior, trilha e DIFF. `app/docs/CORTES.md:567`; `app/docs/LEIS.md:93,151,160` 

Quantidades por combinação e cobertura efetiva das portas permanecem [nao verificado].

## 18/12 14:27 · sessao 256b49ee360a · - · - · origem=Ronald (tmux)

- **17 — saída viável.** E 20/10 22h, S 21/10 02h, jornada do dia 20. Com competência 10 aberta e 11 aprovada, a guarda atual barra a correção. Usar exclusivamente o dia da jornada liberaria a correção. Preservar as duas competências, obtendo a data civil pela função existente `core/filtro.py::dia_de`, e manter a resposta de `data_turno`. A regra de competência vem da L-026, L-090 e do corte K8. `app/ponto/janelas.py:87-104`, `app/core/filtro.py:118-138`, `app/docs/LEIS.md:77`, `app/docs/LEIS.md:125`, `app/docs/CORTES.md:392`.

- **30 — saída viável por recorte de instantes.** Fatia de 21/10, pad 20–22, E 19/10 22h e S 20/10 02h pertencentes à jornada de 19/10. Atualmente a S entra na borda física. Trocando por dia julgado, sai da carga, inclusive da seleção geométrica quando inexiste lote geométrico separado. Remover a conversão por batida nos dois conjuntos e filtrar diretamente pelas janelas de instantes dos dias donos, bordas e viradas. Preservar o julgamento dos pares pelo juiz existente. O precedente usa comparação com meias-noites, inclusive com a justificativa explícita da catraca. `app/ponto/services/fechamento.py:252-261`, `app/ponto/services/fechamento.py:317-325`, `app/ponto/services/fechamento.py:349-418`, `app/ponto/services/vigia_pareador_celula.py:32-33`, `app/ponto/services/vigia_pareador_celula.py:84-89`, `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155`. Impacto financeiro [nao verificado].

- **33 — saída viável.** E 20/10 22h, S 21/10 02h local, timestamp aware. A revisão reúne os dias 20 e 21, recalculando competências distintas se permitido pelo K6. Substituir pela jornada elimina a competência 11. Compartilhar a normalização existente `dia_de` para datetimes válidos, preservando a união dos dias. `app/ponto/services/fechamento.py:1947-1959`, `app/ponto/services/fechamento.py:2345-2360`, `app/core/filtro.py:118-138`, `app/docs/LEIS.md:109`, `app/docs/LEIS.md:125`, `app/docs/CORTES.md:392`.

- **34 — saída viável.** A mesma saída apresentada como datetime naive de 21/10 02h conserva o dia 21. Converter à jornada 20 mudaria a competência; passar diretamente esse instante ao juiz pode falhar, pois ele usa `localtime`. Um intervalo naive de 20/10 22h até 21/10 02h deve atravessar as duas competências. Compartilhar `dia_de` com o caso anterior, mantendo o retorno intacto para entradas que não sejam datetime. Chamador de produção que entregue especificamente batida naive [nao verificado]. Equivalência para datetimes com fuso inválido [nao verificado]. `app/ponto/turnos.py:52-55`, `app/ponto/turnos.py:3070-3096`, `app/ponto/services/fechamento.py:1947-1988`, `app/ponto/services/dia_pago.py:748-765`, `app/core/filtro.py:118-138`, `app/docs/LEIS.md:77`, `app/docs/LEIS.md:125`.

L-111: as funções possuem chamadores. `app/ponto/registro_batida.py:208`, `app/ponto/registro_batida.py:419-420`, `app/ponto/services/fechamento.py:991`, `app/ponto/services/fechamento.py:1984-1985`, `app/ponto/services/fechamento.py:2251`, `app/ponto/services/fechamento.py:2355`, `app/docs/LEIS.md:139`. Nenhuma retirada integral comprovada. Execução dos exemplos e DIFF [nao verificado].

## 18/12 14:27 · sessao def32d763afe · - · - · origem=Ronald (tmux)

**Origem.** As quatro perguntas pertencem ao cartão do pai 45261 pelo juiz `chamado_que_lista`. O cartão do furo de 11/12 não as recebe. `app/chamados/services/fio.py:98–118,331–347`

| Entrada administrativa | Resultado |
|---|---|
| Central, lista | Crédito ao pai pelo leitor de respostas. Se verbo VALIDAR, oferece validação inline. `app/chamados/services/raiox.py:150–175`; `app/templates/chamados/partials/_lista_chamados.html:82–84` |
| Central, resumo | Abre modal do fio pelo chamado. `app/templates/chamados/partials/_lista_resumo.html:55–62` |
| Modal do pai | Apresenta a validação se a disputa 8979 foi eleita e as guardas permitem. Eleição e testemunha efetivas [nao verificado]. `app/chamados/services/fio.py:137–183,260–276,380–386`; `app/templates/chamados/partials/modal_fio.html:125–126,163–166,285–322` |
| Detalhe local do pai | Tem cartão e formulário existentes, condicionado à disputa eleita e guardas. `app/chamados/services/acoes_chamado.py:341–381`; `app/templates/chamados/detalhe_local.html:277–290` |
| Fio completo do colaborador | **Sumiço comprovável.** A view carrega perguntas e possui POST canônico, mas o template renderiza thread, texto e status sem formulário das perguntas. `app/chamados/views.py:694–715`; `app/templates/chamados/fio_colaborador.html:171–298` |
| Disputas administrativas | Mostra perguntas da disputa aberta. Oferece encerramento motivado, sem validação de resposta. `app/chamados/views_disputa_admin.py:43–77`; `app/templates/chamados/disputa_admin.html:16–35` |
| Calendário | Se as quatro forem as únicas perguntas vivas, desaparece Resolver dia. Respondidas não alimentam `_perg_aberta` e impedem último recurso. Existência de outras perguntas [nao verificado]. `app/colaboradores/services/calendario.py:96–103,177–182,570–611,854,892` |
| Fora da Folha | C19 pode apontar ao pai, mas reconfere formulário, dia, vida e permissão. Retenção e oferta efetivas [nao verificado]. `app/chamados/services/tarefa_do_dia.py:150–183,997–1061`; `app/chamados/services/fio.py:405–445`; `app/folha/portas_retencao.py:280–303` |
| Lote global | Classe A, teto de 200, recebe formulário; demais classes agrupadas. Classificação e posição das quatro [nao verificado]. `app/chamados/services/validacao.py:1308–1344,1382–1407`; `app/templates/chamados/partials/_lote_preview.html:13–28` |

**Menor cura proposta.** Expor as respostas vivas ancoradas no pai pela carga administrativa do fio, inclusive quando a disputa delas perde a eleição do cabeçalho. O POST já identifica a disputa pela própria pergunta, verifica âncora e dono sob trava e encaminha à autoridade existente. Acrescentar na ficha acesso ao cartão correspondente. Independente da cura do nascimento. RED com disputa concorrente, GET apresentando os quatro IDs e POST legítimo. `app/chamados/services/fio.py:260–276,331–349,845–882`; `app/chamados/views.py:694–715`; `app/templates/chamados/fio_colaborador.html:171–298`

**Batida.** A escrita ocorre antes da emissão no PWA, API e kernel gêmeo. A recusa deve usar o retorno normal `(None, False)` do nascimento, alimentar `identidades_recusadas` e chegar ao rollback da transação própria de `criar_ou_atualizar_disputa`. PWA ignora o retorno; API determina `em_disputa` pelo resultado. `app/ponto/services/triagem_batida.py:715–773`; `app/api/views.py:661–763`; `app/api/views_core.py:648–751`; `app/chamados/models.py:3424–3470`; `app/chamados/services/disputa_emissao.py:480–483,698–763`

O perfil SaaS declara banco sem `ATOMIC_REQUESTS`. O registro ocorre antes do atomic da emissão. O fechamento é agendado após commit e tem tratamento de falhas. `app/config/settings/saas.py:83–92`; `app/ponto/registro_batida.py:210–235,244–278`; `app/ponto/services/fechamento.py:2210–2289`

Também há emissão no julgamento disparado pelo próprio registro. O signal chama cartório sob `engolir`; cartório chama a fábrica; fábrica chama emissão atômica. A recusa de nascimento precisa ficar restrita ao atomic da emissão, preservando a batida e a lavra. `app/ponto/signals.py:97–116,167–172`; `app/ponto/services/cartorio.py:1159–1173`; `app/chamados/services/fabrica_da_celula.py:161–177,206–225`

RED pela entrada PWA, API, kernel gêmeo e signal da célula, exigindo batida persistida, resposta de sucesso, ausência de pergunta recusada e de disputa vazia. Execução [nao verificado].

## 18/12 14:26 · sessao e984c4525d91 · - · - · origem=Ronald (tmux)

- **04** — Há saída estrutural. A janela já recebe `ts` ajustado pelo plantio. Quando `data_evento` existe, combinar essa data e a seguinte com a hora local. Quando inexiste, usar diretamente o instante local e o instante local acrescido de um dia, preservando `fold` e as janelas ±20 minutos. Isso conserva a seleção física sem projetar novamente o dia nem chamar o juiz por candidata. `app/chamados/juizes.py:261-294,313-349,853-855`; `app/docs/CORTES.md:690`; `app/docs/LEIS.md:97,119`.

- **06** — E às 00h10 e S às 07h50 de D+1, reclamadas pelo turno D. Atualmente as datas físicas iguais produzem `False`. Substituir apenas a data da entrada por D produz `True` para D e D+1. A possibilidade dessa entrada atrasada pertencer à véspera está documentada no próprio juiz. `app/chamados/services/disputa_emissao.py:783-795`; `app/ponto/turnos.py:264-308`.

- **07** — E às 22h de D, S às 06h de D+1, ambas julgadas D. Hoje `True` para ambas as datas físicas. Substituir apenas a data da saída por D produz `False`. O fechamento legítimo na virada tem teste próprio. `app/chamados/services/disputa_emissao.py:790-795`; `app/chamados/tests/test_cross_meianoite_nucleo.py:39-45`.

  Para retirar as duas projeções físicas preservando integralmente o predicado, calcular os limites civis do dia já recebido de `dia_do_fato` e testar a pertença de cada instante a esse intervalo. O XOR dos dois booleanos equivale a `de != ds and dref in (de, ds)`. Existe precedente para limites civis recebidos prontos. `app/chamados/services/disputa_emissao.py:859-861`; `app/ponto/turnos.py:2210-2217`; `app/chamados/services/materializacao.py:684-690`.

  A pertinência à jornada merece cura distinta. Um par encerrado D não deveria absolver outra órfã D+1, pela L-085. Porém há teste que exige absolver saída pareada quando o contexto legado declara D+1 sem PK. A troca indiscriminada para `t.data_turno == dref and t.cross_meianoite` altera esse resultado. A associação definitiva desses contextos ambíguos está [nao verificado]. `app/docs/LEIS.md:119`; `app/chamados/tests/test_guard_cross_meianoite.py:30-48`; `app/chamados/juizes.py:105-165`; `app/ponto/turnos.py:321-331`.

- **11** — O corte conserva explicitamente o dia civil do plantio sem pergunta. O teste com célula de 21/10 e folga em 22/10 demonstra a diferença para plantios de madrugada. O ramo sem pergunta deve continuar selecionando 22/10. `app/docs/CORTES.md:599`; `app/chamados/tests/test_bug_par_sem_banco.py:52-80`. Pode receber `dia_civil` pronto como argumento obrigatório nesse ramo. Os três chamadores de produção encontrados fornecem pergunta. `app/chamados/services/materializacao.py:236,453-461,1032,1607`. Há também normalizador civil existente `core.filtro.dia_de`, mas seu emprego isolado não atende à exigência literal de consultar o juiz de jornada. `app/core/filtro.py:118-138`. Excluir o ramo contrariaria o corte expresso e a L-111, que prevê retirada da função integralmente órfã. `app/docs/LEIS.md:139`; `app/docs/CORTES.md:599`. Chamador dinâmico sem pergunta [nao verificado].

Nenhuma execução de teste, alteração de arquivo ou consulta à produção foi realizada. [nao verificado]

## 18/12 14:26 · sessao ddf6b515caa1 · - · - · origem=Ronald (tmux)

**09 — Borda inferior de `semana_muda`.** Janela de 8 a 14/12. Entrada 7/12 22h e saída 8/12 02h pertencentes ao turno de 7/12. Hoje existe comparecimento e `semana_muda=False`. Consultar o dia do turno excluiria a saída, fazendo `semana_muda=True` e impedindo o silenciamento. A pergunta é presença apurável durante sete dias corridos, conforme L-025 e corte de presença apurável. `app/chamados/services/limbo_folgas.py:145-170`, `app/docs/LEIS.md:76,119`, `app/docs/CORTES.md:690`.

**10 — Borda superior de `semana_muda`.** Mesma janela. Entrada 15/12 00h10 e saída 05h, reclamadas pelo turno previsto de 14/12. Hoje a semana está muda. A borda superior baseada no turno admitiria essas marcas, permitindo silenciamento. Uma entrada após meia-noite pode pertencer à véspera. `app/ponto/turnos.py:57-61`, `app/chamados/services/limbo_folgas.py:145-170`.

Para ambas, eliminar efetivamente os dois `timestamp__date` consultando `batidas_apuraveis(colab, inicio).filter(timestamp__lt=fim_exclusivo).exists()`. Os limites são as meias-noites das datas já recebidas, incluindo o último dia inteiro. A função existente preserva a exclusão de retratadas e a consulta de existência. `app/ponto/turnos.py:2992-3025`. Há precedente de comparação com meias-noites em `app/ponto/services/vigia_pareador_celula.py:32-33`. Os chamadores existem em `app/chamados/services/limbo_folgas.py:325` e `app/ponto/management/commands/detectar_ausencias.py:770`.

**13 — Destino intermediário da sobra da grade.** O teste existente descreve 03/10 E18h55, S22h, E23h e 04/10 S08h59, escala 19–07. O juiz fecha o turno de 03/10. A sobra inicialmente registrada em 04/10 é recolhida pela reconciliação para preencher a saída de 03/10. Trocar isoladamente o sítio pelo dia julgado colocaria a sobra em 03/10, enquanto a reconciliação continuaria procurando em 04/10. `app/escala/tests/test_saida_valida_cross_meia_noite.py:10-14,60-92`, `app/escala/utils.py:1961-1983,2121-2123,2146-2159,2195-2197`.

A L-115 protege essa saída posicional. A L-085 e o corte do PDF determinam a atribuição final pelo juiz e o dia civil da marca sem reclamante. `app/docs/LEIS.md:119,158`, `app/docs/CORTES.md:361`.

Saída sem mudança do estágio intermediário pela utilização das datas já declaradas em `_idx_por_data` e comparação dos instantes com os limites produzidos por `_aware(d, time.min)`. A reconciliação já lê os turnos do juiz. Alternativamente, entregar as duas coordenadas já calculadas pela autoridade, civil e julgada, mantendo civil na carga intermediária. O carregador já produz ambas e os leitores de turnos descartam o mapa. `app/escala/utils.py:1421-1422,1961,2049`, `app/ponto/turnos.py:1876-1879,3187-3191,3226-3232,3363-3372`. A cobertura de todas as marcas por PK requer cuidado, pois a grade admite entradas cruas em um chamador e só filtra explicitamente retratadas no ramo intermitente. `app/ponto/management/commands/reconciliar_grade.py:118`, `app/escala/utils.py:1528-1533`.

**14 — Presença física em férias.** Entrada 10/12 22h, saída 11/12 02h, férias iniciadas 11/12. Hoje o gate retém pelo dia 11 e publica também o turno 10. Trocar a data física pelo dia do turno elimina a retenção. `app/folha/export.py:478-531,999-1010`. A lei conserva o universo apurável e a atribuição da jornada ao seu início. `app/docs/LEIS.md:76,119`, `app/docs/CORTES.md:361,690`. Corte específico de retenção de férias [nao verificado].

Saída real pela utilização das datas de férias já fornecidas em `faixas`, comparando os timestamps do lote apurável com os intervalos dessas datas. As mesmas PKs retidas alimentam o juiz já chamado em `app/folha/export.py:525-528`. Uma alternativa ainda mais literal ao corte é disponibilizar também o mapa civil que o próprio juiz já calcula em `app/ponto/turnos.py:3187,3226-3232`, preservando sua assinatura padrão e evitando uma segunda autoridade. A separação entre listas civil e julgada é exigida pelo teste `app/folha/tests/test_os6_fio_unico_sem_banco.py:357-401`.

Se a interpretação do corte exigir exclusivamente a resposta de jornada para todas as perguntas civis, há conflito de significado. O mapa de jornadas não responde à existência física na janela nem ao cruzamento civil com férias. A autoridade de jornada documenta expressamente essas duas situações em `app/ponto/turnos.py:3027-3034`. A solução por instantes elimina as derivações sem reclassificação. A execução das propostas e a equivalência integral dos resultados permanecem [nao verificado].

_4287 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
