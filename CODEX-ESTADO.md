# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 21:02** · publicado em **22/12/2026 21:01** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 21:02 · sessao bfc9153da431 · GESTAO-DE-CAMPO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: devolver ao construtor e repetir os selos | onde: app/core/views_quadro.py:16

**GESTAO-DE-CAMPO — laudo do verificador**

Examinei o x_1 fornecido e os produtores existentes na cópia. A confirmação independente do hash e do diff contra a base ficou [nao verificado], pois a cópia não contém metadados Git acessíveis.

## 1. Endereço oculto

A condição é compartilhada entre o endereço e o quadro de Chamados. A inversão da ordem em relação ao brief preserva o resultado booleano. (`app/core/views_gestao_campo.py:9-19`, `app/chamados/views.py:681`)

| Usuário autenticado | Permissão efetiva | Carimbo | GET |
|---|---|---|---|
| Comum | Sim | Sessão do app | 200 |
| Comum | Sim | Cookie reconhecido | 200 |
| Comum | Sim | Ausente, mesmo com `?app=1` | 404 |
| Comum | Não | Qualquer | 404 |
| Superusuário | Implícita | Reconhecido | 200 |
| Superusuário | Implícita | Ausente | 404 |
| Anônimo | Nenhuma | Qualquer | 404 |

Fonte da tabela — `app/colaboradores/mixins.py:322-331`, `app/core/utils.py:45-74`, `app/core/views_gestao_campo.py:9-19`.

O user agent é indiferente para essa rota, pois `/webview/` está entre os prefixos isentos do gate de plataforma. Isso inclui Android, iOS, computador e UA vazio. (`app/core/middleware.py:247-255`)

**BLOQUEIA 1 — procedência do carimbo.** O leitor aceita o cookie `hasner_app` com qualquer plataforma reconhecida (`app`, `apk`, `ios`), independentemente da origem do cookie. Aceita também sessão com `via_app` verdadeiro, inclusive com plataforma vazia. O cookie é deliberadamente não assinado. Assim, um navegador autenticado e autorizado que apresente um cookie reconhecido entra sem necessariamente ter passado pelo portão. Existe uma divergência entre a exigência literal do aval e a garantia oferecida pela autoridade que ele nomeia. (`app/core/utils.py:25`, `app/core/utils.py:45-65`, `app/core/views.py:1260-1268`)

**BLOQUEIA 2 — descoberta do endereço antes da view.** Existem dois caminhos decorrentes dos middlewares instalados:

- A variante sem barra final pode receber o redirecionamento de normalização do `CommonMiddleware`, revelando que existe uma rota registrada.
- Um POST sem CSRF pode receber 403 antes da condição de acesso, enquanto uma rota inexistente recebe 404.

Os produtores são `app/config/settings/base.py:54-61`, `app/core/urls.py:23` e `app/core/views.py:1220-1230`. O comportamento HTTP decorre desses middlewares do Django. A reprodução das respostas completas ficou [nao verificado].

Demais superfícies:

- A recusa dentro da view levanta `Http404`, sem redirecionamento explícito ou cabeçalho próprio. (`app/core/views_gestao_campo.py:13-19`)
- O middleware geral aplica cabeçalhos de log e de cache também a outras respostas. (`app/core/middleware.py:107-123`, `app/core/middleware.py:202-215`)
- A busca possui catálogo fechado de objetos, sem essa tela. (`app/core/busca.py:203-213`)
- O service worker possui cache de navegação específico para outros caminhos. O manifest inicia em `/`. (`app/static/sw.js:33-84`, `app/static/manifest.json:5`)
- O único link encontrado para o endereço está no quadro condicionado. (`app/templates/chamados/meu_atendimento.html:50`, `app/templates/chamados/partials/_quadro_supervisao.html:4`)
- O access log registra caminho, status e duração. Sua exposição pública, a igualdade integral dos corpos de 404 e a possibilidade de distinguir a rota pelo tempo de resposta ficaram [nao verificado]. (`app/gunicorn.conf.py:48-49`, `app/gunicorn.conf.py:97-103`)

## 2. Habilitação e escritores

| Autoridade | Escritor | Leitor |
|---|---|---|
| Carimbo de plataforma | `app/core/views.py:1251-1268` | `app/core/utils.py:45-65` |
| Permission | `app/colaboradores/migrations/0058_acao_gestao_campo.py:5-10` | `app/colaboradores/mixins.py:322-331` |
| Atribuição aos setores | `app/core/views_quadro.py:16-45` | `app/colaboradores/mixins.py:331` |

A emissão do token nasce na API autenticada e o portão consome o token por atualização condicionada a uso único e validade temporal. (`app/api/views.py:2985-3014`, `app/core/views.py:1232-1255`)

O superusuário passa pelo desenho existente do RBAC. Um usuário de painel com papel de setor depende de possuir efetivamente a ação. O colaborador comum também pode recebê-la individualmente, sem precisar tornar-se staff. O login administrativo em dispositivo móvel possui guardas anteriores à chegada à rota. (`app/colaboradores/mixins.py:322-331`, `app/api/login_helpers.py:146-165`)

**BLOQUEIA 3 — a ação individual entra no quadro geral de setores.**

O produtor real está fora do diff:

1. A API enumera todas as permissões `rbac_` de colaboradores. (`app/core/views_quadro.py:16-20`)
2. O drawer coloca ações ausentes de `FAMILIAS_ACOES` na categoria **Outros** e cria checkboxes por setor. (`app/templates/core/config/usuarios_ad.html:341-369`)
3. O POST aceita qualquer ação desse catálogo e a concede ao grupo escolhido. (`app/core/views_quadro.py:21-45`)

Portanto, a migration abre uma interface de concessão coletiva para a ação destinada, nesta fase, à habilitação individual do col677. O fato de a ação estar ausente de `FAMILIAS_ACOES` é insuficiente. (`app/core/views_usuarios.py:127-135`)

A semeadura automática está correta quanto ao aval. A ação não integra `SEMEIA_PADRAO`, e a criação de setor consome essa fonte. (`app/colaboradores/mixins.py:354-398`, `app/colaboradores/signals.py:23-30`)

A concessão exclusivamente ao col677 em produção e sua linha no RELATO ficam [nao verificado].

## 3. Chamados sem o quadro

A alteração do template mantém a mesma linha e a mesma quebra após `</div>`. Quando a condição é falsa, o bloco acrescentado produz zero caracteres. Isso preserva estaticamente o HTML anterior nas duas cascas. (`app/templates/chamados/meu_atendimento.html:50`, `app/core/context_processors.py:194-210`)

A busca na cópia encontrou um único renderizador de produção desse template. O ramo sem vínculo retorna antes do render. Os demais usos diretos encontrados pertencem a testes. (`app/chamados/views.py:593-599`, `app/chamados/views.py:667-691`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:114-126`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:85`)

**FILA 1 — falta prova byte a byte.** O selo exige ausência da palavra, do endereço e presença da casca esperada. Passaria com uma alteração de espaçamento ou de qualquer outro elemento da tela. A igualdade integral contra a base permanece [nao verificado]. (`app/core/tests/test_gestao_campo.py:118-139`)

## 4. Custo

**Estimativa estática de acréscimo líquido em Chamados: zero consultas**, considerando o backend padrão do Django.

A nova condição antecipa a leitura das permissões, potencialmente duas consultas, uma de permissões individuais e outra de grupos. Entretanto, todo render já executa o processor da IA, que chama o mesmo `tem_acao`. O cache de permissões da instância do usuário permite reaproveitar a leitura. O superusuário retorna antes disso. (`app/chamados/views.py:681`, `app/config/settings/base.py:76-85`, `app/core/context_processors_ia.py:22-34`, `app/core/ia_acoes.py:66-69`, `app/colaboradores/mixins.py:327-331`)

A medição efetiva, com captura de SQL antes e depois, fica [nao verificado].

## 5. Migration 0058

| Aspecto | Resultado da leitura |
|---|---|
| Dependência | 0057 existente. A cadeia anterior já depende de auth. (`app/colaboradores/migrations/0058_acao_gestao_campo.py:19-21`, `app/colaboradores/migrations/0020_setor.py:9-10`) |
| Idempotência | `get_or_create` pelas chaves do ContentType e da Permission. Um nome diferente preexistente seria preservado. (`0058_acao_gestao_campo.py:5-10`) |
| Reversão | Apaga a Permission correspondente, incluindo a perda das atribuições relacionadas. Conserva o ContentType. (`0058_acao_gestao_campo.py:13-16`) |
| Tenant | `colaboradores`, auth e contenttypes pertencem ao tenant. O deploy executa `migrate_schemas --tenant`. (`app/config/settings/saas.py:34-49`, `bin/deploy.sh:294-296`) |
| Public | `colaboradores` está fora de `SHARED_APPS`. A execução da operação deve ser recusada pelo router nesse schema. (`app/config/settings/saas.py:22-34`, `app/config/settings/saas.py:93`) |

A migration faz DML de criação e exclusão. Em PostgreSQL, espera-se lock de escrita nas relações atingidas e locks de linha conforme inserção, exclusão e verificação de referências. Não há operação explícita de alteração de tabela em 0058. A tranca efetivamente adquirida e sua duração ficam [nao verificado]. (`app/colaboradores/migrations/0058_acao_gestao_campo.py:5-21`)

Se o código subir primeiro, os usuários comuns ficam sem a ação até a criação e atribuição da Permission. O superusuário continua passando pelo privilégio implícito. Se houver reversão somente do código, a Permission permanece no banco e continua enumerável pelo quadro geral. (`app/colaboradores/mixins.py:322-331`, `app/core/views_quadro.py:16-20`)

**FILA 2 — prova insuficiente de reversão e isolamento por schema.** O teste chama `forward` e `backward` diretamente, repetindo a criação e verificando ausência de grupos. Falta exercitar a reversão com atribuição individual existente e comprovar a operação nos schemas tenant e public. (`app/core/tests/test_gestao_campo.py:233-257`)

## 6. Universo e leis de UI

A derivação dos exemplos fecha corretamente:

- 150 pessoas, oito postos e 14 pessoas com problema.
- Quatro faltas, quatro casos de ausência de batida e seis atrasos.
- Ordem dos postos por problemas e, no empate, por nome.

Os totais são derivados da mesma coleção que alimenta a lista e suas quebras. (`app/core/gestao_campo_exemplo.py:13-50`)

**BLOQUEIA 4 — leitura indireta de colaborador real.** A nova view chama `render`, que executa os context processors globais. Para um usuário comum autenticado, `navbar_context` acessa `request.user.colaborador`, mesmo antes de saber se a casca utiliza aquele conteúdo. A leitura é alheia ao universo de exemplo, mas integra a nova requisição e ultrapassa a proibição literal do aval. (`app/core/views_gestao_campo.py:16`, `app/config/settings/base.py:83`, `app/core/context_processors.py:161-165`)

O módulo de exemplos é inteiramente em memória. Nenhuma escrita de dados de colaborador, posto ou batida aparece no corpo da nova view ou no agregador. (`app/core/gestao_campo_exemplo.py:1-50`, `app/core/views_gestao_campo.py:13-19`)

| Lei | Veredito |
|---|---|
| L1 | Atendida. Topo e linhas vêm da mesma agregação. (`app/core/gestao_campo_exemplo.py:31-50`) |
| L2 | Atendida na entrada. Quadro e endereço consultam a mesma função. (`app/chamados/views.py:681`, `app/core/views_gestao_campo.py:9-15`) |
| L4 | As linhas dos postos são informativas e sem ação. (`app/templates/core/gestao_campo.html:28-37`) |
| L8 | Nenhum diálogo nativo introduzido pelos templates novos. (`app/templates/core/gestao_campo.html:17-42`, `app/templates/chamados/partials/_quadro_supervisao.html:1-12`) |
| L10 | SVG inline, `currentColor` e `title` no ícone Gestão. (`app/templates/chamados/partials/_quadro_supervisao.html:6`) |

**FILA 3 — retorno para Chamados em situações de borda.** A tela admite superusuário sem vínculo com colaborador e carimbo `apk`. O botão de retorno é produzido para ambos, mas Chamados pode recusar essas situações por falta de vínculo ou pelo gate APK. O componente também omite o voltar com `?app=1`. (`app/templates/core/gestao_campo.html:19-20`, `app/templates/core/_voltar.html:6`, `app/chamados/views.py:595-599`, `app/core/middleware.py:269-271`)

A ergonomia em 360 px e o smoke no aparelho do Ronald ficam [nao verificado].

## 7. RED, mutantes e volta completa

O x_4 informa 11 falhas no RED, os oito mutantes mortos e a volta de 21.481 testes verde, com 104 skips e 28 falhas esperadas. Execução independente [nao verificado]. [nao verificado]

Os selos apresentam mordida nos seguintes pontos:

| Mutante | Propriedade atingida |
|---|---|
| M1–M3 | Obrigatoriedade das duas condições e rejeição de `?app=1`. (`app/core/tests/test_gestao_campo.py:73-116`) |
| M4 | Visibilidade condicionada do quadro. (`app/core/tests/test_gestao_campo.py:118-139`) |
| M5 | Topo recalculado quando muda o universo. (`app/core/tests/test_gestao_campo.py:178-189`, `:218-229`) |
| M6 | Ordenação dos postos. (`app/core/tests/test_gestao_campo.py:174`, `:216`) |
| M7 | Semeadura indevida de grupos pela migration. (`app/core/tests/test_gestao_campo.py:233-257`) |
| M8 | Consulta ao usuário pela rota. (`app/core/tests/test_rota_pede_sessao.py:255-269`) |

O patch exato de M8 e os patches dos demais mutantes ficaram [nao verificado].

As provas fornecidas não cobrem:

- Procedência efetiva do cookie reconhecido.
- Descoberta da rota por normalização de URL ou CSRF.
- Enumeração e concessão pelo quadro geral.
- Leitura real indireta pelos context processors.
- Igualdade byte a byte e custo líquido de Chamados.
- Isolamento da migration por schema.
- Retorno para Chamados nos casos de borda.

Os produtores e respectivos sítios estão nos quatro bloqueios e três itens de fila acima.

## 8. Classes que já reprovaram obras

| Classe | Veredito |
|---|---|
| Segundo juiz | Nenhum novo juiz de domínio identificado. Composição única de autoridades existentes. (`app/core/views_gestao_campo.py:9-10`) |
| Segundo escritor | BLOQUEIA 3. O escritor genérico existente passa a conceder a nova ação coletivamente. (`app/core/views_quadro.py:16-45`) |
| Relógio | Nenhum relógio novo no agregador ou na view. Testes dependentes do tempo congelados. (`app/core/gestao_campo_exemplo.py:1-50`, `app/core/tests/test_gestao_campo.py:31`, `:231`) |
| Derivação paralela | Nenhuma encontrada entre topo, linhas e quebras. (`app/core/gestao_campo_exemplo.py:31-50`) |
| Selo sem mordida | FILA 1 e FILA 2. Lacunas adicionais correspondem aos bloqueios de acesso e concessão. |
| Fallback | Zero `except` ou fallback novo no x_1. A confiança no cookie existente produz o BLOQUEIA 1. (`app/core/utils.py:45-65`, `app/core/views_gestao_campo.py:9-19`) |
| Campo com dois significados | Nenhum introduzido no universo fictício. Cada pessoa possui uma situação ou `None`. (`app/core/gestao_campo_exemplo.py:6-28`) |

**LEI-AKITA** — juízes novos=0, padrão=`Single Writer Principle` e `Policy Enforcement Point (o gate que APLICA a decisao; o juiz e o Policy Decision Point)`. (`app/docs/GLOSSARIO.md:12`, `:33`)

**Veredito:** retenho a obra pelos quatro bloqueios. O verde da volta completa informado no x_4 não encerra as lacunas demonstradas nos produtores de produção. A leitura foi realizada sem criar, editar ou apagar arquivos. [nao verificado]

## 22/12 20:44 · sessao 94cd9da8b0d0 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: verde | proximo: gerar os 13 patches e executar os rotulos nas pistas | onde: app/ponto/services/fechamento.py:256

```python
import difflib
import sys
from pathlib import Path

F = 'app/ponto/services/fechamento.py'
COMP = 'ponto.tests.test_composicao_de_fatias_e_total.FatiaFiltraPeloDiaLocalTest.'
O85 = 'ponto.tests.test_o85_buraco_de_vinculo.DiaJulgadoDaFatiaEO85Test.'
PRE = 'ponto.tests.test_premarcacao_sem_marcos.PremarcacaoSemMarcosTest.'
CONTRATO = 'ponto.tests.test_contract_no_batida_date.ContractNoBatidaDateTest.test_registro_por_sitio'

D10 = O85 + 'test_RED_D10_descoberta_certa_nao_basta_para_apropriar_o_envelope'
D15 = O85 + 'test_RED_D15_FT_da_propria_passada_usa_dia_publicado'

MUT = [
    (1, F,
     '                             and (dia_julgado in _dias_da_fatia\n'
     '                                  or dia_julgado in (fatia_ini_busca, fatia_fim_busca))]\n',
     '                             and (dia_fisico in _dias_da_fatia\n'
     '                                  or dia_fisico in (fatia_ini_busca, fatia_fim_busca))]\n',
     [O85 + 'test_RED_D2_plantao_de_A_nas_duas_portas_com_B_entre_as_celulas',
      COMP + 'test_RED_D2_pk_julgada_na_vespera_entra_na_fatia_A']),

    (2, F,
     '    for batida, dia in batidas_geometria_com_dia:\n'
     '        batidas_por_dia.setdefault(dia, []).append(batida)\n',
     '    for batida, dia in batidas_geometria_com_dia:\n'
     '        batidas_por_dia.setdefault(dias_das_batidas.get(batida.pk), []).append(batida)\n',
     [PRE + 'test_RED_D5_geometria_fisica_independe_do_dia_julgado']),

    (3, F,
     '            batidas_fatia = [b for b, dia_fisico in batidas_com_dia\n'
     '                             if fatia_ini_busca <= dia_fisico <= fatia_fim_busca\n'
     '                             and (dia_julgado := dias_das_batidas.get(b.pk)) is not None\n'
     '                             and (dia_julgado in _dias_da_fatia\n'
     '                                  or dia_julgado in (fatia_ini_busca, fatia_fim_busca))]\n',
     '            dias_por_instante = {b.timestamp: dias_das_batidas.get(b.pk) for b, _ in batidas_com_dia}\n'
     '            batidas_fatia = [b for b, dia_fisico in batidas_com_dia\n'
     '                             if fatia_ini_busca <= dia_fisico <= fatia_fim_busca\n'
     '                             and (dia_julgado := dias_por_instante.get(b.timestamp)) is not None\n'
     '                             and (dia_julgado in _dias_da_fatia\n'
     '                                  or dia_julgado in (fatia_ini_busca, fatia_fim_busca))]\n',
     [COMP + 'test_RED_D2_duas_pks_em_um_instante_conservam_os_dias_do_juiz']),

    (4, F,
     '    if dias_das_batidas is None:\n'
     '        dias_das_batidas = dia_das_batidas(colab, ini, fim) if any(cargas) else {}\n',
     '    if dias_das_batidas is None:\n'
     '        from ponto.turnos import _carregar_dias_das_batidas\n'
     '        dias_das_batidas = (_carregar_dias_das_batidas(\n'
     '            [colab.pk], ini, fim, escalas_ata={colab.pk: escalas}\n'
     '        ).get(colab.pk, ([], {}))[1] if any(cargas) else {})\n',
     [PRE + 'test_RED_D_juiz_do_dia_le_geradora_da_vespera_fora_da_competencia']),

    (5, F,
     '                    chave = (motor.AUT_INTRA_MAX_S, tuple(id(e) for e in escalas),\n',
     '                    chave = (tuple(id(e) for e in escalas),\n',
     [PRE + 'test_RED_D_cargas_do_motor_so_compartilham_papeis_com_mesmo_teto']),

    (6, F,
     '            _com_batida = {_dias_das_batidas.get(b.pk) for b in batidas}\n',
     '            _com_batida = {timezone.localtime(b.timestamp).date() for b in batidas}\n',
     [O85 + 'test_RED_D7_dia_civil_da_saida_nao_dispara_passada_orfa',
      O85 + 'test_RED_D8_orfaos_espacados_nao_dobram_plantao_coberto',
      CONTRATO]),

    (7, F,
     '                _d_orf = _r_orfa.dia_da_jornada.get(id(_p_orf))\n',
     '                _d_orf = timezone.localtime(_p_orf.entrada).date()\n',
     [D10, D15, CONTRATO]),

    (8, F,
     '                _d_orf = _r_orfa.dia_da_jornada.get(id(_p_orf))\n',
     '                _d_orf = resultado.dia_da_jornada.get(id(_p_orf))\n',
     [O85 + 'test_controle_D9_orfao_verdadeiro_colado_na_vigencia', D10, D15]),

    (9, F,
     '                if _d_orf in _alvo:\n'
     '                    _orfaos_por_dia[_d_orf] = (_orfaos_por_dia.get(_d_orf, 0.0)\n'
     '                                               + (_p_orf.minutos_trabalhados or 0))\n',
     '                _orfaos_por_dia[_d_orf] = (_orfaos_por_dia.get(_d_orf, 0.0)\n'
     '                                           + (_p_orf.minutos_trabalhados or 0))\n',
     [D10]),

    (10, F,
     '            for _p_orf in (list(_r_orfa.periodos) + list(_r_orfa.periodos_ft)):\n',
     '            for _p_orf in _r_orfa.periodos:\n',
     [D15]),

    (11, F,
     '    batidas = batidas_apuraveis(None, batidas=batidas)\n'
     '    cargas = (batidas,) if batidas_da_geometria is None else (\n'
     '        batidas, batidas_apuraveis(None, batidas=batidas_da_geometria))\n',
     '    batidas = list(batidas)\n'
     '    cargas = (batidas,) if batidas_da_geometria is None else (\n'
     '        batidas, list(batidas_da_geometria))\n',
     [COMP + 'test_controle_D12_universo_apuravel_precede_o_mapa']),

    (12, F,
     ['                             and (dia_julgado := dias_das_batidas.get(b.pk)) is not None\n',
      '            _com_batida = {_dias_das_batidas.get(b.pk) for b in batidas}\n'],
     ['                             and (dia_julgado := dias_das_batidas.get(b.pk, dia_fisico)) is not None\n',
      '            _com_batida = {_dias_das_batidas.get(b.pk, timezone.localtime(b.timestamp).date()) for b in batidas}\n'],
     [COMP + 'test_RED_D14_pk_sem_resposta_fica_fora_e_e_contada',
      O85 + 'test_RED_D14_ausencia_de_resposta_nao_vira_orfao_pelo_dia_civil',
      O85 + 'test_RED_D14_consulta_fresca_O85_exclui_pks_sem_resposta',
      CONTRATO]),

    (13, F,
     '        if colab.pk not in barrados_na_leitura and batidas and escalas_periodo:\n',
     '        if colab.pk not in barrados_na_leitura and batidas:\n',
     [O85 + 'test_controle_D11_sem_cadastro_na_janela_nao_entra_no_O85']),
]


def main():
    if len(sys.argv) != 3:
        print(
            'Uso: python3 -I script.py <raiz da copia> <pasta de saida>',
            file=sys.stderr,
        )
        return 1

    raiz, saida = map(Path, sys.argv[1:])
    linhas_tsv = []

    for n, arquivo, antigo, novo, rotulos in MUT:
        try:
            original = (raiz / arquivo).read_bytes().decode('utf-8')
            originais = [antigo] if isinstance(antigo, str) else antigo
            trocas = [novo] if isinstance(novo, str) else novo

            if len(originais) != len(trocas):
                raise ValueError('Quantidades de trechos diferentes')

            alterado = original

            for i, (a, b) in enumerate(zip(originais, trocas), 1):
                ocorrencias = original.count(a)
                if ocorrencias != 1:
                    raise ValueError(
                        f'Trecho {i}: esperado count=1, obtido {ocorrencias}'
                    )
                if alterado.count(a) != 1:
                    raise ValueError(f'Trecho {i}: conflito entre substituicoes')

                alterado = alterado.replace(a, b, 1)

            if alterado == original:
                raise ValueError('Mutacao sem alteracao textual')

            compile(alterado, arquivo, 'exec')

            patch = ''.join(difflib.unified_diff(
                original.splitlines(keepends=True),
                alterado.splitlines(keepends=True),
                fromfile='a/' + arquivo,
                tofile='b/' + arquivo,
                n=3,
            ))

            if not patch:
                raise ValueError('Diff vazio')

            saida.mkdir(parents=True, exist_ok=True)
            destino = saida / f'M_{n}.patch'
            destino.write_bytes(patch.encode('utf-8'))
            linhas_tsv.append(f"M_{n}\t{' '.join(rotulos)}\n")

        except Exception as erro:
            print(f'M_{n}: {arquivo}: {erro}', file=sys.stderr)
            return 1

    try:
        (saida / 'rotulos.tsv').write_bytes(
            ''.join(linhas_tsv).encode('utf-8')
        )
    except OSError as erro:
        print(f'M_1 a M_13: rotulos.tsv: {erro}', file=sys.stderr)
        return 1

    return 0


if __name__ == '__main__':
    sys.exit(main())
```

| Mutante | Por que o teste deve cair | Há caminho em que sobrevive? | [nao verificado]
|---|---|---|
| M_1 | A perde as duas marcas do plantão e os 468 minutos. `test_composicao_de_fatias_e_total.py:312`, `test_o85_buraco_de_vinculo.py:315,320`. | **Sim.** Dia físico igual ao julgado. `fechamento.py:404-408`. |
| M_2 | A marca deslocada pelo mapa sai da janela geométrica. A lista esperada `[10,11]` fica vazia. `test_premarcacao_sem_marcos.py:440`. | **Sim.** Quando as datas julgadas preservam a distribuição física. `fechamento.py:269-270`. |
| M_3 | A segunda PK sobrescreve a primeira no mesmo instante. A lista esperada com uma marca fica vazia. `test_composicao_de_fatias_e_total.py:323`. | **Sim.** Instantes distintos ou PKs coincidentes com o mesmo dia julgado. `fechamento.py:404-408`. |
| M_4 | O julgamento histórico perde a geradora encerrada em 20/10. A sequência de julgamentos esperada muda. `test_premarcacao_sem_marcos.py:291`, `turnos.py:3228-3239`. | **Sim.** Mapa fornecido previamente ou candidatos históricos iguais aos explícitos. `fechamento.py:261-262,1023`, `espelho.py:1234`. |
| M_5 | No subcaso dos tetos diferentes, duas avaliações passam a uma. `test_premarcacao_sem_marcos.py:364-365`. | **Sim.** Tetos iguais ou demais componentes da chave diferentes. `fechamento.py:421-432`. |
| M_6 | D7 dispara passada órfã indevida. D8 amplia o envelope até o dia civil do plantão coberto. `test_o85_buraco_de_vinculo.py:366,392`. | **Sim.** Dias civis e julgados coincidentes. `fechamento.py:1061-1063`. |
| M_7 | D10 soma 468 minutos em dobro, elevando 948 para 1416. D15 perde o aviso esperado no `assertLogs` e a atribuição correta dos 240 minutos. `test_o85_buraco_de_vinculo.py:425,499-502`. | **Sim.** Entrada civil coincidente com o dia publicado e sem publicação ausente. `fechamento.py:1115-1121`. | [nao verificado]
| M_8 | Os IDs dos períodos da passada órfã ficam sem resposta no mapa da fatia. D9 perde 240 minutos, D10 perde 480 e D15 perde 240. `test_o85_buraco_de_vinculo.py:403,425,502`. | **Sim.** Ausência de passada órfã ou de períodos atribuíveis. `fechamento.py:1064,1114-1121`. |
| M_9 | Os 468 minutos já cobertos entram novamente no total, elevando 948 para 1416. `test_o85_buraco_de_vinculo.py:425`. | **Sim.** Todos os períodos publicados pertencem ao alvo. `fechamento.py:1119`. | [nao verificado]
| M_10 | D15 perde os períodos FT e o aviso esperado por `assertLogs`. O total passa de 240 para zero. `test_o85_buraco_de_vinculo.py:499-502,506`. | **Sim.** Passada órfã sem períodos FT. `fechamento.py:1114`. |
| M_11 | A PK retratada chega ao motor falso, alterando a lista esperada de marcas. `test_composicao_de_fatias_e_total.py:343`. | **Sim.** Inclusive D12 nas duas portas, pois ambas já filtram a carga. `fechamento.py:898`, `espelho.py:1082`. |
| M_12 | A PK desconhecida entra na fatia, dispara passada órfã indevida ou amplia seu envelope. `test_composicao_de_fatias_e_total.py:332`, `test_o85_buraco_de_vinculo.py:466,482`. | **Sim.** Mapa completo. `fechamento.py:406,1061`. |
| M_13 | A ausência de cadastro deixa de impedir a passada órfã. `test_o85_buraco_de_vinculo.py:434`. | **Sim.** Cadastro presente, ausência de batidas ou colaborador barrado. `fechamento.py:1060`. |

M6, M7 e M12 têm também o selo estrutural que detecta a nova projeção civil em `test_contract_no_batida_date.py:432`.

Os 13 mutantes passaram pela conferência de unicidade, `compile` e `git apply --check` em memória. Os 17 rótulos distintos tiveram classe e método confirmados na árvore. Morte efetiva dos mutantes e hash Git da cópia **[nao verificado]**.

## 22/12 20:42 · sessao 52d0a5154950 · CRON-NAO-CABE-SOMBRA-155-MIN · leitura · origem=Code

RESUMO: achado | proximo: colher a medicao de 25/12 | onde: bin/crons_duracao.py:78

## 1. Já faz ou é produção?

É um achado operacional real. A recusa da agenda é intencional quando a duração medida ultrapassa o corredor. O ensaio instalado continua funcionando, conforme o dado fornecido. `app/config/crons.py:284-304`, `app/docs/RELATO.md:1083`.

| Componente | Efeito da recusa | Evidência |
|---|---|---|
| `crons.sh check` | RC 1 antes de comparar a agenda | `bin/crons.sh:18` |
| `crons.sh install`, inclusive `--seco` | Impedido | `bin/crons.sh:18-40` |
| Medição das 04:05 | Continua usando os horários instalados | `bin/crons_duracao.py:43-66` |
| Régua na árvore viva | Selo fabricante vermelho quando executado | `bin/tests/test_fabricante_seco.sh:233-255`, `bin/regua.sh:138-145` |
| Push pelo hook | Pode passar usando a cópia do SHA | `bin/pre-push.sh:27-42,65-74,144` |
| Deploy | Portão E2 consulta carimbo de hoje, status OK e existência do banco de ensaio | `bin/deploy.sh:126-150`, `bin/sombra.sh:546-569` |
| Placar A5 das 08:40 | A derivação dos esperados levanta antes de produzir o placar e seus alarmes | `app/core/management/commands/pipeline_placar.py:40-53,112-149` |
| Placar Code | Contadores de crons faltantes e excedentes podem apresentar falso zero | `bin/placar_code.sh:33-40` |
| Vigia de cron quebrado | Continua recebendo o RC 1 pelo envelope | `bin/cron_run.sh:22-35`, `bin/placar_code.sh:472-473` |

O efeito sobre a observação é relevante. O A5 perde também os alarmes consolidados de fio mudo e nunca bateu sem adesão. `app/core/management/commands/pipeline_placar.py:148-174`. A ocorrência efetiva dessa perda em produção é [nao verificado].

**Censo dos leitores**

- `render()` é consumido pelo comando Django, por `crons.sh`, pelo selo fabricante e pelos testes de documentação e derivação. `app/core/management/commands/crons.py:41-55`, `bin/crons.sh:18`, `bin/tests/test_fabricante_seco.sh:234`, `app/core/tests/test_crons_na_documentacao.py:7,43`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:81`.
- `crons_duracao.json` é lido por `_dur_medida()` e pelo próprio medidor para conservar valores anteriores quando faltam amostras. `app/config/crons.py:154-168`, `bin/crons_duracao.py:102-125`.
- `DUR_MAX_S` alimenta `inicio_derivado()` e `duracao_s()`. Este último serve aos prazos dos encadeados, disparos diários e contrato de sobreposição. `app/config/crons.py:284-295`, `app/config/orcamento_cron.py:17-81,98-112`.
- Os demais leitores diretos em selos estão em `app/chamados/tests/test_contract_crons.py:264-459`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:79-195`, `app/chamados/tests/test_jv4a_elo_encadeado_tem_log.py:34-38`, `app/core/tests/test_orcamento_cron.py:3-18`, `app/core/tests/test_crons_marca_cobre_install.py:12-14`, `bin/tests/test_furo_encadeado_ao_cartorio.sh:47-51` e `bin/tests/test_medicao_de_cron_nao_expira.sh:118-127`.

A derivação preguiçosa preserva a consulta das correntes e do próprio bloco da sombra. O bloco exclui os RAW antes de perguntar o horário. `app/config/crons.py:97-114,1962-2008,2062-2068`.

## 2. Quanto afeta?

**A noite de 17/12 sai da janela em 25/12.** O corte é inclusivo pela data de início da corrida. Em 24/12, o corte ainda é 17/12. `bin/crons_duracao.py:78,92`.

A fórmula real é:

```text
corte = hoje - 7 dias
p95 = sorted(vs)[int(round(0.95 * (len(vs) - 1)))]
dur_s = max(30, int(round(p95 * 1.5)))
dur_min = ceil(dur_s / 60)
```

Entram corridas com duração inteira, exit 0 ou 2 e horário compatível com o crontab instalado. O `round` é o do Python. `bin/crons_duracao.py:31-36,43-101`, `app/config/crons.py:291-292`.

| Conta | 22/12 | 25/12, considerando somente amostras conhecidas que permanecerão |
|---|---:|---:|
| P95 bruto | 9.289 s | 8.906 s |
| Com folga | 13.934 s | 13.359 s |
| Minutos arredondados para cima | 233 | 223 |
| Corredor disponível | 225 | 225 |
| Sobra | **−8 min** | **+2 min** |

Fontes da conta: anexo `x_1_tempos.txt:8-15`, `bin/crons_duracao.py:69-101`, `app/config/crons.py:191,241-242,291-304`.

As noites de 23, 24 e 25/12 ainda são [nao verificado]. Para caber, o P95 bruto precisa ficar em até 9.000 segundos. `app/config/crons.py:291-295`.

O registro de `app/docs/BACKLOG.md:3527` indica 24/12 e três minutos de sobra. A função real e as amostras fornecidas dão 25/12 e dois minutos de sobra.

Colaboradores, dias de folha e dinheiro afetados são [nao verificado].

## 3. Cabe em saída existente?

**(a) Esperar a janela virar.**

Preserva o ensaio completo, o backup e a agenda instalada. Custo de três dias com instalação de crons impedida, régua viva potencialmente vermelha e A5 comprometido. A própria medição das 04:05 pode recuperar a agenda. `bin/crons_duracao.py:43-101`, `bin/crons.sh:14-18`, `app/core/management/commands/pipeline_placar.py:40-53`.

**(b) Mover o vizinho.**

O primeiro horário matematicamente possível para o backup seria **04:08**. É necessário acomodar também a sequência existente.

- Medição às 04:05, métricas às 04:07, scores às 04:09, reload às 04:16 e piso do eval às 04:06. `app/config/crons.py:351-359,435-438,635-639`.
- O backup percorre os tenants serialmente, produz dumps, verifica sua leitura e conserva 14 dias. `scripts/backup_all.sh:5-8`, `scripts/backup_tenant.sh:4-17`.
- A variante convencional da sombra consome esses backups. A sombra da virada produz seus próprios dumps. `bin/sombra.sh:330-344`.
- A proteção das raias impede concorrência com o backup entre 03:40 e 04:45. `bin/trava.sh:22-50`, `app/core/esteira_vigia.py:382-390,572`.

A duração viva dos demais crons e a viabilidade de uma nova grade inteira são [nao verificado].

**(c) Encurtar o ensaio.**

| Etapa serial existente | Local |
|---|---|
| Garantir banco e extrair dumps de juliani e public | `bin/sombra.sh:327-342` |
| Recriar banco, restaurar public e juliani, verificar restauração | `bin/sombra.sh:346-389` |
| Capturar classificação, mascarar dados e validar selo | `bin/sombra.sh:391-402` |
| Comparar catálogo, migrations e completude, carimbar | `bin/sombra.sh:411-452` |
| Importar lavra e derivar bloco da agenda | `bin/sombra.sh:454-475` |
| Repor lavra e executar cada comando em sequência | `bin/sombra.sh:476-513` |
| Consolidar resultados, carimbar e publicar captura | `bin/sombra.sh:514-542` |

As consultas independentes de completude e catálogo são candidatas a paralelismo. Os dois dumps também podem ser estudados, sujeito à consistência requerida e à carga em produção. O SHA-256 já corre simultaneamente à restauração. `bin/sombra.sh:330-368,411-451`.

O bloco compartilha banco e lavra, além de preservar a ordem dos encadeados. A independência entre seus comandos é [nao verificado]. `bin/sombra.sh:490-512`, `app/config/crons.py:2049-2093`.

Já há medição suficiente para investigar a origem:

- Duração total pelo envelope. `bin/cron_run.sh:7-13`.
- Espera da trava. `bin/sombra_trava.sh:17-31`.
- Segundos por comando em `resultado.tsv` e `resultado_hist/`, excluindo a reposição anterior da lavra. `bin/sombra.sh:504-524`.

A distribuição dos 9.289 segundos pelas etapas é [nao verificado]. Mesmo encurtando as próximas corridas, a amostra de 17/12 permanece no P95 até sair da janela. `bin/crons_duracao.py:69-101`.

**(d) Usar outra saída existente.**

O incremental exige base completa do dia, mede sua duração e declara a cobertura da janela. Conserva o status anterior do ensaio. `bin/sombra.sh:194-231`.

O portão por comando tocado já está registrado como alternativa, condicionado à cura de escala. Exigiria alterar a cobertura E2. `app/docs/BACKLOG.md:920`. Sua implementação em produção é [nao verificado].

## 4. Depende de juiz ou arquivo em obra?

| Saída | Arquivos envolvidos |
|---|---|
| Esperar | `app/config/crons_duracao.json`, pelo escritor existente `bin/crons_duracao.py:124-125` |
| Mover agenda | `app/config/crons.py`, `app/docs/CRONS.md`, selo `app/core/tests/test_cron_mede_as_0405.py:16-20` |
| Encurtar | `bin/sombra.sh` ou código dos comandos identificados pelo histórico. Arquivos específicos [nao verificado] |
| Portão por comando | `bin/deploy.sh`, lógica de cobertura da sombra e respectivos selos |

`app/config/crons.py` permanece exclusivo do Opus, conforme `CLAUDE.md:331-335` e `bin/codex_pergunta.sh:328`. `bin/deploy.sh` também permanece no residual exclusivo, conforme `bin/codex_pergunta.sh:351-358`.

Há ainda a trilha B já registrada, `CRON-15-FIM-B-0512-1102`, que pretende disparar os dependentes pelo fim da sombra e exige um escritor por vez em `crons.py`. `app/docs/BACKLOG.md:888`. Seu estado atual é [nao verificado]. Se ainda estiver viva, a alteração de agenda pertence à obra dona, conforme `CLAUDE.md:273-276`.

## 5. Apetite

Tetos propostos, sujeitos à decisão de abertura prevista em `CLAUDE.md:277-282`.

| Saída | Voltas |
|---|---:|
| Esperar e colher a medição | 0 de construção, 1 de conferência |
| Mover a agenda | 2 |
| Investigar histórico e executar uma cura de escala comprovada | 2 |
| Portão por comando | 3, dentro da obra já registrada |

Os custos efetivos dessas voltas são [nao verificado].

## Decisão

**Não abrir obra independente agora. Recomendo esperar a medição de 25/12 e conferir o `crons.sh check` existente.** A saída tem custo de construção zero, preserva a cobertura do ensaio e pode recuperar a agenda pela própria renovação da janela. `CLAUDE.md:270-283`, `bin/crons_duracao.py:78-101`.

Ficam [nao verificado] as próximas durações, a ocorrência dos alarmes em produção, o custo de cada etapa, eventuais crons aguardando instalação e o estado atual da trilha B.

## 22/12 20:42 · sessao 48bbd4a85a4c · - · - · origem=Ronald (tmux)

**P1 — problema de produção, com raio delimitado.**

- Instalação e comparação de toda a agenda impedidas, inclusive instalação seca. O render falha antes de ler ou alterar o crontab instalado. `bin/crons.sh:14-40`.
- `crons_duracao.py` continua medindo pelo crontab realmente instalado e escreve antes do render. `bin/crons_duracao.py:43-66`, `bin/crons.sh:14-18`.
- Vigia A5 das 08:40 perde a comparação inteira e os alarmes de fio mudo e nunca bateu sem adesão, pois pergunta o horário da sombra antes de ler medições. `app/config/crons.py:803`, `app/core/management/commands/pipeline_placar.py:40-53`, `:112-114`, `:148-149`.
- Placar Code engole falha e conta somente linhas do diff, portanto falsa ausência de divergência. `bin/placar_code.sh:33-39`, `:460-461`. Vigia independente de cron quebrado continua lendo rc do envelope. `bin/cron_run.sh:11-35`, `app/core/services/crons_quebrados.py:24-48`, `:57-73`.
- Sombra e cadeia de cartório preservadas pelo agendamento preguiçoso. `app/config/crons.py:97-114`, `:1962-2006`, `:2062-2068`, `app/config/orcamento_cron.py:32-50`.
- Deploy lê carimbo de hoje, status OK e existência do banco de ensaio, além do reload instalado. `bin/deploy.sh:126-150`, `:284`, `:404`, `bin/sombra.sh:545-568`, `bin/selo_reciclagem.sh:70-79`.
- Régua viva efetivamente executada cai no selo fabricante. O atalho de régua ainda compara somente `.py` e `.html`, podendo pular o selo quando só JSON mudou. `bin/tests/test_fabricante_seco.sh:233-255`, `bin/regua.sh:25-45`, `:84-94`, `:138-145`.
- Push testa o commit materializado, não a árvore viva, e não roda todos os selos de host. JSON sujo impede equivalência para reaproveitar carimbo, mas sozinho não barra push. `bin/pre-push.sh:12-16`, `:27-42`, `:65-74`, `:144`. O pre-commit só barra divergência dos próprios arquivos staged. `bin/index_vs_arvore.sh:61-77`.
- Vigia da árvore pode pegar JSON vivo via rsync ou ficar cego via fallback HEAD. `bin/vigia_arvore.sh:36-59`, `:75-88`. Resultado real [nao verificado].
- Gerador de diagrama atualmente exclui RAW antes de consultar horário, logo a sombra não o derruba por essa via. `app/core/management/commands/gerar_diagrama.py:166-172`.

O leitor do JSON é `_dur_medida`, além da leitura do próprio valor anterior pelo medidor. `app/config/crons.py:154-168`, `bin/crons_duracao.py:102-118`. Os consumidores diretos de `DUR_MAX_S` em produção são `inicio_derivado` e `orcamento_cron.duracao_s`, este último alimentando prazos de corrente e orçamento/colisões da grade. `app/config/crons.py:284-296`, `app/config/orcamento_cron.py:17-50`, `:61-112`. Os leitores diretos de `render` são o management command, selo fabricante e testes de documentação/cron longo. `app/core/management/commands/crons.py:21,55`, `bin/tests/test_fabricante_seco.sh:234`, `app/core/tests/test_crons_na_documentacao.py:7,43`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:81,401`.

## 22/12 20:41 · sessao 456fab45326d · - · - · origem=Ronald (tmux)

**3b — Mover o vizinho.** O primeiro horário admissível é 04:08 (00:13 + 233 min + 2 min), exigindo mover conjuntamente o `backup_all.sh`, a medição das 04:05, as métricas das 04:07 e os scores das 04:09, preservando a sequência declarada até o reload das 04:16. O selo B6 inclui os RAW. `app/config/crons.py:237-242,309,351-359,435-438`; `app/chamados/tests/test_contract_crons.py:354-373`.

- O backup percorre os tenants serialmente, valida os arquivos e retém 14 dias. `scripts/backup_all.sh:5-8`; `scripts/backup_tenant.sh:4-17`.
- A sombra agendada usa dump próprio. A modalidade `--refazer` sem `--dump-agora` continua lendo os backups. `bin/sombra.sh:330-344`; `app/config/crons.py:385-386`.
- A janela de proteção do backup fecha todas as raias entre 03:40 e 04:45. Dinheiro nos dias úteis fecha desde 03:00. O integrador consulta essas portas, e o vigia consome a janela. `bin/trava.sh:25-38`; `bin/integrador.sh:18-23`; `app/core/esteira_vigia.py:64-65,382-390,572`.
- Na medida da cópia, uma grade candidata seria 04:08 backup, 04:11 medição, 04:14 métricas, 04:17 scores, 04:25 reload. Permaneceria dentro da proteção até 04:45. Durações vivas e validação integral [nao verificado]. `app/config/crons_duracao.json:11-17,56`; `app/docs/CRONS.md:40`.

**4 — Arquivos e dependências.** Mover a agenda toca `app/config/crons.py`, `app/docs/CRONS.md`, `app/docs/INFRA.md`, o selo que fixa 04:05 e referências do medidor. `app/docs/CRONS.md:7-10`; `app/docs/INFRA.md:58-63`; `app/core/tests/test_cron_mede_as_0405.py:16-20`; `bin/crons.sh:12`. Reavaliar também o piso 04:06 do noturno. `app/config/crons.py:635-639`.

`crons.py` é exclusivo do opus. `CLAUDE.md:331-335`; `bin/codex_pergunta.sh:328,963`. A obra registrada CRON-15-FIM-B-0512-1102 também consome esse arquivo, e o registro explicita um escritor por vez. Ela serializa somente `pre_fechamento` e `health_crawl`. `app/docs/BACKLOG.md:888`; `app/docs/RELATO.md:11066`. Estado efetivo da obra e posse atual do arquivo [nao verificado].

O portão por comando já foi registrado como obra SOMBRA-PORTAO-POR-COMANDO, mas requer alterar `bin/deploy.sh`, exclusivo do opus na pétrea. `app/docs/BACKLOG.md:920`; `bin/codex_pergunta.sh:351-358`; `CLAUDE.md:345-355`.

**5 — Apetite proposto.** Esperar vale zero voltas de construção e uma de conferência. Mover a grade vale duas voltas. Encurtar na origem vale uma leitura do histórico existente e uma correção comprovada, teto de duas voltas. Alterar o portão pertence à obra já registrada. Estimativas [nao verificado].

## 22/12 20:40 · sessao f23387cf20e9 · - · - · origem=Ronald (tmux)

**3(c) — Encurtar o ensaio**

- `--refazer --dump-agora` garante o banco de ensaio, faz sequencialmente os dumps juliani/public de produção, recria o banco sombra, restaura public e juliani (SHA-256 simultâneo ao restore juliani), captura classificação pré-máscara, aplica máscara geral, pessoal e selo, compara catálogo/migrations/completude e carimba REFEITA/DIVERGE. `bin/sombra.sh:327-432`, `:437-452`.
- `--bloco` importa a lavra de produção, deriva a lista da própria árvore, ensaia comandos sequencialmente no mesmo banco, repõe lavra antes de cada comando, contabiliza resultados, carimba e publica captura quando OK. `bin/sombra.sh:454-542`.
- Consultas de comparação somente leitura podem ser concorrentes, assim como potencialmente os dumps. Ganho e carga adicional em produção [nao verificado]. Restore, captura, máscaras e selo têm dependências de ordem. Os comandos do bloco compartilham estado, lavra e ordem da agenda, inclusive encadeados. Paralelizá-los genericamente mudaria a semântica do ensaio. `bin/sombra.sh:330-431`, `:490-512`; `app/config/crons.py:2049-2093`.
- Já existem: duração total de cada cron (`bin/cron_run.sh:7-13`), espera individual da trava (`bin/sombra_trava.sh:17-31`), horário registrado após refazer e bloco (`bin/sombra.sh:430,530`) e segundos por comando, excluindo a reposição da lavra, em `resultado.tsv` e histórico diário (`bin/sombra.sh:504-524`). Atribuição dos 9.289 segundos às etapas [nao verificado].

**3(d) — Alternativas existentes**

- Incremental mantém a cobertura da janela, exige base completa do dia, mede sua duração e declara que o bloco não passou sobre a janela atualizada. `bin/sombra.sh:194-216`. A mudança para portão por comando tocado foi registrada em `app/docs/BACKLOG.md:920`; implementação [nao verificado].
- `--refazer` sem `--dump-agora` usa os dumps existentes, exigindo dump do dia para divergência zero. Às 00:13 dependeria de backup anterior à agenda atual. `bin/sombra.sh:339-342,425`; `app/config/crons.py:227-242,309`.
- `--sem-sombra "motivo"` existe como exceção do deploy, mas rotina foi expressamente proibida pelo aval da virada. `bin/deploy.sh:144-147`; `app/docs/PROMPTS.md:3467`.

**Arquivos e apetite.** Medir o histórico existente pode tomar uma volta somente leitura. Otimizar a origem dependerá dos comandos identificados, seus serviços e provas de equivalência. Alterar a orquestração toca `bin/sombra.sh`, o isolamento de CPU é regido por `bin/recursos.sh:37-61` e mudar cobertura envolve `bin/deploy.sh`. Os arquivos específicos da cura e número de voltas [nao verificado].

O precedente manda medir por comando e curar escala na origem (`app/docs/CORTES.md:602`). A agenda atual prevê decisão de agenda quando estourar os 225 minutos (`app/config/crons.py:239`). O achado de 22/12 está registrado como ainda sujeito à ENTRADA-DE-OBRA (`app/docs/BACKLOG.md:3527`).

## 22/12 20:40 · sessao 4401f5ee9a47 · - · - · origem=Ronald (tmux)

Mutantes M9–M13 conferidos e encaminhados ao agente principal. Os rótulos correspondem a métodos existentes em `test_o85_buraco_de_vinculo.py:409,430,455,470,484` e `test_composicao_de_fatias_e_total.py:325,336`.

M11 exige o teste direto com mapa contendo a PK retratada, pois as duas portas reais já filtram as cargas (`fechamento.py:898`, `espelho.py:1082`). Morte efetiva dos mutantes [nao verificado]. [nao verificado]

## 22/12 20:40 · sessao b73ddc5ed33d · - · - · origem=Ronald (tmux)

M1–M4 conferidos por leitura estática. Rótulos completos, trechos únicos e asserções foram enviados ao agente principal. A morte efetiva permanece [nao verificado].

## 22/12 20:39 · sessao a8a50ae636ed · - · - · origem=Ronald (tmux)

M5–M8 conferidos por leitura estática. Os respectivos trechos são únicos em `app/ponto/services/fechamento.py:421,1061,1115`, e os rótulos existem nas classes de teste indicadas ao agente principal.

M7 merece atenção especial. Em D15, a remoção da publicação do dia também elimina o aviso esperado por `assertLogs`, podendo causar falha antes da asserção de minutos (`app/ponto/tests/test_o85_buraco_de_vinculo.py:500,502,506`).

A execução dos mutantes permanece [nao verificado].

## 22/12 20:25 · sessao 9bda00524f78 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, resolver dublês fora do recorte e rodar suite | onde: app/ponto/tests/test_ramo2_heranca_vao.py:25

**LEI-AKITA:** origem=fechamento.py:404,1060,1114, testemunha=turnos.py:3041 e ResultadoMes.dia_da_jornada, RED=D2/D7/D10/D14/D15/cl1d, quem-mais-le=mensal/espelho/DiaPago, juizes novos=0, padrao=Single Source of Truth

**CASO-DE-ORIGEM:** D2, células A/B/A, plantão de 23:50–07:50 batido às 00:02–07:50. Gabarito pela L-020 e L-085: A recebe 468 minutos, B recebe zero, um par. Teste pelas duas portas em `app/ponto/tests/test_o85_buraco_de_vinculo.py:282`. Execução [nao verificado].

## Entrega

A cura dos três sítios foi construída na cópia sobre a BASE indicada.

- **D1/D2.** Mapa histórico por PK entregue pelo mensal e pelo espelho. Busca física, geometria e juízos de virada preservados. (`app/ponto/services/fechamento.py:255,404,898,1019`, `app/ponto/services/espelho.py:1231`)
- **D3/D4.** Descoberta O85 pelo mesmo mapa, descontada a cobertura. Apropriação pelo dia publicado pela própria passada órfã, inclusive FT. (`app/ponto/services/fechamento.py:1060,1113`)
- **D5.** Ausências de resposta excluídas e contabilizadas em log. Consulta fresca O85 também respeita o mapa do ato. (`app/ponto/services/fechamento.py:263,1085,1115`)
- **D6.** Carga histórica independente dos candidatos explícitos do motor. Reutilização dos papéis do motor condicionada à identidade, ordem e teto da carga. (`app/ponto/services/fechamento.py:420`, `app/ponto/turnos.py:3236`)
- **D7.** Registro da projeção física como P e retirada das duas derivações civis O85. (`app/ponto/tests/test_contract_no_batida_date.py:337`)

**ARQUIVOS:** os sete autorizados, conforme `git status` da cópia.

## Contadores medidos

| Contador | BASE | Cópia |
|---|---:|---:|
| Dívida J | 28 | 25 |
| B1 — fatia | 2 | 1 |
| B1 — fechamento mensal | 14 | 12 |
| Ocorrências de derivação | 98 | 95 |
| Contador agregado de derivações | 47 | 47 |

Os quatro testes lexicais das catracas passaram localmente. A BASE efetiva tinha 28 sítios J. (`app/ponto/tests/test_contract_no_batida_date.py:406`, `app/core/tests/test_medida_turno_do_par.py:39,303`)

## RED-CERTO

Casos escritos antes da alteração produtiva, com relógio congelado. A tabela contém o resultado esperado pela regra e o motivo do RED na BASE. A execução comportamental permanece [nao verificado].

Referências abreviadas relativas a `app/ponto/tests/`.

| Caso | Gabarito e comportamento esperado na BASE | Teste | [nao verificado]
|---|---|---|
| D1 | Controle, 468 min em D | `test_o85_buraco_de_vinculo.py:278` |
| D2 | A=468, B=0. BASE exclui as marcas de A | `test_o85_buraco_de_vinculo.py:282` |
| D3 | A=468, B=240 | `test_o85_buraco_de_vinculo.py:323` |
| D4 | Controle da troca definitiva, 468 min | `test_o85_buraco_de_vinculo.py:333` |
| D5 | 240/300 min, descanso de 4 h, geometria física preservada | `test_premarcacao_sem_marcos.py:295,417` |
| D6 | 468 na competência 12, zero na 01 | `test_o85_buraco_de_vinculo.py:336` |
| D7 | BASE dispara indevidamente a passada O85 | `test_o85_buraco_de_vinculo.py:361` |
| D8 | 708 min. BASE candidata também o dia civil 10/12 | `test_o85_buraco_de_vinculo.py:383` |
| D9 | 240 min órfãos adicionais, preservação das rubricas | `test_o85_buraco_de_vinculo.py:394` |
| D10 | 948 min. BASE pode apropriar novamente os 468 cobertos | `test_o85_buraco_de_vinculo.py:409` |
| D11 | Controle, zero de pagamento automático sem cadastro | `test_o85_buraco_de_vinculo.py:430` |
| D12 | Retratada excluída de ambas as cargas | `test_composicao_de_fatias_e_total.py:336`, `test_premarcacao_sem_marcos.py:386` |
| D13 | Marca sem reclamante recebe o dia do juiz, zero de par | `test_o85_buraco_de_vinculo.py:443` |
| D14 | PK ausente excluída e contada. BASE admite pelo dia civil | `test_composicao_de_fatias_e_total.py:325`, `test_o85_buraco_de_vinculo.py:455,470` |
| D15 | FT publicado de 240 min. Período sem publicação excluído | `test_o85_buraco_de_vinculo.py:484` | [nao verificado]
| D16 | Controle diurno, 240 min, cobertura e carimbos iguais | `test_o85_buraco_de_vinculo.py:509` |

**Cl1d.** Geradora histórica encerrada em 20/10 reivindica 06:00 e recusa a ata seguinte. O motor conserva a resposta da sua carga explícita. Selo adicional exige uma avaliação para cargas equivalentes e avaliações distintas quando muda o teto. (`test_premarcacao_sem_marcos.py:241,326`)

## Treze mutantes para a sessão

Referências relativas a `app/ponto/services/fechamento.py`. Morte efetiva dos mutantes [nao verificado].

| # | Alteração a aplicar temporariamente | Teste que deve morder | [nao verificado]
|---|---|---|
| 1 | Em `:404`, substituir o dia julgado por `dia_fisico` | D2, ambas as portas |
| 2 | Em `:270`, agrupar a geometria pelo dia do mapa | D5, geometria física |
| 3 | Em `:404`, converter o mapa para chave `timestamp` e consultar pelo instante | Duas PKs coincidentes, `test_composicao_de_fatias_e_total.py:314` |
| 4 | Em `:262`, chamar `_carregar_dias_das_batidas` restringindo `escalas_ata` aos candidatos da fatia | Cl1d, geradora de 20/10 |
| 5 | Em `:420`, retirar `motor.AUT_INTRA_MAX_S` da chave do memo | Cl1d, cargas com tetos distintos |
| 6 | Em `:1060`, restaurar `timezone.localtime(b.timestamp).date()` | D7/D8 |
| 7 | Em `:1114`, restaurar `timezone.localtime(_p_orf.entrada).date()` | D10/D15 |
| 8 | Em `:1114`, trocar `_r_orfa.dia_da_jornada` por `resultado.dia_da_jornada` | D9/D10/D15 |
| 9 | Em `:1119`, retirar a condição `_d_orf in _alvo` | D10 |
| 10 | Em `:1113`, iterar somente `_r_orfa.periodos` | D15 |
| 11 | Em `:256`, retirar a filtragem `batidas_apuraveis` das cargas | D12 |
| 12 | Em `:404` e `:1060`, usar o dia civil quando faltar a PK no mapa | D14 |
| 13 | Em `:1059`, retirar `and escalas_periodo` da guarda O85 | D11 |

## Recorte e pendências

**leitores:** mensal e espelho, total O85, lavras motor e oráculo. (`fechamento.py:1019,1290,1496,1559`, `espelho.py:1231`)

**escritores:** composição das fatias, mapa O85, mensal e DiaPago. (`fechamento.py:436,459,1119,1428`, `dia_pago.py:303,395`)

**leis lidas:** L-001, L-002, L-020, L-025, L-085, L-090, L-103, L-110, L-113 e L-132 (`app/docs/LEIS.md:59,60,71,76,119,125,131,138,155,160`). Perguntas de lei novas: zero.

**Bloqueios fora dos ARQUIVOS autorizados:**

- `app/ponto/tests/test_ramo2_heranca_vao.py:24,142` precisa fornecer PKs e respostas julgadas nas chamadas em memória.
- `app/ponto/tests/test_feriado_um_juiz.py:1091,1145` precisa alimentar o mapa para as PKs fictícias.
- `app/ponto/tests/feriado_um_juiz_mutantes.py:857` precisa conferir o novo argumento no dublê da porta.
- O alerta de interjornada solicitado em D5 consta como obra registrada, ainda sem construção. O teste cobre as jornadas e as quatro horas de descanso. O alerta permanece pendente da obra INTERJORNADA-ALERTA. (`app/docs/BACKLOG.md:2195`)

Os sete arquivos passaram na análise sintática e no `git diff --check`. Sete testes existentes do escritor e de turnos abertos passaram em execução sem banco. A tentativa de executar `test_razao_sobra_c11_sem_banco` encontrou ausência de `django.db` no ambiente. [nao verificado]

**Impacto:** a medida fornecida permanece 1 pessoa/dia na competência 11 e 2 pessoas/dias na 12, com 63,07 minutos de exposição, em 601 pessoas (`app/docs/RELATO.md:1362` e anexo x₂). DIFF financeiro posterior à cura, REDs comportamentais, mutantes, suite inteira e certificação pelo Code e opus [nao verificado].

Volta de construção encerrada com os sete arquivos modificados e HEAD na BASE. Sem commit. [nao verificado]

## 22/12 20:23 · sessao bcd797d1de13 · GESTAO-DE-CAMPO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os selos, M8 e suite; opus final | onde: app/core/views_gestao_campo.py:10

**Cura entregue:** uma linha de produção alterada. AST, compilação em memória e `git diff --check` passaram (`app/core/views_gestao_campo.py:10`).

**Leitores:**

- Endereço oculto — `app/core/views_gestao_campo.py:14`.
- Chamados — `app/chamados/views.py:681`.
- Quadro SUPERVISÃO, consumidor do contexto — `app/templates/chamados/meu_atendimento.html:50`.

**Custo no navegador:** previsão de zero consultas adicionais no render completo. `tem_acao` usa `get_all_permissions()` (`app/colaboradores/mixins.py:331`), leitura que a tela já solicita pelo processador de contexto da IA (`app/config/settings/base.py:84`, `app/core/context_processors_ia.py:30`, `app/core/ia_acoes.py:69`). O cache de permissões do Django permite reutilizar essa leitura. Contagem efetiva de SQL [nao verificado].

**M8 — mutante que restaura a ordem antiga**, com três linhas de contexto:

```diff
--- a/app/core/views_gestao_campo.py
+++ b/app/core/views_gestao_campo.py
@@ -7,7 +7,7 @@ from core.utils import carimbo_app
 
 
 def gestao_campo_liberada(request):
-    return tem_acao(request.user, 'gestao_campo') and carimbo_app(request) is not None
+    return carimbo_app(request) is not None and tem_acao(request.user, 'gestao_campo')
 
 
 def gestao_campo(request):
```

Quem mata M8 é `test_MORDE_nenhuma_rota_responde_sem_sessao`, conforme o RED fornecido em x_2 (`app/core/tests/test_rota_pede_sessao.py:265`). Execução após a cura e resultado dos 13 testes existentes [nao verificado].

except/fallback novos no diff: 0, esperado 0 (`app/core/views_gestao_campo.py:10`).

LEI-AKITA: origem=app/core/views_gestao_campo.py:10, testemunha=app/colaboradores/mixins.py:322, RED=app/core/tests/test_rota_pede_sessao.py:265, quem-mais-le=app/chamados/views.py:681, juizes novos=0, padrao=porta / gate do pai (app/docs/GLOSSARIO.md:33).

## 22/12 20:14 · sessao 7013433496d5 · O121 · censo · origem=Code

RESUMO: achado | proximo: medir a parcela removivel por T1 e T2, fechar o RED e construir na ordem da obra | onde: app/colaboradores/services/calendario.py:201-237

## 1. ENTRADA-DE-OBRA

**(1) Já faz ou é produção?**

É uma regressão de desempenho do produto. A fatia 1/3 passou a ensaiar antecipadamente o que o administrador poderia executar. O custo nasce nessa oferta, que atende tanto ao calendário quanto à gaveta. `app/colaboradores/services/calendario.py:201-237`, `app/colaboradores/services/drawer.py:133-143`

**(2) Quanto afeta?**

Medianas das leituras do x_2, considerando separadamente cada tela.

| Acima de 3 s | Base | Fatia 1/3 |
|---|---:|---:|
| Calendário | 0/20 | 6/20 |
| Gaveta | 0/20 | 10/20 |
| Pelo menos uma das telas | 0/20 | 11/20 |

Fonte: `x_2_tempo_medido.txt:6-45,51-90`.

Os 20 colaboradores somam 305 dias pendentes. Os três casos destacados apresentam os seguintes custos.

| Pessoa | Pendentes | Calendário base → obra | Consultas base → obra | Gaveta base → obra | Consultas base → obra |
|---|---:|---:|---:|---:|---:|
| col926 | 25 | 1.340 → 7.294 ms | 138 → 1.034 | 1.836 → 6.360 ms | 443 → 1.128 |
| col607 | 28 | 1.229 → 3.330 ms | 84 → 647 | 2.095 → 4.632 ms | 821 → 1.428 |
| col829 | 6 | 1.448 → 2.412 ms | 216 → 305 | 2.024 → 6.542 ms | 624 → 1.036 |

Fonte: `x_2_tempo_medido.txt:10-13,40-41,55-58,85-86`. Medianas da gaveta arredondadas.

Falta medir na frota, por empresa e competência, quantos colaboradores e dias efetivamente chegam ao simulador, quantos ensaios cada dia exige, quantas testemunhas de horário são consultadas e quantas chegam ao ramo do par. O universo de retenção da folha e o universo das ofertas possuem predicados distintos. `app/folha/fora_da_folha.py:129-168`, `app/colaboradores/services/calendario.py:96-104,191-237`

Minutos de espera são a grandeza relevante nesta entrada. Alteração em minutos de jornada ou dinheiro permanece [nao verificado].

**(3) Cabe em saída que já existe?**

Cabe na alimentação das autoridades existentes, dentro da própria O121. As duas telas já compartilham `contexto_calendario`. A composição dos fechos já possui memo. A grade já aceita carga. `app/colaboradores/services/drawer.py:142`, `app/ponto/services/fechamento.py:2026-2077`, `app/escala/utils.py:1409-1445`

**(4) Depende de juiz em obra?**

Sim. A **DIA-DA-BATIDA-JUIZ-UNICO** está viva, com a causa D em construção, nos três sítios de `fechamento.py:396,1048,1090`. A causa F também alcança `escala/utils.py` e `turnos.py`. `app/docs/BACKLOG.md:1941`, `app/docs/RELATO.md:1056,1187,1193`

O corte de desempenho permanece na fatia já registrada da O121. Qualquer mudança na decisão de pertença das marcas pertence à DIA. A junção precisa respeitar essa dependência, conforme `CLAUDE.md:273-276` e `app/docs/BACKLOG.md:1414`.

**(5) Apetite**

Proponho **duas voltas**, T1 na primeira e T2 na segunda, caso necessária. O teto atende ao rito de `CLAUDE.md:277-283`. A suficiência das duas intervenções na sombra permanece [nao verificado].

## 2. Conferência do x_1 nesta árvore

| Arquivo | Conferência |
|---|---|
| `app/colaboradores/services/calendario.py` | A carga chega a `_marcos_do_dia`, mas o simulador recebe somente as marcas cruas. O memo chega à tarefa e aos vetos de Trabalhou, flip e feriado. Falta na testemunha de horário. Linhas 126, 162-184, 201-237, 432-444, 942. |
| `app/ponto/services/veredito_celula.py` | A primeira grade é reutilizada quando não há flips. O histórico apurável inteiro continua alimentando cada ensaio. Linhas 403-414, 472-489. |
| `app/ponto/services/simular_dia.py` | `grade_dia` transmite `janela_ensaio` e `historico_apuravel`, mas omite `carga`. Linhas 5-9. |
| `app/escala/utils.py` | O construtor aceita carga para vínculos e células. DNA, folgas e overlays continuam com leituras próprias. O ramo de ensaio ainda chama o pareador avulso duas vezes. Linhas 1437-1473, 1566-1625, 2022-2078. |
| `app/ponto/turnos.py` | O carregador histórico continua aceitando `batidas_lidas`, `celulas_lidas`, `escalas_ata` e marcas reapresentadas. Os sítios relevantes do x_1 estão agora em 3154-3247 e 3389-3398. |
| `app/chamados/services/materializacao.py` | A derivação já aceita carga. A testemunha permanece avulsa, inclusive nas composições de fechos. Linhas 522-606, 689-787, 890-955, 1008-1100. |
| `app/chamados/services/validacao.py` | `entrega_que_barra_a_validacao` continua sem receber memo. Linhas 214-229. |
| `app/ponto/services/fechamento.py` | A composição preserva fontes, tranca, guarda e F6 em chaves próprias, por competência. Linhas 2026-2077. |

### O que o último corte já resolveu

A contagem de **três grades no caso simples sem flip deixou de valer**. O ensaio inicial serve de base para o preenchimento. O selo registra 60 consultas para um dia pendente e 100 para três, com dois ensaios por dia. `app/ponto/services/veredito_celula.py:472-485`, `app/core/tests/test_selo_performance.py:283-288`

A distribuição atual é:

- Dia perfeito ou recusa inicial da grade: uma grade.
- Sem flips, com preenchimento ensaiado: duas grades.
- Com flips: até cinco grades, porque os candidatos precisam ser julgados novamente.

`app/ponto/services/veredito_celula.py:411-418,472-489`

O caso com flip e eco de flush possui prova específica para impedir o reaproveitamento indevido da primeira grade. `app/ponto/tests/test_resolver_f1a.py:865-942`

## 3. Menor corte que basta

### T1 — Alimentação do simulador

Consultas explícitas de **uma montagem completa** da grade, antes de alimentar.

| Fonte | Consultas por grade | Onde |
|---|---:|---|
| Vínculos com tipo de escala | 1 | `app/escala/utils.py:1440` |
| Células da janela | 1 | `app/escala/utils.py:1441` |
| Marcos do DNA | 1 | `app/escala/utils.py:1566` |
| Pausas do DNA | 1 | `app/escala/utils.py:1567` |
| Foto mensal das folgas | 1, havendo vínculos | `app/escala/utils.py:1586` |
| Células históricas, primeiro pareamento | 1 | `app/ponto/turnos.py:3205-3215` |
| Vínculos históricos, primeiro pareamento | 1-2 | `app/ponto/turnos.py:3228-3231`, `app/escala/alimentacao.py:145-158` |
| Folgas lançadas da pessoa | 1 | `app/escala/utils.py:1247-1248` |
| Cobertura de ausência | 1 | `app/escala/utils.py:1305` |
| Catálogo de ausência | 0-1 | `app/escala/utils.py:1308` |
| Justificativas | 1 | `app/escala/utils.py:1323-1325` |
| Células históricas, segundo pareamento | 1 | `app/escala/utils.py:2078`, `app/ponto/turnos.py:3205-3215` |
| Vínculos históricos, segundo pareamento | 1-2 | `app/ponto/turnos.py:3228-3231`, `app/escala/alimentacao.py:145-158` |

São **12 a 15 consultas por grade** nesse percurso, havendo contexto histórico nos dois pareamentos. Existem ainda uma leitura condicional para a reserva intermitente e uma possível leitura da lavra CXR. `app/escala/utils.py:1615-1622,1028-1053`, `app/ponto/services/cxr_na_lista.py:152-175`

O ensaio sem flips que chega ao preenchimento percorre essa carga duas vezes, podendo alcançar 24 a 30 consultas. O candidato com cinco grades pode alcançar 60 a 75, nas mesmas condições. A carga inicial da abertura tem custo próprio e deve ser descontada da economia. `app/ponto/services/veredito_celula.py:472-485`

### T2 — Memo dos fechos na testemunha

Contagem das chamadas à composição, quando o caminho chega ao fim.

| Trecho | Hora simples | Par |
|---|---:|---:|
| Guarda inicial da pergunta | 1 | 1 |
| Fechos antes do exame das marcas | 1 | 1 |
| Fechos da irmã, incluindo K6 das duas perguntas | 0 | 3 |
| Composição final | 1 | 4 |
| **Total** | **3** | **9** |

`app/chamados/services/materializacao.py:890-955,1017-1083`, `app/chamados/services/validacao.py:214-229`

Cada composição sem memo pode pagar, por competência:

- Uma consulta aos registros de `ExportacaoDominio`, mais outra se houver registros para anotar a vigência. `app/folha/export.py:696-709`, `app/folha/models.py:203-222`
- Uma consulta ao holerite da pessoa, mediante publicação do lote. `app/folha/export.py:734-739`
- Uma consulta a `PeriodoFechado` quando o ato alcança TXT. `app/ponto/services/fechamento.py:1846-1853,2050-2056`
- Consulta adicional da guarda quando a competência pertence à `GUARDA_COMPETENCIA`. Nesse ramo, a composição de marcos consulta mensal, exportação, tranca e holerite. `app/ponto/services/fechamento.py:1890-1917,1934-1947`
- F6, quando exigida e sem TXT naquela competência: consulta à empresa pelo PK e ao fechamento mensal. `app/ponto/janelas.py:49-60,87-105`

Exemplo de uma competência aberta, sem registros de exportação, percorrendo todos os degraus: **8 consultas de fechos na hora simples e 22 no par**. Com o memo compartilhado, as fontes já lidas deixam de repetir, permanecendo apenas as chaves inéditas. `app/ponto/services/fechamento.py:2040-2077`

### T3 — Cargas das perguntas

Há custo real adicional neste caminho:

- Grade da célula na derivação do tipo, outra quando a resposta exige conferir o relógio padrão. `app/chamados/services/materializacao.py:522-606,721-739`
- Vínculo e DNA na derivação overnight. `app/chamados/juizes.py:308-344`, `app/escala/servico_jornada.py:15-91`
- Uma ou duas consultas de existência de marca, duas de vizinhança e uma condicional de célula. `app/chamados/services/materializacao.py:96-130,435-486,1091-1100`
- No par, consulta das irmãs e prefetch das decisões, nova derivação, consulta de existência e quatro consultas de vizinhança. A colisão acrescenta leitura de marcas e pode consultar geometria e escala. `app/chamados/services/materializacao.py:154-176,198-270`, `app/ponto/registro_batida.py:54-79,124-154`
- C6 avulso na primeira leitura das perguntas, embora a tarefa já disponha de carga própria. `app/colaboradores/services/calendario.py:688-702`, `app/chamados/services/tarefa_do_dia.py:690-699`

### Escolha

**T1 é o primeiro corte proposto**, pela multiplicação das consultas por montagem de grade. T2 fica como segundo corte, conforme a própria ordem registrada no backlog. `app/docs/BACKLOG.md:1414`

A atribuição exata das consultas excedentes aos três caminhos permanece [nao verificado]. O x_2 fornece totais por abertura, sem quantidade de ensaios, perguntas ou chamadas de fechos. Inclusive, um par de horário pode custar mais em fechos do que um ensaio simples custa em alimentação.

| Pessoa | Excesso no calendário | Excesso na gaveta |
|---|---:|---:|
| col926 | 896 | 685 |
| col607 | 563 | 607 |
| col829 | 89 | 412 |

`x_2_tempo_medido.txt:10-13,40-41,55-58,85-86`

É necessário medir T1 isoladamente. Se atingir o PRONTO, encerra-se o pedaço. Se faltar, entra T2. T3 fica fora deste contrato. A suficiência de T1 ou T1+T2 permanece [nao verificado].

## 4. Semântica das alimentações

| Alimentação | Contrato que deve ser preservado |
|---|---|
| `batidas`, `historico_apuravel` | Histórico completo da pessoa. O lote cru é filtrado pelo juiz de apuração. A janela substituída pelo candidato é de **instantes**, com início inclusivo e fim exclusivo `[D 00:00, D+2 00:00)`. `app/ponto/services/veredito_celula.py:399-409`, `app/ponto/turnos.py:2997-3028`, `app/escala/utils.py:1459-1473` |
| `agora`, `ate` | A apresentação usa o corte inclusivo `timestamp <= agora`. Trabalhou usa o histórico inteiro, inclusive marcas posteriores ao corte da apresentação. `app/colaboradores/services/calendario.py:432-444`, `app/ponto/turnos.py:1864-1886` |
| Células e DNA | `celulas_de` e os auxiliares de DNA usam `(colaborador_id, data)`; o pareador recebe células por `data`. A data é a do turno/célula. Os limites das datas são inclusivos. Chave ausente significa inexistência de célula dentro de uma janela comprovadamente carregada. `app/ponto/turnos.py:1848-1886,3351-3355`, `app/escala/utils.py:28-51,85-108` |
| `celulas_lidas` | Usar a chave completa do envelope histórico, incluindo seu pad. Cada candidato pode ampliar o envelope. As células e atas da montagem substituem apenas as da janela fornecida. `app/ponto/turnos.py:3194-3238` |
| `escalas_ata`, vínculos | Preservar o universo de candidatos do carregador avulso, inclusive geradoras admitidas, vigência e ordenação. A lista de geradoras da carga e a lista de vínculos próprios são interfaces distintas. `app/escala/alimentacao.py:145-158,240-299`, `app/ponto/turnos.py:3324-3364` |
| Folgas da foto | `{vinculo_id: datas}`, com meses inteiros. A existência da foto no mês interfere na decisão da fase. A foto do vínculo ativo disponível na tela pode ser insuficiente para o ensaio. `app/escala/alimentacao.py:83-104`, `app/colaboradores/services/calendario.py:729-747` |
| Folgas lançadas | `{data: [FolgaDia]}`, todas da pessoa, ordenadas por PK, janela inclusiva. A folga manual pertence à pessoa e a de calendário ao vínculo. Preservar a eleição existente. `app/ponto/precedencia.py:226-262`, `app/escala/utils.py:1244-1254` |
| Cobertura de ausência | Mapa por dia, para `folha`, somente aprovada, com desempate por `(data, pk)` mais recente. A cobertura de cobrança inclui pendentes e tem outra finalidade. `app/ponto/turnos.py:2604-2614,2872-2924`, `app/colaboradores/services/calendario.py:718,761-765` |
| Catálogo e justificativas | Catálogo `vigente(fresco=True)` quando houver cobertura. Justificativas aprovadas por `data_turno`, limites inclusivos. `app/escala/utils.py:1305-1325`, `app/ponto/catalogo/ausencias.py:240-280` |
| `memo_fechos` | Fontes e F6 por empresa, pessoa, mês e ano. Tranca e guarda por empresa e competência. O turno declarado e o dia civil local do instante plantado podem pertencer a competências diferentes. Reexecutar a composição completa em cada oferta. `app/ponto/services/fechamento.py:1950-2001,2026-2077`, `app/chamados/services/materializacao.py:890-955` |

### Incompatibilidades que o RED precisa alcançar

- O caminho existente `turnos_para_grade` usa `self.fim` e o corte da carga. O simulador deve conservar seu próprio dia de referência, suas marcas substituídas e o histórico integral. `app/ponto/turnos.py:3389-3398`, `app/escala/utils.py:1606-1611`
- A reserva intermitente pode pedir células anteriores ao pad da tela. `app/escala/utils.py:1615-1622`
- A cobertura vazia da tela pode resultar de uma falha engolida. Somente um mapa obtido com sucesso pode alimentar o simulador. `app/colaboradores/services/calendario.py:759-768`
- O primeiro e o segundo pareamento usam atas distintas. O segundo recebe a ata da própria montagem, após os overlays. `app/escala/utils.py:2022-2078`
- O pareamento modifica atributos em memória, inclusive `_eco_flush`. O ensaio seguinte precisa conservar seu julgamento próprio. `app/ponto/turnos.py:351-383,1907,1951-1966`, `app/ponto/services/veredito_celula.py:474-477`

### Frescor dentro do pedido

A carga de leitura morre na abertura da tela. O POST de horário relê a empresa e as guardas sob trava. O POST de Trabalhou faz sua própria simulação. `app/ponto/services/veredito_celula.py:274-304,514-548`

Mesmo depois da trava há mudanças possíveis dentro do ato:

- Flip ou plantio escreve marcas, seguido de nova composição das competências atingidas. `app/ponto/services/veredito_celula.py:572-617`
- A validação carimba a pergunta, chama o recálculo, materializa e consulta de novo a entrega. `app/chamados/services/validacao.py:854-890`
- O lote resolve um dia por vez e pode escrever antes de consultar o seguinte. `app/ponto/views.py:3630-3643`
- C20 já documenta que uma resposta negativa sobre toque humano pode envelhecer no próprio pedido. `app/chamados/juizes.py:1382-1414`

O contrato limita o compartilhamento à leitura. As releituras dos escritores continuam respondendo aos fatos encontrados durante o ato.

## 5. CONTRATO — O121-GERAR-TXT-F2, primeiro pedaço

decisoes:

- **D1.** Alimentar o simulador com a carga da abertura, propagada por `simular_trabalhou` e `grade_dia`, até a grade. `app/colaboradores/services/calendario.py:209-211`, `app/ponto/services/simular_dia.py:5-9`
- **D2.** Compartilhar as fontes invariantes entre os ensaios, conservando integralmente os candidatos, as duas atas e os dois pareamentos de cada montagem. `app/escala/utils.py:1459-1473,1625,2048-2078`
- **D3.** Se T1 for insuficiente, propagar o memo existente por `_opcoes_resolver_f1a`, `estado_aplicacao_pergunta`, `_estado_pelo_derivador`, `entrega_que_barra_a_validacao`, `_k6_que_barra` e `_competencia_que_barra`. `app/chamados/services/materializacao.py:890-1083`, `app/chamados/services/validacao.py:214-229`
- **D4.** Preservar composição, precedências, razões de recusa, universo das marcas e ofertas integrais. `app/ponto/services/fechamento.py:2026-2077`, `app/docs/LEIS.md:60,75-77`
- **D5.** T2 reutiliza `motivo_que_barra_ato_humano` como está. A causa D da DIA está construindo em `fechamento.py`. `app/docs/RELATO.md:1193`
- **D6.** Encerrar assim que o teto de desempenho e as provas de igualdade forem satisfeitos. Apetite máximo proposto de duas voltas. `CLAUDE.md:277-283`

leitores:

- Calendário do perfil e gaveta. `app/colaboradores/views.py:2131-2146,3155-3163`
- Oferta de Trabalhou, flip e C19 na leitura comum. `app/colaboradores/services/calendario.py:107-237`
- Grade viva, cartório e espelho, consumidores do construtor compartilhado. `app/escala/utils.py:2274-2282`, `app/ponto/services/cartorio.py:1397`, `app/ponto/services/espelho.py:512`
- Flip automático e simulação do escritor. `app/ponto/services/flip_auto.py:312-313`, `app/ponto/services/veredito_celula.py:547`
- Testemunhas do fio, explicador e porta de validação. `app/chamados/services/fio.py:463`, `app/chamados/services/explicador.py:129`, `app/chamados/services/validacao.py:817-823`

escritores:

- `veredito_celula` e `resolver_horario` pelas portas existentes. `app/ponto/views.py:3600-3643`
- `flip_tipo` e `registrar_batida`. `app/ponto/services/veredito_celula.py:572-605`
- `validar_pergunta` e materialização, com reconferência sob trava. `app/chamados/services/validacao.py:763-890`, `app/chamados/services/materializacao.py:2412-2434`
- Lavra da célula e recálculo por evento. `app/ponto/services/veredito_celula.py:653-672`

perguntas de lei: 0

leis lidas: LEI-AKITA 1-13 (`CLAUDE.md:8-60`), L-002 (`app/docs/LEIS.md:60`), L-007 (`app/docs/LEIS.md:65`), L-024 (`app/docs/LEIS.md:75`), L-025 (`app/docs/LEIS.md:76`), L-026 (`app/docs/LEIS.md:77`), L-085 (`app/docs/LEIS.md:119`), L-095 (`app/docs/LEIS.md:115`), L-110 (`app/docs/LEIS.md:138`), L-111 (`app/docs/LEIS.md:139`), L-113 (`app/docs/LEIS.md:160-161`), GERAR-TXT-NAO-FECHA-2112-1140 (`app/docs/CORTES.md:964-970`).

DECIDIDO PELA LEI L-002/L-024/L-025: alimentação das autoridades existentes, preservados universo, geometria e resultado | contestavel. `CLAUDE.md:199-207`

### ARQUIVOS

**T1**

- `app/colaboradores/services/calendario.py`
- `app/ponto/services/veredito_celula.py`
- `app/ponto/services/simular_dia.py`
- `app/escala/utils.py`
- `app/ponto/turnos.py`

**T2, se necessário**

- `app/colaboradores/services/calendario.py`
- `app/chamados/services/materializacao.py`
- `app/chamados/services/validacao.py`

**Selos existentes a estender**

- `app/core/tests/test_selo_performance.py`
- `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py`
- `app/ponto/tests/test_resolver_f1a.py`
- `app/ponto/tests/test_veredito_view.py`
- `app/ponto/tests/test_resolver_f1a_grade.py`
- `app/colaboradores/tests/test_drawer_caracterizacao.py`

Lista proposta a partir dos caminhos de produção e provas localizados acima. Resultado de execução [nao verificado].

### RED — Caso e resposta da regra

Para **1, 5 e 31 dias efetivamente candidatos**, usar a mesma pessoa, cadastro, histórico e relógio, variando os dias alcançados. Capturar consultas pela ferramenta de teste existente e comparar o contexto integral das duas telas. [nao verificado]

| Caso | Resposta exigida |
|---|---|
| Dia incompleto, sem flip | Mesmo preenchimento e mesma oferta, com duas grades e menos consultas. |
| Dia perfeito | Nenhum plantio, uma grade. |
| Flip que altera eco de flush | Mesmo candidato vencedor ou mesma recusa, com rejulgamento do candidato vazio. |
| Noturno na virada | Mesmo dia do turno e instante de plantio. Os fechos das du

[truncado em 20000 de 25147 caracteres]

## 22/12 20:10 · sessao 2a7d7f96b3e8 · GESTAO-DE-CAMPO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite, seguido de opus final | onde: app/core/views_gestao_campo.py:9

## Entrega

- Endereço e quadro consultam a mesma condição de acesso. Recusa por HTTP 404 e resposta autorizada com `no-store`. `app/core/views_gestao_campo.py:9`, `app/chamados/views.py:681`.
- Quadro SUPERVISÃO conforme o padrão visual do painel. `app/templates/chamados/partials/_quadro_supervisao.html:1`.
- O exemplo contém **8 postos, 150 pessoas e 14 pessoas com problema**, calculados pela função real do exemplo. `app/core/gestao_campo_exemplo.py:31`.
- Migration reversível e sem semeadura de setores. `app/colaboradores/migrations/0058_acao_gestao_campo.py:5`.
- Comparação byte a byte do template anterior após retirar a inserção confirmou sua igualdade. Inclusores preservados nas linhas 127 e 144. `app/templates/chamados/meu_atendimento.html:50`.

AST e compilação dos seis arquivos Python conferidos. Os nove arquivos alterados pertencem à lista autorizada.

A tentativa de renderização isolada encontrou `ModuleNotFoundError: django.conf`. RED, execução dos mutantes, suite, ergonomia em 360 px e smoke do col677 permanecem [nao verificado]. [nao verificado]

**except/fallback novos no diff: 0, esperado 0**

LEI-AKITA: origem=app/core/views_gestao_campo.py:9, testemunha=app/core/utils.py:45 + app/colaboradores/mixins.py:322, RED=app/core/tests/test_gestao_campo.py:73, quem-mais-le=app/chamados/views.py:681, juizes novos=0, padrao=Single Source of Truth / Aggregate Root

## RED-CERTO

Classificação esperada na base, por leitura do código. Execução [nao verificado].

| Casos | Esperado na base | Teste | [nao verificado]
|---|---|---|
| App autorizado em Android e iOS, cookie após novo login, superusuário no app | RED, endereço ausente | `app/core/tests/test_gestao_campo.py:73,81,114` |
| Recusas por plataforma, permissão, anonimato e `?app=1` | Controle, 404 | `app/core/tests/test_gestao_campo.py:73,93,98,102,107,114` |
| Quadro presente para autorizado | RED, quadro ausente | `app/core/tests/test_gestao_campo.py:118` |
| Quadro ausente nas duas cascas sem autorização | Controle | `app/core/tests/test_gestao_campo.py:127` |
| Universo, somas, ordem e HTML | RED, funcionalidade ausente | `app/core/tests/test_gestao_campo.py:141,178,193,218` |
| Permission criada pela migration | RED, Permission ausente | `app/core/tests/test_gestao_campo.py:233` |

O teste da migration exercita sua criação com setores existentes, incluindo TI, para alcançar efetivamente M7. `app/core/tests/test_gestao_campo.py:240`.

## Mutantes

Patches independentes sobre a árvore construída, gerados com três linhas de contexto. Resultado dos testes contra os mutantes [nao verificado]. [nao verificado]

### M1 — Retirar carimbo

Teste que deve matar: navegador com permissão recebe 404, `app/core/tests/test_gestao_campo.py:93`.

```diff
--- a/app/core/views_gestao_campo.py
+++ b/app/core/views_gestao_campo.py
@@ -3,11 +3,10 @@
 
 from colaboradores.mixins import tem_acao
 from core.gestao_campo_exemplo import PESSOAS, resumir_pessoas
-from core.utils import carimbo_app
 
 
 def gestao_campo_liberada(request):
-    return carimbo_app(request) is not None and tem_acao(request.user, 'gestao_campo')
+    return tem_acao(request.user, 'gestao_campo')
 
 
 def gestao_campo(request):
```

### M2 — Retirar permissão

Teste que deve matar: app sem permissão recebe 404, `app/core/tests/test_gestao_campo.py:73`.

```diff
--- a/app/core/views_gestao_campo.py
+++ b/app/core/views_gestao_campo.py
@@ -1,13 +1,12 @@
 from django.http import Http404
 from django.shortcuts import render
 
-from colaboradores.mixins import tem_acao
 from core.gestao_campo_exemplo import PESSOAS, resumir_pessoas
 from core.utils import carimbo_app
 
 
 def gestao_campo_liberada(request):
-    return carimbo_app(request) is not None and tem_acao(request.user, 'gestao_campo')
+    return carimbo_app(request) is not None
 
 
 def gestao_campo(request):
```

### M3 — Usar modo_app

Teste que deve matar: navegador autorizado com `?app=1` recebe 404, `app/core/tests/test_gestao_campo.py:98`.

```diff
--- a/app/core/views_gestao_campo.py
+++ b/app/core/views_gestao_campo.py
@@ -3,11 +3,11 @@
 
 from colaboradores.mixins import tem_acao
 from core.gestao_campo_exemplo import PESSOAS, resumir_pessoas
-from core.utils import carimbo_app
+from core.utils import modo_app
 
 
 def gestao_campo_liberada(request):
-    return carimbo_app(request) is not None and tem_acao(request.user, 'gestao_campo')
+    return modo_app(request) and tem_acao(request.user, 'gestao_campo')
 
 
 def gestao_campo(request):
```

### M4 — Quadro incondicional

Teste que deve matar: quadro ausente sem as duas condições, `app/core/tests/test_gestao_campo.py:127`.

```diff
--- a/app/templates/chamados/meu_atendimento.html
+++ b/app/templates/chamados/meu_atendimento.html
@@ -47,7 +47,7 @@
       Arquivados</button>
     {% if nova_solicitacao_no_app %}<a href="{% url 'chamados:abrir' %}" class="hx-btn hx-btn-primary" style="font-size:12px;padding:6px 14px;">+ Nova solicitação</a>{% endif %}
   </div>
-</div>{% if gestao_campo_liberada %}{% include 'chamados/partials/_quadro_supervisao.html' %}{% endif %}
+</div>{% include 'chamados/partials/_quadro_supervisao.html' %}
 
 {% if messages %}
 {% for message in messages %}
```

### M5 — Cravar total

O mutante conserva o número correto do exemplo original. Os testes com universo alterado devem matá-lo na função e no HTML. `app/core/tests/test_gestao_campo.py:178,218`.

```diff
--- a/app/core/gestao_campo_exemplo.py
+++ b/app/core/gestao_campo_exemplo.py
@@ -44,7 +44,7 @@
         })
     postos.sort(key=lambda posto: (-posto['problemas'], posto['nome']))
     return {
-        'total_problemas': sum(posto['problemas'] for posto in postos),
+        'total_problemas': 14,
         'total_pessoas': sum(posto['pessoas'] for posto in postos),
         'postos': postos,
     }
```

### M6 — Inverter ordem

Testes que devem matar: ordem dos postos na lista e no HTML, `app/core/tests/test_gestao_campo.py:173,193`.

```diff
--- a/app/core/gestao_campo_exemplo.py
+++ b/app/core/gestao_campo_exemplo.py
@@ -42,7 +42,7 @@
             'problemas': sum(quebra.values()),
             'quebra': quebra,
         })
-    postos.sort(key=lambda posto: (-posto['problemas'], posto['nome']))
+    postos.sort(key=lambda posto: (-posto['problemas'], posto['nome']), reverse=True)
     return {
         'total_problemas': sum(posto['problemas'] for posto in postos),
         'total_pessoas': sum(posto['pessoas'] for posto in postos),
```

### M7 — Semear TI

Teste que deve matar: migration executada com setores existentes e verificação de ausência da permissão em todos os grupos, `app/core/tests/test_gestao_campo.py:233`.

```diff
--- a/app/colaboradores/migrations/0058_acao_gestao_campo.py
+++ b/app/colaboradores/migrations/0058_acao_gestao_campo.py
@@ -5,9 +5,12 @@
 def forward(apps, schema_editor):
     Permission = apps.get_model('auth', 'Permission')
     ContentType = apps.get_model('contenttypes', 'ContentType')
+    Setor = apps.get_model('colaboradores', 'Setor')
     ct, _ = ContentType.objects.get_or_create(app_label='colaboradores', model='setor')
-    Permission.objects.get_or_create(codename='rbac_gestao_campo', content_type=ct,
-                                     defaults={'name': 'Gestao de campo no app'})
+    permissao, _ = Permission.objects.get_or_create(
+        codename='rbac_gestao_campo', content_type=ct, defaults={'name': 'Gestao de campo no app'})
+    for setor in Setor.objects.filter(competencia='ti', group__isnull=False):
+        setor.group.permissions.add(permissao)
 
 
 def backward(apps, schema_editor):
```

**Mão única.** A migration determina o rito de verificação final. `CLAUDE.md:163-178`.

Perguntas de lei = 0.

## 22/12 20:08 · sessao fbb224ad2305 · PREVIEW-REOFERECE-RECUSADA · leitura · origem=Code

RESUMO: achado | proximo: conferir as duas revisoes e rodar a sonda na sombra | onde: app/chamados/services/validacao.py:1196

```python
import collections
import json
import time

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.test import RequestFactory
from django.utils import timezone
from django_tenants.utils import schema_context

import chamados.services.validacao as V
from chamados.catalogo.recusa import traduzir_recusa
from chamados.models import PerguntaDisputa
from colaboradores.models import Empresa
from core.models import LogAuditoria
from escala.services.leitor_celula import grade_da_celula
from ponto.janelas import janela_atual
from ponto.models import Batida
from ponto.services.dia_pago import por_dia_da_grade


TETO = 200
COMPETENCIAS = ('11/2026', '12/2026', '01/2027')
MOTIVOS = ('competencia_entregue', 'data_em_disputa', 'paridade', 'outro')


class Desfaz(Exception):
    pass


def contagens():
    return (
        PerguntaDisputa.objects.filter(validada_em__isnull=False).count(),
        Batida.objects.count(),
        LogAuditoria.objects.count(),
    )


def competencia(dia, empresa):
    if dia is None:
        return 'FORA_SEM_DATA'
    fim = janela_atual(dia, empresa)[1]
    comp = fim.strftime('%m/%Y')
    return comp if comp in COMPETENCIAS else 'FORA_' + comp


# Captura do retorno da porta real.
VISTO = {}
_val = V.validar_pergunta


def espia(pid, *a, **k):
    r = _val(pid, *a, **k)
    VISTO[int(pid)] = r
    return r


def motivo_recusa(ref, texto_lote):
    r = VISTO.get(ref, {})
    estado = r.get('estado', 'nao_chamou')
    erros = r.get('erros') or []
    texto = erros[0] if erros else (r.get('msg') or texto_lote)
    codigo, _, _ = traduzir_recusa(texto)

    if estado == 'bloqueada_competencia_entregue':
        motivo = 'competencia_entregue'
    elif codigo == 'DATA_EM_DISPUTA':
        motivo = 'data_em_disputa'
    elif codigo in ('PARIDADE', 'PARIDADE_METADES') or estado in (
        'bloqueada_paridade', 'recusada_paridade'
    ):
        motivo = 'paridade'
    else:
        motivo = 'outro'

    return motivo, estado, codigo, texto


# Ganchos do x_1, executados sob a transacao descartavel.
BASE = [None]
SOLTANDO = [False]
FALHAS = collections.Counter()
_sai = transaction.Atomic.__exit__


def solta():
    if SOLTANDO[0]:
        return
    SOLTANDO[0] = True
    try:
        while connection.run_on_commit and not connection.needs_rollback:
            fila, connection.run_on_commit = connection.run_on_commit, []
            for _sids, fn, robust in fila:
                try:
                    with transaction.atomic():
                        fn()
                except Exception as exc:
                    if not robust:
                        raise
                    nome = getattr(fn, '__qualname__', type(fn).__name__)
                    chave = (type(exc).__name__, nome)
                    FALHAS[chave] += 1
                    print('GANCHO_FALHA', *chave, 'robust=True', flush=True)
    finally:
        SOLTANDO[0] = False


def sai(self, et, ev, tb):
    r = _sai(self, et, ev, tb)
    if (
        et is None
        and BASE[0] is not None
        and connection.in_atomic_block
        and len(connection.atomic_blocks) == BASE[0]
    ):
        solta()
    return r


def minutos_do_dia(colab, dia):
    if dia is None:
        return None, 'sem_data_evento'

    grade = grade_da_celula(colab, dia, dia)
    linhas = [d for d in grade['dias'] if d['data'] == dia]
    if not linhas:
        return None, 'grade_sem_linha'

    assert len(linhas) == 1, (colab.pk, dia)

    abono, previsto, realizado = por_dia_da_grade(grade)

    if dia not in abono and dia not in previsto and dia not in realizado:
        return None, linhas[0]['tipo_dia']

    return (
        (previsto.get(dia, 0), realizado.get(dia, 0)),
        None,
    )


def imprime(tag, comp, empresa, motivo, numeros):
    pessoas, respostas, dias, previsto, realizado, falta = numeros
    print(
        f'{tag} {comp}|{empresa}|{motivo}|'
        f'{pessoas}|{respostas}|{dias}|'
        f'{previsto:.2f}|{realizado:.2f}|{falta:.2f}'
    )


def medida(tag, comp, empresa, motivo, refs, info, minutos):
    pares = {(info[ref][2], info[ref][3]) for ref in refs}
    pessoas = {cid for cid, _dia in pares}
    previsto = realizado = 0
    sem_medida = collections.Counter()

    for par in pares:
        valor, causa = minutos[par]
        if valor is None:
            sem_medida[causa] += 1
        else:
            previsto += valor[0]
            realizado += valor[1]

    numeros = (
        len(pessoas), len(refs), len(pares),
        previsto, realizado, previsto - realizado,
    )

    imprime(tag, comp, empresa, motivo, numeros)

    for causa, n in sorted(sem_medida.items()):
        print(f'SEM_MEDIDA {comp}|{empresa}|{motivo}|{causa}|{n}')

    assert len(pares) == sum(sem_medida.values()) + sum(
        minutos[par][0] is not None for par in pares
    )
    return numeros


def relatorio(refs, info, rec, nao, pend, colabs, empresas):
    motivos = {}
    minutos = {}

    for ref in sorted(rec):
        comp, emp, cid, dia = info[ref]
        motivo, estado, codigo, texto = motivo_recusa(ref, rec[ref])
        motivos[ref] = motivo

        print(f'DET {ref}|{cid}|{dia}|{comp}|{motivo}')

        if motivo == 'outro':
            print('OUTRO', ref, estado, codigo,
                  json.dumps(texto, ensure_ascii=False))

        par = (cid, dia)
        if par not in minutos:
            minutos[par] = minutos_do_dia(colabs[cid], dia)

    print('MEDIDA comp|empresa|motivo|pessoas|respostas|dias|'
          'previsto_min|realizado_min|falta_min')
    print('TOTAL_OFERTA comp|empresa|oferecidas|validadas|'
          'recusadas|validadas_sem_gravar|reoferecidas')
    print('SEM_MEDIDA comp|empresa|motivo|causa|dias')

    por_escopo = collections.defaultdict(set)

    for ref in refs:
        comp, emp, _cid, _dia = info[ref]
        for chave in (
            (comp, emp), (comp, 'TODAS'),
            ('TODAS', emp), ('TODAS', 'TODAS'),
        ):
            por_escopo[chave].add(ref)

    extras = sorted({info[ref][0] for ref in refs} - set(COMPETENCIAS))

    for comp in (*COMPETENCIAS, *extras, 'TODAS'):
        for emp in (*sorted(empresas), 'TODAS'):
            oferecidas = por_escopo[(comp, emp)]
            recusadas = oferecidas & rec.keys()
            subtotais = []

            for motivo in MOTIVOS:
                grupo = {ref for ref in recusadas if motivos[ref] == motivo}
                subtotais.append(medida(
                    'MEDIDA', comp, emp, motivo, grupo, info, minutos
                ))

            total = medida(
                'TOTAL', comp, emp, 'TODOS', recusadas, info, minutos
            )

            soma = tuple(sum(v) for v in zip(*subtotais))
            sobreposicao = tuple(a - b for a, b in zip(soma, total))

            assert soma[1] == total[1]

            imprime('TOTAL_SOMA_MOTIVOS', comp, emp, 'TODOS', soma)
            imprime('TOTAL_SOBREPOSICAO', comp, emp, 'TODOS', sobreposicao)

            print(
                f'TOTAL_OFERTA {comp}|{emp}|{len(oferecidas)}|'
                f'{len(oferecidas - recusadas)}|{len(recusadas)}|'
                f'{len(oferecidas & nao.keys())}|{len(recusadas & pend)}'
            )


with schema_context('juliani'):
    with connection.cursor() as k:
        k.execute('select current_database()')
        assert k.fetchone()[0] == 'sombra', 'NAO_E_SOMBRA'

    assert not connection.in_atomic_block
    assert not connection.run_on_commit

    agora, antes = timezone.now(), contagens()
    print('AGORA', agora.isoformat())
    print('CONTAGENS_ANTES', antes)

    ult = LogAuditoria.objects.filter(
        acao='validou_lote_tela'
    ).order_by('-pk').first()

    autor = getattr(ult, 'usuario', None)
    autor = autor or get_user_model().objects.filter(
        is_superuser=True, is_active=True
    ).order_by('pk').first()
    assert autor is not None

    transaction.Atomic.__exit__ = sai
    V.validar_pergunta = espia

    fora_ = transaction.atomic()
    fora_._from_testcase = True

    try:
        with fora_:
            t0 = time.monotonic()
            f = V.fila_validar_classificada(agora=agora)
            itens = f['por_classe'][V.LOTE_A]
            refs = [x['ref'] for x in itens]

            assert len(refs) == len(set(refs))

            print('FILA total', f['total'], 'contagem', f['contagem'],
                  'classe_A', len(refs),
                  'segundos', round(time.monotonic() - t0, 1), flush=True)

            empresas = Empresa.objects.in_bulk()
            colabs = {}
            info = {}

            for x in itens:
                p = x['pergunta']
                c = p.disputa.colaborador
                colabs[c.pk] = c
                comp = competencia(p.data_evento, empresas[c.empresa_id])
                info[x['ref']] = (comp, c.empresa_id, c.pk, p.data_evento)

            BASE[0] = len(connection.atomic_blocks)
            rec, nao, ok = {}, {}, 0

            for i in range(0, len(refs), TETO):
                t0 = time.monotonic()
                leva = refs[i:i + TETO]
                rq = RequestFactory().post('/chamados/lote/', {'refs': leva})
                rq.user = autor

                r = V.validar_lote_classe_a(rq, [str(x) for x in leva])
                solta()

                assert not r['erros'], r['erros']
                assert r['validadas'] + len(r['recusados']) == len(leva)

                ok += r['validadas']
                rec.update({x['ref']: x['motivo'] for x in r['recusados']})
                nao.update({x['ref']: x['motivo'] for x in r['nao_gravados']})

                print('LEVA', i // TETO + 1,
                      'pedidas', len(leva),
                      'validadas', r['validadas'],
                      'recusadas', len(r['recusados']),
                      'validadas_sem_gravar', len(r['nao_gravados']),
                      'segundos', round(time.monotonic() - t0, 1), flush=True)

            assert ok + len(rec) == len(refs)
            assert set(rec) <= set(refs)
            assert set(nao) <= set(refs) - set(rec)

            print('SOMA pedidas', len(refs), 'validadas', ok,
                  'recusadas', len(rec), 'confere', True)

            t0 = time.monotonic()
            pend = {
                x['ref']
                for x in V.fila_validar_classificada(agora=agora)['por_classe'][V.LOTE_A]
            }

            print('REOFERECE', len(set(rec) & pend), 'de', len(rec),
                  'classe_A_agora', len(pend),
                  'segundos', round(time.monotonic() - t0, 1))

            relatorio(refs, info, rec, nao, pend, colabs, empresas)

            print('GANCHOS com falha', sum(FALHAS.values()),
                  dict(sorted(FALHAS.items())))

            raise Desfaz

    except Desfaz:
        pass
    finally:
        BASE[0] = None
        transaction.Atomic.__exit__ = _sai
        V.validar_pergunta = _val

        depois = contagens()
        igual = depois == antes
        print('CONTAGENS_DEPOIS', depois)
        print('DESFEITO igual', igual, antes, depois)

    assert igual
    print('FIM_OK')
```

### Funções reais utilizadas

| Função | Fonte |
|---|---|
| `fila_validar_classificada`, `LOTE_A` | app/chamados/services/validacao.py:1442, 1292 |
| `validar_lote_classe_a` | app/chamados/services/validacao.py:1196 |
| `validar_pergunta` | app/chamados/services/validacao.py:708 |
| `traduzir_recusa` | app/chamados/catalogo/recusa.py:96 |
| `janela_atual` | app/ponto/janelas.py:72 |
| `grade_da_celula` | app/escala/services/leitor_celula.py:494 |
| `por_dia_da_grade` | app/ponto/services/dia_pago.py:399 |

**Minutos:** exposição do dia depois do clique, medida pela mesma derivação de previsto e realizado que alimenta a prontidão da folha. Trata-se de realizado limitado ao previsto por dia. A quantidade de minutos que a cura devolveria permanece [nao verificado]. (app/folha/export.py:329, 1270; app/ponto/services/dia_pago.py:399)

**Fechamento das somas:** cada grupo deduplica `(colaborador, data_evento)`. `TOTAL` deduplica também entre motivos. `TOTAL_SOBREPOSICAO` explica a diferença entre a soma dos grupos e o total distinto. (script acima, funções `medida` e `relatorio`)

**Motivos:** `COMPETENCIA_APROVADA` fica em `outro`, preservando o texto, pois a tradução também abrange competência aprovada. A entrega K6 tem estado específico. (app/chamados/catalogo/recusa.py:50; app/chamados/services/materializacao.py:798)

### Conferência das revisões

**Pendente.** Os dois comandos `git show`, para `b678e125c` e `main`, falharam por ausência do repositório Git. O wrapper entrega uma cópia por `git archive`. (bin/codex_pergunta.sh:34)

Na cópia, todos os nomes acima e as classes importadas existem. A compatibilidade dos imports com ambas as revisões e quais funções mudaram ficam [nao verificado]. As classes estão em app/chamados/models.py:3005, app/colaboradores/models.py:40, app/core/models.py:285 e app/ponto/models.py:12.

A cópia contém a guarda individual `ato_humano` da competência. O lote chama a validação comum pela ação do admin. (app/ponto/services/fechamento.py:2026; app/chamados/services/acoes_disputa.py:26; app/chamados/services/validacao.py:1258)

### Tempo

Podem sair as três passagens de `fora_da_folha`, as comparações de entrada na folha, as consultas de trilha histórica e o `DEPOIS_JULGADO`. A medida utiliza diretamente a grade dos dias recusados, uma consulta por par distinto. (x_1, anexo fornecido; app/folha/export.py:329)

Permanecem as duas prévias, as levas reais de 200 e os ganchos. O tempo economizado é [nao verificado].

### Limites

- O tratamento dos ganchos deixa subir as exceções não robustas. A equivalência integral com o Django 5.2.14 fica [nao verificado]. (app/requirements.txt:13)
- Existe callback do cartório que exige estar fora de `atomic`. A simulação transacional do x_1 pode deixar esse callback sem executar seu julgamento. (app/ponto/services/cartorio.py:2462)
- O aval consta no CORTES e é compatível com a medição pela autoridade real exigida no CLAUDE. (app/docs/CORTES.md:1289; CLAUDE.md:28)
- Execução da sonda, números das duas rodadas e igualdade do estado integral do banco [nao verificado]. `DESFEITO` confere as três contagens herdadas do x_1.

O conteúdo de `r.md` está integralmente nesta resposta. A regra de somente leitura foi respeitada.

## 22/12 20:05 · sessao cf9c75fd5c1a · PREVIEW-REOFERECE-RECUSADA · verificador · origem=Code

RESUMO: verde | proximo: medir antes e depois da O121 na sombra, com reversao integral | onde: app/docs/CORTES.md:1289

### 1. ENTRADA-DE-OBRA, FOLHA-ESTRATIFICA e LACO-MEDE-IMPACTO

**Cumpre como autorização para medir.** A decisão sobre a construção continua pendente, conforme o literal «nem (a) nem (b) ainda, primeiro a medida». `app/docs/CORTES.md:1289`

A medida exigida pela lei é mais completa que o PRONTO do aval.

| Exigência literal da lei | Situação no aval |
|---|---|
| «Colabs e dias medidos pela funcao real, e minutos por comp.» `CLAUDE.md:263` | Pede pessoas, respostas e minutos. Falta contar dias distintos. |
| «afetados pelo rotulo do juiz real» `CLAUDE.md:265` | Pede agrupamento por motivo. |
| «filtro so com atributo de causa (nunca id de colab)» `CLAUDE.md:265-266` | Não explicitado. |
| «filtro testado no universo inteiro da comp ate falso positivo e falso negativo zerados» `CLAUDE.md:266-267` | Não pedido. |
| «conferido na comp anterior sem ajuste» `CLAUDE.md:268` | Não pedido expressamente. |

O LACO ainda exige considerar o limite de impacto: «Abaixo de 10 colabs e sem dinheiro errado ja exportado, reduz o escopo a lista ao DP ou aviso». `CLAUDE.md:250-253`

**Fila:** completar essas exigências antes da decisão de abertura. A existência de dinheiro errado já exportado está [nao verificado]. A insuficiência atual da medida não impede realizá-la. `CLAUDE.md:258-269`

### 2. Cortes vivos

Nenhum impedimento à medida foi encontrado nos cortes pertinentes.

- MEDIR-LOTE-CLASSE-A autoriza expressamente «so sombra, com tudo desfeito no fim». `app/docs/CORTES.md:985`
- GERAR-TXT-NAO-FECHA proíbe «cron ou lote passar a escrever em mes antigo». A execução da sonda deve respeitar essa guarda. `app/docs/CORTES.md:972`
- POUSO-REGRAVA determina «em producao, sem usar a sombra» para a regravação específica do seu item (2). O novo aval autoriza expressamente a medida das competências 11, 12 e 01/2027 na sombra. `app/docs/CORTES.md:1264,1289-1291`

### 3. Antes e depois da O121

**Cumpre.** O BACKLOG registra «22/12 19:57 fatia 1/3 no ar a2a2fc9e8». O código anterior consta como «no ar b678e125c». `app/docs/BACKLOG.md:1413`, `app/docs/CORTES.md:1107`

A PARADA 5 autoriza o encaixe técnico: «desenho de encaixe, caminho de codigo». `.claude/skills/paradas-e-avais/SKILL.md:40`

O mecanismo existente suporta a comparação: «`SOMBRA_ARVORE` e a unica coisa que muda -- settings, banco, proxy morto, cpuset de teste, app read-only e a guarda `E_SOMBRA` continuam sendo os mesmos». `bin/sombra.sh:176-178`

A identidade efetiva das duas árvores e do estado inicial dos dados está [nao verificado]. O `--rodar` atualiza a lavra da sombra antes da execução, detalhe relevante para garantir a mesma fotografia nas duas medidas. `bin/sombra.sh:622-626`

### 4. Executar a gravação e desfazer

**Cabe no aval de medida**, mediante reversão integral na sombra. O precedente manda literalmente «Rodar a funcao real validar_lote_classe_a» e «so sombra, com tudo desfeito no fim». `app/docs/CORTES.md:985`

A função é efetivamente escritora: «Valida em MASSA e SO a classe A. Escritor unico das DUAS portas». Seu `atomic` interno tem «Fronteira de rollback: so este item». Portanto, o ensaio necessita da transação exterior desfeita ao final. `app/chamados/services/validacao.py:1196-1202,1245-1248`

A separação de produção está prevista pela guarda que exige `current_database()=="sombra"`. `bin/sombra.sh:67-80`

A execução e a reversão efetivas das próximas duas sondas estão [nao verificado].

### 5. Minutos do dia da resposta

A função adequada para dimensionar a jornada afetada é `minutos_previstos_do_dia(colab, data)`, cujo contrato literal é «Jornada LIQUIDA prevista (minutos) de um colaborador em uma data». `app/escala/utils.py:2427-2430`

O dia vem de `data_do_fato_de`, que devolve «`(data_evento, divergencia: bool, data_turno)`». A competência vem de `janela_atual`, que responde pelo período que contém a data. `app/chamados/services/fio.py:40-54`, `app/ponto/janelas.py:72-75`

**Rótulo honesto:** minutos de jornada prevista dos dias afetados pelas recusas, contando cada pessoa-dia uma vez. `app/escala/utils.py:2427-2430`

Existe também `realizado_do_dia`, autoridade dos minutos realizados. `app/ponto/turnos.py:757-758`

Minutos efetivamente perdidos na folha por causa da recusa estão [nao verificado]. A LEI-AKITA exige «Rotulo diz o que a conta faz». `CLAUDE.md:30`

### 6. Contradições

Nenhuma contradição impeditiva encontrada. Ambos os avais reservam a decisão ao Ronald e mantêm a construção fechada. O anterior diz «sem construtor: eu decido de manha» e o atual «O contrato do censo_1 fica guardado como esta». `app/docs/CORTES.md:985,1292-1293`

A O121 distingue o ato humano individual do lote. `_k6_que_barra` mantém `ato_humano=False` como padrão, e a casca usada pelo lote chama a validação ordinária. As duas medidas podem legitimamente produzir números iguais. `app/chamados/services/materializacao.py:890-915`, `app/chamados/services/acoes_disputa.py:27-31`

**Fila:**

- O aval anterior menciona 551 perguntas. O recorte fornecido registra 600. A causa da diferença está [nao verificado]. `app/docs/CORTES.md:985`, `app/docs/RELATO.md:8` (anexo x_2).
- A referência do censo ao corte anterior em `CORTES.md:977` está deslocada. O literal vive na linha 985. `app/docs/CORTES.md:985`
- O horário de 14:53 indicado na pergunta difere das 15:24 registradas no recorte. O horário efetivo está [nao verificado]. `app/docs/RELATO.md:8` (anexo x_2).

**Veredito verde para a medida**, com a construção subordinada à resposta do Ronald. `app/docs/CORTES.md:1292-1294`

## 22/12 19:53 · sessao ba40d89241d4 · PREVIEW-REOFERECE-RECUSADA · censo · origem=Code

RESUMO: achado | proximo: devolver contrato e medida ao chat para aval de construcao | onde: app/chamados/services/validacao.py:1404

## 1. Autorização

**A construção ainda depende de decisão do Ronald.** O item (5) do aval MEDIR-LOTE-CLASSE-A-2212-0029 diz literalmente:

> Com os numeros, brief pronto da PREVIEW-REOFERECE-RECUSADA, que esta no BACKLOG sem vez, sem construtor: eu decido de manha.

`app/docs/CORTES.md:977`

- A autorização geral da L-008 está subordinada ao escopo literal da L-004. `app/docs/LEIS.md:62,66`
- O corte da O121 autoriza o ato individual do admin e proíbe expressamente ampliar a escrita do lote em competência entregue. `app/docs/CORTES.md:956-966`
- O BACKLOG ainda registra a PREVIEW sem vez. Sua antiga obra-mãe, LOTE-VALIDAR-VIRA-JOB, consta como fechada. `app/docs/BACKLOG.md:2760,2322`

O resultado desta leitura é o contrato para apreciação no chat.

## 2. ENTRADA-DE-OBRA

**LOTE: de 600, passam 549, recusam 51, destrava 17 pessoas da 12.** (`x_1_leitura.md:3`, anexo fornecido).

O aval mencionava 551 perguntas. A causa da diferença de universo é [nao verificado]. `app/docs/CORTES.md:977`

| Pergunta | Resposta |
|---|---|
| **(1) Já faz ou é produção?** | ESTRUTURA. A classificação oferece perguntas cuja recusa já é determinável pelas guardas existentes. A classe A termina sem consultá-las. `app/chamados/services/validacao.py:1361-1404` |
| **(2) Quanto afeta?** | 41 recusas antecipáveis, 12 colaboradores. Entre as 600 respostas, 28 recusas por entrega, 13 por data e 10 por paridade. `x_1_leitura.md:3-4` |
| **(3) Cabe em saída existente?** | Sim. Conferir data, Resolver individual e lista ao DP são as saídas para os casos concretos. A incoerência da oferta exige corrigir o classificador existente. `app/chamados/services/validacao.py:1115-1174`, `app/ponto/services/veredito_celula.py:344`, `app/chamados/services/validacao.py:1404` |
| **(4) Depende de juiz em obra?** | Sim. Consome a guarda de competência cuja composição mudou na O121 e a derivação do slot utilizada pela DIA. Cabe como fatia da O121 após os pousos indicados. `app/chamados/services/materializacao.py:890-915`, `app/chamados/juizes.py:415-429`, `CLAUDE.md:273-276` |
| **(5) Apetite** | Duas voltas, conforme o anexo. Esgotado o teto, reduzir ou encerrar pela saída (3). `x_1_leitura.md:1`, `CLAUDE.md:277-281` |

### Estratificação da medida

| Causa | Perguntas | Colaboradores |
|---|---:|---:|
| Competência entregue | 28 | 8 |
| Data em disputa | 13 | 5 |
| União das duas guardas | 41 | 12 |
| Paridade | 10 | 9 |

Fonte das quatro linhas: `x_1_leitura.md:4`.

- Na competência 12, o ensaio destravou 13 colaboradores da empresa 2 e quatro da empresa 3. `x_1_leitura.md:3`
- Os 17 destravados são efeito da execução medida do lote. O número atribuível à futura correção da oferta é [nao verificado].
- Colaboradores afetados por competência, dias distintos, minutos por competência, dinheiro exportado incorreto, falsos positivos e negativos no universo integral e conferência da competência anterior são [nao verificado].

O conjunto estrutural medido tem 12 colaboradores. O cumprimento integral do item (2), inclusive seu recorte por competência, permanece pendente de medida. `CLAUDE.md:263-269`

## 3. Conferência do x_1 na árvore

### 3.1 Origem e guardas

| Sítio | Conferência |
|---|---|
| `classe_do_lote` | Agora começa em `app/chamados/services/validacao.py:1361`. O retorno A está em `:1404`. O `:1349` do anexo ficou deslocado. |
| `entrega_que_barra_a_validacao` | Está em `app/chamados/services/validacao.py:214-229`. Continua devolvendo `None` ou `(estado, texto)`. |
| `_k6_que_barra` | Está em `app/chamados/services/materializacao.py:890-915`. Distingue lote de ato humano individual. |
| `_data_em_disputa` | Está em `app/chamados/services/materializacao.py:187-195`. Consulta `data_do_fato_de` e o carimbo de conferência. |
| `validar_lote_classe_a` | Está em `app/chamados/services/validacao.py:1196-1278`. Continua descartando o detalhe da classificação nas duas recusas fora de A. |
| `acoes_disputa.py:57` | Continua compondo o aviso mediante o texto e a ação genérica do catálogo, inclusive quando a validação ficou registrada. `app/chamados/services/acoes_disputa.py:49-58` |
| `_copiloto.html:241` | Continua dizendo literalmente `tolerancia legal`. `app/templates/core/_copiloto.html:241` |

**A cura continua na origem.** Imediatamente antes de `return LOTE_A, d`, cabe perguntar as duas guardas reais e devolver B com o estado e o texto da recusa. `app/chamados/services/validacao.py:1400-1404`, `CLAUDE.md:11-16`

### 3.2 Efeito da O121

- Para o lote, `ato_humano=False` conserva o K6 das metades de intervalo. TXT vigente barra pelo dia do fato. `app/chamados/services/materializacao.py:885-915`
- `acao_validar_pergunta` chama `validar_pergunta` sem ativar `ato_humano`. A própria assinatura da validação exige `somente_pergunta` para o ato humano especial. `app/chamados/services/acoes_disputa.py:27-31`, `app/chamados/services/validacao.py:708-710,759-761`
- O Resolver chama a validação individual com `somente_pergunta=True, ato_humano=True`. A guarda desse caminho verifica competência trancada, holerite próprio publicado e GUARDA_COMPETENCIA. `app/ponto/services/veredito_celula.py:344`, `app/ponto/services/fechamento.py:2026-2074`
- A guarda K6 dispensa eleger a irmã, pois ambas pertencem à mesma disputa e ao mesmo dia do fato. `app/chamados/services/validacao.py:224-229`, `app/chamados/services/materializacao.py:140-173`
- A competência aprovada sem TXT continua fora do veto antecipado K6. A guarda de escrita F6 permanece operante. `app/chamados/services/materializacao.py:934-961`, `app/ponto/janelas.py:87-104`

Portanto, a proposta do anexo precisa preservar explicitamente o contexto de **lote** da guarda, conforme o corte da O121. `app/docs/CORTES.md:964`

### 3.3 Data e paridade

- A guarda da data usa a autoridade do dia do chamado, que prioriza a célula ligada e considera datas declaradas no contexto. Ausência de data comparável significa ausência de divergência. `app/chamados/services/fio.py:40-95`, `app/chamados/juizes.py:90-132`
- Conferir data grava a confirmação de que vale o dia do fato, com autor e justificativa. A próxima leitura da guarda libera a pergunta conferida. `app/chamados/services/validacao.py:1158-1174`, `app/chamados/services/materializacao.py:191-195`
- A DIA trouxe à classificação a aceitação da irmã física única, complementar e em instante distinto. Esse controle está antes do retorno A. `app/docs/BACKLOG.md:2954`, `app/chamados/services/validacao.py:1392-1404`, `app/chamados/services/materializacao.py:140-151`
- A recusa terminal por paridade exige lastro comprovado. A via persistida é `VIA_PARIDADE_RECUSADA`. A testemunha já possui a frase correta, orientando a corrigir a batida vizinha quando houver discordância. `app/chamados/services/materializacao.py:1689-1713,966-975`
- A instrução genérica do catálogo termina em “depois valide novamente”. Isso explica a mensagem impossível apontada no anexo. `app/chamados/catalogo/recusa.py:45-49`, `app/chamados/services/validacao.py:788-790`

### 3.4 As 17 validadas com aviso

O anexo relata 11 encerradas sem gravar o próprio ponto e seis que gravaram, recebendo aviso sobre outra pergunta. `x_1_leitura.md:5`

Há correspondência no código para os dois comportamentos:

- O service distingue erros próprios de erros das irmãs. A casca devolve `aviso` também quando a pergunta principal gravou e outra ficou impedida. `app/chamados/services/validacao.py:924-964`, `app/chamados/services/acoes_disputa.py:74-81`
- O executor do lote inclui toda validada cuja resposta da casca seja diferente de `sucesso` em `nao_gravados`. Isso permite contabilizar incorretamente o aviso da irmã. `app/chamados/services/validacao.py:1267-1276`
- A hipótese de máscara da sombra para cinco casos é [nao verificado].

Há ainda um leitor da instrução genérica no followup da recusa, escrito por `_carimbar_recusa`. A paridade terminal também pode chegar a esse escritor pelo `finally`. `app/chamados/services/materializacao.py:1962,1991-1997,2320-2330`

### 3.5 Os 30 minutos e a apresentação

- A prévia da Central já usa a expressão “tolerancia do marco do dia”. `app/templates/chamados/partials/_lote_preview.html:14`
- O envelope lê `TOLERANCIA_CONFORMIDADE_MIN`, atualmente 10. A janela de conflito é de 60 minutos. `app/chamados/services/validacao.py:1311-1316`, `app/ponto/motor_calculo_v2.py:60`
- A mensagem genérica de recusa já lê esses valores dinamicamente. `app/chamados/services/validacao.py:1191-1193`
- Resta a palavra “legal” na mensagem do copiloto. `app/templates/core/_copiloto.html:241`

**Achado de apresentação:** devolver o motivo no detalhe de B, sozinho, não o torna visível na prévia. A view envia somente rótulos agregados das classes excluídas. O resultado do POST já renderiza o motivo de cada recusada, mas das validadas sem gravar mostra somente os IDs. `app/chamados/views_cobrar.py:386-392`, `app/templates/chamados/partials/_lote_preview.html:7-15`

### 3.6 Custo das duas guardas por pergunta

A fila usa `select_related('disputa__colaborador')` e prefetch de decisões. Classifica o universo inteiro antes de cortar as primeiras 200 A. `app/chamados/juizes.py:1971-1976`, `app/chamados/services/validacao.py:1452-1467`

| Guarda | Consultas incrementais pelo código |
|---|---|
| K6, pergunta fora do intervalo | Zero consultas próprias de K6. `app/chamados/services/materializacao.py:885-907` |
| K6, metade de intervalo com dia | Uma eventual leitura de `colaborador.empresa`, uma consulta das exportações da tripla e outra de vigência se houver registros. Total de 1 a 3. `app/chamados/services/materializacao.py:908-914`, `app/folha/export.py:694-708`, `app/folha/models.py:203-226` |
| Eleição da irmã para K6 | Zero. A consulta foi dispensada. `app/chamados/services/validacao.py:224-229` |
| Data em disputa | Zero com memo. Com destino já carregado, até uma consulta da célula ligada ao chamado. Sem destino, até uma consulta do chamado-container e uma da célula dele. Total de 0 a 2. `app/chamados/services/fio.py:75-95,117-118`, `app/chamados/juizes.py:102-104` |

`delta_da_resposta` já acessa `perg.chamado_destino`, aquecendo essa relação antes do ponto proposto para as novas guardas. `app/chamados/juizes.py:2152-2154`

O custo incremental no caminho que chegaria a A pode atingir cinco consultas por metade de intervalo, considerando histórico de TXT revogado, relações frias e passagem pelas duas guardas. Em caso de veto K6, a guarda da data pode ser dispensada. O número efetivo depende das relações já carregadas. `app/folha/export.py:702-708`, `app/chamados/services/fio.py:75-95`

Na execução, há classificação inicial por item e nova classificação sob a trava. `app/chamados/services/validacao.py:1236-1260`

Cada leva de 200 levou 542 a 580 segundos na sombra, em uma requisição. Esse é o tempo da execução medida, conforme `x_1_leitura.md:14`. Tempo e consultas da prévia, antes e depois da cura, e tempo em produção são [nao verificado].

## 4. Contrato do construtor

**Padrão** — Single Source of Truth / fonte única. A classificação da oferta passa a consumir as guardas da escrita. `app/docs/GLOSSARIO.md:11`, `CLAUDE.md:11-16`

decisoes:

- **D1 — Origem.** No ponto imediatamente anterior a `return LOTE_A, d`, consumir `entrega_que_barra_a_validacao(perg)` no contexto ordinário e, se passar, `_data_em_disputa(perg)`. Cada veto retorna `LOTE_B`, preservando `d`, com `porque` igual ao estado existente e `motivo` igual ao texto da guarda. Para data, usar `bloqueada_data`, já empregado pela testemunha. `app/chamados/services/validacao.py:1404`, `app/chamados/services/materializacao.py:1017-1025`
- **D2 — Reclassificação.** Consumir o texto de D1 nos dois pontos da recusa de `validar_lote_classe_a`. Preservar `_motivo_fora_de_a()` para os demais bloqueios de classe. Manter a releitura sob a trava, a transação por item e a passagem pela porta da validação. `app/chamados/services/validacao.py:1236-1260`
- **D3 — Motivo visível.** A prévia existente deve transportar e renderizar referência e motivo das exclusões pelas duas guardas. A Central e o copiloto devem ler esse detalhe já calculado. Seus resultados devem exibir o texto devolvido pelo executor quando houver recusa entre a oferta e o clique. `app/chamados/views_cobrar.py:305-322,384-410`, `app/templates/chamados/partials/_lote_preview.html:7-15`, `app/templates/core/_copiloto.html:232-256`
- **D4 — Paridade terminal.** Transportar ao resultado da validação o desfecho já conhecido pela via persistida. Na apresentação, usar o estado e a orientação existentes para `recusada_paridade`. Preservar a ação de corrigir e validar nos casos ainda pendentes. A mesma orientação terminal deve chegar ao followup gerado pela recusa. `app/chamados/services/validacao.py:913-944`, `app/chamados/services/acoes_disputa.py:49-58`, `app/chamados/services/materializacao.py:966-975,1991-1997`
- **D5 — Aviso da irmã.** Conservar a distinção entre o desfecho da pergunta pedida e os avisos das demais. A lista `nao_gravados` deve corresponder às recusas próprias. A pergunta que gravou conserva o aviso identificando a irmã. `app/chamados/services/validacao.py:924-964,1267-1276`, `app/chamados/services/acoes_disputa.py:74-81`
- **D6 — Texto.** Substituir “tolerancia legal” por “tolerancia do marco do dia” no copiloto. `app/templates/core/_copiloto.html:241`, `app/templates/chamados/partials/_lote_preview.html:14`
- **D7 — Vigência.** Reavaliar as guardas a cada item, inclusive sob a trava. A consulta deve observar o estado produzido pela validação anterior do mesmo lote. `app/chamados/services/validacao.py:1228-1260`
- **D8 — Desempenho.** Medir tempo e consultas da prévia real antes e depois, com o mesmo universo e separação do custo incremental das guardas. A medida volta pelo ambiente com banco já existente. `x_1_leitura.md:12`, `CLAUDE.md:29-30`

leitores:

- `app/chamados/services/validacao.py:1236,1257` — executor, recusa inicial e recusa sob trava.
- `app/chamados/services/validacao.py:1453-1467` — classificador da fila, contagens, detalhes, idade e seleção das primeiras 200 A.
- `app/chamados/views_cobrar.py:305-322` — proposta JSON do copiloto.
- `app/chamados/views_cobrar.py:365-392` — contador do botão e prévia da Central.
- `app/chamados/views_cobrar.py:279-285,405-410` — resultados das duas portas web.
- `app/core/views_ia.py:135-151,172-203` — proposta do chat, confirmação e apresentação do resultado.
- `app/api/views_mensageria.py:554-566` — classe da fila exposta à mensageria. Usa `classe_do_lote` para substituir a classe do laudo auxiliar.
- `app/templates/chamados/partials/_lote_preview.html:7-27` — contagem, motivos de recusa, refs oferecidas e resultado.
- `app/templates/core/_copiloto.html:227-256` — proposta e resultado JSON.
- `app/chamados/services/validacao.py:192,288-337,379-400,1078` — leitura do `recusa_motivo` para foto, devolução e auditoria.
- `app/chamados/services/materializacao.py:1980-1997` — comparação do motivo persistido e tradução para o followup.
- `app/chamados/services/explicador.py:118` — motivo da pendência do admin.
- `app/chamados/services/passivo_validado.py:73` — campo da foto do passivo.
- `app/ponto/services/flip_auto.py:122-139` — extrai identificação e tipo da batida vizinha do motivo gravado.
- `app/chamados/management/commands/bug_par_103.py:70` — exposição do motivo da recusa.
- `app/chamados/management/commands/auditar_invariantes_chamados.py:541,1086-1091,1140-1141` — auditoria de recusas sem motivo.
- `app/templates/chamados/partials/modal_fio.html:234` e `app/templates/chamados/partials/_card_atendimento.html:193-197` — leitura do motivo persistido.
- `app/chamados/services/acoes_disputa.py:103`, `app/chamados/services/fio.py:874`, `app/ponto/services/veredito_celula.py:333` — consumidores do motivo digitado no POST.
- `app/templates/chamados/partials/modal_fio.html:62,338`, `app/templates/chamados/partials/_pergunta_card.html:133` — entrada do motivo humano.
- `app/chamados/catalogo/recusa.py:96-107`, `app/chamados/services/acoes_disputa.py:50-58`, `app/chamados/services/validacao.py:971-982` — tradução do motivo para apresentação.
- `bin/sombra_regras_pessoais.py:86` — inclusão do campo no tratamento de dados pessoais da sombra.

escritores:

- Classe do lote calculada — `classe_do_lote`, único produtor da classificação específica da oferta. `app/chamados/services/validacao.py:1361-1404`
- Projeção da classe — `fila_validar_classificada` monta o agrupamento em memória e a mensageria copia a classe retornada. `app/chamados/services/validacao.py:1453-1455`, `app/api/views_mensageria.py:559-561`
- Motivo da recusa do executor — `validar_lote_classe_a` compõe os resultados a partir das recusas iniciais, da reclassificação e da porta de escrita. `app/chamados/services/validacao.py:1230-1238,1254-1259,1271-1276`
- Motivo persistido, escape que exige decisão humana — `responder_pergunta_disputa_core`. `app/chamados/services/disputa_emissao.py:1636,1726-1732`
- Motivo persistido, pendência administrativa — `_materializar_resposta_hora`. `app/chamados/services/materializacao.py:1542,1595-1598`
- Motivo persistido, recusa da materialização — `_carimbar_recusa`. `app/chamados/services/materializacao.py:1950,1989-1997`
- Motivo persistido, duplicata — `retratar_duplicata`, pela primitiva `carimbar_identidade`. `app/chamados/services/fio.py:1954`, `app/chamados/models.py:3950,3979-3981`
- Motivo persistido, recusa humana — `recusar_pergunta`. `app/chamados/services/validacao.py:1079-1080`

Os cinco sítios de negócio que escrevem `recusa_motivo` são dívida já declarada. `app/chamados/services/validacao.py:42-45`

A fatia usa o motivo contemporâneo devolvido pelas guardas para decidir a oferta.

### Comando validar_classe_a — saldo

O comando possui classificação própria em `_classe_da_pendente`, baseada em `classificar_resposta_validacao`, após conferir ato e projeção. Usa-a na seleção e novamente sob a trava. `app/chamados/management/commands/validar_classe_a.py:30-42,78-82,124-132`

O outro juiz admite inclusive confirmação explícita como classe A, enquanto a classe da prévia põe essa resposta em C. `app/chamados/juizes.py:2244-2262`, `app/chamados/services/validacao.py:1374-1379`

**Fica de saldo.** A migração do comando alteraria seu universo de seleção e exige medida própria. A obra e o aval atuais abrangem a prévia e o botão medidos. `app/docs/CORTES.md:977`, `app/docs/BACKLOG.md:2760`

### ARQUIVOS

Caminhos propostos para o contrato submetido ao aval:

- `app/chamados/services/validacao.py`
- `app/chamados/services/acoes_disputa.py`
- `app/chamados/services/materializacao.py`
- `app/chamados/views_cobrar.py`
- `app/core/views_ia.py`
- `app/templates/chamados/partials/_lote_preview.html`
- `app/templates/core/_copiloto.html`
- `app/chamados/tests/test_fila_validar_lote.py`

Os quatro caminhos adicionais aos do anexo decorrem da conferência da apresentação: transporte do motivo, resultado da confirmação no chat, renderização da prévia e orientação terminal no followup. `app/chamados/views_cobrar.py:386-410`, `app/core/views_ia.py:191-203`, `app/templates/chamados/partials/_lote_preview.html:7-15`, `app/chamados/services/materializacao.py:1991-1997`

**Mão dupla pelo recorte previsto.** Os caminhos estão fora dos critérios de pasta, termos e arquivos especiais de `bin/mao_unica.py:25-37,233-251`. Reconferir pelo diff efetivo, nos termos de `bin/mao_unica.py:254-293`. Resultado sobre diff real [nao verificado].

### RED

| Caso | Resposta da regra | Tipo |
|---|---|---|
| Volta de intervalo coerente, competência com TXT vigente | B, motivo exato da guarda, ref ausente da oferta | RED 1 |
| Hora coerente, dia do chamado diferente e sem conferência | B, `bloqueada_data`, texto indicando Conferir data | RED 2 |
| Mesmo caso após Conferir data, com demais condições satisfeitas | A, valida e grava no dia do fato | RED 3 |
| TX

[truncado em 20000 de 25183 caracteres]

## 22/12 19:37 · sessao 4bdc2328607b · GESTAO-DE-CAMPO · verificador · origem=Code

RESUMO: verde | proximo: construtor apos a O121, sobre a arvore do x_2 | onde: CLAUDE.md:255 [nao verificado]

## PARTE A — Conferência do aval

### 1. ENTRADA-DE-OBRA

| Pergunta | Veredito e trecho literal decisivo |
|---|---|
| (1) Já faz ou é produção? | **Produto novo.** A obra acrescenta uma interface de supervisão. O juiz de postos existente fornece apenas o universo de postos. `app/colaboradores/mixins.py:200`. A lei diz: “Se o sistema ja calcula certo, nao e obra: vira aviso ou cadastro.” `CLAUDE.md:260-263`. |
| (2) Quanto afeta? | **Exceção expressa.** O Ronald dispensou essa condição para avaliar a ergonomia do produto. `x_1_aval.txt:1`, `CLAUDE.md:264-270`. |
| (3) Cabe em saída existente? | **Não.** “Lista ao DP, porta do admin, validacao de cadastro, aviso simples ou caso na bateria do motor v3; cabendo, e isso.” Nenhuma dessas saídas entrega a interface solicitada. `CLAUDE.md:271-273`, `x_1_aval.txt:2-6`. |
| (4) Depende de juiz em obra? | **Não nesta fatia.** “A obra muda ou consome juiz, celula ou entrada de juiz que outra obra viva ainda esta unificando?” `CLAUDE.md:274-276`. Conferência das dependências abaixo. |
| (5) Apetite | **Cumprido.** “toda obra nasce com o teto escrito no contrato”. Está escrito o teto de uma volta, com novo aval para cada fatia seguinte. `CLAUDE.md:277-281`, `x_1_aval.txt:1`. |

Dependências do item (4):

- **ESCOPO-POR-BASE.** O contrato manda que os painéis “leem SO get_postos_visiveis”. A leitura de postos reais ficou expressamente para uma fatia posterior. `app/docs/BACKLOG.md:2934`, `x_1_aval.txt:4`.
- **APP-AVISOS-E-CHAMADOS.** O corte diz “O icone ‘Chamados’ FICA”. A entrada provisória de Supervisão cabe nessa tela, com sua transferência futura já determinada pelo aval. `app/docs/CORTES.md:853-857`, `x_1_aval.txt:5`.
- **APP-MENSAGENS.** “MSG-1 porta unica no servidor”. A casca de demonstração prescinde dessa porta. `app/docs/BACKLOG.md:2726`.
- **TELA-DO-COLAB-NAVEGADOR-V2.** Existe dependência de arquivo, pois o x_2 altera `app/templates/chamados/meu_atendimento.html`, hunk da linha 498. A ordem de construção prevista no x_1 resolve essa dependência. `app/docs/BACKLOG.md:2727`, `x_1_aval.txt:9`.

### 2. Proibições e selos

| Questão | Conferência |
|---|---|
| Rota exclusiva do app | Admitida pelo mecanismo vigente. “O param ?app=1 NUNCA entra aqui”. `app/core/utils.py:45-51`. |
| Retornar 404 sem permissão | Há precedente literal: “raise Http404”. `app/chamados/views.py:695-698`. O encaixe precisa considerar o middleware, conforme item 8. |
| Dados de exemplo | A L-119 trata de “OBRA INTERROMPIDA VOLTA SOZINHA”. É uma referência imprecisa para esta questão. `app/docs/LEIS.md:142`. |
| Nada em branco | A cláusula é “Campo de estado tem 1 escritor canonico + tripwire”. Trata de estados gravados. `CLAUDE.md:26-28`. |
| Número sem fonte | “O numero exibido sai do MESMO queryset que produz a lista e a acao.” Nesta casca, o universo declarado de exemplo deve alimentar tanto as linhas quanto o total, com identificação visível de que são exemplos. `app/docs/LEIS-UI.md:12-15`, `CLAUDE.md:29-30`. |
| Permissão sem setor semeado | Existe autorização individual. O teste declara “user SEM setor, com Permission direta” e prova seu acesso. `app/colaboradores/tests/test_j3_chave_acao.py:28-30,42-44`. |
| Concessão em produção pelo Code | A L-008 permite “cadastrar com trilha”. A L-007 exige “usuario, antes/depois e motivo”. A linha de RELATO prevista pelo aval deve conter esses elementos. `app/docs/LEIS.md:65-66`, `x_1_aval.txt:4`. |
| Quadro novo em Chamados | Compatível com “Sem acao, sem botao” e “Nenhum render imprime emoji”. O ícone tem destino efetivo, e as linhas dos postos ficam sem ação. `app/docs/LEIS-UI.md:39-42,120-123`. |

**Selos com enumerações relevantes:**

- O selo de rotas descobre os endereços dinamicamente, sem quantidade cravada. Exige que a nova rota consulte o usuário. `app/core/tests/test_rota_pede_sessao.py:121-147,255-270`.
- O selo de ícones enumera templates do espelho e do calendário. Gestão de Campo fica fora desse conjunto específico. `app/ponto/tests/test_contract_espelho_sem_emoji.py:33-52`.
- Existe uma guarda rígida dos dois inclusores do cartão de atendimento, inclusive seus números de linha. Inserir o quadro antes deles pode exigir atualização desse teste. `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:245-260`.
- O corte PROPORCAO possui lista fechada por caminho. Uma view ou migration nova não cabe na antiga classificação B. O rito vigente também classifica migrations como mão única. `app/docs/CORTES.md:624`, `CLAUDE.md:163-165`, `bin/mao_unica.py:26`.

Nenhuma dessas guardas impede a construção prevista. A inexistência absoluta de outro selo enumerativo fica [nao verificado].

### 3. FRONT SEM SMOKE NAO SOBE

A lei distingue duas cascas HTML dos dois serviços:

| Casca | Chamados |
|---|---|
| `saas_ui` | Inclui `chamados.urls`. `app/config/urls.py:28`. |
| `saas_core` | Expõe somente saúde e o conjunto central de APIs. `app/config/urls_core.py:4-7`. |
| HTML navegador | `base.html`. `app/core/context_processors.py:210`. |
| HTML app | `base_app.html`. `app/core/context_processors.py:210`. |

**O smoke do Ronald pode ocorrer depois do pouso.** [nao verificado]

O texto literal da L-072 é “fatia que toca `static/js/`, o service worker ou template BASE nao faz push sem smoke de clique do Ronald nas DUAS cascas”. Os três caminhos estão excluídos pelo aval. A L-083 determina “Smoke em prod logo apos, com o resultado no RELATO”. `app/docs/LEIS.md:101,112`, `.claude/skills/front-ui/SKILL.md:15-16`, `x_1_aval.txt:7`.

A prova automatizada das duas cascas HTML continua devida pela L-071 e pelo Pronto do aval. `app/docs/LEIS.md:100`, `x_1_aval.txt:8`.

### 4. Contradições internas

**Nenhuma impeditiva encontrada.**

- A concessão individual é uma exceção explícita à restrição de gravação da fatia. `x_1_aval.txt:4,7`.
- A entrada provisória fica em Chamados, e a futura transferência ao painel está expressamente prevista. `x_1_aval.txt:3,5`.
- Os 150 colaboradores fictícios constituem o universo de demonstração, independente dos postos reais. `x_1_aval.txt:6-7`.

## PARTE B — Mapa para o construtor

### 5. Carimbo de plataforma

**A autoridade apropriada para o aval é `core.utils.carimbo_app`.**

| Etapa | Fonte |
|---|---|
| Emissão do token | `api_webview_token`, autenticado, recebe `X-Hasner-Client`, valida a plataforma e grava `TokenAcessoWeb`. `app/api/views.py:2985-3007`. |
| Entrada | `entrar_webview` consome o token de uso único, autentica o usuário e grava `via_app`, `plataforma_sessao` e `cliente_app`. `app/core/views.py:1231-1256`. |
| Persistência | Cookie `hasner_app`, emitido no mesmo portão, HttpOnly e deliberadamente sem assinatura. `app/core/views.py:1257-1265`. |
| Autoridade | `carimbo_app` consulta sessão e cookie, reconhecendo `app`, `apk` e `ios`. `app/core/utils.py:27,41-64`. |
| Escolha visual | `modo_app` consulta o carimbo e também aceita `app=1` por GET ou POST. `app/core/utils.py:67-75`. |

**Pela URL**, um navegador consegue obter a casca visual do app acrescentando `?app=1`. Esse parâmetro não produz carimbo em `carimbo_app`. A distinção é comprovada em `app/core/tests/test_carimbo_app_persistente.py:75-79`.

O cookie aceita valores conhecidos e não tem assinatura. Consequentemente, o carimbo representa a classificação de plataforma vigente, com a limitação de autenticidade já existente nesse mecanismo. `app/core/utils.py:58-64`, `app/core/views.py:1257-1265`.

O User-Agent participa das recusas do middleware, separadamente do carimbo. `app/core/middleware.py:272-287`.

### 6. Permissão por ação

- **Juiz:** `tem_acao(user, *acoes)`, que consulta a interseção com `user.get_all_permissions()`. O superusuário autenticado recebe `True` diretamente. `app/colaboradores/mixins.py:322-331`.
- **Modelo:** `django.contrib.auth.models.Permission`, com codename `rbac_<ação>` e ContentType `colaboradores.setor`. O precedente de declaração é uma migration de dados. `app/colaboradores/migrations/0055_acao_autorizar_he.py:20-47`.
- **Semeadura:** migrations para setores existentes e `SEMEIA_PADRAO` para setores novos, aplicado pelo signal de criação. A ação deste aval fica fora dessas duas semeaduras. `app/colaboradores/mixins.py:354-398`, `app/colaboradores/signals.py:24-30`.
- **Concessão individual:** relação `User.user_permissions`. A tabela Django correspondente é `auth_user_user_permissions`, com `user_id` e `permission_id` por convenção. O vínculo ORM está confirmado em `app/colaboradores/tests/test_j3_chave_acao.py:28-30`. O esquema físico de produção está [nao verificado].
- **Vínculo com o colaborador:** `Colaborador.usuario`, campo OneToOne para `auth.User`. O usuário efetivamente associado ao col677 em produção está [nao verificado]. `app/colaboradores/models.py:351`.

**A ação aparece automaticamente no painel? Sim**, no Quadro geral de Configurações → Usuários AD. A API busca todas as permissões `rbac_` de colaboradores, e a UI coloca ações ausentes de `FAMILIAS_ACOES` em **Outros**. `app/core/views_quadro.py:16-20,64-67`, `app/templates/core/config/usuarios_ad.html:338-366`.

As fichas individuais e de setor percorrem a lista fechada `FAMILIAS_ACOES`. Portanto, a ação só apareceria nessas fichas se fosse incluída nela. `app/core/views_usuarios.py:127-178,223-226`.

### 7. Tela de Chamados e padrão visual

| Elemento | Localização |
|---|---|
| View | `meu_atendimento`, `app/chamados/views.py:592-597`. |
| Rota | `chamados:meu_atendimento`, `/chamados/meu-atendimento/`. `app/chamados/urls.py:17`. |
| Template único | `app/templates/chamados/meu_atendimento.html:1`. |
| Casca app | `base_app.html`. `app/core/context_processors.py:210`. |
| Casca navegador | `base.html`. `app/core/context_processors.py:210`. |
| Interseção com x_2 | Sim, hunk da linha 498 do template. `x_2_tela.patch`. |

Referências visuais existentes:

- **Painel V2:** quadro branco com borda de 1,5 px e raio de 16 px. Cartão de navegação flexível, quadrado de ícone de 54×54 px, raio de 15 px e SVG de 26×26 px. `app/templates/core/dashboard_colaborador_v2.html:75-81`.
- **Painel clássico:** linha horizontal, quadrado de 36×36 px, raio de 10 px, SVG de 18×18 px e seta de 14×14 px. `app/templates/core/dashboard_colaborador.html:81-95`.
- **Meu Atendimento:** título `hx-title`, dentro de `hx-view-md`, com SVG de 16×16 px referenciando `#icon-message`. `app/templates/chamados/meu_atendimento.html:34-42`.
- **Biblioteca:** sprite SVG local `includes/icons.html` e SVGs inline. `app/templates/includes/icons.html:47-52`, `app/templates/base_app.html:85`.

O ícone **Mensagens** aparece como desenho futuro da MSG-2. O corte posterior passou a denominá-lo Avisos. Sua implementação nativa e suas dimensões efetivas estão [nao verificado]. `app/docs/BACKLOG.md:2726`, `app/docs/CORTES.md:854-856`.

### 8. Onde mora

**Encaixe indicado: app Django `core`.** Já possui rotas de painel, supervisão e entrada WebView. O padrão é caminho com hífens e nome de rota com underscores, no namespace `core`. `app/core/urls.py:10-28`.

Há um detalhe importante para cumprir literalmente o 404:

- As telas atuais usam `@login_required`, que pode redirecionar usuários anônimos. `app/chamados/views.py:146,592`.
- `@acao_required` também utiliza redirecionamento na recusa. `app/colaboradores/mixins.py:334-346`.
- `PlataformaGateMiddleware` pode retornar 403 antes que uma view sob `/chamados/` seja alcançada por navegador Android. Já existe o prefixo `/webview/`, isento desse middleware. Uma rota interna nesse prefixo permite aplicar o próprio requisito de 404 do aval, usando `tem_acao` e `carimbo_app` conjuntamente. `app/core/middleware.py:247-287`, `app/core/urls.py:21`.

O quadro e o endereço devem consumir a mesma condição de acesso, conforme L2 da UI. `app/docs/LEIS-UI.md:23-29`.

**Navegação:**

- Link interno comum, na mesma janela, como o link já existente de Chamados. `app/templates/core/dashboard_colaborador_v2.html:78`.
- Herança de `{% extends base_tpl|default:"base.html" %}`, conforme a guarda das cascas. `app/core/tests/test_tripwire_modo_app.py:62-71`.
- Cabeçalho de conteúdo e componente de retorno existentes em `app/templates/chamados/form_abertura.html:1-9` e `app/templates/core/_voltar.html:6-10`.
- O comportamento do cabeçalho e do botão de voltar nativos no aparelho do Ronald está [nao verificado].

### 9. Testes e selos alcançados [nao verificado]

**Moldes de teste existentes** [nao verificado]

| Módulo | Prova disponível |
|---|---|
| `app/core/tests/test_casca_telas_colab.py:35-60` | Usuário comum entra pelo app com sessão carimbada e pelo navegador. Inclui Meu Atendimento. |
| `app/core/tests/test_base_tpl_shell.py:29-61` | Seleção das duas bases e abertura de Chamados. |
| `app/core/tests/test_carimbo_app_persistente.py:30-79` | Portão, cookie persistente e parâmetro da URL incapaz de isentar o gate. |
| `app/core/tests/test_webview_plataforma.py:22-34` | Plataforma gravada pelo handshake. |
| `app/chamados/tests/test_meu_atendimento_caracterizacao.py:27-58` | View, template comum, casca e cache. |
| `app/colaboradores/tests/test_j3_chave_acao.py:28-44` | Permissão direta e usuário comum sem permissão. |
| `app/colaboradores/tests/test_tem_acao.py:28-41` | Decisão por ação, superusuário e anônimo. |

**Selos pertinentes ao diff previsto**

- Rotas autenticadas e descobertas dinamicamente — `app/core/tests/test_rota_pede_sessao.py:235-270`.
- Autoridade de plataforma e herança de casca — `app/core/tests/test_tripwire_modo_app.py:50-71`.
- HTML bem formado — `app/core/tests/test_contract_template_bem_formado.py:76-90,162-180`.
- Diálogos nativos — `app/core/tests/test_contract_l8_dialogo.py:52-65`.
- Caminhos estáticos — `app/core/tests/test_contract_static_no_manifest.py:45-57,102-111`.
- Compatibilidade JS de Meu Atendimento — `app/chamados/tests/test_contract_js_colab_legado.py:8-14`.
- Inclusores do cartão de atendimento — `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:245-260`.
- Relógio congelado nos testes novos — `app/core/tests/test_selo_teste_sem_relogio.py:67-75`.
- Semeadura de setores — `app/colaboradores/tests/test_setor_semeia_acoes.py:21-40`.

A matriz nova deve usar carimbo real simulado em sessão, permissão direta e as duas bases HTML. Deve incluir o caso adversarial `?app=1` sem carimbo. `app/core/utils.py:45-75`, `x_1_aval.txt:8`.

Resultado dos testes e da suite está [nao verificado]. [nao verificado]

### 10. Arquivos previstos

Estimativa técnica para o encaixe indicado, com nomes novos sujeitos ao construtor.

| Arquivo | Situação | x_2 |
|---|---|---|
| `app/core/urls.py` | Alterar rota interna, molde em `:21-28` | Não |
| `app/core/views_gestao_campo.py` | Novo, view e condição conjunta de acesso, conforme `app/core/utils.py:45` e `app/colaboradores/mixins.py:322` | Não |
| `app/core/gestao_campo_exemplo.py` | Novo, universo fictício do `x_1_aval.txt:6` | Não |
| `app/chamados/views.py` | Alterar contexto de `meu_atendimento`, `:666-685` | Não |
| `app/templates/chamados/meu_atendimento.html` | Acrescentar quadro condicionado | **Sim** |
| `app/templates/core/gestao_campo.html` | Nova casca, herança conforme `app/core/tests/test_tripwire_modo_app.py:71` | Não |
| `app/colaboradores/migrations/0058_acao_gestao_campo.py` | Nova migration, molde `0055_acao_autorizar_he.py:27-47` | Não |
| `app/core/tests/test_gestao_campo.py` | Novo, matriz de acesso e renderização | Não |
| `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py` | Ajuste condicionado à mudança das linhas dos dois includes, `:259-260` | Não |

**Contagem prevista:** sete arquivos de produção e um módulo de teste novo. Um segundo módulo de teste pode precisar de ajuste, totalizando oito ou nove arquivos. A interseção prevista com x_2 é um arquivo, `app/templates/chamados/meu_atendimento.html`.

A migration determina mão única e o correspondente rito de pouso. `CLAUDE.md:163-178`, `bin/mao_unica.py:26`.

### Fila

- L-119 citada como preocupação com dados inventados é imprecisa. A lei pertinente é L-003, junto à L1 da UI. `app/docs/LEIS.md:61,142`, `app/docs/LEIS-UI.md:12-15`.
- A ação individual aparecerá automaticamente em Outros no quadro de permissões. Esse efeito deve ser conhecido pelo construtor. `app/templates/core/config/usuarios_ad.html:345-366`.
- Estado efetivo do pouso da O121, conta associada ao col677, execução do smoke e produção estão [nao verificado]. [nao verificado]

**Parecer final:** verde para o aval, com o encaixe de plataforma e o rito da migration identificados acima. `app/core/utils.py:45-75`, `CLAUDE.md:163-178,255-283`. Nenhum arquivo foi criado, editado ou apagado.

## 22/12 19:19 · sessao 0dc225916a11 · PORTA-MEDE-A-QUE-VAI-SAIR · censo · origem=Code

RESUMO: achado | proximo: concluir a leitura da col171 e decidir a ENTRADA-DE-OBRA; sem construtor | onde: CLAUDE.md:263-278

# CONTRATO PROPOSTO — PORTA-MEDE-A-QUE-VAI-SAIR

**Parecer do censo: não abrir a construção agora.** A regravação deixou zero divergentes nas competências 11 e 12 e uma pessoa divergente na 01/2027. Ainda falta determinar a causa desse resíduo e provar quantas pessoas a porta efetivamente impede de emitir. A exceção à ENTRADA-DE-OBRA concedida ao desenho C caiu com seu encerramento. (Anexo x_3; `app/docs/CORTES.md:1246,1259-1264`; `CLAUDE.md:263-268`.)

## 1. Objetivo e contrato da porta

Se Ronald aprovar a obra, uma divergência comprovada e atribuída a uma pessoa retém somente essa pessoa. O admin recebe o TXT dos demais elegíveis e encontra, nas listas existentes, o nome completo, a rubrica, os valores discordantes e o responsável pela solução. A autoridade continua sendo `classificar_export`, pelo precedente da retenção de HE. (`app/folha/export.py:879-889,1145-1151`; `app/docs/CORTES.md:783`.)

### As testemunhas

| Testemunha | Alcance atual | Prova que já retorna | Retenção proposta |
|---|---|---|---|
| `tela_x_pdf` | Pessoa, somada por empresa | ID, campo, tela e PDF | Sim, com os dois valores. (`app/folha/porta_export.py:546-554`) |
| `topo_x_coluna` | Pessoa, somada por empresa | ID, total do relógio e soma das linhas | Sim, identificando o campo como trabalhado. (`app/folha/porta_export.py:560-564`) |
| `colabs_no_builder` | Pessoa, somada por empresa | Somente ID. A origem da grade é conhecida | Sim, mediante prova de que a grade veio do builder. O motivo apresenta a fonte usada e a esperada. Dois valores monetários estão [nao verificado]. (`app/folha/porta_export.py:565-566`; `app/ponto/services/espelho.py:590-598`) |
| `calendario_x_espelho` | Antigamente pessoa, somada por empresa | Lista atualmente sempre vazia, preservada por compatibilidade | Nenhuma retenção nova por essa chave. (`app/folha/porta_export.py:415,634-650`) |
| `minuto_em_duas_rubricas` | Pessoa e dia, somada por empresa | ID, dia, HE, intrajornada, trabalhado, previsto e teto | Sim, mostrando HE apurada e teto permitido, com os demais valores da prova. (`app/folha/porta_export.py:366-371,584-590`) |
| `cartao_x_txt` | Pessoa identificável na origem, mas contador da competência inteira | `divergencia` retorna rubrica e par cartão/gravado. O comando com `--ids` imprime ID e diferenças. A porta conserva somente o contador | Sim, depois de conservar a prova por pessoa e empresa. (`app/relatorios/cartao_pela_celula.py:207-269`; `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-74`; `app/folha/porta_export.py:693-698,770-780`) |

**Continuam impedindo a empresa:** medida ausente, vencida, em curso, falha técnica, prova incompleta, inconsistência do próprio resultado, configuração inválida do Domínio, layout inválido e ausência de eventos emitíveis. A proposta exige cobertura completa do universo candidato. Hoje o contador pode pular empresa com `ValueError`, pessoa desaparecida ou gravado ausente e terminar com um número aparentemente válido. (`app/folha/porta_export.py:1237-1255,1367-1406`; `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-61`; `app/relatorios/cartao_pela_celula.py:241-246`; `app/folha/views.py:167-192,262-279`.)

As testemunhas de DiaPago, lavratura e linha × badge já possuem linhas diagnósticas próprias, fora da soma impeditiva. Conservam sua visibilidade e seus contratos. (`app/folha/porta_export.py:720-742`.)

## 2. Quando se sabe quem sai

**Fonte única proposta: a comparação feita no próprio clique.** O carimbo comprova a conclusão da medição antecipada. A divergência que retém alguém precisa corresponder aos objetos da conta que o clique entregará ao montador.

Hoje `medir` classifica pelo gravado, enquanto o clique injeta a conta ao vivo. Portanto, um ID ausente do carimbo pode tornar-se elegível depois dele. A classificação final deve receber a evidência das mesmas testemunhas sobre o universo candidato e produzir o motivo individual. O montador e a aprovação recebem essa classificação. (`app/folha/porta_export.py:532-545`; `app/folha/export.py:901-906,826-856`; `app/folha/views.py:203-243,257-260`.)

A comparação deve aproveitar o mapeamento de rubricas existente e confrontar o gravado com a conta efetivamente usada no TXT. A testemunha cartão × gravado permanece visível, inclusive se também houver diferença entre cartão e conta. Uma comparação do mesmo objeto consigo próprio perderia a prova. (`app/relatorios/cartao_pela_celula.py:73-118,207-269`.)

Quem deixou de divergir volta a entrar automaticamente. Quem passou a divergir é retido pelo mesmo juiz. Se faltarem evidências atuais sobre algum candidato, a emissão aguarda medida completa. [nao verificado]

**Limite do desenho:** hoje a medição antecipada das quatro empresas custa aproximadamente 21 minutos. O corte exige que o clique acima de 20 segundos volte ao chat. A viabilidade de conferir todas as testemunhas sobre a conta do clique dentro desse limite está [nao verificado]. (`app/docs/CORTES.md:1041-1049`.)

## 3. Vigia e segundo TXT

O precedente da HE já consulta o arquivo vigente para distinguir pessoas entregues de pessoas retidas. (`app/folha/export.py:1119-1151`.)

Proposta:

- Registrar as retenções efetivas, com provas e ID do TXT, na trilha de auditoria existente, no mesmo ato da emissão. O escritor atual admite dados JSON e gravação estrita. (`app/core/models.py:298-301`; `app/core/observ.py:94-152`.)
- O vigia recompõe a entrega respeitando as exclusões comprovadas daquele arquivo. A pessoa retida que continua nessa condição não produz uma divergência artificial. Uma pessoa posteriormente liberada aparece como mudança de elegibilidade. Diferenças de valores nas pessoas entregues continuam visíveis. (`app/folha/services/vigia_txt.py:107-192,231-265`.)
- O segundo clique usa a comparação atual e pode incluir quem foi corrigido. O primeiro TXT permanece guardado, com seu conteúdo e suas retenções. (`app/folha/models.py:134-137,174-188`; `app/docs/CORTES.md:963,966`.)

A trilha atual da geração registra apenas quantidade de retidos e usa objeto ID zero. Ela ainda não oferece a prova individual vinculada ao arquivo. (`app/folha/views.py:285-300`.)

## 4. ENTRADA-DE-OBRA

| Pergunta da PARADA 3 | Resposta |
|---|---|
| (1) Já faz ou é produção? | A retenção individual já existe para HE. A defasagem causada pelo pouso agora possui solução operacional. A retenção por divergência estrutural ainda exige emenda. (`app/folha/export.py:1145-1151`; `app/docs/CORTES.md:1261`) |
| (2) Quanto afeta? | Uma pessoa continua divergente pelo contador após a regravação fornecida. A causa e o impacto de emissão permanecem [nao verificado]. O limite vigente é inferior a dez pessoas, sem dinheiro errado exportado, para encaminhamento à lista do DP. (`CLAUDE.md:263-268`; anexo x_3) |
| (3) Cabe em saída existente? | Sim. Lista nominal ao DP e leitura da causa pelo procedimento OITO-DA-01-TEM-DONO-V2-2212-1155. (`app/docs/CORTES.md:1131-1139`) |
| (4) Depende de juiz em obra? | O grupo (b) da DIA consta como pousado. A fatia 4/4 da O121 foi encerrada. A obra depende da apuração que essas obras entregam. Alterações no julgamento do turno devem ir à dona existente. (`app/docs/BACKLOG.md:1940`; `app/docs/CORTES.md:1044,1259`; `CLAUDE.md:272-275`) |
| (5) Apetite | Proposta condicional de duas voltas, somente após aval expresso e demonstração de necessidade. (`CLAUDE.md:277-285`) |

### Impacto fornecido

| Competência | Comparados na regravação | Mudaram | Elegíveis no contador | Divergentes depois |
|---|---:|---:|---:|---:|
| 11/2026 | 625 | 10 | 369 | 0 |
| 12/2026 | 610 | 6 | 195 | 0 |
| 01/2027 | 590 | 65 | 389 | 1 |

Fonte: anexo `x_3_lista_regravacao.md`, respectivas competências. Execução e cobertura integral em produção [nao verificado].

Histórico documentado:

| Marco | Resultado registrado |
|---|---|
| 17/12 | Comp. 10: 161 divergentes. Comp. 11: zero. Comp. 12: quatro. (`app/docs/CORTES.md:793`) |
| 22/12, antes da regravação geral | Seis na comp. 11 e seis na comp. 01/2027 no dossiê. (`app/docs/CORTES.md:1246`) |
| Medição anterior da sombra | Oito na comp. 01/2027. (`app/docs/CORTES.md:1132`) |
| Comp. 10 excluída do pouso | Uma pessoa, 92 minutos na medida do último dia. Competência paga à mão, com holerite publicado. (`app/docs/CORTES.md:1265`) |

**CASO-DE-ORIGEM:** emp3, col171, 01/2027. O contador aponta `atraso_diurno` com cartão de 0,00 h e gravado de 3,88 h, diferença de 232,8 minutos. A regravação registra saída antecipada de 292,8 para 232,8 minutos. A rubrica soma atraso e saída antecipada. (Anexo x_3, competência 01/2027; `app/folha/export.py:400-417`; `app/relatorios/cartao_pela_celula.py:265-269`.)

Cadastro da col171, conta efetiva do clique, causa da divergência e quantidade de empresas realmente impedidas [nao verificado].

## 5. Censo dos leitores da retenção

O motivo novo nasce no item individual do juiz, com `status='fora'`, nome, ID e detalhe. O precedente `he_sem_decisao` acrescenta os dias e minutos ao próprio item. (`app/folha/export.py:957-969,1145-1151`.)

| Leitor | O que deve apresentar ou consumir |
|---|---|
| `folha/views.py:252-312,432-447,637-642,730,783-804` | Aviso da emissão, prévia, Raio-X e CSV com nome completo, rubrica e valores. |
| `folha/porta_export.py:1420-1446` | Estado da porta e lista nominal das retenções. |
| `folha/portas_retencao.py:67-78,106,444-466` | Motivo mensal e destino existente conforme o dono. Divergência estrutural segue ao responsável técnico, sem link fictício de decisão de HE. |
| `folha/retrato_folha.py:78-101,253-260,394-434,1366-1404` | Pessoa bloqueada, rubrica e valores lavrados, inclusive sem dia identificável. O mapa atual atribui os motivos agregados ao admin e precisa contemplar o dono estrutural. |
| `folha/previa.py:97-119` | Pessoa continua fora, com os dois números, mesmo sem proposta de batida ou dia específico. |
| `folha/retidos_pdf.py:87-105` | Nome completo e todas as diferenças no detalhe, sem truncar a prova. |
| `relatorios/views.py:1725-1746` | Motivo na coluna Folha, com rubrica e valores, inclusive no PDF. |
| `folha/fora_da_folha.py:151-187,249-270,335-337` | Contagem por motivo, pessoa e evidência mensal, sem inventar dias retidos. |
| `chamados/services/tarefa_do_dia.py:1231-1256` | Publicação dos destinos existentes conforme a causa comprovada. |
| `ponto/services/fechamento_lista.py:29-49`; `templates/ponto/_fech_linha.html:16-29` | Pessoa fora da folha com detalhe legível da divergência. |
| `folha/views_retrato.py:292-293,449-450,538-539`; `colaboradores/views.py:1082-1101` | Retrato, PDF, Raio-X e gaveta com a mesma evidência publicada. |
| `api/views_mensageria.py:292-315`; `inteligencia/calculadores.py:208-224,269-286` | Contagens pelo motivo novo e exemplos pelos limites existentes. Lista completa na saída autorizada do admin. |
| `relatorios/views_pend.py:55-69` | Continua a publicar pendências de cadastro. A divergência estrutural segue ao dono correto. |
| `folha/management/commands/simular_folha.py:64-90,133-146` | Inclusão do motivo e sua prova no retrato de conferência. |
| `folha/services/vigia_txt.py:107-192,231-265` | Retenção efetiva do arquivo, rubrica e valores, com a distinção entre dinheiro movido e elegibilidade movida. |
| `folha/validacao_pdf.py:65`; `folha/export.py:826-856`; `ponto/services/dias_em_aberto.py:107` | Leem o universo final do juiz. |
| `relatorios/management/commands/cartao_x_txt_divergentes.py:53-74`; `pdf_x_espelho_divergentes.py:58`; `folha/porta_export.py:532-545` | Conservam a medição das pessoas retidas pela nova divergência, para que o contador diagnóstico possa acusar o problema até sua solução. |

O gate de cobrança e o placar continuam acusando a divergência pelo contador original. Liberar a emissão parcial não certifica a coerência estrutural. (`app/core/gate_cobranca.py:77`; `bin/placar_code.sh:330-332`; `app/docs/LEIS.md:143`.)

## 6. Emendas que Ronald precisaria avalizar

| Corte | Frase literal vigente | Emenda proposta |
|---|---|---|
| O1 COERENCIA-PORTAO | “TXT RECUSA com a lista se `pdf_x_espelho` ou `cartao_x_txt` > 0” (`app/docs/BACKLOG.md:1443`) | Divergência individual comprovada retém a pessoa. Falha da conferência impede a emissão. |
| PORTA-MEDE-O-MES-QUE-FECHA-2212-0230 | “com veredito identico ao de hoje”; “Proibido: juiz novo, mudar valor, carimbo ou veredito da porta” (`app/docs/CORTES.md:1043-1045`) | Composição e veredito das medidas novas passam a distinguir retenção individual e impedimento da empresa. Carimbos antigos guardam seu significado. |
| L-097 item (2) e HE-RETEM-SO-O-COLAB-1712-1445 | “RETEM SO O COLAB, nunca a empresa” (`app/docs/LEIS.md:117`; `app/docs/CORTES.md:783`) | Reutilizar o precedente de retenção individual. A regra de HE continua regida pela L-097. |
| FOLHA-ESTRATIFICA-1712-1845 | “A porta do export segue como rede.”; “So vira obra a causa que passar na ENTRADA-DE-OBRA.” (`app/docs/CORTES.md:793`) | A rede pode ter alcance individual. Qualquer exceção ao limite de abertura precisa de decisão explícita. |
| O292 — FALHAS-SOMA-NUMERO-DA-COMPETENCIA | “o mesmo numero para cada empresa” (`app/folha/porta_export.py:770-780`; `app/docs/BACKLOG.md:1790`) | Preservar o total diagnóstico da competência e atribuir a retenção exclusivamente à empresa da pessoa. |

L-117 proíbe propor lei nova. A FOLHA-ESTRATIFICA também proíbe reabrir a FOLHA-ONLINE com outro nome. A proposta fica condicionada aos cortes acima, sem autorização de construção neste censo. (`app/docs/LEIS.md:140`; `app/docs/CORTES.md:793,1263-1266`.)

## 7. Recorte e casos de aceite

**Arquivos de produção candidatos — 21, estimativa pelo censo.** A lista final depende da reutilização dos leitores comuns.

| Grupo | Arquivos |
|---|---|
| Medida e emissão — 6 | `folha/porta_export.py`, `folha/export.py`, `folha/views.py`, `relatorios/cartao_pela_celula.py` e os comandos `cartao_x_txt_divergentes.py`, `selo_leitores_no_mesmo_numero.py`. |
| Leitores — 13 | `folha/portas_retencao.py`, `retrato_folha.py`, `previa.py`, `retidos_pdf.py`, `fora_da_folha.py`, `views_retrato.py`, `relatorios/views.py`, `chamados/services/tarefa_do_dia.py`, `ponto/services/fechamento_lista.py`, `templates/ponto/_fech_linha.html`, `api/views_mensageria.py`, `inteligencia/calculadores.py`, `folha/management/commands/simular_folha.py`. |
| Conferência posterior — 2 | `folha/services/vigia_txt.py`, `relatorios/management/commands/pdf_x_espelho_divergentes.py`. |

Censo dos sítios e linhas na tabela anterior. Quantidade efetiva de arquivos alterados [nao verificado].

**Testes candidatos — 9 módulos existentes**, com casos adicionais pela regra. [nao verificado]

| Teste | Prova | [nao verificado]
|---|---|
| `folha/tests/test_porta_do_export.py:50-144` | Retenção individual, falha técnica e carimbo. |
| `folha/tests/test_he_retem_so_o_colab.py:203-219,371-400,592` | Mudança após a medida, segundo TXT e leitores. |
| `folha/tests/test_retrato_folha_quadros.py:443-458` | Motivo com destino declarado. |
| `folha/tests/test_previa_proposta.py:86-156` | Retido sem proposta de alteração de batida. |
| `folha/tests/test_txt_le_a_celula_e_o_juiz.py:204-308` | Conta do clique e gravado preservado. |
| `folha/tests/test_l113_a0b_vigia_do_txt.py:99-143,317-325` | Retenção efetiva e diferença monetária. |
| `relatorios/tests/test_cartao_pela_celula.py:191-234` | Comparação pela rubrica real. |
| `relatorios/tests/test_selo_leitores_no_mesmo_numero.py:46-75,176-204` | Cobertura e soma da competência. |
| `ponto/tests/test_fech_tique_pelo_juiz.py:88-104` | Lista do fechamento lê o mesmo juiz. |

### Casos de aceite propostos

Valores abaixo são dados de teste propostos, sem atribuição a pessoas reais. [nao verificado]

| Cadastro | Gravado | Conta / testemunha | Resposta |
|---|---|---|---|
| Duas pessoas aptas | Uma com 3,88 h de atraso parcial | Essa pessoa com zero | Retém essa pessoa. A outra sai. |
| Pessoa apta, antes divergente | 2 h | 2 h no clique | Entra automaticamente. |
| Pessoa apta, carimbo antes limpo | 2 h | 3 h no clique | Retém automaticamente. |
| Pessoa antes fora por `cadastro_zero`, cadastro corrigido | Zero trabalhado | Conta emitível | Precisa de prova atual antes de entrar. |
| Pessoa apta | Mensal responde | Builder comprovado na grade dessa pessoa | Retenção com fonte esperada e fonte usada. |
| Pessoas aptas | Mensais disponíveis | Testemunha falhou ou ficou incompleta | Empresa aguarda conferência. |
| Todas as pessoas retidas | Mensais disponíveis | Divergências individuais comprovadas | Lista nominal. Sem TXT vazio. |
| Retido na primeira emissão | Mensal corrigido posteriormente | Conta agora confere | Segundo TXT inclui a pessoa. Primeiro permanece guardado. |

Base dos casos: `app/folha/export.py:1028-1098,1119-1151`; `app/folha/porta_export.py:548-590,1237-1255`; `app/folha/views.py:262-300`.

**Proibidos:** escrita financeira no clique, juiz, tela, cron, cadastro ou motor novo, diminuir a tolerância para esconder divergências, tocar a 09 ou 10, alterar TXT anterior ou reabrir o desenho C. (`app/docs/CORTES.md:1261-1266`; `app/relatorios/cartao_pela_celula.py:226-230`.)

**Teto proposto de duas voltas, se autorizada a obra.**

- Volta 1 — prova individual completa, comparação no clique, cobertura dos candidatos e veredito da porta.
- Volta 2 — leitores, trilha da entrega, vigia, segundo TXT e medição do tempo.

Estourado o teto ou inviável o tempo do clique, encerrar pela lista ao DP. (`CLAUDE.md:277-285`; `app/docs/CORTES.md:1049`.)

## PERGUNTAS QUE SÓ O RONALD RESPONDE

| Pergunta | Opção A | Opção B |
|---|---|---|
| Abrir agora? | **Recomendada.** Encaminhar col171 à lista existente e concluir a leitura da causa. Custo: permanece possível uma recusa de empresa enquanto houver divergência. | Autorizar expressamente a exceção à ENTRADA-DE-OBRA. Custo: até duas voltas, alcance estimado acima e tempo do clique ainda sem prova. |
| Se uma pessoa já constava do primeiro TXT e divergir no segundo? | Retê-la no segundo e mostrar expressamente sua exclusão ao DP. Custo: conferir a substituição antes da importação. | Preservar sua entrega anterior até resolução da divergência. Custo: limitação à regra proposta de retenção individual. |

## O que ficou [nao verificado]

- Causa da col171, sua conta efetiva do clique e a classificação por dono.
- Medição integral das demais testemunhas após a regravação, inclusive a conclusão da empresa 4 na competência 11.
- Estratificação com falsos positivos e negativos zerados, exigida pela ENTRADA-DE-OBRA.
- Tempo da conferência no clique e viabilidade do recorte em duas voltas.
- Execução dos testes e identidade Git da cópia, que não contém repositório Git acessível. [nao verificado]

**Entrega em chat, conforme a regra de somente leitura.** Nenhum arquivo foi criado ou modificado.

## 22/12 19:11 · sessao 3d1157fb6171 · POUSO-REGRAVA · leitura · origem=Code

RESUMO: achado | proximo: conferir a ata de 22/12 antes e depois da lavra | onde: app/ponto/services/dia_pago.py:414

### 1. Quem escreve o previsto mensal?

`recalcular_fechamento_mes` grava os dois campos a partir do mapa produzido por `por_dia_da_grade`:

- `minutos_previstos = sum(_prev_dia_m.values())`
- `dias_previstos = len(_prev_dia_m)`

Fonte: `app/ponto/services/fechamento.py:1336-1358`.

A grade privilegia `ata.tipo_dia` e `ata.minutos_previstos` da célula. Na ausência desses dados, consulta `trabalha` e a autoridade do previsto diário. `app/escala/services/leitor_celula.py:532-547`.

| Condição | Efeito no previsto mensal | Fonte |
|---|---|---|
| Feriado | Retira quando vira folga da escala | `app/escala/models.py:1524-1553` |
| Folga lançada (`FolgaDia`) | Retira | `app/escala/utils.py:1249-1253` |
| Folga compensatória, abono, atestado comum | Conservam, pelo efeito `ABONA` | `app/ponto/catalogo/ausencias.py:95-104` |
| INSS, suspensão, feriado-folga | Retiram, pelo efeito `SUPRIME` | `app/ponto/catalogo/ausencias.py:89-94` |
| Falta aprovada | Retira, pois vira `tipo_dia='falta'` | `app/escala/utils.py:1338-1345` |
| Concorde | Nenhuma subtração direta | `app/ponto/services/dia_pago.py:414-434` |
| Dia em aberto e teto temporal | Conservam o previsto | `app/ponto/services/cartorio.py:968-992` |
| Fora do vínculo, folga, dia indefinido, sem célula | Excluídos do mapa | `app/escala/services/leitor_celula.py:527-533`, `app/ponto/services/dia_pago.py:414-415` |

Existe também a porta de restauração literal do mensal. `app/ponto/services/fechamento.py:1712-1763`.

### 2. Por que concorde às 19:00:09?

O candidato é o `vigia_de_hora`, executado a cada dez minutos. Ele julga células de trabalho quando há marcos vencidos há pelo menos 30 minutos, independentemente de nova batida. `app/config/crons.py:400-403`, `app/ponto/services/vigia_de_hora.py:170-186`, `app/ponto/services/cartorio.py:934-965`.

**Concorde significa ausência de contradições detectadas.** Os marcos ainda pendentes ficam fora do julgamento temporal. `app/escala/models.py:1782-1786`, `app/ponto/services/cartorio.py:968-992`.

O executor efetivo das 19:00:09 e as condições individuais do 938 estão [nao verificado]. Faltam o log da vigia, a ata, o DNA e as batidas apuráveis do turno inteiro.

### 3. Como um dia desaparece?

O caminho compatível com o evento informado é:

`cartório → ata → salvar_e_emitir → recalcular_por_evento → mensal individual → grade_da_celula → por_dia_da_grade`.

`app/ponto/services/cartorio.py:2201-2237`, `app/ponto/portas/celula.py:1557-1577`, `app/ponto/services/fechamento.py:2256-2298`.

**A perda simultânea de um dia e 720 minutos indica redução líquida do mapa de previsto.** Uma entrada de trabalho com zero minutos continua contando um dia. Para desaparecer, a entrada precisa ficar fora dos tipos `trabalho|ausencia` ou receber efeito `SUPRIME`. `app/ponto/services/dia_pago.py:414-429`.

A ata de uma célula pode dizer `folga` mesmo com `trabalha=True`, por exemplo, pelo overlay de `FolgaDia`. `app/escala/utils.py:1249-1253`.

[nao verificado] Qual entrada desapareceu efetivamente. A coincidência de horários não identifica o dia com certeza. Também falta consultar ausências pelo campo correto, `data`, inclusive registros anteriores a dezembro ainda vigentes. `app/ponto/models.py:755-759`, `app/ponto/turnos.py:2893-2924`.

### 4. Regra ou defeito?

A regra geral é expressa:

> “previsto nao depende de realizado”

`CLAUDE.md:42-43`, LEI-AKITA 13, L-110 em `app/docs/LEIS.md:138`.

Há exceções declaradas:

- `SUPRIME`: “dia sai do previsto; paga outro (INSS) ou nao ha jornada”. `app/ponto/catalogo/ausencias.py:9-19`.
- Intermitente: o previsto deriva do realizado, e dia sem convocação/batida é folga. `app/escala/utils.py:1632-1635`.
- Geradora fora da vigência: vínculo não responde pelo dia, com dono CADASTRO. `app/escala/alimentacao.py:281-298`.

Há uma inconsistência específica na falta aprovada. A documentação de `por_dia_da_grade` determina que `DESCONTA` conserva o previsto, mas seu filtro exclui `tipo_dia='falta'`. `app/ponto/services/dia_pago.py:405-425`, `app/escala/utils.py:1338-1345`. A L-088 define falta como dia previsto sem trabalho e sem justificativa. `app/docs/LEIS.md:122`.

O enquadramento do 938 permanece [nao verificado].

### 5. Muda dinheiro?

A redução isolada dos dois campos aumenta potencialmente o percentual de prontidão. `app/folha/export.py:1221-1258`.

HE, falta, atraso e banco têm apuração própria. O TXT consome essas rubricas e as datas de falta decidida. `app/ponto/services/fechamento.py:1232-1285`, `app/ponto/services/fechamento.py:1379`, `app/folha/export.py:419-475`, `app/folha/export.py:843-859`.

Pode mudar a emissão se o `concorde` liberar a única retenção do colaborador ou se a causa subjacente alterar as rubricas calculadas. `app/folha/export.py:1093-1098`, `app/folha/export.py:1468-1494`.

Impacto financeiro efetivo no 938 [nao verificado].

### 6. Classe e consulta

Se uma jornada fixa, válida e exigível desapareceu apenas pelo julgamento, a classe é **ESTRUTURA**, conforme L-099. `app/docs/LEIS.md:124`.

Uma única sonda ORM, não executada, para contar pessoas e dias atualmente nessa configuração, usando a mesma derivação do mensal (`app/folha/export.py:329-338`, `app/ponto/services/dia_pago.py:399-435`):

```python
from collections import Counter
from ponto.models import FechamentoMensal
from escala.models import CelulaDia
from folha.export import grade_do_fechamento
from ponto.services.dia_pago import por_dia_da_grade

pares, classes = set(), Counter()

for f in FechamentoMensal.objects.filter(mes=1, ano=2027):
    grade = grade_do_fechamento(f)
    _, previsto, _ = por_dia_da_grade(grade)
    dias = {d['data']: d for d in grade['dias']}

    for c in CelulaDia.objects.filter(
        colaborador_id=f.colaborador_id,
        data__in=dias,
        trabalha=True,
        origem='gerada',
        veredito='concorde',
    ):
        if c.data not in previsto:
            pares.add((c.colaborador_id, c.data))
            d = dias[c.data]
            classes[d['tipo_dia'], d.get('ausencia_efeito')] += 1

print(len({p for p, d in pares}), len(pares), classes)
```

Essa sonda mede a foto atual. A quantidade de supressões indevidas e o delta histórico exigem as atas e os insumos anteriores à lavra. [nao verificado]

## 22/12 19:09 · sessao 8c0fa743cdb8 · - · - · origem=Ronald (tmux)

**Impacto financeiro.** A diminuição isolada do previsto altera a prontidão, cujo denominador é `minutos_previstos`. HE, atraso, saída antecipada, falta decidida e banco têm fontes próprias. A montagem do TXT consome essas rubricas e datas de falta, sem emitir o previsto diretamente (`app/folha/export.py:1221-1258`, `app/ponto/services/fechamento.py:1232-1285`, `1379`, `app/ponto/motor_calculo_v2.py:3856-3899`, `app/folha/export.py:419-475`, `843-859`).

`concorde` pode liberar a retenção da pessoa no TXT se esse dia era o único impedimento e as demais condições forem satisfeitas (`app/folha/export.py:1468-1494`, `1093-1098`).

A consulta encaminhada conta pessoas e dias atualmente registrados como trabalho, gerados e concordes, que estão fora do mapa de previstos, estratificando por tipo de dia e efeito da ausência. O histórico da alteração exige a ata anterior. [nao verificado]

_6553 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
