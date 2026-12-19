# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 18:08** · publicado em **19/12/2026 18:08** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 18:08 · sessao 22c9802312b4 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho | bloqueia 0 | fila 4 | proximo: baixar a catraca, medir a frota e conferir o alcance em exportadas | onde: app/core/tests/test_medida_turno_do_par.py:131

## 1. Produtores e leitores

| Dado lido | Produtor | Leitor |
|---|---|---|
| PK, colaborador, timestamp, tipo da batida | `app/ponto/registro_batida.py:223` | `app/ponto/turnos.py:3165`, `app/ponto/propositor.py:370` |
| `retratada_em` | `app/ponto/registro_batida.py:357`, `:398`, `:416` | `app/ponto/turnos.py:3017` |
| Vigência, atividade e tipo do vínculo | `app/colaboradores/services/vinculo.py:306`, `:321`, `:871`, `:1015` | `app/escala/alimentacao.py:151`, `:281` |
| Marcos do template | `app/escala/services/cadastro_tipo.py:143`, `:312` | `app/escala/models.py:335` |
| Geradora, trabalha e DNA da célula | `app/ponto/portas/celula.py:346`, `:749`, `:1468` | `app/escala/alimentacao.py:281`, `app/escala/models.py:1270` |
| Marcos congelados | `app/ponto/management/commands/gerar_celulas.py:73` | `app/escala/models.py:1245`, `app/escala/utils.py:85` |
| Dia atribuído a cada PK | `app/ponto/turnos.py:3109` | `app/ponto/propositor.py:371` |
| Turno materializado | `app/ponto/nucleo.py:52` | `app/chamados/reconciliador.py:98` |

O último delta troca exclusivamente a fonte dos marcos esperados no propositor, cumprindo a L-020. `app/ponto/propositor.py:358`, `app/docs/LEIS.md:71`.

### Mudanças de resposta

Contraexemplos do diff inteiro e do último delta, respectivamente:

| Caso | Antes | Agora | Testemunha |
|---|---|---|---|
| Dia 09h–13h completo, com saída do plantão anterior às 02h | False | True | `app/ponto/tests/test_propositor_dia_do_juiz.py:225` |
| Saída das 13h retratada | True | False | `app/ponto/tests/test_propositor_dia_do_juiz.py:251` |
| Jornada 13h–23h, saída às 00h10 atribuída à jornada | False | True | `app/ponto/tests/test_propositor_dia_do_juiz.py:275` |
| Dia seguinte completo, sem incorporar a saída da véspera | False | True | `app/ponto/tests/test_propositor_dia_do_juiz.py:282` |
| DNA de quatro marcos, template encurtado para dois | True | False | `app/ponto/tests/test_propositor_dia_do_juiz.py:149` |
| DNA de dois marcos, template ampliado para quatro | False | True | `app/ponto/tests/test_propositor_dia_do_juiz.py:153` |

Os resultados decorrem da seleção antiga por data civil em `x_1_diff.patch`, da seleção atual por PK e da régua em `app/ponto/propositor.py:277`, `:341`.

### Efeito final nos leitores

- **False → True:** se todos os turnos abertos da janela forem posicionalmente completos, `turnos_abertos_de` devolve lista vazia. Se algum continuar incompleto, devolve a lista inteira. `app/chamados/reconciliador.py:98`, `:114`.
- **True → False:** pode conservar a premissa viva de um chamado de turno aberto. O recorte considera a entrada declarada pelo chamado ou, na ausência dela, seu dia. `app/chamados/reconciliador.py:142`, `:290`, `app/chamados/catalogo/premissa.py:116`.
- **Retratação:** a premissa morta pode provocar resolução do chamado, rejeição da justificativa associada, resolução das perguntas e ocorrência na trilha, pelas portas existentes. `app/chamados/reconciliador.py:1796`, `:647`.
- **Pergunta órfã:** pode permitir ou impedir a lavra `sem_turno_aberto`, sujeita ainda ao C6 e à porta do carimbo. `app/chamados/reconciliador.py:343`, `:376`, `:406`.
- **Desempate de destino:** pode alterar a seleção entre candidatos vivos de uma pergunta. A seleção alimenta o nascimento ou a costura da pergunta existente. `app/chamados/services/disputa_emissao.py:140`, `:241`, `:434`, `:473`, `app/chamados/reconciliador.py:2026`.
- **Cron:** pode alterar a resolução automática de chamado quando o cron encontra outro turno materializado do mesmo dia. `app/ponto/management/commands/processar_alertas_turno.py:204`.

A quantidade de chamados, perguntas e justificativas efetivamente afetados na frota permanece [nao verificado].

## 2. Significado do dia, fuso e bordas

O novo coletor segue o dia publicado pelo juiz: jornada reclamante quando existe, dia civil local para marca sem reclamante. A identidade é a PK. `app/ponto/turnos.py:3027`, `:3109`.

- O juiz e o coletor convertem o instante pelo `timezone.localtime`. A configuração da aplicação é `America/Sao_Paulo`, com `USE_TZ=True`. `app/ponto/turnos.py:52`, `app/ponto/propositor.py:373`, `app/config/settings/base.py:94`.
- O deslocamento para o eixo usa o dia já atribuído. A saída de D+1 às 00h10 torna-se `24:10`, a 70 minutos do marco de 23h. O limite da régua é 240 minutos, inclusivo. `app/ponto/propositor.py:78`, `:87`, `:148`, `:374`.
- Os leitores de chamados usam o dia do fato, mas existem fallbacks de contexto e legado. A consulta sem dia de `_tem_turno_aberto` continua global. A correção histórica de todos esses contextos permanece [nao verificado]. `app/chamados/juizes.py:90`, `app/chamados/reconciliador.py:160`, `app/chamados/services/disputa_emissao.py:135`.

### Forma dos marcos

O contrato dos dois métodos é a tupla `(hi, hf, hii, hfi)`. O DNA armazena horas em `HH:MM` e seu leitor reconstrói `datetime.time`. O propositor organiza os slots na sequência entrada, saída para pausa, retorno, saída final. `app/escala/models.py:335`, `:1245`, `app/ponto/management/commands/gerar_celulas.py:89`, `app/ponto/propositor.py:358`.

Intervalo livre produz os dois marcos externos. Folga produz `dna.marcos=None`, fazendo o método do vínculo recorrer ao template vivo. Esse fallback está coberto explicitamente pelo teste da folga. `app/escala/models.py:342`, `:1280`, `app/ponto/tests/test_propositor_dia_do_juiz.py:183`.

Dois limites preexistentes da régua permanecem no escopo declarado pelo brief:

- Plantão 18h–02h, ainda que completo, devolve False pela exigência de slots estritamente crescentes.
- Jornada com duas pausas fixas possui seis marcos no DNA, enquanto a interface utilizada entrega quatro.

`app/ponto/propositor.py:291`, `app/ponto/tests/test_propositor_dia_do_juiz.py:302`, `app/ponto/management/commands/gerar_celulas.py:101`, `app/escala/models.py:1278`.

## 3. Cobertura da carga

**A carga cobre o dia perguntado quando existe uma PK atribuída a ele.** O carregador toma o histórico apurável, calcula seu início e fim civis e carrega células com margem de dois dias anteriores e um posterior. O turno publicado pertence ao segmento julgado dentro do histórico. `app/ponto/turnos.py:1848`, `:1936`, `:3190`, `:3226`.

A chave de célula devolvida é precisamente `(colaborador_id, data)`, exigida pelos dois leitores. As geradoras encontradas nas células são solicitadas adicionalmente por `mais=`, inclusive quando ficaram fora dos candidatos ordinários. `app/ponto/turnos.py:3220`, `:3228`, `app/escala/alimentacao.py:158`.

| Situação | Resultado |
|---|---|
| Sem PK atribuída ao dia | False imediatamente. |
| Dia sem célula | Vínculo pela vigência, marcos pelo template. |
| Célula sem marcos | Template vivo do vínculo escolhido. |
| Célula editada com marcos | Marcos do DNA atual da célula. |
| Mais de um vínculo | Geradora válida prevalece. Sem geradora, atividade e início desempatarão entre vínculos elegíveis. |
| Geradora ausente da alimentação ou fora da vigência | Sem vínculo resolvido, False. |

`app/ponto/propositor.py:353`, `app/escala/alimentacao.py:281`, `app/escala/models.py:1265`, `app/ponto/portas/celula.py:749`.

O teste da geradora antiga e o teste da geradora do dia seguinte exercitam os dois pontos relevantes de candidatura e alimentação. `app/ponto/tests/test_propositor_dia_do_juiz.py:201`, `:213`.

## 4. REDs e mutantes

Os dois REDs de x_7 atendem ao percurso solicitado no brief:

1. Criam template editável pela porta `salvar_tipo`.
2. Geram célula v2 pela porta de geração.
3. Registram as batidas por `registrar_batida`.
4. Conferem o mapa de PKs e a resposta anterior à edição.
5. Encerram o vínculo, editam o mesmo template e conferem a preservação do DNA.
6. Exigem respostas simétricas depois da edição.

`app/ponto/tests/test_propositor_dia_do_juiz.py:95`, `:110`, `:122`, `:149`, `:153`.

O caso é coerente com os produtores reais. A propagação histórica da edição do template percorre vínculos ativos, enquanto o vínculo do RED já está encerrado. `app/escala/services/cadastro_tipo.py:340`, `app/colaboradores/services/vinculo.py:871`.

**M1:** o placar fornecido registra duas falhas, exatamente nos REDs simétricos, tanto para M1 como para RED. A inversão esperada decorre diretamente da diferença entre os dois e quatro slots. `x_4_placar.txt:2`, `:3`, `app/ponto/propositor.py:358`.

**M2:** retirar `celulas=celulas` faz o leitor consultar `CelulaDia.objects.filter(...).only('dna').first()`, inclusive quando a célula inexiste. Os cinco testes de carga têm uma asserção explícita de uma única leitura dessa tabela. `app/escala/models.py:1265`, `app/ponto/tests/test_propositor_dia_do_juiz.py:161`.

### FILA 1 — Completude da prova dos selos

O sexto fracasso de M2, `test_registrar_batida_com_3_furos_vivos_que_ficam`, possui asserções de preservação dos chamados, quantidade de `on_commit` e teto de consultas. O placar informa somente o nome da falha. A atribuição específica ao SELECT adicional nesse sexto teste permanece [nao verificado]. `x_4_placar.txt:4`, `app/ponto/tests/test_selo_chokepoint_escrita.py:531`, `:343`.

Também há REDs do diff inteiro que montam DNA v1 e batidas diretamente, por `update_or_create` e `bulk_create`. Exemplo concreto é a saída retratada criada já com `retratada_em` preenchido, enquanto a porta produtiva é `retratar_batida`. A prova integral desses casos pelas portas continua pendente. `app/ponto/tests/test_propositor_dia_do_juiz.py:53`, `:79`, `:251`, `app/ponto/registro_batida.py:392`.

## 5. A volta vermelha

**FILA 2 — Baixa da catraca prevista no brief.**

O placar registra seis vermelhos, zero fora da catraca e Ruff zero. `x_5_volta.txt:1`.

A remoção de `_tzp.localdate(b.timestamp)` elimina uma ocorrência B1. A conversão atual para o eixo contém `localtime`, `replace` e uma diferença de datas, operações que o detector B1 apresentado não contabiliza. `app/core/medida_turno_do_par.py:200`, `app/ponto/propositor.py:373`.

A baixa deduzida é:

| Registro | Atual | Esperado | Onde |
|---|---:|---:|---|
| Derivações de dia | 47 | 46 | `app/core/tests/test_medida_turno_do_par.py:131` |
| B1 | 44 | 43 | `app/core/tests/test_medida_turno_do_par.py:132` |
| Identidade da ocorrência do propositor | Presente | Retirar | `app/core/tests/test_medida_turno_do_par.py:229` |
| Contagem da ocorrência do propositor | 1 | Retirar | `app/core/tests/test_medida_turno_do_par.py:287` |

Isso explica estaticamente os cinco vermelhos da catraca. Inclusive o mutante que adiciona uma derivação passa a subir de 46 para 47, ainda coincidindo com o número congelado antigo. `app/core/tests/test_medida_turno_do_par.py:480`, `:518`, `:548`, `:625`, `:768`, `:899`.

O sexto teste reutiliza `_catraca(c)`, portanto herda a mesma divergência de registro. `app/chamados/tests/test_e3_c8c_sem_banco.py:153`.

A execução posterior à baixa permanece [nao verificado].

## 6. Custo

| Caminho normal com marcas e vínculo elegível | Main | Atual |
|---|---:|---:|
| Célula com geradora | 2 consultas | 3 |
| Sem geradora ou sem célula | 3 consultas | 3 |
| Geradora adicional fora dos candidatos históricos | Variável | 4 |

`app/escala/servico_jornada.py:40`, `:60`, `app/ponto/turnos.py:3165`, `:3207`, `:3220`, `app/escala/alimentacao.py:151`, `:158`.

Sem contexto de marcas no pad, o caminho atual termina após a consulta de batidas. O último delta reaproveita a carga, portanto acrescenta zero consultas ao seu antecessor imediato. `app/ponto/turnos.py:3197`, `app/escala/models.py:1265`.

### FILA 3 — Custo da frota

O custo mais relevante é o volume carregado e julgado. Antes, as marcas vinham de três dias civis. Agora a consulta toma todo o histórico apurável do colaborador, e a carga de células acompanha esse histórico. `x_1_diff.patch`, `app/ponto/turnos.py:3165`, `:3190`.

Contraexemplo de custo: três chamados vivos do mesmo colaborador sobre o mesmo dia podem provocar três julgamentos do histórico, pela repetição de `_veredito_premissa` e do veto posicional. `app/chamados/reconciliador.py:114`, `:1794`.

Caminhos multiplicadores:

- Signal de gravação da batida. `app/ponto/signals.py:249`.
- Consumidor de eventos por colaborador. `app/chamados/reconciliador.py:1585`, `:1683`.
- Vigia de chamados vivos. `app/chamados/management/commands/reconciliar_chamados.py:79`.
- Cron de alertas, por turno materializado. `app/ponto/management/commands/processar_alertas_turno.py:82`.

Latência, memória e número de chamadas por passagem na frota permanecem [nao verificado].

## 7. Classes de reprovação

| Classe | Veredito da leitura |
|---|---|
| Segundo juiz | As decisões de dia, vínculo e marcos são delegadas às autoridades existentes. `app/ponto/propositor.py:348`, `:355`, `:358`. |
| Segundo escritor | O diff produtivo trabalha com resultados e alimentação em memória. `app/ponto/turnos.py:3239`, `app/ponto/propositor.py:382`. |
| Relógio fora da borda | A carga usa a última batida do histórico como referência de fato encerrado. O coletor converte instantes gravados. `app/ponto/turnos.py:3232`, `app/ponto/propositor.py:373`. |
| Derivação paralela | A seleção utiliza o mapa por PK do juiz. `app/ponto/propositor.py:371`. |
| Selo sem mordida | Os dois mutantes apresentam falhas no placar, com a ressalva da FILA 1. `x_4_placar.txt:2`, `:4`. |
| Ordem de trava | A carga acrescentada é de leitura. Os efeitos de retratação e costura continuam pelas portas que adquirem suas travas existentes. `app/chamados/reconciliador.py:576`, `app/chamados/services/fio.py:1178`. |
| Campo com dois significados | A resposta continua booleana de completude posicional. O mapa mantém a semântica declarada de dia do turno ou dia local da marca sem reclamante. `app/ponto/propositor.py:341`, `app/ponto/turnos.py:3027`. |

### FILA 4 — Alcance indireto em competência entregue

A retratação S128 tem cerca de competência, com desfazimento da unidade quando a escrita de pergunta é vetada. `app/chamados/reconciliador.py:596`, `app/chamados/services/fio.py:1739`.

Existe, entretanto, o ramo de costura por candidato vivo em `reatar_pergunta_orfa`, que chama diretamente `reapontar_resolvedora`. A própria cerca declara alcance limitado aos atos cercados. `app/chamados/reconciliador.py:2026`, `app/chamados/services/fio.py:1711`.

**Contraexemplo a conferir:** dia exportado de dois marcos, entrada viva e saída retratada, dois candidatos vivos para uma pergunta órfã. O coletor antigo pode vetar o turno aberto como completo, enquanto o atual devolve False e permite desempatar pelo turno ainda aberto. A costura pode então gravar `chamado_destino`. `app/ponto/tests/test_propositor_dia_do_juiz.py:251`, `app/chamados/services/disputa_emissao.py:140`, `app/chamados/services/fio.py:1258`.

A existência desse conjunto em competência entregue e sua reprodução integral pelas portas permanecem [nao verificado]. Também permanece [nao verificado] qualquer alteração efetiva de competência exportada ou de valores financeiros na frota.

**Conclusão:** o último delta está coerente com a autoridade dos marcos congelados. Os anexos sustentam a morte dos REDs principais e uma volta vermelha explicável pela baixa pendente da catraca. A certificação final depende das quatro pendências acima. `app/ponto/propositor.py:358`, `x_4_placar.txt:1`, `x_5_volta.txt:1`.

## 19/12 18:07 · sessao 50411f095529 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir as quatro classes pelas sondas de leitura abaixo | onde: app/ponto/services/gestao_he.py:302

# FILA-LIVRE — leitura do hash 90bcd7bdb85cdee424a6551a0170cd1636ad5d2d

| Obra | Resultado da leitura | Origem |
|---|---|---|
| [nome]-HE-NAO-POR-MINUTO | Aberta para recusas humanas | `app/ponto/services/gestao_he.py:302` |
| LOTE-MOTIVO-DO-SUCESSO | Aberta, contador parcialmente curado | `app/chamados/services/validacao.py:1223` |
| CDV-D3-SAVE-INTEGRAL | Parcialmente curada, desligamento resolvido | `app/colaboradores/services/colaborador.py:160` |
| FURO-APURADO-FALSE-EM-VEZ-DE-NONE | Aberta | `app/ponto/services/dia_pago.py:378` |

Quantidades efetivamente afetadas em produção nas duas janelas [nao verificado]. A abertura de obra depende da medição prevista em `CLAUDE.md:233-238`.

As consultas abaixo são propostas para execução em ambiente com banco. Nenhuma foi executada e nenhum arquivo foi criado ou alterado. A identificação independente do hash por Git [nao verificado].

## 1. [nome]-HE-NAO-POR-MINUTO

### 1.1. Já faz?

**Ainda existe.**

Corte literal, na numeração atual de `app/docs/CORTES.md:480`:

> 'Nao' cobre os minutos da trilha (antes/depois), nao o dia inteiro; dia que ganhou minutos novos acima do limite_decisao volta a chamar o DP na Gestao de HE. Lei nova: precisa de corte, so de tela, dinheiro igual (zero).

Hoje:

- `DecisaoHE.minutos_na_decisao` guarda o total de minutos abrangidos pela decisão. A unicidade é por colaborador e dia. `app/ponto/models.py:1352-1369,1409`.
- `_gravar` registra na trilha os totais anterior e posterior à decisão. A cobertura individual das pontas antes/depois da jornada não fica discriminada. `app/ponto/portas/he.py:61-99`.
- Repetir o estado `nao` é considerado operação idempotente, mesmo quando o total de minutos mudou. `app/ponto/portas/he.py:215-228`.
- A Gestão consulta a decisão vigente do dia e conserva o estado recusado. A comparação com o limite considera o total atual, sem descontar a ciência anterior. `app/ponto/services/gestao_he.py:93-108,302-311`.

**Onde o limite é lido:** o cadastro é `Empresa.limite_decisao_he_min`, em `app/colaboradores/models.py:82`. Tem leitores em `app/ponto/views.py:599,669,813,961` e `app/ponto/services/he_pendente_lavrado.py:193`. A autoridade `acima_do_limite` aplica comparação estrita `>`, em `app/ponto/portas/he.py:297-313`.

### 1.2. Quanto afeta?

A sonda usa o retrato de HE consumido pela Gestão e a decisão vigente. O retrato inclui dias recusados que possuem pontas, com os minutos atuais calculados pela autoridade existente. `app/ponto/services/he_pendente_lavrado.py:60-73,98-118,313-320`.

```python
from datetime import date, timedelta
from django.utils import timezone
from colaboradores.models import Empresa
from ponto.models import DecisaoHE
from ponto import janelas
from ponto.services import he_pendente_lavrado as L
from ponto.portas.he import acima_do_limite

def contar(comp12=False):
    hoje = timezone.localdate()
    pessoas, dias = set(), set()
    sem_foto = 0

    for e in Empresa.objects.all():
        ini, fim = (
            janelas.janela_fechamento(12, 2026, e)
            if comp12 else
            (hoje - timedelta(days=89), hoje)
        )
        fim = min(fim, hoje)

        q = DecisaoHE.objects.vigentes().filter(
            colaborador__empresa=e,
            data__range=(ini, fim),
            estado=DecisaoHE.NAO,
            origem=DecisaoHE.ORIGEM_ADMIN,
        )
        base = {
            (cid, str(d)): m
            for cid, d, m in q.values_list(
                'colaborador_id', 'data', 'minutos_na_decisao'
            )
        }

        d0 = ini
        while d0 <= fim:
            _, f = janelas.janela_atual(d0, e)
            ret, _ = L.ler(e, f.month, f.year)

            if ret is None:
                sem_foto += 1
            else:
                for c in ret.get('colabs', []):
                    for d in c['dias']:
                        k = (c['colab'], d['data'])
                        if k in base and acima_do_limite(
                            int(d['minutos']) - base[k],
                            e.limite_decisao_he_min,
                        ):
                            pessoas.add(k[0])
                            dias.add(k)

            d0 = f + timedelta(days=1)

    return dict(
        pessoas=len(pessoas),
        dias=len(dias),
        janelas_sem_foto=sem_foto,
    )

print('90d', contar())
print('12/2026', contar(True))
```

Campos e funções:

- `DecisaoHE.colaborador`, `data`, `estado`, `minutos_na_decisao`, `origem` e `vigentes()` — `app/ponto/models.py:1352-1367,1316-1319`.
- `Colaborador.empresa` — `app/colaboradores/models.py:321`.
- `Empresa.dia_inicio_competencia` e `limite_decisao_he_min` — `app/colaboradores/models.py:46,82`.
- Campos do `MetricaSnapshot` — `app/inteligencia/models.py:87-96`. Consulta do retrato em `app/ponto/services/he_pendente_lavrado.py:261-265`.
- Janela efetiva da competência — `app/ponto/janelas.py:66-75`.

**Alcance da medida:** aumento líquido de minutos acima do limite, escondido pela recusa humana vigente no retrato existente. Substituições de minutos entre pontas, transferências históricas e retratos inexistentes impedem a medição integral da classe pelo acervo atual. `app/ponto/models.py:1356-1358`, `app/ponto/portas/he.py:61-99`. Total de produção [nao verificado].

### 1.3. Cabe na origem?

Requer código. O limite já é cadastro e a decisão já guarda minutos. A menor alteração para aumento líquido é utilizar esse total na determinação da pendência da Gestão e permitir renovar a ciência quando houver novos minutos. `app/ponto/services/gestao_he.py:302-311`, `app/ponto/portas/he.py:215-228`.

### 1.4. Classe

A O273 curou a revogação da recusa automática quando surgem novas pontas. A porta protege expressamente a recusa administrativa dessa revogação. `app/docs/BACKLOG.md:1759`, `app/docs/RELATO.md:5672`, `app/ponto/portas/he.py:461-551`.

### 1.5. Desenho mínimo da obra

**Proposta:**

- Projetar a pendência de novos minutos pela leitura única das decisões vigentes em `app/ponto/services/gestao_he.py:69-130,302-311,426-435,492-494`.
- Usar a mesma projeção na Central, no espelho e no retrato. `app/ponto/services/espelho.py:958-968`, `app/ponto/services/he_pendente_lavrado.py:98-118,230-233`.
- Renovar o total da ciência e a trilha pelo escritor já existente `_gravar`. Restringir o `no_op` à repetição da mesma cobertura. `app/ponto/portas/he.py:61-99,215-228,285`.
- Se a cobertura exigir identidade por ponta ou intervalo, acrescentar fotografia por dia à decisão. O campo atual contém somente o total. `app/ponto/models.py:1356-1358`.

**Casos pela regra:** limite 15, ciência de 20 minutos seguida de total 20 ou 35 permanece recusada. Total 36 retorna ao DP. Duas pontas com 8 minutos novos cada ultrapassam o limite. Novo Não renova a ciência, e repetir esse Não produz zero escritas adicionais. `app/ponto/portas/he.py:215-228,297-313`.

A prova de dinheiro zero deve incluir folga e feriado, pois o motor também consulta a recusa vigente. Instrumento de DIFF em `app/ponto/services/diff_frota.py:45`. Leitores financeiros em `app/ponto/motor_calculo_v2.py:1585-1590,1651-1654`.

**Leis:** L-001, L-002, L-003, L-007, L-095, L-097 e L-110. `app/docs/LEIS.md:59-65,115,117,138`.

**Perguntas de lei sem resposta — 3 grupos:**

1. A substituição de minutos de uma ponta por outra, com total igual, é nova ciência? Como tratar as decisões antigas sem cobertura discriminada? `app/ponto/models.py:1356-1358`.
2. A pendência nova também retém o colaborador no TXT? O corte de outubro determina somente tela, enquanto a emenda de dezembro determina retenção por HE pendente. `app/docs/CORTES.md:480,733`, `app/folha/export.py:1135-1150`.
3. Caso o DP autorize posteriormente, pode autorizar somente os minutos novos? A autorização atual alcança o dia, e a autorização em lote protege o Não administrativo. `app/ponto/motor_calculo_v2.py:1930-1935`, `app/ponto/portas/he.py:637-642`.

### 1.6. Arquivos

- `app/ponto/services/gestao_he.py:302`
- `app/ponto/services/espelho.py:958`
- `app/ponto/services/he_pendente_lavrado.py:98`
- `app/ponto/portas/he.py:215`
- `app/ponto/views.py:538`
- `app/ponto/models.py:1356` e migration, caso a granularidade por ponta seja necessária.
- Testes `app/ponto/tests/test_tela_gestao_he_forma_b.py:179` e `app/ponto/tests/test_he_revogada_na_porta.py:106`.

## 2. LOTE-MOTIVO-DO-SUCESSO

### 2.1. Já faz?

**Ainda existe.** A validação ocorre sob trava. Depois do `atomic`, o lote relê a pergunta pela autoridade `DecisaoPergunta.composta`. O contador reconhece corretamente a validação desfeita, porém o ramo de recusados copia a mensagem anterior de sucesso. `app/chamados/services/validacao.py:1196-1226`.

A mensagem aparece sob “Ficaram de fora” em `app/templates/chamados/partials/_lote_preview.html:6-8`.

### 2.2. Quanto afeta?

O resultado individual do lote e o instante da releitura são transitórios. As trilhas do lote registram quantidades agregadas. Portanto, a contagem retrospectiva exata da mensagem incorreta é [nao verificado]. `app/chamados/services/validacao.py:1187-1191,1225-1226`, `app/chamados/views_cobrar.py:407-410`, `app/core/views_ia.py:180-188`.

Consulta exata das **transições observáveis de validação desfeita por resposta**, utilizando a autoridade que o lote consulta:

```python
from datetime import date, timedelta
from django.utils import timezone
from chamados.models import DecisaoPergunta as D

h = timezone.localdate()

for nome, inicio, fim in (
    ('90d', h - timedelta(days=89), h + timedelta(days=1)),
    ('12/2026', date(2026, 12, 1), date(2027, 1, 1)),
):
    qs = D.objects.filter(
        ato=D.RESPOSTA,
        ato_em__date__gte=inicio,
        ato_em__date__lt=fim,
    ).select_related('pergunta').prefetch_related(
        'pergunta__decisoes'
    )

    cortes, perguntas, pessoas, dias = set(), set(), set(), set()

    for a in qs:
        p = a.pergunta
        antes = D.composta(
            p, agora=a.ato_em - timedelta(microseconds=1)
        )
        depois = D.composta(p, agora=a.ato_em)

        if antes.validada_em is not None and depois.validada_em is None:
            cortes.add((p.pk, a.ato_em))
            perguntas.add(p.pk)
            pessoas.add(p.colaborador_id)

            if p.data_evento is not None:
                dias.add((p.colaborador_id, p.data_evento))

    print(nome, dict(
        transicoes=len(cortes),
        perguntas=len(perguntas),
        pessoas=len(pessoas),
        dias=len(dias),
    ))
```

Campos `DecisaoPergunta.ato`, `ato_em`, `pergunta` e relação `decisoes` em `app/chamados/models.py:4834,4852-4854`. Campos `PerguntaDisputa.colaborador` e `data_evento` em `app/chamados/models.py:3036,3026-3029`. Composição temporal em `app/chamados/models.py:5024-5055,5150-5162`.

A sonda conta candidatos à corrida. A ordem específica entre essas respostas e a releitura do lote permanece [nao verificado]. `app/chamados/services/validacao.py:1215-1226`.

### 2.3. Cabe na origem?

Requer pequena mudança de código no produtor de `recusados`, em `app/chamados/services/validacao.py:1222-1224`.

### 2.4. Classe

- P14 corrigiu o contador que acreditava no retorno de sucesso. `app/chamados/services/validacao.py:1209-1218`.
- O199 corrigiu retorno de sucesso diante de recusa da porta. `app/chamados/services/acoes_disputa.py:52-61`, `app/docs/BACKLOG.md:1654`.
- A F5 deixou expressamente esta mensagem em obra própria. `app/docs/RELATO.md:13133-13134`, `app/docs/BACKLOG.md:2488`.

### 2.5. Desenho mínimo da obra

Em `app/chamados/services/validacao.py:1208`, registrar em variável local o fato da validação vigente ainda sob trava:

```python
perg.refresh_from_db()
validada_ao_sair = (
    DecisaoPergunta.composta(perg).validada_em is not None
)
```

Depois da releitura existente, no ramo de recusados de `app/chamados/services/validacao.py:1222-1224`, usar motivo coerente com o fato:

```python
if validada_ao_sair:
    motivo = 'A validacao deixou de estar vigente durante o lote.'
elif resultado.get('tipo') == 'sucesso':
    motivo = 'Nao validada.'
else:
    motivo = resultado.get('msg') or 'Nao validada.'
```

A verificação factual também cobre retornos `aviso` que acompanham validação registrada ou irmãs travadas. `app/chamados/services/acoes_disputa.py:42-51,67-74`.

**Escritores e leitores:**

- Validação — `app/chamados/services/validacao.py:165-180`.
- Resposta que desfaz validação — `app/chamados/services/disputa_emissao.py:1749-1753`.
- Resultado do lote — `app/chamados/services/validacao.py:1222-1226`.
- Tela, JSON e IA — `app/chamados/views_cobrar.py:279-285,405-410`, `app/core/views_ia.py:181-207`.

**Testes pela regra:** interpor uma resposta pela porta real após a saída do `atomic` e antes da releitura. Cobrar zero validadas, uma recusada e motivo factual. Repetir com aviso de irmã travada, sucesso que permanece vigente e recusa legítima de materialização. Fixtures existentes em `app/chamados/tests/test_fila_validar_lote.py:38-50` e `app/chamados/tests/test_e4c_f5_voltaD_portas.py:351-375`.

**Leis:** L-001, L-002, L-003, L-007, L-110 e L-123. `app/docs/LEIS.md:59-65,138,146`.

**Perguntas de lei sem resposta: 0.**

### 2.6. Arquivos

- `app/chamados/services/validacao.py:1208`
- `app/chamados/tests/test_fila_validar_lote.py:38`
- `app/core/views_ia.py:198-200`, para adequar também a explicação genérica da IA às recusas efetivamente devolvidas pelo lote.

## 3. CDV-D3-SAVE-INTEGRAL

### 3.1. Já faz?

**Parcialmente.**

| Operação | Situação | Evidência |
|---|---|---|
| Vincular posto | Exposta à sobrescrita | `app/colaboradores/views.py:350,377` |
| Transferir posto | Exposta à sobrescrita | `app/colaboradores/views.py:1496,1517` |
| Editar cadastro | Gravação integral | `app/colaboradores/views.py:1356,1461` |
| Reativar | Gravação integral | `app/colaboradores/services/colaborador.py:184-201` |
| Desligar | Curada | `app/colaboradores/services/desligamento.py:157-185,201,230` |

`salvar_inteiro` verifica a situação gravada sob trava e depois executa `colab.save()` sobre a instância recebida. O código Domínio antigo, ou outro campo antigo, pode voltar nessa gravação. `app/colaboradores/services/colaborador.py:84-91,152-161`.

O desligamento relê o dono e grava os campos pertinentes mediante `update_fields`. `app/colaboradores/services/desligamento.py:157-185`, `app/colaboradores/services/colaborador.py:126-137`.

### 3.2. Quanto afeta?

O model guarda o código atual e os carimbos da linha inteira. A trilha de vínculo registra posto, motivo e datas. A edição cadastral carece de trilha com o código anterior e posterior. `app/colaboradores/models.py:311-314,380-381,565-584`, `app/colaboradores/views.py:1451-1464`.

Perdas efetivas retrospectivas [nao verificado]. A consulta abaixo mede os atos rastreados expostos à classe:

```python
from datetime import date, timedelta
from django.db.models import Count, Q
from django.utils import timezone
from colaboradores.models import HistoricoVinculo

h = timezone.localdate()

for nome, inicio, fim in (
    ('90d', h - timedelta(days=89), h + timedelta(days=1)),
    ('12/2026', date(2026, 12, 1), date(2027, 1, 1)),
):
    q = HistoricoVinculo.objects.filter(
        criado_em__date__gte=inicio,
        criado_em__date__lt=fim,
    ).filter(
        Q(tipo='posto', motivo='transferencia') |
        Q(motivo='reativacao')
    )

    print(nome, q.aggregate(
        registros=Count('colaborador'),
        pessoas=Count('colaborador', distinct=True),
    ))
```

Campos `tipo`, `colaborador`, `motivo`, `criado_em` em `app/colaboradores/models.py:565,570-572,578,584`.

Os escritores reais `registrar_mudanca` e `registrar_evento_de_vinculo` recebem esses motivos em `app/colaboradores/views.py:378-379,1522-1529` e `app/colaboradores/services/desligamento.py:332-339`.

A consulta cobre vinculação e transferência rastreadas, além da reativação. Vínculos sem mudança podem omitir a trilha. O número de operações potencialmente expostas difere do número de sobrescritas efetivas. `app/colaboradores/services/historico_vinculo.py:7-27`.

### 3.3. Cabe na origem?

Requer código. A validação numérica do código já existe, e uma sobrescrita concorrente pode repor um código antigo numericamente válido. `app/colaboradores/views.py:1382-1384`, `app/colaboradores/services/colaborador.py:152-161`.

### 3.4. Classe

**LOST-UPDATE-AUSENCIA** já curou a mesma classe de perda de atualização em outra entidade, com releitura sob trava e escrita restrita aos campos pertinentes. `app/docs/BACKLOG.md:2688`, `app/docs/RELATO.md:6850-6853`, `app/ponto/services/ausencia.py:775,807-813,1149-1175`.

Existe também teste da proteção contra reposição de desligamento por uma instância antiga. `app/colaboradores/tests/test_porta_colaborador.py:126-151`.

### 3.5. Desenho mínimo da obra

Restringir os campos escritos pela porta canônica conforme a operação:

| Operação | Campos de domínio que deve escrever | Sítio |
|---|---|---|
| Vincular | `posto` | `app/colaboradores/views.py:370-379` |
| Transferir | `posto`, `empresa` | `app/colaboradores/views.py:1515-1529` |
| Editar | Campos intencionalmente editados | `app/colaboradores/views.py:1426-1464` |
| Reativar | `situacao`, `data_demissao`, `motivo_desligamento` | `app/colaboradores/services/colaborador.py:184-201` |

Preservar a conferência da situação anterior ao ato, reler o dono sob a trava existente e obter dessa releitura os valores anteriores usados na trilha. `app/colaboradores/services/colaborador.py:94-102`, `app/chamados/services/trava_do_colaborador.py:103-138`.

Atenção ao `atualizado_em` e à derivação de onboarding que o `save` acrescenta aos campos gravados. `app/colaboradores/models.py:381,415-425`.

**Leitores do código Domínio:** TXT e classificação do export, em `app/folha/export.py:841,957,989-995`.

**Testes pela regra:** [nao verificado]

- Duas instâncias, cadastro atualiza o código após a carga do vínculo, transferência e vinculação preservam o código novo.
- Reativação preserva código alterado concorrentemente.
- Edição de cadastro preserva campo alheio.
- Desligamento concorrente continua sendo recusado pela guarda.
- Falha da trilha reverte a operação.

Bases para os testes em `app/colaboradores/tests/test_porta_colaborador.py:126-151` e `app/colaboradores/tests/test_lote3_c5_recusa_e_trava.py:56-106`.

**Leis:** L-001, L-007, L-099 e L-110. `app/docs/LEIS.md:59,65,124,138`.

**Perguntas de lei sem resposta: 0**, para a proteção contra sobrescrita de campos alheios.

### 3.6. Arquivos

- `app/colaboradores/views.py:377`
- `app/colaboradores/services/colaborador.py:152`
- `app/colaboradores/services/desligamento.py:332`, caso necessário para a releitura da reativação.
- `app/colaboradores/models.py:415`, caso necessário para restringir a derivação de onboarding.
- `app/colaboradores/tests/test_porta_colaborador.py:126`
- `app/colaboradores/tests/test_lote3_c5_recusa_e_trava.py:56`

## 4. FURO-APURADO-FALSE-EM-VEZ-DE-NONE

### 4.1. Já faz?

**Ainda existe.** O próprio código declara a dívida em `app/ponto/services/fechamento.py:481-485`.

O caminho atual é:

1. `_furos_encerrados` pergunta `dia_encerrado` e conserva somente os furos afirmáveis. `app/ponto/services/fechamento.py:487-502`.
2. A lista filtrada alimenta a coleta e as duas lavras, motor e oráculo. `app/ponto/services/fechamento.py:1141-1145,1487,1541`.
3. O escritor converte essa lista em conjunto e grava:

```python
furo_apurado=(None if _furos is None else d in _furos)
```

`app/ponto/services/dia_pago.py:312,378`.

Assim, o dia retirado pelo teto recebe `False` quando ganha linha por outra rubrica. O model já aceita os três estados e descreve `None` como dia ainda não apurado. `app/ponto/models.py:368-376`.

### 4.2. Quanto afeta?

Consulta do estoque atual de registros `False` cujo dia o juiz real ainda considera não encerrado. Incluo também uma reavaliação pelo instante do últi

[truncado em 20000 de 26514 caracteres]

## 19/12 18:06 · sessao 58de5fb5de5f · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: seguir com a fatia e censar as duas rotas remanescentes | onde: app/ponto/views.py:505

## 1. Guarda na entrada

**Conferido.** As três rotas cobram `autorizar_he` antes de executar o corpo da view, inclusive antes de consultar colaboradores, pendências ou chamar o ensaio. `acao_required` retorna imediatamente quando `tem_acao` recusa. (`app/ponto/views.py:553,577,681,707,733,749`; `app/colaboradores/mixins.py:334,342,346`).

Há outras leituras:

- A listagem e o PDF permitem leitura com `ver_folha`. Essa permissão é prevista pelo código. (`app/ponto/views.py:925,796`).
- **FILA 1 — Decisão avulsa.** Um usuário logado sem `autorizar_he` consegue distinguir um colaborador existente de um inexistente pelo POST em `gestao-he/decidir/`. No primeiro caso recebe a recusa da porta. No segundo, recebe «Colaborador ou dia invalido». (`app/ponto/views.py:505,533,536,542`; `app/ponto/portas/he.py:197`).
- **FILA 2 — Espelho de terceiros.** Um usuário `is_staff=True`, mesmo sem `ver_folha` e `autorizar_he`, pode pedir `espelho/?colab=<id>` e receber nome, datas e minutos de HE. A leitura usa `_is_gestor`, que aceita qualquer staff. (`app/chamados/views.py:38`; `app/ponto/views.py:118,124,161`; `app/templates/ponto/espelho.html:27,185,204`).

Ocorrência desses dois caminhos em produção [nao verificado].

## 2. Acesso legítimo e volta

| Perfil semeado | Acesso aos três atos |
|---|---|
| Supervisão | Sem a ação por padrão. (`app/colaboradores/mixins.py:355`) |
| DP | Leitura da folha, sem autorização por padrão. (`app/colaboradores/mixins.py:363`) |
| TI | Autorização concedida. (`app/colaboradores/mixins.py:371,386`) |
| Superuser | Autorizado. (`app/colaboradores/mixins.py:328`) |

O usuário que possui somente `autorizar_he` continua abrindo a Gestão de HE. Os controles de ciência global, ciência individual e prévia dependem de `pode_autorizar`. (`app/ponto/views.py:925,986`; `app/templates/ponto/gestao_he.html:61,135,144,171`).

Os formulários usam `form.submit()`. Uma recusa comum retorna 302 para o dashboard com mensagem genérica. Por HTMX, retorna 204 com `HX-Trigger` contendo o toast de erro, sem troca de página. (`app/templates/ponto/gestao_he.html:350,360,382`; `app/templates/ponto/gestao_he_periodo_previa.html:111`; `app/core/respostas.py:167,173,175`; `app/templates/core/_dialogo.html:79`).

Regressão de acesso legítimo não identificada no código. Permissões efetivamente concedidas aos usuários de produção [nao verificado].

## 3. Entrada versus porta

**Mesmo juiz e mesma ação.** Ambas consultam `tem_acao(..., 'autorizar_he')`. Os lotes continuam chamando `decidir_he` por dia. A equivalência da autorização está preservada. (`app/colaboradores/mixins.py:342`; `app/ponto/portas/he.py:197,285,642`).

## 4. Testes existentes [nao verificado]

Os três ajustes preservam suas propriedades:

- Recusa em lote pela tela continua exigindo zero decisões gravadas e acrescenta a prova da recusa genérica. (`app/ponto/tests/test_tela_gestao_he_filtros.py:251,261,264`).
- Prévia sem permissão passa a exigir resposta vazia, mensagem genérica e redirect. É uma exigência mais forte que a ausência anterior de `+100`. (`app/ponto/tests/test_o214_item2_autorizar_periodo.py:652,659,662`; `x_7_delta.patch`, hunk correspondente).
- Volta conserva as asserções de colaborador, competência, âncora e posição, com usuário apto a atravessar a nova guarda. (`app/core/tests/test_volta_ao_contexto.py:132,144,148,152,153`).

O teste direto da porta permanece capaz de detectar a remoção da permissão. Usa dois itens válidos e exige zero recusas gravadas, dois erros e a identificação de `autorizar_he`. (`app/ponto/tests/test_tela_gestao_he.py:416,421,503,509`).

## 5. RED e mutantes

Os três REDs usam `Client.post(reverse(...))`, usuários com permissões reais, relógio congelado e cinco pendências lavradas. Também exercitam o caminho positivo. (`app/ponto/tests/test_atos_he_exigem_acao_na_entrada.py:18,27,37,47,65,72,83,97`).

| Mutante | Motivo esperado da falha, conferido no código | Placar |
|---|---|---|
| M1 | Mensagem volta a carregar IDs e datas. (`app/ponto/views.py:628`) | Morto (`x_4_placar.txt:3`) |
| M2 | Prévia volta a renderizar dados do colaborador. (`app/ponto/views.py:716,719`) | Morto (`x_4_placar.txt:4`) |
| M3 | Confirmação volta a calcular e devolver divergência por rubrica. (`app/ponto/services/autorizacao_he_periodo.py:344,352`) | Morto (`x_4_placar.txt:5`) |

Controle verde, RED com cinco falhas e todos os mutantes mortos, conforme o placar fornecido. (`x_4_placar.txt:1,2,3,4,5`). A asserção exata que derrubou cada execução [nao verificado]. [nao verificado]

## 6. Dinheiro e exportada

O diff de produção acrescenta somente as três guardas e o import. O cálculo, a escrita por dia, o recalculo e a conferência do DIFF permanecem nos mesmos caminhos. (`app/ponto/views.py:553,681,733`; `app/ponto/portas/he.py:226,250`; `app/ponto/services/autorizacao_he_periodo.py:271,277,280,344,355`).

Alteração de horas, rubricas, fechamento ou competência exportada pela fatia não identificada no diff. Efeito efetivo em produção [nao verificado].

## 7. Classes de reprovação

- **Segundo juiz:** ausente. (`app/colaboradores/mixins.py:322,342`).
- **Derivação paralela:** ausente na fatia. (`app/ponto/views.py:598,669,716,762`).
- **Selo sem mordida:** os três mutantes foram mortos. (`x_4_placar.txt:3,4,5`).
- **Órfão:** os formulários possuem rotas correspondentes e o ator autorizado mantém acesso à tela. (`app/ponto/urls.py:21,24,25`; `app/ponto/views.py:925`).

A volta fornecida registra 20.947 testes, zero vermelhos, zero fora da catraca e Ruff zero. (`x_5_volta.txt:1`). [nao verificado]

**Veredito:** nenhuma reprovação demonstrada na fatia. Duas leituras remanescentes em fila, com os contraexemplos acima. (`app/ponto/views.py:533,124`).

## 19/12 18:04 · sessao fd20ea239951 · - · - · origem=Ronald (tmux)

## CDV-D3-SAVE-INTEGRAL

**1. Já faz? Parcialmente.**

- Defeito aberto em `vincular_posto` e `transferir_posto`, que carregam a instância antes da trava e executam `salvar_inteiro`. `editar_colaborador` e `salvar_reativacao` também fazem gravação integral. A guarda verifica apenas a situação gravada, antes de `colab.save()` (app/colaboradores/views.py:350, :377, :1356, :1461, :1496, :1517; app/colaboradores/services/colaborador.py:84-91, :152-161, :184-201).
- Desligar já foi curado. Relê o colaborador sob trava e grava somente os campos pertinentes, inclusive no agendamento (app/colaboradores/services/desligamento.py:157-185, :201, :230; app/colaboradores/services/colaborador.py:126-137).

**2. Quanto afeta?** Perdas efetivas [nao verificado]. O código Domínio atual pode ser observado, mas os carimbos são da linha inteira. A trilha dos atos de posto registra posto, motivo e datas. O editor de cadastro omite a trilha do código antigo/novo (app/colaboradores/models.py:311-314, :380-381, :565-584; app/colaboradores/views.py:1451-1464; app/colaboradores/services/historico_vinculo.py:7-27).

Consulta somente de contagem dos atos rastreados, expostos à classe de defeito:

```python
from datetime import date, timedelta
from django.db.models import Count, Q
from django.utils import timezone
from colaboradores.models import HistoricoVinculo

hoje = timezone.localdate()

for inicio, fim in [
    (hoje - timedelta(days=89), hoje + timedelta(days=1)),
    (date(2026, 12, 1), date(2027, 1, 1)),
]:
    q = HistoricoVinculo.objects.filter(
        criado_em__date__gte=inicio,
        criado_em__date__lt=fim,
    ).filter(
        Q(tipo='posto', motivo='transferencia') |
        Q(motivo='reativacao')
    )
    print(q.aggregate(
        registros=Count('colaborador'),
        pessoas=Count('colaborador', distinct=True),
    ))
```

Campos existentes em `app/colaboradores/models.py:565` (`tipo`), `:570-572` (`colaborador`), `:578` (`motivo`) e `:584` (`criado_em`). Os dois escritores de transferência usam esse motivo, e `tipo` tem valor padrão `posto`. A reativação também grava sua trilha (app/colaboradores/views.py:378-379, :1522-1529; app/colaboradores/services/desligamento.py:332-339). A consulta conta oportunidades rastreadas, pois vínculos sem alteração podem omitir a trilha e a própria trilha não prova a corrida (app/colaboradores/services/historico_vinculo.py:7-27).

**3. Origem.** Defeito estrutural, requer restringir a gravação aos campos da operação e renovar a instância sob trava. A validação numérica já existe, mas `salvar_inteiro` pode repor inclusive um código numérico antigo (app/colaboradores/views.py:1382-1384; app/colaboradores/services/colaborador.py:152-161).

**4. Classe.** LOST-UPDATE-AUSENCIA já tratou essa mesma classe em outra entidade, com releitura sob trava e `update_fields` (app/docs/BACKLOG.md:2688; app/docs/RELATO.md:6850-6853; app/ponto/services/ausencia.py:775, :807-813, :1149-1175, :1974-1980). Há também teste de proteção contra reposição de desligamento agendado por instância antiga (app/colaboradores/tests/test_porta_colaborador.py:126-151).

**5. Desenho curto proposto.**

- Restringir `salvar_inteiro` aos campos explicitamente autorizados, preservando a guarda anterior ao ato. Vincular escreve `posto`, transferir escreve `posto, empresa`, editar escreve os campos intencionalmente submetidos, reativar escreve `situacao, data_demissao, motivo_desligamento` (app/colaboradores/views.py:370-379, :1426-1464, :1515-1529; app/colaboradores/services/colaborador.py:36-48, :94-102, :152-161, :184-201).
- Reler a instância sob a trava canônica, inclusive o posto anterior usado para trilha, e preservar `atualizado_em` e a derivação de onboarding do `save` (app/chamados/services/trava_do_colaborador.py:103-138; app/colaboradores/models.py:381, :415-425).
- Leitores principais do código Domínio são o TXT e a classificação do export (app/folha/export.py:841, :957, :989-995).
- REDs pela regra: duas instâncias, cadastro muda código entre carga e gravação, vincular/transferir conserva código novo; reativação conserva código novo; edição preserva campo alheio; desligamento concorrente continua recusado integralmente; falha de trilha desfaz a operação (bases em app/colaboradores/tests/test_lote3_c5_recusa_e_trava.py:56-106; app/colaboradores/tests/test_porta_colaborador.py:126-151).
- Leis L-007 e L-099 (app/docs/LEIS.md:65, :124). Perguntas novas para proteger campos alheios: **0**.

**6. Arquivos da proposta.** `app/colaboradores/views.py`, `app/colaboradores/services/colaborador.py`, eventualmente `app/colaboradores/services/desligamento.py` para releitura da reativação e `app/colaboradores/models.py` para controlar a derivação de onboarding. Testes em `test_porta_colaborador.py`, `test_lote3_c5_recusa_e_trava.py` e `test_lote3_desligado_sem_porta.py`. Referências dos pontos de mudança acima.

## 19/12 18:04 · sessao 03f6490737ba · - · - · origem=Ronald (tmux)

## LOTE-MOTIVO-DO-SUCESSO — achado

1. **Ainda existe.** `validar_lote_classe_a` executa a validação sob trava, relê a pergunta depois do `atomic` e conta pelo fato `DecisaoPergunta.composta(perg).validada_em`. Porém, ao encontrar a validação desfeita, copia a mensagem anterior de sucesso para `recusados`. A tela apresenta essa mensagem sob “Ficaram de fora”. `app/chamados/services/validacao.py:1196–1226`, `app/chamados/services/validacao.py:909–913`, `app/chamados/services/acoes_disputa.py:62–74`, `app/templates/chamados/partials/_lote_preview.html:6–8`.

2. **Impacto histórico exato [nao verificado].** O resultado individual e o instante da releitura são transitórios. As trilhas da tela e da IA registram somente quantidades agregadas do lote, com `objeto_id=0`. `app/chamados/services/validacao.py:1187–1191,1225–1226`, `app/chamados/views_cobrar.py:407–410`, `app/core/views_ia.py:180–188`.

Consulta possível para medir **transições observáveis de validação desfeita por resposta**, universo de candidatos à corrida, usando a autoridade real.

```python
from datetime import date, timedelta
from django.utils import timezone
from chamados.models import DecisaoPergunta as D

h = timezone.localdate()
for inicio, fim in (
    (h - timedelta(days=89), h + timedelta(days=1)),
    (date(2026, 12, 1), date(2027, 1, 1)),
):
    qs = D.objects.filter(
        ato=D.RESPOSTA,
        ato_em__date__gte=inicio,
        ato_em__date__lt=fim,
    ).select_related('pergunta').prefetch_related('pergunta__decisoes')

    cortes, perguntas, pessoas, dias = set(), set(), set(), set()
    for a in qs:
        p = a.pergunta
        antes = D.composta(p, agora=a.ato_em - timedelta(microseconds=1))
        depois = D.composta(p, agora=a.ato_em)

        if antes.validada_em is not None and depois.validada_em is None:
            cortes.add((p.pk, a.ato_em))
            perguntas.add(p.pk)
            pessoas.add(p.colaborador_id)
            if p.data_evento is not None:
                dias.add((p.colaborador_id, p.data_evento))

    print(len(cortes), len(perguntas), len(pessoas), len(dias))
```

Campos `DecisaoPergunta.ato`, `ato_em`, `pergunta` e relação `decisoes` em `app/chamados/models.py:4834,4852–4854`. Campos `PerguntaDisputa.colaborador` e `data_evento` em `app/chamados/models.py:3036,3026–3029`. Autoridade temporal em `app/chamados/models.py:5024–5055,5150–5162`. Empates de instante são reduzidos conjuntamente, e o resultado do lote não é persistido. A quantidade afetada pelo defeito continua [nao verificado].

3. **Cabe na origem.** Mudança de código na composição do resultado do lote. Cadastro ou aviso separado não resolve a corrida. Preservar a releitura factual pós-trava. Registrar em variável local a validação vigente sob trava, após `acao_validar_pergunta`, mediante refresh e `D.composta`. No ramo `recusados`, usar motivo factual de validação desfeita quando a validação existia ao sair da trava. Preservar motivos de recusas reais. `app/chamados/services/validacao.py:1196–1224`.

O tratamento exclusivo de `tipo == 'sucesso'` seria incompleto, pois `aviso` também pode acompanhar validação bem-sucedida com irmãs travadas ou validação registrada sem materialização. `app/chamados/services/acoes_disputa.py:42–51,67–74`.

4. **Classe parcialmente curada.** P14 corrigiu o contador que acreditava cegamente no sucesso, e O199 corrigiu o retorno de sucesso quando a porta devolvia `ok=False`. `app/chamados/services/validacao.py:1209–1218`, `app/chamados/services/acoes_disputa.py:52–61`, `app/docs/BACKLOG.md:1654`. A F5 deliberadamente deixou o motivo para esta obra, conforme `app/docs/RELATO.md:13133–13134`, `app/docs/BACKLOG.md:2488`.

5. **Desenho e certificação.**

- Escritor da validação existente, `_carimbar_validacao`, em `app/chamados/services/validacao.py:165–180`. Escritor da resposta que desfaz validação e registra a trilha em `app/chamados/services/disputa_emissao.py:1749–1753`.
- Escritor da mensagem do lote em `app/chamados/services/validacao.py:1222–1224`. Leitores em `app/chamados/views_cobrar.py:279–285,405–410`, `app/core/views_ia.py:181–207`, `app/templates/chamados/partials/_lote_preview.html:6–8`, `app/templates/core/_copiloto.html:255–256`.
- RED proposto com classe A real, fixture `_p('15:08')` em `app/chamados/tests/test_fila_validar_lote.py:38–50`. Interpor resposta pela porta real `app/chamados/views.py:1266,1316` depois da saída do `atomic`, antes da releitura. Resultado esperado: zero validadas, uma recusada, validação vigente nula e motivo coerente com validação desfeita.
- Adversariais propostos: aviso de validação com irmã travada seguido de desfazimento, sucesso que permanece vigente, mudança de classe antes da trava e recusa real de materialização. Casos existentes de referência em `app/chamados/tests/test_e4c_f5_voltaD_portas.py:351–375` e `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:752–766`. Execução [nao verificado].
- Leis aplicáveis L-001, L-002, L-003, L-004, L-007, L-110 e L-123. `app/docs/LEIS.md:59–65,138,146`. Padrão Single Source of Truth, `app/docs/GLOSSARIO.md:11`. Perguntas de lei pendentes para esta cura: **0**.

6. **Arquivos a tocar.** `app/chamados/services/validacao.py` e o teste de lote. O leitor da IA em `app/core/views_ia.py:198–200` também possui uma explicação genérica que atribui todas as recusas à mudança da classe ou à validação prévia, embora exista a corrida posterior. Pode ser adequada para descrever as recusas fornecidas pela autoridade do lote.

## 19/12 18:04 · sessao 342361fa9889 · - · - · origem=Ronald (tmux)

**[nome]-HE-NAO-POR-MINUTO — achado, segue aberto para decisões humanas.**

- Corte literal, `app/docs/CORTES.md:480`: “'Nao' cobre os minutos da trilha (antes/depois), nao o dia inteiro; dia que ganhou minutos novos acima do limite_decisao volta a chamar o DP na Gestao de HE. Lei nova: precisa de corte, so de tela, dinheiro igual (zero).”
- A ciência guarda o total `minutos_na_decisao`, com uma linha por colaborador/dia. A trilha registra os totais anterior e posterior, sem discriminar pontas. `app/ponto/models.py:1352-1369,1409`, `app/ponto/portas/he.py:61-99`.
- Mesmo estado é tratado como operação idempotente independentemente dos minutos novos. A Gestão lê a decisão vigente e não compara o total da ciência com o atual. `app/ponto/portas/he.py:215-228`, `app/ponto/services/gestao_he.py:93-108,302-311`.
- A classe equivalente da recusa automática foi curada pela O273. A porta protege explicitamente a ciência humana dessa revogação. `app/docs/BACKLOG.md:1759`, `app/docs/RELATO.md:5672`, `app/ponto/portas/he.py:520-541`.

**Medição proposta**

Usar `DecisaoHE.objects.vigentes().filter(colaborador__empresa=e, data__range=(ini,fim), estado=DecisaoHE.NAO, origem=DecisaoHE.ORIGEM_ADMIN).values_list('colaborador_id','data','minutos_na_decisao')`. Cruzar por colaborador/dia com `L.ler(e,mes,ano)` e chamar `acima_do_limite(minutos_da_foto-minutos_na_decisao,e.limite_decisao_he_min)`. Contar dias e colaboradores distintos, além de competências sem retrato. Campos em `app/ponto/models.py:1352-1367`, `app/colaboradores/models.py:82,321`. Fonte dos minutos e filtro de retrato em `app/ponto/services/he_pendente_lavrado.py:60-73,98-118,261-265,313-320`. Usar a janela real da competência, `app/ponto/janelas.py:66-75`. A medida exata dos sentidos antigos, das substituições de minutos sem aumento líquido e os números de produção ficam [nao verificado].

**Cura mínima**

Alterar a projeção de ciência da Gestão, preservando a decisão registrada e o predicado financeiro. Fazer a mesma leitura dos minutos novos na Gestão, Central e crachá do espelho. Permitir que o novo “Não” atualize a foto e a trilha uma única vez. Os pontos são `app/ponto/services/gestao_he.py:69-130,302-311,426-435,492-494`, `app/ponto/services/espelho.py:958-968`, `app/ponto/services/he_pendente_lavrado.py:98-118,230-233`, `app/ponto/portas/he.py:61-99,215-228,285`, `app/ponto/views.py:538-542,599-620`. Testes da classe em `app/ponto/tests/test_tela_gestao_he_forma_b.py:179`, `app/ponto/tests/test_he_revogada_na_porta.py:106`.

Uma migração seria necessária se a lei exigir guardar a cobertura discriminada por ponta ou intervalo no histórico, cuja estrutura atual contém apenas o total (`app/ponto/models.py:1356-1358`).

Casos pela regra proposta, limite 15: ciência 20→20 ou 20→35 permanece, 20→36 reabre, duas pontas novas de 8 passam juntas, limite zero reabre com um minuto. Segunda ciência atualiza a foto e gera uma trilha, repetição idêntica gera zero. Provar dinheiro zero em todas as rubricas inclusive feriado, pela relevância financeira de `estado='nao'` em `app/ponto/motor_calculo_v2.py:1585-1590,1651-1654`. Instrumento de DIFF `app/ponto/services/diff_frota.py:45`.

**Perguntas de lei pendentes de confirmação**

1. Substituir minutos recusados de uma ponta por outra, sem aumento líquido, configura minutos novos? Qual tratamento honesto para histórico sem fotografia discriminada?
2. O novo pedido de decisão também retém o colaborador pelo corte de 17/12? A ordem original é só tela, enquanto a emenda à L-097 retém HE pendente no TXT. `app/docs/CORTES.md:480,733`, `app/docs/LEIS.md:117`, `app/folha/export.py:1135-1150`.
3. Se o DP optar por autorizar apenas os minutos novos, é necessária regra de dinheiro. Hoje a autorização cobre o dia integral, e o lote recusa sobrescrever o “Não” administrativo. `app/ponto/motor_calculo_v2.py:1930-1935`, `app/ponto/portas/he.py:637-642`.

Leis aplicáveis L-001, L-002, L-003, L-006, L-007, L-095, L-097, L-099, L-110 e L-123 (`app/docs/LEIS.md:59-65,115,117,124,138,146`). Padrões existentes escritor/juiz único e projeção reconstruível (`app/docs/GLOSSARIO.md:12,24`).

## 19/12 18:02 · sessao 547d24becdd3 · A4-PUSH-E-BOTAO-DA-ESPERA · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code comprova REDs, mutantes e suite | onde: app/ponto/services/ausencia.py:986

Construção entregue nos cinco arquivos solicitados. `py_compile` retornou rc=0.

- [Diff completo](</tmp/tmp.O4qQJhCq0U/A4-PUSH-E-BOTAO-DA-ESPERA.diff>) [nao verificado]
- [r.md com D1–D7, censo de leitores, referências e três mutantes aplicáveis](</tmp/tmp.O4qQJhCq0U/r.md>)

Os três mutantes passaram pelo `git apply --check`. A morte dos mutantes, os REDs e a suite permanecem **[nao verificado]**, conforme o rito solicitado. [nao verificado]

## 19/12 18:00 · sessao 34ba68e7ed2d · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: achado | proximo: medir a classe e preparar RED da porta humana | onde: app/ponto/services/veredito_celula.py:400

## 1. JÁ FAZ?

**Não.** A cura aprovada em 30/10 continua faltando em dois pontos.

- **Oferta:** `resolver_dia_oferecido` aceita os status `falta`, `irregular`, `aberto` e `sem_certidao`. `folga_trabalhada` está ausente. Uma folga sem lavra ou com turno aberto pode oferecer o botão pelas condições atuais. `app/colaboradores/services/calendario.py:93-104` · `app/ponto/status_dia.py:157-163,290-305`.
- **Botão:** quando aparece, oferece «Trabalhou no horário da escala». `app/templates/ponto/partials/_veredito_dia.html:34-36,50`.
- **Recusa:** o tratador rejeita expressamente qualquer dia cuja grade seja diferente de `trabalho`:

  ```python
  if dd0.get('tipo_dia') != 'trabalho':
      return {'ok': False, ...}
  ```

  A mensagem é «a escala nao preve trabalho nesse dia (...) -- nada a materializar». `app/ponto/services/veredito_celula.py:399-401`.

| Outra porta | O que entrega hoje |
|---|---|
| Pauta DP | Encaminhamento humano. Marcar feita grava a conclusão da pauta. `app/templates/colaboradores/partials/_calendario_grade.html:160` · `app/pautas/services.py:256-275` |
| Gestão de HE | Decisão de autorização ou recusa de HE e recálculo. `app/ponto/portas/he.py:194-250` |
| Inverter tipo | Corrige uma batida por clique pelo escritor autorizado. É solução parcial disponível hoje. `app/ponto/views.py:3433-3442` |
| Declarar folga | Declara a folga e fecha o fio. `app/ponto/services/declarar_dia.py:179-210` |

A cura integral em um clique permanece ausente. `app/ponto/services/veredito_celula.py:400-401`.

## 2. Estado da classe e validade do aval

**O aval continua de pé, sujeito às guardas posteriores.**

- A obra permanece registrada na fila 2. `app/docs/BACKLOG.md:1159`.
- R1-FLIP-NAO-VIROU encerrou a medida dos casos de trabalho. A folga sem marco permaneceu com dono BATIDA. `app/docs/BACKLOG.md:1961`.
- RESOLVER-PASSA-NA-FRENTE pousou com a solução do fio e das perguntas abertas. A recusa de folga sobreviveu. `app/docs/BACKLOG.md:2183` · `app/ponto/services/veredito_celula.py:400`.
- Os cortes posteriores exigem motivo quando há pergunta aberta, encerramento sob trava e recusa de dia trancado. Permitem nova decisão humana após correção. `app/docs/CORTES.md:694,708,717`.
- O corte de 06/12 exige presença apurável e atribuição pelo dia do turno. `app/docs/CORTES.md:720`.
- Há registro de sondagem em 18/12. O resultado numérico está [nao verificado]. `app/docs/RELATO.md:11707,11710`.

A entrada em construção depende da medida e da ordem vigente da fila. `app/docs/CORTES.md:792`.

## 3. Censo das portas

| Elemento | Escritores e leitores |
|---|---|
| `flip_tipo` | Chamadores de produção: inversão manual, veredito do dia e comando automático existente. `app/ponto/views.py:3440` · `app/ponto/services/veredito_celula.py:484` · `app/ponto/management/commands/flip_automatico.py:55-85` |
| Tipo gravado e trilha | `flip_tipo` delega a escrita física a `anotar`. `flips_de` lê a auditoria e alimenta o calendário. `app/ponto/services/flip_batida.py:49-60,64-103` · `app/colaboradores/services/calendario.py:728,760-764` |
| `veredito_celula` | POST avulso e lote chegam ao mesmo despachante. `declarar_dia` também o chama para falta. `app/ponto/views.py:3512-3566` · `app/ponto/services/declarar_dia.py:213-219` |
| Veredito persistido | `fechar_o_fio_do_dia` encerra perguntas, chama `lavrar_veredito` e reconcilia chamados. Calendário e app leem a decisão. `app/ponto/services/veredito_celula.py:208-245` · `app/ponto/portas/celula.py:1705-1739` · `app/colaboradores/services/calendario.py:528-531` · `app/api/views.py:1397-1402` |
| `resolver_dia_oferecido` | Juiz TT11. Alimenta o campo do calendário, a consulta plural e a tarefa do dia, da qual o vigia lê a oferta. `app/core/juizes.py:762` · `app/colaboradores/services/calendario.py:186-218,221-267,897-904` · `app/chamados/services/tarefa_do_dia.py:758-774` |

**Travas, guardas e efeitos**

| Porta | Contrato atual |
|---|---|
| Flip | Atomic, trava colaborador → batida, relê a linha, recusa retratada e competência aprovada/exportada. Recomputação de turnos ±2 dias, com recálculo por evento. `app/ponto/services/flip_batida.py:10-61` · `app/ponto/janelas.py:87-104` · `app/ponto/registro_batida.py:267-277` |
| Veredito | Atomic, trava colaborador, consulta C20, exige motivo quando há pergunta aberta. Flips consultam também as demais datas atingidas. Recomputação ±1 dia, lavra e fechamento do fio. `app/ponto/services/veredito_celula.py:365-384,472-498,523-534` |
| Pós-veredito | Rejulga o trecho, reapura furos e adesão, preservando as decisões humanas. `app/ponto/views.py:3572-3576` · `app/colaboradores/services/pos_vinculo.py:56-103` |
| Oferta | Leitura pura. Passado, pergunta aberta ou último recurso, status D4 e ausência de recusa de precedência. A apresentação consulta a tranca do acervo. `app/colaboradores/services/calendario.py:96-104,142-165,178-183` |

**Achado de desenho:** competência entregue pelo K6, competência aprovada/exportada do fechamento individual e tranca C20 são guardas distintas. O ramo novo precisa verificá-las inclusive quando houver zero flips. A serialização da entrega exige trava da empresa antes da trava do colaborador. `app/ponto/services/veredito_celula.py:259-267,372-374` · `app/ponto/janelas.py:87-104` · `app/folha/export.py:599-618,668-706`.

## 4. Matriz pela regra, antes do código

| Caso | Resposta esperada | Fundamento |
|---|---|---|
| E,S,S,E | Dois flips, resulta E,S,E,S. Lavra `trabalhou`. | `app/docs/BACKLOG.md:1159` |
| E,S,E,S | Zero flips. Lavra e fecha o fio. | `app/docs/PROMPTS.md:1666` |
| Ímpar | Recusa explicada, zero alteração. | `app/docs/PROMPTS.md:1666` |
| Dia de trabalho | Comportamento atual. | `app/docs/BACKLOG.md:1159` |
| Competência exportada | Recusa integral, inclusive se os tipos estiverem certos. | `app/ponto/janelas.py:87-104` · `app/docs/CORTES.md:717` |
| Retratada no meio | Excluir da apuração antes de contar e ordenar. Preservar o registro retratado. | `app/docs/LEIS.md:76` |
| Virada da meia-noite | Considerar as batidas atribuídas à mesma jornada pelo T1. | `app/ponto/turnos.py:3027-3054` · `app/docs/LEIS.md:119` |
| Seis ou mais batidas | Número par admite alternância E,S repetida. | `app/docs/PROMPTS.md:1666` |
| Batidas intocáveis | Recusa se a correção exigir retipá-las. Grupo misto fica fora do alcance literal do aval. | `app/ponto/services/veredito_celula.py:20,420-421` · `app/docs/LEIS.md:110` |
| Dia já com veredito | Respeitar a decisão existente. Repetição idempotente e nova decisão mediante ato humano autorizado. | `app/ponto/portas/celula.py:1694-1717` · `app/docs/CORTES.md:694` |

## 5. Desenho mínimo

**Juízes novos = 0.** `app/docs/BACKLOG.md:1159`.

| Sítio | Mudança proposta |
|---|---|
| `app/colaboradores/services/calendario.py:93-104` | Ampliar o TT11 para folga efetiva com batidas. Consumir a faixa da precedência A2 já existente. |
| `app/colaboradores/services/calendario.py:214-217,848-862,897-904` | Alimentar a mesma oferta na tela e na consulta plural. Preservar a guarda de competência corrente sem pergunta. |
| `app/templates/ponto/partials/_veredito_dia.html:34-36,50` | Exibir «Trabalhou — as batidas valem na ordem em que foram feitas» para a folga. |
| `app/ponto/services/veredito_celula.py:365-384` | Para o ato novo, compor a trava de entrega, C20 e as guardas existentes antes das escritas. |
| `app/ponto/services/veredito_celula.py:399-402` | Inserir o tratamento de folga junto à recusa atual, reconhecendo folga efetiva pela A2 e pela grade. |
| `app/ponto/services/veredito_celula.py:480-498,514-534` | Reutilizar o escritor do flip, recomputação e fechamento do fio. Garantir célula para lavrar a decisão pela porta existente. |

O núcleo da mudança é ordenar as batidas apuráveis atribuídas pelo T1 por `(timestamp, pk)`, verificar paridade e intocáveis, e inverter exclusivamente os tipos divergentes, com esta chamada:

```python
flip_tipo(
    b,
    request=request,
    autor=autor,
    motivo='folga trabalhada: tipos pela ordem, decisao do admin',
    acao_log='veredito_flip',
)
```

`app/ponto/turnos.py:2992-3054,3158-3163` · `app/ponto/services/veredito_celula.py:480-484` · `app/docs/BACKLOG.md:1159`.

**Ponto obrigatório do RED:** qualquer flip recusado deve reverter o ato inteiro da folga. Hoje o laço admite erro parcial e o rollback só ocorre quando há erros sem ações. A repetição também deve provar ausência de novos flips e de duplicação da decisão. `app/ponto/services/veredito_celula.py:485-487,511-534` · `app/ponto/portas/celula.py:1710-1717`.

Ficam fora cron, motor, autorização de HE, retipagem por outro escritor, fallback de data e cura geral do POST sem oferta, que possui dívida própria. `app/docs/BACKLOG.md:1159,2184`.

## 6. Arquivos em comum

| Obra | Interseção |
|---|---|
| REABRIR-QUESTIONARIO-DESTRUTIVO | **0 arquivos** no desenho acima. Os sítios da outra obra estão em `app/chamados/services/acoes_disputa.py:106-121,241`, `app/chamados/views.py:1416`, `app/templates/chamados/partials/modal_fio.html:407`, `app/templates/chamados/detalhe_local.html:325`. |
| AVISO-ABONO-EM-DIA-TRABALHADO | **1 arquivo**, `app/ponto/services/veredito_celula.py:535-541`. Fatia 1 consta no ar, fatia 2 aberta. `app/docs/BACKLOG.md:2920-2921`. |

## 7. Consulta ORM — somente leitura e contagem

Universo: pessoas distintas e pares pessoa-dia com folga efetiva, número positivo e par de batidas apuráveis e tipos divergentes de E/S. Competências pelo corte de cada empresa. Os últimos 90 dias incluem hoje. A contagem inclui exportadas e intocáveis para medir a classe bruta.

Fontes da consulta: `app/ponto/janelas.py:22-69` · `app/ponto/turnos.py:2992-3054,3380-3383` · `app/ponto/precedencia.py:466-489` · `app/ponto/services/simular_dia.py:5-8`.

```python
from collections import defaultdict
from datetime import datetime, time, timedelta

from django.utils import timezone
from colaboradores.models import Colaborador
from ponto.janelas import janela_fechamento
from ponto.turnos import CargaDaJanela, batidas_apuraveis
from ponto.precedencia import fatos_do_periodo
from ponto.services.simular_dia import grade_dia

agora = timezone.now()
hoje = timezone.localdate(agora)
periodos = ('11/2026', '12/2026', '90d')

colabs = list(Colaborador.objects.filter(
    pk__in=batidas_apuraveis(None)
        .filter(timestamp__lte=agora).values('colaborador_id')
).select_related('empresa'))

janelas = {
    c.pk: dict(zip(periodos, (
        janela_fechamento(11, 2026, c.empresa),
        janela_fechamento(12, 2026, c.empresa),
        (hoje - timedelta(days=89), hoje),
    )))
    for c in colabs
}

pessoas = {p: set() for p in periodos}
dias = dict.fromkeys(periodos, 0)

if colabs:
    ini = min(a for j in janelas.values() for a, z in j.values())
    carga = CargaDaJanela(colabs, ini, hoje)

    for c in colabs:
        mapa = carga.dia_das_batidas(c, ate=agora)
        tipos = defaultdict(list)

        for b in batidas_apuraveis(c).filter(
            pk__in=mapa, timestamp__lte=agora
        ).order_by('timestamp', 'pk'):
            d = mapa[b.pk]
            if d is not None and ini <= d <= hoje:
                tipos[d].append(b.tipo)

        fatos = fatos_do_periodo(
            c, ini, hoje,
            celulas_geradoras=carga.celulas_de(c.pk, ini, hoje),
            diagnosticar=True,
        )

        for d, ts in tipos.items():
            if len(ts) % 2 or ts == ['E', 'S'] * (len(ts) // 2):
                continue
            if fatos[d].get('faixa') != 'folga':
                continue

            j0 = timezone.make_aware(datetime.combine(d, time.min))
            bs = list(batidas_apuraveis(c).filter(
                timestamp__gte=j0,
                timestamp__lt=j0 + timedelta(days=2),
                timestamp__lte=agora,
            ).order_by('timestamp', 'pk'))

            _, dd = grade_dia(c, bs, d, agora=agora)
            if dd.get('tipo_dia') != 'folga':
                continue

            for p, (a, z) in janelas[c.pk].items():
                if a <= d <= z:
                    pessoas[p].add(c.pk)
                    dias[p] += 1

for p in periodos:
    print(p, len(pessoas[p]), dias[p])
```

| Período | Pessoas | Dias |
|---|---:|---:|
| 11/2026 | [nao verificado] | [nao verificado] |
| 12/2026 | [nao verificado] | [nao verificado] |
| Últimos 90 dias | [nao verificado] | [nao verificado] |

## 8. Perguntas de lei

**0 no escopo literal aprovado.** Candidatas conferidas:

| Lei | Resposta aplicável |
|---|---|
| L-007, L-025 | Escritor único, trilha e exclusão das retratadas. `app/docs/LEIS.md:65,76` |
| L-073, L-085, L-132 | Bordas temporais, dia da jornada e troca de vínculo. `app/docs/LEIS.md:102,119,155` |
| L-081 | Cura mais restritiva diante das alternativas. `app/docs/LEIS.md:110` |
| L-087, L-115 | Desempate por marcos e alcance da regra posicional. O ato humano sem marco está expresso no aval de 30/10. `app/docs/LEIS.md:121,158` · `app/docs/PROMPTS.md:1483,1666` |
| L-090, L-092, L-113 | Competência e tratamento da exportada. Permanecem as guardas específicas das portas. `app/docs/LEIS.md:125,127,160-161` |
| L-097, L-099 | HE tem decisão própria. A correção da batida pertence ao admin. `app/docs/LEIS.md:117,124` |
| L-114 | Matriz pela regra e prova de idempotência. `app/docs/LEIS.md:159` |

**PRONTO ainda pendente:** col502, 10/10, chamado #35892, resolvido em um clique na sombra. `app/docs/BACKLOG.md:1159`. Resultado [nao verificado].

Leitura somente, nenhum arquivo criado ou alterado. A cópia não contém metadados Git acessíveis para confirmar o hash. Algumas janelas de leitura excederam as aproximadamente 120 linhas solicitadas. [nao verificado] quanto ao hash e à execução dos testes. [nao verificado]

## 19/12 17:57 · sessao f15461f8e7db · - · - · origem=Ronald (tmux)

**Item 7 — consulta ORM de leitura para contagem total.**

O período é a competência pelo corte da empresa, usando `janela_fechamento`; a competência não corresponde ao mês civil (`app/ponto/janelas.py:22-33,48-69`). O dia de cada batida vem de `CargaDaJanela.dia_das_batidas`, incluindo a atribuição pelo juiz de turno que atravessa a meia-noite (`app/ponto/turnos.py:3027-3054,3380-3383`). Batida viva tem `retratada_em IS NULL`, inclusive pendente de aprovação (`app/ponto/turnos.py:2992-2998,3014-3024`).

```python
from collections import defaultdict
from datetime import datetime, time, timedelta

from django.utils import timezone
from colaboradores.models import Colaborador
from ponto.janelas import janela_fechamento
from ponto.turnos import CargaDaJanela, batidas_apuraveis
from ponto.precedencia import fatos_do_periodo
from ponto.services.simular_dia import grade_dia

agora = timezone.now()
hoje = timezone.localdate(agora)
nomes = ('11/2026', '12/2026', '90d')
cs = list(Colaborador.objects.filter(
    pk__in=batidas_apuraveis(None)
    .filter(timestamp__lte=agora).values('colaborador_id')
).select_related('empresa'))

js = {
    c.pk: dict(zip(nomes, (
        janela_fechamento(11, 2026, c.empresa),
        janela_fechamento(12, 2026, c.empresa),
        (hoje - timedelta(days=89), hoje),
    ))) for c in cs
}

pessoas = {s: set() for s in nomes}
dias = dict.fromkeys(nomes, 0)

if cs:
    ini = min(a for j in js.values() for a, z in j.values())
    carga = CargaDaJanela(cs, ini, hoje)
    for c in cs:
        mapa = carga.dia_das_batidas(c, ate=agora)
        tipos = defaultdict(list)
        for b in batidas_apuraveis(c).filter(
            pk__in=mapa, timestamp__lte=agora
        ):
            d = mapa[b.pk]
            if d is not None and ini <= d <= hoje:
                tipos[d].append(b.tipo)

        fatos = fatos_do_periodo(
            c, ini, hoje,
            celulas_geradoras=carga.celulas_de(c.pk, ini, hoje),
            diagnosticar=True,
        )
        for d, ts in tipos.items():
            if not ts or len(ts) % 2 or ts == ['E', 'S'] * (len(ts) // 2):
                continue
            if fatos[d].get('faixa') != 'folga':
                continue
            j0 = timezone.make_aware(datetime.combine(d, time.min))
            bs = list(batidas_apuraveis(c).filter(
                timestamp__gte=j0,
                timestamp__lt=j0 + timedelta(days=2),
                timestamp__lte=agora,
            ))
            _, dd = grade_dia(c, bs, d, agora=agora)
            if dd.get('tipo_dia') != 'folga':
                continue
            for s, (a, z) in js[c.pk].items():
                if a <= d <= z:
                    pessoas[s].add(c.pk)
                    dias[s] += 1

for s in nomes:
    print(s, len(pessoas[s]), dias[s])
```

A consulta mede folga efetiva pela precedência A2, confirmada pela mesma grade do ramo `trabalhou` (`app/ponto/precedencia.py:415-431,466-489`, `app/ponto/services/simular_dia.py:5-8`, `app/ponto/services/veredito_celula.py:390-401`). Se a obra incluir feriado dispensado, a seleção da faixa deve incorporar `feriado`, que possui precedência própria (`app/ponto/precedencia.py:466-489`). `status_dia='folga_trabalhada'` sozinho incluiria outros fatos sem previsão (`app/ponto/status_dia.py:143-158`).

O universo contado inclui todas as batidas vivas, mesmo protegidas ou em competência exportada. As restrições para o ato são distintas (`app/ponto/services/veredito_celula.py:20,417-424`, `app/ponto/janelas.py:87-104`). Resultado numérico [nao verificado], consulta não executada.

## 19/12 17:55 · sessao a0fed11ec7ce · - · - · origem=Ronald (tmux)

Censo concluído e repassado ao agente principal.

- Três chamadores de `flip_tipo`: porta manual, `veredito_celula` e comando automático. Escritor, trava, guardas e rejulgamentos identificados. (`app/ponto/views.py:3434-3442`; `app/ponto/services/veredito_celula.py:480-498`; `app/ponto/management/commands/flip_automatico.py:52-85`)
- TT11 hoje exclui `folga_trabalhada`. O status de uma folga com batidas é determinado pela lavra, antes de verificar irregularidade. (`app/colaboradores/services/calendario.py:93-104`; `app/ponto/status_dia.py:157-163`)
- A cura exige verificar K6 mesmo quando todas as batidas já estão nos tipos certos. A trava da entrega precede a do colaborador. (`app/folha/export.py:599-618,668-706`)
- Deve aproveitar o mapa T1 e o universo apurável para selecionar as batidas, inclusive na virada da meia-noite. (`app/ponto/turnos.py:2992-3054`)
- A recusa de qualquer flip na folga deve impedir o fechamento parcial do ato. O ramo atual admite parcialidade quando existem ações bem-sucedidas. (`app/ponto/services/veredito_celula.py:485-487,511-528`)

Nenhum arquivo alterado.

## 19/12 17:55 · sessao 32a29894602e · - · - · origem=Ronald (tmux)

**Obra ainda aberta.** `app/docs/BACKLOG.md:1159` conserva o aval de 30/10. `app/docs/RELATO.md:11707,11710` registra a sondagem sem resultado numérico fornecido. A recusa continua em `app/ponto/services/veredito_celula.py:398-399`.

O aval continua aplicável à correção humana. O corte de 26/10 preserva o tipo gravado quando inexistem marcos, enquanto o de 30/10 autoriza expressamente a correção pelo admin (`app/docs/PROMPTS.md:1483,1666`). A R1-FLIP-NAO-VIROU foi encerrada como medida dos dias de trabalho (`app/docs/BACKLOG.md:1961`).

Cortes posteriores:

- Pergunta aberta exige motivo, trilha e encerramento pela porta existente. O supervisor pode corrigir e decidir novamente (`app/docs/CORTES.md:694,708,717`).
- Presença apurável e atribuição pelo dia do turno (`app/docs/CORTES.md:720`).
- A entrada efetiva na fila depende da medição de impacto, pelo corte REGISTRO-LIMPO (`app/docs/CORTES.md:792`).
- Exportada tem duas guardas distintas. O recálculo segue L-113 (`app/docs/LEIS.md:160-161`). O flip exige reabertura de competência aprovada/exportada (`app/ponto/janelas.py:87-104`) e o Resolver recusa dia trancado pelo C20 (`app/ponto/services/veredito_celula.py:374-375`).

**Perguntas de lei = 0**, dentro do escopo literal aprovado. Candidatas lidas em `app/docs/LEIS.md`:

- L-007:65, escritor e trilha.
- L-025:76, exclusão de retratadas.
- L-073:102, teto temporal.
- L-081:110, cura mais restritiva.
- L-097:117, decisão de HE própria.
- L-085:119, dia de início.
- L-087:121, marcos determinam papel quando existem.
- L-099:124, dado BATIDA tratado pelo admin.
- L-090:125, janela de competência.
- L-092:127 e L-113:160-161, efeito da exportação.
- L-132:155, jornada não atravessa troca de vínculo.
- L-115:158, saída posicional limitada ao caso de pausa fechada.
- L-114:159, matriz pela regra e idempotência.

Casos com intocáveis incompatíveis com a alternância devem receber recusa integral, preservando `ORIGENS_INTOCAVEIS` e `aprovada_por_id` (`app/ponto/services/veredito_celula.py:20,420`, L-081). A implementação precisa evitar o sucesso parcial hoje admitido pelo fluxo de erros (`app/ponto/services/veredito_celula.py:479-486,512-514`).

## 19/12 17:54 · sessao ef5cd65c11c4 · GRADE-FOLGA-GERADOR · leitura · origem=Code

RESUMO: achado | proximo: medir divergencia e aprovar alcance da fase; construir cura no gerador | onde: app/escala/models.py:1436

## 1. Como o gerador decide

`EscalaColaborador.eh_dia_trabalho_calculado` devolve `True` (trabalho), `False` (folga) ou `None` (indeterminado). Seu universo de FolgaDia é o próprio vínculo. `app/escala/models.py:1399-1438`

A decisão segue esta ordem:

- Mês sem foto e com âncora válida: aplica o ciclo 12x36 ou 24x48. `app/escala/models.py:1439-1445`
- Data presente na foto: folga. `app/escala/models.py:1459-1467`
- Fora da foto: aplica o template. Quando este devolve `None`, usa a paridade da foto mais próxima. `app/escala/models.py:1468-1514`
- Feriado aplicável pode transformar trabalho em folga. `app/escala/models.py:1515-1521`

O juiz tem outro universo. `folgas_lancadas_do_periodo` carrega todas as candidatas da **pessoa**, ordenadas por PK, em uma consulta. `folga_lancada_do_dia` escolhe a primeira válida. A manual vale independentemente do vínculo de origem. A de calendário exige o vínculo do dia. `app/ponto/precedencia.py:226-271`

### Divergência

| Entrada | Gerador | Juiz da folga |
|---|---|---|
| Manual no próprio vínculo | Folga | Aceita |
| Manual no vínculo velho, novo prevê trabalho | Trabalho | Aceita |
| Manual no vínculo velho, novo sem fase | `None` | Aceita |
| Manual no vínculo velho, novo já prevê folga | Folga pelo ciclo | Aceita a folga explícita |
| Calendário do velho, novo prevê trabalho | Trabalho | Rejeita |

Fundamento da tabela: `app/escala/models.py:1430-1521`; `app/ponto/precedencia.py:244-271`.

A divergência também chega à precedência, que pode declarar a faixa `folga` enquanto `era_dia_previsto=True` pela célula gravada. `app/ponto/precedencia.py:424-436,468-496`

### Todos os chamadores diretos de produção

| Arquivo:linha | Finalidade |
|---|---|
| `app/escala/models.py:1243` | Leitor quando falta resposta da célula |
| `app/ponto/portas/celula.py:341` | Regeneração formal |
| `app/ponto/portas/celula.py:1465` | Geração periódica |
| `app/ponto/precedencia.py:434` | Previsão sem resposta gravada |
| `app/escala/folgas.py:741` | Prévia do Plano de Folgas |
| `app/ponto/services/vigia_cadastro_futuro.py:85` | Vigia de divergência futura |
| `app/ponto/management/commands/censo_col900.py:115` | Censo de DNA |
| `app/ponto/management/commands/tripwire_celulas.py:27` | Comparação com cadastro |
| `app/colaboradores/management/commands/corrigir_escala_retroativa.py:120` | Simulação retroativa |

## 2. Estado da obra

**GRADE-FOLGA-GERADOR continua viva.** A linha atual do BACKLOG corresponde ao anexo. A consulta própria permanece na ALLOWLIST e sua retirada exige a cura simultânea. `app/docs/BACKLOG.md:1128`; `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:160-162,177-181`

GRADE-FOLGA-JUIZ consta como pousada em `6f583cbc2`. `app/docs/BACKLOG.md:986`; `app/docs/RELATO-ARQUIVO.md:55015-55017`

O que pousou: [nao verificado]

- Juiz, carregador, registro da autoridade e catraca. `app/ponto/precedencia.py:226-271`; `app/core/juizes.py:208-212`
- Grade, precedência, declaração do dia e rejulgamento consultam a mesma autoridade. `app/escala/utils.py:1228-1250`; `app/ponto/precedencia.py:424,595`; `app/ponto/services/declarar_dia.py:69-75`; `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:51-65`
- Guarda de fechamento pela premissa regularizada. `app/chamados/models.py:810-858`
- Vigia de fase destinado à obra FASE-CONFLITANTE-VINCULO-DO-DIA. Publicação de `eh_trabalho` destinada à E4-CALENDARIO. C5 fechada sem intervenção. `app/docs/BACKLOG.md:986-987,1011,1127`

O corte vinculante é GRADE-FOLGA-JUIZ de 31/10, que atribui a folga manual à pessoa e a de calendário ao vínculo. `app/docs/CORTES.md:567`

## 3. Censo fechado de FolgaDia

### Escritores diretos

| Escritor | Vínculo gravado |
|---|---|
| `_gerar_foto_folgas_no_ato` | EC recebido. Materializa calendário, preservando manuais. `app/escala/folgas.py:179-235` |
| `lancar_folga` | EC recebido. Cria manual após veto de precedência. `app/escala/folgas.py:318-362` |
| `_foto_do_dia` | EC recebido. Cria, altera, converte em manual ou exclui. Usado por `alterar_folga` e pelo lote. `app/escala/folgas.py:364-385,422-472` |
| `reparentar_folga` | EC escolhido pelo juiz do vínculo, se a origem deixou de cobrir o dia e o destino está desocupado. `app/escala/folgas.py:520-576` |

Entradas desses escritores:

- Plano de Folgas: vínculo informado e cobertura da data. `app/escala/views_plano_folgas.py:146-175,209-250`
- Declaração e aceite: vínculo do dia. `app/ponto/services/declarar_dia.py:56-58,179-194`; `app/chamados/services/validacao.py:541-596`
- Cadastro, edição e materialização de calendário. `app/colaboradores/services/vinculo.py:180-195,313-329,478-499`; `app/escala/folgas.py:620-690`; `app/escala/management/commands/lavrar_foto_folgas.py:170`
- Signal de vigência e comando de reparentamento. `app/escala/signals.py:185-207`; `app/escala/management/commands/reparentar_folgas.py:19-37`

### Leitores diretos

| Família | Sítios |
|---|---|
| Cálculo e defeito mensal | `app/escala/models.py:1396,1436,1460,1506-1511` |
| Carga de foto | `app/escala/alimentacao.py:83-107` |
| Plano e prévia | `app/escala/views_plano_folgas.py:76-99`; `app/escala/folgas.py:713-775` |
| Reconciliação de calendário e insumos dos escritores | `app/escala/folgas.py:94-122,194-213,348-381,546-585` |
| Vigia, diagnóstico e relatório de limbo | `app/escala/services/fase_conflitante.py:65-86`; `app/ponto/services/diagnostico_escala.py:89-104`; `app/relatorios/furos.py:78-108` |
| Juiz | `app/ponto/precedencia.py:226-271` |
| Auditor C5, ainda com regra própria | `app/chamados/management/commands/auditar_invariantes_chamados.py:1547-1586` |

Os consumidores indiretos incluem grade, calendário, API, painel, espelho e leitores da célula. `app/escala/utils.py:1240-1249,1554-1565`; `app/colaboradores/services/calendario.py:633-652`; `app/api/views.py:1525`; `app/core/services/painel_op.py:118`; `app/ponto/services/espelho.py:1103`

### Ciclo de vida do vínculo

- **Troca e correção por `save()`:** o signal tenta reparentar a manual. A migração pode conservar a foto antiga se o destino estiver ocupado ou indefinido. `app/colaboradores/services/vinculo.py:230-329,1002-1019`; `app/escala/signals.py:185-207`; `app/escala/folgas.py:546-575`
- **Encerramento individual:** alteração de datas por `save()` aciona o signal. `app/colaboradores/services/vinculo.py:854-881`
- **Fechamento em lote e reabertura por `update()`:** regeneram futuras, sem acionar o signal de reparentamento. Reativação exclusiva de `ativa` também escapa dele. `app/colaboradores/services/vinculo.py:669-694,758-781`; `app/escala/signals.py:196-204`
- **Exclusão:** CASCADE elimina as FolgaDia do vínculo. Exclusão do calendário usa SET_NULL, deixando a foto com a proveniência que o juiz interpreta como manual. `app/escala/models.py:1740-1763`; `app/ponto/precedencia.py:269-271`

Logo, a migração física da foto é insuficiente como garantia de respeito à folga pessoal. `app/escala/folgas.py:546-560`; `app/escala/models.py:1436-1438`

## 4. Matriz pela regra

| Caso | Resposta esperada pela lei, anterior ao código | Código atual |
|---|---|---|
| Manual do velho em dia do novo | Folga. `app/docs/CORTES.md:567` | Gerador pode produzir trabalho ou `None`. `app/escala/models.py:1430-1521` |
| Folga e contrafolga em vínculos diferentes | Decisão humana expressa mais recente prevalece. `app/docs/CORTES.md:718` | FolgaDia registra presença de folga. Retirada exclui a linha do EC informado. A precedência ainda aceita a manual sobrevivente. `app/escala/folgas.py:364-385`; `app/ponto/precedencia.py:424,468` |
| Template × manual | Manual complementa o ciclo. Calendário pertence ao vínculo. `app/docs/LEIS.md:74`; `app/docs/CORTES.md:567` | Correto para a foto própria. Falha para manual de outro vínculo. `app/escala/models.py:1430-1471` |
| Competência exportada | Correção deliberada pela porta, preservando TXT anterior, trilha e guardas explícitas. `app/docs/LEIS.md:127,160-161`; `app/docs/CORTES.md:716,718` | Regeneração ordinária tem guarda. O fato novo motivado segue a exceção formal. `app/ponto/portas/celula.py:243-251,336-340` |
| Célula editada por humano | Preservar na geração automática. Novo ato humano confirmado pode corrigir. `app/docs/LEIS.md:71`; `app/docs/CORTES.md:718` | Gerador pula editada. `app/ponto/portas/celula.py:349,1474-1475` |
| Dois vínculos no mesmo dia | Juiz escolhe o vínculo do dia. Folga manual da pessoa continua válida. `app/docs/CORTES.md:490,493,567` | Juíza usa carimbo dentro da vigência ou desempata pela vigência. A geração de célula ausente ainda itera ECs, podendo criar pelo primeiro ativo elegível. `app/escala/alimentacao.py:281-298`; `app/ponto/portas/celula.py:1460-1473` |

## 5. Desenho mínimo

**Proposta de desenho, sujeita à pergunta de fase do item 8.**

O ponto da intervenção é `app/escala/models.py:1436-1438`:

```python
_tem_foto_mes = FolgaDia.objects.filter(
    escala_colaborador=self,
    data__year=data.year, data__month=data.month).exists()
```

E a segunda decisão própria em `app/escala/models.py:1459-1460`:

```python
_na_foto = (data in _datas_folga if _datas_folga is not None
            else FolgaDia.objects.filter(
                escala_colaborador=self, data=data).exists())
```

Introduzir alimentação `folgas_lancadas` por pessoa na assinatura de `app/escala/models.py:1399`, consultando antes da aritmética:

```python
from ponto.precedencia import (
    folga_lancada_do_dia, folgas_lancadas_do_periodo,
)

if folgas_lancadas is None:
    folgas_lancadas = folgas_lancadas_do_periodo(
        self.colaborador_id, data, data,
    )
if folga_lancada_do_dia(folgas_lancadas.get(data), self):
    return False
```

A autoridade reutilizada está em `app/ponto/precedencia.py:226-271`.

Completar o desenho:

- Transferir as consultas de foto própria e referência de fase para a alimentação existente, preservando suas janelas e a referência mais próxima, inclusive entre meses. `app/escala/alimentacao.py:83-107`; `app/escala/models.py:1501-1514`
- Alimentar os laços do gerador, regenerador e vigia por pessoa e período. Reaproveitar a carga da precedência. `app/ponto/portas/celula.py:341,1465`; `app/ponto/services/vigia_cadastro_futuro.py:85`; `app/ponto/precedencia.py:353,434`
- Projetar também as candidatas na prévia do Plano, incluindo acréscimos e retiradas simulados. Hoje `posteriores` representa uma hipótese ainda em memória. `app/escala/folgas.py:725-741`
- Retirar a entrada do gerador na ALLOWLIST quando desaparecerem seus filtros diretos. `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:160-181`

**Import circular.** O import local é viável pela estrutura atual. A precedência importa FolgaDia localmente e seu juiz é puro, sem chamada de volta ao gerador. `app/ponto/precedencia.py:41-43,236,244-271`. Import executado [nao verificado].

**Custo.** Atualmente há uma consulta de existência mensal, outra de presença na data e até duas de referência de fase por dia. Com a alimentação proposta, uma consulta de candidatas por pessoa/período e uma carga de fase por lote, com zero consultas FolgaDia dentro do laço diário. `app/escala/models.py:1436-1438,1459-1460,1506-1511`; `app/ponto/precedencia.py:226-251`; `app/escala/alimentacao.py:83-107`

**Passivo.** A mudança de cálculo atua nas próximas gerações ou regenerações. O cron pula células futuras existentes. Uma regeneração formal modifica `trabalha`, DNA e trilha. `app/ponto/portas/celula.py:349-365,1487-1491`. A medida do passivo futuro deve usar `alcance_celulas_geradas`, sem apply. `app/ponto/services/cadastro_futuro.py:8-34`; `app/docs/BACKLOG.md:1128`

## 6. Arquivos comuns com obras em voo

| Obra | Interseção documentada |
|---|---|
| INTERVALO-PRE-ASSINALADO-CONTRATO | `app/ponto/portas/celula.py` e `app/escala/models.py`. Interseção histórica registrada. F18 em curso. `app/docs/RELATO.md:10925,4012-4013`; `app/docs/BACKLOG.md:2923` |
| DIA-DA-BATIDA-JUIZ-UNICO | Recebeu MOTOR-LE-O-TURNO como fatia. Deve respeitar a separação de arquivos da INTERVALO. `app/docs/BACKLOG.md:1929,2553` |
| O10-D-PERMUTA-RECIPROCA | Porta de célula publicada, fatia de tela aberta. `app/docs/BACKLOG.md:2805` |

O317, FOLHA-ONLINE, PREVISTO-ZERADO e LASTRO constam encerradas ou pousadas. `app/docs/BACKLOG.md:1813,2633,1536,2269`

A lista exata dos arquivos modificados pelas cópias em voo, inclusive eventual interseção atual em `app/ponto/precedencia.py`, está [nao verificado].

## 7. Consulta exata de contagem

Usa a competência de cada empresa, pelo corte cadastrado, e o futuro estrito já gerado. `app/ponto/janelas.py:25-69`; `app/ponto/services/cadastro_futuro.py:8-34`

Mede a divergência no mesmo vínculo escolhido pelo juiz, usando o gerador real e o juiz real. Conta separadamente a perda do fato explícito, a mudança de `trabalha` pela intervenção pontual e a célula gravada divergente. `app/escala/alimentacao.py:345-370`; `app/escala/models.py:1399-1521`; `app/ponto/precedencia.py:226-271`

Código para Django shell, no contexto do banco/schema que se deseja medir. A transação somente leitura segue o padrão existente em `app/chamados/management/commands/medir_passivo_slot_celula.py:184`. Execução e resultados [nao verificado].

```python
from collections import defaultdict
from datetime import date
from django.db import connection, transaction
from colaboradores.models import Empresa
from escala.models import FolgaDia
from escala.alimentacao import (
    celulas_do_periodo, vinculos_dos_dias,
    vinculo_cobre_a_data,
)
from ponto.janelas import janela_fechamento
from ponto.precedencia import (
    folgas_lancadas_do_periodo, folga_lancada_do_dia,
)
from ponto.services.cadastro_futuro import alcance_celulas_geradas

HOJE = date(2026, 12, 19)

def pares_folga(qs):
    return set(qs.order_by().values_list(
        "escala_colaborador__colaborador_id", "data"
    ).distinct())

def pares_competencia(mes, ano):
    pares = set()
    for empresa in Empresa.objects.all():
        ini, fim = janela_fechamento(mes, ano, empresa)
        pares.update(pares_folga(FolgaDia.objects.filter(
            escala_colaborador__colaborador__empresa=empresa,
            data__range=(ini, fim),
        )))
    return pares

def medir(pares):
    r = {k: set() for k in (
        "fato_perdido",
        "mudaria_trabalha",
        "gravada_contra_folga",
        "passivo_do_delta",
        "editada_trabalho",
        "sem_vinculo_comparavel",
    )}
    donos = vinculos_dos_dias(pares)
    grupos = defaultdict(set)
    for cid, d in pares:
        grupos[cid].add(d)

    for cid, dias in grupos.items():
        ini, fim = min(dias), max(dias)
        foto = folgas_lancadas_do_periodo(cid, ini, fim)
        celulas = celulas_do_periodo([cid], ini, fim)

        for d in dias:
            par = (cid, d)
            ec = donos[par]
            candidatas = foto.get(d, [])
            if folga_lancada_do_dia(candidatas, ec) is None:
                continue

            cel = celulas.get(par)
            gravada = (
                cel is not None and cel.origem == "gerada"
                and cel.trabalha is not False
            )
            if gravada:
                r["gravada_contra_folga"].add(par)
            if (cel is not None and cel.origem == "editada"
                    and cel.trabalha is True):
                r["editada_trabalho"].add(par)

            if ec is None or not vinculo_cobre_a_data(ec, d):
                r["sem_vinculo_comparavel"].add(par)
                continue

            if not any(f.escala_colaborador_id == ec.pk
                       for f in candidatas):
                r["fato_perdido"].add(par)

            if ec.eh_dia_trabalho_calculado(d) is not False:
                r["mudaria_trabalha"].add(par)
                if gravada:
                    r["passivo_do_delta"].add(par)

    return {
        k: {"pessoas": len({cid for cid, d in v}), "dias": len(v)}
        for k, v in r.items()
    }

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )

    for mes in (11, 12):
        print(mes, 2026, medir(pares_competencia(mes, 2026)))

    gravadas = set(
        alcance_celulas_geradas(hoje=HOJE).order_by()
        .values_list("colaborador_id", "data")
    )
    candidatas = pares_folga(FolgaDia.objects.filter(data__gt=HOJE))
    print("futuro_gravado", medir(gravadas & candidatas))
```

O contador principal é `mudaria_trabalha`. `passivo_do_delta` mede as células geradas já gravadas atingidas pela mesma cura pontual. A extrapolação de fase exigiria outro contrafactual. `app/escala/models.py:1459-1514`; `app/ponto/precedencia.py:244-271`

## 8. Perguntas de lei remanescentes

**Duas perguntas, sendo a segunda condicional.**

**1. A folga manual de outro vínculo vale também como referência de fase dos demais dias do novo 12x36/24x48?**

| Candidata lida | Limite da resposta |
|---|---|
| L-022, `app/docs/LEIS.md:73` | Define paridade da foto, sem tratar sua transferência entre vínculos. |
| L-023, `app/docs/LEIS.md:74` | Define complementação do ciclo, sem definir proveniência da referência de fase. |
| `app/docs/CORTES.md:490,493,567` | Decide vínculo do dia e validade da folga naquela data. |
| `app/docs/CORTES.md:660,716,718` | Decide correção pontual e precedência entre atos humanos. |

A escolha entre correção pontual e transferência de fase pode alterar dias vizinhos. [nao verificado]

**2. Retirar folga no vínculo novo revoga a folga manual que continua materializada no velho?**

- `app/docs/CORTES.md:567` estabelece que a manual sobrevive à troca.
- `app/docs/CORTES.md:716,718` responde a correção expressa do dia e à decisão humana mais recente, deixando aberta a semântica de uma mera retirada em outro vínculo.
- L-007 e L-020 estabelecem trilha e soberania da célula, sem definir qual foto deve ser excluída. `app/docs/LEIS.md:65,71`

Se contrafolga significa ato humano explícito de trabalho, o corte de dezembro já responde: prevalece a decisão humana mais recente. `app/docs/CORTES.md:718`

**Produção:** o anexo confirma a origem da obra. Quantidade de pessoas, dias, valor financeiro e extensão do passivo atual [nao verificado].

## 19/12 17:53 · sessao 36ce93497e1e · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir alcance das cinco classes e corrigir as portas de escrita primeiro | onde: app/ponto/views.py:3631

As cinco linhas ainda têm fundamento no código da cópia. O alcance atual em produção está [nao verificado]. As consultas abaixo são propostas de leitura, sem execução.

## 1. [nome] — VIEW-EMPRESAS-VISIVEIS

**1. Já faz? Defeito confirmado, com alcance maior que o registro original.**

`feriado_vira_trabalho_view` verifica a permissão `editar_escalas`, mas carrega diretamente o colaborador pelo identificador recebido.

```python
colab = get_object_or_404(Colaborador, pk=form.cleaned_data['colab'])
```

Confere a oferta do calendário e chama `editar_dia`, que efetivamente altera a célula. Falta conferir o alcance do usuário e a visibilidade da empresa. (`app/ponto/views.py:3624-3650`, `app/ponto/portas/celula.py:701-788`)

Há duas restrições distintas.

- `empresas_visiveis()` seleciona empresas ativas e exclui o prefixo de CNPJ `11222333`, usado para diagnóstico. A função é global. (`app/colaboradores/queries.py:78-87`)
- Existe restrição por usuário em `get_colaboradores_visiveis(user)`. Supervisores têm alcance pelas empresas dos setores associados aos seus grupos. Outros perfis têm alcance por posto, pelo próprio colaborador ou acesso amplo. (`app/colaboradores/mixins.py:200-265`, `app/colaboradores/models.py:595-624`)

`tem_acao` verifica a permissão funcional. A supervisão recebe `editar_escalas` na configuração padrão. Portanto, um supervisor pode alcançar pela porta direta um colaborador fora de seu setor. As permissões efetivamente concedidas em produção estão [nao verificado]. (`app/colaboradores/mixins.py:322-362`)

**Censo das portas irmãs encontradas**

| Porta | Situação | Prova |
|---|---|---|
| Feriado vira trabalho | Escrita, colaborador por PK direto | `app/ponto/views.py:3624-3650` |
| Resolver dia | Escrita, colaborador por PK direto | `app/ponto/views.py:3512-3566` |
| Regularizar | Formulário e escrita, colaborador por PK direto | `app/colaboradores/views.py:3119-3156` |
| Calendário | Leitura direta | `app/colaboradores/views.py:2082-2117` |
| Drawer diagnóstico | Já restringe por usuário, falta empresa visível | `app/colaboradores/views.py:3104-3114` |
| Painéis de fechamento e vínculo | Leitura direta | `app/ponto/views.py:987-1027`, `app/colaboradores/views.py:269-275` |
| Detalhe geográfico e atos sobre batida | Leitura e escrita por PK direto | `app/ponto/views.py:3420-3468` |
| Par Relâmpago | Já exige os dois recortes | `app/ponto/services/par_relampago_na_lista.py:382-409` |

O retrato da folha apresenta também seleção explícita de empresa por PK fora de `empresas_visiveis()`. (`app/folha/views_retrato.py:149-166`)

Censo integral de todas as portas do sistema [nao verificado].

**2. Quanto afeta?**

Consulta para contar pessoas e células potencialmente acessíveis fora do alcance de um usuário `u` com `editar_escalas`.

```python
from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from colaboradores.mixins import get_colaboradores_visiveis
from escala.models import CelulaDia

permitidos = get_colaboradores_visiveis(u).filter(
    empresa__in=empresas_visiveis()
)
fora = Colaborador.objects.exclude(pk__in=permitidos.values("pk"))
dias = CelulaDia.objects.filter(colaborador__in=fora, trabalha=False)

print(fora.count(),
      dias.values("colaborador_id").distinct().count(),
      dias.count())
```

Esse é um teto de exposição para a porta de feriado. A elegibilidade efetiva ainda depende da oferta do calendário e das guardas do escritor. (`app/ponto/views.py:3640-3650`, `app/escala/models.py:1839-1849`)

Para contar alterações registradas nessa porta sobre colaboradores atualmente fora do alcance de `u`

```python
from core.models import LogAuditoria

atos = LogAuditoria.objects.filter(
    usuario=u,
    acao="editar_dia",
    modelo="CelulaDia",
    valor_depois__motivo__startswith="feriado vira dia de trabalho: ",
    valor_antes__trabalha=False,
    valor_depois__trabalha=True,
)
afetados = CelulaDia.objects.filter(
    colaborador__in=fora, pk__in=atos.values("objeto_id")
)

print(afetados.values("colaborador_id").distinct().count(),
      afetados.values("colaborador_id", "data").distinct().count())
```

Fontes do registro e seus campos. (`app/ponto/portas/celula.py:761-769`, `app/core/models.py:295-307`)

Alcance histórico do usuário no instante da edição e acessos de leitura já realizados [nao verificado].

**3. Cabe na origem?** Sim, pela validação do alvo na entrada de cada porta. A correção pode reaproveitar os dois querysets existentes. (`app/colaboradores/mixins.py:200-265`, `app/colaboradores/queries.py:78-87`)

**4. Classe já curada ou em outra obra?**

- [nome] permanece registrada. `app/docs/BACKLOG.md:2209`.
- `UI-EMPRESA-OCULTA-POR-PK` e `ESCOPO-POR-BASE` são trabalhos relacionados. `app/docs/BACKLOG.md:2654,2915`, `app/docs/RELATO.md:9693,8783-8784`.
- Há molde funcional na porta Par Relâmpago. `app/ponto/services/par_relampago_na_lista.py:382-409`.
- Leis pertinentes em `app/docs/LEIS.md:60,65,69`. Absorção integral da [nome] em `CORTES.md` [nao verificado].

**5. Desenho mínimo de obra**

Centralizar a seleção do colaborador autorizado em `colaboradores/mixins.py` e aplicá-la nas portas identificadas de `ponto/views.py` e `colaboradores/views.py`. As views leem o queryset autorizado. O escritor `editar_dia` continua responsável pela célula e sua auditoria. (`app/colaboradores/mixins.py:200-265`, `app/ponto/portas/celula.py:701-788`)

**RED proposto:** supervisor da empresa A forja o PK de colaborador da empresa B. Repetir com empresa de diagnóstico e empresa inativa. A porta deve recusar antes de carregar ou alterar o dia. O colaborador autorizado continua passando.

## 2. MESA-BOTOES-CEGOS-SEM-TRATADOR

**1. Já faz? Defeito confirmado nos dois botões.**

| Botão | POST emitido | Destino e resultado |
|---|---|---|
| Aplicar correção sugerida | `acao=confirmar_correcao_pergunta`, `chamado_id`, `pergunta_id` | `modal_fio.html:191-197` |
| Apagar | `acao=apagar_pergunta_cega`, `chamado_id`, `pergunta_id` | `modal_fio.html:198-204` |

Caminho comum, seguindo o POST efetivamente emitido pelos formulários.

1. `app/chamados/urls.py:42` encaminha à view `modal_fio_colaborador`.
2. `app/chamados/views.py:903-915` valida gestor, carrega colaborador e marca followups lidos.
3. `app/chamados/views.py:986-989` encaminha para `processar_post_fio`.
4. `app/chamados/services/fio.py:760-763` recebe os campos. Os tratadores das linhas 769-819 não reconhecem as duas ações.
5. O ramo de resposta rápida exige `conteudo`, ausente nos formulários. `app/chamados/services/fio.py:981-982`.
6. Ambos chegam ao retorno **“Nada a fazer.”** `app/chamados/services/fio.py:1019`.

O teste de correção manipula diretamente o modelo. O contrato da rota B verifica a presença dos botões no HTML. Essas provas deixam o POST descoberto. (`app/chamados/tests/test_corrigir_pergunta_cega.py:54-74`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:194-214`)

**2. Quanto afeta?**

O anexo registra o chamado 36687. Quantidade atual de perguntas, pessoas, dias e cliques frustrados [nao verificado].

Consulta usando os leitores da própria mesa, para um gestor `u`.

```python
from django.db.models import Q
from chamados.models import ChamadoColaborador as C
from chamados.models import PerguntaDisputa as P, DecisaoPergunta as D
from chamados.services.fio import (
    carga_dos_cartoes_do_fio,
    disputa_do_cabecalho_no_fio,
    disputa_fechada_da_reabertura_admin,
)
from chamados.juizes import pergunta_respondida
from chamados.templatetags.chamados_extras import pergunta_cega
from chamados.utils import pode_agir_chamado
from chamados.views import _is_gestor

ids = set()
if _is_gestor(u):
    pessoas = P.objects.filter(
        motivo__in=("saida_sem_entrada", "orfao_14h")
    ).order_by().values_list("disputa__colaborador_id", flat=True).distinct()

    for cid in pessoas:
        cs = list(C.objects.filter(colaborador_id=cid))
        eleitas, por_ch, proprias, disputas, _ = carga_dos_cartoes_do_fio(
            cid, [c.pk for c in cs], com_fechadas=True
        )
        for c in cs:
            ps = por_ch.get(c.pk, ())
            d = disputa_do_cabecalho_no_fio(
                c.pk, ps, eleitas, disputas,
                disputa_fechada_da_reabertura_admin(proprias.get(c.pk, ()))
            )
            if d and pode_agir_chamado(u, c):
                ids.update(p.pk for p in ps
                           if pergunta_cega(p)
                           and not pergunta_respondida(D.composta(p)))

q = P.objects.filter(pk__in=ids)
print(q.count(),
      q.order_by().values("disputa__colaborador_id").distinct().count(),
      q.filter(conversa=False, data_evento__isnull=False).order_by()
       .values("disputa__colaborador_id", "data_evento").distinct().count(),
      q.filter(Q(conversa=True) | Q(data_evento__isnull=True)).count())
```

Retorna perguntas expostas, pessoas, pessoa-dia e perguntas sem dia factual identificável. (`app/chamados/services/fio.py:298-359,448-473`, `app/chamados/models.py:3015-3038,5150-5163`, `app/chamados/juizes.py:346-350,1745-1754`, `app/templates/chamados/partials/modal_fio.html:188-204`)

**3. Cabe na origem?** Parcialmente. A emissão atual procura derivar a data e recusa nascimento quando o texto continua ausente. As perguntas legadas continuam podendo chegar à mesa. Desabilitar a oferta cega elimina a promessa frustrada. Executar a correção exige tratador. (`app/chamados/services/disputa_emissao.py:365-387`, `app/chamados/services/fio.py:1019`)

**4. Classe já curada ou em outra obra?**

- A medida foi arquivada, mas o achado dos botões segue registrado. `app/docs/BACKLOG.md:2175-2176`.
- A família de portas que enganam integra `CHAMADO-PRESO-CLASSE-PORTAS-2611`, na E2 de ESCRITOR-UNICO-DE-CHAMADO. `app/docs/BACKLOG.md:850-851`, `app/docs/RELATO.md:12563,12696`.
- Existem atos irmãos tratados na mesma porta. `app/chamados/services/fio.py:786-819,898-912`.
- Leis pertinentes em `app/docs/LEIS.md:65,146,153`. Absorção literal da cura em `CORTES.md` [nao verificado].

**5. Desenho mínimo de obra**

Acrescentar os atos ao tratador `chamados/services/fio.py`, com releitura da pergunta sob `PerguntaDisputa.trava_na_ordem`, confirmação de vínculo ao chamado, autorização e estado vigente. (`app/chamados/models.py:3239-3259`, `app/chamados/services/fio.py:818-881`)

A correção deve usar o catálogo e a autoridade da data factual, inclusive quando uma jornada cruza a meia-noite. O leitor permanece a apresentação da pergunta. (`app/chamados/catalogo/query.py:45-66`, `app/chamados/models.py:3676-3685`, `app/chamados/juizes.py:1075-1089`)

Para Apagar, existe a porta de retratação por fato extinto, que preserva identidade e decisões. A ausência de data exige confirmação do fato antes de oferecer esse ato. (`app/chamados/models.py:2441-2508,2546-2564`)

Arquivos propostos para alteração:

- `chamados/services/fio.py`
- `chamados/models.py`, se necessária uma operação de correção auditada
- `templates/chamados/partials/modal_fio.html`
- `chamados/tests/test_corrigir_pergunta_cega.py`

**RED proposto:** realizar os dois POSTs reais. Correção válida atualiza a apresentação e grava trilha. Pergunta respondida, de outro colaborador ou sem data factual segura é recusada. Retratação válida preserva o histórico. Falha na auditoria desfaz o ato. (`app/core/observ.py:94-152`, `app/chamados/models.py:5296-5355`)

## 3. RETRATO-PDF-HORA-DA-GERACAO

**1. Já faz? A tela já avisa. O PDF continua com o defeito.**

O recorte comum lê a foto gravada e calcula a hora da lavra mais antiga do conjunto.

```python
_atualizado = min([r.lavrado_em for r in _retratos], default=None)
```

Também consulta `frescor_dos_retratos` e entrega `frescor_aviso`. (`app/folha/views_retrato.py:194-214,240-244`)

A tela exibe esse aviso ou a hora da atualização. (`app/templates/folha/_retrato_barra.html:20-23`)

O PDF recebe o mesmo `_rec`, mas seu cabeçalho usa apenas título, pessoas e contadores. O rodapé recebe `timezone.now()` do gerador auditável e imprime “Gerado em”. A hora da lavra e o aviso ficam fora do papel. (`app/folha/views_retrato.py:397-399,429-439,477-483`, `app/relatorios/pdf_base.py:70-79,145-151`)

O dado do anexo registra col967, foto de 06:49 e situação viva de rescisão. Estado atual desse caso [nao verificado].

**2. Quanto afeta?**

Toda foto emitida por essa rota está sujeita à omissão do carimbo da fonte. A comparação de frescor já possui autoridade no código. (`app/folha/retrato_folha.py:1504-1546`)

Consulta para contar o universo gravado e a parcela cujo fechamento mudou depois da lavra.

```python
from django.db.models import Exists, OuterRef
from colaboradores.queries import empresas_visiveis
from folha.models import RetratoFolha
from ponto.models import FechamentoMensal

mudou = FechamentoMensal.objects.filter(
    colaborador__empresa_id=OuterRef("empresa_id"),
    mes=OuterRef("mes"),
    ano=OuterRef("ano"),
    atualizado_em__gt=OuterRef("lavrado_em"),
)
q = RetratoFolha.objects.filter(
    empresa__in=empresas_visiveis()
).annotate(desatualizado=Exists(mudou))

def contar(qs):
    pessoas, dias = set(), set()
    sem_datas = 0
    for linhas in qs.values_list("linhas", flat=True).iterator():
        for l in linhas:
            pessoas.add(l["colab"])
            dias.update((l["colab"], d) for d in l.get("datas") or [])
            sem_datas += l.get("status") == "fora" and l.get("datas") is None
    return len(pessoas), len(dias), sem_datas

print(contar(q), contar(q.filter(desatualizado=True)))
```

A consulta lê os JSONs pelo ORM e conta internamente pessoas e dias gravados, incluindo a quantidade de linhas retidas sem datas conhecidas. (`app/folha/models.py:298-341,343-367`, `app/ponto/models.py:484`)

Mudança de carimbo comprova desatualização pelo critério existente. Divergência efetiva de cada pessoa e dia [nao verificado]. A foto anterior é substituída na próxima lavra. (`app/folha/management/commands/lavrar_retrato_folha.py:77-79`)

**3. Cabe na origem?** Sim. Para o defeito do PDF basta exibir a hora da fonte e o aviso já calculado. A invalidação da própria foto é uma questão adicional da O48, passo 6. (`app/folha/views_retrato.py:205-214`, `app/docs/BACKLOG.md:1698-1699`)

**4. Classe já curada ou em outra obra?**

- Aviso da tela já implementado e coberto por teste. `app/folha/tests/test_retrato_aviso_de_frescor.py:52-66`.
- Complemento do PDF permanece registrado. `app/docs/BACKLOG.md:1699`.
- `RETRATO-PDF-CORTA-POR-QUE` está arquivada como feita, com outro alcance. `app/docs/BACKLOG.md:2194`, `app/docs/RELATO.md:5972,12102`.
- O PDF como leitor do retrato integra o caminho da O48. `app/docs/CORTES.md:78`.
- L-002 exige que as testemunhas leiam a mesma autoridade. `app/docs/LEIS.md:60`.

**5. Desenho mínimo de obra**

Em `folha/views_retrato.py::retrato_pdf`, apresentar no cabeçalho `Retrato lavrado em DD/MM HH:MM`, usando `_rec['atualizado']`, e os avisos de `_rec['frescor_aviso']`. A geração do documento mantém seu próprio carimbo auditável. O lavrador continua como escritor da foto. (`app/folha/views_retrato.py:243-244,429-439`, `app/folha/management/commands/lavrar_retrato_folha.py:77-79`)

Arquivos propostos: `folha/views_retrato.py` e `folha/tests/test_retrato_pdf.py`.

**RED proposto:** foto de 06:49, fechamento alterado às 15:00, PDF emitido às 16:00. O papel deve mostrar 06:49 como lavra, a desatualização às 15:00 e 16:00 como emissão. Com duas empresas, mostrar a lavra mais antiga. O teste existente que exige zero chamadas à classificação viva continua valendo. (`app/folha/tests/test_retrato_pdf.py:138-150`)

## 4. ADMIN-FECHA-SEM-MOTIVO

**1. Já faz? Defeito confirmado.**

```python
def fechar(..., resolucao=''):
```

A API aceita resolução vazia. O ato de fechamento chega ao escritor de estado, que registra autor, via e estado antes/depois sem exigir motivo. (`app/chamados/models.py:505-511,261-279,327-337`)

A porta `transicionar_com_pauta` descarta o motivo no ramo de estados encerrados. A ação de detalhe aceita POST com o novo status sem conteúdo. O fio exige conteúdo para a resposta rápida, mas o registra como mensagem separada. (`app/chamados/services/fecho_runtime.py:174-188`, `app/chamados/services/acoes_chamado.py:292-338`, `app/chamados/services/fio.py:981-1019`)

**2. Quanto afeta?**

O dado fornecido mede historicamente 18 dias, sendo 17 no identificador #846 e um no #845. Natureza desses identificadores e quantidade atual de pessoas [nao verificado].

Consulta para contar chamados atualmente encerrados via admin com registro de transição sem motivo estruturado.

```python
from django.db.models import Q
from chamados.catalogo.motor import VIVOS, ENCERRADOS
from chamados.models import ChamadoColaborador
from chamados.juizes import dia_do_fato
from core.models import LogAuditoria

l = LogAuditoria.objects.filter(
    modelo="ChamadoColaborador",
    acao="estado_chamado",
    valor_antes__status_local__in=VIVOS,
    valor_depois__status_local__in=ENCERRADOS,
    valor_depois__via="admin",
).filter(
    Q(valor_depois__motivo__isnull=True)
    | Q(valor_depois__motivo="")
    | Q(valor_depois__motivo=None)
)
q = ChamadoColaborador.objects.filter(
    via_encerramento="admin", status_local__in=ENCERRADOS,
    pk__in=l.values("objeto_id"),
).select_related("celula")

pares = set()
sem_dia = 0
for c in q:
    d = dia_do_fato(c, fortes=True)
    if d is None:
        sem_dia += 1
    else:
        pares.add((c.colaborador_id, d))

print(q.count(),
      q.order_by().values("colaborador_id").distinct().count(),
      len(pares), sem_dia)
```

Fontes da consulta. (`app/chamados/models.py:52-74,327-337`, `app/chamados/juizes.py:90-132`, `app/core/models.py:285-307`)

Para restringir à classe E de pergunta viva presa em chamado encerrado, usar a interseção com `chamado_que_lista(p)` e `reabrir_credor_de_pergunta_viva(p, executar=False)`, modo de leitura já empregado pelo backfill. (`app/chamados/services/disputa_emissao.py:2102-2129,2162-2164`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:265-285`)

A consulta mede ausência de motivo estruturado nos atos registrados. Existência de justificativa em mensagens antigas sem vínculo formal ao ato [nao verificado].

**3. Cabe na origem?** Sim. Validar o motivo obrigatório na porta humana de encerramento e gravá-lo junto com a transição. A disputa já possui esse modelo de validação. (`app/chamados/models.py:2399-2420`)

**4. Classe já curada ou em outra obra?**

- `ADMIN-FECHA-SEM-MOTIVO` segue registrada como saída simples. `app/docs/BACKLOG.md:2738`.
- Na disputa administrativa, a classe irmã já exige motivo. `app/chamados/models.py:2410-2420`, `app/docs/BACKLOG.md:1696`, `app/docs/CORTES.md:478`, `app/docs/RELATO.md:13813-13816`.
- E4B trata pergunta viva e âncora encerrada. `app/docs/BACKLOG.md:2609`.
- A exigência de usuário, antes/depois e motivo está na L-007. `app/docs/LEIS.md:65`.

**5. Desenho mínimo de obra**

O escritor central exige motivo no encerramento humano, recebe o autor e grava a auditoria estrita na mesma transação. Os leitores das telas exibem o motivo do ato. As portas devem propagar o campo até o escritor existente. (`app/chamados/models.py:143-231,327-337`, `app/core/observ.py:94-152`)

Arquivos propostos:

- `chamados/models.py`
- `chamados/services/fecho_runtime.py`
- `chamados/services/acoes_chamado.py`
- `chamados/services/fio.py`
- Templates de detalhe, fio, modal e painel de chamado. (`app/templates/chamados/detalhe_local.html:384-401`, `app/templates/chamados/fio_colaborador.html:261-278`, `app/templates/chamados/partials/modal_fio.html:696-716`, `app/templates/chamados/partials/painel_chamado_turno.html:69-83`)

**RED proposto:** POST de encerramento humano com status e motivo vazio deve falhar. Com motivo válido, deve gravar uma única transição com autor, antes/depois e motivo. Falha na auditoria 

[truncado em 20000 de 25159 caracteres]

## 19/12 17:51 · sessao 66da964f6344 · - · - · origem=Ronald (tmux)

**Estado da obra.** GRADE-FOLGA-GERADOR permanece viva e em fila. A consulta própria do gerador continua na ALLOWLIST, cuja retirada exige a cura simultânea. [app/docs/BACKLOG.md:1128; app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:160-181]

GRADE-FOLGA-JUIZ pousou em `6f583cbc2`, centralizando carregamento e validade da folga, grade, precedência, declaração do dia e rejulgamento. O vigia de fase ficou fora; C5 foi fechado sem intervenção. [app/docs/BACKLOG.md:986-987,1127; app/docs/RELATO-ARQUIVO.md:55015-55017; app/escala/utils.py:1228-1250; app/ponto/services/declarar_dia.py:69-75; app/ponto/management/commands/rejulgar_ausencia_em_folga.py:51-65]

**Matriz pela regra**

| Caso | Esperado |
|---|---|
| Folga manual do vínculo antigo | Folga, pertence à pessoa. CORTES.md:567 |
| Folga e contrafolga | Se contrafolga é decisão humana expressa de trabalho, vence o ato humano mais novo. CORTES.md:718. Se é mera retirada em outro vínculo, alcance da revogação [nao verificado]. |
| Folga calendário × manual | Calendário somente do vínculo do dia; manual da pessoa. CORTES.md:567; LEIS.md:74 |
| Exportada | Correção pela porta existente, respeitada guarda explícita, trilha e Pauta DP. CORTES.md:716,718; LEIS.md:127,160-161 |
| Célula editada | Regeração automática preserva; decisão humana mais nova confirmada pode corrigir. LEIS.md:71; CORTES.md:718 |
| Dois vínculos | Geradora vigente escolhe vínculo; juiz recebe todas as folgas da pessoa. CORTES.md:490,493,567 |

`FolgaDia` é exclusivamente positiva, com unicidade vínculo/data. A retirada apaga a linha. O Plano pode registrar trabalho por edição humana ao desmentir calendário. [app/escala/models.py:1740-1763; app/escala/folgas.py:380-419,740-767] A precedência atual ainda inclui folga válida mesmo quando a célula editada diz trabalho. [app/ponto/precedencia.py:424-434,468-486]

**Arquivos comuns.** INTERVALO-PRE-ASSINALADO-CONTRATO está em voo, com interseção histórica em `celula.py` e achado em `escala/models.py`. A lista de arquivos da volta f18 não está disponível [nao verificado]. [app/docs/BACKLOG.md:2923; app/docs/RELATO.md:3,10925,4012-4013] DIA-DA-BATIDA-JUIZ-UNICO recebeu MOTOR como fatia e deve construir fora dos arquivos de INTERVALO. [app/docs/BACKLOG.md:1929] O317 e FOLHA-ONLINE encerraram, LASTRO pousou, O10-D publicou porta/carta e tem tela aberta. [app/docs/BACKLOG.md:1813,2633,2269,2805] Interseção atual das cópias [nao verificado].

**Perguntas de lei**

1. Folga manual de vínculo antigo pode determinar a paridade dos outros dias do novo vínculo 12x36/24x48? L-022 trata paridade da foto, L-023 trata complementação do ciclo, ambas sem tratar proveniência entre vínculos. CORTES:567 decide o fato de um dia, :490/493 escolhem o vínculo, :660/716 corrigem o dia e :718 ordena atos humanos. Nenhuma explicita extrapolação de fase entre vínculos. [app/docs/LEIS.md:73-74; app/docs/CORTES.md:490,493,567,660,716,718]
2. Caso contrafolga signifique retirar, no vínculo novo, a folga manual ainda gravada no antigo, a retirada revoga o fato pessoal? Os cortes :567, :716 e :718 definem validade, alcance e ordem de decisões humanas, sem definir o registro alvo dessa retirada. L-007 exige trilha e L-020 protege a célula. [app/docs/CORTES.md:567,716,718; app/docs/LEIS.md:65,71] Caso signifique decisão humana explícita de trabalho, :718 responde a pergunta.

## 19/12 17:51 · sessao 62dbca43c2fa · - · - · origem=Ronald (tmux)

**MESA-BOTOES-CEGOS-SEM-TRATADOR: achado confirmado.**

1. Os botões **Aplicar correção sugerida** e **Apagar** continuam enviando as ações `confirmar_correcao_pergunta` e `apagar_pergunta_cega`, respectivamente, ao modal (`app/templates/chamados/partials/modal_fio.html:188-204`). A URL chama `modal_fio_colaborador` (`app/chamados/urls.py:42`), cuja view encaminha o POST para `processar_post_fio` (`app/chamados/views.py:986-989`). Nenhum verbo está na porteira da supervisão (`app/chamados/services/fio.py:818-819`). Ambos chegam ao retorno `"Nada a fazer."` (`app/chamados/services/fio.py:981-1019`). Os testes existentes simulam gravação/exclusão direta, sem exercitar o POST (`app/chamados/tests/test_corrigir_pergunta_cega.py:54-74`).

2. O alcance atual inclui perguntas `saida_sem_entrada` ou `orfao_14h` sem data no texto e sem resposta vigente, listadas em cartão com disputa e permissão de atuação (`app/chamados/templatetags/chamados_extras.py:6-11`, `app/templates/chamados/partials/modal_fio.html:125,188`). O anexo cita o chamado 36687. Quantidade atual e cliques efetivos [nao verificado]. A consulta ORM reproduzindo carga, autorização e resposta vigente e contando pessoas e pessoas-dia foi encaminhada ao agente principal.

3. O gerador atual já busca a data da grade e recusa criar pergunta quando não consegue produzir texto (`app/chamados/services/disputa_emissao.py:365-387`). O catálogo ainda admite literal de data inválido (`app/chamados/catalogo/query.py:62-66`). Aviso e retirada dos botões removem a promessa enganosa. Corrigir o estoque exige a porta de domínio (`app/docs/LEIS.md:59,65`).

4. A linha segue registrada (`app/docs/BACKLOG.md:2176`). A medida foi arquivada (`app/docs/BACKLOG.md:2175`). Há classe relacionada em CHAMADO-PRESO-CLASSE-PORTAS-2611, fatia do ESCRITOR-UNICO-DE-CHAMADO E2 incompleto (`app/docs/BACKLOG.md:850-851`, `app/docs/RELATO.md:12696`). Absorção literal desta cura em CORTES [nao verificado]. O mesmo tipo de omissão já foi tratado para recusar e corrigir respostas (`app/chamados/services/fio.py:813-819,898-912`).

5. Obra pequena a média. Reutilizar a porta do fio, autorização, vínculo pergunta/cartão e releitura sob a trava do colaborador (`app/chamados/services/fio.py:818-881`, `app/chamados/models.py:3239-3259`). Corrigir pela autoridade do dia e pela data civil da ponta (`app/chamados/services/fio.py:40-95`, `app/chamados/models.py:3676-3685`). Retração de ocorrência comprovadamente inválida conserva a pergunta e registra ator, instante e motivo (`app/chamados/models.py:2441-2486,2499-2508,2546-2564`). Usar trilha estrita no mesmo atomic (`app/core/observ.py:94-110,137-141`). RED via POST de cada formulário real, verificando efeito, trilha, recusa de data incerta, autorização, corrida de resposta e rollback quando falha a auditoria. A lei aplicável é L-007 e L-123 (`app/docs/LEIS.md:65,146`).

Uma porta irmã merece o censo. `aplicar_declaracao_texto` posta no modal (`app/templates/chamados/partials/modal_fio.html:138-145`), mas seu tratador está na página de detalhe (`app/chamados/views.py:511-514`). Incidência [nao verificado].

## 19/12 17:51 · sessao 2111a593cbcc · - · - · origem=Ronald (tmux)

### [nome]-VIEW-EMPRESAS-VISIVEIS

**1. Já faz? Parcialmente.** Feriado ainda carrega o colaborador por PK sem restrição de empresa ou usuário e chama o escritor da célula. O dia precisa ser feriado com célula de folga. `app/ponto/views.py:3624–3650`, `app/colaboradores/services/calendario.py:879–881`.

`empresas_visiveis()` é um filtro global da interface: empresa ativa, excluindo CNPJ iniciado por `11222333`. O escopo por usuário é independente e existe em `get_colaboradores_visiveis(user)`: supervisão limitada às empresas dos setores ativos do usuário, supervisor de posto limitado aos postos vinculados, perfis administrativos amplos veem todos. `app/colaboradores/queries.py:78–87`, `app/colaboradores/mixins.py:200–265`.

A permissão para editar escalas é atribuída por padrão à supervisão e TI. Superuser passa e outras permissões podem ser concedidas na gestão. A falha alcança empresas ocultas e colaboradores fora do escopo de supervisão. Permissões efetivas na produção [nao verificado]. `app/colaboradores/mixins.py:322–331,355–387`, `app/core/views_quadro.py:21–45`.

Censo da família imediata:

- Escritas sem ambos os recortes: Resolver dia, regularizar, flip, retratar e desfazer retratação. `app/ponto/views.py:3512–3566,3434–3468`, `app/colaboradores/views.py:3119–3156`.
- Leituras sem ambos: calendário, detalhe, painel de vínculo, cadastro, fechamento e geolocalização. `app/colaboradores/views.py:2082–2117,512–522,269–275,1021–1045`, `app/ponto/views.py:987–1027,3420–3430`.
- Drawer diagnóstico já aplica escopo do usuário, mas ainda falta filtro global de empresa. `app/colaboradores/views.py:3104–3114`.
- Par Relâmpago já exige os dois filtros. `app/ponto/services/par_relampago_na_lista.py:407–409`.

**2. Quanto afeta?** Pessoas e dias efetivamente atingidos [nao verificado]. Contagem ORM proposta do universo oculto e das edições de feriado sobre alvos atualmente ocultos:

```python
from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from escala.models import CelulaDia
from core.models import LogAuditoria

ocultos = Colaborador.objects.exclude(empresa__in=empresas_visiveis())
dias = CelulaDia.objects.filter(colaborador__in=ocultos)
ocultos.count(), dias.count()

trilha = LogAuditoria.objects.filter(
    acao='editar_dia',
    modelo='CelulaDia',
    valor_depois__motivo__startswith='feriado vira dia de trabalho: ',
    valor_antes__trabalha=False,
    valor_depois__trabalha=True,
)
alterados = dias.filter(pk__in=trilha.values('objeto_id'))
alterados.values('colaborador_id').distinct().count()
alterados.values('colaborador_id', 'data').distinct().count()
```

`app/colaboradores/models.py:321`, `app/escala/models.py:1839–1849,1994`, `app/core/models.py:295–307`, `app/ponto/views.py:3649`, `app/ponto/portas/celula.py:761–769`.

**3. Origem.** Validação de cadastro ou aviso não impede carregar PK fora do alcance. A guarda cabe antes de carregar a pessoa na porta da interface. `app/ponto/views.py:3631`, `app/ponto/services/par_relampago_na_lista.py:407–409`.

**4. Classe.** Continua registrada em `app/docs/BACKLOG.md:2209`. UI-EMPRESA-OCULTA-POR-PK é correlata e tem medida declarada para retrato/preferência, especificamente. `app/docs/BACKLOG.md:2654`, `app/docs/RELATO.md:9693`. ESCOPO-POR-BASE está em curso para recorte por postos, sem prova de absorção de [nome]. `app/docs/BACKLOG.md:2915`, `app/docs/RELATO.md:8783–8784,8877`. Leis pertinentes `app/docs/LEIS.md:60,65,69`. Corte específico em CORTES [nao verificado].

**5. Desenho proposto.** Reaproveitar a interseção de `get_colaboradores_visiveis(user)` com `empresas_visiveis()` em `app/colaboradores/mixins.py`, consumir nas portas irmãs em `app/colaboradores/views.py` e `app/ponto/views.py`. `editar_dia` conserva a responsabilidade de escrever célula, trilha e efeitos posteriores. `app/ponto/portas/celula.py:749–788`.

RED proposto: empresa de diagnóstico ativa, empresa inativa e empresa normal fora do setor do supervisor, cada uma aberta por PK em leitura e escrita. Exigir recusa e ausência de alterações na célula e na trilha. Controle positivo com empresa normal autorizada. `app/ponto/views.py:3631–3650`, `app/ponto/portas/celula.py:749–772`.

## 19/12 17:51 · sessao 82bd2e77e805 · - · - · origem=Ronald (tmux)

**ADMIN-FECHA-SEM-MOTIVO — achado confirmado.** A porta aceita resolução vazia, e o escritor registra estado, autor e via sem exigir motivo. A porta irmã `DisputaSupervisao.admin_encerra` já exige motivo escrito. A cura pode aproveitar esse padrão, o escritor existente e `LogAuditoria`, sem migration. (app/chamados/models.py:505–511,327–337,2410–2420; app/docs/LEIS.md:65)

Dado fornecido registra 18 dias históricos. Alcance atual [nao verificado]. A consulta ORM e o desenho com RED foram encaminhados ao agente principal.

**VETO-ATO-HUMANO-MOSTRA-E-TRILHA — achado confirmado.** A reabertura humana ignora a consulta do veto e a trilha específica da exceção. Desarquivamento, disputa administrativa e reabertura de competência possuem trilhas próprias que omitem o veto. A assinatura de reabertura implementada para desligados também não contém o veto da régua. (app/chamados/models.py:1442–1445,1492–1498,1544–1558; app/chamados/views_arquivar.py:79–101; app/chamados/services/acoes_disputa.py:275–293; app/chamados/services/competencia_trancada.py:288–301; app/chamados/services/trilha_reabertura.py:29–42)

O vigia existente permite contar chamados, pessoas e dias atualmente vetados mediante o juiz canônico. Quantidade e origem humana efetiva [nao verificado]. A obra permanece registrada como complemento da O261. (app/ponto/services/furos_vetados.py:88–114; app/docs/BACKLOG.md:1174,1184; app/docs/CORTES.md:563)

## 19/12 17:50 · sessao 0161de76ab4d · - · - · origem=Ronald (tmux)

### Censo de FolgaDia

Quatro funções gravam diretamente `FolgaDia`:

- `_gerar_foto_folgas_no_ato` materializa o calendário no vínculo recebido, preservando registros manuais. `app/escala/folgas.py:179-235`.
- `lancar_folga` cria folga manual no vínculo recebido, com veto de precedência. `app/escala/folgas.py:318-362`.
- `_foto_do_dia` cria, altera, remove ou transforma foto de calendário em manual no vínculo recebido. Usada pelas portas de alteração e aplicação em lote. `app/escala/folgas.py:364-385,422-472`.
- `reparentar_folga` muda a FK da folga manual para o vínculo escolhido pela juíza quando a origem deixou de cobrir o dia e o destino está desocupado. Sem destino ou com destino ocupado, conserva o registro e deixa trilha. `app/escala/folgas.py:520-576`.

Entradas dessas portas incluem Plano de Folgas, declaração pelo chat e aceite de folga, atribuição individual ou coletiva de calendário, edição de calendário, materialização periódica e comando de reparentamento. `app/escala/views_plano_folgas.py:146-175,209-250`; `app/core/intake.py:78-79,92-93`; `app/ponto/services/declarar_dia.py:56-58,179-194`; `app/chamados/services/validacao.py:541-596`; `app/colaboradores/views.py:227-253`; `app/escala/views.py:620-647`; `app/escala/folgas.py:620-690`; `app/escala/management/commands/lavrar_foto_folgas.py:160-170`; `app/escala/management/commands/reparentar_folgas.py:19-37`.

### Ciclo de vida

- Troca, criação e correção de datas por `save()` acionam o signal que tenta migrar folgas manuais. O signal captura exceções e registra falhas. `app/colaboradores/services/vinculo.py:230-329,1002-1019`; `app/escala/signals.py:18-31,185-207`.
- Encerramento individual usa `save()` e dispara a migração se mudar datas. Fechamento em lote e reabertura de vigência impossível utilizam `update()` e regeneram células futuras, sem chamar a migração. `app/colaboradores/services/vinculo.py:669-694,758-781,854-895`.
- Reparentamento mantém folga de calendário no vínculo original. No passado anterior à competência corrente, o alcance da migração é o rejulgamento do mês que saiu do defeito. `app/escala/folgas.py:533-536,563-575`.
- Exclusão de vínculo elimina suas folgas por CASCADE. Exclusão de calendário deixa `calendario_origem=None` por SET_NULL. Reversão de snapshot e desfazimento de ajuste podem excluir vínculos. `app/escala/models.py:1740-1764`; `app/colaboradores/services/vinculo.py:1033-1072,1157-1189`.

### Leitores

O censo das consultas diretas encontra cálculo e defeito mensal do vínculo, carga por período, Plano, prévia e reconciliação do calendário, vigia de fase, diagnóstico, relatório de limbo, auditor C5, precedência e reparentamento. `app/escala/models.py:1396,1436,1460,1506-1509`; `app/escala/alimentacao.py:83-107`; `app/escala/views_plano_folgas.py:76-99`; `app/escala/folgas.py:94-122,194-213,348-381,546-585,713-775`; `app/escala/services/fase_conflitante.py:65-86`; `app/ponto/services/diagnostico_escala.py:89-104`; `app/relatorios/furos.py:78-108`; `app/chamados/management/commands/auditar_invariantes_chamados.py:1547-1586`; `app/ponto/precedencia.py:226-271`; `app/escala/management/commands/reparentar_folgas.py:28-35`.

A prévia do Plano requer preservação da simulação em memória, pois acrescenta e retira dias ainda não gravados antes de chamar o cálculo. `app/escala/folgas.py:725-742`. O C5 ainda aplica regra própria, excluindo exportadas, e pode contar foto de calendário do vínculo velho. `app/chamados/management/commands/auditar_invariantes_chamados.py:1564-1584`.

## 19/12 17:50 · sessao a22007e0c10a · - · - · origem=Ronald (tmux)

**Achado confirmado.** O gerador ainda filtra exclusivamente o próprio vínculo, embora o juiz reconheça a folga manual pertencente à pessoa. `app/escala/models.py:1430-1438,1459-1467`; `app/ponto/precedencia.py:226-271`.

Chamadores diretos de produção:

- Leitor com fallback — `app/escala/models.py:1243`.
- Regeneração e geração periódica — `app/ponto/portas/celula.py:341,1465`.
- Precedência — `app/ponto/precedencia.py:434`.
- Projeção do Plano de Folgas — `app/escala/folgas.py:741`.
- Vigia — `app/ponto/services/vigia_cadastro_futuro.py:85`.
- Censo e tripwire — `app/ponto/management/commands/censo_col900.py:115`, `app/ponto/management/commands/tripwire_celulas.py:27`.
- Correção retroativa — `app/colaboradores/management/commands/corrigir_escala_retroativa.py:120`.

Desenho proposto: perguntar ao juiz antes da aritmética, transportar suas candidatas em lote por pessoa, preservar o contrato separado da foto de fase e remover os filtros diretos do gerador junto com a entrada da ALLOWLIST. `app/escala/models.py:1399-1521`; `app/escala/alimentacao.py:83-104`; `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:160-181`.

A consulta do juiz é pura depois da carga. O cálculo atual pode executar até quatro consultas FolgaDia por dia. A carga por pessoa e período custa uma consulta e permite eliminar as consultas diárias. `app/ponto/precedencia.py:226-251`; `app/escala/models.py:1436-1438,1459-1460,1506-1511`.

A alteração de código deixa intacto o passivo já gravado até um ato de regeneração. O cron pula células existentes futuras, e a regeneração formal protege células humanas e competências exportadas na operação ordinária. `app/ponto/portas/celula.py:336-365,1474-1491`. Contagens efetivas de produção [nao verificado].

## 19/12 17:47 · sessao bb203f52405e · ROTULO-APLICADA-SEM-BATIDA · construtor · origem=Code

RESUMO: verde 0 | proximo: Code executar suite, RED e mutantes | onde: app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:87

**Obra ROTULO-APLICADA-SEM-BATIDA construída.** [nao verificado]

[Diff completo contra a base 90bcd7b](</tmp/tmp.d94r96Tq9s/ROTULO-APLICADA-SEM-BATIDA.diff>).

`py_compile` passou nos dez arquivos indicados. `git diff --check` passou. Os quatro mutantes tiveram sua aplicabilidade conferida. Suite, RED e execução dos mutantes ficam pendentes da certificação pelo Code. [nao verificado]

## Decisões

| Decisão | Implementação |
|---|---|
| D1 | `RAMOS_COM_BATIDA` declara os três ramos do juiz existente. `app/chamados/juizes.py:752` |
| D2 | Uma chamada ao juiz detalhado fornece `prova_batida` e o motivo da resolução. `app/chamados/services/explicador.py:122` |
| D3 | Preservada a semântica de `gravou=False`. `app/chamados/services/explicador.py:136` |
| D4 | Resumo distingue batida provada, outra via e recusa. Ausência da chave equivale a prova ausente. `app/chamados/services/desenlace.py:67` |
| D5 | Testemunha retorna `carimbada`, com o mesmo custo de leitura. `app/chamados/services/materializacao.py:954,975` |
| D6 | Censo não encontrou leitor do literal nos arquivos vedados. `app/chamados/services/fio.py:380,599`, `app/templates/chamados/partials/modal_fio.html:237` |
| D7 | Oito cenários solicitados e um cenário adicional de validada sem gravar juntamente com outra via. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:87` |
| D8 | Expectativas e dublê migrados conforme o censo abaixo. |

## Censo D5

**Expectativas migradas:**

- `app/chamados/tests/test_estado_aplicacao.py:75`
- `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:123`
- `app/chamados/tests/test_bug_par_projetado.py:1168,1173,1213`

**Leitores de produção inspecionados:**

- Fio e guarda de validação. `app/chamados/services/fio.py:362,380,599`
- Explicador, que consulta os estados de recusa. `app/chamados/services/explicador.py:134`
- Calendário, que consulta `aplicavel` e `ja_satisfeita`. `app/colaboradores/services/calendario.py:126`
- Tags e modal. `app/chamados/templatetags/chamados_tags.py:164`, `app/templates/chamados/partials/modal_fio.html:237`

As referências históricas a `aplicada` em `app/chamados/tests/test_badge_via_paridade.py:2,32` são mensagens do teste cuja expectativa continua sendo `recusada_paridade`.

Preservados os homônimos em `app/core/intake_conversa.py:18`, `app/core/views_ia.py:892` e `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:191,263,275`.

## D8 — Dublês

- Migrado o item resolvido sintético para `prova_batida=True`. `app/chamados/tests/test_bug_par_projetado.py:312`
- Acrescentado teste de item legado sem a chave. `app/chamados/tests/test_desenlace.py:40`
- Nenhum dublê da projeção booleana alcançando diretamente o explicador foi localizado no censo estático. `app/chamados/tests/test_explicador_disputa.py:46`, `app/chamados/tests/test_o261_paridade_respeita_a_lampada.py:202`. Alcance transitivo em execução [nao verificado].

## RED-CERTO

Razões esperadas de falha contra a base, pendentes de execução.

| Cenário | RED esperado | Teste | [nao verificado]
|---|---|---|
| Slot vivo | Prova ausente no item | `test_resumo_so_diz_gravado_com_batida.py:87` |
| Célula absolveu | Resumo afirma gravado | `test_resumo_so_diz_gravado_com_batida.py:97` |
| Caso misto | Resumo omite outra via | `test_resumo_so_diz_gravado_com_batida.py:107` |
| Vinculada retratada | Trilha sem batida vira afirmação de gravado | `test_resumo_so_diz_gravado_com_batida.py:116` |
| Recusa mais outra via | Contagem incompleta | `test_resumo_so_diz_gravado_com_batida.py:138` |
| Validada sem gravar mais outra via | Contagem incompleta | `test_resumo_so_diz_gravado_com_batida.py:151` |
| Madrugada do mesmo turno | Prova ausente no item | `test_resumo_so_diz_gravado_com_batida.py:161` |
| Consultas | Resumo sem distinção entre provas | `test_resumo_so_diz_gravado_com_batida.py:171` |
| Carimbo sem batida | Estado incorreto | `test_resumo_so_diz_gravado_com_batida.py:187` |
| Item legado | Afirmação de gravado sem prova | `test_desenlace.py:40` |

A conta estática da base é de cinco consultas, discriminadas no teste. A medição em execução permanece [nao verificado]. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:175,180`.

## Mutantes

**M1 — Todo ramo aprovado conta como batida.**

Deve falhar `test_RED_celula_absolveu_sem_batida_e_outra_via`, linha 97.

```diff
diff --git a/app/chamados/services/explicador.py b/app/chamados/services/explicador.py
--- a/app/chamados/services/explicador.py
+++ b/app/chamados/services/explicador.py
@@ -124,1 +124,1 @@
-        prova_batida = ramo in RAMOS_COM_BATIDA
+        prova_batida = veredito
```

**M2 — Desenlace ignora `prova_batida`.**

Deve falhar `test_RED_uma_batida_e_uma_outra_via`, linha 107.

```diff
diff --git a/app/chamados/services/desenlace.py b/app/chamados/services/desenlace.py
--- a/app/chamados/services/desenlace.py
+++ b/app/chamados/services/desenlace.py
@@ -70,1 +70,1 @@
-            _outras = sum(1 for i in _itens if i.get('gravou') is not False and not i.get('prova_batida'))
+            _outras = 0
```

**M3 — Recusa conta também como outra via.**

Deve falhar `test_RED_recusa_e_outra_via_contam_uma_vez_cada`, linha 138.

```diff
diff --git a/app/chamados/services/desenlace.py b/app/chamados/services/desenlace.py
--- a/app/chamados/services/desenlace.py
+++ b/app/chamados/services/desenlace.py
@@ -70,1 +70,1 @@
-            _outras = sum(1 for i in _itens if i.get('gravou') is not False and not i.get('prova_batida'))
+            _outras = sum(1 for i in _itens if not i.get('prova_batida'))
```

**M4 — Testemunha volta a dizer `aplicada`.** [nao verificado]

Deve falhar `test_RED_testemunha_diz_carimbada_mesmo_sem_batida`, linha 187.

```diff
diff --git a/app/chamados/services/materializacao.py b/app/chamados/services/materializacao.py
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -975,1 +975,1 @@
-        return {'estado': 'carimbada', 'detalhe': ''}
+        return {'estado': 'aplicada', 'detalhe': ''} [nao verificado]
```

**Certificação funcional pendente do Code e do opus verificador.** [nao verificado]

_5152 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
