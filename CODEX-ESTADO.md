# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 10:31** · publicado em **17/12/2026 10:31** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 10:31 · sessao 7cfe1ba02286 · BO-[nome]-DESTRAVA · leitura · origem=Code

RESUMO: achado | sonda pronta sim | proximo: rodar na sombra | onde: app/colaboradores/views.py:1074

```python
import sys

sys.dont_write_bytecode = True

import json
import logging
from collections import defaultdict
from contextlib import contextmanager, redirect_stderr, redirect_stdout
from datetime import date
from functools import cache, partial
from io import StringIO
from urllib.parse import parse_qs, urlsplit


class AdminRealAusente(RuntimeError):
    pass


class DPRealAusente(RuntimeError):
    pass


def rodar():
    from django.contrib.auth import get_user_model
    from django.db import connection, transaction
    from django.urls import reverse
    from django.utils import timezone
    from django_tenants.utils import get_public_schema_name, get_tenant_model, schema_context

    from chamados.services.limbo_folgas import pais_limbo_vivos
    from colaboradores.mixins import tem_acao, tem_perfil
    from colaboradores.models import Colaborador
    from colaboradores.queries import empresas_visiveis
    from colaboradores.views import _pode_abrir_porta_do_retrato, _pode_ver_retratos_na_gaveta
    from folha.fora_da_folha import DESTRAVA
    from folha.models import RetratoFolha
    from folha.portas_retencao import datas_da_fonte
    from folha.retrato_folha import linhas_por_colab_do_retrato, o_que_fazer, portas_e_dias_da_linha
    from ponto.services.fechamento import marcos_da_competencia
    from ponto.supra_juiz import cadastro_do_dia_carregado

    @contextmanager
    def leitura(schema):
        with schema_context(schema), transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                cursor.execute("SET LOCAL statement_timeout = '600s'")
            yield

    def perfis():
        admin = dp = None
        contas = get_user_model().objects.filter(is_active=True, is_staff=True).order_by("pk")
        for conta in contas:
            if not _pode_ver_retratos_na_gaveta(conta):
                continue
            pode_plano = _pode_abrir_porta_do_retrato(conta, "plano_folgas")
            if conta.is_superuser and pode_plano and admin is None:
                admin = conta
            if (not conta.is_superuser and tem_perfil(conta, "dp")
                    and tem_acao(conta, "ver_escalas") and not pode_plano and dp is None):
                dp = conta
            if admin is not None and dp is not None:
                return {"admin": admin, "dp": dp}
        raise AdminRealAusente if admin is None else DPRealAusente

    def destino_cadastro(porta, pai):
        if porta["tela"] == "plano_folgas":
            return True
        url = urlsplit(porta["href"])
        if porta["tela"] == "chamado":
            return url.path == reverse("chamados:painel_chamado_turno", args=[pai.pk])
        return (porta["tela"] == "central_chamados"
                and parse_qs(url.query).get("chamado_id") == [str(pai.pk)])

    agora = timezone.localtime()
    publico = get_public_schema_name()
    with leitura(publico):
        schemas = list(get_tenant_model().objects.filter(ativo=True).exclude(schema_name=publico)
                       .order_by("schema_name").values_list("schema_name", flat=True))

    universo = set()
    medidas = defaultdict(set)

    def medir_schema(schema):
        fotos = {(f.empresa_id, f.mes): f for f in RetratoFolha.objects.filter(
            empresa__in=empresas_visiveis(), ano=2026).order_by("mes", "empresa_id")}

        @cache
        def linhas(empresa, mes):
            return linhas_por_colab_do_retrato(fotos.get((empresa, mes)))

        escolher_perfis = cache(perfis)
        marcos = cache(marcos_da_competencia)
        for (empresa, mes), foto in fotos.items():
            candidatas = defaultdict(set)
            for linha in foto.linhas or ():
                if not linha.get("colab"):
                    continue
                for item in linha.get("motivos_por_dia") or ():
                    if item.get("motivo") == "espelho_indefinida" and item.get("data"):
                        candidatas[int(linha["colab"])].add(item["data"])
            pais = pais_limbo_vivos(candidatas)
            colabs = Colaborador.objects.select_related("empresa").in_bulk(pais)
            for cid, pai in pais.items():
                dias = {d for d in candidatas[cid] if (schema, cid, d) not in universo
                        and cadastro_do_dia_carregado(cid, date.fromisoformat(d))["folga_nao_definida"]}
                if not dias:
                    continue
                colab = colabs[cid]
                linha = linhas(colab.empresa_id, mes).get(str(cid))
                datas_da_gaveta = datas_da_fonte(linha) if linha is not None else set()
                marco = marcos(empresa, mes, 2026)
                estado = "exportada" if marco["exportada"] else marco["marco"]
                chaves = {d: (schema, cid, d) for d in dias}
                universo.update(chaves.values())
                medidas["universo", estado].update(chaves.values())

                for perfil, usuario in escolher_perfis().items():
                    portas, estados, fazer = [], {}, []
                    if linha is not None:
                        portas, estados = portas_e_dias_da_linha(
                            linha, colab=colab, agora=agora, usuario=usuario,
                            pode_abrir=partial(_pode_abrir_porta_do_retrato, usuario))
                        fazer = o_que_fazer(linha, hoje=agora.date(), portas_visiveis=portas)
                    responde = any(r["chave"] == "destrava" and r["valor"] == DESTRAVA["colab"] for r in fazer)
                    por_data = defaultdict(list)
                    for porta in portas:
                        if porta.get("data") and porta.get("href"):
                            por_data[str(porta["data"])].append(porta)
                    for dia, chave in chaves.items():
                        links = por_data[dia]
                        if any(destino_cadastro(p, pai) for p in links):
                            medidas[perfil, "a"].add(chave)
                        if not links:
                            medidas[perfil, "b"].add(chave)
                        if dia not in datas_da_gaveta:
                            medidas[perfil, "sem_data_na_gaveta"].add(chave)
                        elif responde and not links:
                            if estados.get(dia, {}).get("rotulo"):
                                medidas[perfil, "frase_com_aviso"].add(chave)
                            else:
                                medidas[perfil, "c"].add(chave)
                                if colab.situacao == "ativo":
                                    medidas[perfil, "c_ativas"].add(chave)

    for schema in schemas:
        with leitura(schema):
            medir_schema(schema)

    exportadas = medidas["universo", "exportada"]
    abertas = medidas["universo", "aberta"]

    def pessoas(dias):
        return len({chave[:2] for chave in dias})

    def totais(dias):
        return dict(pessoas=pessoas(dias), pessoa_dias=len(dias),
                    exportadas=len(dias & exportadas), abertas=len(dias & abertas),
                    outras=len(dias - exportadas - abertas))

    resultado = {"universo": totais(universo)}
    for perfil in ("admin", "dp"):
        resultado[perfil] = {classe: totais(medidas[perfil, classe]) for classe in
                             ("a", "b", "c", "sem_data_na_gaveta", "frase_com_aviso")}
        resultado[perfil]["c_pessoas_ativas"] = pessoas(medidas[perfil, "c_ativas"])
    resultado["c_pessoas_admin_ou_dp"] = pessoas(medidas["admin", "c"] | medidas["dp", "c"])
    return resultado


logging.disable(logging.CRITICAL)
try:
    with redirect_stdout(StringIO()), redirect_stderr(StringIO()):
        saida = rodar()
except Exception as erro:
    saida = {"erro": type(erro).__name__}
print(json.dumps(saida, sort_keys=True))
```

- `universo` reaplica o filtro do bloco B aos retratos de 2026. Se um pessoa-dia aparece em duas competências, vale a primeira. Os 476 pessoa-dias e 76 pessoas são do recorte antigo. `x_sonda.py:93-121`, `x_sonda_saida.txt:4`
- `admin` usa um superusuário ativo. `dp` usa uma conta ativa de DP com acesso à gaveta e leitura de escalas, sem o portão de edição do Plano. `app/core/views_usuarios.py:34-60`, `app/colaboradores/views.py:969-994`, `app/colaboradores/mixins.py:184-196`
- `a` conta a data com link visível para o Plano ou para o pai LIMBO vivo selecionado. `b` conta a ausência de link visível daquela data, inclusive quando a data ficou fora da gaveta. `app/folha/retrato_folha.py:1033-1059`, `app/chamados/services/limbo_folgas.py:214-223`, `app/templates/folha/_retrato_o_que_fazer.html:67-96`
- `c` conta a data presente na gaveta sob a frase mensal de resposta, sem link nem aviso próprio. `frase_com_aviso` conta a mesma situação com aviso na data. `c_pessoas_ativas` usa a situação atual do cadastro. `app/folha/retrato_folha.py:1100-1111`, `app/templates/folha/_retrato_o_que_fazer.html:33-39`, `app/templates/folha/_retrato_o_que_fazer.html:92-96`, `app/colaboradores/models.py:323`
- `exportadas`, `abertas` e `outras` contam pessoa-dias pelo marco da empresa e competência do retrato. Valor errado no TXT e totais da nova sonda na sombra ficam [nao verificado]. `app/ponto/services/fechamento.py:1827-1853`
- **`c_pessoas_admin_ou_dp >= 10`** cumpre o critério de alcance em pessoas distintas. A abertura também exige conferir se o sistema já resolve o caso e se cadastro ou aviso simples na origem bastam. `CLAUDE.md:233-238`

## 17/12 10:31 · sessao 63738bcb42bd · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar a suíte Django e os sete mutantes | onde: app/chamados/templatetags/chamados_tags.py:93

A tag monta o filtro com `COBRANCA + ENCERRADOS` e usa `ENCERRADOS` para acrescentar o `title` ao rótulo. O teste fixa os quatro `value`s nesta ordem: `aberto`, `em_analise`, `resolvido`, `fechado`. A view continua filtrando por `status_local=f_status`. [chamados_tags.py:89](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/templatetags/chamados_tags.py:89) [motor.py:29](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/catalogo/motor.py:29) [test_rotulo_do_estado_um_nome.py:60](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/tests/test_rotulo_do_estado_um_nome.py:60) [views.py:800](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/relatorios/views.py:800) [nao verificado]

A execução local do contrato estático, com `unittest.TestCase` no lugar de `SimpleTestCase`, reproduziu o vermelho nas linhas 92 e 94 da base. Após a correção, os quatro testes do contrato passaram nessa execução. A checagem isolada da tag confirmou a perda dos sufixos no mutante 5 e a ausência de `fechado` no mutante 7. Os sete patches passaram individualmente em `git apply --check`. Como o Python local não dispõe de `django.test` nem de `django.template`, a suíte Django e os REDs nela ficam **[nao verificado]**. [test_contract_status_literal.py:50](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/tests/test_contract_status_literal.py:50) [chamados_tags.py:93](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/templatetags/chamados_tags.py:93) [requirements.txt:13](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/requirements.txt:13) [nao verificado]

A busca textual encontrou `get_status_local_display` fora dos testes apenas no backlog, sem chamada restante em código de `app/`. Nenhum teste encontrado cobrava o rótulo antigo nas três telas. As opções `Encerrar` e `Encerrar e arquivar` cobradas no teste existente pertencem ao seletor de movimento. [BACKLOG.md:2709](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/docs/BACKLOG.md:2709) [test_bo_rotulo_encerrado.py:95](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/tests/test_bo_rotulo_encerrado.py:95) [nao verificado]

| Item | Arquivo:linha | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| 1. Rótulo e `title` do cartão | [_card_atendimento.html:19](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/templates/chamados/partials/_card_atendimento.html:19) | [`test_cartao_mostra_rotulo_e_title`](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/tests/test_rotulo_do_estado_um_nome.py:36) | As duas abas de [meu_atendimento.html:127](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/templates/chamados/meu_atendimento.html:127) e [:144](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/templates/chamados/meu_atendimento.html:144) |
| 2. Rótulo e `title` da justificativa | [painel_justificativa.html:80](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/templates/ponto/partials/painel_justificativa.html:80) | [`test_painel_da_justificativa_mostra_rotulo_e_title`](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/tests/test_rotulo_do_estado_um_nome.py:42) | [ponto/views.py:1764](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/ponto/views.py:1764) |
| 3. Rótulo e `title` da linha do histórico | [historico_chamados.html:123](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/templates/relatorios/historico_chamados.html:123) | [`test_linha_do_historico_mostra_rotulo_e_title`](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/tests/test_rotulo_do_estado_um_nome.py:48) | [relatorios/views.py:820](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/relatorios/views.py:820) |
| 4. Opções com o rótulo da linha | [historico_chamados.html:57](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/templates/relatorios/historico_chamados.html:57) | [`test_filtro_do_historico_usa_rotulo_da_linha`](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/tests/test_rotulo_do_estado_um_nome.py:67) | O filtro da view em [relatorios/views.py:800](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/relatorios/views.py:800) recebe o `value` |
| 5. Distinção entre os encerrados | [chamados_tags.py:95](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/templatetags/chamados_tags.py:95) | [`test_filtro_do_historico_distingue_os_encerrados_pelo_title`](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/tests/test_rotulo_do_estado_um_nome.py:74) | O seletor em [historico_chamados.html:59](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/templates/relatorios/historico_chamados.html:59) |
| 6. Pauta tardia com `ja encerrado` | [resposta_tardia.py:64](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/services/resposta_tardia.py:64) | [`test_pauta_tardia_usa_rotulo_da_pessoa`](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/tests/test_rotulo_do_estado_um_nome.py:88) | A pauta ao DP em [resposta_tardia.py:66](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/services/resposta_tardia.py:66) |
| 7. Quatro opções em ordem, incluindo `fechado` | [chamados_tags.py:93](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/templatetags/chamados_tags.py:93) | Os dois testes do filtro passam pela [asserção dos `value`s](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/tests/test_rotulo_do_estado_um_nome.py:60) | O `<select>` em [historico_chamados.html:55](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/templates/relatorios/historico_chamados.html:55) | [nao verificado]
| Conjuntos de estado no catálogo | [motor.py:29](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/catalogo/motor.py:29) | [`test_nenhuma_tupla_literal_de_status_fora_do_catalogo`](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/tests/test_contract_status_literal.py:50) | A tag em [chamados_tags.py:89](/home/ronald/wt-codex-bo-rotulo-terceiro-vocabulario-102713/app/chamados/templatetags/chamados_tags.py:89) |

### Sete patches independentes

**1. O cartão volta a exibir o rótulo do banco.**

```diff
--- a/app/templates/chamados/partials/_card_atendimento.html
+++ b/app/templates/chamados/partials/_card_atendimento.html
@@ -21,7 +21,7 @@
         {% elif chamado.status_local == 'em_analise' %}background:#fef9c3;color:#854d0e;
         {% elif chamado.status_local == 'resolvido' %}background:#dbeafe;color:#1e40af;
         {% else %}background:#f1f5f9;color:#64748b;{% endif %}">
-        {{ esp.0 }}
+        {{ chamado.get_status_local_display }}
       </span>
       {% endwith %}
     </div>
```

**2. O painel da justificativa volta a exibir o rótulo do banco.**

```diff
--- a/app/templates/ponto/partials/painel_justificativa.html
+++ b/app/templates/ponto/partials/painel_justificativa.html
@@ -77,7 +77,7 @@
     <div style="background:#f0f6ff;border-radius:8px;padding:10px 12px;margin-bottom:12px;font-size:12px;">
       <div style="font-weight:600;color:#0f172a;">Chamado #{{ chamado.pk }} — {{ chamado.assunto|default:chamado.titulo }}</div>
       {% with esp=chamado.status_local|espera %}
-      <div style="color:#64748b;font-size:11px;margin-top:2px;"><span title="{{ esp.1 }}">{{ esp.0 }}</span> · {{ chamado.get_urgencia_display }}</div>
+      <div style="color:#64748b;font-size:11px;margin-top:2px;"><span title="{{ esp.1 }}">{{ chamado.get_status_local_display }}</span> · {{ chamado.get_urgencia_display }}</div>
       {% endwith %}
       <a href="{% url 'chamados:painel_gestao' %}?colab={{ colab.pk }}" target="_blank"
          style="font-size:11px;color:#0078d4;text-decoration:none;display:inline-block;margin-top:6px;">
```

**3. A linha do histórico volta a exibir o rótulo do banco.**

```diff
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -120,7 +120,7 @@
             <div style="font-size:11px;color:#64748b;margin-top:3px;">
               <span style="display:inline-block;padding:2px 8px;background:#eff6ff;color:#0078d4;border-radius:4px;font-weight:600;">{{ c.area|default:"—" }}</span>
               {% with esp=c.status_local|espera %}
-              <span title="{{ esp.1 }}" style="display:inline-block;padding:2px 8px;background:#f1f5f9;color:#475569;border-radius:4px;margin-left:4px;">{{ esp.0 }}</span>
+              <span title="{{ esp.1 }}" style="display:inline-block;padding:2px 8px;background:#f1f5f9;color:#475569;border-radius:4px;margin-left:4px;">{{ c.get_status_local_display }}</span>
               {% endwith %}
               {% if c.modulo_origem %}<span style="margin-left:8px;color:var(--hx-slate-500);">{{ c.modulo_origem }}</span>{% endif %}
             </div>
```

**4. O filtro volta a usar opções escritas à mão.**

```diff
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -54,10 +54,10 @@
         <label style="font-size:11px;color:#64748b;font-weight:600;display:block;margin-bottom:4px;">Status</label>
         <select name="status" style="width:100%;padding:6px 10px;border-radius:8px;border:1px solid #e2e8f0;font-size:12px;background:white;">
           <option value="">Todos</option>
-          {% opcoes_status_historico as opcoes_status %}
-          {% for status, texto in opcoes_status %}
-            <option value="{{ status }}" {% if f_status == status %}selected{% endif %}>{{ texto }}</option>
-          {% endfor %}
+          <option value="aberto"     {% if f_status == 'aberto' %}selected{% endif %}>Aberto</option>
+          <option value="em_analise" {% if f_status == 'em_analise' %}selected{% endif %}>Em análise</option>
+          <option value="resolvido"  {% if f_status == 'resolvido' %}selected{% endif %}>Resolvido</option>
+          <option value="fechado"    {% if f_status == 'fechado' %}selected{% endif %}>Fechado</option>
         </select>
       </div>
 
```

**5. As opções `resolvido` e `fechado` passam a exibir o mesmo texto.**

```diff
--- a/app/chamados/templatetags/chamados_tags.py
+++ b/app/chamados/templatetags/chamados_tags.py
@@ -92,8 +92,6 @@
     opcoes = []
     for status in COBRANCA + ENCERRADOS:
         texto, title = rotulo_para_pessoa(status)
-        if status in ENCERRADOS:
-            texto = f'{texto} · {title}'
         opcoes.append((status, texto))
     return opcoes
 
```

**6. A pauta tardia volta a usar o rótulo do banco.**

```diff
--- a/app/chamados/services/resposta_tardia.py
+++ b/app/chamados/services/resposta_tardia.py
@@ -61,7 +61,7 @@
         from chamados.services.verbos import rotulo_para_pessoa
         from pautas.services import escrever
         autor = User.objects.filter(is_superuser=True, is_active=True).order_by('pk').first()
-        rotulo, _ = rotulo_para_pessoa(chamado.status_local)
+        rotulo = chamado.get_status_local_display()
         pauta = escrever(
             autor_user=autor, destinatario_departamento='dp', ancora_tipo='chamado', ancora_id=str(chamado.pk),
             remetente_informado='ti',
```

**7. O filtro perde a opção `fechado`.**

```diff
--- a/app/chamados/templatetags/chamados_tags.py
+++ b/app/chamados/templatetags/chamados_tags.py
@@ -90,7 +90,7 @@
     from chamados.services.verbos import rotulo_para_pessoa
 
     opcoes = []
-    for status in COBRANCA + ENCERRADOS:
+    for status in COBRANCA + ENCERRADOS[:-1]:
         texto, title = rotulo_para_pessoa(status)
         if status in ENCERRADOS:
             texto = f'{texto} · {title}'
```

## 17/12 10:25 · sessao c7537c305c68 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | bloqueia 12 | parada sim | proximo: decidir o corte da REGEN antes de abrir construtor | onde: app/ponto/portas/regen_exportada.py:276

Dos 14 apontamentos, A5 e B6 descrevem a mesma porta e foram unidos. Dos 13 achados resultantes, 12 bloqueiam e A6 é descartado como bloqueio. A REGEN do passivo sustenta a PARADA por si só. O mesmo ato alcança a lavra dentro da transação e pelo evento da batida depois do commit. O critério também bloqueia dinheiro incorreto, perda silenciosa de dado, regressão e entrega obrigatória incompleta. `app/chamados/services/passivo_validado.py:534` · `app/ponto/portas/regen_exportada.py:276` · `app/ponto/registro_batida.py:254` · `app/ponto/services/fechamento.py:2550` · `CLAUDE.md:162` · `x_aval_v2.txt:1`

Nas referências, `main/` designa a cópia `8946b97d6` e `309f5bca4/` a base do aval do motor. A comparação literal do motor com `309f5bca4` ficou nos três sítios autorizados. A árvore integral de `c3a7bd6c3`, as corridas em PostgreSQL e a incidência dos cinco casos em produção ficam [nao verificado]. `x_texto_do_aval_do_motor.md:2` · `309f5bca4/app/ponto/motor_calculo_v2.py:2036` · `309f5bca4/app/ponto/motor_calculo_v2.py:3152` · `309f5bca4/app/ponto/motor_calculo_v2.py:3393`

## Os 13 achados

**A1 — Crédito do mesmo par em duas fatias. BLOQUEIA.** A main já admite a sobreposição sem célula e concatena os resultados das duas fatias. Na candidata, o POST de recálculo carrega batidas e vínculos, chama `apurar_por_fatia`, restringe a dona no ramo elegível e ainda admite o par na fatia legada concorrente. A concatenação chega ao mensal e ao `DiaPago motor`. No vetor do anexo, isso dá 480 min para um único par de 240 min. O mesmo efeito é alcançável na main. O caso de produção fornecido mostra a sobreposição, mas ausência de célula e crédito duplo ali ficam [nao verificado]. `main/app/ponto/services/fechamento.py:278` · `main/app/ponto/services/fechamento.py:394` · `main/app/ponto/services/fechamento.py:423` · `app/ponto/urls.py:31` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:418` · `app/ponto/services/fechamento.py:563` · `app/ponto/services/fechamento.py:635` · `app/ponto/services/fechamento.py:1206` · `app/ponto/services/fechamento.py:1649` · `app/ponto/services/fechamento.py:1705` · `x_1_laudo_a.md:5`

**V2 e cura.** Repete a falha de admissão dos mesmos PKs que a obra já tratava, inclusive na virada 10→11, sob outra condição de entrada. Aqui são dois créditos dentro de uma lavra. Estender no serviço o mapa existente de donos por PK para a sobreposição sem célula, consultar a juíza e excluir a admissão concorrente antes de calcular rubricas. A prova de unicidade cabe na 22. Mudar a admissão legada exige aval novo. A cura pode ficar fora do motor. `app/docs/RELATO.md:3921` · `app/docs/BACKLOG.md:1549` · `app/ponto/services/fechamento.py:174` · `app/ponto/services/fechamento.py:499` · `app/ponto/services/fechamento.py:538` · `app/escala/alimentacao.py:304` · `x_aval_volta22.txt:1`

**A2 — C9 retido perde minutos trabalhados. BLOQUEIA.** Nasceu na PAR antes da 22. O POST de recálculo chega ao juiz que sinaliza C9, o motor aplica os marcos ao fechar o par, a partição soma base e cauda, e mensal e diária oficial recebem o resultado. No vetor com janela ativa do anexo, silêncio ou recusa deixam 480 trabalhados e HE zero. O SIM deixa 740 trabalhados e HE 120/140. A main tinha o recorte ordinário. A piora comprovável é a publicação oficial do C9 fechado com o crédito dependente da decisão de HE. A diferença líquida de dinheiro contra a main para esse vetor está [nao verificado]. O aval do C9 manda zerar só a HE automática e conservar o banco. A regra da cauda que vira explicita a preservação do trabalhado nesse caso. A extensão literal aos dois extremos do vetor que fica no mesmo dia permanece uma dúvida bloqueante. `309f5bca4/app/ponto/motor_calculo_v2.py:3385` · `main/app/ponto/motor_calculo_v2.py:3044` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:1206` · `app/ponto/services/fechamento.py:1499` · `app/ponto/services/fechamento.py:1705` · `app/ponto/motor_calculo_v2.py:2147` · `app/ponto/motor_calculo_v2.py:2182` · `app/ponto/motor_calculo_v2.py:3425` · `app/docs/PROMPTS.md:3635` · `app/docs/PROMPTS.md:3668` · `CLAUDE.md:167` · `x_1_laudo_a.md:7`

**V2 e cura.** A causa identificada na 21 era o oráculo recalcular HE. Aqui o caminho oficial perde trabalho na partição. Repetição daquela causa [nao verificado]. Fixado o gabarito das pontas, a cura é distinguir trecho creditado, base da HE e ponta pendente nos escritores existentes, preservando pausa, noturno e dobra. Os pontos da partição e do recorte exigem `!` novo. `app/docs/RELATO.md:1129` · `app/docs/RELATO.md:5197` · `app/ponto/motor_calculo_v2.py:2147` · `app/ponto/motor_calculo_v2.py:3425` · `x_texto_do_aval_do_motor.md:2`

**A3 — C9 com dia divergente e geometria legada no espelho. BLOQUEIA.** O desencontro do C9 nasceu na PAR antes da 22. O motor herda o dia financeiro do feriado e conserva o dia bruto dentro de `p.c9`. A Gestão recebe o dia financeiro por `pendencias_publicadas_por_dia`. O cron `lavrar_teto_do_dia` lê `p.c9`, usa o dia bruto para competência, vínculo e dono e publica na lista de Cadastro × Realidade. Isso pode atribuir o mesmo par a D na Gestão e D+1 no indicador. No vetor `19–12`, a geometria auxiliar do espelho ainda pode tratar a saída como órfã. O contador de abertos do espelho vem dos períodos apurados, portanto o aberto da geometria auxiliar, por si só, não prova que esse contador publicou um aberto. A main tinha a geometria legada e listava as separações pelo teto. A PAR acrescentou o C9 fechado sem unificar essas leituras. `309f5bca4/app/ponto/services/teto_na_lista.py:91` · `main/app/ponto/services/teto_na_lista.py:68` · `app/ponto/motor_calculo_v2.py:2940` · `app/ponto/motor_calculo_v2.py:3004` · `app/ponto/janela_he.py:211` · `app/ponto/services/he_pendente_lavrado.py:85` · `app/config/crons.py:561` · `app/ponto/management/commands/lavrar_teto_do_dia.py:34` · `app/ponto/services/teto_na_lista.py:93` · `app/ponto/services/teto_na_lista.py:113` · `app/escala/services/cadastro_realidade.py:430` · `app/ponto/services/espelho.py:360` · `app/ponto/services/espelho.py:620` · `app/ponto/services/espelho.py:684` · `app/ponto/turnos.py:2037`

**V2 e cura.** A geometria repete a causa já identificada de leitores obterem o C9 de juízos diferentes. No indicador, transportar `resultado.dia_da_jornada[id(p)]` com os mesmos PKs e usar esse dia nas três atribuições cabe na 22. Para realizado e órfãs no espelho, consumir o veredito da passagem elegível existente. A ampliação da projeção do espelho exige aval e tem dono registrado. `app/docs/RELATO.md:155` · `app/docs/PROMPTS.md:3675` · `app/ponto/services/teto_na_lista.py:92` · `app/ponto/services/espelho.py:620` · `app/docs/BACKLOG.md:3324` · `x_aval_volta22.txt:1`

**A4 — Releitura de HE pode recursar. BLOQUEIA.** Nasceu na PAR antes da 22. O POST de recálculo obtém uma foto válida, trava Colaborador e relê. Uma falha na releitura devolve `None`; como é diferente de `{}`, chama o mesmo fechamento, que pode repetir a sequência sob a mesma trava. A main não tinha a recursão. O caminho manual pode terminar com menos pessoas lavradas e uma resposta genérica de sucesso. Com propagação de falha, a porta externa pode abortar o ato. Ocorrência real [nao verificado]. A causa específica na volta anterior [nao verificado]. `309f5bca4/app/ponto/services/fechamento.py:1387` · `main/app/ponto/services/fechamento.py:1078` · `app/ponto/views.py:1276` · `app/ponto/motor_calculo_v2.py:1732` · `app/ponto/services/fechamento.py:1366` · `app/ponto/services/fechamento.py:1373` · `app/ponto/services/fechamento.py:1811` · `app/ponto/portas/regen_exportada.py:276`

**V2 e cura.** O defeito impede cumprir a garantia de validade da decisão até a lavra. Nenhum dos três disparadores da PARADA fica demonstrado por esse item isolado. Em `fechamento.py:1373`, tratar `None` como veto motivado, reapurar uma vez sob Colaborador se a foto válida mudou e vetar se a confirmação falhar. Os testes de concorrência cabem na prova do núcleo. A intervenção no fluxo de escrita exige aval novo e dispensa edição do motor. `app/ponto/services/fechamento.py:1214` · `app/ponto/services/fechamento.py:1373` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:189` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:227` · `x_aval_v2.txt:1` · `x_aval_volta22.txt:1`

**A5 + B6 — Cron pode revogar no acervo pago e confirmar revogação sem lavra. BLOQUEIA.** A main já tinha o gatilho e a relavra. A PAR antes da 22 já tinha a medida nova e aceitava os dois vetos adicionais; a base `309f5bca4` ainda protegia a competência elegível entregue ou paga antes da revogação. A volta exata da retirada dessa proteção de HE está [nao verificado]. O cron chama `lavrar_he_pendente --apply`; 11 entra se for a atual ou a anterior sem TXT. O serviço mede a ponta de ativos com decisão vigente e passa idade e limite à porta. Acima do limite, ela marca a recusa como revogada e chama o escritor. Se houver lavra, pode substituir mensal, diária e ajuste de competência paga. Se a consulta de HE ou de previsto vetar a lavra, a revogação pode confirmar sozinha. O retrato parcial depende de lavra; o lote ainda pode publicar outra foto integral. Cruzamento real do limite pelas mesmas batidas [nao verificado]. `main/app/ponto/portas/he.py:542` · `main/app/ponto/services/fechamento.py:2167` · `309f5bca4/app/ponto/portas/he.py:548` · `309f5bca4/app/ponto/services/fechamento.py:2532` · `app/config/crons.py:1691` · `app/ponto/management/commands/lavrar_he_pendente.py:37` · `app/ponto/services/he_pendente_lavrado.py:166` · `app/ponto/services/he_pendente_lavrado.py:197` · `app/ponto/services/he_pendente_lavrado.py:226` · `app/ponto/services/he_pendente_lavrado.py:332` · `app/ponto/portas/he.py:536` · `app/ponto/portas/he.py:542` · `app/ponto/services/fechamento.py:2497` · `app/ponto/services/fechamento.py:1707`

**V2 e cura.** A exposição do acervo já estava identificada na guarda da base e o aval da 22 proíbe regravação no pouso. Uma segunda lavra pelo mesmo ato ou repetição específica da meia revogação desde a 21 fica [nao verificado]. Na porta que revoga, usar o marco existente sob a trava para conter a mudança causada apenas pela versão no pouso. No chamado transacional, HE ou previsto indisponível deve reverter a revogação. Preservar a porta de fato novo fora da GUARDA. A mudança do cron e da revogação exige aval novo. O saldo de retrato tem dono O273. `309f5bca4/app/ponto/portas/he.py:548` · `app/ponto/portas/he.py:542` · `app/ponto/services/fechamento.py:2125` · `app/ponto/services/fechamento.py:2499` · `app/docs/LEIS.md:147` · `app/docs/LEIS.md:161` · `app/docs/BACKLOG.md:1752` · `x_aval_volta22.txt:1`

**A6 — `contribuicao_banco_min`. DESCARTADO.** O atributo nasceu antes da 22. O recálculo produz o valor no objeto do par em memória. Os leitores localizados são testes. O mensal e o ajuste persistem `saldo_banco_horas`, de modo que o exemplo de 1.020 no atributo não é uma gravação de 1.020 no saldo. O campo já estava na base do aval e ficou igual na comparação literal do motor. Nenhum gatilho V2 ou cura de produto decorre desse achado. Se houver decisão de retirar o atributo, campo e atribuição estão fora dos três sítios e exigem `!` novo. `309f5bca4/app/ponto/motor_calculo_v2.py:317` · `309f5bca4/app/ponto/motor_calculo_v2.py:3185` · `app/ponto/motor_calculo_v2.py:317` · `app/ponto/motor_calculo_v2.py:3216` · `app/ponto/services/fechamento.py:1629` · `app/ponto/services/fechamento.py:1712` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:100` · `x_texto_do_aval_do_motor.md:2`

**B1 — REGEN e evento da batida lavram a mesma competência. BLOQUEIA.** A main já compunha os dois caminhos. Na candidata, `materializar_passivo_validado --apply` agrupa por colaborador e competência. O complemento avulso validado chega ao plantio da batida; o mensal aberto permite que o plantio prossiga. A batida agenda o recálculo pós-commit. No mesmo ato, a competência entregue passa pela REGEN e recalcula dentro do atomic. `apos_julgar` absorve o agendamento da célula; o evento da batida segue. Fora da GUARDA, com plantio novo admitido, ambas as passagens podem substituir mensal e diária da mesma competência entregue. São duas gravações alcançáveis. Dobro da cifra devida e execução real [nao verificado]. `main/app/ponto/portas/regen_exportada.py:264` · `main/app/ponto/services/fechamento.py:2214` · `app/chamados/management/commands/materializar_passivo_validado.py:113` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:534` · `app/chamados/services/passivo_validado.py:617` · `app/chamados/services/materializacao.py:1703` · `app/ponto/janelas.py:162` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/celula.py:563` · `app/ponto/portas/regen_exportada.py:276` · `app/ponto/services/fechamento.py:2550`

**V2 e cura.** É **segunda gravação de dinheiro** e repete a composição REGEN mais agendamento pós-commit identificada na 21. A correção da célula fechou um emissor; o teste da 22 dubla esse emissor e deixa o da batida fora da prova. No passivo, coordenar os efeitos dos plantios efetivamente aceitos, consumir uma única lavra por pessoa e competência tocada e preservar Pauta, trilha e efeitos de outras janelas. A coordenação envolve o plantio, o evento da batida e a REGEN. Exige aval novo, com O317 já registrado. `x_causa_v6_21.md:21` · `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:76` · `app/docs/LEIS.md:115` · `app/chamados/services/passivo_validado.py:526` · `app/chamados/services/passivo_validado.py:606` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/regen_exportada.py:274` · `app/docs/BACKLOG.md:1806` · `x_aval_volta22.txt:1`

**B2 — Passivo e POST do TXT podem entrar em espera circular. BLOQUEIA.** A ordem Colaborador → Empresa do passivo já existia na main. O ciclo específico com o POST nasceu na 22. O passivo toma Colaborador, planta e chega à REGEN; com cobrança viva, a célula tenta tomar Empresa. O POST toma Empresa e agora toma os colaboradores elegíveis antes da leitura. Invertidas no mesmo colaborador, as duas ordens permitem que um ato aborte. É regressão de disponibilidade do ato; confirmação de cifra errada nesse interleaving e execução real em PostgreSQL [nao verificado]. `main/app/ponto/portas/celula.py:267` · `main/app/folha/views.py:135` · `main/app/ponto/services/fechamento.py:1078` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/materializacao.py:2370` · `app/ponto/portas/celula.py:267` · `app/folha/export.py:628` · `app/folha/views.py:138` · `app/folha/views.py:189`

**V2 e cura.** A cura de certificar a leitura sob Colaborador quebra a ordem de serialização desse par de portas. A menor intervenção é tomar Empresa antes de Colaborador no atomic desse passivo, reler a empresa do titular e reiniciar o ato se ela mudou. A alteração local exige aval novo. A reforma geral tem dono `PORTA-CONFERE-TRAVA`. `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:438` · `app/folha/views.py:138` · `app/folha/views.py:189` · `app/docs/BACKLOG.md:2121` · `x_aval_v2.txt:1` · `x_aval_volta22.txt:1`

**B3 — POST aprova antes de recusar layout. BLOQUEIA.** Mesmo efeito na main. Cadastro aceita 11 dígitos e o montador usa `zfill(10)`, que conserva o dígito excedente. Com rubrica emitível e empresa sem fatia elegível, o POST monta a linha de 44 caracteres, passa pela pré-barreira, aprova e audita, e a validação seguinte recusa sem rollback. Pode carimbar inclusive outros mensais aptos do lote sem entregar TXT. Incidência real [nao verificado]. A barreira é entrega expressa da 22 e ainda cobre apenas parte das entradas. `main/app/folha/views.py:218` · `main/app/folha/views.py:244` · `app/colaboradores/views.py:1341` · `app/colaboradores/services/cadastro.py:53` · `app/folha/export.py:857` · `app/folha/urls.py:21` · `app/folha/porta_export.py:1593` · `app/folha/views.py:253` · `app/folha/views.py:271` · `x_aval_volta22.txt:1`

**V2 e cura.** Repete a ordem causal identificada na 21: carimbar antes de validar. Executar a validação comum de formato antes da saída por inelegibilidade em `porta_export.py` cobre POST, comando e registro direto. Antecipar também a saída por arquivo vazio no POST cobre o carimbo sem emissão. Isso cabe no recorte da barreira. Impor o limite no cadastro é mudança separada com dono registrado. `x_causa_v6_21.md:62` · `app/folha/porta_export.py:1585` · `app/folha/models.py:185` · `app/folha/views.py:242` · `app/folha/views.py:266` · `app/docs/BACKLOG.md:2176` · `x_aval_volta22.txt:1`

**B4 — Turno aberto pode vetar o TXT da empresa. BLOQUEIA.** Nasceu na PAR antes da 22. O POST abre a porta, o selo mede pela autoridade do espelho e `apurar_por_fatia` inclui o aberto nos períodos de HE. O motor retorna esse aberto sem base. Para elegível sem impedimento próprio, em dia já lavrado, a medição acusa `base da HE ausente`; sem diária, pode recusar antes por falta de publicação diária. O carimbo veta a empresa inteira. A decisão respondida é o recorte pedido para a sonda; a falta de base é testada antes dela. A main permitia as rubricas válidas e excluía o aberto do carimbo individual, sujeita às demais retenções. A piora é a recusa da emissão. `309f5bca4/app/ponto/services/fechamento.py:608` · `309f5bca4/app/folha/porta_export.py:405` · `main/app/folha/export.py:947` · `main/app/folha/views.py:191` · `app/folha/views.py:139` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219` · `app/ponto/services/espelho.py:1217` · `app/ponto/services/fechamento.py:604` · `app/ponto/motor_calculo_v2.py:3402` · `app/folha/porta_export.py:397` · `app/folha/porta_export.py:593` · `app/folha/porta_export.py:817`

**V2 e cura.** A certificação que protege o TXT quebra a admissão das rubricas válidas com turno aberto. Ajustar `porta_export.py:389` para cobrar base do par fechado ou do trecho creditado que exige certificação, preservando o veto de fechado sem publicação e de foto indisponível. A seleção de períodos do selo está além da barreira de formato da 22 e exige aval novo. `app/ponto/motor_calculo_v2.py:3056` · `app/folha/porta_export.py:389` · `app/docs/BACKLOG.md:3323` · `x_aval_v2.txt:1` · `x_aval_volta22.txt:1`

**B5 — `--aplicar` confirma o TXT vigente e pode perder o `NOVO` em disco. BLOQUEIA.** O efeito completo reaparece na 22 em relação ao hunk fornecido da 21. A main escrevia `NOVO` antes do registro; no hunk da 21, o `open` também precede o registro. A descrição causal da 21 menciona callback e diverge desse hunk. Na candidata, o comando guarda `ANTERIOR`, confirma bytes e hash, invalida o anterior e publica `NOVO` no callback. Falha de disco no callback deixa o registro vigente, interrompe o lote e faz o retry idêntico sair depois de guardar só `ANTERIOR`. A cópia fiel continua baixável pelo histórico. A piora é o lote interrompido e o arquivo de saída ausente depois da confirmação. Falha de disco real e corrida entre aplicas [nao verificado]. `main/app/folha/management/commands/regerar_txt_dominio.py:105` · `main/app/folha/management/commands/regerar_txt_dominio.py:123` · `x_causa_v6_21.md:40` · `app/folha/management/commands/regerar_txt_dominio.py:72` · `app/folha/management/commands/regerar_txt_dominio.py:81` · `app/folha/management/commands/regerar_txt_dominio.py:141` · `app/folha/management/commands/regerar_txt_dominio.py:166` · `app/folha/management/commands/regerar_txt_dominio.py:178` · `app/folha/models.py:185` · `app/folha/views.py:570`

**V2 e cura.** A janela pós-commit já tinha contenção e recuperação na PAR. A cura da pasta ausente da 21 está selada; a 22 volta a deixar sem recuperação a falha pós-commit de publicação. Isolar e reportar a falha por empresa e fazer o retry republicar bytes e hash do vigente em destino determinístico, com substitui

[truncado em 20000 de 34702 caracteres]

## 17/12 10:23 · sessao 7735ee4fe75f · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | obras prontas 0 | proximo: contar a divergência de dias previstos da O155 | onde: app/docs/BACKLOG.md:1601

Percorri da **1423, O103**, até a **1625, O176**, última linha completa do anexo. A **1626, O177**, veio truncada, embora o trecho visível já a marque como fechada. A numeração da cópia vai de 1422 a 1625 para esses mesmos itens. Usei o anexo para o estado da fila e a cópia para conferir o código. A identidade Git da cópia com o hash informado fica [nao verificado]. `x_lista_1712z.md:3` · `x_backlog_vivo.md:1423,1625–1626` · `app/docs/BACKLOG.md:1422,1624–1625`

A moratória geral de ferramenta caiu. O placar disponível registra **19/20**, e o B3 incide no merge de mão única. A entrada de uma obra exige defeito vigente, alcance medido e ausência de saída simples na origem. Nenhuma linha completa deste trecho reuniu as três condições com os portões satisfeitos. `app/docs/RELATO.md:4469` · `app/docs/HANDOFF-SESSAO.md:35` · `bin/disjuntor.py:2381,2400–2403` · `CLAUDE.md:233–238`

### Linhas abertas ou com saldo, na ordem do anexo

| Linha | Julgamento |
|---|---|
| **O9 · O10** | O9 registra coerência tela × PDF em **341 colaboradores**. O saldo de PDF cruza HJ-071 em `pdf_espelho.py` e `espelho.py`. O10 já tem uma porta que exige duas cartas e dois colaboradores. O saldo DP/TXT cruza O10-D em `portas/celula.py`. O anexo mede **16 lançamentos, 12 aprovados**. Colaboradores e dias distintos [nao verificado]. `app/docs/BACKLOG.md:1436–1437` · `app/ponto/portas/celula.py:783–803` · `x_arquivos_em_voo.md:48–49,96` |
| **GESTAO-HE-FATIA-2 · HE-OCORRENCIA-COMO-LINHA** | A primeira espera PAR e cruza `ponto/views.py`. A segunda é desenho registrado e espera o `!` da troca da S5b. `app/docs/BACKLOG.md:1443,1445` · `x_arquivos_em_voo.md:39,126` |
| **PREVISTO-EM-DUAS-[nome] · LOTE-1-PENDENTES · FOLGA-TRABALHADA-TRES-NUMEROS** | PREVISTO espera censo e a S5b, com `fechamento.py` e `dia_pago.py` reservados. O lote já mediu **42 colab-mês** no item 1. O restante segue como pauta, leitura ou espera de `!`. FOLGA espera `!` e cruza o fechamento de PAR. `app/docs/BACKLOG.md:1450,1453,1456` · `x_arquivos_em_voo.md:116,118,124` |
| **LOTE-ATRASO-ADMITIDO · FECHAMENTO-ZERO-COM-BATIDA · S5b-TROCA · S5b-4-REGRAS** | O lote espera S5b e `!`. FECHAMENTO-ZERO mede **7 colaboradores** e aponta cadastro de vínculo ou batida isolada. As duas linhas da S5b mantêm a espera de `!` da troca e cruzam as regras e o motor reservados por PAR. Dias distintos do FECHAMENTO-ZERO [nao verificado]. `app/docs/BACKLOG.md:1458–1462` · `x_arquivos_em_voo.md:31,110,113` |
| **F2 · O24 · O27 · O28 · O30 · O31 · O32 · O33 · O34 · O35** | **F2** espera o portão de contratos e a definição do catálogo, além de cruzar `ferias/services.py`. **O24** foi superada pela O39 e cruza a tela e o serviço de fechamento reservados. **O27/O33** têm decisão na O156 e compartilham o PDF de HJ-071. **O28** tem saída por cadastro e `!` para dinheiro. **O30** já monta a guia Histórico na cópia, com saldo de lote e aceite próprio. **O31/O32** estão atribuídas à esteira, fora desta sequência de produto. **O34** espera `!` de desenho. **O35** tem saldo no contrato estrutural, com decisão de `situacao` e dependência da espinha. `app/docs/BACKLOG.md:1478–1479,1482–1490,1494,1602` · `app/ponto/views.py:2096–2125,2198–2201` · `x_arquivos_em_voo.md:49,65,124,126,143` |
| **O38 · O39 · O40** | O38 tem **105 perguntas**, 52 de alvo e 53 fora dele. O toast ainda tem o ramo de “ponto gravado”, e a cura cruza validação e fio de DESLIGADO. O39 absorve esse ajuste e também cruza fechamento e `ponto/views.py`. O40 já tem tripwire de competência. A fronteira restante é a de `FechamentoMensal` × `PeriodoFechado`, tratada na O44. `app/docs/BACKLOG.md:1493–1495,1499` · `app/chamados/services/validacao.py:877,906–909` · `x_arquivos_em_voo.md:18,24,124,126` |
| **O43 · O45 · O47 · O48 · O49** | **O43/O47** seguem vinculadas à ordem do programa. O47 integra O43 e mede **272 de 693 atos sem IP**, sem total de pessoas ou dias [nao verificado]. **O45** mede historicamente **37 colaboradores e 99 dias-colab** e cruza os dois leitores de HJ-071. **O48** foi absorvida pela O53 e ainda cruza fechamento/exportação. **O49** exige `!` para dinheiro, está na E2 da O54 e cruza o motor de PAR. `app/docs/BACKLOG.md:1498,1500,1502–1504,1512–1513` · `x_arquivos_em_voo.md:48–49,104,113,118` |
| **O50 e complementos · ENCERRAR-VINCULO-INVALIDA-PREVISTO-SEM-FILTRO · O51 · O52 · O53 · O54** | O50 tem guarda de vigência e porta de reparo na cópia. Os **62 vínculos** do passivo têm `!` próprio. Os complementos de desligamento pertencem à obra em voo. A invalidação ainda atualiza por colaborador sem filtro de competência e cai no saldo de PREVISTO, com `fechamento.py` reservado. O51/O52 foram registradas para a E4 e cruzam o PDF. O53/O54 têm portões sequenciais e interseção com PAR em motor, espelho e fechamento. `app/docs/BACKLOG.md:1505–1513,1530` · `app/colaboradores/services/vinculo.py:546,672–688` · `app/ponto/services/fechamento.py:1954–1961` · `x_arquivos_em_voo.md:30–31,49,113,117–118,124` |
| **O57 · O58 · O59 · K6-SITIOS-FORA-DO-CARTORIO · UI-RESCISAO-V2** | O57 tem saída simples registrada e duas curas propostas sem escolha. O58 **já registra** o PDF livre com período e autor nas rotas individual e lote. O hash espera parecer. As **1.709 emissões sem hash** do anexo são espelhos, com pessoas e dias distintos [nao verificado]. O59 foi absorvida pela UI-RESCISAO, que já lê esses registros. K6 espera RAZÃO-DA-SOBRA. UI-RESCISAO-V2 tem a vez condicionada ao pouso da v1 e cruza a porta de desligamento reservada. `app/docs/BACKLOG.md:1516–1519,1521` · `app/relatorios/services.py:101–116,280` · `app/relatorios/views.py:1155` · `app/folha/services/rescisao.py:54–63` · `x_arquivos_em_voo.md:30,134` |
| **TRAVA-VENCIDA-JUIZ-CEGO · TRAVA-VENCIDA-FONTE** | A primeira era medida e foi absorvida. Na cópia, `paradas()` ainda consulta o BACKLOG e o fim da obra consulta `pousos()`. A extensão a `cabecas()` tem pergunta de lei sobre o efeito de um pouso anterior quando a obra reabre, com reprovação de desenho registrada. `app/docs/BACKLOG.md:1522–1523` · `bin/rc_sem_colher.py:431–455,640–645,663,717–725` · `app/docs/RELATO.md:393,474` |
| **SELOS-LENTOS-CENSO-300 · TRAVA-POR-RC-SEM-PRODUTOR · SELOS-GRAVAM-NA-RAIZ · COLHEITA-NUM-BASH · CUMPRE-O-ESCRITO** | **CENSO-300** passou da data, mas espera a fatia do wrapper da PÉTREA. O teto de **420 s** permanece na cópia. **RC-SEM-PRODUTOR** recebeu ordem de só registrar. **SELOS-GRAVAM** já teve construtores e prova parcial registrada, com resíduos em outras obras. **COLHEITA** já tem a regra escrita na fonte. **CUMPRE** pede cumprimento e medida da conduta, com efeito atual [nao verificado]. `app/docs/BACKLOG.md:1525–1529` · `app/docs/PROMPTS.md:3940` · `app/docs/RELATO.md:2674–2681,8232,8533` · `bin/suite_impacto_host.sh:8–17` · `.claude/skills/relato-e-pendentes/SKILL.md:28–38` |
| **PREVISTO-ZERADO-SEM-GUARDA · E4B-PROXIMO-ARMADA-VELHA · TXT-RESCISAO-DOMINIO** | PREVISTO tem saldo em aprovação e reabertura e cruza o serviço reservado. O caso raspado nomeia **2 colaboradores**, com dias afetados [nao verificado]. E4B é ordem de medir antes da cura. TXT-RESCISAO espera o layout confirmado pelo contador. `app/docs/BACKLOG.md:1530,1532,1534` · `app/ponto/services/fechamento.py:1602,1738,1954–1961` · `x_arquivos_em_voo.md:124` |
| **O60 · O62 · O63 · O65 · O66 · BECO-FATIA-3 · BECO-REARMA · SOLTA-NOITE** | **O60** tem `!` da 09 e cruza PAR. **O62/O63** pedem corte pelo alcance em dinheiro. **O65** cruza `turnos.py` de PAR. **O66** tem lei respondida para desligados, mas a abertura de canal e o saldo passam por DESLIGADO, e o passivo da 09 tem `!`. **BECO-FATIA-3** espera o pouso da BECO e cruza `export.py` e `folha/views.py`. **BECO-REARMA** e **SOLTA-NOITE** descrevem pousos de árvores nomeadas. `app/docs/BACKLOG.md:1535,1537–1538,1540–1544` · `x_arquivos_em_voo.md:9–10,24,104,108,113,122` |
| **O67 · O67b · O68 · O51b · O70 · O71 · O72 · O73** | O67/O67b seguem com a O66 e cruzam os leitores e escritores reservados. O68 cruza PAR, e o saldo de dinheiro tem condição própria de apply. O51b e O70 vêm depois da O68 e cruzam, respectivamente, PDF e porta de célula. O71 mexe na 09, usa cartório/exportação reservados e tem `!` condicional. O72/O73 mexem no motor de PAR. O73 registra **9 colaboradores no universo e 3 com atraso movido**, com dias distintos [nao verificado]. `app/docs/BACKLOG.md:1545–1548,1550–1553` · `x_arquivos_em_voo.md:24,49,96,104,113,115,122` |
| **O75 · O76 · O77 · O79** | O75 tem **20 reversões históricas**. Há medidor de 26 campos e há comandos com recortes declarados. A classe atual de medidores que omitem campos sem declarar o recorte e o dano atual ficam [nao verificado]. O76 já tem teste para a entrada após a meia-noite e ainda cruza o motor se houver saldo. O77 já tem cobertura para os dois sentidos da L-084. A fixture literal da linha fica [nao verificado]. O79 tem testes de casos pela L-088. Falta apontar um leitor atual que confunda falta e furo antes de medir alcance. `app/docs/BACKLOG.md:1555–1559` · `app/ponto/management/commands/diff_janela_he_total.py:19–22` · `app/ponto/management/commands/diff_calculador.py:43–48,76–78` · `app/ponto/tests/test_o93_dia_da_jornada.py:62–76` · `app/ponto/tests/test_l084_acusa_com_dia.py:21–39` · `app/ponto/tests/test_l084_vence_o_t8.py:164–191` · `app/ponto/tests/test_inventario_ausencia.py:107–111` · `x_arquivos_em_voo.md:113` |
| **O88 · O87 · O86 · O95 · O96 · O94 · O93 · O92** | O88/O86 cruzam geometria e ATA de PAR. **O87 já tem a validação na origem**, para os **7 templates** do censo histórico, com **1 vínculo ativo**. O95 tem saída para o DP e cruza `turnos.py`. O96 está fora da meta e toca cadastro de escala e motor. O94 espera `!` para o passivo de **14 colaboradores**. O93 também espera decisão de dinheiro. O92 deixa saldo em `porta_export.py`, `pdf_espelho.py` e `ponto/models.py`, todos reservados. `app/docs/BACKLOG.md:1561–1568` · `app/escala/models.py:365,625–669` · `x_arquivos_em_voo.md:49,85,94,107,113,122` |
| **O90 · O89 · O85 · O83 · O81 · O133 · O136 · O137-ESCALA** | **O90** já aceita hash ancestral, eliminando a recusa por uma diferença que seja só o avanço do push. **O89** espera `!` de desenho e toca motor. **O85** já tem caminho para somar o dia sem vínculo no fechamento. O saldo de cadastro vai ao admin. **O83** distribui as quatro classes entre obras existentes e cadastro. **O81** está depois de E5 e cruza espelho/cartório. **O133** tem saída simples registrada e estado atual do ciclo [nao verificado]. **O136** mede **2 colaboradores**, espera a espinha e cruza motor. **O137-ESCALA** já tem dono no registro e aguarda a fila de pouso. `app/docs/BACKLOG.md:1570–1576,1579,1582,1584` · `bin/tickets_placar.sh:28–36` · `app/ponto/services/fechamento.py:985–990,1054–1058` · `x_arquivos_em_voo.md:113,115,117–118` |
| **O141 · DOSSIES-DAS-CELULAS · SITUACAO-E-LAMPADA · O147 · O149 · O152** | O141 já entregou K1 e deixa baixas de registro em K4/K6. Dossiês é sequência da espinha. SITUAÇÃO cruza admin e views reservados. O147 mede **3 colaboradores e 4,11 h de diferença** na 09 e exige `!`. O149 já tem a classe C1 na lista de cadastro, para os **3 vínculos** citados. O152 ficou atrelada à O148 e sua posição é depois dos BOs. `app/docs/BACKLOG.md:1588–1590,1594,1596,1599` · `app/escala/services/cadastro_realidade.py:37,972–981` · `x_arquivos_em_voo.md:39,130` |
| **O155 · O156 · O159 · O162** | **O155** é a primeira linha para a qual a próxima ação cabe em contagem: comparar o gravado com os dias que `CelulaDia` marca como trabalho. O gravado conta `trabalho` e `ausencia` pela grade, e o selo pedido ainda precisa provar se há divergência. **O156** mede **325 de 520 colaboradores** historicamente e cruza o PDF de HJ-071. O topo ainda lê `total_trabalhadas` separado das linhas. **O159** tem `!`, **53 pessoas e 90 casos**, mas cruza a porta de ausência reservada. **O162** ainda mostra “dia único ou em aberto”. Cabe rótulo simples na origem da tela. Pessoas e dias [nao verificado]. `app/docs/BACKLOG.md:1601–1602,1605,1609` · `app/ponto/services/fechamento.py:1289–1296,1330` · `app/relatorios/pdf_espelho.py:438,554–558` · `app/templates/ponto/partials/painel_ausencia.html:124` · `x_arquivos_em_voo.md:49,140` |
| **O163 · O164 · O166 · O167 · O168-FILA-OPUS · O170 · O171 · O172 · O176** | O163/O164/O166 já têm raia ou agente registrados. O167 **já faz**: os quatro admins usam `SoLeitura`. O168-FILA-OPUS cruza DESLIGADO em `models.py`, `juizes.py` e `validacao.py`. O170 herda os pré-requisitos do juiz de chamado e alcança os mesmos arquivos. O171 mede **1 colaborador e 3 dias** e pertence ao saldo da defasagem do gravado, com fechamento reservado. O172 ainda omite a data na impressão, mas cruza `cartorio.py` e o caso de **1 colaborador e 2 dias** é comparado por célula. O176 ainda procura o rótulo nos títulos Git, com **0 liberações erradas** na amostra do anexo e corte pendente sobre a identidade da fatia. `app/docs/BACKLOG.md:1610–1614,1616,1618–1620,1624,2613` · `app/core/admin.py:58–75` · `app/colaboradores/admin.py:33,48` · `app/escala/admin.py:32` · `app/ponto/admin.py:38` · `app/ponto/services/cartorio.py:500–514` · `app/core/esteira_vigia.py:297–317` · `x_arquivos_em_voo.md:5,9,24,115,124` |

### Sonda única de leitura — O155

Escolhi as empresas **2, 3 e 4**, nas competências **09 a 11 de 2026**, com a janela real de cada empresa. A sonda conta colaboradores, dias-colab de trabalho, linhas divergentes e ausências de dado. Como o gravado é mensal, o delta em dias indica a diferença de contagem. As datas responsáveis pela divergência ficam [nao verificado]. Sintaxe conferida. Execução e totais [nao verificado]. `app/docs/BACKLOG.md:1601` · `app/ponto/janelas.py:66–69` · `app/ponto/models.py:402–415,450` · `app/escala/models.py:1820–1829,1975`

```python
import json
from collections import Counter

from django.db import DatabaseError, connection, transaction
from django.db.models import Count, Q

from colaboradores.models import Empresa
from escala.models import CelulaDia
from ponto.janelas import janela_fechamento
from ponto.models import FechamentoMensal


def contar():
    totais = Counter()
    colabs, divergentes = set(), set()
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION READ ONLY")
            cursor.execute("SET LOCAL statement_timeout = '60s'")
        for empresa in Empresa.objects.filter(pk__in=(2, 3, 4)):
            for mes in (9, 10, 11):
                inicio, fim = janela_fechamento(mes, 2026, empresa)
                gravado = dict(FechamentoMensal.objects.filter(
                    colaborador__empresa=empresa, mes=mes, ano=2026,
                ).values_list("colaborador_id", "dias_previstos"))
                celulas = CelulaDia.objects.filter(
                    colaborador_id__in=gravado, data__range=(inicio, fim),
                ).values("colaborador_id").annotate(
                    trabalho=Count("pk", filter=Q(trabalha=True)),
                )
                grade = {r["colaborador_id"]: r["trabalho"] for r in celulas}
                colabs.update(gravado)
                totais["linhas"] += len(gravado)
                for cid, previsto in gravado.items():
                    trabalho = grade.get(cid)
                    totais["sem_celula"] += trabalho is None
                    totais["sem_previsto_gravado"] += previsto is None
                    if trabalho is None or previsto is None:
                        continue
                    totais["comparaveis"] += 1
                    totais["dias_colab_trabalho"] += trabalho
                    if trabalho != previsto:
                        divergentes.add(cid)
                        totais["linhas_divergentes"] += 1
                        totais["delta_absoluto_dias"] += abs(trabalho - previsto)
    chaves = ("linhas", "comparaveis", "sem_celula", "sem_previsto_gravado",
              "dias_colab_trabalho", "linhas_divergentes", "delta_absoluto_dias")
    return dict({k: totais[k] for k in chaves}, colabs=len(colabs),
                colabs_divergentes=len(divergentes), erros=0, timeouts=0)


try:
    resultado = contar()
except DatabaseError as erro:
    causa = erro.__cause__
    timeout = (getattr(causa, "sqlstate", None) or getattr(causa, "pgcode", None)) == "57014"
    resultado = dict(erros=int(not timeout), timeouts=int(timeout))
print(json.dumps(resultado))
```

## 17/12 10:22 · sessao b58d8addf572 · - · - · origem=Ronald (tmux)

**Cinco achados consolidados bloqueiam** neste recorte. A parada do V2 se sustenta em B1, pela segunda lavra do mesmo fato em competência entregue. A 22 absorve o agendamento da célula, mas a batida conserva seu `on_commit`. A causa da 21 era a composição da REGEN síncrona com uma segunda passagem pós-commit. O ramo da célula foi corrigido e o da batida conserva o efeito. A segunda execução efetiva em produção está [nao verificado]. `app/docs/LEIS.md:115` · `x_causa_v6_21.md`, item 2 · `app/ponto/services/fechamento.py:2550` · `app/ponto/portas/regen_exportada.py:269` · `app/ponto/registro_batida.py:261` · `CLAUDE.md:162`

- **A4, releitura sem limite.** Nasceu antes da 22, presente em `309f5bca4/app/ponto/services/fechamento.py:1387`, ausente na região equivalente da `8946b97d6/app/ponto/services/fechamento.py:1078`. O POST de recálculo chama a lavra, que usa uma foto válida, toma Colaborador e lê novamente. `{}` na apuração e `None` sob trava, repetidos, recursam antes de gravar. O POST comum pode reportar sucesso parcial sem o veto específico, enquanto a chamada estrita propaga falha. **Bloqueia** por indisponibilidade da lavra do núcleo. A causa do loop em voltas anteriores e a ocorrência da alternância em produção ficam [nao verificado]. Cura em `fechamento.py:1373`: `None` vira veto motivado, foto válida diferente dá uma reapuração sob a mesma trava e nova divergência vira veto. Sem motor, novo aval para a cura após a parada. `app/ponto/urls.py:31` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:470` · `app/ponto/services/fechamento.py:1366` · `app/ponto/services/fechamento.py:1373` · `app/ponto/motor_calculo_v2.py:1732` · `app/ponto/services/fechamento.py:1811`

- **A5/B6, revogação de HE no acervo.** A main já revoga e relavra; a medida candidata e os vetos que permitem confirmar meia revogação são anteriores à 22. A base `309f5bca4` ainda tinha guarda expressa da porta para fatia elegível entregue ou paga. A volta exata em que essa guarda saiu está [nao verificado]. O cron `--apply` pega a atual ou anterior sem TXT em empresas ativas, mede os ativos com recusa vigente, e revoga se a ponta respondida excede o limite. A revogação pode regravar mensal, diária e ajuste na 11 paga. Se previsto ou foto falhar, confirma a decisão revogada sem essas lavras. O retrato parcial fica sem a relavra, mas a publicação posterior do lote ainda pode atualizar a foto integral. Total e cruzamento real do limite [nao verificado]. **Bloqueia** por acervo e pela mudança parcial silenciosa. O risco de revogar acervo elegível já tinha guarda conhecida, além da proibição do pouso. Cura na porta de revisão do cron ou no escritor, consultando o marco existente para separar efeito de mera versão de fato novo, e retirar a confirmação de revogação nos dois vetos em `fechamento.py:2499`. Novo aval; o retrato em si tem o dono O273. `app/config/crons.py:1691` · `app/ponto/management/commands/lavrar_he_pendente.py:31` · `app/ponto/services/he_pendente_lavrado.py:166` · `app/ponto/services/he_pendente_lavrado.py:200` · `app/ponto/services/he_pendente_lavrado.py:226` · `app/ponto/services/he_pendente_lavrado.py:332` · `app/ponto/portas/he.py:542` · `app/ponto/services/fechamento.py:2499` · `309f5bca4/app/ponto/portas/he.py:548` · `309f5bca4/app/ponto/services/fechamento.py:2532` · `8946b97d6/app/ponto/services/fechamento.py:2167` · `app/docs/BACKLOG.md:1752` · `x_aval_volta22.txt:1`

- **B1, dupla REGEN.** A main já tinha os dois caminhos. `materializar_passivo_validado --apply` entra no atomic, planta a batida de complemento avulso aceito com mensal aberto e geometria válida, agenda o fechamento das competências do fato, e na entregue chama a REGEN no ato. A REGEN consolida o efeito da célula e já lava mensal e diária. Ao commit, o callback da batida pode lavrar a mesma competência outra vez. É dupla substituição de dinheiro, sem prova de duplicação do valor nem de duas lavras confirmadas em produção. **Bloqueia e PARA**, pelos fundamentos acima. Menor cura na origem do ato do passivo: passar à REGEN os dias julgados também das batidas efetivamente plantadas depois de cada savepoint com sucesso, consolidar por competência, e manter no evento somente efeitos que a lavra do ato não assumiu. Preservar o ramo de passivo comum e a Pauta, com novo aval. `app/chamados/management/commands/materializar_passivo_validado.py:113` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:526` · `app/chamados/services/passivo_validado.py:534` · `app/chamados/services/passivo_validado.py:617` · `app/chamados/services/materializacao.py:1703` · `app/ponto/janelas.py:162` · `app/ponto/registro_batida.py:228` · `app/ponto/portas/celula.py:563` · `app/ponto/portas/regen_exportada.py:276` · `app/ponto/services/fechamento.py:2523` · `8946b97d6/app/ponto/portas/regen_exportada.py:274` · `8946b97d6/app/ponto/services/fechamento.py:2216` · `app/docs/BACKLOG.md:1806`

- **B2, deadlock com o POST.** A inversão no passivo já estava na main. O ciclo específico com a emissão nasce na 22, que adiciona aquisição de Colaborador após Empresa. Passivo toma C, planta e entra na REGEN. Com cobrança viva no trecho, a célula tenta E enquanto o POST já detém E e espera o mesmo C elegível. Pode abortar um ato; corrida real [nao verificado]. **Bloqueia** como regressão de concorrência e se enquadra na cura que quebrou a disciplina de trava. Cura local em `passivo_validado.py:426–438`: adquirir E antes de C, reler o dono e reiniciar se mudou. Novo aval; uma reforma geral pertence à obra de travas. `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/materializacao.py:2371` · `app/chamados/models.py:3202` · `app/ponto/portas/regen_exportada.py:269` · `app/ponto/portas/celula.py:264` · `app/folha/export.py:628` · `app/folha/views.py:104` · `app/folha/views.py:138` · `app/folha/views.py:189` · `8946b97d6/app/folha/views.py:135` · `8946b97d6/app/folha/views.py:182` · `app/docs/BACKLOG.md:2121`

- **B8, recálculo apaga aprovação.** Mesmo efeito na main. O POST de recálculo lê o mensal aberto sem travar a linha. A aprovação individual toma a linha, carimba e confirma. O recálculo grava o objeto aberto inteiro, e o `save` só rejeita a transição aprovado→aprovado. A 22 corrigiu o outro sentido, que repunha cifras da relavra na aprovação antiga, e o selo só cobre esse sentido. **Bloqueia** pela perda silenciosa de dado no escritor do núcleo. Causa distinta da volta 21, sem piora neste sentido em relação à main. Execução em banco [nao verificado]. Menor cura no escritor `fechamento.py:1442–1452`: obter o lock do mensal também na aberta antes de ler status, deixando o ramo aprovado gravar só cifras. Provar os dois interleavings e conservar o `ValueError`. Novo aval; a O282 trata do comportamento inverso e não é dono deste saldo. `app/ponto/urls.py:31` · `app/ponto/urls.py:33` · `app/ponto/views.py:1276` · `app/ponto/views.py:1539` · `app/ponto/services/fechamento.py:1450` · `app/ponto/services/fechamento.py:1642` · `app/ponto/services/fechamento.py:1900` · `app/ponto/models.py:496` · `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:223` · `8946b97d6/app/ponto/services/fechamento.py:1171` · `8946b97d6/app/ponto/services/fechamento.py:1363` · `8946b97d6/app/ponto/services/fechamento.py:1602` · `app/docs/BACKLOG.md:1762`

## 17/12 10:21 · sessao f87ba3de56c8 · - · - · origem=Ronald (tmux)

- **A1 — BLOQUEIA.** A main já deixa as duas fatias sem célula admitir a faixa inteira. A candidata restringe a admissão à dona na fatia elegível e conserva a admissão da fatia legada concorrente. O POST de recálculo chega a `apurar_por_fatia`, concatena períodos, salva mensal e soma trabalhadas na diária. É crédito repetido na mesma lavra. A invariante já era conhecida, inclusive na virada 10→11, que usa outra fronteira do mesmo problema. A cura local pode reutilizar o mapa de donos por identidade, hoje alimentado somente na troca com quatro marcas, antes de produzir rubricas. Provar pelo aval 22 cabe. Alterar admissão legada fora do recorte exige autorização. O dado de col820 não prova ausência de célula ou crédito duplicado [nao verificado]. `8946b97d6/app/ponto/services/fechamento.py:278,330,394,423` · `app/ponto/urls.py:31` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:174,418,456,499,538,563,635,1206,1499,1649,1705` · `app/ponto/services/dia_pago.py:206,398` · `app/docs/RELATO.md:3921` · `app/docs/BACKLOG.md:1549,2160` · `x_decisao_da_lei.md:80`.

- **A2 — BLOQUEIA pela dúvida sobre a perda de crédito oficial no C9.** A candidata conserva o ramo anterior à 22 que aplica os marcos, soma base mais cauda e retém HE sem `sim`. A main já tinha o recorte ordinário e publicava C9 separado. A emenda geral preserva a cauda que vira e o aval C9 diz que zera só HE automática e conserva o banco. A aplicação dessa exceção também aos 130 min *antes* e aos 130 min *depois* no vetor que não cruza meia-noite deve ser explicitada antes de chamar 740 de devido. A culpa específica da 21 era a sombra recomputar HE. A cura aqui seria publicar separadamente trabalho, base e pontas pendentes, preservando pausas, noturno, HE e dobra, nos escritores existentes da partição e da janela. Esses pontos exigem `!` novo. `309f5bca4/app/ponto/motor_calculo_v2.py:3385,3389,3393,3411` · `8946b97d6/app/ponto/motor_calculo_v2.py:3044,3053` · `8946b97d6/app/ponto/services/teto_na_lista.py:68` · `app/ponto/motor_calculo_v2.py:2147,2169,2182,3420,3425,3443,3505` · `app/ponto/services/fechamento.py:1499,1705` · `app/docs/LEIS.md:117` · `app/docs/PROMPTS.md:3635,3668` · `app/docs/RELATO.md:1129,5197` · `CLAUDE.md:167`.

- **A3 — BLOQUEIA.** A divergência antecede a 22. A Gestão consome o dia resolvido do período. O cron do indicador lê `p.c9` com o dia bruto e grava competência, vínculo e dono por essa data. A main publicava C9 separado. O segundo sintoma é específico da geometria, pois o realizado e a saída órfã do espelho também leem a receita legada. O número publicado de abertos do espelho vem dos períodos apurados, então a frase “o espelho publica um aberto” precisa dessa distinção. C9 de dois juízos já foi identificado. A cura do indicador, dentro do aval, é transportar `resultado.dia_da_jornada[id(p)]` com os mesmos PKs e usar esse dia nos três campos. No espelho, transportar o veredito elegível da passagem existente para realizado e órfãs. Ampliação da projeção exige aval. `309f5bca4/app/ponto/services/teto_na_lista.py:91,96` · `8946b97d6/app/ponto/services/teto_na_lista.py:68` · `app/ponto/motor_calculo_v2.py:1069,2940,3004,3011` · `app/ponto/turnos.py:68,2037` · `app/ponto/janela_he.py:211` · `app/ponto/services/espelho.py:360,371,430,620,684` · `app/ponto/services/he_pendente_lavrado.py:85,104` · `app/config/crons.py:561` · `app/ponto/management/commands/lavrar_teto_do_dia.py:28,34` · `app/ponto/services/teto_na_lista.py:93,96,113,144` · `app/escala/services/cadastro_realidade.py:432` · `app/docs/RELATO.md:155` · `app/docs/PROMPTS.md:3659,3675`.

- **A6 — DESCARTADO como bloqueio monetário e da 22.** A contribuição é atributo de memória e já existia em `309f5bca4`. O fechamento e o ajuste leem `saldo_banco_horas`. As referências que leem o atributo são testes. A comparação literal do motor com `309f5bca4` mostrou apenas os três sítios do aval. Se Ronald decidir retirar a instrumentação anterior, a cura é eliminar campo e atribuição e provar contribuição por rubricas. Isso pede `!` nos dois pontos. `309f5bca4/app/ponto/motor_calculo_v2.py:317,3185` · `app/ponto/motor_calculo_v2.py:317,3216` · `app/ponto/services/fechamento.py:1629,1712` · `app/ponto/services/dia_pago.py:388` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:100,154,203` · `x_texto_do_aval_do_motor.md:2`.

## 17/12 10:21 · sessao f4d317f30d01 · - · - · origem=Ronald (tmux)

### B3 — Formato recusado após aprovar

**BLOQUEIA.** Mesmo efeito na main. Cadastro novo ou edição aceita 11 dígitos porque o helper exige apenas dígitos ASCII e o campo permite 20. O POST `/folha/exportar/gerar/` usa o classificador e monta a rubrica de 44 caracteres, porque `zfill(10)` preserva o dígito extra. Sem fatia HE elegível, a pré-barreira retorna vazio. O POST aprova os mensais aptos e escreve a auditoria, depois retorna a recusa de layout sem rollback. A emissão fica sem arquivo e pode carimbar inclusive outros mensais aptos do lote. A candidata conserva esse efeito da main e entrega incompleta a barreira exigida na 22. Ocorrência em produção [nao verificado]. `app/config/urls.py:34`, `app/folha/urls.py:21`, `app/colaboradores/views.py:1180,1341,1410,1419`, `app/colaboradores/models.py:311`, `app/colaboradores/services/cadastro.py:53`, `app/folha/export.py:34,289,857`, `app/folha/porta_export.py:1593`, `app/folha/views.py:242,253,271`, `8946b97d66e1bfa89beb5d1638d7514a3e5809bd/app/folha/views.py:218,244`, `CLAUDE.md:162`, `x_aval_volta22.txt:1`.

A causa já identificada na 21 foi validar tarde demais, depois do carimbo. A 22 cobre a classe elegível, preservando o efeito na classe legada. A cura mínima cabe no aval, movendo a recusa de formato e de arquivo vazio antes de `_n_auto` e usando o mesmo validador na entrada direta de registro se essa barreira incluir a classe legada. Limitar a origem a 10 dígitos tem o dono cadastral registrado e requer autorização além da barreira da 22. `x_causa_v6_21.md`, seção “Outras invariantes afetadas”, item recusa de layout com número de linha [nao verificado], `app/folha/views.py:238,253,266,271`, `app/folha/models.py:185`, `app/docs/BACKLOG.md:2176`.

### B4 — Aberto veta TXT da empresa

**BLOQUEIA.** Nasceu na PAR antes da 22, presente também na `309f`. O clique abre a porta, que chama `selo_leitores_no_mesmo_numero`. Para elegível classificado sem impedimento próprio, a medição passa por `autoridade_do_periodo` e `apurar_por_fatia`. O aberto sem saída retorna do motor sem partição, mas entra na lista dos períodos HE. Se o dia já tem diária, o medidor acusa `base da HE ausente`. Se a diária falta, acusa primeiro falta da publicação diária. Essa falha pinta o carimbo da empresa e o POST recusa o TXT. A HE respondida é recorte da sonda. O produtor retorna antes de ler a decisão e a ausência de base precede a verificação da resposta. A main admitia rubricas válidas com aberto e excluía esse trabalhador do carimbo, condicionado às demais retenções. A certificação da PAR quebra essa propriedade; não altera dinheiro diretamente. Ocorrência em produção [nao verificado]. `app/folha/views.py:139,212`, `app/folha/porta_export.py:397,572,593,817,968,1387,1410,1636,1667`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219`, `app/ponto/services/espelho.py:1217`, `app/ponto/services/fechamento.py:596,604`, `app/ponto/motor_calculo_v2.py:3402`, `309f5bca4632641eb341a8fdbbb2317055f162ce/app/ponto/services/fechamento.py:608`, `309f5bca4632641eb341a8fdbbb2317055f162ce/app/folha/porta_export.py:405`, `8946b97d66e1bfa89beb5d1638d7514a3e5809bd/app/folha/views.py:191`, `8946b97d66e1bfa89beb5d1638d7514a3e5809bd/app/folha/export.py:947`.

Cura mínima em `porta_export.py:389–407`, conferir a base nos períodos/trechos efetivamente sujeitos à certificação, sem excluir fechados sem publicação nem confundir aberto integral com aberto que agrega trecho fechado. Sem motor. O bloqueio mínimo pertence ao V2, mas o aval 22 lista formato e publicação para TXT. Mudança desse predicado do selo pede aval novo. `app/ponto/motor_calculo_v2.py:3056`, `app/folha/porta_export.py:389`, `x_aval_v2.txt:1`, `x_aval_volta22.txt:1`.

### B5 — Registro vigente sem publicação `NOVO`

**BLOQUEIA pelo caminho novo com efeito após commit.** A main publica `NOVO` antes da transação registrar ou invalidar o anterior. O hunk da 21→22 também mostra `open(_pn)` antes do registro na 21 e adição de `on_commit` na 22, embora a descrição do laudo causal 21 fale em callback. Na 22, `regerar_txt_dominio --aplicar` trava a empresa, salva `ANTERIOR`, valida, confirma bytes/hash novos e invalida o vigente anterior. Em seguida pode falhar ao publicar. A exceção aborta o laço das empresas; a repetição idêntica volta a guardar `ANTERIOR` e sai antes de publicar. A situação tem volta porque a cópia fiel permanece baixável. Falha de disco real, concorrência e efeito externo [nao verificado]. `8946b97d66e1bfa89beb5d1638d7514a3e5809bd/app/folha/management/commands/regerar_txt_dominio.py:105,123`, `x_diff_21_para_22.txt`, hunks `-99/+133` e `-129/+172`, linha do anexo [nao verificado], `app/folha/management/commands/regerar_txt_dominio.py:72,81,141,159,166,178,181`, `app/folha/models.py:185`, `app/folha/views.py:570`.

A causa da janela pós-commit já tinha contenção e recuperação anteriores na PAR. A 22 recompõe publicação pós-commit e substituição atômica, e a recuperação da pasta está selada, mas o caso de disco continua sem recuperação na repetição. A cura mínima é relatar e isolar a falha por empresa, e republicar os bytes/hash do vigente no retry sem criar novo registro, usando o selo gravado ou destino determinístico. Conter e retomar a própria publicação cabe no objeto aprovado. Recuperação ampla/outbox é saldo do TXT, com dono vivo `app/docs/BACKLOG.md:3323`; a linha `3332` citada pelo anexo é TRIAGEM-TOPO nesta cópia. `309f5bca4632641eb341a8fdbbb2317055f162ce/app/folha/management/commands/regerar_txt_dominio.py:62,82,124,219,225`, `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:147`, `app/folha/management/commands/regerar_txt_dominio.py:141,166,178`, `x_aval_volta22.txt:1`.

### B7 — Pauta da 09 compara o pago consigo

**BLOQUEIA pelo entregável obrigatório.** Mesmo erro na main. O comando de produção em dry ou `--escrever` confirma a entrega, lê o gravado como pago, chama o recálculo sem `calcular_devido` e recebe o mesmo gravado pela guarda da 09. Para a fixture, sai `123/123`, embora o desvio da guarda produza zero devido. `sem_movimento` impede a Pauta nova e pode avisar erradamente que a anterior ficou velha. Não há regravação do acervo e o comando confere o hash. Ainda que se passe `calcular_devido=True`, a fábrica usa a versão de setembro pela competência fornecida. O requisito específico é experimentar a versão nova em memória para o DP; a ausência desse caminho obrigatório bloqueia apesar do mesmo efeito na main. Não há segunda escrita nem causalidade de parada V2 provada por este item. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:74,114,121,126,132,160,197,210,218`, `app/ponto/services/fechamento.py:992,1004,1176,1188,1206`, `app/core/regua_cct.py:443`, `app/ponto/services/cartorio.py:162,288,309`, `app/ponto/tests/test_par_pelo_turno_acervo.py:123,134,137`, `8946b97d66e1bfa89beb5d1638d7514a3e5809bd/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126`, `8946b97d66e1bfa89beb5d1638d7514a3e5809bd/app/ponto/services/fechamento.py:766`, `app/docs/BACKLOG.md:2432`, `x_leis.txt:12`, `CLAUDE.md:163`.

Cura em `pautas/...:126` e `fechamento.py:1176–1189`: usar o modo devido somente leitura e transmitir a versão candidata pelo mecanismo existente de seleção de HE, mantendo a janela da 09 e o caminho padrão pela sua versão histórica. O aval da regra cobre a finalidade. O recorte da 22 não inclui esse construtor de Pauta e pede autorização nova para incluí-lo. O dono funcional também consta em `app/docs/BACKLOG.md:2147`.

## 17/12 10:20 · sessao b7a577fbf576 · BO-[nome]-DESTRAVA · leitura · origem=Code

RESUMO: achado | obra abre nao | proximo: medir a gaveta real por perfil e data | onde: app/colaboradores/views.py:1074

### 1. Entrada de obra

**O bloco B mede 476 pessoa-dias de 76 pessoas** com `espelho_indefinida` no retrato, `folga_nao_definida` no cadastro consultado e um LIMBO vivo para a pessoa. O vínculo do chamado é por colaborador. O juiz L-099 classifica esse defeito da folga como `CADASTRO`. `x_sonda.py:106-121`, `x_sonda_saida.txt:4`, `app/chamados/services/limbo_folgas.py:214-222`, `app/ponto/management/commands/e6_oraculo.py:98-99`

**Os 402 pessoa-dias de 64 pessoas medem a frase da linha no modo leitura da foto.** A sonda chama `o_que_fazer(linha, hoje=hoje)` para cada data selecionada, sem passar a data da ocorrência nem `portas_visiveis`. A gaveta obtém a linha pelo colaborador, resolve os verbos gravados por data com o usuário e passa os botões autorizados, inclusive quando a lista é vazia. Assim, a mesma frase mensal pode ser contada em várias datas. `x_sonda.py:112-124`, `app/folha/retrato_folha.py:970-989`, `app/colaboradores/views.py:1074-1079`, `app/folha/retrato_folha.py:1100-1111`

**A cópia já oferece o Plano de Folgas ao admin quando a data tem o verbo publicado, o C19 ainda oferece a ação e o perfil passa no portão.** O DP padrão tem `ver_escalas` e a gaveta também exige `editar_escalas`. Reproduzi em memória o trecho da view com uma linha mista, com Plano gravado num dia e resposta devida em outro. A sonda e o admin retornaram “Plano de Folgas”. O DP padrão recebeu só a frase de resposta do colaborador. Em outra foto sintética, sem verbo para o dia cadastral, a sonda e os dois perfis retornaram a frase de resposta mesmo com o Plano disponível no dublê do C19. `app/folha/tests/test_os6_botao_do_dia_c5.py:24-36`, `app/folha/portas_retencao.py:247-263`, `app/chamados/services/tarefa_do_dia.py:1008-1016`, `app/colaboradores/views.py:991-994`, `app/colaboradores/mixins.py:363-370`

**A abertura fica pendente.** Há defeito reproduzível na orientação, mas o total de pessoas e datas afetadas na gaveta real por perfil, e eventual dinheiro errado já exportado, ficam **[nao verificado]**. A ENTRADA-DE-OBRA exige esse alcance. A criação de escala 6x1 já tem validação de folga, e o LIMBO já orienta a correção na origem. Para o erro de orientação, cabe o aviso simples por data vindo da lavra, com o destino que já existe. A próxima medição deve passar pelo leitor da gaveta com as permissões de admin e DP e conferir o texto e o destino da própria data. O comando existente já usa o leitor por usuário para medir os estados das datas. `CLAUDE.md:233-238`, `app/escala/services/cadastro_tipo.py:154-165`, `app/ponto/management/commands/detectar_ausencias.py:195-217`, `app/folha/management/commands/sondar_botoes_do_retrato.py:31-43`, `app/folha/management/commands/sondar_botoes_do_retrato.py:61-76`

### 2. Origem e censo

- **Texto exibido.** `DESTRAVA['colab']` define a frase. `o_que_fazer` publica o campo da gaveta e, sem rótulo de botão visível, usa o fio mensal `colab`. `painel_colaborador` é o chamador de produção encontrado e o partial imprime `r.valor`. `o_que_segura` escreve outro `destrava`, por dia, no retorno da ferramenta individual, com zero chamadores de produção encontrados na cópia. `app/folha/fora_da_folha.py:47-50`, `app/folha/retrato_folha.py:1100-1127`, `app/colaboradores/views.py:1076-1089`, `app/templates/folha/_retrato_o_que_fazer.html:33-39`, `app/folha/fora_da_folha.py:324-333`, `app/docs/BACKLOG.md:1156`
- **Campos gravados.** `fora_da_folha` lê a porta diária do C19, publica `tarefas_retencao` e agrega os fios. `montar_linhas` grava esse agregado na chave mensal `dono` e leva as publicações diárias para o JSON. O único escritor persistente é `lavrar_retrato_folha --apply`. Na leitura, `fio_da_linha` lê `dono`. `portas_retencao` lê as tarefas para reunir datas, verbos, estados e destinos. `portas_e_dias_da_linha` e `o_que_fazer` consomem essas publicações na gaveta e na leitura da foto. `app/folha/fora_da_folha.py:98-116`, `app/folha/fora_da_folha.py:245-279`, `app/folha/retrato_folha.py:473-486`, `app/folha/retrato_folha.py:1224-1253`, `app/folha/management/commands/lavrar_retrato_folha.py:65-79`, `app/folha/portas_retencao.py:130-159`, `app/folha/portas_retencao.py:174-263`, `app/folha/retrato_folha.py:1021-1065`
- **Por que o juiz não chega.** O `dono` mensal guarda o fio da tarefa. A publicação diária também deriva `dono` desse fio. Nenhum dos dois transporta a resposta L-099 de `InsumosDoDono.dono`. O C19 já oferece `plano_folgas` para o caso aplicável, mas essa oferta depende da tarefa e do portão. **Juízes novos = 0.** `app/folha/portas_retencao.py:287-314`, `app/chamados/services/tarefa_do_dia.py:775-785`, `app/folha/portas_retencao.py:14-31`, `app/ponto/management/commands/e6_oraculo.py:182-195`, `app/docs/LEIS.md:59-60`

### 3. Menor cura na origem

Na lavra, usar `InsumosDoDono.dono` para os dias candidatos e gravar a resposta L-099 junto à publicação da **data**. Reusar `pais_limbo_vivos` em lote para a referência ao chamado do colaborador. A gaveta lê a chave e mostra a orientação de cadastro naquela data, com o Plano ou o chamado pelos portões existentes. Para o DP sem acesso de edição, cabe a instrução já usada no Plano para encaminhar o colaborador e a data ao administrador. O fio da resposta devida continua vindo do C19. O caminho de `InsumosDoDono` que pode abrir o espelho fica na lavra. `app/docs/BACKLOG.md:1156`, `app/ponto/management/commands/e6_oraculo.py:162-172`, `app/ponto/management/commands/e6_oraculo.py:182-195`, `app/chamados/services/limbo_folgas.py:214-222`, `app/chamados/services/tarefa_do_dia.py:1146-1151`, `app/templates/escala/plano_folgas.html:45-47`, `app/docs/LEIS.md:151`

**A chave chega na próxima lavra com `--apply` daquela empresa e competência.** A gaveta já pode revalidar um destino quando a foto antiga contém o verbo. O JSON gravado só é substituído pelo lavrador. `app/folha/portas_retencao.py:247-263`, `app/folha/management/commands/lavrar_retrato_folha.py:54-79`

### 4. REDs pela regra

Expectativas para escrever antes da cura, pela L-110. `app/docs/LEIS.md:138`, `CLAUDE.md:22-23`

1. **RED — Folga indefinida, LIMBO vivo, admin com acesso.** A data orienta a correção de cadastro e leva ao Plano do mês civil da data ou ao LIMBO autorizado, inclusive quando outro dia põe a linha mensal no fio `colab`. `app/docs/BACKLOG.md:1156`, `app/chamados/services/tarefa_do_dia.py:945-947`, `app/folha/fora_da_folha.py:109-115`
2. **RED — Mesmo dia, DP padrão.** A data informa que a folga precisa de correção e orienta o encaminhamento ao administrador. O botão de edição exige o portão atual. `app/colaboradores/views.py:991-994`, `app/colaboradores/mixins.py:363-370`, `app/templates/escala/plano_folgas.html:45-47`
3. **RED — Dia em que o colaborador realmente deve responder.** A resposta continua atribuída ao colaborador, inclusive se o admin já puder validar. Numa linha mista, o outro dia mantém sua própria orientação de cadastro. `app/docs/LEIS.md:151`, `app/chamados/services/tarefa_do_dia.py:813-847`
4. **RED — Outra causa de `indefinida` ou LIMBO encerrado.** A falta de período parcial e a falta de vínculo seguem as portas próprias. Um LIMBO encerrado fica fora da seleção de referência viva da nova lavra. `app/folha/portas_retencao.py:14-31`, `app/chamados/services/limbo_folgas.py:214-222`
5. **RED — Foto anterior à chave e relavra.** A foto anterior abre com os fatos que contém. Após relavrar, a data recebe a nova orientação, com prova de que abrir a gaveta não chama `InsumosDoDono` nem o motor. `app/folha/retrato_folha.py:1033-1059`, `app/folha/management/commands/lavrar_retrato_folha.py:65-79`, `app/ponto/management/commands/e6_oraculo.py:162-169`

### 5. Arquivos e mão

Recorte proposto em `app/folha/fora_da_folha.py`, `app/folha/portas_retencao.py`, `app/folha/retrato_folha.py` e nos testes da gaveta. Esses caminhos estão fora da lista de arquivos em voo fornecida. O recorte reutiliza `app/chamados/services/limbo_folgas.py`, reservado por PREVISTO, e o portão de `app/colaboradores/views.py`, listado em DESLIGADO e PREVISTO. **Mão única.** Padrão literal `CQRS com projecoes reconstruiveis`. `x_arquivos_em_voo.md:1-143`, `app/folha/tests/test_os6_botao_do_dia_c6.py:122-142`, `CLAUDE.md:157-161`, `app/docs/GLOSSARIO.md:25`

### 6. Perguntas de lei

**Zero.** L-001 e L-002 cobrem origem e testemunha. L-099 e L-129 respondem pelo cadastro da folga e pela pergunta realmente devida. L-110 e L-111 cobrem os REDs e o sítio sem chamador. L-121 cobre a reconstrução da projeção. O que falta para decidir a abertura é medição pela gaveta real. `app/docs/LEIS.md:59-61`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:138-144`, `app/docs/LEIS.md:151`, `CLAUDE.md:199-203`, `CLAUDE.md:233-238`

## 17/12 10:17 · sessao 51bc774257b3 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | obras prontas 0 | proximo: contar pares noturnos partidos no lote de passivo validado | onde: app/docs/BACKLOG.md:1241

Percorri o anexo vivo de **1216, PUBLICA-NO-EVENTO, até 1422, O104**, última linha completa. Vi o início de O103 na **1423**, cortado no anexo. As linhas correspondentes na cópia são 1215, 1421 e 1422. A identidade Git da cópia com o hash informado fica [nao verificado]. `x_backlog_vivo.md:1216,1422–1423` · `app/docs/BACKLOG.md:1215,1421–1422`

**A primeira linha que ficou só à espera de número foi LOTE-AGRUPA-POR-DIA-E-RASGA-O-PAR-DA-MEIA-NOITE.** O corte já escolheu o turno previsto da célula. O lote ainda agrupa pelo dia admitido, que prefere `data_evento` quando preenchido. A medida antiga registra 51 perguntas em 32 dias-colab, quatro pares partidos e população distinta [nao verificado]. Validação de cadastro ou aviso pode orientar o tratamento manual, mas o agrupamento do lote precisa mudar para as pontas chegarem juntas à guarda. A sonda abaixo conta a classe que ainda chega a esse ponto. `app/docs/PROMPTS.md:1439` · `app/docs/BACKLOG.md:1241` · `app/chamados/services/passivo_validado.py:105–129,371–405,556–565`

### Linhas abertas, em ordem

Usei o anexo vivo para o estado da fila e a cópia para os endereços e o comportamento do código. A evidência disponível para POS-20 é **19/20**. A moratória geral de ferramenta caiu no registro de 13/12. As esperas de B3 anotadas por obra continuam sendo julgadas pela própria linha. `app/docs/HANDOFF-SESSAO.md:23–35` · `app/docs/RELATO.md:4469` · `app/docs/BACKLOG.md:1194–1195`

| Linha na cópia | Julgamento |
|---|---|
| **PUBLICA-NO-EVENTO** | Parte 1 pousada. A cópia tem a unit `.path`, a cobrança no `--conferir` e a rede em `relato.sh`. A parte 2 dependia da medida de RELATO-ETAPAS-DO-CUSTO, encerrada como morta. `app/docs/BACKLOG.md:1215,1222` · `bin/hasner-codex-estado.path:4` · `bin/recursos.sh:43` · `bin/relato.sh:163` |
| **PORTAO-DE-FATURAMENTO** | A linha trata da porta de turno autorizado por data e ainda traz pergunta de ordem. PORTA-CELULA-EDITADA e JORNADA-EXCEPCIONAL-POR-DATA foram encerradas na conciliação. O portão geral tem o pré-requisito próprio de 20/20 e 15 invariantes. A linha nomeia **1 pessoa e 1 dia**. `app/docs/BACKLOG.md:828,1216,1696` · `app/docs/LEIS.md:143` |
| **GRUPO-1-DATA-SAIDA-ESPERADA** | O sítio citado foi removido. A cópia encaminha a pergunta para `resolver_data_evento`. A linha tem **1 troca de vínculo** como caso e deixa o alcance atual [nao verificado]. `app/docs/BACKLOG.md:1217` · `app/escala/utils.py:1001` · `app/escala/servico_jornada.py:495–508` |
| **FIO-MORTO-SEM-REPARADOR** · **[nome]-NOTURNO-DIA-CIVIL** | Ambas já estavam em medida. FIO-MORTO nomeia três casos do dia e um histórico, sem total de pessoas ou dias. A noturna nomeia uma pessoa e pede comprovar se o emissor ainda cria perguntas em D+1. Os totais atuais ficam [nao verificado]. `app/docs/BACKLOG.md:1218–1219` |
| **E2-EMISSORES-FATOS-DO-DIA** | O detector ainda usa `fatos_do_dia` para vetar só `feriado`. Sombra de 30 dias, **4 pessoas e 8 faltas abertas em folga**. A triagem manda à lista do DP. Também espera o contrato 20 e cruza o detector de DESLIGADO. `app/docs/BACKLOG.md:1220` · `app/ponto/management/commands/detectar_ausencias.py:616–623` · `x_arquivos_em_voo.md:34` |
| **CHAVE-DE-ENTRADA-INCOMPLETA** · **DETECTOR-SO-A-1A-PAUSA** | CHAVE exige um caso medido de célula velha e cruza o cartório de PAR. DETECTOR espera o sítio 1 do grupo e ainda lê `marcos_turno`; número atual da classe [nao verificado]. `app/docs/BACKLOG.md:1221,1224` · `app/ponto/services/cartorio.py:500` · `app/chamados/detector_anomalias.py:180–187` · `x_arquivos_em_voo.md:115` |
| **GRUPO-1-LISTA-CODEX-T11** · **CONTRATO-20-E2-QUAL-ATO** | T11 cruza `turnos.py` de PAR e `veredito_celula.py` de PREVISTO. E2 segue atrás de O-OUTBOX no anexo vivo, embora a linha-mãe registre O-OUTBOX no ar. A cura dos emissores ainda cruza `detectar_ausencias.py`. O anexo mede **16 cobranças vivas, 10 pessoas e zero em competência entregue**. Dias distintos [nao verificado]. `app/docs/BACKLOG.md:817,1227–1228` · `x_arquivos_em_voo.md:34,122,142` |
| **PERGUNTA-VIVA-NAO-MORRE-NO-DIA-MUDADO** · **PASSIVO-VIVA-EM-DISPUTA-FECHADA** | A primeira segue sem vez, com **99 chamados** históricos e uma fatia de lei respondida. O passivo registra **9 disputas** e encaminha quatro reaberturas pelo acervo. A classe das outras cinco segue a medir. O resíduo em validação cruza DESLIGADO. Pessoas e dias distintos [nao verificado]. `app/docs/BACKLOG.md:1233–1235` · `x_arquivos_em_voo.md:19,24` |
| **JUIZ-DE-DONO-DO-DIA** | Pede aval próprio e censo, atrás de F5, CADEIA e FERIADO. O Cadastro × Realidade já chama `InsumosDoDono.dono`; o corte trata do dono do dia da **pergunta**. O anexo registra **787 perguntas em 394 dias-colab**. Pessoas distintas [nao verificado]. `app/docs/BACKLOG.md:1236` · `app/docs/CORTES.md:631` · `app/escala/services/cadastro_realidade.py:220–243` |
| **O210-COL417-COL931** · **GATE10-ESTRUTURA-EM-4-RUBRICAS-DA-10** | O210 é complemento de relavratura, com **2 pessoas** e dias divergentes [nao verificado]. Cruza fechamento reservado. GATE10 mede **34 pessoas** no conjunto e **109 dias-colab de ESTRUTURA em 26 pessoas**. Segue por rubrica e cruza PAR onde a cura chega ao motor. As classes CADASTRO e BATIDA vão ao DP. `app/docs/BACKLOG.md:1237–1238,1657` · `x_arquivos_em_voo.md:113,118,124` |
| **LOTE-AGRUPA-POR-DIA-E-RASGA-O-PAR-DA-MEIA-NOITE** | **Só falta medir** para o escopo que agrupa no próprio `passivo_validado.py`, consumindo a célula já carregada. O corte de 25/10 resolve a escolha da chave. Se a cura exigir mudar a âncora ou o escritor da pergunta, passa a cruzar DESLIGADO. `app/docs/BACKLOG.md:1241` · `app/docs/PROMPTS.md:1439` · `app/chamados/services/vigia_carimbo.py:114–127` · `x_arquivos_em_voo.md:9,19` |
| **GATE-EXPORT-10** · **UNIVERSO-DE-PERGUNTA-DO-DIA-SAO-DOIS** | GATE tinha **184 dias de HE sem decisão** e espera o DP ou `!`. UNIVERSO tem a FK da pergunta como autoridade decidida, mas o cartório ainda lê pelo chamado e o vigia pela FK. Cruza `cartorio.py` de PAR e tem o gatilho da O243. A amostra antiga era de **210 dias**, com **20 perguntas só na FK e 3 só no fio**. Pessoas distintas [nao verificado]. `app/docs/BACKLOG.md:1251,1254,1667` · `app/docs/PROMPTS.md:1349,1439` · `app/ponto/services/cartorio.py:1621–1625` · `app/chamados/services/vigia_fio.py:617` · `x_arquivos_em_voo.md:115` |
| **O256** · **DISPUTA-FECHADA-SEM-RESOLUCAO** · **VIGENCIA-SOBREPOSTA-COL515** | O256 saiu da grade. O resíduo do Retrato por dia tem vez depois da espinha e alcança a tela reservada por UI-SETAS. DISPUTA exige corte para tornar a resolução obrigatória, cruza `models.py` e tem **30 de 4.682 disputas**. VIGÊNCIA é **1 pessoa e 11 dias** em vínculos inativos. Cabe validação de cadastro com `vigencias_sobrepostas`, com o serviço de vínculo reservado. `app/docs/BACKLOG.md:1256–1258` · `app/chamados/models.py:2088` · `app/colaboradores/services/vinculo.py:503` · `x_arquivos_em_voo.md:9,31,54` |
| **WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA** · **VINCULO-LINHA-DO-TEMPO** · **FAMILIA-FASE-12x36** | O alcance do WIZARD já foi fechado e o aviso está em construção. VÍNCULO tem saída simples registrada na validação existente. FAMÍLIA já executou os cinco itens e espera `!` para as propostas. O serviço de vínculo está reservado. `app/docs/BACKLOG.md:1275,1283–1284` · `app/colaboradores/services/vinculo.py:53–76` · `x_arquivos_em_voo.md:31,78` |
| **O-DIA-PAGO S5** · **O-JANELA-HE** | S5 é a troca por etapas, com `!` para trocar o escritor e interseção com PAR. O-JANELA-HE tem saída simples por comportamento já entregue e aguarda smoke no registro. `app/docs/BACKLOG.md:1288,1290,1297` · `x_arquivos_em_voo.md:110,113,116` |
| **CHAMADO-NASCE-EM-EXPORTADA** · **DISPUTA-4418-ABERTA-COM-TUDO-RESOLVIDO** | CHAMADO tem **12 de 6.234 chamados em 30 dias, 10 pessoas**, dias distintos [nao verificado]. A guarda de abertura segue atrás de DESLIGADO por arquivo comum. DISPUTA-4418 espera RAIZ-DA-DISPUTA e nomeia **1 disputa, 1 pessoa e 61 perguntas**. `app/docs/BACKLOG.md:1293–1294,2600` · `app/chamados/services/abertura.py:19` · `x_arquivos_em_voo.md:9–10` |
| **GRUPO-D-DIA-ACUSA-SEM-FIO** · **COL900-VINCULO-X-CELULA** · **COL882-O-PROXIMO-COL515** · **DISPUTA-S84-RETRO-PASSIVO** | GRUPO D tem C5 no ar e encaminha o passivo de cadastro/batida ao DP. COL900 mede **7 pessoas, 84 dias** e espera `!` da exportada. COL882/COL502 são **2 pessoas, 49 dias-colab**, com `!` de vínculo. S84 mede **191 pessoas, 566 dias, 819 batidas**, mas a cura de origem cruza `materializacao.py` de DESLIGADO e a aplicação tem portão próprio. `app/docs/BACKLOG.md:1295–1300` · `x_arquivos_em_voo.md:19,31,114` |
| **BUG-APP-SESSAO-401** · **UI-ANEXO-AUSENCIA** | 401 tem o lado admin entregue e a metade app espera smoke nas duas cascas. O caso registra **1 pessoa e 3 plantões**. ANEXO já desenha o histórico pelo tipo real. Conversão HEIC espera rebuild e O30 F3. O anexo conta **3 HEIC em 440 documentos**, pessoas e dias [nao verificado]. `app/docs/BACKLOG.md:1304–1305` · `app/templates/ponto/partials/painel_ausencia.html:205–230` · `app/ponto/services/dia_decidido.py:664` |
| **ABSOLVIDA-TEXTO-PLANTAO** · **UI-REGULARIZAR-FALA-A-LINGUA-DO-ADMIN** | POS-20 e CADEIA. REGULARIZAR também espera aval da tela e toca o fluxo da regularização em DESLIGADO. `app/docs/BACKLOG.md:1308–1309` · `app/docs/HANDOFF-SESSAO.md:35` · `x_arquivos_em_voo.md:20,28` |
| **GESTAO DE HE: LISTAGEM, FORMA, B2** · **COL369-TRES-RESTANTES** | LISTAGEM e B2 têm entrega registrada com smoke pendente. FORMA já tem linha expansível e ciência no template; autorizar só uma ponta continua como pergunta de lei. COL369 espera a Gestão de HE, tem `!` de vínculo e cruza motor/fechamento de PAR e vínculo de DESLIGADO. `app/docs/BACKLOG.md:1311–1314` · `app/templates/ponto/gestao_he.html:83,98–104,261–263` · `x_arquivos_em_voo.md:31,113,118` |
| **BO-354** · **E6-14** · **O-FOLGA-DIA-ERRADO** · **O-GEO-DECISAO** · **O73b** · **CORTE-B-30** | As linhas trazem congelamento ou ordem da obra estrutural. FOLGA espera lei e pode levar o admin à correção de cadastro. GEO espera corte escrito e cruza `acoes_chamado.py`; o complemento de ping tem vez e medida próprias. O73b e CORTE-B-30 são acertos por pessoa. `app/docs/BACKLOG.md:1317–1323` · `app/docs/LEIS.md:116` · `x_arquivos_em_voo.md:11,35` |
| **O214** · **PLACAR-ESTRUTURAL** · **O98** · **R1** | O214 espera `!` do apply e smoke. O resíduo do PLACAR na 09 espera `!` e a linha tem saída simples registrada. O98 é documentação com saída simples registrada. R1 caiu a **1 caso em 98** e espera `!`. `app/docs/BACKLOG.md:1328–1334` |
| **SUITE-DO-NUCLEO-ENTRA-NA-REGUA** · **L111-ORFAOS-DO-MOTOR** | SUITE é instrumento já construído em raia, com GUARDA 2/O135 no pouso. L111 cruza os dois arquivos de PAR e a premissa de dois órfãos envelheceu: a cópia já chama `feriado_em_dobra_do_ciclo` em dois sítios. `app/docs/BACKLOG.md:1336–1337` · `app/ponto/calculador/regras.py:313,425,787` · `x_arquivos_em_voo.md:110,113` |
| **BO-PILULA-DISSONANTE-FALLBACK** · **BO-ABONO-PARCIAL-MADRUGADA-D1** · **BO-V3-PONTUALIDADE-SEM-PARCIAIS** · **BO-LAVRA-ORACULO-PARCIAL-SEM-PERIODO** | PÍLULA ainda troca a fonte por `qs_na_fila().count()` quando a leitura viva falha. Cabe indicar indisponibilidade na origem; ocorrências e alcance [nao verificado]. MADRUGADA cruza motor/turnos de PAR e teve **0 parciais** no recorte anterior. V3 já passa `parciais` ao juiz inclusive via `reler`. LAVRA ORÁCULO cruza `dia_pago.py` e `fechamento.py` de PAR. `app/docs/BACKLOG.md:1340–1343` · `app/core/context_processors.py:84–93` · `app/ponto/calculador/periodo.py:468–470,812–817` · `x_arquivos_em_voo.md:113,116,118,122` |
| **BO-TRI-R3-8, R2-1, R2-2, R2-6** · **R8-5, R4-3, R8-1, R5-7, R6-4/5/6/7** | Os quatro primeiros são fatias de FERIADO/O214. R8-5 tem `!`: a porta recusou a comp. 11, **42 no passivo, 26 seguram a folha**, delta em dinheiro [nao verificado]. Os demais são fatias de O24, E4C-F8, E4D ou CDV. CDV-D2 cabe em rótulo na origem. D4 e D1 já têm baixa por medida de **3 e 0 pessoas**, respectivamente. `app/docs/BACKLOG.md:1344–1355,2177–2180,2476,2696,2920` |
| **PAR-NAO-ADJACENTE** · **O261-E-F2-FILA / FILA-V2** · **REABERTURA-RECUSADA-DEDUP** | PAR tem uma volta reprovada pela lei do par aninhado, **1 pessoa e 1 dia** nomeados; alcance atual [nao verificado]. As filas O261 dependem do pouso F2 e cruzam DESLIGADO em materialização, models ou relavra. REABERTURA foi cancelada como ruído de log. `app/docs/BACKLOG.md:1366–1369` · `x_arquivos_em_voo.md:9,19,22` |
| **ADMIN-ESCREVE-EMPRESA-FORA-DA-PORTA** | A cópia torna `regime_trabalhista` somente leitura no admin, mas deixa o restante da edição. A linha espera a decisão de forma depois dos contratos e cruza `admin.py` e `estrutura.py` de PREVISTO. **15 campos, 8 de HE**. Pessoas e dias [nao verificado]. `app/docs/BACKLOG.md:1373` · `app/colaboradores/admin.py:8–19` · `app/colaboradores/services/estrutura.py:18` · `x_arquivos_em_voo.md:130,132` |
| **O238** · **O239** · **O227** | O238 ainda carimba `atualizado_em` na invalidação e aponta a trilha para `FechamentoMensal` com PK do colaborador. PAR reserva ambos os arquivos; o anexo cita **7 pessoas** na trilha e **123 linhas em 9 dias** do carimbo. O239 tem **2 pessoas**, origem das duas escritas [nao verificado] e `!` para ato na exportada. O227 já condiciona a guarda ao modo de escrita, inclusive à lavratura avulsa. `app/docs/BACKLOG.md:1379–1380,1384` · `app/ponto/services/fechamento.py:719–748,1954–1960` · `app/ponto/portas/regen_exportada.py:288–303` · `x_arquivos_em_voo.md:114,118` |
| **O128** · **O140** · **BUG-8792** · **O121** · **O122** | O128/O122 são da tela de tipos em voo. O140 já tem campo, lavra e porta de backfill na cópia; execução do backfill [nao verificado]. BUG-8792 ainda lê `Ausencia` pelo catálogo, com **1 pessoa e 2 dias** nomeados, e cruza export de PAR. O121 depende da ordem registrada e cruza vínculo e porta de célula. `app/docs/BACKLOG.md:1393,1398–1403` · `app/ponto/services/dia_pago.py:378,632,710–711` · `app/folha/export.py:169–185` · `x_arquivos_em_voo.md:31,85–87,96,104,125` |
| **O125** · **O117** · **O108** · **O105** | O125 já foi julgado com **2 pessoas e 2 dias**. O117 mediu **0 em 20.317 células com marcos nulos** e só espera corte se for tratar a colisão mesmo assim. O108 tinha `!` registrado; a cópia já passa ao motor os insumos de dias previstos e justificados. O105 ainda deriva o bloco de faltas na hora do TXT; tem **1 pessoa e 1 dia** no caso, espera `!` e cruza export de PAR. `app/docs/BACKLOG.md:1406,1408,1417,1420` · `app/ponto/services/espelho.py:1160–1161` · `app/folha/export.py:843–855` · `x_arquivos_em_voo.md:104` |

### Sonda única de leitura

Conta perguntas admitidas no lote, na mesma célula e competência, com uma entrada e uma saída em datas civis distintas que o agrupador atual separa. Conta também pessoas, datas e dias-colab. É a assinatura do par partido, antes da guarda de geometria. A sintaxe foi conferida. Execução e totais [nao verificado]. `app/chamados/services/vigia_carimbo.py:82–127` · `app/chamados/services/passivo_validado.py:371–418,556–565,605–649` · `bin/sonda_leitura.sh:4–15,233–240`

```python
import json
from collections import defaultdict

from django.db import DatabaseError, connection, transaction
from django.utils import timezone

from chamados.services import passivo_validado as lote


def contar():
    grupos = defaultdict(list)
    universo = admitidas = 0
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION READ ONLY")
            cursor.execute("SET LOCAL statement_timeout = '60s'")
        for p, classe, slot in lote.classificar(com_slot=True):
            universo += 1
            if classe != "sem_plantio_nenhum" or not p.celula_id:
                continue
            colab = p.disputa.colaborador
            ancora = lote._dia_do_plantio(p, slot.ts)
            dia, recusa = lote._dia_admitido_no_lote(p, ancora, slot)
            if recusa or lote._k6_que_barra(colab, (p,)):
                continue
            admitidas += 1
            competencia = lote._competencia(dia, colab.empresa)
            chave = (colab.pk, p.celula.data, p.celula_id, competencia)
            grupos[chave].append((p, slot.ts, dia, slot.tipo))

    pares = []
    for chave, itens in grupos.items():
        if len(itens) != 2:
            continue
        entrada, saida = sorted(itens, key=lambda item: item[1])
        if (entrada[3], saida[3]) != ("E", "S"):
            continue
        if timezone.localdate(entrada[1]) == timezone.localdate(saida[1]):
            continue
        if len(lote._dias_do_par([item[:3] for item in itens])) == 2:
            pares.append(chave)
    return dict(universo_perguntas=universo, admitidas_com_celula=admitidas,
                pares_partidos=len(pares), colabs=len({c[0] for c in pares}),
                dias_distintos=len({c[1] for c in pares}),
                dias_colab=len({c[:2] for c in pares}), erros=0, timeouts=0)


try:
    resultado = contar()
except DatabaseError as erro:
    causa = erro.__cause__
    timeout = (getattr(causa, "sqlstate", None) or
               getattr(causa, "pgcode", None)) == "57014"
    resultado = dict(erros=int(not timeout), timeouts=int(timeout))
print(json.dumps(resultado))
```

## 17/12 10:16 · sessao e411fafcfe95 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 3 | proximo: corrigir o crédito por PK e repetir as provas de lavra | onde: app/ponto/services/fechamento.py:633

**BLOQUEIA**

1. **Crédito duplicado na sobreposição.** Reproduzi pela `apurar_por_fatia` um 6x1 encerrado que ainda cobre D, um 12x36 ativo dono de D, sem célula, e um par `20:00–00:00`. O mensal e a diária recebem **480 min em vez de 240**. A fatia legada ainda aceita o par e a composição concatena os dois créditos. A main já permitia a sobreposição sem célula. O dado de col820 confirma a sobreposição, mas a ausência de célula nesse caso fica [nao verificado]. `app/ponto/services/fechamento.py:418–459,563–573,633–649` · `x_gabarito_e_limites_do_motor.md:17`
2. **C9 retira trabalhado junto com a HE.** Na apuração mensal simulada, escala `08–16`, janela ativa e batidas `05:50–18:10` fecham C9 de **740 min**. Sem decisão ou com `não`, a regra retém a HE e conserva o crédito. Saem **480 trabalhados, HE 0/0 e 260 recortados**. Com `sim`, saem **740 e HE 120/140**. A main tinha o recorte legado, mas ainda não publicava esse C9 fechado. `app/docs/PROMPTS.md:3635` · `app/ponto/motor_calculo_v2.py:3417–3444,3501–3506`
3. **C9 tem dois dias e dois estados de fechamento.** No feriado D, `20–00` seguido de `05–18` herda os **780 min** do segundo par para D. A Gestão recebe a pendência em D, mas o indicador publica D+1 para os mesmos PKs. Também reproduzi `19–12` como **um fechado** no motor e **um aberto mais uma saída órfã** na receita usada pelo espelho. A geometria legada já existia na main. A divergência com o C9 publicado é nova. `app/ponto/motor_calculo_v2.py:2939–2943,3002–3013` · `app/ponto/services/teto_na_lista.py:89–114` · `app/ponto/services/espelho.py:620` · `app/ponto/turnos.py:2037`
4. **Releitura sem limite.** Na lavra, uma foto `{}` seguida de falha `None` deve recusar a escrita com motivo. Alternando esses retornos no ramo real, obtive `RecursionError` após 500 chamadas simuladas. A main não tinha essa recursão. A trava compartilhada do colaborador e os testes de duas conexões existem. A execução em PostgreSQL fica [nao verificado]. `app/ponto/services/fechamento.py:1366–1390` · `app/ponto/portas/he.py:151,214–215` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:189,227`
5. **Acervo pago pode ser relavrado no pouso.** Com a 11 paga sem TXT e uma recusa automática vigente cuja medida nova ultrapasse o limite, `lavrar_he_pendente --apply` pode revogar a recusa e substituir mensal, diária e ajuste. O devido no pouso é **zero linhas regravadas**. A main já tinha o gatilho de revogação. O cruzamento do limite pela conta nova em produção fica [nao verificado]. `x_aval_volta22.txt:1` · `app/config/crons.py:1691` · `app/ponto/services/he_pendente_lavrado.py:166–175,332–349` · `app/ponto/portas/he.py:545–552`
6. **Campo de banco fora da lista liberada.** O motor passou a publicar `contribuicao_banco_min`. No C9 de 1.020 min sem decisão, escreve **1.020** no par, enquanto o mensal e o ajuste continuam lendo `saldo_banco_horas`. O campo só tem leitores nos testes e não existia na main. `x_gabarito_e_limites_do_motor.md:84` · `app/ponto/motor_calculo_v2.py:317,3211–3216` · `app/ponto/services/fechamento.py:1629,1712` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:100`

**FILA**

1. **10→11**, respeitada a decisão de não criar mecanismo. Com D comum, `20–00` e `05–11` deram **600 + 360 min** entre as competências, para **600 min físicos**. No controle 11→12 elegível, deram **240 + 360**. A ocorrência no corte real fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2939–2943,2966–2976` · `x_medida_da_virada.txt:13`
2. **DSR legado por fatia.** Na troca 12x36→6x1 dentro da mesma semana, os dois pares deram **240/240 min**, mas saíram **duas semanas de DSR OK em vez de uma**. A soma já existia na main. `app/ponto/motor_calculo_v2.py:3279` · `app/ponto/services/fechamento.py:128,643–645`
3. **Histórico e demais motores.** A porta de HE mantém 08–10 e os outros ciclos no ramo legado. O filtro novo de anomalias, porém, também corta registros fora da fatia nesses ramos. Paridade integral de rubricas e contagens com a main [nao verificado]. `app/ponto/services/cartorio.py:162–169,320` · `app/ponto/motor_calculo_v2.py:902–908` · `app/ponto/services/fechamento.py:637–642`

**Conferência do restante.** No diff contra a main, cabem a fábrica e a versão (`__init__`, `get_motor`), juiz e adaptador (`_turnos_do_juiz`, `_periodos_via_autoridade`), foto e partição, noturno, pontas, HE e dobra, com a exceção do campo de banco acima. Em `calcular_mes` e `calcular_periodo`, o alerta definitivo saiu uma vez no silêncio e no `não`, e calou no `sim`. A dobra teve uma chamada com um, dois e três pares certificados. A comparação literal com `309f5bca4` fica [nao verificado]. `x_texto_do_aval_do_motor.md:1–5` · `app/ponto/motor_calculo_v2.py:82–127,310–317,632–639,902–908,1047–1069,1187–1259,1693–1728,2036–2218,2723–3216,3411–3537,4344–4423`

Em memória, no mesmo vínculo, **5 h** herdam no feriado; **6 h exatas ou mais** separam. No comum, cada par conserva o dia do juiz. A troca confirmada prevaleceu sobre o feriado. A folga manteve o dia julgado; no limbo comum, a fatia só creditou D e o restante segue para a porta de órfãos. Duas passagens deram as mesmas cifras nos vetores repetidos. A diária substitui fisicamente suas linhas. `app/ponto/motor_calculo_v2.py:2893–2976` · `app/ponto/services/fechamento.py:174–192,1282–1312` · `app/ponto/services/dia_pago.py:417–419`

A vigência consulta `vinculo_do_dia`; os limites de datas recortam a fatia. Cartório e fábrica passam a competência empresarial; juiz e adaptador passam PKs e instantes com fuso; o motor passa dia julgado e rubricas em minutos; mensal e diária convertem para horas. A Gestão soma segundos das pontas antes de arredondar e consulta o estado vigente à parte. Ata, espelho e indicador ainda têm as divergências acima. Algumas janelas de leitura passaram de 120 linhas. A suíte Django, a matriz e os gravados de produção ficam [nao verificado]. `app/escala/alimentacao.py:240–309` · `app/core/regua_cct.py:428–445` · `app/ponto/adaptador_motor.py:81–89` · `app/ponto/janela_he.py:203–227` · `app/ponto/services/espelho.py:941–950` · `app/ponto/services/fechamento.py:1468–1473` · `app/ponto/services/dia_pago.py:204–215`

## 17/12 10:14 · sessao 8b03ec3be9d8 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | bloqueia 8 | fila 3 | proximo: PARADA pelo aval e levar ao Ronald a dupla lavra e a barreira de formato incompleta | onde: app/ponto/portas/regen_exportada.py:276

**BLOQUEIA**

1. **REGEN ainda lavra duas vezes.** No `materializar_passivo_validado --apply`, um complemento avulso aceito numa competência 11 entregue com mensal aberto planta a batida e agenda a lavra no commit. O mesmo ato passa pela REGEN e lavra antes do commit. Devida **1 lavra** da competência, alcançáveis **2**. `apos_julgar` suprime o agendamento comum da célula, mas o da batida sobrevive. A main já compunha os dois caminhos. `app/chamados/services/passivo_validado.py:534` · `app/chamados/services/materializacao.py:1703` · `app/ponto/registro_batida.py:228` · `app/ponto/portas/regen_exportada.py:276`

2. **Ordem de travas invertida.** O passivo toma **Colaborador** antes do plantio. Se a REGEN encontra cobrança viva no trecho, tenta tomar **Empresa**. O POST do TXT toma **Empresa → Colaborador**. Com o mesmo colaborador, o devido é serializar os atos, mas o interleaving fecha um ciclo de espera e um ato pode abortar. A inversão no plantio já existia com o evento de batida. A disputa com o POST é nova. Execução em banco [nao verificado]. `app/chamados/services/materializacao.py:2370` · `app/ponto/portas/celula.py:267` · `app/ponto/services/fechamento.py:2590` · `app/folha/views.py:138` · `app/folha/views.py:189`

3. **Formato ainda pode ser recusado depois de aprovar.** Cadastro aceita matrícula de 11 dígitos. Com uma rubrica emitível, ela produziu **44 caracteres** em memória. Numa empresa sem fatia elegível, o POST passa pela pré-conferência, aprova e audita, depois recusa o arquivo. Devido **0 aprovações**, sai **1** para um mensal aberto apto a carimbar. A main já tinha o furo. `app/colaboradores/views.py:1341` · `app/colaboradores/services/cadastro.py:53` · `app/folha/porta_export.py:1593` · `app/folha/views.py:253` · `app/folha/views.py:271`

4. **Turno aberto derruba TXT emitível.** Uma entrada de hoje sem saída, com HE respondida e sem retenção cadastral, entra em `periodos_he` sem partição. Reproduzi **“base da HE ausente”** com o dia já lavrado. Devido **zero erro de medida** por esse aberto e emissão das rubricas válidas. Sai recusa da empresa inteira. A main permitia turno aberto no TXT e o excluía do carimbo. `app/ponto/motor_calculo_v2.py:3401` · `app/ponto/services/fechamento.py:604` · `app/folha/export.py:1443` · `app/folha/porta_export.py:400` · `app/folha/views.py:212`

5. **Falha de disco deixa registro vigente sem `NOVO`.** Injetei `ENOSPC` no callback do `--aplicar` para duas empresas. Ficaram **1 registro confirmado, 0 `NOVO` e a segunda empresa sem execução**. O retry de bytes idênticos gravou só `ANTERIOR`. A cópia fiel segue baixável pelo histórico. Em aplicas simultâneos, Empresa serializa o banco e é liberada antes da publicação. O segundo pode ver **“idêntico”** enquanto o primeiro ainda tenta publicar. O dry publica `NOVO` sem registro por desenho. A main escrevia antes do commit e tinha o risco inverso. Disco real e concorrência [nao verificado]. `app/folha/management/commands/regerar_txt_dominio.py:72` · `app/folha/management/commands/regerar_txt_dominio.py:141` · `app/folha/management/commands/regerar_txt_dominio.py:165` · `app/folha/management/commands/regerar_txt_dominio.py:178` · `app/folha/views.py:570`

6. **Cron de HE pode alterar o acervo no pouso e confirmar meia revogação.** Com a 11 paga sem TXT, uma recusa automática vigente e medida nova acima do limite sobre as mesmas batidas, o cron alcança a competência. Devidas **0 regravações por efeito do pouso**, o código revoga e tenta relavrar. Se o previsto ou a HE falham após a revogação, confirma **1 revogação e 0 lavras**, preservando mensal, diária e retrato antigos. O cron já existia na main. A medida publicada e a aceitação desses dois vetos são novas. Cruzamento efetivo do limite [nao verificado]. `x_aval_volta22.txt:1` · `app/config/crons.py:1691` · `app/ponto/services/he_pendente_lavrado.py:200` · `app/ponto/services/he_pendente_lavrado.py:332` · `app/ponto/portas/he.py:542` · `app/ponto/services/fechamento.py:2497`

7. **Pauta da 09 compara o pago consigo mesmo.** Com TXT vigente e o caso do selo de **123 h gravadas e 0 h devidas**, `pauta_pago_x_devido_exportada` recebe **123/123** e classifica `sem_movimento`. O aval pede a regra nova em memória. O comando omite `calcular_devido` e, mesmo com a opção, a fábrica recebe a versão de setembro. Main [nao verificado]. `x_leis.txt:12` · `app/ponto/tests/test_par_pelo_turno_acervo.py:123` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` · `app/ponto/services/fechamento.py:992` · `app/ponto/services/fechamento.py:1206` · `app/core/regua_cct.py:443`

8. **A corrida inversa ainda apaga a aprovação.** Em competência aberta, o botão de recálculo pode ler `aberto` sem travar o mensal. A aprovação individual relê, grava e confirma. Depois o recálculo salva seu objeto inteiro. Devido **`aprovado` com as cifras novas**, pode sair **`aberto` com as cifras novas**. A main já tinha essa corrida. O selo cobre a ordem em que a relavra confirma primeiro. `app/ponto/services/fechamento.py:1450` · `app/ponto/services/fechamento.py:1642` · `app/ponto/services/fechamento.py:1896` · `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:223`

**FILA**

- **Formato no registro.** Em memória passaram TXT vazio, detalhe `11` órfão e **30/02** dentro de `8792`. O validador legado pula a inspeção dos detalhes quando confere a quantidade. Produtor canônico desses bytes inválidos [nao verificado]. `app/folha/export.py:231` · `app/folha/export.py:296` · `app/folha/porta_export.py:1605`
- **Dia e unidade.** Batida fornece instante e PK, o juiz fornece o dia da jornada, e fechamento e `DiaPago motor` lavram horas; espelho e ponta pequena leem segundos líquidos convertidos em minutos. O C9 do indicador usa o dia bruto do par para competência, vínculo e dono. Na herança de **20→21**, isso pode publicar **21/comp. 12** para um par creditado em **20/comp. 11**. Caso combinado [nao verificado]. `app/ponto/turnos.py:51` · `app/ponto/motor_calculo_v2.py:2940` · `app/ponto/janela_he.py:203` · `app/ponto/services/dia_pago.py:202` · `app/ponto/services/espelho.py:802` · `app/ponto/services/teto_na_lista.py:93`
- **Escopo do TXT.** O cotejo de matrículas e rubricas continua no POST e no comando. `teto_he_diagnostico` é persistido no carimbo, com leitor de produção [nao verificado]. O carimbo lê dia local, tentativa, versão e lista de faltas de medida. O registro guarda bytes, hash e instante, e o K6 escolhe o anterior pela vigência. `x_corte.md:12` · `app/folha/views.py:247` · `app/folha/management/commands/regerar_txt_dominio.py:121` · `app/folha/porta_export.py:914` · `app/folha/porta_export.py:1505` · `app/folha/models.py:185` · `app/folha/export.py:716`

**Prova.** Na rotina, fato novo na 11 entregue ou paga pode relavrar, setembro entregue conserva a guarda, e consulta elegível indisponível preserva a lavra da pessoa e deixa o lote seguir. O TXT recusa o omitido emitível. A segunda aprovação individual dá `ValueError` se chega ao `save`; o lote e a autoaprovação filtram `aberto` e repetem com zero escritas. Os gabaritos de 4 h e C9 **9/0/0 → 9/0/8** são literais, com relógio fixado nos selos centrais. O recorte informa **690 + 84 verdes** e mutantes mortos. Os novos selos de REGEN dublam a célula, e o de formato só cobre a fatia elegível. Suíte, banco, produção e comparação integral com a main nesta auditoria [nao verificado]. `app/ponto/services/fechamento.py:1210` · `app/ponto/services/fechamento.py:1345` · `app/folha/porta_export.py:1533` · `app/ponto/models.py:496` · `app/ponto/services/fechamento.py:1884` · `app/ponto/tests/test_par_pelo_turno_acervo.py:35` · `app/ponto/tests/test_par_pelo_turno_acervo.py:189` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:283` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:485` · `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:76` · `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:175` · `x_recorte.txt:1`

## 17/12 10:09 · sessao aaa37179e34e · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | obras prontas 0 | proximo: contar reaberturas evitáveis do backfill | onde: app/docs/BACKLOG.md:809

Cheguei a **`BO2910-ESTRUTURA`**, `app/docs/BACKLOG.md:1214`, última linha completa do bloco anexado. A linha seguinte, `PUBLICA-NO-EVENTO`, termina cortada no anexo e consta como pousada na cópia. Pulei os julgamentos visíveis das listas 1712u e 1712x. A continuação da 1712x e a correspondência Git da cópia com o hash informado ficam [nao verificado]. `app/docs/BACKLOG.md:1214–1215`

O corte exige defeito atual, colaboradores e dias medidos e uma solução que não caiba em validação de cadastro ou aviso simples. Abaixo de dez colaboradores e sem dinheiro errado já exportado, o destino é cadastro ou lista ao DP. **Nenhuma linha do recorte passou pelos três critérios com a evidência entregue.** `CLAUDE.md:233–238` [nao verificado]

### Linhas abertas, em ordem

As referências `x_arquivos_em_voo.md` contam a partir do primeiro cabeçalho do anexo. O marcador de 20/20 tem como última evidência na cópia **19/20**. A moratória geral do comboio foi dada como encerrada em 13/12. O anexo vivo ainda marca espera nas duas linhas de B3 ao fim do recorte. Rearme atual de outras obras [nao verificado]. `x_arquivos_em_voo.md:1` · `app/docs/HANDOFF-SESSAO.md:35` · `app/docs/RELATO.md:4469` · `app/docs/BACKLOG.md:1194`

| Linha | Veredito |
|---|---|
| FERIADO-1609-FILA, DESLIGAR-LIQUIDA-TUDO | O primeiro já tem dono em PREVISTO-ZERADO-SEM-GUARDA e deixa três achados para o DP. O segundo é o item (d) da O50 e cruza o desligamento e a porta de chamado em voo. `app/docs/BACKLOG.md:738,740` · `x_arquivos_em_voo.md:9,15,29–30,124` |
| RAIOX-DIAS-DERIVA-FILA | A leitura repetida e a legenda passam por `folha/views.py`, reservado por UI-SETAS, PAR e PREVISTO. O relógio de `classificar_export` cruza PAR. Docstring e dublê, isolados, têm efeito em colaboradores e dias [nao verificado]. `app/docs/BACKLOG.md:746` · `x_arquivos_em_voo.md:53,104,108,127` |
| OTIMIZA-1-COMPLEMENTO-CARGA, COERENCIA-DAS-LEIS, COERENCIA-POR-FAMILIA, COERENCIA-PELO-EFEITO, TRAVA-PELA-MORDIDA | O primeiro está registrado para depois da E3, com contrato próprio para o teto. As três COERENCIA são leitura ou ensaio sem vaga. TRAVA-PELA-MORDIDA espera a v5 do CORTE-DAS-TRAVAS. `app/docs/BACKLOG.md:750,755,762–764` |
| JANELA-NO-PRE-VOO, JANELA-NAO-SEGURA-POUSO, JANELA-VIRA-SMOKE | Instrumentos. O primeiro vem atrás de RMDIR-COM-GUARDA, o segundo tem pouso citado na própria fila residual, o terceiro está registrado para depois da E3 e começa por medir o deploy. `app/docs/BACKLOG.md:765–767,794` |
| E3-RESTO-R2; RMDIR-FILA, RMDIR-FILA-2, RMDIR-FILA-V5B, CODEX-ESTADO-E-PUSH | R2 espera lei de precedência e impacto na folha. As três RMDIR são fila do instrumento, com pouso próprio para v5b. CODEX-ESTADO-E-PUSH tem selo curado e condição de sincronismo com `origin/main`. Sincronismo atual [nao verificado]. `app/docs/BACKLOG.md:771,774–777` |
| PORTA-DO-ADMIN-NA-PERGUNTA-VENCIDA, JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO, BO-DISPUTA-DESENHO-RAIZ | A primeira espera lei sobre o ato do admin. **2.333 colab-dias** em sombra, pessoas distintas [nao verificado]. JUSTIFICATIVA é da obra-mãe e cruza `ponto/services/justificativa.py`. BO-DISPUTA ficou como insumo da RAIZ, com B3 sem rearme. `app/docs/BACKLOG.md:781,783–784` · `x_arquivos_em_voo.md:36,141` |
| BACKFILL-ATO-DO-DIA-REABRIR | A linha já determina saída simples no próprio comando manual. O código ainda passa pelo plano sem `agora` e põe toda resposta não nula na lista de reabertura. O anexo registra **911** com Responder e **716** recusas. Pessoas e dias distintos [nao verificado]. A sonda A mede o resíduo que pode reabrir a parte 2 de API-RETIDOS-ROTULO. `app/docs/BACKLOG.md:786,809` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:85–101` |
| HOOKMSG-CLEANUP, HOOKMSG-CONTRATO-TEXTO, HOOKMSG-SELO-MERGE-E-TRAVAS, SELOS-HOST-VERMELHOS-HEAD, [nome]-FILA-PORTAO-MARCADOR, JANELA-FILA-GUARDA | São sobras de instrumento com vez ou pouso próprios. A interpretação de `?` no marcador espera lei. Estado atual dos vermelhos daquele HEAD [nao verificado]. `app/docs/BACKLOG.md:789–794` |
| CAL09-FILA, FRAC5-MINIMO-5, INTEGRADOR-COMMIT-RECUSADO-SEGUE-AO-DEPLOY | CAL09 é limpeza de chaves sem leitor e acerto de texto na próxima obra do calendário. FRAC5 está guardada e espera corte novo. O integrador está registrado como dormente e a cura precede qualquer religamento. `app/docs/BACKLOG.md:795,798–799` |
| RC1-4, RC1-6, GRADE-RESOLVE, RAIA-PREPARACAO, BO-1311-ROTEIRO | Os dois RC1 esperam PAR, por motor/calculador e `folha/export.py`, respectivamente. GRADE-RESOLVE espera censo e lote. RAIA-PREPARACAO e o roteiro são leitura, com declarações ainda pendentes no roteiro. `app/docs/BACKLOG.md:800,802–805` · `x_arquivos_em_voo.md:104,110,113` |
| API-RETIDOS-ROTULO, LANCAR-AUSENCIA-AFASTA-DESLIGADO, FERIADO-RUBRICA-DO-FLAG-CORRENTE | API e furo pousaram segundo o anexo. **140 de 704** mede o rótulo já tratado. O backfill só reentra por contagem de reabertura evitável. LANÇAR já recusa o desligado. FERIADO mede **0 de 31 colab-competências** pelo flag e remete o único movimento à decisão G. `app/docs/BACKLOG.md:809–811` · `app/ponto/views.py:2630` |
| SELOS-CANON-I1-FILA, PILHA-DA-BATIDA-RECALCULO-INLINE, O-PROJECOES, IA-DOMINIO-POR-FERRAMENTA | I1-FILA tem pouso de instrumento próprio. PILHA ainda tem `on_commit` e cruza `fechamento.py` de PAR e PREVISTO. Os **234–258 SQL e 250–320 ms** são por batida, e o número de pessoas e dias fica [nao verificado]. PROJECOES espera REJULGAR-COMP10-RESTO e seu corte. IA é POS-20. `app/docs/BACKLOG.md:813,818,821,824` · `app/ponto/services/fechamento.py:2178–2216` · `x_arquivos_em_voo.md:118,124` |
| RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER, LISTA-DE-QUARENTENA, O148-EDITAR | RECUSA já foi julgada como aviso simples e espera LOST-UPDATE-AUSENCIA e DP-LOTE-SEM-TRAVA. LISTA depende do juiz da quarentena. O148 espera lei de versionamento e cruza o painel de vínculo reservado pelo WIZARD. `app/docs/BACKLOG.md:825,829–830` · `x_arquivos_em_voo.md:82` |
| EV-NA-BRECHA, PREPARA-F2-F4-F7, U163-NO-K6, E4C-F1-B2/B2b e PORTAS-HUMANAS, E4D-CONTRATO-ROTA-B | EV já encaminhou soma × desenho ao MOTOR e deixou aviso no wizard (**41 colabs**, dias [nao verificado]). PREPARA e U163 são preparação/revisão. B2a pousou, B2b depende da ordem da espinha e do próprio corte. R4b é medida, não abertura. A rota B da E4D está no ar segundo a linha e tem fila própria. `app/docs/BACKLOG.md:833–840` |
| REMEDE-FIM-DE-FESTA, ORDEM-PELO-R1, R1-SEM-DONO, ESCRITOR-UNICO-DE-CHAMADO e CHAMADO-PRESO, E4C-F1-B2a-FILA-OPUS | REMEDE espera E4B para a virada do 20/20. As linhas R1 são medida e atribuição de dono. CHAMADO-PRESO espera A-TELA. A fila de B2a é residual e inclui `disputa_emissao.py` reservado. `app/docs/BACKLOG.md:842,844–848` · `x_arquivos_em_voo.md:15` |
| FECHO-NAO-PROTESTA, CORTE-B2-MEIA-RESPOSTA, QUEIMA-UTIL, CODEX-NAO-FICA-OCIOSO, ORCAMENTO-CONTEXTO-JANELA-REAL | FECHO exige aval próprio e fixture decidida. MEIA-RESPOSTA espera desenho da porta com trilha. QUEIMA é leitura e registra a colisão B2/F3/F9. CODEX-NAO-FICA-OCIOSO espera revisão. ORCAMENTO tem ordem expressa de só registrar. `app/docs/BACKLOG.md:849–850,853–855` |
| CHECK-DESEMPENHO, UI-EDITOR-CAL-L7-TEXTO-FIXO, SELO-DIALOGO-CLIQUE-INTERNO, UI-EDITOR-CAL-DOCSTRING-MUTANTE, UI-EDITOR-CAL-ESPERA-NOMEIA-TESTE, UI-VALIDADO-POR, CONTADOR-CALENDARIO-GRADE-VAZIA | CHECK é medida de CPU. L7 é texto, o diálogo e a docstring são fila de teste/componente, e nomear teste é instrumento. UI-VALIDADO-POR já tem o autor no histórico. O contador depende de corte. Dias e pessoas afetados nos resíduos de UI [nao verificado]. `app/docs/BACKLOG.md:859,862–866,868` |
| LAUDO-COL94; SOMBRA-NAO-CABE e CRON-15; PAR-RELAMPAGO-RETROATIVO; COMPLEMENTO-LAUDO e CORTES-F2-F9 | LAUDO é medida. SOMBRA-NAO-CABE encaminha o resíduo ao portão por comando. CRON-15-B espera a trilha A no mesmo `crons.py`; o retroativo espera decisão. Os complementos de laudo/cortes são leitura, ato do admin ou itens dependentes de F1 B1. `app/docs/BACKLOG.md:873,877–883,885–886` |
| CENSO-FECHA-DE-VERDADE, GANCHO-PARADA-LACO, PERSPECTIVA-DA-ESPINHA, FOLHA-ENTRA-COM-DISPUTA-ABERTA | CENSO espera revisão e vaga fora da espinha. GANCHO é instrumento com revisão própria. PERSPECTIVA é medida. FOLHA-ENTRA tem o recorte decidido e ainda pede aval de construção após pré-desenho. `app/docs/BACKLOG.md:892,894–896` |
| LEIS-INDICE, S109-Z1, ANEXO-ORFAO, RELEITURA-SEM-MORDIDA, COMENTARIO-PONTO-VIEWS, ORDEM-GLOBAL-CONTADORPAUTA, LOTE7-ATOMIC, LOTE7-RELOGIO | Índice, rota de teste e releitura são fila de selo. Comentário é texto. ANEXO e ATOMIC cruzam `ponto/services/ausencia.py` de PREVISTO; ordem global cruza `chamados/models.py` de DESLIGADO. LOTE7-RELOGIO registra resultado correto e custo sem população medida. `app/docs/BACKLOG.md:899–904,906–907` · `x_arquivos_em_voo.md:9,32,39,140` |
| SOMBRA-PORTAO-POR-COMANDO, PENDENCIA-SEM-JUIZ-3, SILENCIO-VENCIDO-VOLTA, QUARENTENA-DO-COLAB | O primeiro é instrumento com universo ainda a medir. O único sítio pendente da PENDENCIA segue em SILENCIO, que espera QUARENTENA. QUARENTENA espera desenho após reprovação e toca `views_arquivar.py` reservado. **12 vencidos** foram medidos como chamados, pessoas e dias [nao verificado]. `app/docs/BACKLOG.md:911,918–920` · `x_arquivos_em_voo.md:26` |
| ATA-DEFASADA-COMP09, GRADE-POS-POUSO, COBPARC-CONTROLE e COBPARC-ATA-DEFASADA-09, COBPARC-FUROS-LEITOR-PARCIAL | As três linhas de divergência da 09 dependem de corte/desenho e guarda de exportada, com **um colab** ESTRUTURA no último recorte de ATA-DEFASADA-09. GRADE-POS-POUSO pede rebase ou prova pós-cron. O anexo vivo dá COBPARC-FUROS como **NO AR** e deixa recálculo e selo na fila. `app/docs/BACKLOG.md:923,925–929` |
| RECONCILIAR-SEM-GATILHO, CXR-PRONTO1, E1-ACERVO, REJULGAR-61, E1-A2-VAZIO, CXR-PRONTO5, CXR-MEDIDO-EM-AUTO-NOW, TETO-NA-LISTA-DOIS-RELOGIOS | RECONCILIAR registra **112 chamados**, ainda sem dono do disparo nem pessoas/dias. CXR-PRONTO1 espera ATA-X-TURNO-PAUSA. E1-ACERVO e REJULGAR-61 exigem porta/`!` da exportada. E1-A2 cruza `fio.py` e espera E1 mais medida. CXR-PRONTO5 espera definição da classe. O anexo vivo dá CXR-MEDIDO como rótulo e TETO como divergência fora do horário da lavra, ambos sem obra. `app/docs/BACKLOG.md:934,936–940,943–946,1927` · `x_arquivos_em_voo.md:18,121` |
| JUIZ-DO-PAR-GRUPO-1, MOTOR-PASSA-O-TURNO, DISPARAR-PERGUNTAS-NO-CONTRATO-20, O261-COMPLEMENTO | O grupo cruza `materializacao.py`, `declaracao_texto.py` e `cartorio.py`. MOTOR espera o grupo, cruza PAR e tem DIFF de dinheiro exigido. DISPARAR tem ordem após E3-A e PAR v5. O261 cruza `fio.py`, `models.py` e `disputa_emissao.py`; **2.970** é estoque de perguntas, pessoas e dias [nao verificado]. `app/docs/BACKLOG.md:949–951,953` · `x_arquivos_em_voo.md:9,14–19,113,115` |
| PROGRAMA-CELULA-DUAS-PISTAS, E4-CAL e E4-INCLUI-CONTRATO-20, GRADE-FOLGA-DO-VINCULO, REPROVA-E-DESENHO e CODEX, TRAVA-MENOS-FILA, PADRAO-DE-CIMA, DISJUNTOR-B1 e B3-CODEX | São fatias de programa já encaminhadas, trabalho em curso ou instrumentos com portão próprio. E4-CAL depende da L1, GRADE cruza PAR e as linhas de B3/PADRAO estão ligadas ao desenho ou à retomada do instrumento. `app/docs/BACKLOG.md:959–964,967–969,974–977` · `x_arquivos_em_voo.md:115,122` |
| E4-7-D4-ABERTO-SEM-TURNO; B3-RAIZ, B3-CHAVE, B3-NAO-SEI, B3-DISPARO-TARDIO, B3-CODEX-PREEXISTENTES, CODEX-CUSTO-POR-OBRA, E4-8 | Os **171** da E4-7 são do relato antigo. A regra atual distingue turno aberto de dia ainda **Em andamento**, inclusive com saída, de modo que `aberto` sozinho não prova defeito. Os resíduos B3/CODEX são instrumentos. E4-8 registra `!` de manter ou reverter. `app/docs/BACKLOG.md:985–992` · `app/ponto/status_dia.py:201–219,268–283` |
| E4-CALENDARIO-L1, PARCIAL-NA-PORTA e sobras COBPARC | L1 tem pouso registrado e resíduos próprios. PARCIAL-NA-PORTA espera L1 e medida e cruza `models.py`/`cartorio.py`. ROTULO-V2 mistura texto e cálculo; PORTAO-PARCIAL cruza `declaracao_texto.py`. RELOGIO está estacionada, MATERIALIZACAO cruza DESLIGADO, CENSO-V7 cruza PREVISTO e PAR, PARCIAL-DEMISSAO espera prova pós-cartório, VOCABULÁRIO registra **zero tipos**, PARCIAL-JUSTIF tem construtor parado, H10-09 pede fato novo ou REGEN, e COL926 vai à Pauta DP. `app/docs/BACKLOG.md:993–1007,1016` · `x_arquivos_em_voo.md:9,14,19,104,115,142` |
| D5-VIA-NULA; E4CAL-P1/P3; PAREADOR-JANELA-ORFA; E4CAL-CARD; STATUS-ESCALA-SUSPEITA; TT6; E4-APP-MAPA | D5 registra **zero** e cruza `portas/celula.py`; P1 tem reversão/selo próprios e **3 células** sem dono apurado. P3 já fecha a oferta quando a leitura falha e injeta o mesmo instante na tarefa; o ERROR restante é aviso/log na origem. PAREADOR cruza `turnos.py`; CARD/TT6 são texto ou leitura da L1; STATUS pede aval da lavra; APP-MAPA espera leitores 1–3. `app/docs/BACKLOG.md:1008–1023` · `app/colaboradores/services/calendario.py:613–614,892–895` · `app/chamados/services/vigia_fio.py:296–312,382–391` · `x_arquivos_em_voo.md:96,122,125` |
| CONTENCAO-V2-HORA-DE-LINHA, V3-LAVRAR-ATRASO-CREDITO, O261-E e F5, E1-PERGUNTA-AO-DP, E1-STATUS, DEGRAU-HE | HORA-DE-LINHA espera a contenção. ATRASO-CRÉDITO cruza `dia_pago.py`. O261-E/F5 têm dependências de porta, desenho e arquivos de DESLIGADO/PAR. E1-PERGUNTA é resposta do DP/contador; E1-STATUS segue E3/E4. DEGRAU-HE depende de cadastro por convenção. `app/docs/BACKLOG.md:1028,1030–1037,1042` · `x_arquivos_em_voo.md:5,15,19,103,116` |
| LENVIVOS-A6, SOBRAS, EMITIR-INERTE, CHAVE-DO-DIA; B3 e INSTR-FILA; ESMERIL-GRUPOS, BUGPAR103, REVERSAO-ANTES, CURA-FASE | A6 ainda deriva o alarme e o anexo só prova **3 colab-dias**, no máximo três pessoas. SOBRAS vão ao esmeril. EMITIR-INERTE registra parâmetro sem efeito. Para CHAVE-DO-DIA, os três leitores já usam `dia_do_fato(..., fortes=True)`. As linhas B3/INSTR são filas de instrumento; ESMERIL-GRUPOS é ramo morto; BUGPAR103 e REVERSAO são comandos manuais com impacto [nao verificado]; CURA-FASE é selo/documentação. `app/docs/BACKLOG.md:1045–1060` · `app/ponto/management/commands/supra_juiz.py:171–190,239–243` · `app/ponto/management/commands/emitir_furo_retroativo.py:75–86` · `app/ponto/services/cartorio.py:144–157` |
| LENVIVOS-COBRANCAS, MEMO-C6 e PREFETCH, V-FASE-AS-OF-UNIVERSO, F1C4-NONE-LEITORES, DST-2A, F1C4-RG, E3-GRADE-SUBTIPO/HASH-A2, EMIS | LENVIVOS e MEMO cruzam `cartorio.py` e o C6 reservado; o prefetch ainda pede prova. V-FASE já inclui quem **teve** 12×36, mesmo com último vínculo de outro ciclo. F1C4/DST/EMIS têm censo, fila de esmeril ou colisão com DESLIGADO/LASTRO. E3-GRADE/HASH dependem do produtor e da E2. EMIS-PAUTA ainda pede remedição na sombra e cruza a fábrica de DESLIGADO. `app/docs/BACKLOG.md:1061–1063,1067,1073–1083` · `app/ponto/management/commands/censo_fase_12x36.py:109–121,151–164` · `x_arquivos_em_voo.md:5,14,16,67,115` |
| E4-CARGA-PARIDADE, FECHAMENTO-PAD, SINGULAR-X-PLURAL, PDC, E4-NAO-LAVRADO, GRADE-09-PAUTA, E3-STATUS-EXPORTADA, ISENTO-H10-MENORES, BACKFILL-UNICO | CARGA-PARIDADE é selo associado ao BUG-ENC já no ar. PAD cruza `fechamento.py` e a frota dada é **7/7 fora dos cortes que disparam**. SINGULAR cruza `turnos.py` e só tem contraprova estática. PDC é instrumento. NAO-LAVRADO espera a migração de leitores. As linhas de exportada pedem ato/prova própria. ISENTO-MENORES cruza `cartorio.py`; BACKFILL-UNICO segue só registro e tem pergunta de lei sobre exportada. `app/docs/BACKLOG.md:1085–1095,1098–1100` · `x_arquivos_em_voo.md:115,118,122,124` |
| TELA-PREFIXO, ISENTO-FLAG-ATEMPORAL, E3-L02, B3-TOPO, CLAUDE-MD-PISTA/RACIONAL, CODEX-CONTEXTO-SEM-CONDUTA, V3-RETOMA e sobras de motor | TELA-PREFIXO é selo. FLAG espera desenho após ISENTO; L02 espera saída da v3. B3/CLAUDE/CODEX têm vez de instrumento, dependência ou pergunta de teto. V3-RETOMA e prorrogação cruzam PAR e exigem `!` onde tocam motor. HE-NOTURNA-POR-PECA registra **zero impacto** na frota medida. EMIS-FALSE-ATA registra **56/51/9 células** e pede censo. GRADE-FOLGA-GERADOR cruza O122 e pede `!` para passado. `app/docs/BACKLOG.md:1105,1109,1111–1127` · `x_arquivos_em_voo.md:85,109–116` |
| F1C4-EMISSORES-FILA, REVERTER-REGEN-TRIESTADO, E3-OPUS-FILA, V3-RETOMA-FILA, LEI-AKITA, HX-AUTOR, F1C4-FILA-OPUS, E6-POR-DONO | EMISSORES pede censo e cruza DESLIGADO/LASTRO. O triestado ainda é reduzido a booleano na reversão, mas a porta está reservada por O10-D/PREVISTO. E3-OPUS e F1C4 cruzam as portas reservadas; V3-FILA espera a v3. LEI-AKITA/HX-AUTOR são selos; E6 é medida. `app/docs/BACKLOG.md:1128–1137` · `app/ponto/portas/celula.py:878–935` · `x_arquivos_em_voo.md:9,67,96,125` |
| P14, F5-RELOGIO-DO-EXPORT, PERGUNTA-VIVA-LOGA, E2-D3, O261-V-FASE, DONO-NAO-VE-FASE e FOLGA-TRABALHADA-RESOLVE | P14 cruza validação e declaração de DESLIGADO. F5 cruza export de PAR. PERGUNTA-VIVA cabe em aviso/log na origem e cruza materialização. E2-D3 exige medir rejulgamentos, com interseções em cartório, sinais, vínculo, cadastro ou porta de célula. O261-V-FASE espera VETO A e cruza Cadastro × Realidade. DONO-NAO-VE-FASE cita três dias de um colab. FOLGA-TRABALHADA cruza PREVISTO. `app/docs/BACKLOG.md:1138,1140,1142–1155` · `x_arquivos_em_voo.md:14,19,24–25,31,96,103–104,115,137,142` |
| BO-[nome]-DESTRAVA | A regra atual já oferece **Plano de Folgas** ao admin para a indefinida 6×1 quando chega ao seletor. A tarefa preserva uma rota já publicada, e a gaveta ainda pode usar o texto “o colaborador responder”. Os **71 colabs e 159 dias** são a medida da sombra antiga, anterior ao leitor atual. O saldo que ainda recebe o texto incorreto é [nao verificado]. Sonda B. `app/docs/BACKLOG.md:1156` · `app/folha/portas_retencao.py:13–31` · `app/chamados/services/tarefa_do_dia.py:775–785` · `app/folha/retrato_folha.py:1100–1111` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:237–242` |
| CCM-RESIDUO, VETO-IMPRESSAO/TRILHA, CLEAR-SEM-MARCO, ANALISAR-RELE-O-BANCO, VETO-ATO-HUMANO, DIAS-ENCERRADOS-CHAVE, VETO-NA-PORTA-POR-ELIMINACAO | CCM e CLEAR são instrumentos; VETO-IMPRESSAO e DIAS-ENCERRADOS cruzam PAR. TRILHA e ATO-HUMANO cruzam `models.py`/portas de DESLIGADO. ANALISAR cruza o detector e a emissão. VETO-NA-PORTA-POR-ELIMINACAO é rótulo na origem, que também cruza o detector. Pessoas e dias dos resíduos [nao verificado]. `app/docs/BACKLOG.md:1159,1162–1174` · `x_arquivos_em_voo.md:9,15,34,115,122` |
| FASE-12X36-SEM-PAPEL, PLANTIO-ENVELOPE, COL309-09, CAL-PREDICADO, CAL-CUSTO, CAL-DOIS-RELOGIOS, CAL-RODAPE-E-PDF | O detector `fora_de_fase` saiu. PLANTIO cruza `chamados/juizes.py`. COL309-09 espera o admin antes do `!`. CAL-PREDICADO cruza export. CAL-CUSTO ainda monta um calendário por cartão e falta contar; sonda C. CAL-DOIS-RELOGIOS já recebe um instante na borda. O rodapé já conta `sem_certidao`; no PDF a cor cai no padrão, ajuste simples de apresentação. `app/docs/BACKLOG.md:1177–1189` · `app/escala/services/fase_12x36.py:68–75` · `app/relatorios/furos.py:146–188` · `app/colaboradores/services/calendario.py:286–297,917` · `app/relatorios/furos_pdf.py:11–21,53–57` · `x_arquivos_em_voo.md:5,104` |
| DISJUNTOR-E-CLEAR-COMPLEMENTO, SUITE-POR-IMPACTO, SELOS-DE-HOST, B3-NAO-LE-SESSAO, SELO-B3-SOLTA-MASCARA-0X, CODEX-CONTEXTO-DA-CASA | Complemento em construção; SUITE tem fatia congelada/arquivada; SELOS tem comboio e fila residual. As duas linhas B3 trazem moratória explícita no anexo vivo. CONTEXTO espera os construtores cujos briefs usam o wrapper atual. Renovação de uma moratória geral [nao verificado]. `app/docs/BACKLOG.md:1191–1195,3318` · `app/docs/RELATO.md:4469` |
| O121-A1, POSICAO-TOTAL/FALTAS/PORTA, CODEX-CONSTRUTOR-PILOTO, VIGENCIA-FUTURA, RELOGIO-INJETADO, CODE-CHAMA-CODEX | O121 cruza vínculo e porta de célula. POSIÇÃO-TOTAL/FALTAS cruza o espelho; POSIÇÃO-PORTA segue residual do piloto, com existência de defeito na rota atual e alcance [nao verificado]. O WRAPPER é instrumento em cópia. VIGENCIA espera o complemento do grupo 1; RELOGIO segue com o grupo; C

[truncado em 20000 de 30445 caracteres]

## 17/12 10:09 · sessao aafdaef36cf0 · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: achado | proximo: Code executar o RED e opus verificar | onde: app/core/tests/test_setas_voltar_origem.py:171

A Folha passou a registrar `periodo_escolhido` quando a URL contém mês e ano válidos ou quando há `change` em um desses seletores. Empresa válida segue na ida e na volta por conta própria. Em 25/12/2026, a prova com corte 21 exige `01/2027` na abertura e na reabertura do Fechamento. `app/folha/views.py:105`, `app/folha/views.py:462`, `app/templates/folha/index.html:17`, `app/templates/folha/index.html:45`, `app/ponto/views.py:1128`, `app/core/tests/test_setas_voltar_origem.py:171`

O visualizador usa o juiz comum de URL e aplica uma lista de destinos por perfil. Incluí a busca inteira porque ela abre o visualizador pelo fragmento de resultados, exige `ver_folha` e tem uma prova de ida e volta na base. Meus exige colaborador vinculado. A matriz e a busca exigem `ver_folha`. `app/holerite/views.py:1340`, `app/holerite/views.py:51`, `app/holerite/views.py:1110`, `app/holerite/views.py:1218`, `app/templates/holerite/busca_dp.html:6`, `app/templates/holerite/_busca_resultado.html:29`, `app/core/tests/test_setas_voltar_origem.py:373`

| Item | Arquivo:linha | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Só empresa na ida, na volta e na reabertura | `app/folha/views.py:105`, `app/templates/folha/index.html:20` | `test_folha_so_com_empresa_abre_e_reabre_em_janeiro` em `app/core/tests/test_setas_voltar_origem.py:171` | Fechamento resolve a competência pela empresa em `app/ponto/views.py:1128` |
| Mês solto com empresa válida | `app/folha/views.py:465` | `test_folha_com_empresa_e_mes_solto_limpa_so_o_periodo_da_origem` em `app/core/tests/test_setas_voltar_origem.py:187` | Seletor recebe o mês exibido em `app/templates/folha/index.html:127` e a seta lê o envelope em `app/core/respostas.py:80` |
| Empresa inválida com par válido | `app/folha/views.py:99`, `app/folha/views.py:463` | `test_folha_com_periodo_valido_limpa_empresa_invalida_da_origem` em `app/core/tests/test_setas_voltar_origem.py:201` | Exportar compartilha o contexto dos seletores em `app/folha/views.py:117` e o Fechamento lê o par em `app/ponto/views.py:1129` |
| Empresa da URL limpa no Chromium | `app/templates/folha/index.html:45`, `app/templates/folha/index.html:64` | `test_clique_limpa_empresa_vinda_da_url_sem_escolher_o_periodo` em `app/core/tests/test_setas_voltar_origem.py:266` | O Fechamento lê a ida em `app/ponto/views.py:1123` e a seta lê os filtros em `app/core/respostas.py:97` |
| Volta do gestor sem `editar_folha` | `app/holerite/views.py:1345` | `test_gestor_sem_editar_folha_volta_a_lista_e_mantem_filtros_validos` em `app/core/tests/test_setas_voltar_origem.py:396` | A seta lê `voltar_url` em `app/templates/holerite/ver.html:56` e a matriz lê os filtros em `app/holerite/views.py:67` |

As duas expectativas ajustadas são a entrada só com empresa e o clique após escolher empresa. O formulário do TXT segue usando os seletores e o mesmo destino de POST. `app/core/tests/test_setas_voltar_origem.py:162`, `app/core/tests/test_setas_voltar_origem.py:252`, `app/templates/folha/index.html:107`, `app/folha/views.py:121`

A cópia está no hash `066a1ea9716a5fdc593c499bbd5e656a27ac59ef`, com diff limitado aos quatro arquivos da tabela e sem commit novo. Passei `git diff --check`, a análise sintática dos três arquivos Python, a do JavaScript do atalho e `git apply --check` para cada patch abaixo. Suite, banco, Chromium, falhas RED, morte dos mutantes e produção ficam [nao verificado]. `app/core/tests/test_setas_voltar_origem.py:171`, `app/folha/views.py:105`, `app/holerite/views.py:1345`, `app/templates/folha/index.html:45`

### Mutantes novos

**s7_01 — Empresa liga o período no servidor.** A prova deve encontrar `12/2026` na primeira abertura, onde exige `01/2027`. `app/core/tests/test_setas_voltar_origem.py:179` [nao verificado]

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -102,7 +102,7 @@
         'empresa_id': empresa_id if empresa_id is not None else '',
         'mes_atual': mes if mes is not None else agora.month,
         'ano_atual': ano if ano_valido else agora.year,
-        'periodo_escolhido': mes is not None and ano_valido,
+        'periodo_escolhido': empresa_id is not None or (mes is not None and ano_valido),
         'meses': range(1, 13),
         'anos': anos,
     }
```

**s7_02 — Empresa liga o período no JS.** A prova deve encontrar mês e ano no link mesmo após limpar a empresa da URL. `app/core/tests/test_setas_voltar_origem.py:272` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -42,12 +42,13 @@
   document.addEventListener('DOMContentLoaded', function(){
     var b=document.getElementById('btn-fechamento-nav');
     if(!b) return;
-    var periodoEscolhido=b.dataset.periodoEscolhido==='true';
+    var periodoEscolhido=b.dataset.periodoEscolhido==='true' || !!folhaSel().e;
     function atualizarAtalho(event){
       if(event.type==='change' && (event.target.id==='sel-mes' || event.target.id==='sel-ano')){
         periodoEscolhido=true;
       }
       var v=folhaSel();
+      if(v.e) periodoEscolhido=true;
       var url=new URL(b.href);
       var envelope=new URLSearchParams(url.searchParams.get('contexto_volta') || '');
       var filtros=new URLSearchParams(envelope.get('filtros') || '');
```

**s7_03 — Metade da URL se junta à metade civil.** A prova deve encontrar `8/2026` na ida, onde espera apenas a empresa. `app/core/tests/test_setas_voltar_origem.py:194` [nao verificado]

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -102,7 +102,8 @@
         'empresa_id': empresa_id if empresa_id is not None else '',
         'mes_atual': mes if mes is not None else agora.month,
         'ano_atual': ano if ano_valido else agora.year,
-        'periodo_escolhido': mes is not None and ano_valido,
+        'periodo_escolhido': (mes is not None and ano_valido)
+        or (empresa_id is not None and (mes is not None or ano_valido)),
         'meses': range(1, 13),
         'anos': anos,
     }
```

**s7_04 — O visualizador aceita qualquer página interna.** O clique com origem em Exportar deve receber o redirecionamento da guarda em vez do `200` esperado da matriz. O caso de lista filtrada verifica a preservação da query. `app/folha/views.py:115`, `app/core/tests/test_setas_voltar_origem.py:354`, `app/core/tests/test_setas_voltar_origem.py:396` [nao verificado]

```diff
--- a/app/holerite/views.py
+++ b/app/holerite/views.py
@@ -1347,8 +1347,8 @@
         lista_dp: pode_ver_folha,
         reverse('holerite:buscar_colab'): pode_ver_folha,
     }
-    voltar_url = destino_volta(request)
-    if not destinos_permitidos.get(urlsplit(voltar_url).path):
+    voltar_url = destino_volta(request, meus if titular else lista_dp)
+    if False and not destinos_permitidos.get(urlsplit(voltar_url).path):
         voltar_url = meus if titular else lista_dp
     return render(request, 'holerite/ver.html', {
         'holerite': holerite, 'no_webview': em_webview(request),
```

### Mutantes de x_2 reescritos

**m01_ida_civil — Manda o mês civil na ida sem parâmetros.** Cobra a competência do Fechamento na primeira abertura. `app/core/tests/test_setas_voltar_origem.py:130` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -21,7 +21,7 @@
         {% envelope_volta origem_fechamento empresa=empresa_id as volta_fechamento %}
         {% next_para 'ponto:fechamento' envelope=volta_fechamento empresa=empresa_id as fechamento_url %}
       {% else %}
-        {% next_para 'ponto:fechamento' origem=origem_fechamento as fechamento_url %}
+        {% next_para 'ponto:fechamento' origem=origem_fechamento mes=mes_atual ano=ano_atual as fechamento_url %}
       {% endif %}
       <a id="btn-fechamento-nav" href="{{ fechamento_url }}" data-periodo-escolhido="{{ periodo_escolhido|yesno:'true,false' }}" class="hx-btn" style="font-size:11px;padding:4px 12px;">Fechamento</a>
       <button type="button" class="hx-btn hx-btn-primary" style="font-size:11px;padding:4px 12px;"
```

**m02_envelope_civil — Grava o mês civil nos filtros da volta.** Cobra a competência da reabertura sem parâmetros. `app/core/tests/test_setas_voltar_origem.py:139` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -21,7 +21,8 @@
         {% envelope_volta origem_fechamento empresa=empresa_id as volta_fechamento %}
         {% next_para 'ponto:fechamento' envelope=volta_fechamento empresa=empresa_id as fechamento_url %}
       {% else %}
-        {% next_para 'ponto:fechamento' origem=origem_fechamento as fechamento_url %}
+        {% envelope_volta origem_fechamento empresa=empresa_id mes=mes_atual ano=ano_atual as volta_civil %}
+        {% next_para 'ponto:fechamento' envelope=volta_civil as fechamento_url %}
       {% endif %}
       <a id="btn-fechamento-nav" href="{{ fechamento_url }}" data-periodo-escolhido="{{ periodo_escolhido|yesno:'true,false' }}" class="hx-btn" style="font-size:11px;padding:4px 12px;">Fechamento</a>
       <button type="button" class="hx-btn hx-btn-primary" style="font-size:11px;padding:4px 12px;"
```

**m03_mes_ou_ano — Aceita mês ou ano isolado.** Cobra as entradas incompletas também sem empresa. `app/core/tests/test_setas_voltar_origem.py:150` [nao verificado]

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -102,7 +102,7 @@
         'empresa_id': empresa_id if empresa_id is not None else '',
         'mes_atual': mes if mes is not None else agora.month,
         'ano_atual': ano if ano_valido else agora.year,
-        'periodo_escolhido': mes is not None and ano_valido,
+        'periodo_escolhido': mes is not None or ano_valido,
         'meses': range(1, 13),
         'anos': anos,
     }
```

**m04_sem_empresa — Retira a empresa do atalho quando ela é a única escolha.** A versão literal de x_2 deixou de fazer sentido porque sua expressão virou a regra correta de `periodo_escolhido`. A adaptação elimina o ramo que encaminha a empresa sozinha. `app/folha/views.py:105`, `app/templates/folha/index.html:20`, `app/core/tests/test_setas_voltar_origem.py:180` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -17,9 +17,6 @@
       {% if periodo_escolhido %}
         {% envelope_volta origem_fechamento empresa=empresa_id mes=mes_atual ano=ano_atual as volta_fechamento %}
         {% next_para 'ponto:fechamento' envelope=volta_fechamento empresa=empresa_id mes=mes_atual ano=ano_atual as fechamento_url %}
-      {% elif empresa_id %}
-        {% envelope_volta origem_fechamento empresa=empresa_id as volta_fechamento %}
-        {% next_para 'ponto:fechamento' envelope=volta_fechamento empresa=empresa_id as fechamento_url %}
       {% else %}
         {% next_para 'ponto:fechamento' origem=origem_fechamento as fechamento_url %}
       {% endif %}
```

**m05_empresa_inexistente — Encaminha o ID fora do seletor.** Cobra a query da ida e os filtros do envelope com par válido. `app/core/tests/test_setas_voltar_origem.py:208` [nao verificado]

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -95,8 +95,6 @@
     ano = ano_ou(request.GET.get('ano'))
     ano_valido = ano in anos
     empresa_id = int_ou(request.GET.get('empresa'), minimo=1)
-    if empresa_id is not None and not any(empresa.pk == empresa_id for empresa in empresas):
-        empresa_id = None
     return {
         'empresas': empresas,
         'empresa_id': empresa_id if empresa_id is not None else '',
```

**m06_origem_crua — Mantém parâmetros rejeitados na origem.** Cobra a origem do envelope com empresa inválida e a URL de volta com mês solto. `app/core/tests/test_setas_voltar_origem.py:198`, `app/core/tests/test_setas_voltar_origem.py:211` [nao verificado]

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -459,17 +459,7 @@
                      .order_by('-gerado_em')[:40])
     exportacoes_recentes = so_vigentes(anotar_vigencia(_recentes))[:10]
     selecao = _selecao_competencia(request)
-    query = request.GET.copy()
-    if not selecao['empresa_id']:
-        query.pop('empresa', None)
-    if not selecao['periodo_escolhido']:
-        query.pop('mes', None)
-        query.pop('ano', None)
     origem_fechamento = request.get_full_path()
-    if query != request.GET:
-        origem_fechamento = origem_fechamento.partition('?')[0]
-        if query:
-            origem_fechamento += '?' + query.urlencode()
     return render(request, 'folha/index.html', {
         **selecao,
         'origem_fechamento': origem_fechamento,
```

**m07_js_sem_guarda — Envia o par exibido a cada clique.** Cobra o clique sem tocar nos seletores. `app/core/tests/test_setas_voltar_origem.py:251` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -53,7 +53,7 @@
       var filtros=new URLSearchParams(envelope.get('filtros') || '');
       var selecao={};
       if(v.e || periodoEscolhido) selecao.empresa=v.e;
-      if(periodoEscolhido){
+      if(true){
         selecao.mes=v.m;
         selecao.ano=v.a;
       }
```

**m08_js_nao_ve_mudanca — Perde a escolha explícita por `change`.** Cobram os casos de mudança de mês e de ano. `app/core/tests/test_setas_voltar_origem.py:255` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -45,7 +45,6 @@
     var periodoEscolhido=b.dataset.periodoEscolhido==='true';
     function atualizarAtalho(event){
       if(event.type==='change' && (event.target.id==='sel-mes' || event.target.id==='sel-ano')){
-        periodoEscolhido=true;
       }
       var v=folhaSel();
       var url=new URL(b.href);
```

**m09_js_ignora_servidor — Descarta a escolha que veio da URL.** Cobra a atualização do par no clique a partir de uma escolha já válida. `app/core/tests/test_setas_voltar_origem.py:257` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -42,7 +42,7 @@
   document.addEventListener('DOMContentLoaded', function(){
     var b=document.getElementById('btn-fechamento-nav');
     if(!b) return;
-    var periodoEscolhido=b.dataset.periodoEscolhido==='true';
+    var periodoEscolhido=false;
     function atualizarAtalho(event){
       if(event.type==='change' && (event.target.id==='sel-mes' || event.target.id==='sel-ano')){
         periodoEscolhido=true;
```

**m10_js_sem_restaurar — Deixa a empresa anterior na ida e nos filtros.** Cobram a desmarcação após escolher empresa e a limpeza de empresa vinda da URL. `app/core/tests/test_setas_voltar_origem.py:254`, `app/core/tests/test_setas_voltar_origem.py:266` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -62,8 +62,6 @@
         filtros.set(par[0], par[1]);
       });
       if(!v.e && !periodoEscolhido){
-        url.searchParams.delete('empresa');
-        filtros.delete('empresa');
         var origem=new URL(envelope.get('destino'), b.href);
         if(origem.searchParams.has('empresa')){
           origem.searchParams.delete('empresa');
```

**m11_js_null — Serializa a ausência de filtros como `null=`.** A mera remoção de `|| ''` da versão de x_2 deixou de ser um controle efetivo, pois `new URLSearchParams(null)` produz parâmetros vazios. A adaptação converte a ausência em texto para que o clique sem toque produza um filtro indevido. `app/templates/folha/index.html:53`, `app/core/tests/test_setas_voltar_origem.py:118`, `app/core/tests/test_setas_voltar_origem.py:251` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -50,7 +50,7 @@
       var v=folhaSel();
       var url=new URL(b.href);
       var envelope=new URLSearchParams(url.searchParams.get('contexto_volta') || '');
-      var filtros=new URLSearchParams(envelope.get('filtros') || '');
+      var filtros=new URLSearchParams(String(envelope.get('filtros')));
       var selecao={};
       if(v.e || periodoEscolhido) selecao.empresa=v.e;
       if(periodoEscolhido){
```

## 17/12 10:04 · sessao 461405ac4d2a · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e pelo opus verificador | onde: app/folha/tests/test_retrato_folha_quadros.py:251

A varredura pula toda a condição dos ternários que fornecem um valor de causa e colhe as duas pontas, inclusive em ternários aninhados. O teste novo cobra a exclusão de `so_condicao` quando vem de um dicionário ou de uma keyword. Também confirma que essas duas formas continuam sendo colhidas em condições fora de um valor de causa. A docstring descreve esse recorte. `app/folha/tests/test_retrato_folha_quadros.py:216`, `:234`, `:251`, `:339`.

Os 9 testes de `CausaExaustivaTest` passaram em um recorte com `unittest`, usando a varredura e o mapa reais. Na base, com apenas o teste novo acrescentado, os dois subcasos falharam pela presença de `so_condicao`. Módulo completo e suíte [nao verificado]. A importação normal parou na dependência `django.test`. `app/folha/tests/test_retrato_folha_quadros.py:36`, `:316`, `:339`, `app/folha/retrato_folha.py:267`.

| Item | Arquivo:linha | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Exclusão da condição do ternário | `app/folha/tests/test_retrato_folha_quadros.py:251` | `test_dict_e_keyword_na_condicao_do_ternario_nao_viram_causa` (`:339`) | Os selos fonte → mapa e mapa → fonte (`:369`, `:376`) |
| Coleta da atribuição simples | `app/folha/tests/test_retrato_folha_quadros.py:264` | `test_colhe_causa_de_atribuicao_simples` (`:324`) | O selo de exaustividade (`:369`) usa `TIPO_POR_CAUSA`, também consultado por `_tipo_cru` em `app/folha/retrato_folha.py:427` |

### Patches RED da s2

Executei cada mutante em memória sobre a versão final e conferi a aplicação dos patches com `git apply --check`. Os dois subcasos da condição falharam quando `so_condicao` voltou à coleta. `app/folha/tests/test_retrato_folha_quadros.py:251`, `:339`.

```diff
--- a/app/folha/tests/test_retrato_folha_quadros.py
+++ b/app/folha/tests/test_retrato_folha_quadros.py
@@ -248,8 +248,6 @@
     _pendentes = deque([ast.parse(fonte)])
     while _pendentes:
         _no = _pendentes.popleft()
-        if _no in _condicoes_de_causa:
-            continue
         if isinstance(_no, ast.keyword) and _no.arg == 'causa':
             _colher(_no.value)
         elif isinstance(_no, ast.Dict):
```

Restringir a coleta do nome `causa` à atribuição anotada fez o teste da atribuição simples falhar pela ausência de `nova_simples`. O teste da anotada passou. `app/folha/tests/test_retrato_folha_quadros.py:264`, `:324`, `:327`.

```diff
--- a/app/folha/tests/test_retrato_folha_quadros.py
+++ b/app/folha/tests/test_retrato_folha_quadros.py
@@ -261,7 +261,7 @@
             for _alvo in _alvos:
                 if not isinstance(_alvo, ast.Name):
                     continue
-                if _alvo.id == 'causa':
+                if _alvo.id == 'causa' and isinstance(_no, ast.AnnAssign):
                     _colher(_no.value)
                 elif _alvo.id == 'DA_REGUA' and isinstance(_no.value, ast.Dict):
                     for _valor in _no.value.values:
```

### Patches RED restantes da s1

Ao remover a segunda ponta, o teste correspondente falhou pela ausência de `nova_segunda`. `app/folha/tests/test_retrato_folha_quadros.py:237`, `:331`.

```diff
--- a/app/folha/tests/test_retrato_folha_quadros.py
+++ b/app/folha/tests/test_retrato_folha_quadros.py
@@ -234,7 +234,6 @@
         if isinstance(_valor, ast.IfExp):
             _condicoes_de_causa.add(_valor.test)
             _colher(_valor.body)
-            _colher(_valor.orelse)
             return
         if isinstance(_valor, ast.Name) and _valor.id == 'causa':
             return
```

Ao suprimir o erro para um valor desconhecido, os quatro subcasos falharam pela ausência de `AssertionError`. `app/folha/tests/test_retrato_folha_quadros.py:245`, `:353`.

```diff
--- a/app/folha/tests/test_retrato_folha_quadros.py
+++ b/app/folha/tests/test_retrato_folha_quadros.py
@@ -242,8 +242,6 @@
                 and isinstance(_valor.value, ast.Name) and _valor.value.id == 'DA_REGUA'
                 and isinstance(_valor.slice, ast.Name) and _valor.slice.id == 'cls'):
             return
-        raise AssertionError(f'Valor de causa desconhecido na linha {_valor.lineno}: '
-                             f'{type(_valor).__name__}')
 
     _pendentes = deque([ast.parse(fonte)])
     while _pendentes:
```

Com `causa_nova_parcial` introduzida em memória na fonte do classificador parcial, o selo apontou essa causa como ausente do mapa. `app/folha/causas.py:160`, `app/folha/tests/test_retrato_folha_quadros.py:369`.

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -157,7 +157,7 @@
     elif not furos and not orfas and any(
         (dias[data].get('minutos_realizados') or 0) > 0 for data in previstos
     ):
-        causa = 'sem_furo'  # (vii)
+        causa = 'causa_nova_parcial'  # (vii)
     else:
         causa = 'indeterminado'  # (ix)
 
```

## 17/12 10:03 · sessao 261050c7709e · HJ-071 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: entregar o par do crachá no espelho nativo e selar os dois retornos da API | onde: app/api/views.py:1372

## BLOQUEIO — volta sobre a c1

1. **c1.1 fechado — o PDF usa o horário da ausência que deu a palavra.** Crachá e papel usam o mesmo juiz de cobertura, com duas políticas. `cobranca` inclui pendentes, `folha` exige aprovação, e em cada política vence o maior `(data, pk)`. `do_dia` devolve a palavra e o ID da cobertura que a produziu. O espelho só publica o par do papel quando esse ID confere, e o PDF consome o par publicado. Na sobreposição do teste, o crachá mostra o atestado pendente e o PDF mostra `Declaração (abonado) | 09:05-10:20`. Pelo fluxo lido, quando há par no PDF, palavra e horário vêm da mesma ausência. `app/ponto/turnos.py:2608`, `app/ponto/turnos.py:2897`, `app/ponto/services/espelho.py:601`, `app/ponto/services/espelho.py:333`, `app/ponto/services/dia_decidido.py:488`, `app/relatorios/pdf_espelho.py:667`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:120`
2. **c1.2 fechado — o par sai uma vez, no dia inicial.** O formatador exige `dia == ausencia.data`. A noturna `23:00-07:00` fica no dia de início do turno, com o fim na madrugada seguinte. Se a declaração for ampliada, os dias seguintes que ela cobrir podem conservar o rótulo, sem repetir o horário. `app/ponto/services/dia_decidido.py:439`, `app/ponto/turnos.py:2727`, `app/ponto/turnos.py:2910`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:134`
3. **c1.3 fechado — o horário deixou de consumir o limite das observações.** O PDF recorta o texto anterior em 120 caracteres e depois insere ` | HH:MM-HH:MM` junto à palavra. O teste exige que, retirado esse acréscimo, o texto extraído seja igual ao da linha sem horário, inclusive o trecho `37 min depois` do segundo aviso de HE. `app/relatorios/pdf_espelho.py:665`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:152`
4. **c1.4 aberto — falta o espelho nativo.** Mantive o escopo da c1, com WebView e cliente nativo. A WebView usa `base_app.html` e recebe o mesmo crachá da web. `/api/espelho/v2/` omite o par tanto nos dias com cartão quanto nos dias sem batida. O teste de duas cascas renderiza o mesmo template HTML. A exibição no cliente instalado fica [nao verificado]. `app/core/utils.py:67`, `app/core/context_processors.py:194`, `app/templates/ponto/espelho.html:207`, `app/api/urls.py:81`, `app/api/views.py:1372`, `app/api/views.py:1493`, `app/api/views.py:1558`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:65`, `app/docs/AVAIS.md:9`

## FILA — dois pontos da base

1. **Integridade do cadastro.** As pontas são anuláveis independentemente no modelo, o validador do serviço não checa fuso explicitamente e o painel decide se avisa «sem período» olhando só o início. A edição geral pode mudar tipo, data e duração conservando as horas. A c2 limita a exibição à data inicial gravada. Escrita operacional de uma ponta, de hora com fuso ou de `00:00` como vazio em produção [nao verificado]. `app/ponto/models.py:772`, `app/ponto/services/ausencia.py:765`, `app/ponto/services/ausencia.py:1176`, `app/templates/ponto/partials/painel_ausencia.html:313`, `app/ponto/services/dia_decidido.py:441`
2. **Sobreposição na reabertura.** A edição geral veta sobreposição. A reversão de rejeição reabre a linha sem esse veto, e a unicidade por colaborador, tipo e data admite duas linhas vivas de tipos diferentes. A correção da c1.1 cobre a exibição quando as duas políticas elegem linhas diferentes. `app/ponto/services/ausencia.py:752`, `app/ponto/services/ausencia.py:1479`, `app/ponto/services/ausencia.py:1507`, `app/ponto/models.py:841`, `app/ponto/services/espelho.py:333`

## Escrita, estados e acesso

- **Quem grava e quem lê.** A aprovação do DP e a correção da aprovada leem `HH:MM` como hora local sem fuso e passam pela mesma porta, `decidir`. O lançamento inicial nasce sem horas. Se uma ponta for fornecida, a porta exige as duas, distintas, numa parcial de um dia, grava o par no mesmo ato e audita antes/depois. `00:00` é aceito como ponta. Leem o par o painel, o insumo da folha, a auditoria e o juiz de período usado pela grade e pelo crédito parcial. Crachá e PDF usam o mesmo formatador, que exibe o par completo à precisão de minuto. A data é a do início do turno em todas essas leituras de período. `app/ponto/views.py:2869`, `app/ponto/views.py:2919`, `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:1176`, `app/ponto/services/ausencia.py:1262`, `app/ponto/services/ausencia.py:157`, `app/templates/ponto/partials/painel_ausencia.html:314`, `app/ponto/turnos.py:2696`, `app/ponto/turnos.py:2724`, `app/escala/utils.py:1296`, `app/ponto/services/credito_parcial.py:58`, `app/ponto/services/dia_decidido.py:439`
- **Pendente, folga, feriado, recusa e cancelamento.** A pendente eleita com par completo mostra espera e horário no crachá. Quando ela fornece a palavra do PDF, o papel mostra a espera, sem horário nem abono. Isso respeita o contrato de cobertura e a L-038. Em folga ou feriado, a declaração eleita ainda pode aparecer no crachá. A cobertura aprovada tem precedência na palavra do PDF, e o feriado conserva a estrela na data. Recusada e cancelada, que vira `rejeitada`, ficam fora das duas coberturas e sem crachá ou par próprios. Quando a recusa dá a palavra, o PDF exibe «rejeitado». O papel cobre até ontem. `app/ponto/services/dia_decidido.py:403`, `app/ponto/services/dia_decidido.py:479`, `app/ponto/services/dia_decidido.py:252`, `app/ponto/turnos.py:2613`, `app/ponto/views.py:2993`, `app/relatorios/pdf_espelho.py:562`, `app/relatorios/cartao_pela_celula.py:37`, `app/docs/LEIS.md:88`
- **Dado pessoal acrescentado.** O par de horas já aparecia no painel de ausências. Agora aparece associado ao titular no espelho web e na WebView, inclusive em consultas por `staff` e pelos grupos `dp_rh`, `gestor` e `admin_ti`. Nos PDFs novos, chega a quem tem `ver_relatorios` no avulso ou lote, ao titular que baixa o anexo do chamado e a quem tem `ver_folha` e acesso à rescisão. O papel já identificava o colaborador. Distribuição efetiva por perfil em produção [nao verificado]. `app/templates/ponto/partials/painel_ausencia.html:310`, `app/ponto/views.py:114`, `app/chamados/views.py:26`, `app/chamados/views.py:37`, `app/relatorios/views.py:21`, `app/relatorios/views.py:1094`, `app/relatorios/views.py:1111`, `app/relatorios/views.py:1367`, `app/folha/views_rescisao.py:88`, `app/relatorios/pdf_espelho.py:411`

## Largura, selos e classes

- **Largura e UI.** O crachá tem largura automática, numa faixa `flex` sem `flex-wrap`, dentro de cartão com `overflow:hidden`. Corte em viewport estreito [nao verificado]. No PDF, **Motivo** usa `Paragraph` de 5,5 pt, com coluna de 64–109 mm. A célula admite quebra de linha. Paginação e corte visual [nao verificado]. A mudança acrescenta texto ao crachá existente e preserva ícone, tamanho e controles, em conformidade com as regras de UI aplicáveis ao diff. Os testes antigos localizados conferem tipo e espera no crachá ou `palavra_dia` antes da montagem do PDF. Dependência de outro template ou teste do texto renderizado completo [nao verificado]. `app/templates/ponto/espelho.html:182`, `app/templates/ponto/espelho.html:206`, `app/relatorios/pdf_espelho.py:374`, `app/relatorios/pdf_espelho.py:675`, `app/relatorios/pdf_espelho.py:681`, `app/docs/LEIS-UI.md:23`, `app/docs/LEIS-UI.md:77`, `app/docs/LEIS-UI.md:120`, `app/docs/LEIS-UI.md:174`, `app/ponto/tests/test_a4_espelho_ausencia_aberta.py:93`, `app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:32`
- **Os sete testes têm RED registrado.** Os dois básicos perdem os pares com a retirada da exibição (`m8a`, `m8b`) e acusam ponta solta e atestado com hora (`m5`, `m6`, `m9`). A sobreposição acusa a fonte errada (`m1`), a noturna ampliada acusa repetição (`m2`), o teste de HE acusa a volta do corte (`m3`), meia-noite acusa o teste de verdade com a subclasse de `time` falsa (`m4`), e A2 acusa publicação sem fatos (`m7`). Os motivos correspondem às asserções lidas. A candidata tem 37 verdes no anexo. Tracebacks completos e execução independente [nao verificado]. `x_9_red.txt:1–41`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:95`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:120`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:134`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:152`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:178`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:207`
- **Mutante faltante.** No nativo, retirar o par de cada ramo do JSON separadamente, com um dia com cartão e um sem batida. O teste também deve distinguir o par do crachá da cobertura de folha num dia com vencedoras diferentes. As fixtures atuais gravam `Ausencia` diretamente com `minutos` omitido e provam exibição. O caminho de uma parcial gravada pela porta fica [nao verificado]. `app/api/views.py:1493`, `app/api/views.py:1558`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:42`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:65`, `app/ponto/models.py:759`, `app/ponto/turnos.py:2696`
- **Classes recorrentes.** O juiz de cobertura é único. O montador entrega o par já associado à palavra, e o render só o posiciona. A exibição usa a data e as horas gravadas e introduz zero escritores ou leituras novas de relógio. Os dois campos de saída distinguem crachá e palavra. O vínculo das horas gravadas com edições posteriores do cadastro segue na fila 1. Os selos mordem web, WebView e PDF informacional, com a lacuna nativa descrita acima. `app/ponto/turnos.py:2874`, `app/ponto/services/espelho.py:322`, `app/ponto/services/dia_decidido.py:439`, `app/ponto/services/ausencia.py:765`, `app/ponto/services/ausencia.py:1188`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:65`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:86`

A cópia está no diretório do hash solicitado, sem metadados Git. A identidade do commit, o vínculo dos REDs com ele e a frequência dos casos em produção ficam [nao verificado]. [nao verificado]

## 17/12 10:01 · sessao 42cb206da3d4 · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: separar empresa escolhida de período escolhido e validar a tela de volta do holerite por perfil | onde: app/folha/views.py:105, app/holerite/views.py:1348

## BLOQUEIO

1. **O mês civil ainda chega ao Fechamento quando só a empresa veio na URL.** Em 25/12/2026, para uma empresa com corte 21, a s6 envia `12/2026` no `href` inicial, com ou sem JavaScript. A janela da empresa é `01/2027`. Se a pessoa limpar a empresa, o JavaScript mantém `selecaoEscolhida=true` e continua enviando `12/2026`, agora para todas as empresas. A seta também grava o período inferido na URL de volta, de modo que a Folha passa a lê-lo como um par válido. Com empresa válida e período incompleto ou inválido, a s6 ainda pode combinar a metade válida da URL com a metade civil. É o mesmo defeito do x_4 por outra entrada. `app/folha/views.py:92`, `app/folha/views.py:105`, `app/templates/folha/index.html:17`, `app/templates/folha/index.html:43`, `app/templates/folha/index.html:56`, `app/core/respostas.py:97`, `app/ponto/views.py:1128`, `app/ponto/janelas.py:36`
   
   **Na main do x_1**, o GET da Folha ignorava `empresa`, `mes` e `ano`, abria com empresa em branco e mostrava o mês e o ano civis. O botão apontava para o Fechamento sem query. Só o clique com JavaScript e empresa selecionada na tela enviava o período dos seletores. Esse último comportamento já existia e fica em fila. A s6 estende o efeito ao GET com empresa, inclusive ao clique sem JavaScript e à desmarcação de uma empresa pré-selecionada. O teste da s6 espera `09/2026` para uma entrada só com empresa em 25/09. O teste de desmarcação começa com URL vazia e deixa passar o ramo que falha. `app/folha/views.py:426` e `app/templates/folha/index.html:17` e `:33` na base do x_1, `app/core/tests/test_setas_voltar_origem.py:148`, `app/core/tests/test_setas_voltar_origem.py:173`

2. **O visualizador de Holerite pode renderizar uma seta que o perfil não pode seguir.** Para quem tem `ver_folha`, a nova seta aceita um destino interno fornecido no contexto. Um gestor com `ver_folha` e sem `editar_folha` pode receber **Voltar** apontando para Exportar. Ao clicar, a guarda de Exportar o envia ao Dashboard. O juiz comum verifica a URL e o visualizador só restringe o caminho no ramo do titular sem `ver_folha`. Na main do x_1, a seta apontava fixamente para Meus. A guarda de acesso ao documento continua sendo aplicada. É uma regressão de navegação da entrada com origem fornecida. `app/holerite/views.py:1236`, `app/holerite/views.py:1338`, `app/holerite/views.py:1343`, `app/core/respostas.py:62`, `app/folha/views.py:115`, `app/templates/holerite/ver.html:56`

## Entradas, escritores e exportação

| Entrada da Folha | Resultado pela leitura da s6 |
|---|---|
| Sem parâmetros, parâmetro incompleto ou inválido sem empresa válida | A ida fica sem empresa e sem período. O Fechamento consulta `janela_atual`. A origem perde os três campos rejeitados, conserva os outros parâmetros e a reabertura segue pelo juiz. O clique JS sem toque conserva o `href` inicial. `app/folha/views.py:461`, `app/templates/folha/index.html:21`, `app/templates/folha/index.html:49`, `app/ponto/views.py:1128` |
| Par válido, com ou sem empresa válida | A ida e a volta preservam o par. Empresa inexistente ou fora do seletor vira vazia. O JS usa os valores atuais dos seletores quando há seleção. Sem JS, o link leva os valores renderizados pelo servidor. `app/folha/views.py:93`, `app/templates/folha/index.html:17`, `app/templates/folha/index.html:29`, `app/templates/folha/index.html:56` |
| Mudança de mês ou ano no navegador | O `change` marca escolha explícita. A ida e os filtros da volta passam a carregar o par exibido. Escolher e limpar empresa numa página aberta sem parâmetros restaura o link inicial se mês e ano ficaram intocados. A empresa que já veio na URL cai no bloqueio 1. `app/templates/folha/index.html:43`, `app/templates/folha/index.html:64`, `app/core/tests/test_setas_voltar_origem.py:173` |

- **`selecao_escolhida`** é escrita por `_selecao_competencia`, lida pela view para limpar a origem e pelo template para decidir o `href` e preencher o `data-*`. O JS lê esse valor e mantém sua própria variável, que também passa a representar um `change` de mês ou ano. **`origem_fechamento`** é escrita pela Folha a partir da URL do GET e pelo Retrato a partir de `qs_do_recorte`. Os consumidores são o link da Folha e a barra do Retrato. `app/folha/views.py:105`, `app/folha/views.py:461`, `app/templates/folha/index.html:17`, `app/templates/folha/index.html:43`, `app/folha/views_retrato.py:321`, `app/folha/views_retrato.py:343`, `app/templates/folha/_retrato_barra.html:93`
- **`contexto_volta`** é montado por `envelope_volta` e gravado na URL por `next_para`. A Folha também regrava `filtros` e o envelope no JS. `contexto_volta()` lê POST ou GET e adapta os nomes legados. `destino_volta()` valida e recompõe a volta. Fechamento e Detalhe o consomem pela tag `voltar`, o visualizador o chama na view e as setas de competência herdam o envelope. `app/core/templatetags/nav_extras.py:41`, `app/core/templatetags/nav_extras.py:60`, `app/core/templatetags/nav_extras.py:91`, `app/core/respostas.py:38`, `app/core/respostas.py:80`, `app/templates/folha/index.html:53`, `app/templates/ponto/fechamento.html:6`, `app/templates/ponto/fechamento.html:35`, `app/templates/colaboradores/detalhe.html:9`, `app/holerite/views.py:1343`
- **Empresa, mês e ano do TXT.** Folha e `tela_exportar_dominio` leem a mesma seleção inicial. O formulário principal da Folha posta os próprios seletores. Em Exportar, a prévia mostra o recorte do GET que a gerou e cria um formulário com esses mesmos valores em campos ocultos. O gerador lê o POST, aplica o portão e usa essa empresa e esse período no conteúdo, nome e registro do TXT. **Sim, uma prévia antiga ainda clicável pode postar o recorte anterior enquanto os seletores mostram outro.** Esse caminho já existia no diff fornecido. O seletor filtra empresas visíveis e o gerador busca a empresa pelo PK do POST. Exportação efetiva em produção [nao verificado]. `app/folha/views.py:87`, `app/folha/views.py:117`, `app/folha/views.py:129`, `app/folha/views.py:153`, `app/folha/views.py:254`, `app/folha/views.py:268`, `app/folha/views.py:283`, `app/folha/views.py:324`, `app/folha/views.py:375`, `app/folha/views.py:435`, `app/templates/folha/index.html:93`, `app/templates/folha/exportar.html:26`

## Entradas hostis e demais links

- O juiz recusa host externo, `//host`, `javascript:`, barras invertidas e controles no destino. URL absoluta do próprio host passa conforme o esquema da requisição. Nos `href` guardados em variável, `next_para` devolve texto comum e a interpolação aplica **um escape HTML**. Na tabela da Inteligência, `escape|escapejs` protege duas camadas distintas, o atributo HTML e a string JS. Prévia e Raio-X escapam explicitamente ao gerar HTML. A sonda da Inteligência verifica a volta com aspas, acento e `</script>` na query. `app/core/respostas.py:51`, `app/core/tests/test_destino_volta.py:16`, `app/core/templatetags/nav_extras.py:105`, `app/templates/folha/index.html:23`, `app/templates/core/_btn_pdf.html:35`, `app/templates/inteligencia/index.html:315`, `app/folha/views.py:389`, `app/folha/views.py:718`, `app/core/tests/test_setas_voltar_origem.py:234`
- **Repetidos:** no GET da Folha, `.get()` usa o último valor. O envelope também reduz chaves externas repetidas ao último valor, inclusive `destino`. Dentro da query de origem e de `filtros`, o juiz mantém listas e os filtros substituem os valores da mesma chave na origem. O JS usa `.set()` para empresa, mês e ano. As asserções da s6 que convertem `parse_qsl` em `dict` deixam passar uma duplicata se o último valor for o esperado. `app/folha/views.py:94`, `app/core/respostas.py:44`, `app/core/respostas.py:73`, `app/core/respostas.py:86`, `app/core/respostas.py:97`, `app/core/respostas.py:112`, `app/templates/folha/index.html:56`, `app/core/tests/test_setas_voltar_origem.py:110`
- O **Retrato** reaproveita a query do PDF e do Raio-X na página inteira e na barra OOB. As setas anterior e próxima do **Fechamento** preservam o envelope e trocam a competência da tela. **Prévia e Raio-X** passam os três campos do fragmento e pedem a origem da página pai ao mecanismo comum. Na **Inteligência**, o alerta recebe o endereço pronto e a tabela substitui somente o ID da rota já resolvida. O **Histórico** usa o include existente e escolhe Folha ou Exportar segundo a permissão. A busca inteira de **Holerite** leva a própria busca. Os fragmentos levam a URL do pai quando ela chega pelo `Referer`. `app/folha/views_retrato.py:321`, `app/folha/views_retrato.py:338`, `app/folha/views_retrato.py:351`, `app/templates/ponto/fechamento.html:35`, `app/folha/views.py:382`, `app/folha/views.py:713`, `app/templates/inteligencia/index.html:62`, `app/templates/inteligencia/index.html:315`, `app/folha/views.py:563`, `app/templates/holerite/_busca_resultado.html:7`, `app/templates/holerite/_celula_lista.html:11`

## Provas e classes de reprovação

| Teste novo da s6 | O que a asserção verifica | [nao verificado]
|---|---|
| Sem parâmetros | Segue o `href` em 25/09 e 25/12, exige `10/2026` e `01/2027` e verifica que a ida não manda seleção. O login ocorre dentro do relógio fixo. `app/core/tests/test_setas_voltar_origem.py:128` |
| Volta e reabre | Segue a seta, exige a URL limpa da Folha e confere novamente a competência de destino. É a prova contra transformar o mês civil em escolha na volta sem seleção. `app/core/tests/test_setas_voltar_origem.py:137` |
| Entradas válidas e inválidas | Compara ida, envelope e query da volta. O caso só com empresa consagra o período civil. Faltam empresa válida com apenas metade do período e empresa inválida junto de um par válido. `app/core/tests/test_setas_voltar_origem.py:148` |
| Clique no Chromium | Executa `change` e `click`, captura o `href` e compara os campos. A sonda cancela a navegação e o HTMX. Falta começar com empresa pré-selecionada, limpá-la e seguir o link até conferir a competência. `app/core/tests/test_setas_voltar_origem.py:173`, `app/core/tests/test_setas_voltar_origem.py:189` |

O x_9 registra 3.440 testes verdes na candidata e 11 mutantes mortos. Os nomes das falhas são compatíveis com as asserções de ida civil, envelope, validação do par e ramos do JS. Os patches dos mutantes, o traceback de cada falha, a causa exata de `m11_js_null`, a execução direta na main e a ligação dos resultados ao hash solicitado estão [nao verificado]. A verificação foi estática, em cópia sem metadados Git acessíveis. A identidade Git e o comportamento em produção ficam [nao verificado]. [nao verificado]

Os mutantes faltantes mais importantes são **manter a seleção ligada depois de limpar uma empresa vinda da URL** e **aceitar como retorno do visualizador uma página interna negada ao papel**. Para os selos, faltam duplicar um campo mantendo o valor esperado por último, retirar só a origem do Retrato inteiro e trocar a abertura do PDF da célula real para `_blank`. O selo de includes tem controle com literal ausente. O O48 e o smoke verificam rota e presença da âncora, e o teste de ida e volta do Retrato verifica o recorte. `app/core/tests/test_setas_voltar_origem.py:48`, `app/core/tests/test_setas_voltar_origem.py:110`, `app/core/tests/test_setas_voltar_origem.py:173`, `app/core/tests/test_setas_voltar_origem.py:333`, `app/folha/tests/test_volta_do_fechamento.py:158`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:344`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:383`, `app/holerite/tests/test_selo_ha_download_attachment.py:144`

O juiz de destino continua único. A derivação paralela está na escrita do envelope pelo JS, e o campo com dois sentidos é `selecao_escolhida`, que mistura empresa válida com período válido e acaba tratando ambos como período escolhido. O relógio tem uma leitura por GET no helper de contexto HTTP, que ainda lê `now()` internamente. A regressão de L2 e do calendário está em promover esse mês civil a período efetivo no bloqueio 1. O registro em `juizes.py` apenas muda a âncora do pendente. O Retrato reutiliza o filtro existente, conforme L6, e os links de PDF alterados usam o partial comum de L9. As violações de L4 aparecem no bloqueio 2 e nos atalhos legados em fila. `app/core/juizes.py:757`, `app/core/juizes.py:764`, `app/core/juizes.py:837`, `app/folha/views.py:87`, `app/templates/folha/index.html:43`, `app/templates/folha/index.html:53`, `app/folha/views_retrato.py:321`, `app/docs/PLANO-PADROES.md:97`, `app/docs/LEIS.md:77`, `app/docs/LEIS-UI.md:23`, `app/docs/LEIS-UI.md:39`, `app/docs/LEIS-UI.md:68`, `app/docs/LEIS-UI.md:95`

## FILA

1. **Pai sem `Referer`.** Prévia e Raio-X caem na Folha com seleção. Busca parcial e célula caem na lista DP sem a query do pai. A Prévia testa e espera a queda mesmo com `HX-Current-URL`. Ausência do cabeçalho no uso real [nao verificado]. `app/core/respostas.py:82`, `app/folha/tests/test_volta_do_fechamento.py:180`, `app/folha/tests/test_volta_do_fechamento.py:191`, `app/templates/holerite/_busca_resultado.html:9`, `app/templates/holerite/_celula_lista.html:11`
2. **Escrita local do envelope.** O JS da Folha passou a reempacotar os filtros em paralelo com a tag. A substituição de ID na Inteligência reutiliza a rota e o envelope renderizados pelo servidor. `app/templates/folha/index.html:53`, `app/core/templatetags/nav_extras.py:60`, `app/templates/inteligencia/index.html:315`
3. **Filtrar no Fechamento.** O GET do formulário continua descartando a origem. As setas anterior e próxima preservam o envelope. `app/templates/ponto/fechamento.html:35`, `app/templates/ponto/fechamento.html:48`
4. **Exportação legada.** Prévia anterior clicável, padrão civil ao escolher empresa na tela e **Gerar TXT** visível a quem só consulta. Falta a prova do seletor restaurado até o POST. `app/folha/views.py:123`, `app/folha/views.py:435`, `app/core/juizes.py:837`, `app/templates/folha/index.html:137`, `app/folha/tests/test_volta_do_fechamento.py:203`
5. **Atalhos legados de Exportar.** Fechamento oferece Exportar a quem só tem `ver_folha`. Exportar volta para Rubricas e o link de entrada do Histórico segue fora de `content`. `app/templates/ponto/fechamento.html:86`, `app/folha/views.py:115`, `app/templates/folha/exportar.html:6`, `app/templates/folha/exportar.html:58`
6. **Inteligência.** As células continuam interpoladas em `innerHTML`, o modal e o PDF usam `hoje` como fim do período e o Detalhe continua exigindo `ver_cadastro` separadamente da permissão da Inteligência. `app/templates/inteligencia/index.html:255`, `app/templates/inteligencia/index.html:313`, `app/inteligencia/views.py:28`, `app/inteligencia/views.py:45`, `app/colaboradores/views.py:502`
7. **Estado e apresentação de Holerite.** A volta à matriz restaura a URL, enquanto busca digitada, filtros locais e drawer aberto ficam no fragmento. Meus mantém o botão próprio com emoji e a Folha mantém o emoji do Raio-X, casos legados de L9/L10. O teste da casca app envia o contexto manualmente. O clique em aparelho fica [nao verificado]. `app/templates/holerite/matriz_dp.html:28`, `app/holerite/views.py:428`, `app/templates/holerite/meus.html:22`, `app/templates/folha/index.html:24`, `app/core/tests/test_setas_voltar_origem.py:351`, `app/docs/LEIS-UI.md:95`, `app/docs/LEIS-UI.md:120`
8. **Alcance dos selos antigos.** O O48 pode deixar passar um atalho extra com outro rótulo fora da barra. O selo `_blank` varre Meus e a lista legada, enquanto a rota DP serve a matriz. O teste da lista legada renderiza o template à mão e o da célula verifica a volta, sem conferir o `target`. `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:93`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:210`, `app/holerite/tests/test_selo_ha_download_attachment.py:144`, `app/holerite/views.py:95`, `app/core/tests/test_setas_voltar_origem.py:299`

## 17/12 10:00 · sessao 014e1362d3ae · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: excluir a condição do ternário da coleta e completar o RED | onde: app/folha/tests/test_retrato_folha_quadros.py:244

1. **Bloqueia — um dicionário usado só na condição pode virar causa.** `_colher` visita as duas pontas do ternário, mas o `ast.walk` também chega à condição e aplica ali a regra geral de dicionário. Por leitura estática, `causa = 'resultado' if {'causa': 'so_condicao'} else 'resultado'` colhe também `so_condicao`. O contrato exclui o teste da condição, e o teste novo usa apenas uma string solta na condição, caso que já funciona. `x_2_brief.txt:18`, `app/folha/tests/test_retrato_folha_quadros.py:231–250`, `app/folha/tests/test_retrato_folha_quadros.py:326–328`.
2. **Bloqueia — entrega RED incompleta.** O contrato pede o mutante sem a forma de atribuição e os patches unificados com três linhas de contexto. O recorte traz `m2_perde_a_anotada`, que demonstra a perda da anotada. A execução sem a atribuição simples e os quatro patches exigidos ficam [nao verificado]. Por leitura estática, retirar o tratamento da atribuição simples faria o teste de `nova_simples` falhar. `x_2_brief.txt:26–32`, `x_9_red.txt:4–6`, `app/folha/tests/test_retrato_folha_quadros.py:251–260`, `app/folha/tests/test_retrato_folha_quadros.py:315–316`.

### 1. O que a varredura colhe hoje

**Colhe as 16 causas distintas de `app/folha/causas.py`.** As cinco atribuições com literal e as duas pontas do ternário do parcial repetem valores do legado. Por isso, a igualdade com o mapa, sozinha, passa mesmo com a perda da forma de atribuição. `app/folha/causas.py:13–19`, `app/folha/causas.py:70–115`, `app/folha/causas.py:148–162`, `app/folha/retrato_folha.py:267–291`, `app/folha/tests/test_retrato_folha_quadros.py:346–355`.

| Forma | Sítios em `app/folha/causas.py` |
|---|---|
| Dicionário literal com valor de texto | `app/folha/causas.py:33` `indeterminado`; `app/folha/causas.py:36` `sem_furo`. |
| Keyword com valor de texto no legado | `app/folha/causas.py:70` `sem_previsao_escala`; `:73` `sem_escala`; `:85` `orfa_isolada`; `:89` `indeterminado`; `:95` `realizado_zero`; `:98` `sem_furo`; `:102` `adesao_zero`; `:105` `escala_fase_nao_declarada`; `:112` `dias_trocados`; `:115` `falta_real`. |
| Valores do literal `DA_REGUA` | `app/folha/causas.py:14` `escala_sem_folga_definida`; `:15` `escala_fase_deslocada`; `:16` `escala_horario_errado`; `:17` `escala_ciclo_errado`; `:18` `escala_intervalo_errado`; `:19` `escala_template_degenerado`. |
| Atribuição local com ternário | `app/folha/causas.py:148` `sem_previsao_escala` e `sem_escala`. |
| Atribuição local com literal | `app/folha/causas.py:152` `escala_fase_nao_declarada`; `:154` `indeterminado`; `:156` `orfa_isolada`; `:160` `sem_furo`; `:162` `indeterminado`. |
| Repasses | `app/folha/causas.py:79` keyword com `DA_REGUA[cls]`; `:150` atribuição com `DA_REGUA[cls]`; `:183` dicionário com o nome `causa`. |

Ficam fora da coleta a docstring, os textos de evidência e a comparação de `causa` em `:171`. A atribuição anotada é coberta pela varredura e exercitada com fonte sintética. **Fila 1:** se a fonte passar a produzir causa por atributo, desempacotamento de tupla, escrita em chave ou mutação de `DA_REGUA`, o filtro de alvos pode deixar a escrita passar em silêncio. Nenhuma dessas formas produz causa no arquivo atual. `app/folha/causas.py:28–37`, `app/folha/causas.py:58–116`, `app/folha/causas.py:119–183`, `app/folha/tests/test_retrato_folha_quadros.py:244–260`, `app/folha/tests/test_retrato_folha_quadros.py:318–320`.

### 2. As duas isenções

**Nenhuma esconde uma causa hoje.** O `causa` devolvido em `:183` vem dos ramos de `:148–162`. Os dois `DA_REGUA[cls]` têm guarda de pertinência ao mapa e repassam os seis valores colhidos em `:14–19`. `app/folha/causas.py:14–19`, `app/folha/causas.py:77–80`, `app/folha/causas.py:148–162`, `app/folha/causas.py:182–183`.

### 3. Quem mais escreve ou lê

- O fechamento atribui a `causa_espelho` o resultado do classificador ou `None` em caso de exceção. Persiste pelo `save()` ou pelo `update()`. A lista repassa o JSON na chave `'causa'`, e o template lê `r.causa.causa`. São portas de persistência e apresentação do resultado que o selo já cobra na origem. `app/ponto/services/fechamento.py:1323–1328`, `app/ponto/services/fechamento.py:1370`, `app/ponto/services/fechamento.py:1413`, `app/ponto/services/fechamento_lista.py:126`, `app/templates/ponto/_fech_linha.html:29–31`.
- O retrato desempacota `(colaborador_id, causa_espelho)`, lê a chave com `.get('causa')`, escreve no mapa por colaborador e passa o valor a `_tipo_cru`, que consulta `TIPO_POR_CAUSA`. O selo deve ver os valores na origem e cobrar sua correspondência nesse mapa. `app/folha/retrato_folha.py:1171–1174`, `app/folha/retrato_folha.py:1254`, `app/folha/retrato_folha.py:425–427`, `app/folha/tests/test_retrato_folha_quadros.py:346–355`.
- A tupla do diagnóstico de previsto cego, a chave `'causa'` do chamado de régua degenerada e a tupla de faltas do dia carregam outros diagnósticos. Ficam fora do selo do classificador de espelho. `app/escala/services/previsto_cego.py:114`, `app/escala/services/previsto_cego.py:236–253`, `app/escala/regua_defesa.py:68–76`, `app/ponto/services/faltas_de_hoje.py:67–70`, `app/folha/retrato_folha.py:182–184`.

### 4. O que os testes demonstram [nao verificado]

O recorte registra **117 verdes na candidata**. `m1` derruba o teste da segunda ponta, `m2` derruba a coleta da anotada e o subcaso de erro da anotada, `m3` derruba os quatro subcasos que exigem `linha 2: Call`, e `m4` derruba o selo fonte → mapa. As falhas nomeadas correspondem às regras esperadas. `x_9_red.txt:1–13`, `app/folha/tests/test_retrato_folha_quadros.py:318–335`, `app/folha/tests/test_retrato_folha_quadros.py:346–351`.

O teste da condição também passa em `m1`, pois as duas pontas têm o mesmo valor, e passa com o furo da condição estruturada descrito acima. O teste da segunda ponta cobre a primeira perda. A segunda fica sem teste. Reexecução local e identidade da cópia pelo hash [nao verificado]. `x_9_red.txt:2–3`, `app/folha/tests/test_retrato_folha_quadros.py:244–250`, `app/folha/tests/test_retrato_folha_quadros.py:322–328`.

## 17/12 09:58 · sessao bbc8b532818b · PREVISTO-ZERADO-SEM-GUARDA · leitura · origem=Code

RESUMO: inteiro | fatias 1 | proximo: conferir o desenho limitado aos escritores e abrir os REDs pelas portas reais | onde: app/docs/BACKLOG.md:1530

## 1. Tamanho da próxima volta

- **MENOS-E-MAIS-1112-1615** manda resolver erro de cadastro na origem, com validação e aviso simples, e exige corte com custo escrito para mecanismo novo de casuísmo. Aqui, editar um vínculo válido já é suficiente para atingir um mensal de competência anterior. A origem da falha é a autorização da escrita no mensal. O menor desenho admissível reaproveita a trava de entrega, o K6 e o calendário da casa, nas bordas que podem chegar a essa escrita. `CLAUDE.md:175` `app/docs/BACKLOG.md:2933` `app/docs/BACKLOG.md:1530` `app/ponto/services/fechamento.py:1960` `app/folha/export.py:599` `app/docs/CORTES.md:434`
- **ENTRADA-DE-OBRA-1112-1620** vale para abrir obra nova. Pergunta se o sistema já faz, quantos colaboradores e dias afeta e se cabe validação ou aviso na origem. Abaixo de dez colaboradores, sem dinheiro errado já exportado, a saída prevista é cadastro ou lista ao DP. Esta obra já está aberta por escrita indevida no gravado de dois mensais da 09. O número de dias afetados e dinheiro exportado errado estão [nao verificado]. Os dois casos registrados delimitam o dano conhecido. `CLAUDE.md:233` `app/docs/BACKLOG.md:2934` `app/docs/BACKLOG.md:1530`
- **PRINCÍPIO 7b e PRONTO.** O caminho decide o rito de mão única. O achado decide o bloqueio. Bloqueiam dinheiro errado, alteração indevida de exportada, corrupção ou mistura silenciosa, falta de volta, regressão da candidata, bug provado no caminho e entrega obrigatória ou PRONTO faltante. A prova vem de porta de produção ou dado real. Caso apenas em memória vai para saldo quando se demonstra ausência de produtor pertinente. Dúvida bloqueia. Fora do marco segue ao ESMERIL, Cadastro e Batida vão à lista do admin e só saldo elegível de Estrutura vira fatia da mesma obra, com nome canônico e `k/N`. O PRONTO aqui exige **só REGEN escrevendo `FechamentoMensal` guardado, com RED e mutante, e hash da 09 estável após editar vínculo**. `CLAUDE.md:158` `CLAUDE.md:162` `CLAUDE.md:165` `CLAUDE.md:168` `app/docs/BACKLOG.md:3337` `app/docs/BACKLOG.md:1530`

Se a solução curta deixa um escritor genérico alcançar uma guardada, **vence o portão do PRONTO**, porque o próprio PRINCÍPIO manda sobre as regras abaixo e trata o PRONTO faltante como bloqueio. MENOS-E-MAIS limita a implementação. A ENTRADA controla a abertura de outra obra. A L-113 prevalece fora do cadastro de guarda. Dentro do cadastro, o K6 decide pela tripla empresa, mês e ano, e o último TXT revogado sem substituta libera a tripla. `CLAUDE.md:158` `CLAUDE.md:164` `CLAUDE.md:175` `CLAUDE.md:233` `app/docs/LEIS.md:160` `app/docs/LEIS.md:161` `app/docs/CORTES.md:434` `app/ponto/services/fechamento.py:1867` `app/folha/export.py:700`

## 2. Ordens que sobram na variante local

A variante do anexo é hipotética. Restaurar o pré-veto da frota preserva B1 **na ordem em que o pré-veto já viu A guardada**. Usar o mesmo corte da instância no agrupamento e na delegação preserva outubro em B2 na ordem do laudo. Manter a seleção por colaborador e competência evita a perda da c10 na transferência livre → livre com corte igual. Nenhuma dessas três propriedades torna a leitura de K6 e o `UPDATE` um ato indivisível. `x_3_diff_c11.patch:23` `x_3_diff_c11.patch:103` `app/ponto/services/fechamento.py:1923` `app/ponto/services/fechamento.py:2026` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:346`

| Ordem restante | Main e porta real | Gravado e ocorrência |
|---|---|---|
| **K6 vê A livre → TXT de A confirma → invalidador escreve.** Na frota, o pré-veto também precisa ter visto A livre. | **Já existia na main.** Os dois escritores diretos gravavam sem consultar guarda. Na frota da main, havia a janela do pré-veto até a escrita. Para o previsto, o POST de `vincular_folga` ou de remoção da escala chega ao `post_save`. Para o derivado, a aprovação de justificativa inclusive sem saída informada chega ao escritor. Do outro lado entram `gerar_dominio_txt` e o comando `regerar_txt_dominio --aplicar`, quando efetivamente registra o TXT. A regeneração da frota sem cobrança viva também oferece caminho de código para testar a janela, com dias realmente tocados. `x_3_diff_c11.patch:23` `x_3_diff_c11.patch:70` `x_3_diff_c11.patch:103` `app/colaboradores/views.py:220` `app/escala/views.py:270` `app/escala/signals.py:147` `app/ponto/services/justificativa.py:232` `app/folha/views.py:135` `app/folha/views.py:266` `app/folha/management/commands/regerar_txt_dominio.py:64` `app/folha/management/commands/regerar_txt_dominio.py:123` `app/ponto/portas/celula.py:268` | Previsto vira `NULL` e o derivado fica como estava, ou o derivado vira `NULL` e o previsto fica como estava. Os dois escritores avançam o toque. Se ambos gravam, caem os dois carimbos e fica o toque do último `UPDATE`. O registro de 04/12 prova o dano do **previsto** em col612 e col935. Confirmação de TXT entre consulta e escrita, ocorrência pelo derivado e timestamp relativo ao TXT estão [nao verificado]. `app/ponto/services/fechamento.py:1970` `app/ponto/services/fechamento.py:1975` `app/ponto/services/fechamento.py:2031` `app/ponto/services/fechamento.py:2039` `app/docs/BACKLOG.md:1530` |
| **K6 consulta A → transferência para B já guardada confirma → invalidador escreve.** Com A livre, não há exclusão. Com A guardada, a exclusão dinâmica cobre A e pode deixar passar a linha agora em B. O pré-veto da frota cobre o ramo em que ele próprio já viu A guardada. | **A escrita direta equivalente já existia na main.** A porta de troca é o POST `transferir_posto`, que grava empresa e histórico no mesmo ato. `editar_colaborador` também muda a FK. Para o previsto, `vincular_folga` grava o vínculo e dispara o sinal sem tomar a trava de Colaborador nessa borda. Para o derivado, o caminho a provar é a delegação da frota, pelo wizard ou pelo Limbo, sem cobrança viva que já tenha travado Colaborador. Aprovação direta de justificativa toma Colaborador antes de invalidar. A transferência **naquela** janela da justificativa fica [nao verificado]; o teste c11 contorna a porta de transferência e usa destino livre. `x_3_diff_c11.patch:103` `app/ponto/services/fechamento.py:1968` `app/ponto/services/fechamento.py:2034` `app/colaboradores/views.py:1419` `app/colaboradores/views.py:1478` `app/colaboradores/views.py:1501` `app/colaboradores/services/vinculo.py:448` `app/escala/views_wizard.py:98` `app/chamados/views.py:433` `app/ponto/portas/celula.py:268` `app/ponto/services/justificativa.py:155` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:319` | A linha é identificada por colaborador e competência. O carimbo cai e o toque muda na linha cujo colaborador agora pertence a B. O hash por empresa também muda de composição quando o colaborador troca de empresa, então a prova precisa comparar os campos da mesma linha e hashes com a mesma composição. Ocorrência dessa ordem em produção [nao verificado]. `app/ponto/models.py:489` `app/ponto/services/fechamento.py:1975` `app/ponto/services/fechamento.py:2026` `app/ponto/services/fechamento.py:2039` `app/ponto/management/commands/lavrar_dias_pagos.py:68` `app/ponto/management/commands/lavrar_dias_pagos.py:73` |

**Efeito e volta.** Os invalidadores escrevem carimbos. O `previsto_em` nulo pode trocar o snapshot pela grade ao vivo, o `derivado_em` nulo põe a linha no recorte das vencidas e o toque pode marcar um retrato como desatualizado. O hash de `lavrar_dias_pagos` inclui previsto, derivado e status e exclui o toque. A REGEN nominal tem volta documentada para o previsto dos dois casos da 09, com hash `074370a06688` registrado. Essa porta grava previsto e um novo toque. Volta exata do derivado, do toque anterior ou de outra linha guardada [nao verificado]. `app/folha/export.py:1176` `app/ponto/services/fechamento.py:2080` `app/folha/retrato_folha.py:1425` `app/ponto/management/commands/lavrar_dias_pagos.py:68` `app/docs/BACKLOG.md:1531` `app/ponto/services/fechamento.py:1625` `app/ponto/services/fechamento.py:1642`

O anexo reporta 604 de 607 protegidos, três livres, duas candidatas a previsto e zero a derivado. A sonda primária, a ocorrência das corridas, o efeito em dinheiro ou no conteúdo de TXT e a latência em produção ficam [nao verificado]. A prova dessa volta precisa vir dos REDs pelas portas reais. `CLAUDE.md:165` `app/docs/LEIS.md:159`

## 3. Pouso [nao verificado]

**Um pouso para o PRONTO inteiro.** A variante local deixaria as duas ordens acima e ainda permitiria escrita de estado pelas aprovações e reaberturas, inclusive o carimbo do POST de TXT na reentrega. Aprovação em lote e reabertura individual ou em lote podem preservar os três carimbos e ainda alterar o mensal. A exclusividade da REGEN abrange essa escrita. O impedimento é `CLAUDE.md:162–170`, aplicado ao PRONTO de `app/docs/BACKLOG.md:1530`. `app/ponto/services/fechamento.py:1590` `app/ponto/services/fechamento.py:1611` `app/ponto/services/fechamento.py:1755` `app/folha/views.py:215`

O saldo a registrar é a medição da espera em produção, com **Ponto/Folha**, e as inversões de trava demonstradas fora das bordas alcançadas pelo mensal, com **Estrutura/Escala**. Nas bordas desta obra, ciclo, salto por contenção e escritor que escapa à guarda continuam no portão. Qualquer reparo do gravado ou exceção ao veto fica com **Ronald**, pela autorização literal da PARADA 2. `CLAUDE.md:162` `CLAUDE.md:168` `CLAUDE.md:189` `app/folha/export.py:599` `app/colaboradores/services/vinculo.py:840` `app/ponto/portas/celula.py:268` `app/escala/views_plano_folgas.py:119`

## 4. Brief da próxima volta

### CENSO FECHADO

| Superfície | Escritores e leitores na cópia |
|---|---|
| `previsto_em` | **Escrevem** os dois ramos do recálculo, `invalidar_previsto`, a REGEN nominal e a restauração genérica quando recebe o campo. **Leem** a seleção do invalidador, a prontidão usada pela lista e pelo simulador e a conferência da REGEN. `app/ponto/services/fechamento.py:1332` `app/ponto/services/fechamento.py:1345` `app/ponto/services/fechamento.py:1370` `app/ponto/services/fechamento.py:1414` `app/ponto/services/fechamento.py:1642` `app/ponto/services/fechamento.py:1672` `app/ponto/services/fechamento.py:1960` `app/ponto/services/fechamento.py:1975` `app/folha/export.py:1176` `app/ponto/services/fechamento_lista.py:89` `app/folha/management/commands/simular_folha.py:87` `app/ponto/portas/regen_exportada.py:158` |
| `derivado_em` | **Escrevem** o recálculo, `invalidar_fechamento` e a restauração genérica, que o zera por padrão. **Leem** a seleção do invalidador, a lista e o contador das vencidas e o teto da ausência sem fim. `app/ponto/services/fechamento.py:1369` `app/ponto/services/fechamento.py:1415` `app/ponto/services/fechamento.py:1685` `app/ponto/services/fechamento.py:2027` `app/ponto/services/fechamento.py:2039` `app/ponto/services/fechamento.py:2080` `app/ponto/services/fechamento.py:2105` `app/ponto/management/commands/projecoes_vencidas.py:64` `app/ponto/services/ausencia.py:185` |
| `atualizado_em` e provas | **Escrevem** criação e `save()` completo via `auto_now`, recálculo explícito, aprovação individual, REGEN, restauração, reabertura de período e os dois invalidadores. **Leem** retrato e REGEN. Foto E4B e snapshot da REGEN registram os três. Os hashes de valores da REGEN e de `carimbo_gravado` excluem os três. `app/ponto/models.py:483` `app/ponto/services/fechamento.py:1171` `app/ponto/services/fechamento.py:1370` `app/ponto/services/fechamento.py:1387` `app/ponto/services/fechamento.py:1607` `app/ponto/services/fechamento.py:1642` `app/ponto/services/fechamento.py:1696` `app/ponto/services/fechamento.py:1758` `app/ponto/services/fechamento.py:1975` `app/ponto/services/fechamento.py:2039` `app/folha/retrato_folha.py:1425` `app/chamados/services/foto_e4b.py:301` `app/ponto/portas/regen_exportada.py:37` `app/ponto/portas/regen_exportada.py:166` `app/ponto/portas/regen_exportada.py:173` `app/ponto/management/commands/carimbo_gravado.py:29` |
| Estado, nascimento e exclusão | **Escrevem** `aprovar`, `aprovar_lote`, `reabrir`, `reabrir_lote`, `reabrir_periodo` e o recálculo que cria o mensal. **Chamam** os cinco POSTs de Ponto e `gerar_dominio_txt`. A restauração genérica já recusa chave cadastrada. A exclusão explícita exige banco de ensaio, e a FK do mensal protege contra exclusão do colaborador. O selo de folha identifica a porta de escrita do modelo. `app/ponto/services/fechamento.py:1165` `app/ponto/services/fechamento.py:1590` `app/ponto/services/fechamento.py:1602` `app/ponto/services/fechamento.py:1611` `app/ponto/services/fechamento.py:1616` `app/ponto/services/fechamento.py:1675` `app/ponto/services/fechamento.py:1738` `app/ponto/services/fechamento.py:2146` `app/ponto/models.py:409` `app/ponto/views.py:1281` `app/ponto/views.py:1407` `app/ponto/views.py:1458` `app/ponto/views.py:1485` `app/ponto/views.py:1544` `app/folha/views.py:221` `app/folha/tests/test_chokepoint_folha_gate.py:72` |
| Vigência, empresa e corte | **Vigência** é escrita pelo POST e pelo `--aplicar`, que também revoga o anterior quando substitui. K6 lê o último por `(gerado_em, pk)` e a revogação. Recálculo, mensal, REGEN e Plano consomem a guarda. A célula usa K9. **FK** é escrita intencionalmente por editar e transferir. `vincular_posto`, desligamento e reativação também levam a FK carregada pelo `save()` inteiro. **Corte** é escrito pelo formulário de Empresa e é editável no Django Admin. O calendário oficial lê a Empresa. `app/folha/views.py:266` `app/folha/management/commands/regerar_txt_dominio.py:123` `app/folha/export.py:676` `app/folha/export.py:700` `app/core/juizes.py:352` `app/core/juizes.py:362` `app/escala/folgas.py:830` `app/colaboradores/views.py:365` `app/colaboradores/views.py:564` `app/colaboradores/views.py:1419` `app/colaboradores/views.py:1503` `app/colaboradores/services/colaborador.py:152` `app/colaboradores/services/colaborador.py:184` `app/colaboradores/services/desligamento.py:171` `app/colaboradores/services/desligamento.py:285` `app/colaboradores/admin.py:8` `app/colaboradores/admin.py:19` `app/ponto/janelas.py:48` |

**Bordas do patch.**

- **Previsto** tem um chamador, o sinal. As oito operações que chegam a ele por `save()` ou `create()` são `executar_vinculo` e seu auxiliar de cópia de folga, `trocar_calendario_de_folga`, `encerrar_vinculo`, `marcar_trabalha_em_feriado`, `criar_trecho_retroativo`, `corrigir_vinculo_retroativo`, `ajustar_vinculo_pelo_sistema` e `desfazer_ajuste_do_sistema` no ramo que cria. Cobrir seus chamadores compostos antes da primeira trava. `fechar_vigencia` por `update()` é controle sem sinal. `app/escala/signals.py:137` `app/colaboradores/services/vinculo.py:152` `app/colaboradores/services/vinculo.py:285` `app/colaboradores/services/vinculo.py:448` `app/colaboradores/services/vinculo.py:639` `app/colaboradores/services/vinculo.py:824` `app/colaboradores/services/vinculo.py:867` `app/colaboradores/services/vinculo.py:972` `app/colaboradores/services/vinculo.py:982` `app/colaboradores/services/vinculo.py:1110` `app/colaboradores/services/vinculo.py:1127`
- **Derivado** tem cinco chamadas, contando a delegação. São `_acordar_projecao`, aprovação individual e materialização de saída de justificativa, lote de justificativas e frota. O Resolver chega pela materialização. Ausência alcança criação, edição, mudança/decisão de estado, espelhamento, limpeza e rejeição das férias e `rederivar_fim`. O apagador de ensaio também chama o acordador. `app/ponto/services/ausencia.py:233` `app/ponto/services/ausencia.py:704` `app/ponto/services/ausencia.py:781` `app/ponto/services/ausencia.py:1137` `app/ponto/services/ausencia.py:1285` `app/ponto/services/ausencia.py:1561` `app/ponto/services/ausencia.py:1588` `app/ponto/services/ausencia.py:1648` `app/ponto/services/ausencia.py:1693` `app/ponto/services/ausencia.py:1924` `app/ponto/services/ausencia.py:1941` `app/ferias/services.py:636` `app/ponto/services/veredito_celula.py:345` `app/ponto/services/justificativa.py:242` `app/ponto/services/justificativa.py:571` `app/ponto/views.py:1884` `app/ponto/portas/celula.py:134`
- **Frota** tem três entradas de escrita: propagação corrente, propagação futura com invalidação habilitada e callback pós-commit. Wizard e Limbo passam por `salvar_tipo`. A sonda chama em leitura. `salvar_tipo_no_admin` usa a propagação futura com o valor padrão de invalidação desligado. `app/escala/services/cadastro_tipo.py:143` `app/escala/services/cadastro_tipo.py:325` `app/escala/services/cadastro_tipo.py:330` `app/escala/services/cadastro_tipo.py:353` `app/escala/services/cadastro_tipo.py:370` `app/escala/services/cadastro_tipo.py:382` `app/chamados/services/limbo_folgas.py:92` `app/ponto/portas/celula.py:602` `app/scripts/medir_custo_frota_razao.py:55`

### Decisões

1. **Aplicar D só às bordas do censo.** Em transação, adquirir Empresas por PK e depois Colaboradores por PK, antes dos demais donos. Reusar `travar_entrega`, `exigir_entrega_travada` e a releitura sob trava. Confirmar conjunto, FK e corte antes da primeira escrita. Mudou durante a aquisição, refazer na borda. Lotes que hoje têm um atomic por item conservam essa unidade. Wizard/Limbo adquirem o conjunto do ato antes da edição do template. Callback abre ato novo e relê os donos. Ausência, Férias e Resolver com dono já travado exigem corrigir a borda externa. `app/folha/export.py:599` `app/folha/export.py:650` `app/chamados/services/trava_do_colaborador.py:87` `app/escala/views_plano_folgas.py:115` `app/escala/services/cadastro_tipo.py:142` `app/ponto/views.py:1867` `app/ponto/services/ausencia.py:75` `app/ferias/services.py:636` `app/ponto/services/veredito_celula.py:200`
2. **Estabilizar a autoridade de cadastro.** Edição e transferência intencionais travam origem e destino e conferem a FK vigente pela porta de Colaborador. Nos saves de posto, situação e reativação que carregam a empresa sem intenção de mudá-la, preservar a FK vigente sob a trava existente. Na escrita do corte, conferir a mesma disciplina em `form_empresa` → `atualizar_empresa` e no `EmpresaAdmin`. `app/colaboradores/views.py:365` `app/colaboradores/views.py:564` `app/colaboradores/views.py:1448` `app/colaboradores/views.py:1501` `app/colaboradores/services/colaborador.py:72` `app/colaboradores/services/colaborador.py:152` `app/colaboradores/services/colaborador.py:184` `app/colaboradores/services/estrutura.py:18` `app/colaboradores/admin.py:8`
3. **Guardar a escrita em Ponto.** `invalidar_previsto` cobre todas as competências cadastradas alcançáveis pelo colaborador, inclusive antigas. `invalidar_fechamento` usa a Empresa já estabilizada para o recorte e para o K6. Repor em `invalidar_mensal_da_frota` o agrupamento e pré-veto da main, com a mesma Empresa no escritor. Consultar K6 depois da espera. Adquirir a trava antes de depender da existência de um mensal. Preservar buracos do intervalo, paridade da sonda no mesmo estado e savepoints. Para falha no derivado, usar o contrato da main de aviso e encerramento na primeira falha. `app/ponto/services/fechamento.py:1084` `app/ponto/services/fechamento.py:1165` `app/ponto/services/fechamento.py:1923` `app/ponto/services/fechamento.py:1960` `app/ponto/services/fechamento.py:2006` `app/ponto/services/fechamento.py:2035` `x_3_diff_c11.patch:23` `x_3_diff_c11.patch:124`
4. **Fechar as cinco operações administrativas e o sexto chamador.** Aplicar o veto sob trava em `aprovar`, `aprovar_lote`, `reabrir`, `reabrir_lote` e `reabrir_periodo`. Individual guardada recebe recusa. Lote misto devolve gravadas e puladas reais, com trilha e mensagem correspondentes. Aprovação parcial mantém a condição que impede trancar o período. Reabertura guardada recusa antes de salvar `PeriodoFechado`. No POST de TXT, a primeira entrega livre pode carimbar, a reentrega guardada conserva a linha e segue pela porta de TXT. REGEN nominal continua com validação, snapshot e trilha próprios. `app/ponto/services

[truncado em 20000 de 26312 caracteres]

## 17/12 09:47 · sessao c894c9143ea4 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda no shell Django do modelo | onde: app/docs/BACKLOG.md:2605

```python
import sys
sys.dont_write_bytecode = True

import json
import logging
from collections import defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import timedelta
from multiprocessing import get_context

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import get_public_schema_name, get_tenant_model, schema_context

LIMITE_S = 120
PROCESSOS = get_context("fork")


class Medida:
    def __init__(self):
        self.casos = 0
        self.registros = set()
        self.pessoas = set()
        self.dias = set()
        self.pessoa_dias = set()
        self.operadores = set()

    def somar(self, registro, pessoa, dia, operador=None):
        self.casos += 1
        self.registros.add(registro)
        self.pessoas.add(pessoa)
        if dia is not None:
            self.dias.add(dia)
            self.pessoa_dias.add((pessoa, dia))
        if operador is not None:
            self.operadores.add(operador)

    def totais(self):
        return {
            "casos": self.casos,
            "registros_distintos": len(self.registros),
            "pessoas_distintas": len(self.pessoas),
            "dias_distintos": len(self.dias),
            "pessoa_dias": len(self.pessoa_dias),
            "operadores_distintos": len(self.operadores),
        }


def totais(tabela):
    return {chave: medida.totais() for chave, medida in tabela.items()}


def tabela_com(*chaves):
    return {chave: Medida() for chave in chaves}


def competencia_aberta(colaborador, dia, hoje, janelas):
    from ponto.janelas import janela_atual
    from ponto.services.fechamento import competencia_trancada

    empresa = colaborador.empresa
    if empresa.pk not in janelas:
        ini, fim = janela_atual(hoje, empresa)
        aberta = not competencia_trancada(empresa.pk, fim.month, fim.year)
        janelas[empresa.pk] = ini, aberta
    ini, aberta = janelas[empresa.pk]
    return aberta and ini <= dia <= hoje


def bloco_a(agora):
    from chamados.juizes import (
        MARCO_DA_PERGUNTA,
        _dia_de_turno_da_pergunta,
        instantes_dos_marcos_para_texto,
        pergunta_viva,
    )
    from chamados.models import PerguntaDisputa
    from escala.servico_jornada import turno_cruza_meia_noite
    from ponto.juiz_batida import _time

    hoje = timezone.localdate(agora)
    janelas = {}
    r = tabela_com(
        "saidas_vivas_na_janela", "sem_pontas_aferiveis", "universo_24h",
        "dia_da_celula_divergente", "texto_D", "texto_D1",
        "texto_com_as_duas_datas", "texto_sem_as_duas_datas",
        "juiz_D", "juiz_D1", "juiz_sem_uma_data_comparavel", "texto_D_e_juiz_D",
    )
    motivos = [motivo for motivo, (_, chave) in MARCO_DA_PERGUNTA.items() if chave == "hf"]
    perguntas = PerguntaDisputa.objects.filter(
        motivo__in=motivos,
        tipo_resposta="hora",
        conversa=False,
        data_evento__range=(hoje - timedelta(days=31), hoje),
    ).select_related(
        "celula", "disputa__colaborador__empresa", "chamado_destino",
    ).prefetch_related("decisoes")

    for p in perguntas.iterator(chunk_size=500):
        dia = _dia_de_turno_da_pergunta(p)
        colab = p.disputa.colaborador
        if not competencia_aberta(colab, dia, hoje, janelas):
            continue
        if not pergunta_viva(p, agora=agora):
            continue

        args = p.pk, colab.pk, dia
        r["saidas_vivas_na_janela"].somar(*args)
        dna = p.celula.dna if p.celula is not None else None
        marcos = (dna or {}).get("marcos") or {}
        hi, hf = _time(marcos.get("hi")), _time(marcos.get("hf"))
        if hi is None or hf is None:
            r["sem_pontas_aferiveis"].somar(*args)
            continue
        if hi != hf or not turno_cruza_meia_noite(hi, hf):
            continue
        r["universo_24h"].somar(*args)
        if p.celula.data != dia:
            r["dia_da_celula_divergente"].somar(*args)
            continue

        dia1 = dia + timedelta(days=1)
        tem_D = dia.strftime("%d/%m/%Y") in p.pergunta
        tem_D1 = dia1.strftime("%d/%m/%Y") in p.pergunta
        classe_texto = {
            (True, False): "texto_D",
            (False, True): "texto_D1",
            (True, True): "texto_com_as_duas_datas",
            (False, False): "texto_sem_as_duas_datas",
        }[tem_D, tem_D1]
        r[classe_texto].somar(*args)

        instantes = instantes_dos_marcos_para_texto(p)
        datas = {i.date() if i is not None else None for i in instantes}
        if datas == {dia}:
            r["juiz_D"].somar(*args)
            if classe_texto == "texto_D":
                r["texto_D_e_juiz_D"].somar(*args)
        elif datas == {dia1}:
            r["juiz_D1"].somar(*args)
        else:
            r["juiz_sem_uma_data_comparavel"].somar(*args)
    return totais(r)


def gestores_ativos():
    from django.contrib.auth.models import User

    from chamados.views import _is_gestor
    from colaboradores.mixins import COMPETENCIAS_VALIDAS, get_perfil
    from colaboradores.models import Colaborador

    perfis = COMPETENCIAS_VALIDAS | {valor for valor, _ in Colaborador.PERFIL_CHOICES}
    for usuario in User.objects.filter(is_active=True).select_related("colaborador"):
        if _is_gestor(usuario):
            perfil = get_perfil(usuario)
            yield usuario, perfil, perfil if perfil in perfis else "outro_perfil"


def bloco_b(_agora):
    from chamados.models import ChamadoColaborador
    from chamados.services.fio import pode_mover_chamado_no_fio
    from chamados.utils import pode_agir_chamado

    estados = dict(ChamadoColaborador.STATUS_CHOICES)
    gestores = list(gestores_ativos())
    chaves = ("universo", "oferecido", "oferecido_e_recusado")
    geral = tabela_com(*chaves)
    por_estado_perfil = defaultdict(lambda: tabela_com(*chaves))
    locais = ChamadoColaborador.objects.filter(ticket_id_glpi__isnull=True).only(
        "ticket_id_glpi", "status_local", "colaborador", "criado_em", "area", "modulo_origem",
    )

    for ch in locais.iterator(chunk_size=1000):
        if not pode_mover_chamado_no_fio(ch):
            continue
        estado = ch.status_local if ch.status_local in estados else "outro_estado"
        dia = timezone.localdate(ch.criado_em)
        for usuario, perfil, rotulo in gestores:
            chaves_do_par = ["universo"]
            if pode_agir_chamado(usuario, ch):
                chaves_do_par.append("oferecido")
                permitido, _ = ch.pode_transicionar("aberto", perfil)
                if not permitido:
                    chaves_do_par.append("oferecido_e_recusado")

            recorte = por_estado_perfil[f"{estado}/{rotulo}"]
            args = ch.pk, ch.colaborador_id, dia, usuario.pk
            for chave in chaves_do_par:
                geral[chave].somar(*args)
                recorte[chave].somar(*args)
    return {
        "gestores_ativos": len(gestores),
        **totais(geral),
        "por_estado_e_perfil": {k: totais(v) for k, v in por_estado_perfil.items()},
    }


def bloco_c(agora):
    from chamados.juizes import dias_do_fato
    from chamados.services.fila_por_causa import particionar
    from chamados.services.fio import alvos_disponiveis_no_fio, pode_decidir_geofence_no_fio
    from chamados.services.painel import qs_na_fila, qs_vivos
    from chamados.services.verbos import particionar_verbos
    from chamados.utils import pode_agir_chamado
    from colaboradores.mixins import tem_perfil

    supervisores = [g for g in gestores_ativos() if tem_perfil(g[0], "supervisao")]
    hoje = timezone.localdate(agora)
    mapa = particionar_verbos(qs_vivos(), agora=agora)["mapa"]
    ids = [pk for pk, verbo in mapa.items() if verbo == "decidir"]
    fila = qs_na_fila(agora=agora).filter(pk__in=ids).order_by().prefetch_related(None)
    fila = fila.select_related("celula")
    chamados = list(fila)
    dias = dias_do_fato(chamados)
    janelas = {}
    corte = tabela_com("decidir_na_fila", "sem_dia_do_fato", "fora_da_janela", "decidir_na_janela")
    ids_na_janela = []

    for ch in chamados:
        dia = dias.get(ch.pk)
        args = ch.pk, ch.colaborador_id, dia
        corte["decidir_na_fila"].somar(*args)
        if dia is None:
            corte["sem_dia_do_fato"].somar(*args)
        elif not competencia_aberta(ch.colaborador, dia, hoje, janelas):
            corte["fora_da_janela"].somar(*args)
        else:
            corte["decidir_na_janela"].somar(*args)
            ids_na_janela.append(ch.pk)

    chaves = (
        "universo", "alvo_ausente", "formulario_decidir_vetado", "sem_ato_nas_guardas",
        "veto_da_porta", "sem_formulario_coberto", "sem_destino_na_matriz", "com_ato_nas_guardas",
    )
    geral = tabela_com(*chaves)
    por_causa_perfil = defaultdict(lambda: tabela_com(*chaves))
    por_colab = defaultdict(list)
    if ids_na_janela:
        gavetas = particionar(base=fila.filter(pk__in=ids_na_janela))["gavetas"]
        for causa, itens in gavetas.items():
            for ch in itens:
                por_colab[ch.colaborador_id].append((causa, ch, dias[ch.pk]))

    # Destinos do seletor em app/templates/chamados/partials/modal_fio.html:707-712.
    destinos = ("em_analise", "resolvido", "fechado")
    for colab_id, itens in por_colab.items():
        consultas = (
            ((dia, ch.pk), {"colab_id": colab_id, "chamado_id": ch.pk}, "decidir")
            for _, ch, dia in itens
        )
        alvos = alvos_disponiveis_no_fio(colab_id, consultas, agora=agora)
        for causa, ch, dia in itens:
            alvo, mover = alvos.get((dia, ch.pk), (None, False))
            geofence = alvo is not None and pode_decidir_geofence_no_fio(alvo)
            for usuario, perfil, rotulo in supervisores:
                chaves_do_par = ["universo"]
                if alvo is None:
                    chaves_do_par.extend(("alvo_ausente", "sem_ato_nas_guardas"))
                elif not pode_agir_chamado(usuario, alvo):
                    chaves_do_par.extend(("veto_da_porta", "sem_ato_nas_guardas"))
                    if mover:
                        chaves_do_par.append("formulario_decidir_vetado")
                elif geofence or (mover and any(alvo.pode_transicionar(d, perfil)[0] for d in destinos)):
                    chaves_do_par.append("com_ato_nas_guardas")
                else:
                    chaves_do_par.append("sem_ato_nas_guardas")
                    chaves_do_par.append("sem_destino_na_matriz" if mover else "sem_formulario_coberto")

                recorte = por_causa_perfil[f"{causa}/{rotulo}"]
                args = ch.pk, colab_id, dia, usuario.pk
                for chave in chaves_do_par:
                    geral[chave].somar(*args)
                    recorte[chave].somar(*args)
    return {
        "supervisores_ativos_com_acesso_a_central": len(supervisores),
        **totais(corte),
        **totais(geral),
        "por_causa_e_perfil": {k: totais(v) for k, v in por_causa_perfil.items()},
    }


class DescartarSaida:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def ler_no_schema(schema, funcao, canal):
    logging.disable(logging.CRITICAL)
    saida = DescartarSaida()
    with canal, redirect_stdout(saida), redirect_stderr(saida):
        try:
            with schema_context(schema), transaction.atomic(durable=True):
                with connection.cursor() as cursor:
                    cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                    cursor.execute("SET LOCAL statement_timeout = '110s'")
                resultado = funcao(timezone.now())
        except Exception as exc:
            resultado = {"erro": type(exc).__name__}
        canal.send(resultado)


def rodar(schema, funcao):
    leitura, escrita = PROCESSOS.Pipe(duplex=False)
    with leitura, escrita:
        processo = PROCESSOS.Process(target=ler_no_schema, args=(schema, funcao, escrita))
        try:
            processo.start()
            escrita.close()
            if leitura.poll(LIMITE_S):
                return leitura.recv()
            return {"erro": "TempoLimite", "limite_s": LIMITE_S}
        except Exception as exc:
            return {"erro": type(exc).__name__}
        finally:
            if processo.pid is not None:
                if processo.is_alive():
                    processo.kill()
                processo.join()
                processo.close()


def listar_tenants(_agora):
    return list(get_tenant_model().objects.exclude(
        schema_name=get_public_schema_name(),
    ).order_by("pk").values_list("pk", "schema_name"))


def main():
    connection.close()
    tenants = rodar(get_public_schema_name(), listar_tenants)
    if isinstance(tenants, dict):
        print(json.dumps({"envelope": tenants}, ensure_ascii=False), flush=True)
        return
    for tenant_pk, schema in tenants:
        blocos = {"A": bloco_a, "B": bloco_b, "C": bloco_c}
        relatorio = {chave: rodar(schema, funcao) for chave, funcao in blocos.items()}
        print(json.dumps({"tenant": tenant_pk, **relatorio}, ensure_ascii=False), flush=True)


main()
```

### A — Saída de turno de 24 h

- **O número.** `texto_D / universo_24h` mede perguntas vivas que cobram a saída, com pontas iguais no DNA e o dia da entrada presente no texto gravado, sem D+1 nesse texto. `texto_D_e_juiz_D` conta quantas dessas perguntas também recebem D do juiz atual. O recorte vai do início da competência corrente e destrancada da empresa até hoje, inclusive. O denominador inclui as divergências entre o dia da célula e o da pergunta, que saem em contador próprio. A unidade é a pergunta. Pessoas e dias do turno são deduplicados. [BACKLOG.md:2605](app/docs/BACKLOG.md#L2605) · [juizes.py:351, 971, 1031, 1110](app/chamados/juizes.py#L1110) · [janelas.py:22, 72](app/ponto/janelas.py#L72) · [fechamento.py:1779](app/ponto/services/fechamento.py#L1779)
- **Alcance e código existente.** Total de pessoas escaladas em 24 h sem pergunta viva, texto efetivamente lido no app e efeitos da validação em produção [nao verificado]. `turno_cruza_meia_noite` já reconhece pontas iguais e `fim_turno` usa marcos encadeados. Para datar o texto, o nascimento ainda usa `instantes_dos_marcos_para_texto`, que chega a `montar_lampadas` pela ponta nominal. Esse caminho mantém a saída de 24 h em D, comportamento fixado pelo teste. [servico_jornada.py:69–111](app/escala/servico_jornada.py#L69) · [models.py:3558](app/chamados/models.py#L3558) · [juiz_batida.py:125](app/ponto/juiz_batida.py#L125) · [gerar_celulas.py:63–69](app/ponto/management/commands/gerar_celulas.py#L63) · [test_lampadas_turno_de_24h.py:39](app/escala/tests/test_lampadas_turno_de_24h.py#L39)
- **Campos e chamadas.** `PerguntaDisputa` declara `celula`, `disputa`, `motivo`, `pergunta`, `data_evento`, `conversa`, `tipo_resposta` e `chamado_destino`. `decisoes` é a relação reversa usada pela leitura composta. A pessoa vem de `disputa.colaborador`, a empresa de `Colaborador.empresa`, e `CelulaDia` fornece `data` e `dna`. A sonda passa os marcos `hi` e `hf` a `_time(s)`, no mesmo formato consumido pelo juiz da ponta. [chamados/models.py:2931–2963, 4156, 4705, 5003](app/chamados/models.py#L2931) · [chamados/models.py:1910](app/chamados/models.py#L1910) · [colaboradores/models.py:321](app/colaboradores/models.py#L321) · [escala/models.py:1824–1839](app/escala/models.py#L1824) · [gerar_celulas.py:88–109](app/ponto/management/commands/gerar_celulas.py#L88) · [juiz_batida.py:84](app/ponto/juiz_batida.py#L84)

### B — “Reabrir” oferecido a quem recebe recusa

- **O número.** `oferecido_e_recusado / oferecido` mede pares chamado–gestor para os quais o detalhe local oferece `aberto` e a matriz recusa a transição. `universo` conta os pares antes do filtro de área, sobre todo o acervo local com formulário de mudança de estado e todos os gestores ativos. A quebra é por estado e perfil efetivo. Dias são datas locais de criação do chamado. A condição de formulário do fio equivale à do detalhe dentro do recorte `ticket_id_glpi IS NULL`. [BACKLOG.md:2708](app/docs/BACKLOG.md#L2708) · [BACKLOG.md:2826](app/docs/BACKLOG.md#L2826) · [views.py:356–369](app/chamados/views.py#L356) · [detalhe_local.html:370–395](app/templates/chamados/detalhe_local.html#L370) · [fio.py:400](app/chamados/services/fio.py#L400) · [models.py:132](app/chamados/models.py#L132)
- **Alcance e código existente.** Cliques, recusas recebidas e respostas gravadas em produção [nao verificado]. O detalhe local oferece `aberto` quando o gestor passa pelo filtro de área. A matriz já veta `resolvido → aberto` ao perfil comum. O fluxo pode gravar a resposta antes da recusa. O seletor do modal do fio já omite `aberto`. [acoes_chamado.py:292–334](app/chamados/services/acoes_chamado.py#L292) · [acoes_chamado.py:421–422](app/chamados/services/acoes_chamado.py#L421) · [motor.py:98–106](app/chamados/catalogo/motor.py#L98) · [motor.py:139–156](app/chamados/catalogo/motor.py#L139) · [modal_fio.html:707–712](app/templates/chamados/partials/modal_fio.html#L707)
- **Campos e chamadas.** `ChamadoColaborador` fornece `STATUS_CHOICES`, `colaborador`, `ticket_id_glpi`, `area`, `modulo_origem`, `status_local` e `criado_em`. A sonda usa `_is_gestor(user)`, `get_perfil(user)`, `pode_agir_chamado(user, chamado)` e `pode_transicionar(novo_status, perfil=None)`, que devolve `(permitido, motivo)`. `User.is_active` tem uso na cópia e `User.colaborador` é a relação reversa declarada no cadastro. [models.py:40–80](app/chamados/models.py#L40) · [models.py:132–145](app/chamados/models.py#L132) · [views.py:37–40](app/chamados/views.py#L37) · [utils.py:32–72](app/chamados/utils.py#L32) · [mixins.py:54, 154–179](app/colaboradores/mixins.py#L154) · [core/views.py:726](app/core/views.py#L726) · [colaboradores/models.py:284, 351](app/colaboradores/models.py#L351) · [tenants/bootstrap.py:6](app/tenants/bootstrap.py#L6)

### C — HJ-073, “Decidir” sem ato para a supervisão

- **O número.** `formulario_decidir_vetado / universo` mede a divergência direta entre o formulário indicado por `alvos_disponiveis_no_fio` e a permissão da porta. O universo é cada par entre um chamado da pílula **Decidir**, com dia do fato na competência corrente destrancada até hoje, e uma conta ativa com acesso de gestor à Central e `tem_perfil(user, "supervisao")`. `decidir_na_fila` dá o total de chamados antes do corte. `sem_dia_do_fato` explicita a perda de cobertura. `sem_ato_nas_guardas` inclui também alvo ausente e casos em que as guardas consultadas para mover ou decidir geofence não deixam ato. A quebra usa a causa da fila e o perfil efetivo. [BACKLOG.md:3423](app/docs/BACKLOG.md#L3423) · [painel.py:135–190](app/chamados/services/painel.py#L135) · [painel.py:227–230, 316–323](app/chamados/services/painel.py#L316) · [views.py:720–739](app/chamados/views.py#L720) · [mixins.py:76–82, 184–196](app/colaboradores/mixins.py#L184) · [fio.py:389–445](app/chamados/services/fio.py#L389)
- **Alcance e código existente.** Resultado do POST, guardas adicionais de encerramento, atos específicos de outros formulários e cliques em produção [nao verificado]. O formulário de mover no modal e seu POST já aplicam `pode_agir_chamado`. A tarefa por data já cruza formulário e permissão antes de publicar o botão. A linha **Decidir** da Central ainda abre o fio pelo chamado, enquanto o ramo `decidir` de `alvos_disponiveis_no_fio` só devolve a disponibilidade estrutural. [modal_fio.html:586–694](app/templates/chamados/partials/modal_fio.html#L586) · [fio.py:979–995](app/chamados/services/fio.py#L979) · [models.py:148–212](app/chamados/models.py#L148) · [tarefa_do_dia.py:1034–1058](app/chamados/services/tarefa_do_dia.py#L1034) · [_lista_resumo.html:59–72](app/templates/chamados/partials/_lista_resumo.html#L59) · [fio.py:435–445](app/chamados/services/fio.py#L435)


[truncado em 20000 de 22116 caracteres]

## 17/12 09:44 · sessao e49bd6c948ec · PREVISTO-ZERADO-SEM-GUARDA · leitura · origem=Code

RESUMO: redesenhar | bloqueios confirmados 2 | proximo: fechar o desenho D e provar as duas ordens pelas portas reais | onde: app/docs/BACKLOG.md:1530

Os dois bloqueios são regressões da c11, confirmadas por leitura. Voltar a frota à main resolve o primeiro na ordem do laudo. Para resolver o segundo, o agrupamento e a invalidação precisam usar o mesmo corte. Essas duas correções ainda deixam escritas genéricas depois de o TXT confirmar, inclusive pelas portas administrativas. O PRONTO exige exclusividade da REGEN no mensal guardado. Execução concorrente, suíte e identidade do commit inteiro [nao verificado]. `app/ponto/portas/celula.py:127` `app/ponto/services/fechamento.py:1607` `app/ponto/services/fechamento.py:1755` `app/ponto/services/fechamento.py:2031` `app/docs/BACKLOG.md:1530`

## 1. Os dois bloqueios contra a main

| Ordem | c11 | Main, lado anterior do diff | Veredito |
|---|---|---|---|
| **B1.** A frota acumula dias com A livre. O TXT de A confirma antes da consulta. B já tem TXT vigente. O juiz responde **A guardada**, e a transferência para B confirma antes do `UPDATE`. | A frota delega. O invalidador exclui apenas a linha **se ela ainda estiver em A**. A linha agora em B passa pelo filtro, perde `derivado_em` e ganha novo `atualizado_em`. `app/ponto/portas/celula.py:127` `app/ponto/portas/celula.py:134` `app/ponto/services/fechamento.py:2031` `app/ponto/services/fechamento.py:2039` | O pré-veto recebe **A guardada** e encerra a passagem antes da delegação. Os três carimbos ficam intactos. Main `app/ponto/portas/celula.py:127` e `:128`, lado anterior de `x_3_diff_c11.patch:23`. | **Regressão.** O teste mais próximo transfere para B livre, com o mesmo corte, e usa `QuerySet.update()` na segunda conexão. A porta real é a transferência de posto. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:312` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:319` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:375` `app/colaboradores/views.py:1478` |
| **B2.** A e B livres. A, corte 21, agrupa `22/09` e `15/10` em outubro. A transferência para B, corte 25, confirma **depois do agrupamento e antes da delegação**. | A frota retém só `22/09`. A releitura em B manda esse dia para setembro. Outubro fica carimbado, embora `15/10` ainda caia em outubro em B. `app/ponto/portas/celula.py:130` `app/ponto/services/fechamento.py:2013` `app/ponto/services/dia_pago.py:748` `app/ponto/janelas.py:36` | Com a empresa A já carregada na instância, a frota e o adaptador usam seu corte. O representante continua em outubro e a escrita por colaborador e competência invalida outubro. Main `app/ponto/portas/celula.py:124` e `:129`, `app/ponto/services/fechamento.py:1998` e `:2007`, lados anteriores do diff. O adaptador lê a empresa da instância em `app/ponto/services/fechamento.py:1923`. | **Regressão.** O teste c11 troca a empresa antes do agrupamento. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:137` |

A perda da **c10** é outra ordem. Com A e B livres e cortes iguais, a transferência confirma entre a seleção e a escrita. Exigir `empresa=A` no `UPDATE` perde a linha que a main alcançava por colaborador e competência. A c11 remove essa exigência positiva e seus testes cobrem a transferência durante o juiz e fora da chave. Isso explica por que restaurar o filtro positivo troca um bloqueio por outro. `x_2_laudo_c10.md:5` `app/ponto/services/fechamento.py:1960` `app/ponto/services/fechamento.py:2026` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:346` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:356`

## 2. O PRONTO e o que o diff entrega

> “pronto = escritor de FechamentoMensal em comp guardada so pela porta REGEN (RED + mutante), hash da 09 estavel diante de edicao de vinculo” — `app/docs/BACKLOG.md:1530`

A chave cadastrada delimita onde a guarda pode agir. Dentro dela, o juiz existente decide pela tripla empresa, mês e ano. O último TXT revogado sem substituta libera a tripla. Fora do cadastro, vale a L-113. O veto pelo par mês/ano de todo o cadastro, proposto no brief inicial, também bloquearia a parte livre que o código distingue. `app/docs/LEIS.md:160` `app/docs/LEIS.md:161` `app/ponto/services/fechamento.py:39` `app/ponto/services/fechamento.py:1867` `app/folha/export.py:668` `app/folha/export.py:700`

| Função alterada | Se voltar ao texto da main |
|---|---|
| `invalidar_previsto` | **Cai.** O `post_save` volta a zerar o previsto e avançar o toque na 09 guardada. A guarda é exigida. A pré-seleção, a montagem do `Q` e a exclusão por empresa são escolhas de implementação da c11. `app/escala/signals.py:137` `app/ponto/services/fechamento.py:1954` `app/ponto/services/fechamento.py:1975` `x_3_diff_c11.patch:70` |
| `invalidar_fechamento` | **Cai.** As chamadas diretas voltam a zerar o derivado e tocar o mensal guardado. A guarda do escritor é exigida. Recalcular o corte pela FK relida e continuar após a falha de uma competência são mudanças adicionais. `app/ponto/services/ausencia.py:233` `app/ponto/services/justificativa.py:242` `app/ponto/services/fechamento.py:2013` `app/ponto/services/fechamento.py:2041` `x_3_diff_c11.patch:103` |
| `invalidar_mensal_da_frota` | **O PRONTO não exige o diff desta função.** O corpo da main pode ser usado com cadastro estabilizado na borda e guarda no escritor. A c11 adiciona releitura, altera o agrupamento efetivo e retira o pré-veto. Reverter só este corpo deixa B2 se a delegação recalcular pelo corte de B. `app/ponto/portas/celula.py:115` `app/ponto/portas/celula.py:127` `app/ponto/services/fechamento.py:2013` `x_3_diff_c11.patch:23` |
| `aprovar` | **A c11 já fica aquém do PRONTO aqui.** Voltar ao `save()` inteiro também permite regravar carimbos e valores de uma instância antiga. `update_fields` corrige essa regravação, mas a função ainda altera aprovação e toque em linha guardada. O requisito é o veto sob a guarda. `app/ponto/services/fechamento.py:1602` `app/ponto/models.py:483` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:213` `x_3_diff_c11.patch:56` |
| `_ec_invalida_previsto` | **Não cai pelo retorno do docstring.** A chamada e o tratamento de erro são os mesmos. A documentação deve descrever a regra que pousar. `app/escala/signals.py:138` `app/escala/signals.py:147` `x_3_diff_c11.patch:5` |
| Teste da falta movida e `EventoDoMensalTest.setUp` | **Não alteram a regra de produção.** O primeiro prova que a competência do meio fica intacta e corrige as mensagens. O segundo acomoda o `.filter().first()` novo da frota. Voltar todo o arquivo de testes novo à main, que não o tem, deixa o PRONTO sem o RED e os mutantes exigidos. `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:61` `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:403` `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:56` `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:71` `app/docs/BACKLOG.md:1530` |

## 3. Desenhos e tamanho

`+/-` conta linhas de produção adicionadas e retiradas contra a main no corpo indicado. Os números das variantes pequenas se referem à substituição descrita. O tamanho de um patch integrado ainda é [nao verificado]. O diff fornecido tem frota `+9/-4`, previsto `+20/-5`, derivado `+33/-17` e aprovação `+2/-2`. `x_3_diff_c11.patch:23` `x_3_diff_c11.patch:56` `x_3_diff_c11.patch:70` `x_3_diff_c11.patch:103`

| Frota e releitura no derivado | B1, B2 e perda c10 | Delta contra a main |
|---|---|---|
| **Frota e derivado da main.** | B1 preserva. B2 invalida outubro. Livre → livre com cortes iguais alcança a linha. A chamada direta ainda escreve em guardada. `x_3_diff_c11.patch:23` `x_3_diff_c11.patch:124` | `0/0` nos dois corpos. |
| **Frota da main, derivado c11 inteiro.** | B1 preserva pelo pré-veto. B2 ainda perde outubro pela releitura na delegação. A perda c10 não volta. `x_3_diff_c11.patch:23` `app/ponto/services/fechamento.py:2013` `app/ponto/services/fechamento.py:2026` | Frota `0/0`, derivado `+33/-17`. |
| **Frota c11, derivado c11 sem releitura.** Remover o import de `Colaborador` e o `get` dá ao corte e ao juiz a instância recebida. | B1 ainda escreve em B, pois exclui A. B2 preserva o agrupamento de A e invalida outubro. A perda por filtro positivo da c10 não volta, mas uma instância antiga pode levar a consulta de guarda para a empresa errada já na entrada. `app/ponto/portas/celula.py:127` `app/ponto/services/fechamento.py:2013` `app/ponto/services/fechamento.py:2031` | Frota `+9/-4`, derivado `+31/-17`. |
| **Frota da main, corte da instância, releitura da FK só para K6.** Conservar o filtro de escrita da c11. | B1 preserva o pré-veto. B2 invalida outubro. Livre → livre com cortes iguais invalida. Ainda sobram TXT e transferência depois da consulta direta. `x_3_diff_c11.patch:23` `app/ponto/services/fechamento.py:1923` `app/ponto/services/fechamento.py:2013` `app/ponto/services/fechamento.py:2034` | Frota `0/0`. No derivado, substituir o `get` por leitura de `empresa_id` e usar esse ID nos dois predicados mantém `+33/-17`. |
| **Frota relê e mantém o pré-veto**, com derivado c11. | B1 preserva. B2 ainda perde outubro nas duas leituras. A perda c10 não volta. Acrescenta uma leitura e conserva a consulta da frota. `x_3_diff_c11.patch:23` `app/ponto/portas/celula.py:127` `app/ponto/services/fechamento.py:2013` | Frota `+6/0` se acrescentar só o import e o bloco de cinco linhas. Derivado `+33/-17`. |
| **Delegar cada dia**, com derivado c11. | B1 ainda escreve em B. Em B2, se a transferência confirma antes da primeira delegação, B recebe ambos os dias e invalida setembro e outubro. Transferir entre delegações ainda mistura cortes. A perda c10 não volta. O trabalho passa de uma chamada por competência para uma por dia distinto. `app/ponto/portas/celula.py:130` `app/ponto/services/fechamento.py:2013` `x_3_diff_c11.patch:23` | Trocar as seis linhas de agrupamento e pré-veto por duas de iteração, e ajustar o import, dá frota `+3/-7`. Derivado `+33/-17`. |
| **Uma decisão de corte por frota.** Passar as competências explícitas ao escritor, ou entregar o conjunto de dias a Ponto para agrupar uma vez. | Fecha B2 e limita a escrita aos dias tocados. Sem trava, B1 continua aberto se a guarda observada é de A e a escrita alcança B. O pré-veto da main fecha a ordem específica de B1. Reintroduzir o filtro positivo para proteger B traz de volta a perda c10. `app/ponto/portas/celula.py:130` `app/ponto/services/fechamento.py:2026` `x_2_laudo_c10.md:5` | Altera a delegação e a entrada do escritor. Linhas do patch [nao verificado]. |
| **Veto estático pelo cadastro**, com frota e corte da main. | Preserva B1 e invalida outubro em B2. Em setembro livre → livre, conserva o carimbo que a main derrubava. O preço é estender a guarda à empresa livre, inclusive após revogação. `app/ponto/services/fechamento.py:39` `app/ponto/services/fechamento.py:1867` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:152` | Frota `0/0`. No derivado, a variante mínima insere duas linhas de veto antes da escrita. No previsto, ainda exige excluir todas as chaves cadastradas. |
| **D. Empresa antes dos donos, K6 sob trava e um corte por ato.** | B1 preserva com A ou B na frente. Em B2, se a frota ganha, usa A e vence outubro. Se a transferência ganha, usa B e vence setembro e outubro. Livre → livre com cortes iguais invalida na mesma chamada. `app/folha/export.py:599` `app/ponto/services/fechamento.py:1084` `app/ponto/services/fechamento.py:1105` `app/ponto/janelas.py:72` | Corpo da frota da main `0/0` é possível. Muda as bordas, os escritores e a transferência. Linhas de implementação [nao verificado]. |

Travar **só o Mensal**, desenho E do anexo, resolve as duas ordens entre TXT e invalidador quando ambos disputam a mesma linha existente e o K6 é consultado em novo comando após a espera. B1 ainda precisa estabilizar a empresa, B2 ainda precisa de um corte e o nascimento do mensal escapa à seleção dos PKs existentes. Adotar E nas duas portas de TXT também amplia a disputa por mensais que hoje escapam do carimbo do POST. Linhas de implementação [nao verificado]. `app/ponto/services/fechamento.py:1165` `app/ponto/models.py:409` `app/folha/views.py:215` `app/folha/management/commands/regerar_txt_dominio.py:64` `app/colaboradores/views.py:1501`

## 4. Escolha e ordem que sobra

**Nenhuma combinação local cumpre o PRONTO.** A menor combinação da tabela que corrige B1, B2 e a perda c10 é frota da main com corte da instância e FK relida só para o juiz. Ainda sobra **juiz responde livre → TXT confirma → invalidador escreve**. Também sobra **juiz consulta A livre → transferência confirma para B guardada → escrita direta**. A main já permitia ambas nas chamadas diretas. Ponto/Folha é dono da primeira, e Ponto/Folha com Estrutura é dono da segunda. A exclusividade escrita impede dar essas ordens por resolvidas. `app/ponto/services/fechamento.py:1970` `app/ponto/services/fechamento.py:1996` `app/ponto/services/fechamento.py:2031` `app/colaboradores/views.py:1501` `app/docs/BACKLOG.md:1530`

**Escolho D com a frota de volta ao corpo da main e o cadastro estabilizado na borda.** O desenho fecha as três ordens analisadas e a corrida direta pelo mesmo protocolo de entrega. A espera adicional por Empresa, inclusive atrás de TXT de outra competência, é uma diferença concreta contra a main. A ausência de ciclos novos e o custo dessa espera ficam [nao verificado]. O rito da obra exige levar o desenho ao Code antes de outro construtor. `app/folha/export.py:599` `app/folha/export.py:653` `app/folha/views.py:135` `app/escala/views_plano_folgas.py:115` `CLAUDE.md:162` `CLAUDE.md:212`

## 5. Brief fechado

### CENSO FECHADO

| Superfície | Escritores e leitores |
|---|---|
| **`previsto_em`** | Escrevem o recálculo nos dois ramos, `invalidar_previsto`, a REGEN nominal e a restauração quando o campo é pedido. Leem a pré-seleção do invalidador, prontidão, lista, simulador e conferência da REGEN. `app/ponto/services/fechamento.py:1332` `app/ponto/services/fechamento.py:1370` `app/ponto/services/fechamento.py:1414` `app/ponto/services/fechamento.py:1642` `app/ponto/services/fechamento.py:1672` `app/ponto/services/fechamento.py:1960` `app/ponto/services/fechamento.py:1975` `app/folha/export.py:1176` `app/ponto/services/fechamento_lista.py:89` `app/folha/management/commands/simular_folha.py:87` `app/ponto/portas/regen_exportada.py:158` |
| **`derivado_em`** | Escrevem o recálculo, `invalidar_fechamento` e a restauração, que o zera por padrão. Leem a seleção do invalidador, a lista e o contador das vencidas e o teto da ausência sem fim. `app/ponto/services/fechamento.py:1369` `app/ponto/services/fechamento.py:1415` `app/ponto/services/fechamento.py:1685` `app/ponto/services/fechamento.py:2027` `app/ponto/services/fechamento.py:2039` `app/ponto/services/fechamento.py:2080` `app/ponto/services/fechamento.py:2105` `app/ponto/management/commands/projecoes_vencidas.py:64` `app/ponto/services/ausencia.py:185` |
| **`atualizado_em` e prova do gravado** | Escrevem criação e `save()` via `auto_now`, recálculo explícito, aprovação individual, REGEN, restauração, reabertura do período e os dois invalidadores. Leem o frescor do retrato e a REGEN. A foto E4B e o snapshot da REGEN leem os três. O hash do lavrador inclui previsto, derivado e `status` e exclui o toque. Os hashes de valores da REGEN e de `carimbo_gravado` excluem os três carimbos. `app/ponto/models.py:483` `app/ponto/services/fechamento.py:1171` `app/ponto/services/fechamento.py:1370` `app/ponto/services/fechamento.py:1387` `app/ponto/services/fechamento.py:1607` `app/ponto/services/fechamento.py:1642` `app/ponto/services/fechamento.py:1696` `app/ponto/services/fechamento.py:1758` `app/ponto/services/fechamento.py:1975` `app/ponto/services/fechamento.py:2039` `app/folha/retrato_folha.py:1425` `app/chamados/services/foto_e4b.py:258` `app/chamados/services/foto_e4b.py:301` `app/ponto/portas/regen_exportada.py:37` `app/ponto/portas/regen_exportada.py:173` `app/ponto/management/commands/lavrar_dias_pagos.py:68` `app/ponto/management/commands/carimbo_gravado.py:29` |
| **Outras escritas do mensal** | Aprovação em lote e reaberturas individual e em lote escrevem estado e metadados. O POST de TXT também chama aprovação em lote. A restauração genérica já veta a chave cadastrada. A exclusão explícita está na porta de ensaio. `app/ponto/services/fechamento.py:1590` `app/ponto/services/fechamento.py:1611` `app/ponto/services/fechamento.py:1675` `app/ponto/services/fechamento.py:2146` `app/folha/views.py:215` |
| **Vigência, empresa e corte** | POST e `--aplicar` registram o TXT sob Empresa. O comando também revoga. K6 lê o último pela ordem `(gerado_em, pk)` e consulta a revogação. Recálculo, invalidadores, REGEN e Plano consomem a guarda. A célula tem sua decisão própria por K9. A FK muda pela edição do colaborador e pela transferência de posto. O formulário de Empresa escreve o corte pela porta de estrutura. `app/folha/views.py:135` `app/folha/views.py:266` `app/folha/management/commands/regerar_txt_dominio.py:64` `app/folha/management/commands/regerar_txt_dominio.py:123` `app/folha/models.py:143` `app/folha/models.py:203` `app/folha/export.py:700` `app/ponto/services/fechamento.py:766` `app/ponto/services/fechamento.py:1084` `app/ponto/services/fechamento.py:1867` `app/ponto/portas/regen_exportada.py:146` `app/escala/folgas.py:830` `app/core/juizes.py:362` `app/colaboradores/views.py:1419` `app/colaboradores/views.py:1503` `app/colaboradores/views.py:564` |

**Chamadas de produção a cobrir.** Um sítio para previsto, cinco para derivado, contando a delegação da frota, e três entradas da frota. A sonda é leitura. O censo dos atos inclui os oito produtores de vínculo do desenho c10, justificativas e Resolver, wizard e limbo, callback, ausências e atos compostos, férias e as seis entradas administrativas. A trava entra antes do primeiro dono nessas bordas, inclusive nos lotes. `app/escala/signals.py:147` `app/ponto/services/ausencia.py:233` `app/ponto/services/justificativa.py:242` `app/ponto/services/justificativa.py:571` `app/ponto/views.py:1884` `app/ponto/portas/celula.py:134` `app/ponto/portas/celula.py:607` `app/escala/services/cadastro_tipo.py:353` `app/escala/services/cadastro_tipo.py:370` `app/scripts/medir_custo_frota_razao.py:55` `x_4_desenho_c10.md:11`

### DECISÕES

1. **Ordem na borda do ato.** Usar `folha/export.py::travar_entrega` e a conferência de precedência existente. Nas bordas do censo, adquirir Empresas por PK, depois Colaboradores por PK, depois os demais donos. Confirmar o conjunto, a FK e o corte antes da primeira escrita. Mudança durante a aquisição manda refazer a partir da borda. Tanto `editar_colaborador` quanto `transferir_posto` entram na ordem com origem e destino, usando a porta de `Colaborador`. O corte é lido depois da trava de Empresa. `app/folha/export.py:599` `app/folha/export.py:653` `app/escala/views_plano_folgas.py:115` `app/colaboradores/views.py:1419` `app/colaboradores/views.py:1501` `app/colaboradores/services/colaborador.py:152` `app/colaboradores/services/estrutura.py:18`
2. **Escritores de Ponto.** `invalidar_previsto` decide pelas candidatas de todas as chaves cadastradas. `invalidar_fechamento` usa a empresa e o corte estabilizados na borda para decidir o recorte e consultar K6. Repor o corpo da main de `invalidar_mensal_da_frota` e passar o cadastro conferido pelos dois produtores do wizard e pelo callback, que é um ato novo. Preservar sonda, buracos entre dias e savepoints. Fica o contrato de erro do derivado da main, com aviso e encerramento do laço na primeira falha. A continuação introduzida pela c11 sai deste escopo. `app/ponto/services/fechamento.py:1923` `app/ponto/services/fechamento.py:1954` `app/ponto/services/fechamento.py:2006` `app/ponto/portas/celula.py:115` `app/ponto/portas/celula.py:602` `app/escala/services/cadastro_tipo.py:353` `x_3_diff_c11.patch:124`
3. **Alcance e nascimento.** Com chave cadastrada alcançável, tomar a trava antes de depender da presença de um mensal. O previsto percorre com

[truncado em 20000 de 27572 caracteres]

_3695 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
