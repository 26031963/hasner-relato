# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 20:43** · publicado em **11/12/2026 20:42** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 20:43 · sessao 2b79bc489df4 · - · - · origem=Ronald (tmux)

- **COL30** — A porta atual e a linha do TXT são consultáveis separadamente. `RetratoFolha` guarda uma foto substituível por empresa e competência. A exportação grava o conteúdo e os totais agregados. A obrigação de inclusão na entrega histórica segue [nao verificado]. `app/folha/export.py:819`, `app/folha/models.py:315`, `app/folha/models.py:343`, `app/folha/views.py:255`.
- **COL369** — O corte vigente mantém o vínculo 1313 e deixa o 1296 inativo. A inconsistência entre trabalhadas e realizadas é verificável por dia, mas esses campos não viram rubrica direta. A 0243 é mensal no TXT. A atribuição de seu delta a dias específicos requer trilha de produção [nao verificado]. `app/docs/PROMPTS.md:324`, `app/ponto/models.py:328`, `app/folha/export.py:233`, `app/folha/export.py:453`.
- **O147** — O cotejo direto usa os três PKs do BACKLOG, o devido em memória e a linha 8069 montada pela porta. A 8069 é desconto de atraso mais antecipada. A diferença `exportado - devido` positiva indica desconto excedente em quantidade. `app/docs/BACKLOG.md:1585`, `app/ponto/services/fechamento.py:647`, `app/folha/export.py:400`, `app/folha/export.py:463`, `app/folha/export.py:795`.
- **O294** — A emp4 e as rubricas 0270/0243 são o escopo. O leitor existente identifica delta de valor e mudança de porta. A unidade da rubrica no arquivo depende de cadastro externo à linha. A autoria do movimento da 09 segue [nao verificado]. `app/docs/BACKLOG.md:1765`, `app/folha/services/vigia_txt.py:130`, `app/folha/export.py:241`.
- **RETIFICAÇÃO** — O juiz `InsumosDoDono.dono(data)` classifica o dia. O cotejo diário de `DiaPago` motor/oráculo dá a triagem, sujeita à cobertura das duas lavras. Transportar um delta mensal da 8069 para os oito dias históricos exige a lista e a prova de composição da entrega [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:182`, `app/ponto/models.py:306`, `app/docs/RELATO-ARQUIVO.md:51524`, `app/docs/RELATO-ARQUIVO.md:51539`.
- A cópia registra a 10 paga à mão, com zero `ExportacaoDominio` em 25/11. Estado em 11/12 e eventual divergência no pagamento manual seguem [nao verificado]. `app/ponto/services/fechamento.py:46`.

## 11/12 20:43 · sessao a1ecf380168b · - · - · origem=Ronald (tmux)

- CARIMBO. O recorte de ESTRUTURA usa `veredito_em` anterior ou nulo. O juiz de vitalidade e o filtro da porta de desfazer distinguem os casos que o julgamento já cobre. A disputa fechada segue para o admin. O campo do carimbo não tem rubrica. `app/docs/BACKLOG.md:1802`, `app/chamados/services/relavra_via.py:171`, `app/chamados/services/fabrica_da_celula.py:191`.
- JUIZ-DE-DONO-DO-DIA. O resíduo são os dias com pergunta viva e sem dono na lista. Para a classificação, use `InsumosDoDono.dono`; o corte atribui ao sistema só ESTRUTURA. A classificação não tem rubrica. `app/escala/services/cadastro_realidade.py:1245`, `app/ponto/management/commands/e6_oraculo.py:182`, `app/docs/CORTES.md:623`, `app/docs/RELATO.md:5728`.
- O179. O pareador fornece minutos por dia e o juiz fornece dono. `pago_do_dia` inclui folga trabalhada e folga-feriado. O total de horas trabalhadas não é uma rubrica direta. Nexo com diferença mensal exportada [nao verificado]. `app/docs/BACKLOG.md:1618`, `app/ponto/turnos.py:757`, `app/ponto/services/dia_pago.py:913`, `app/folha/export.py:453`.
- O54. A triagem da porta e o juiz de dono permitem localizar candidatos. O RELATO identifica explicitamente dois pares de E3 em novembro. A identidade causal dos candidatos t1 [nao verificado]. O leiaute só fornece datas por rubrica no bloco de falta, o que limita a atribuição dos deltas mensais. `app/folha/porta_export.py:26`, `app/docs/BACKLOG.md:1508`, `app/docs/RELATO.md:696`, `app/folha/services/vigia_txt.py:53`.
- A seleção real é `competencia_entregue(..., registro=True, exportacoes=anotar_vigencia(regs))` e o motivo de integridade vem de `q2_conteudo_x_prova`. Se K6 não aponta um TXT entregue, a versão revogada pode ser listada como evidência histórica. `app/folha/export.py:685`, `app/folha/services/vigia_txt.py:207`, `app/folha/services/vigia_txt.py:287`.

## 11/12 20:40 · sessao 3d2cad928447 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Implementei a c21 na cópia. A antecipação compartilha as guardas de dedup e `DATA_EM_DISPUTA` com os escritores, a cauda mantém a disputa aberta enquanto houver pergunta pronta, o beco relê a colisão sob trava e o O317 devolve a validação pelo escritor existente. [materializacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/materializacao.py:2409) · [becos.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/becos.py:67) · [passivo_validado.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/passivo_validado.py:626)

**119 testes em memória passaram.** Os 28 mutantes falharam nas asserções dirigidas e seus patches passaram em `git apply --check`. Um ensaio adicional do E4B reproduziu um erro de fixture já presente na c19, em arquivo fora do censo. [RED-CERTO](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:11) · [Mutantes](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:57) [nao verificado]

O recorte Django, a suíte inteira e o Opus ficam **[nao verificado]**. O commit ficou pendente porque os metadados Git estão fora das raízes graváveis. O comando CI e a mensagem de commit estão no relato. [Recorte CI](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:34) · [Mensagem de commit](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:629) [nao verificado]

## 11/12 20:37 · sessao 58b73f0583c9 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

Implementei a f18 e registrei o laudo em [app/r.md](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:1). Na cobrança individual, a falha de leitura de `TemplatePush` sobe na origem antes de chamar o FCM. Sininho comum, lote, prévia e console mantêm o tratamento legado. [Código e censo de chamadores](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:5)

A candidata passou nas provas isoladas. Os três mutantes foram aplicados e revertidos individualmente. [Resultados e tracebacks](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:37) [nao verificado]

- **Leitura individual** volta a engolir a exceção. O teste exige a mesma instância de erro no POST e zero chamadas ao FCM. [Prova](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:68) [nao verificado]
- **mx23** antecipa a trava do Colaborador. A asserção falha porque a Empresa ainda está ausente do registro. [Prova](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:95)
- **mx25** repõe o botão `cobrar_inexistente` sem `formaction`. A asserção falha na chave enviada pelo botão. [Prova](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:123)

O recorte Django/PostgreSQL está **[nao verificado]**. O commit ficou pendente porque os metadados Git estão fora das raízes graváveis. [Comando do Code e mensagem de commit](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:49) [nao verificado]

## 11/12 20:36 · sessao b8f57f4f33b2 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: bloqueia 14 | proximo: recuperar as versoes do TXT com prova e medir apenas os residuos que ainda mudam o corte | onde: CLAUDE.md:220

```tsv
id	colabs_10	colabs_11	dias	dinheiro_exportado_errado	veredito(OBRA|SAIDA-SIMPLES|NAO-ACONTECE|SONDA-FALHOU|MEDIR-TXT)	saida_simples_ou_motivo	prova(arquivo:linha ou bloco)
AUDITORIA-0911	164 no cotejo	188 no cotejo	[nao verificado]	nao-medido	SAIDA-SIMPLES	A auditoria já usa o juiz de pergunta viva. Entregar o censo por causa e dono. O universo do cotejo inclui col39 por seleção direta e a união dos erros de ESTRUTURA está [nao verificado]. A guarda do TXT agrupou ausência de vigente e hash divergente.	x_sondas_t1.md, bloco AUDITORIA-0911; app/chamados/juizes.py:971; app/docs/BACKLOG.md:2733
CARIMBO-QUE-A-CELULA-DESMENTE	17	60	120	nao-medido	MEDIR-TXT	71 distintos no achado. O julgamento já desfaz carimbo sem lastro em disputa aberta. Em fechada, cabe a lista do admin. Falta contar o resíduo de ESTRUTURA pela ordem veredito–carimbo. O TXT caiu na guarda de vigente/hash e o cotejo mensal não identifica o efeito do carimbo.	x_sondas_t1.md, bloco CARIMBO-QUE-A-CELULA-DESMENTE; app/chamados/services/fabrica_da_celula.py:191; app/docs/BACKLOG.md:1802
CENSO-PRATICA-DECLARADA-X-LEI-E-CCT	5 JSP	5 JSP	126 na c1	nao-medido	SAIDA-SIMPLES	6 JSP distintos. A régua CLT já prorroga o noturno fora do 12x36. Entregar a lista ao DP e Jurídico. A sonda imprimiu o devido do motor sem o vigente quando a guarda de vigente/hash falhou. Cláusulas de bombeiros e RS [nao verificado].	x_sondas_t1.md e x_c1_r.md, blocos CENSO-PRATICA-DECLARADA-X-LEI-E-CCT; app/core/regua_cct.py:212; app/docs/BACKLOG.md:1843
COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA	1	0 na prévia c1; 1 alvo t1	30 registros DiaPago na c1; dias afetados [nao verificado]	nao-medido	MEDIR-TXT	A porta já classifica os mensais que recebe. A ausência na prévia é de 10. As 48 h noturnas de 11 são calculadas. O vigente faltou no cotejo pela guarda de vigente/hash. Confirmar a obrigação histórica de inclusão antes de atribuir omissão à folha.	x_sondas_t1.md e x_c1_r.md, blocos COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA; app/folha/export.py:869; app/folha/export.py:890
COL369-TRES-RESTANTES	1	1	8 datas sinalizadas, 5+3	nao-medido	MEDIR-TXT	Um distinto. O juiz já usa o marco e o cadastro já barra vigência invertida. O vigente ficou indisponível pela guarda de vigente/hash. Cotejar a 0243 e os eventos atribuíveis, com vínculo antigo no DP sob o corte registrado.	x_sondas_t1.md e x_c1_r.md, blocos COL369-TRES-RESTANTES; app/ponto/juiz_batida.py:217; app/escala/models.py:1052; app/docs/BACKLOG.md:1307
ESMERIL-SEM-BORDA	0	0	0	nao	NAO-ACONTECE	Zero na divergência dos dois leitores testados, portanto zero atribuível a esse recorte. As bordas diferem no código. O painel já usa sobreposição. O alcance dos outros leitores da obra está [nao verificado].	x_sondas_t1.md e x_c1_r.md, blocos ESMERIL-SEM-BORDA; app/ponto/services/dia_do_colab.py:58; app/ponto/services/abriu_nao_bateu.py:174; app/ponto/views.py:2289; app/docs/BACKLOG.md:2269
GRADE-09-PAUTA	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	MEDIR-TXT	Sete recortes por mês pararam na guarda de vigente/hash, com zero comparados. A leitura em memória já existe. A origem é o ensaio da grade e a lista pago × devido ao DP. O efeito do ensaio da 09 segue [nao verificado].	x_sondas_t1.md, bloco GRADE-09-PAUTA; app/docs/BACKLOG.md:1089; app/ponto/services/fechamento.py:647
INTERMITENTE-K-FORA-DO-DNA	9 no cenário c1	8 no cenário c1	464 de sensibilidade na c1	nao-medido	MEDIR-TXT	Nove distintos no cenário. A grade ainda lê o template vivo e a largura fica fora do layout do TXT. A grade também alimenta o cartório e a leitura de sobras do fechamento. O t1 só imprimiu NAO-EXPORTA. Recuperar o k histórico e medir o efeito na origem.	x_sondas_t1.md e x_c1_r.md, blocos INTERMITENTE-K-FORA-DO-DNA; app/escala/utils.py:1483; app/ponto/services/cartorio.py:1370; app/ponto/services/fechamento.py:1245; app/folha/export.py:831
JANELA-DO-NOTURNO-CRAVADA	461 expostos no resumo; 462 na lista	480 expostos	[nao verificado]	nao-medido	MEDIR-TXT	A janela é fixa no motor e a origem exige aval próprio. As listas dão 516 expostos distintos. O alcance da faixa convencional segue [nao verificado]. Os TXT pararam na guarda de vigente/hash e o t1 usou o motor atual como referência.	x_sondas_t1.md, bloco JANELA-DO-NOTURNO-CRAVADA; app/ponto/motor_calculo_v2.py:82; app/core/regua_cct.py:231; app/docs/BACKLOG.md:1832
JUIZ-DE-DONO-DO-DIA	1	1	5 na c1	nao-medido	MEDIR-TXT	Um distinto na c1. A lista já publica dono quando a assinatura nomeia o dia. Classificar os cinco pelo fluxo existente. O TXT caiu na guarda de vigente/hash. A classificação de ESTRUTURA é a única que pode seguir para o sistema, com aval próprio.	x_sondas_t1.md e x_c1_r.md, blocos JUIZ-DE-DONO-DO-DIA; app/escala/services/cadastro_realidade.py:1245; app/docs/CORTES.md:623
JV1-MERGE-FILA	0 alvos F2; demais [nao verificado]	0 alvos F2; demais [nao verificado]	0 no F2 sondado	nao-medido	MEDIR-TXT	O fechamento já carrega feriados. O t1 chegou a zero alvos após restringir aos cortes 2/28 e às rubricas mapeadas. F1, F3 e F4 seguem [nao verificado]. Medir somente as fatias restantes nos leitores existentes.	x_sondas_t1.md, bloco JV1-MERGE-FILA; app/ponto/services/fechamento.py:799; app/ponto/services/fechamento.py:859; app/docs/BACKLOG.md:2774
LOTE-1-PENDENTES	27	30	330 subtotal, 157+173	nao-medido	SAIDA-SIMPLES	51 distintos no cotejo. O primeiro censo já foi publicado. Usar a porta existente para a prévia do regime e as listas de ausência, admissão e fase, com os avais registrados. O total de dias do lote está [nao verificado]. Os TXT caíram na guarda de vigente/hash.	x_sondas_t1.md, bloco LOTE-1-PENDENTES; app/docs/BACKLOG.md:1448; app/ponto/turnos.py:2931
O147	3 alvos; 1 com 8069 calculada	3 alvos; 2 com 8069 calculada	10 com 8069 na c1, 2+8	nao-medido	MEDIR-TXT	Três distintos. A 8069 já soma atraso e saída antecipada. A guarda de vigente/hash devolveu só o número do motor. A 09 é o caso original. Cabe primeiro o cotejo por matrícula pela porta existente.	x_sondas_t1.md e x_c1_r.md, blocos O147; app/folha/export.py:463; app/docs/BACKLOG.md:1585
O179	2 com horas pareadas	1 com horas pareadas	[nao verificado]	nao-medido	MEDIR-TXT	Três distintos. O pareador já encontra horas diante de mensais zerados. Os três TXT pararam na guarda de vigente/hash. Decidir BATIDA ou ESTRUTURA por dia antes de escolher lista ao DP ou correção na apuração.	x_sondas_t1.md, bloco O179; app/ponto/turnos.py:1864; app/docs/BACKLOG.md:1618
O277	0 identificados; 63 incertos	0 identificados; 113 incertos	0 identificados; 281 candidatos semanais na c1	nao-medido	MEDIR-TXT	125 incertos distintos. Com zero identificados, o t1 não chamou o cotejo do TXT. O semanal sem marca continua incerto. Classificar pelo cadastro da O275 e só então medir a dobra no leitor existente.	x_sondas_t1.md e x_c1_r.md, blocos O277; app/folha/export.py:457; app/docs/BACKLOG.md:1745; app/docs/BACKLOG.md:1747
O294	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	MEDIR-TXT	O 4 do diagnóstico é a empresa. O vigia já detecta mudança por rubrica. Os dois recortes pararam na guarda de vigente/hash antes da contagem. Cotejar 0270 e 0243. A autoria da mudança histórica da 09 segue [nao verificado].	x_sondas_t1.md, bloco O294; app/folha/services/vigia_txt.py:120; app/docs/BACKLOG.md:1765
O54	4 candidatos E3	0 na triagem E3	5 candidatos na c1	nao-medido	MEDIR-TXT	A porta e a triagem E3 já apontam os candidatos de ESTRUTURA. Os quatro TXT de 10 caíram na guarda de vigente/hash. Falta atribuir os cinco dias à O54 e cotejar as rubricas desses dias.	x_sondas_t1.md e x_c1_r.md, blocos O54; app/folha/porta_export.py:113; app/docs/BACKLOG.md:1508
RETIFICACAO-DA-10-8069-PRIMEIRO	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	MEDIR-TXT	Os seis recortes pararam na guarda de vigente/hash. A 8069 já soma as duas pontas e a retificação tem porta. O caso da regra reduziu o candidato de ESTRUTURA a até 8 dia-colab em 10. Cotejar esse resíduo, com o sinal de desconto e o devido por dia. A 0243 segue o corte próprio.	x_sondas_t1.md, bloco RETIFICACAO-DA-10-8069-PRIMEIRO; app/folha/export.py:463; app/docs/RELATO-ARQUIVO.md:51524; app/docs/RELATO-ARQUIVO.md:51539; app/docs/BACKLOG.md:1852
```

```python
# CARIMBO-QUE-A-CELULA-DESMENTE — no laço da t1, após formar grupos.
# O corte de origem discrimina as classes pela ordem e pelo estado.
# app/docs/BACKLOG.md:1802; app/chamados/services/fabrica_da_celula.py:191
estrutural_por_mes = {}
for mes in (10, 11):
    # grupos_por_mes[mes] recebe os grupos que a t1 já monta nesse mês.
    grupos = grupos_por_mes[mes]
    estrutural = set()
    for (estado, ordem, viva, plantou), pares in sorted(grupos.items()):
        print(mes, estado, ordem, viva, plantou,
              len({pk for pk, _ in pares}), len(pares))
        if ordem in ("anterior", "[nao verificado]"):
            estrutural.update(pares)
    estrutural_por_mes[mes] = estrutural
    print(mes, "candidatos_estrutura", len({pk for pk, _ in estrutural}),
          len(estrutural))
print("distintos_candidatos", len({pk for pares in estrutural_por_mes.values()
                                  for pk, _ in pares}))
# Ordem nula pode refletir falta de trilha. Confirmar o dono desses casos.
```

```python
# COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA — e cotejo de acervo usado abaixo.
# Sessão de leitura já aberta. Execução em prod [nao verificado].
# app/folha/models.py:75,86,96,143; app/folha/export.py:568,661; app/folha/services/vigia_txt.py:120
from collections import Counter

from colaboradores.models import Colaborador, Empresa
from folha.export import competencia_entregue, hash_do_txt, validar_layout_dominio
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import _desmontar, diff_de_linhas


def cotejar(emp, mes, devido, ids=None, rubricas=()):
    # devido[pk_export] = linhas esperadas pela regra e pelo cadastro da entrega,
    # inclusive a obrigação de inclusão. [] = vazio verificado. Chave ausente = pendente.
    regs = list(ExportacaoDomino.objects.filter(
        empresa=emp, ano=2026, mes=mes
    ).order_by("gerado_em", "pk"))
    escopo = (emp.pk, mes)
    if not regs:
        print(*escopo, "sem_registro_no_acervo", "[nao verificado]")
        return
    vigente = competencia_entregue(emp.pk, mes, 2026, registro=True, exportacoes=regs)
    if vigente is None:
        print(*escopo, "sem_vigente", "ultimo_revogado", regs[-1].invalidada_em is not None)

    mats = {pk: str(cod or "").strip().zfill(10) for pk, cod in
            Colaborador.objects.filter(empresa=emp).values_list("pk", "codigo_dominio")}
    freq = Counter(mats.values())
    por_mat = {m: pk for pk, m in mats.items()
               if len(m) == 10 and m.isascii() and m.isdecimal()
               and m != "0" * 10 and freq[m] == 1}
    alvos = set(por_mat) if ids is None else {m for m, pk in por_mat.items() if pk in ids}
    if ids is not None and len(alvos) != len(ids):
        print(*escopo, "alvos_sem_matricula_univoca", len(ids) - len(alvos),
              "[nao verificado]")

    for reg in regs:
        chave = (*escopo, reg.pk, "vigente" if vigente and reg.pk == vigente.pk else "historico")
        antigo = reg.conteudo or ""
        if not antigo and reg.total_linhas:
            print(*chave, "sem_conteudo", "[nao verificado]")
            continue
        if not reg.hash_sha256 or hash_do_txt(antigo) != reg.hash_sha256:
            print(*chave, "prova_ausente_ou_hash_divergente", "[nao verificado]")
            continue
        novo = devido.get(reg.pk)
        if novo is None:
            print(*chave, "sem_devido_historico_validado", "[nao verificado]")
            continue
        linhas = antigo.splitlines()
        if validar_layout_dominio(linhas) or validar_layout_dominio(novo):
            print(*chave, "layout_invalido", "[nao verificado]")
            continue
        av, ad, desconhecidas_a, orfas_a = _desmontar(linhas)
        nv, nd, desconhecidas_n, orfas_n = _desmontar(novo)
        if desconhecidas_a or desconhecidas_n or orfas_a or orfas_n:
            print(*chave, "linhas_sem_chave", "[nao verificado]")
            continue
        usados = {m for m, r in av.keys() | nv.keys() if not rubricas or r in rubricas}
        if ids is None and usados - alvos:
            print(*chave, "matriculas_sem_pk_univoco", len(usados - alvos),
                  "[nao verificado]")
        dif = diff_de_linhas("\r\n".join(linhas), novo)
        deltas = [(por_mat[d["matricula"]], d["rubrica"], d["valor_vigente"], d["valor_hoje"])
                  for d in dif["por_chave"]
                  if d["matricula"] in alvos and (not rubricas or d["rubrica"] in rubricas)]
        datas = {(por_mat[m], dia) for m, rub in ad.keys() | nd.keys()
                 if m in alvos and (not rubricas or rub in rubricas)
                 for dia in (Counter(ad.get((m, rub), ())) -
                             Counter(nd.get((m, rub), ()))).keys()}
        datas.update((por_mat[m], dia) for m, rub in ad.keys() | nd.keys()
                     if m in alvos and (not rubricas or rub in rubricas)
                     for dia in (Counter(nd.get((m, rub), ())) -
                                 Counter(ad.get((m, rub), ()))).keys())
        afetados = {pk for pk, _, _, _ in deltas} | {pk for pk, _ in datas}
        print(*chave, "colabs_com_delta", len(afetados), "dias_identificados_no_txt",
              len(datas), "rubricas_vigente_devido", deltas)


# Corrige a seleção de versões da t1. Validar a inclusão para cada entrega
# pela porta e pelas rubricas devidas antes de preencher `devido_col30`.
# app/folha/export.py:819,869; app/folha/services/vigia_txt.py:136
def sonda_col30(devido_col30):
    col = Colaborador.objects.select_related("empresa").get(pk=30)
    for mes in (10, 11):
        cotejar(col.empresa, mes, devido_col30, ids={col.pk})
```

```python
# COL369-TRES-RESTANTES — usar as oito datas do diagnóstico t1.
# O devido usa o marco e o vínculo histórico conferido. app/ponto/juiz_batida.py:217; app/docs/BACKLOG.md:1307
def sonda_col369(devido_col369):
    col = Colaborador.objects.select_related("empresa").get(pk=369)
    for mes in (10, 11):
        cotejar(col.empresa, mes, devido_col369, ids={col.pk})
```

```python
# GRADE-09-PAUTA — usar o resultado do ensaio da grade em leitura.
# pares_ensaio[(empresa, mes)] = pares (colab, dia) que movem ata ou minutos.
# app/docs/BACKLOG.md:1089; app/ponto/services/fechamento.py:627,647
def sonda_grade(devido_ensaio, pares_ensaio, meses=(9, 10, 11)):
    for mes in meses:
        for emp in Empresa.objects.all():
            pares = pares_ensaio.get((emp.pk, mes))
            if pares is None:
                print(emp.pk, mes, "sem_ensaio_da_grade", "[nao verificado]")
                continue
            ids = {pk for pk, _ in pares}
            print(emp.pk, mes, "grade", len(ids), len(pares))
            if ids:
                cotejar(emp, mes, devido_ensaio, ids=ids)
```

```python
# INTERMITENTE-K-FORA-DO-DNA — aplicar aos pares do cenário c1.
# larguras[(empresa, mes)] = {(colab, dia): (largura_viva, largura_historica_confirmada)}.
# O devido é o resultado para os dias em que o k histórico muda a ata ou a porta.
# app/escala/utils.py:1483,1698; app/ponto/services/fechamento.py:1245; app/docs/BACKLOG.md:1712
def sonda_intermitente(candidatos, larguras, devido_intermitente):
    for (empresa, mes), pares in candidatos.items():
        medidas = larguras.get((empresa, mes), {})
        afetados = {par for par in pares & medidas.keys() if medidas[par][0] != medidas[par][1]}
        faltam = pares - medidas.keys()
        ids = {pk for pk, _ in afetados}
        print(empresa, mes, len(ids), len(afetados), "dias_sem_k_historico", len(faltam))
        if ids:
            cotejar(Empresa.objects.get(pk=empresa), mes, devido_intermitente, ids=ids)
```

```python
# JANELA-DO-NOTURNO-CRAVADA — dias[(empresa, mes)] contém só os pares
# cujo adicional muda entre a faixa fixa e a cláusula vigente conferida.
# Chave ausente sinaliza faixa ou cobertura pendente. app/docs/BACKLOG.md:1832
# app/core/regua_cct.py:231; app/ponto/motor_calculo_v2.py:82; app/folha/export.py:461
from folha.export import _rubricas_map


def sonda_janela(dias, devido_faixa):
    empresas = list(Empresa.objects.filter(regime_trabalhista="cct"))
    todos = set()
    completos = True
    for mes in (10, 11):
        pares_mes = set()
        for emp in empresas:
            pares = dias.get((emp.pk, mes))
            if pares is None:
                completos = False
                print(emp.pk, mes, "sem_medida_pela_faixa_vigente", "[nao verificado]")
                continue
            pares_mes.update(pares)
        ids = {pk for pk, _ in pares_mes}
        todos.update(ids)
        print(mes, "colabs", len(ids), "dias", len(pares_mes))
    print("distintos_medidos", len(todos), "cobertura", completos)
    if len(todos) < 10:
        for mes in (10, 11):
            for emp in empresas:
                ids = {pk for pk, _ in dias.get((emp.pk, mes), ())}
                rubrica = _rubricas_map(emp).get("adicional_noturno")
                if ids and rubrica:
                    cotejar(emp, mes, devido_faixa, ids=ids,
                            rubricas=(rubrica.codigo_fopag.zfill(4),))
                elif ids:
                    print(emp.pk, mes, "sem_mapeamento_atual", "[nao verificado]")
```

```python
# JUIZ-DE-DONO-DO-DIA — dentro do laço empresa/mês, com os `pares` da t1.
# app/escala/services/cadastro_realidade.py:1245; app/docs/CORTES.md:623
if pares:
    print(emp.pk, mes, "sem_dono_na_lista", len({pk for pk, _ in pares}), len(pares))
    cotejar(emp, mes, devido_apos_conferir_os_dias, ids={pk for pk, _ in pares})
```

```python
# JV1-MERGE-FILA — só F1, F3 e F4. Os pares vêm do antes/depois
# dos leitores existentes no mesmo recorte. app/docs/BACKLOG.md:2774
# app/ponto/services/fechamento.py:799,859; app/ponto/services/espelho.py:1065
def sonda_jv1(pares_por_fatia, devido_feriado, empresas_da_frota):
    for emp in empresas_da_frota:
        rubricas = tuple(r.codigo_fopag.zfill(4) for evento, r in _rubricas_map(emp).items()
                         if evento in {"hora_extra_feriado_diurna", "hora_extra_100_diurna"})
        for mes in (10, 11):
            pares_medidos = set()
            for fatia in ("F1", "F3", "F4"):
                pares = pares_por_fatia.get((emp.pk, mes, fatia))
                if pares is None:
                    print(emp.pk, mes, fatia, "[nao verificado]")
                    continue
                pares_medidos.update(pares)
                print(emp.pk, mes, fatia, len({pk for pk, _ in pares}), len(pares))
            if pares_medidos and rubricas:
                cotejar(emp, mes, devido_feriado, ids={pk for pk, _ in pares_medidos},
                        rubricas=rubricas)
```

```python
# O147 — 09 é o caso original. 10/11 são o recorte análogo da t1.
# app/docs/BACKLOG.md:1585; app/folha/export.py:400,463
def sonda_o147(devido_8069_tres):
    empresas = {}
    for pk, empresa in Colaborador.objects.filter(pk__in=(414, 418, 438)).values_list(
        "pk", "empresa_id"
    ):
        empresas.setdefault(empresa, set()).add(pk)
    for empresa, ids in empresas.items():
        for mes in (9, 10, 11):
            cotejar(Empresa.objects.get(pk=empresa), mes, devido_8069_tres,
                    ids=ids, rubricas=("8069",))
```

```python
# O179 — no laço por colaborador da t1, após montar `datas_pareadas` e `turnos`.
# Acumular pares_com_horas uma vez por empresa/mês. app/ponto/turnos.py:1864; app/docs/BACKLOG.md:1618
pares_com_horas.update(
    (c.pk, dia) for dia in datas_pareadas
    if (realizado_do_dia(c, dia, turnos=turnos).minutos or 0) > 0
)
# Ao fim do laço da empresa, com os dias julgados pela origem:
if pares_com_horas:
    ids = {pk for pk, _ in pares_c

[truncado em 20000 de 22557 caracteres]

## 11/12 20:36 · sessao f216aa64c16e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: Code conferir e despachar a10 para os tres leitores e registrar a lacuna da autopsia | onde: app/ponto/management/commands/diff_calculador.py:312

**lei: lacuna no pareamento da autópsia A9.** Qual entrada de 20/11 fecha com a saída de 00:00 de 21/11? Os dois resultados em exame são **60/360 min** no gabarito anterior e **360/360 min** no juiz atual. A diferença é de **300 min em 20/11**, com **0 min de diferença em 21/11**. Incidência e efeito financeiro em produção [nao verificado]. `app/ponto/tests/test_dia_da_batida_resto35a3.py:98` · `x_a9_r.md:9` · `CLAUDE.md:180–190`

**DECIDIDO PELA LEI L-025, L-085, L-099, L-110 e CLAUDE.md §7b: (i) CONTINUAR com o mesmo escopo | contestável.** O segundo LAÇO disparou pelo mesmo arquivo no `onde`, de `:310` para `:312`, com **4 → 4**. Há **convergência estrutural parcial**. A9 mostrou a cura dos quatro cenários originais. O DIFF revelou perda de uma resposta que a porta já dava. O cartório revelou outro ramo da mesma impressão. O novo gabarito surgiu da troca de pareador. O P13 já constava no inventário de A6 e no escopo do RESTO-35, embora tenha ficado fora dos bloqueios nomeados no primeiro LAÇO. São três correções delimitadas nos leitores e uma pendência de certificação. O Code confere e registra a decisão antes de abrir a10. `x_verif_a6_r.md:1` · `x_verif_a9_r.md:9–18` · `x_verif_a9_r.md:28` · `x_laco_a6_r.md:1` · `x_aval_1750.txt:1` · `app/docs/LEIS.md:76` · `app/docs/LEIS.md:117` · `app/docs/LEIS.md:122` · `app/docs/LEIS.md:136` · `CLAUDE.md:191–208`

**Donos e integração.** O sítio P13 em `_plantio_na_hora_do_slot` pertence ao **RESTO-35**. O BUG-PLANTIO-NOTURNO-MAIS-1 do `D+2` foi absorvido na E1, e SAIDA-NOTURNA-NO-DIA-CERTO tem o recorte da lâmpada do espelho. O veto literal a **meia migração** em `BACKLOG.md:2504` pertence à COMPETENCIA-PAGA-UM-JUIZ. Para a DIA, cada `J` vivo mantém a célula vermelha. O aceite da mãe exige `DIVIDA_DIA_DA_BATIDA = 0` e célula verde no mesmo commit de integração. A autópsia fica nesta fatia como leitora. A decisão na origem do par cabe à fatia PAR de **MOTOR-LE-O-TURNO**. Os sítios do motor `:2663` e `:2691` têm, respectivamente, os donos nº 37 e nº 38, **MOTOR-LE-O-TURNO** e **VAO-DA-JORNADA-JUIZ**, para escrita depois do comboio. A retirada do oráculo tem pouso próprio pelo aval APOSENTA-ORACULO. `x_aval_1750.txt:1` · `app/docs/BACKLOG.md:1913` · `app/docs/BACKLOG.md:2262` · `app/docs/BACKLOG.md:2379` · `app/docs/BACKLOG.md:2504` · `app/docs/BACKLOG.md:2510` · `app/docs/BACKLOG.md:2581` · `app/core/contratos_estruturais.py:224–231` · `x_aval_motor_2663.txt:2` · `x_aval_aposenta.txt:1`

## PARADA 3 — candidatas lidas

- **L-025, L-085 e L-087.** A primeira define quais marcas entram na apuração. A segunda atribui o dia depois de identificado o turno. A terceira tira o papel da ata contra o DNA congelado. A amostra A9 foi alimentada sem vínculo, DNA ou ata que resolvessem qual entrada fecha com a saída de meia-noite. `app/docs/LEIS.md:76` · `app/docs/LEIS.md:117` · `app/docs/LEIS.md:119` · `app/ponto/tests/test_dia_da_batida_resto35a3.py:98` · `app/ponto/tests/dia_batida_c1_apoio.py:115–145`
- **CLT, CCT e cortes de pareamento.** O art. 66, no corte PAR-PELO-TURNO V3, trata do vão entre jornadas. Os arts. 71 e 74 §2 tratam de intervalo e registro. A L-115 trata da última marca depois de pausa fechada, condição ausente na amostra. O corte C.1 sobre a primeira marca não consumida é para intermitente sem âncora. O corte JUIZ-DO-PAR-DUAS-ENTRADAS trata da unificação da autoridade e de casos próprios. O teste B28 exige determinismo com PKs no mesmo segundo, sem fixar o par desta amostra. CCT aplicável com cláusula para o caso [nao verificado]. `app/docs/PROMPTS.md:2829` · `app/docs/LEIS.md:80` · `app/docs/LEIS.md:153` · `app/ponto/turnos.py:690–700` · `app/ponto/turnos.py:3050` · `app/docs/CORTES.md:469` · `app/docs/CORTES.md:665` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:478–497`
- **Custo das duas respostas.** Certificar **60/360** exige fundamento independente para o resultado do agrupador retirado. Certificar **360/360** exige fundamento para deixar 17:00 aberta e fechar 18:00–00:00. A LEI-AKITA 2 sustenta a leitura do juiz pela autópsia. A L-110 exige a regra que sustenta o número, e a L-117 reserva eventual lei nova ao corte literal. A pendência do número fica aberta enquanto os três leitores seguem. `x_brief_a9.md:5` · `x_a9_r.md:9` · `CLAUDE.md:14–16` · `CLAUDE.md:180–190` · `app/docs/LEIS.md:136` · `app/docs/LEIS.md:138`

## MENOS-E-MAIS e ENTRADA-DE-OBRA

Os quatro itens são da obra em curso. A ENTRADA-DE-OBRA exige medir colaboradores e dias e verificar dinheiro errado já exportado para abrir **obra nova**, inclusive a partir de LAÇO. Para cada item abaixo, essas três medidas em produção ficam [nao verificado]. `CLAUDE.md:162–167` · `CLAUDE.md:220–225` · `x_verif_a9_r.md:9–28`

| Bloqueio | Já faz, quanto afeta na sonda e onde cabe a cura |
|---|---|
| **1. DIFF** | A porta já devolve o dia colapsado e declara a noturna em `nao_decide`. O comando perdeu a resposta de **1 dia**, com **1,00 h injetada** no lado motor e falso delta de **−1,00 h**. Consumir a resposta completa na origem do relatório. Trava de cadastro não recupera a resposta descartada. `x_verif_a9_r.md:14` · `app/ponto/calculador/alimentacao.py:533–545` · `app/ponto/management/commands/diff_calculador.py:312` |
| **2. Cartório** | O classificador já decide com o piso. A impressão omite o insumo em **1 célula com zero previsto**, que fica `concorde`, `pulados=1`. Registrar na impressão o efeito da adoção que a classificação lê, no horizonte vigente, retirando o filtro parcial. Uma trava de cadastro não invalida o carimbo. `x_verif_a9_r.md:11` · `app/ponto/services/cartorio.py:317` · `app/ponto/services/cartorio.py:1635` · `app/ponto/supra_juiz.py:314` · `app/ponto/supra_juiz.py:505` |
| **3. P13** | O juiz já responde pela PK. Em **1 pergunta e 2 candidatas**, a janela civil elege a PK 1 de 19/11 para o turno de 20/11. Usar o dia julgado para a escolha, com a janela apenas para carregar candidatas. Validação de cadastro não resolve a escolha entre as duas marcas. `x_verif_a9_r.md:18` · `app/chamados/juizes.py:279–292` · `app/chamados/juizes.py:850–852` · `app/ponto/turnos.py:3036–3041` |
| **4. Autópsia** | O comando já lê o juiz. A dúvida abrange **1 amostra, 2 dias e 300 min** de diferença no primeiro dia. Manter o leitor simples e levar a pergunta à origem do pareamento. A sonda não dá base para trava de cadastro. `x_verif_a9_r.md:28` · `app/ponto/management/commands/e6_piso_autopsia.py:67` · `app/docs/BACKLOG.md:2510` |

## Delta do contrato a10

1. **DIFF** — Em `diff_calculador.py`, consumir todos os dias de `rubricas_por_dia`, inclusive o dia colapsado ausente de `v.minutos`. Com **1,00 h** noturna injetada, exigir `cego_horas_noturnas=1`, zero divergência noturna na saída e no CSV, e exclusão da rubrica em `--contra-gravado`. Mutante que volta a percorrer só `v.minutos` cai nessas asserções. `app/ponto/management/commands/diff_calculador.py:312` · `app/ponto/management/commands/diff_calculador.py:518–543` · `app/ponto/management/commands/diff_calculador.py:573–586` · `x_verif_a9_r.md:14`
2. **Cartório** — Em `cartorio.py`, provar pela lavra normal, sem `forcar`: primeira viva **S 06:00 de 21/11**, piso julgado **20/11**, célula de trabalho sem vínculo válido e **0 previsto**. Exigir `PREVISTO_COM_DIA_INDEFINIDO` e `pulados=0` na primeira passagem, `pulados=1` na repetição. Mutante que restaura o filtro de previsto positivo cai na asserção da primeira lavra. `app/ponto/services/cartorio.py:1635` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:169` · `app/ponto/supra_juiz.py:505` · `x_verif_a9_r.md:11`
3. **P13** — Em `chamados/juizes.py`, provar pelo retorno de materialização que `hora` do turno **20/11**, slot **21/11 06:00**, retorna `(True, 'slot_vinculada', 2)` com PKs julgadas em **19/11 e 20/11**. Com só a PK 1, exigir ausência de `slot_vinculada`. Em `data_hora`, manter a PK 2 pelo instante declarado. Mutante que escolhe pela janela civil e PK cai na asserção do retorno. `app/chamados/juizes.py:279–292` · `app/chamados/juizes.py:841–852` · `x_verif_a9_r.md:18`
4. **Autópsia** — Em `test_dia_da_batida_resto35a3.py` e na prova A8, manter a verificação do leitor com **120/120** e **120/0 min, aberto só em 21/11**. O mutante do agrupador local cai na asserção do detalhe. Para baixar o quarto item, exigir fonte escrita que escolha o par das PKs simultâneas e RED pela asserção do par e dos minutos dessa regra. `app/ponto/tests/test_dia_da_batida_resto35a3.py:92–107` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:161–166` · `app/docs/LEIS.md:136`
5. **Baixa e guarda** — **4 → 1** após as três provas pela entrada normal, cada uma com RED no HEAD e mutante com falha na asserção esperada, sem erro anterior. **1 → 0** só após a prova do par pela regra. Preservar os controles A8, `motor_calculo_v2.py` e o registro de juízes intocados, **09/2026 com zero escrita**, `GUARDA_COMPETENCIA` intacta e rito de mão única antes do pouso. O texto específico de EC141-PA9-PA10 fica [nao verificado]. `app/docs/PROMPTS.md:3225` · `CLAUDE.md:153–161` · `CLAUDE.md:176–179` · `app/ponto/services/fechamento.py:37–44` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:252` · `x_aval_motor_2663.txt:2`

Os **236 OK e 7/7 mutantes** são do recibo A9. Nos três arquivos conferidos por hash, a cópia local tem os blobs de partida do patch. Por isso, as linhas e os resultados específicos de A9 acima vêm dos anexos. Identidade Git independente da candidata, suíte integral e execução em produção [nao verificado]. `x_red_a9.txt:1–8` · `x_diff_codigo.patch:1` · `x_verif_a9_r.md:3` [nao verificado]

## 11/12 20:36 · sessao 2b64d27f8da4 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code decidir o contrato de calcular_mes sem tipo de escala | onde: app/ponto/services/fechamento.py:1051

**Dois chamadores de produção passam `tipo_escala=None`.** Isso aciona a parada do item 3.

- **Fechamento mensal.** `recalcular_fechamento_mes` passa `None` explicitamente na segunda apuração, para dias com batidas que ficaram fora da cobertura das fatias de vínculo. `app/ponto/services/fechamento.py:1015` · `app/ponto/services/fechamento.py:1050` · `app/ponto/services/fechamento.py:1051`
- **Espelho.** `autoridade_do_periodo` usa `None` quando falta vínculo e chama `calcular_mes` no ramo sem escalas na janela. Nesse ramo, também monta o motor sem tipo de escala. `app/ponto/services/espelho.py:1099` · `app/ponto/services/espelho.py:1100` · `app/ponto/services/espelho.py:1145` · `app/ponto/services/espelho.py:1204` · `app/ponto/services/espelho.py:1216`

Dois comandos de diagnóstico também podem passar `None`. `diff_extrato_parcial` usa esse valor na ausência de escala ativa. `diff_espelho_alimentacao` o encaminha quando há vínculo no período e falta escala ativa. `app/relatorios/management/commands/diff_extrato_parcial.py:39` · `app/relatorios/management/commands/diff_extrato_parcial.py:68` · `app/ponto/management/commands/diff_espelho_alimentacao.py:58` · `app/ponto/management/commands/diff_espelho_alimentacao.py:97` · `app/ponto/management/commands/diff_espelho_alimentacao.py:102`

Quando o motor também foi criado sem escala, `calcular_mes` grava `None` em `_escala_do_calculo`. Se a supressão exceder a tolerância e o fluxo chegar ao publicador, a leitura direta da flag levanta `AttributeError`. Ocorrência e impacto em produção [nao verificado]. `app/ponto/motor_calculo_v2.py:916` · `app/ponto/motor_calculo_v2.py:2547` · `app/ponto/motor_calculo_v2.py:2586` · `app/ponto/motor_calculo_v2.py:2123` · `app/ponto/motor_calculo_v2.py:2126` · `app/ponto/motor_calculo_v2.py:4047`

**Pontualidade.** Os três casos de `test_motor.py` usam `EscalaFake`, que tem os horários da jornada e carece de `marcos_do_dia`. O julgador devolve o período antes de apurar atraso e saída antecipada quando esse método falta. A sonda da p21 registrou que declarar os marcos da própria figura fez os três casos passarem com as asserções originais. `app/ponto/tests/test_motor.py:23` · `app/ponto/tests/test_motor.py:876` · `app/ponto/tests/test_motor.py:885` · `app/ponto/tests/test_motor.py:987` · `app/ponto/motor_calculo_v2.py:2359` · `app/ponto/motor_calculo_v2.py:2363` · `x_p21_r.md:31`

**Entrega da volta.** O recorte `git diff --name-only HEAD -- ponto/tests folha/tests`, executado em `app/`, saiu vazio. A parada veio antes da edição do gabarito e dos dublês. A cópia segue no hash do brief, sem commit. A suíte, o RED e o mutante [nao verificado]. `app/ponto/tests/test_intervalo_universal.py:65` · `app/ponto/tests/test_par_pelo_turno_p1.py:24`

**Mutante proposto para a retomada.** Retirar a condição `intervalo_indenizavel is True` e executar incondicionalmente o corpo após a guarda de tolerância. O caso de duração com flag falsa passaria a publicar 60 minutos indenizados e deveria cair na asserção de `0.0` da L-031. Execução do mutante [nao verificado]. `app/ponto/motor_calculo_v2.py:2123` · `app/ponto/motor_calculo_v2.py:2126` · `app/ponto/tests/test_intervalo_universal.py:60` · `app/docs/LEIS.md:79`

Mensagem de commit proposta para quando o censo estiver concluído. [nao verificado]

```text
Alinha os testes de intervalo ao cadastro da escala [nao verificado]

OBRA: PAR-PELO-TURNO
quem-mais-le: 12x36 em app/ponto/motor_calculo_v2.py:3145, Partido em app/ponto/motor_calculo_v2.py:3357 e Comercial em app/ponto/motor_calculo_v2.py:3599
LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2126, testemunha=app/docs/LEIS.md:79, RED proposto=app/ponto/tests/test_intervalo_universal.py:60, padrao=Characterization Test
```

## 11/12 20:34 · sessao 1db05a154c04 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Deixei a candidata c68 na cópia, com as curas, os REDs, 12 patches de mutantes e a mensagem de commit proposta. [Laudo e correções do brief](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:1) [nao verificado]

- **Produção.** A identidade da lavra passou a representar os carimbos em UTC antes do hash. A função real preservou o hash da foto que já estava em UTC. A absolvição passou a relançar o primeiro erro ao savepoint da unidade. [Identidade](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/ponto/portas/celula.py:1153) · [Absolvição](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/reconciliador.py:1282) [nao verificado]
- **Testes.** O recorte em memória passou com **98/98**, incluindo **47/47** de cadastro futuro. Os dois novos selos falharam sobre a c66 e rejeitaram M11, que restaura o offset local no hash, e M12, que volta a acumular o erro e continuar. M07–M09 também foram rejeitados em memória. Os dez mutantes da c66 continuam aplicáveis. [Execução e mutantes](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:36) [nao verificado]
- **Pendente de Code e opus.** Os módulos ORM pararam no import do Django. O verde dos quatro REDs e do C20, a corrida e o consumo financeiro real ficam **[nao verificado]**. O laudo registra também um selo fora do censo que espera o segundo chamado resolvido após a falha do primeiro, em divergência com o rollback da unidade. [Pendências](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:39) [nao verificado]

## 11/12 20:31 · sessao cf04600480e7 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: decidir o gabarito da duracao com flag falsa e retomar o censo de fixtures | onde: app/ponto/tests/test_intervalo_universal.py:65

O teste declara `intervalo_indenizavel=False` e exige **60 min indenizados**. A sonda retornou **0 min**, conforme a L-031 e o aval 2130 (c). Apliquei a condição de parada. O único arquivo escrito foi o [laudo x_p21_r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/x_p21_r.md:1), com os dublês encontrados e a mensagem de commit. `app/ponto/tests/test_intervalo_universal.py:60` · `app/docs/LEIS.md:79` · `x_aval_2130.txt:1`

Em memória, o C9 da p1 e a colisão da p3 passaram com `False` na fixture compartilhada. O mutante retirou a declaração da flag e reproduziu `AttributeError` nos dois. `app/ponto/tests/test_par_pelo_turno_p1.py:24` · `app/ponto/tests/test_par_pelo_turno_p1.py:133` · `app/ponto/tests/test_par_pelo_turno_p3.py:114`

O Django parou antes da coleta por falta de `django.core`. Censo completo, suíte e certificação por Code e Opus [nao verificado]. `app/manage.py:11`

## 11/12 20:31 · sessao 780cb6ba5a08 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: corrigir o DIFF, a impressão do cartório e o P13 e justificar o gabarito da autópsia pela regra | onde: app/ponto/management/commands/diff_calculador.py:312

Os **28 blobs** da cópia conferem com os prefixos finais do diff fornecido. Rodei **209 testes em memória**, com `SimpleTestCase` substituído por `unittest.TestCase` nos selos. Reapliquei em memória os **7 mutantes de A8**. Cada um causou uma falha de asserção e zero erros. Os **236 testes** são o recibo anexado. Identidade Git do commit, comparação independente com a main, suíte Django CI inteira e efeito em produção [nao verificado]. `diff_resto35.patch:1` · `x_red_a9.txt:1` · `app/chamados/tests/e4_catracas.py:4` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:114`

## 1. Os quatro bloqueios de A6

| Bloqueio | Reprodução na cópia |
|---|---|
| **DIFF padrão** | **A troca de dia foi curada.** Com escala 22–06 e marcas 00:10–02:10 de 21/11, o juiz atribuiu o par a 20/11. Rodei o comando com resultado de autoridade alimentado em memória e rubricas reais. O total saiu **2,00 h × 2,00 h, delta zero**. Duas entradas simultâneas aparecem no `MAPA`, com **1 h em cada dia**, e a projeção isolada dá **2 h em 20/11**, com `KeyError(id(periodo))` ao retirar a chave. `app/ponto/management/commands/diff_calculador.py:173` · `app/ponto/management/commands/diff_calculador.py:218` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:115` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:135` |
| **Autópsia** | **Curada na origem como leitora.** Com os dois pares completos, **120/120 min** em 20–21/11. Retirando a S das 06:00, **120/0 min**, com abertura só em 21/11. O comando consome `turnos_do_colab` e `realizado_dos_turnos`, com corte no instante do ato. `app/ponto/management/commands/e6_piso_autopsia.py:67` · `app/ponto/turnos.py:716` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:161` |
| **Cartório e adesão** | **Piso unificado, impressão incompleta.** Com a primeira marca retratada e a primeira viva S às 06:00 de 21/11, o juiz deu piso **20/11**. No caso original, a lavra passou de `FURO_PRE_ADOCAO` para `FURO_SEM_COBRANCA` e pulou a repetição. Em outra sonda, com célula de trabalho sem vínculo válido e grade com **zero previsto**, o mesmo deslocamento do piso deixou a célula em `concorde`, com `pulados=1` e impressão idêntica. Forçando o mesmo ato, saiu `PREVISTO_COM_DIA_INDEFINIDO`. O classificador usa pré-adoção nesse ramo e a impressão exige previsto positivo. **Bloqueio.** `app/ponto/services/adesao.py:28` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:169` · `app/ponto/services/cartorio.py:1635` · `app/ponto/services/cartorio.py:1666` · `app/ponto/supra_juiz.py:211` · `app/ponto/supra_juiz.py:505` |
| **Grade** | **Corrida original curada na sonda.** A primeira leitura trouxe uma S civil de 21/11 julgada em 20/11. O ato teve **1 candidato, piso 20/11** e entregou a mesma PK à montagem. No ato seguinte, a PK retratada deu **0 candidatos por batida**. Houve duas consultas simuladas para dois atos. O teste usa o juiz e a carga reais e substitui a montagem final. `app/ponto/management/commands/reconciliar_grade.py:83` · `app/ponto/management/commands/reconciliar_grade.py:126` · `app/ponto/turnos.py:3372` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:211` |

**Outro bloqueio no DIFF.** A porta de rubricas inclui o dia de um par colapsado pelo bloqueio de HE. O comando percorre só `v.minutos` e perde a resposta desse dia, inclusive `nao_decide`. Com juiz, núcleo e regra de rubricas reais e **1 h noturna injetada no lado comparado**, reproduzi `motor 1.00 x calc 0.00` e delta **−1,00 h**, embora a porta tivesse declarado a rubrica sem entrada. O fechamento consome a resposta inteira da porta. A sonda demonstra o erro do comparador. Ocorrência dessa combinação no motor em produção [nao verificado]. `app/ponto/calculador/alimentacao.py:543` · `app/ponto/calculador/regras.py:731` · `app/ponto/management/commands/diff_calculador.py:312` · `app/ponto/management/commands/diff_calculador.py:397` · `app/ponto/management/commands/diff_calculador.py:407` · `app/ponto/services/fechamento.py:1480`

## 2. Derivações restantes

- **P13, bloqueio dentro do escopo.** Para pergunta `hora` do turno de 20/11, com slot às 06:00 de 21/11, dei ao leitor duas plantadas vinculadas às 06:00 de dias consecutivos. O juiz real atribuiu a PK 1 a **19/11** e a PK 2 a **20/11**. O leitor escolheu a **PK 1** pela janela civil e pela ordem de PK. O controle `data_hora` escolheu a PK 2. O chamador aceita a escolha como `slot_vinculada`. `x_aval_1750.txt:1` · `app/chamados/juizes.py:279` · `app/chamados/juizes.py:292` · `app/chamados/juizes.py:850` · `app/ponto/turnos.py:3036`
- **Nos caminhos tocados**, o núcleo ainda agrupa pela data civil quando chamado sem `pares`, caminho de `InsumosDoDono` com pouso próprio. As APIs mantêm o contador civil de presença e o cartório usa a vizinhança civil na impressão. O desvio e o propositor usam o dia julgado para selecionar as PKs, mas continuam fazendo casamento próprio com os marcos. O inventário local tem **173 registros, 36 `J`**, e a célula da obra segue vermelha. `app/ponto/calculador/nucleo.py:226` · `app/ponto/management/commands/e6_oraculo.py:153` · `x_aval_aposenta.txt:1` · `app/api/views.py:303` · `app/api/views_core.py:289` · `app/ponto/services/cartorio.py:1584` · `app/chamados/services/desvio_escala.py:75` · `app/ponto/propositor.py:360` · `app/ponto/tests/test_contract_no_batida_date.py:414` · `app/ponto/tests/test_contract_no_batida_date.py:570`

## 3. Gabaritos de A8 e A9

| Caso | Veredito |
|---|---|
| **A8** | Os casos novos de DIFF, autópsia par/aberto, cartório e grade codificam as respostas fixadas no LAÇO. A prova isolada da folga e o controle da partição distinguem onde a chave ausente falha. O controle de setembro já era verde na base. `x_laco_a6_r.md:28` · `x_a8_r.md:24` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:115` |
| **A9 — O66** | Ajuste de dublê pela regra. Passa a usar `batidas_apuraveis`, preservando o gabarito `nunca_bateu` quando toda a amostra é retratada. `app/chamados/tests/test_o66_classe_c_memoria.py:113` · `app/chamados/tests/test_o66_classe_c_memoria.py:349` · `app/ponto/turnos.py:3167` |
| **A9 — medida do par** | Baixa real do inventário. Medi **8 pareadores, A1=5, 50 derivações e B1=47**. A saída do agrupador da autópsia explica `9→8` e `6→5`. A catraca continua exigindo igualdade e o sítio foi retirado do registro e da contagem. `app/ponto/management/commands/e6_piso_autopsia.py:67` · `app/core/medida_turno_do_par.py:425` · `app/core/tests/test_medida_turno_do_par.py:134` · `app/core/tests/test_medida_turno_do_par.py:194` · `app/core/tests/test_medida_turno_do_par.py:254` · `app/core/tests/test_medida_turno_do_par.py:482` |
| **A9 — autópsia, PKs simultâneas** | **O gabarito numérico mudou de 60/360 para 360/360.** Reproduzi o valor novo. Ele confirma que a autópsia segue o juiz atual. O laudo A9 deriva o número do pareamento observado, com 17:00 aberta e 18:00–00:00 fechada. A L-085 decide o dia depois de identificado o turno. A regra que escolhe esse par para a amostra está [nao verificado]. **Bloqueio de certificação pela L-110**, com o pareamento do motor fora do escopo. `app/ponto/tests/test_dia_da_batida_resto35a3.py:98` · `x_a9_r.md:9` · `app/docs/LEIS.md:117` · `app/docs/LEIS.md:136` · `x_aval_motor_2663.txt:2` |

No diff acumulado, os dois casos de `test_calculador_regras.py` preservam **502 min** e **zero para o aberto**, fornecendo `d0` na entrada. Os dois casos E6 mudam o contrato técnico para `ValueError` em pares sem dia. A exigência de dia explícito está implementada e remove a atribuição civil nesse caminho. Aval específico para o tipo da exceção [nao verificado]. A reclassificação do par-relâmpago como carga física tem lastro no fluxo, pois a candidatura e a lavra usam o dia devolvido por `par_completo`. `app/ponto/tests/test_calculador_regras.py:171` · `app/ponto/tests/test_calculador_regras.py:187` · `app/ponto/tests/test_e6_oraculo_julga_impar.py:172` · `app/ponto/calculador/nucleo.py:124` · `app/ponto/management/commands/detectar_par_relampago.py:178` · `app/ponto/tests/test_contract_no_batida_date.py:540`

## 4. Quem mais lê e o que pode mudar

| Leitor | Efeito verificável pelo código |
|---|---|
| **`commands/supra_juiz.py`, retroativo e cartório** | São os três consumidores diretos do piso. Uma primeira viva noturna pode mover um dia de pré-adoção para dia em operação, alterar o placar do supra e habilitar o filtro do retroativo. O `--executar` do supra decide a retratação pela lavra. Batida, chamado e cron acionam o cartório. `app/ponto/management/commands/supra_juiz.py:118` · `app/ponto/management/commands/supra_juiz.py:185` · `app/ponto/management/commands/supra_juiz.py:201` · `app/ponto/management/commands/emitir_furo_retroativo.py:100` · `app/ponto/signals.py:105` · `app/chamados/signals.py:230` · `app/config/crons.py:616` |
| **Fechamento e núcleo** | O fechamento lê a mesma projeção de folga. Uma chave ausente pode trocar uma rubrica datada civilmente por falha técnica da lavra do oráculo. `periodo.py` e a alimentação normal já fornecem dia explícito. O ramo civil de `InsumosDoDono` chega a E6, Cadastro x Realidade, listas de teto e CxR, férias, pautas e censo de fase. `app/ponto/services/fechamento.py:1480` · `app/ponto/services/fechamento.py:1508` · `app/ponto/calculador/periodo.py:350` · `app/ponto/calculador/alimentacao.py:520` · `app/ponto/management/commands/e6_oraculo.py:153` · `app/escala/services/cadastro_realidade.py:239` · `app/ponto/services/teto_na_lista.py:72` · `app/ponto/services/cxr_na_lista.py:99` · `app/ferias/management/commands/listar_ferias_com_batida.py:53` · `app/ponto/management/commands/pautas_discordantes.py:86` · `app/ponto/management/commands/censo_fase_12x36.py:287` |
| **Desvio, propositor, grade, abandono e APIs** | O desvio muda amostra, mediana e texto, com reflexo na causa registrada pelo `flip_automatico`. O veto posicional chega ao reconciliador, à disputa e aos alertas. O placar lê o contador da grade. No abandono, a véspera julgada pode antecipar a primeira falta. Nas APIs, a data provisória ainda é confirmada ou retirada antes da disputa. `app/chamados/services/explicador.py:200` · `app/ponto/management/commands/flip_automatico.py:70` · `app/chamados/reconciliador.py:113` · `app/chamados/services/disputa_emissao.py:135` · `app/ponto/management/commands/processar_alertas_turno.py:203` · `bin/placar_code.sh:554` · `app/ponto/management/commands/marcar_abandono_provisorio.py:57` · `app/api/views.py:738` · `app/api/views_core.py:727` |
| **Conjunto de adesão** | Mensageria, situacional e furos diários continuam lendo `ids_com_adesao`, conjunto de vivas com corte por instantes quando informado. A remoção de `primeira_batida` e do parâmetro `tz` ficou sem chamador executável localizado na cópia. Efeito de consumidores externos [nao verificado]. `app/ponto/services/adesao.py:28` · `app/ponto/services/adesao.py:37` · `app/api/views_mensageria.py:1241` · `app/colaboradores/services/situacional.py:115` · `app/colaboradores/services/situacional.py:150` · `app/escala/services/furos_diarios.py:225` |

## 5. Mutantes, guarda e MENOS-E-MAIS

- **Fronteiras sem mutante no pacote A8.** O consumo da resposta completa de `rubricas_por_dia` na saída do DIFF, o ramo da impressão com zero previsto e a montagem real da grade com o lote reaproveitado. `m_5` ataca a releitura na seleção. A prova correspondente substitui a montagem por uma função que inspeciona a carga. `x_mutantes_a8.patch:1` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:71` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:169` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:218`
- **Guarda.** O diff traz zero `except` novo, zero juiz novo em `core/juizes.py` e zero edição no motor ou na `GUARDA_COMPETENCIA`. Retira o fallback civil do DIFF e da projeção. Seguem capturas antigas, incluindo `GRADE_FAIL`, e o fallback geral de `dia_pago._dia_de`. A sonda de setembro leu só o mensal guardado, com zero escrita. O retroativo, a grade e o abandono mantêm portas de escrita com seleção alterada. Escrita efetiva em 09/2026 [nao verificado]. `x_diff_codigo.patch:1` · `app/ponto/management/commands/reconciliar_grade.py:136` · `app/ponto/services/dia_pago.py:132` · `app/ponto/services/fechamento.py:39` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:252` · `app/ponto/management/commands/emitir_furo_retroativo.py:148` · `app/ponto/management/commands/reconciliar_grade.py:322` · `app/ponto/management/commands/marcar_abandono_provisorio.py:77`
- **MENOS-E-MAIS.** O mecanismo novo que merece redução é o filtro de pré-adoção na impressão. Ele reimplementa parte do alcance da regra e omite justamente o ramo de zero previsto. A origem é registrar o insumo de adoção que o classificador efetivamente lê, no horizonte decidido. O P13 também tem resposta por PK disponível na origem. Trava de cadastro não corrige nenhum dos dois. Na grade, o preço estrutural do reaproveitamento atual é julgar o histórico de todas as empresas selecionadas antes de restringir aos ativos e aplicar `--limit`. Custo em produção [nao verificado]. `x_aval_menos_e_mais.txt:1` · `app/ponto/services/cartorio.py:1635` · `app/ponto/supra_juiz.py:314` · `app/ponto/supra_juiz.py:505` · `app/ponto/turnos.py:3036` · `app/ponto/management/commands/reconciliar_grade.py:85` · `app/ponto/management/commands/reconciliar_grade.py:118`

## 11/12 20:29 · sessao e90a9a72eb60 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

**F17 entregue parcialmente.** O [r.md](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:1) registra `bloqueia 3`, com 12 patches de mutantes aplicáveis, os resultados das provas em memória e o comando do recorte CI.

- A cobrança individual conserva a nota para o limite diário. Painel, placar e pauta individual passam a ler a evidência gravada após o sucesso do FCM. O teste do POST positivo pela API foi restaurado. `app/chamados/views_cobrar.py:77` · `app/chamados/views_cobrar.py:116` · `app/chamados/services/cobranca.py:312` · `app/chamados/tests/test_competencia_paga_f7_fila.py:332`
- O transporte individual propaga erros. O cartório respeita a ordem Empresa → Colaborador. A prova HTML/API compara as notas gravadas, e o enunciado de K9 cita K10 ou holerite publicado. `app/chamados/fcm_utils.py:89` · `app/ponto/services/cartorio.py:1159` · `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:105` · `app/core/juizes.py:188`

Os três bloqueios são a leitura estrita do texto, cuja origem está fora do censo de escrita, a identificação de `mx23` e `mx25`, e a execução Django/PostgreSQL pelo Code [nao verificado]. O commit ficou pendente pela proibição do brief e pelo acesso somente de leitura a `.git`. A mensagem está no fim do relatório. `app/comunicados/services.py:85` · `app/r.md:43` · `app/r.md:65` · `app/r.md:463`

## 11/12 20:29 · sessao 785d90105790 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: diagnosticar os TXT incomparaveis e repetir a sonda | onde: CLAUDE.md:222
RETIFICACAO-DA-10-8069-PRIMEIRO	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	SONDA-FALHOU	Saída fornecida: empresas 2, 3 e 4 com `TXT_incomparavel` nos dois meses, seguidas de `10 comparados 0 afetados 0` e `11 comparados 0 afetados 0`. O zero é de comparações. Causa e linha no script [nao verificado]. Corte pendente em CLAUDE.md:222.

```python
# Correção proposta para a leitura do TXT e a checagem de cobertura.
# Integração com a sonda original [nao verificado].
from folha.export import (
    agregar_export_dominio,
    competencia_entregue,
    hash_do_txt,
    validar_layout_dominio,
)


def ler_8069_exportada(empresa_id, mes, ano=2026):
    # app/folha/export.py:661, app/folha/models.py:86
    txt = competencia_entregue(empresa_id, mes, ano, registro=True)
    escopo = f"empresa={empresa_id} competencia={mes:02d}/{ano}"
    if txt is None:
        raise ValueError(f"{escopo} TXT_VIGENTE_AUSENTE")

    # app/folha/export.py:568, app/folha/export.py:266
    if hash_do_txt(txt.conteudo) != txt.hash_sha256:
        raise ValueError(f"{escopo} TXT_CONTEUDO_SEM_PROVA")

    linhas = txt.conteudo.splitlines()
    if validar_layout_dominio(linhas):
        raise ValueError(f"{escopo} TXT_LAYOUT_INVALIDO")

    # app/folha/export.py:310
    return {
        matricula: rubricas["8069"]
        for matricula, rubricas in agregar_export_dominio(linhas).items()
        if "8069" in rubricas
    }


def exigir_cobertura(comparacoes_concluidas):
    # Marcar (empresa, mês) só após comparar com o devido pela regra.
    # Chamar antes de publicar os totais usados no corte de CLAUDE.md:222.
    esperado = {(empresa, mes) for empresa in (2, 3, 4) for mes in (10, 11)}
    faltam = esperado - set(comparacoes_concluidas)
    if faltam:
        raise ValueError(f"SONDA-FALHOU comparacoes pendentes: {sorted(faltam)}")
```

## 11/12 20:27 · sessao 40fc57aed9e0 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: medir os dias e conferir o TXT dos quatro casos | onde: CLAUDE.md:222
O54	4	0	4	0 medidos, total [nao verificado]	nao-medido	OBRA	A saída de O54.py mostra `afetados_triagem` 4/0, `dias=0` nos dois meses e quatro `TXT_incomparavel` em outubro. A ausência de dinheiro errado exportado fica [nao verificado], conforme o tratamento de incomparáveis em app/folha/services/vigia_txt.py:36. O corte para SAIDA-SIMPLES exige essa confirmação (CLAUDE.md:222).

## 11/12 20:24 · sessao d66585301a25 · PAR-PELO-TURNO · construtor · origem=Code

**Bloqueia 1 fora do censo.** Dois testes da p1 e da p3 passaram na base e passaram a levantar `AttributeError` porque a fixture compartilhada omite a flag. Ambos voltaram a passar ao declarar `False` apenas em memória. [Fixture](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_par_pelo_turno_p1.py:24) · [Laudo com mensagem de commit](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1) [nao verificado]

Saiu o `getattr` com default. Entrou a leitura direta da flag no único sítio, `MotorBase._publicar_intervalo`. O E3 agora exige essa leitura pelo aval 2130 (c), segue rejeitando literais e preserva os outros nove casos. [Motor](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/motor_calculo_v2.py:2126) · [Selo E3](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:152)

Em memória, os dez casos E3 passaram na candidata e o selo atualizado falhou na base. O mutante remove a condição e torna incondicionais a indenização e o alerta acima da tolerância. Caíram o selo e os quatro subcasos da p18 com flag falsa, que receberam 30 min de indenização em vez de zero. [Mutante](/home/ronald/wt-codex-par-pelo-turno-075322/app/mutantes_p20/01-indenizacao-incondicional.patch:4) · [Asserção p18](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_par_pelo_turno_p18.py:37)

O Django parou antes da coleta por falta de `django.core`. Suíte e certificação por Code e Opus [nao verificado]. [Entrada Django](/home/ronald/wt-codex-par-pelo-turno-075322/app/manage.py:11) [nao verificado]

## 11/12 20:24 · sessao e8cc8c1db3d1 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**c67 bloqueada em dois sítios fora do censo.** Deixei apenas o [laudo `app/r.md`](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:1), com as causas, as curas propostas, as correções do brief e a mensagem de commit.

- **C20:** reproduzi em memória que o mesmo instante em São Paulo e em UTC gera hashes distintos. A fila classifica como superada a foto equivalente. A cura na origem passa por `identidade_da_lavra`. A atribuição ao caso ORM da pista fica [nao verificado]. [celula.py:1153](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/ponto/portas/celula.py:1153) · [reconciliador.py:1872](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/reconciliador.py:1872)
- **Nota do agregador e S143:** a fase de absolvição acumula a falha do fecho e deixa a unidade avançar para outra fase, que pode repetir o ato antes do rollback. A cura passa pela captura em `retratar_chamados_absolvidos_por_celula`. [reconciliador.py:1283](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/reconciliador.py:1283) · [reconciliador.py:2045](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/reconciliador.py:2045)
- **Dublês:** os outros dois REDs passam pelo helper que tenta copiar uma ata nula antes da porta. Em cadastro futuro, reproduzi 23 erros de `_state`, sendo 22 no dublê de vínculo e um no de célula. O ensaio ajustado somente em memória passou **47/47**. [test_folha_online_defasagem.py:380](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/ponto/tests/test_folha_online_defasagem.py:380) · [test_cadastro_futuro_sem_banco.py:269](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/ponto/tests/test_cadastro_futuro_sem_banco.py:269) · [r.md:45](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:45) [nao verificado]

Passaram **49 testes** do recorte sem banco. O selo C27 rejeitou as variantes M07–M09 recriadas em memória. M04 e M10 continuam mascarados pela falha do helper. A parada deixou os mutantes c67 descritos no laudo, sem patches. O recorte ORM parou na importação do Django. Verde ORM, corrida e consumo financeiro real [nao verificado]. [r.md:43](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:43) [nao verificado]

## 11/12 20:23 · sessao 7cd6d397693f · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

A c16 está entregue na cópia, com o dossiê em [r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:1). A guarda e a lista do DP usam o mesmo veredito do `TipoEscala`. No ensaio em memória, o override de 30 minutos foi recusado e a fixture da escala 157 foi recusada e listada uma vez. As sete fixtures foram restauradas à base. [Guarda](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/escala/models.py:586) · [Evidência](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:27)

As 12 testemunhas passaram em memória. Os dez mutantes acionaram os REDs e seus patches passaram em `git apply --check`. O m1 inclui a faixa de 15 minutos na lista do DP e o m2 deixa a pausa de 30 minutos passar pela trava. Os demais retiram a duração do override, incluem folga ou padrão da personalizada, apagam o segundo par isolado, reintroduzem a validação no leitor semanal, ampliam a recusa de 15 minutos, pulam ciclos sem fase ou suprimem a janela legada. [RED-CERTO e patches](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:31)

Suíte Django e certificação pelo Code e pelo opus **[nao verificado]**. O commit ficou pendente porque os metadados Git estão fora das raízes graváveis. A mensagem completa, com o selo LEI-AKITA, está no fim do relatório. [Comando de CI e mensagem de commit](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:214) [nao verificado]

## 11/12 20:22 · sessao 954a9d373e21 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir colabs distintos e dias em 10/11 e conferir o TXT exportado da emp4 | onde: CLAUDE.md:222
O294	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	OBRA	O dado raspado traz `4 TXT_incomparavel` em 10 e 11. A leitura de `4` como contagem de colabs fica [nao verificado]. O BACKLOG identifica a emp4 e registra o achado em 09/2026 (app/docs/BACKLOG.md:1765). OBRA pelo senão do corte (CLAUDE.md:222), com impacto e erro no exportado [nao verificado].

## 11/12 20:21 · sessao e5a0a9a18053 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: classificar os candidatos por dia e conferir o TXT exportado | onde: CLAUDE.md:222
O277	0 identificados (63 incertos)	0 identificados (113 incertos)	0 identificados (125 incertos distintos)	0 identificados	nao-medido	OBRA	OBRA pelo “senao” do aval informado. Raspado:3–182 (linha 1 = cabecalho sonda_leitura), com 51 IDs em ambos os meses. Total real de colabs e dias afetados, dinheiro exportado errado e comentario inicial de O277.py [nao verificado]. Corte em CLAUDE.md:222–223.

## 11/12 20:21 · sessao 011fda71b1ad · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir no TXT entregue os três casos incomparáveis | onde: app/folha/models.py:86
O179	2	1	3	[nao verificado]	nao-medido	OBRA	Dado raspado, linhas 3–20 a partir de `sonda_leitura`. Pareamento positivo para 300 e 883 na comp. 10 e 696 na comp. 11. Os três têm `TXT_incomparavel`. Os totais registram `min=0.00/dias=0/valor=0`. Dias afetados e ausência de dinheiro errado no TXT entregue seguem [nao verificado]. Corte em CLAUDE.md:222. Comentário de O179.py:1 [nao verificado].

## 11/12 20:20 · sessao ec1a76150332 · - · - · origem=Ronald (tmux)

Confirmei duas classes de causa nos quatro REDs da obra. O dublê de relavra expande uma ata nula antes da chamada que deveria testar a entrega. Os REDs do agregador e do S143 chegam ao tratamento de falha em produção, mas o reconciliador continua por outras rotas e repete o ato antes do rollback. `app/ponto/tests/test_folha_online_defasagem.py:376` · `app/escala/models.py:1791` · `app/chamados/signals.py:136` · `app/chamados/signals.py:406` · `app/chamados/reconciliador.py:1283` · `app/chamados/reconciliador.py:2045` · `app/chamados/reconciliador.py:2195`

No C20, executei a identidade de lavra em memória e confirmei que o mesmo instante em São Paulo e em UTC gera hashes diferentes. O cartório usa hora local e a publicação usa a representação da instância em memória. O consumidor classifica a divergência como foto superada. A correção na origem alcança o cálculo da identidade ou o emissor da política, funções que o censo literal exclui. Reprodução ORM [nao verificado]. `app/ponto/services/cartorio.py:2262` · `app/ponto/portas/celula.py:1153` · `app/ponto/portas/celula.py:1180` · `app/chamados/reconciliador.py:1872`

Em uma sobreposição em memória do teste de cadastro, os 47 testes passaram após completar os dublês de estado, alias e publicação. Nenhum arquivo foi editado nesta exploração. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:143` · `app/ponto/tests/test_cadastro_futuro_sem_banco.py:269` · `app/ponto/tests/test_cadastro_futuro_sem_banco.py:472`

_12189 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
