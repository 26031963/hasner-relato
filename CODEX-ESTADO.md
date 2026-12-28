# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 18:36** · publicado em **28/12/2026 18:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 18:36 · sessao bf94bf2cf738 · PROVA-NA-MEMORIA · leitura · origem=Code

RESUMO: vermelho | proximo: ajustar contrato | onde: bin/suite.sh:803

**1. As cinco linhas do contrato**

- Quem chama — confere. Todo `pede` usa o executor existente, que chama `suite()` (bin/pista.sh:167; bin/pista_roda.sh:135).
- Quem espera — confere. A pista publica `rc`, `espera` o devolve e a ACORDA consome `r.rc` (bin/pista.sh:128,217-234; bin/acorda.py:98).
- Falha e limite — divergência. Uma falha pode ser classificada como infraestrutura e provocar nova tentativa (bin/suite.sh:803-805).
- Medida — os 5 GB e 1 GB são limiares de parada da medição. Os limites pretendidos do núcleo são 6 GB e 1,5 GB (x_1_aval.txt:6-7; x_2_contrato.md:5).
- Quem desliga — confere com o corte, incluindo reversão por Ronald (x_1_aval.txt:8-9).

**2. Memória e escritas**

- O contêiner já recebe `--memory 6g`, rede `pista_net` e dois bind mounts (bin/pista_roda.sh:83-88).
- As páginas do tmpfs devem contar dentro do limite de memória do contêiner. Contabilização efetiva e disponibilidade de swap nas pistas [nao verificado].
- Em `/tmp` ficam normalmente mídia de CI, lavra do Esmeril, carimbo do vigia, páginas HTML e perfis temporários dos smokes (app/config/settings/ci.py:26-33; app/core/tests/test_smoke_chromium.py:129,169,272).
- Chromium usa `--disable-dev-shm-usage`, direcionando sua memória compartilhada para arquivos temporários (app/core/tests/smoke_feriado_chromium.js:23).
- Fora de `/tmp`, a suíte pode escrever caches, logs e mídia na cópia gravável de `/app` (bin/arvore_do_push.sh:60-74; bin/pista_roda.sh:88).
- Há inclusive smoke que cria perfil e página dentro de `/app` (app/folha/tests/test_raiz_disputa_col476.py:170-171; app/core/tests/test_smoke_chromium.py:58,169).
- `/app/staticfiles` é somente leitura. O log do executor fica no host e o banco usa serviço separado (bin/pista_roda.sh:54,88,91).

**3. Veredito por pasta cheia**

- Com `rc=1`, `Ran` e `FAILED` válidos, a prova sai vermelha. O certificador exige `rc=0` e `oom=0` (bin/suite.sh:799-802; bin/pista_certifica.sh:76-79).
- Sem resumo válido de testes, a falha vira infraestrutura. Outra pista pode executar a prova com sucesso e devolver verde (bin/suite.sh:803-805,637-656).
- Com `docker inspect` inconclusivo ou falha na limpeza, pode ficar sem `rc` e sem veredito (bin/pista_roda.sh:103-104,135-145; bin/pista.sh:217-234).
- Esse caminho sem veredito já é previsto pelo selo (bin/tests/test_pista_admissao.sh:457-467).
- O executor conserva o log, mas seu resumo seleciona apenas `Ran`, `OK` e `FAILED`. A identificação automática de pasta cheia não está garantida (bin/pista_roda.sh:96,108-116).

**4. Opção Docker**

- Forma proposta `--tmpfs /tmp:rw,exec,size=1536m,mode=1777`. Sintaxe completa [nao verificado]. A cópia já utiliza `--tmpfs` em outras portas (bin/sombra.sh:189).
- Dono esperado `root:root`, UID/GID 0, permissão `1777`. O Dockerfile e o executor não redefinem o usuário (app/Dockerfile:1-44; bin/pista_roda.sh:83-90). Usuário efetivo da imagem instalada [nao verificado].

**Bloqueio:** a alteração isolada do `docker run` não garante a promessa de vermelho por pasta cheia em todos os caminhos atuais (bin/suite.sh:803-805; bin/pista_roda.sh:141-145).

## 28/12 18:36 · sessao d88d639d4b71 · FOLGA-NO-RESOLVER-DIA · construtor · origem=Code

RESUMO: entregue | produto 259 linhas | testes 374 linhas | proximo: Code roda | onde: app/ponto/services/veredito_celula.py:498

### Decisões entregues

- **D-1** — Marca no cadastro e migration aditiva 0083. `app/ponto/models.py:590`, `app/ponto/services/ausencia.py:2069`.
- **D-2 e D-3** — Juiz novo compartilhado pela grade e gravação, com leitura em lote. `app/colaboradores/services/calendario.py:114` e `:1041`.
- **D-4 e D-5** — Motivo obrigatório, trilha, guarda da competência e alcance da falta coberta por abono. `app/ponto/services/veredito_celula.py:512`, `app/folha/export.py:129`.
- **D-6** — Desfazer e refazer pelas portas existentes, com recusa de cancelamento de falta de vários dias. `app/ponto/services/ausencia.py:1308`, `app/ponto/services/veredito_celula.py:658`.
- **D-7** — Botões e link Desfazer na grade comum. `app/templates/ponto/partials/_veredito_dia.html:74`, `app/templates/colaboradores/partials/_calendario_grade.html:155`.
- **D-8 e D-9** — Testes de serviço e navegador escritos, campo e juiz inscritos nos contratos. `app/ponto/tests/test_folga_no_resolver_dia.py:92`, `app/core/tests/test_smoke_folga_no_resolver_dia.py:18`, `app/core/juizes.py:768`.

### RED-CERTO

Os 19 testes têm os respectivos defeitos a plantar e os motivos esperados do RED descritos no [r.md](/tmp/tmp.PToWn7cTB8/r.md), incluindo arquivo, trecho e troca. [nao verificado]

**Verificação:** leitura de sintaxe Python em memória e balanceamento dos blocos dos templates. Execução dos testes, mutantes, navegador e resultado financeiro [nao verificado]. [nao verificado]

**Ficou de fora:** a troca de folga por outro dia, conforme x_1, item 8. Direitos da conta real e resultado em produção [nao verificado].

LEI-AKITA: origem=app/colaboradores/services/calendario.py:114, testemunha=app/folha/export.py:129, RED=app/ponto/tests/test_folga_no_resolver_dia.py:92, quem-mais-le=app/chamados/services/tarefa_do_dia.py:785, juizes novos=abono_oferecido_no_dia (app/docs/CORTES.md:3186), padrao=Single Source of Truth.

## 28/12 18:36 · sessao a7ab50e991a4 · FECHAMENTO-CONTA-ADMITIDO-DEPOIS · leitura · origem=Code

RESUMO: achado 1 | proximo: rodar sonda e emitir aviso simples | onde: app/ponto/services/fechamento.py:558

## A. ENTRADA-DE-OBRA

**1. O sistema já faz certo?**

O achado procede. `universo_da_competencia` exclui desligados anteriores ao início da janela, mas inclui admitidos posteriores ao fim dela. A janela respeita o corte de cada empresa. `app/ponto/services/fechamento.py:511-572`, `app/ponto/janelas.py:66-69`.

É uma inconsistência do universo mensal, com efeito comprovado na contagem e na criação de fechamentos vazios. O caso de col1076 é, separadamente, uma conferência de cadastro pelo DP. `app/docs/BACKLOG.md:3088`.

| Leitor | Efeito para o admitido depois da competência |
|---|---|
| Escritor do fechamento | Percorre o universo e pode gravar FM aberto, inclusive sem movimento. `app/ponto/services/fechamento.py:758-763,1197-1218,1383-1407` |
| Tela anterior de cálculo | Inclui no total, na lista e nos contadores de situação. Pode aparecer como sem cálculo enquanto não houver FM. `app/ponto/views.py:1141-1232` |
| Exportar | Classifica o FM gravado. Conta vazia é trava de aprovação, mas permite classificação como `entra`. `app/folha/export.py:905-968`, `app/folha/views.py:442-486` |
| Retenção diária | Já recorta pela admissão. Quando a janela colapsa, devolve zero motivos e zero dias retidos. `app/folha/export.py:1436-1442` |
| TXT | Apura em memória pelo mesmo fechamento. Descarta eventos de valor zero e considera separadamente faltas. `app/folha/views.py:256-269`, `app/folha/export.py:830-859` |
| Aprovação pelo TXT | Pode carimbar FM vazio classificado como `entra`, caso as demais condições permitam. Se ocorreu com os 42, [nao verificado]. `app/folha/export.py:875`, `app/folha/views.py:293-345` |
| Retrato | Grava uma linha por item classificado, conservando situação e motivo. `app/folha/retrato_folha.py:1434-1487` |
| Folha atual do menu e Folha nova | Ambas leem o retrato e contam essas pessoas em **Entram** e no total, quando presentes na foto. `app/folha/retrato_folha.py:998-1020,1090-1100` |
| Selos | A comparação entre leitores inclui os elegíveis, mesmo sem evento emitido. `app/folha/porta_export.py:537-551,683-697` |
| Crons | O recálculo por evento de batida ou célula pode gravar FM; `gerar_celulas` também provoca esse caminho. A origem específica das 43 gravações [nao verificado]. `app/config/crons.py:1262-1272` |
| Cron do retrato | Atualiza a competência anterior e a atual. `app/folha/retrato_folha.py:1602-1617`, `app/config/crons.py:1797-1799` |
| Vigia do TXT | Compara as linhas do arquivo vigente com as montadas atualmente. Uma pessoa sem linha não produz divergência por sua mera inclusão no universo. `app/folha/services/vigia_txt.py:226-232` |

**2. Quanto afeta?**

Na medição fornecida de 11/2026, houve 42 pessoas admitidas depois da janela entre 43 FM novos. As 43 gravações distribuíram-se entre empresa 2 (41) e empresa 3 (2). `app/docs/BACKLOG.md:3088`.

Para as 42 pessoas, o registro demonstra **zero minutos trabalhados, zero linhas no TXT e zero centavos exportados por essas linhas**. Outros campos do FM, pagamentos externos e demais competências [nao verificado]. `app/docs/CORTES.md:2742`.

**3. Cabe em saída existente?**

Sim. Um aviso simples esclarecendo que **Entram significa pessoas classificadas como aptas, inclusive aquelas sem eventos a exportar** resolve o problema imediato de interpretação do contador. A ajuda atual associa o número diretamente ao TXT. `app/folha/retrato_folha.py:41`, `CLAUDE.md:269-271`.

A **FOLHA-GESTAO-ETAPA-3** acrescenta o quadro Situação e as colunas que reutilizam a leitura da tela anterior. Portanto, além de Entram e total já existentes na Folha nova, seus contadores de situação poderão incluir essas pessoas. A implementação específica da etapa 3 está em outra cópia [nao verificado]. `app/docs/BACKLOG.md:3093`, `app/docs/CORTES.md:2969-2971`.

A presença dos 42 na foto de 20/12 [nao verificado]. O registro informa que as novas gravações ocorreram em 22/12. `app/docs/CORTES.md:2737,2742`.

**4. Depende de obra viva?**

Não identifiquei dependência da unificação do juiz do dia da batida. O predicado em questão é cadastral e mensal. `app/ponto/services/fechamento.py:558-572`, `app/docs/BACKLOG.md:1949`.

A obra relacionada é **UI-RESCISAO-UNIVERSO-FM**, que prevê levar leitores e escritores ao mesmo juiz do universo. A unificação original desse universo pertenceu à O48, já pousada. `app/docs/BACKLOG.md:2434,1526`.

**5. Teto, se abrisse**

Estimativa para uma cura restrita do universo e seus leitores de FM já gravados: até 30 linhas de produto, 100 de teste, uma fatia e uma volta. O teste deve cobrir admissão no último dia e no dia seguinte, por corte de empresa, aproveitando a bateria existente. `app/ponto/tests/test_fechamento_tela_escopo.py:180-203`, `CLAUDE.md:276-280`.

**Recomendação única — NÃO ABRE. Sai por aviso simples**, com a sonda abaixo para dimensionar o alcance real e col1076 na lista já destinada ao DP. O caso conhecido supera dez pessoas, mas o problema demonstrado é de contagem, sem dinheiro errado exportado. `app/docs/BACKLOG.md:3088`, `CLAUDE.md:262-271`.

## B. Sonda de leitura

Usa o universo real e o fim da janela de cada empresa. Consulta FM gravados e o TXT vigente pelo juiz `competencia_entregue`, interpretando-o com o parser oficial. `app/ponto/services/fechamento.py:511-572`, `app/ponto/janelas.py:66-69`, `app/folha/export.py:224-255,670-708`.

Minutos líquidos, realizados, previstos, abonados e demais rubricas saem individualmente, evitando somar grandezas sobrepostas. `app/ponto/models.py:417-473`.

Código Domínio ausente, inválido ou duplicado produz erro individual. A correspondência histórica de códigos alterados [nao verificado].

Para execução em produção, salvar a sonda em arquivo próprio e passar seu caminho a `bin/sonda_leitura.sh /tmp/sonda.py`. `bin/sonda_leitura.sh:54-90`.

```python
from collections import Counter
from decimal import Decimal

from colaboradores.models import Colaborador, Empresa
from colaboradores.services.cadastro import codigo_dominio_e_numerico
from folha.export import competencia_entregue, partes_da_linha
from ponto.janelas import janela_fechamento
from ponto.models import FechamentoMensal
from ponto.services.fechamento import universo_da_competencia

COMPETENCIAS = [(10, 2026), (11, 2026), (12, 2026), (1, 2027)]

HORAS = tuple(
    campo.name for campo in FechamentoMensal._meta.fields
    if campo.name.startswith("horas_")
) + ("saldo_banco_horas",)

MINUTOS = (
    "minutos_realizados",
    "minutos_previstos",
    "minutos_abonados",
)

CHAVES = (
    "universo_admitidos_depois", "gravados", "sem_fm",
    "erro_fm", "txt_sim", "txt_nao", "sem_txt", "erro_txt",
)


def contador():
    return Counter({chave: 0 for chave in CHAVES})


def codigo_normalizado(codigo):
    return (codigo or "").strip().zfill(10)


total = contador()
total_minutos = Counter()
total_nulos = Counter()
pessoas_distintas = set()
erros_recorte = 0

for mes, ano in COMPETENCIAS:
    for empresa in Empresa.objects.order_by("pk"):
        prefixo = f"emp{empresa.pk} {mes:02d}/{ano}"
        cont = contador()
        minutos = Counter()
        nulos = Counter()

        try:
            _, fim = janela_fechamento(mes, ano, empresa)
            alvos = list(
                universo_da_competencia(mes, ano, empresa_id=empresa.pk)
                .filter(data_admissao__gt=fim)
                .order_by("pk")
                .values_list("pk", "codigo_dominio")
            )
        except Exception as exc:
            print(prefixo, "ERRO universo", type(exc).__name__)
            erros_recorte += 1
            continue

        erro_txt = None
        vigente = None
        matriculas = set()
        codigos = Counter()

        try:
            vigente = competencia_entregue(
                empresa.pk, mes, ano, registro=True
            )
            if vigente is not None:
                partes = [
                    partes_da_linha(linha)
                    for linha in vigente.conteudo.splitlines()
                ]
                if (
                    not partes
                    or any(p is None for p in partes)
                    or len(partes) != vigente.total_linhas
                ):
                    erro_txt = "conteudo vigente incompleto ou invalido"
                else:
                    matriculas = {
                        p["matricula"] for p in partes
                        if p["reg"] == "10"
                    }

                codigos = Counter(
                    codigo_normalizado(codigo)
                    for codigo in Colaborador.objects.filter(
                        empresa_id=empresa.pk
                    ).values_list("codigo_dominio", flat=True)
                )
        except Exception as exc:
            erro_txt = "leitura TXT: " + type(exc).__name__

        for cid, codigo in alvos:
            identificador = f"{prefixo} col{cid}"
            cont["universo_admitidos_depois"] += 1
            pessoas_distintas.add(cid)
            valores = {}
            fm = "NAO"

            try:
                registro = FechamentoMensal.objects.values(
                    *HORAS, *MINUTOS
                ).get(colaborador_id=cid, mes=mes, ano=ano)

                cont["gravados"] += 1
                fm = "SIM"

                for campo in HORAS + MINUTOS:
                    valor = registro[campo]
                    if valor is None:
                        nulos[campo] += 1
                        continue
                    chave = (
                        f"{campo}_em_minutos"
                        if campo in HORAS else campo
                    )
                    numero = Decimal(str(valor))
                    if campo in HORAS:
                        numero *= 60
                    valores[chave] = numero

                minutos.update(valores)

            except FechamentoMensal.DoesNotExist:
                cont["sem_fm"] += 1
            except Exception as exc:
                cont["erro_fm"] += 1
                fm = "ERRO"
                print(identificador, "ERRO FM", type(exc).__name__)

            codigo = (codigo or "").strip()
            chave = codigo_normalizado(codigo)

            if erro_txt:
                estado_txt = "erro_txt"
                print(identificador, "ERRO TXT", erro_txt)
            elif vigente is None:
                estado_txt = "sem_txt"
            elif (
                not codigo_dominio_e_numerico(codigo)
                or len(codigo) > 10
                or codigos[chave] != 1
            ):
                estado_txt = "erro_txt"
                print(
                    identificador,
                    "ERRO TXT codigo ausente, invalido ou duplicado"
                )
            else:
                estado_txt = (
                    "txt_sim" if chave in matriculas else "txt_nao"
                )

            cont[estado_txt] += 1
            print(
                identificador,
                "FM=" + fm,
                estado_txt,
                "minutos=",
                {k: str(v) for k, v in valores.items()},
            )

        print(prefixo, "RESUMO", dict(cont))
        print(
            prefixo, "MINUTOS",
            {k: str(v) for k, v in minutos.items()},
            "NULOS", dict(nulos),
        )

        total.update(cont)
        total_minutos.update(minutos)
        total_nulos.update(nulos)

print("TOTAL pessoa-competencia", dict(total))
print("TOTAL pessoas distintas", len(pessoas_distintas))
print("TOTAL minutos", {k: str(v) for k, v in total_minutos.items()})
print("TOTAL campos nulos", dict(total_nulos))
print("TOTAL recortes com erro", erros_recorte)
```

**Por que nada grava:** a sonda executa consultas, interpretação do TXT armazenado e agregações em memória. A porta existente usa uma role sem privilégios de escrita, transação de leitura por padrão e montagem do código `:ro`. `bin/sonda_leitura.sh:139-178,235-240`.

A sonda não foi executada em produção. Resultados das quatro competências [nao verificado].

## 28/12 18:34 · sessao 709984433e67 · - · - · origem=Ronald (tmux)

- Exportar conta classificados como `entra` e total de FM gravados, mesmo sem linha TXT. O item nasce apto; zero horas é trava de aprovação, não exclusão automática. `app/folha/export.py:903-969`, `app/folha/fora_da_folha.py:151-157`, `app/folha/views.py:442-447,484-486`.
- A tela anterior de cálculo lê diretamente o universo, inclusive quem ainda não possui FM. Conta total e situação cadastral, além de sem cálculo/sem escala quando aplicáveis. `app/ponto/views.py:1140-1149,1163-1177,1185-1232`, `app/ponto/services/fechamento_lista.py:94-137`.
- Retrato grava uma linha por item classificado, conservando status e motivo. O admitido depois soma em Entram e total quando o respectivo item estiver na foto. `app/folha/retrato_folha.py:128-159,1431-1487`.
- Tanto a Folha atual do menu Fechamento quanto a nova usam essa mesma foto. Ambas contam Entram e total no topo. A presença efetiva dos 42 na foto de 20/12 está [nao verificado]. `app/templates/base.html:153`, `app/folha/views_retrato.py:198-235,343-345`, `app/folha/views_gestao.py:144-155`, `app/folha/retrato_folha.py:998-1020,1090-1100`.
- Etapa 3 acrescenta quadro Situação, colunas, aprovação e reabertura. A cópia examinada ainda contém os quadros Folha/Motivo/Responsável/Dias. A contagem específica do futuro quadro Situação está [nao verificado]. `app/docs/BACKLOG.md:3093`, `app/folha/retrato_folha.py:1068-1108`.
- O juiz diário já corta pela admissão e retorna vazio se a admissão está após o fim da janela. `app/folha/export.py:1435-1443`.
- Saída simples proposta: esclarecer que Entram conta aptos, inclusive quem tem zero evento. Hoje a ajuda promete pessoas que entram no TXT. `app/folha/retrato_folha.py:41`, `app/folha/views.py:484`.

## 28/12 18:34 · sessao 4038f6990b3c · - · - · origem=Ronald (tmux)

Sonda deve usar diretamente `universo_da_competencia(mes, ano, empresa_id=emp.pk)` e filtrar `data_admissao__gt=janela_fechamento(mes, ano, emp)[1]` (app/ponto/services/fechamento.py:511-572; app/ponto/janelas.py:23-33,66-69).

- Consultar `FechamentoMensal` por colaborador, mês e ano, chave única (app/ponto/models.py:410-415,490).
- Somar `Decimal(str(f.horas_trabalhadas))*60`. Separar adicionais, descontos e outros campos horários para evitar dupla contagem; `minutos_realizados` é nullable e mede outro relógio (app/ponto/models.py:417-450,472-473).
- Ler TXT por `competencia_entregue(emp.pk,mes,ano,registro=True)` (app/folha/export.py:670-708), desmontar `conteudo.splitlines()` com `partes_da_linha` e verificar matrícula nos registros `10`, correspondente ao código Domínio atual normalizado com `strip().zfill(10)` (app/folha/export.py:224-255,843,1121-1127). Código ausente, inválido, duplicado ou TXT ilegível deve produzir indeterminação e erro por id. Alterações históricas do código [nao verificado].
- A sonda executa somente consultas e agregações locais. A porta usa role de leitura e mounts `:ro` (bin/sonda_leitura.sh:139-163,178-179,235-240). A infraestrutura da porta mantém credencial, grants e arquivos de apoio (bin/sonda_leitura.sh:28-29,115-187).
- `classificar_export` lê FM gravados, inicia com status `entra`; zero hora aciona a trava `conta_vazia` sem excluir por si só. Caso haja jornada provada e nenhum previsto, pode sair por `cadastro_zero` (app/folha/export.py:880-908,950-968,1032-1097). O gerador não emite eventos de valor zero, mas considera também bloco de faltas (app/folha/export.py:837-856).

## 28/12 18:34 · sessao b25179dc474f · - · - · origem=Ronald (tmux)

- O achado confirma-se. O universo seleciona quem não está desligado ou cuja demissão é igual ou posterior ao início da janela, sem condição sobre admissão. `app/ponto/services/fechamento.py:558-572`.
- O escritor itera esse universo, consulta batidas e ausências, cria o fechamento e, mesmo sem movimento, contabiliza inconsistência. `app/ponto/services/fechamento.py:758-763,864-893,1197-1218,1383-1407`.
- A tela Fechamento usa o mesmo universo, incluindo a pessoa na lista, nos totais por situação e no saldo de pendentes ou sem cálculo. `app/ponto/views.py:1104-1112,1141-1148,1162-1186,1201-1232`.
- A retenção por espelho recorta a janela pela admissão e devolve zero motivos quando a janela colapsa. `app/folha/export.py:1436-1442`.
- O retrato copia o status de cada item do Exportar, incluindo os que entram com zero horas. Sua rodada automática cobre as competências anterior e atual. `app/folha/retrato_folha.py:1431-1488,1602-1617`.
- O selo mede elegíveis, incluindo quem está retido apenas por HE. O universo adicional de comparação mensal abrange todos com FM ou DiaPago. `app/folha/porta_export.py:537-551,683-697`.
- O recálculo integral não possui cron. Eventos de batida ou célula, inclusive `gerar_celulas`, agendam o mensal. A origem específica das 43 folhas permanece [nao verificado]. `app/config/crons.py:1262-1272` e `app/ponto/portas/celula.py:1621-1634,1715-1717`.
- A decisão sobre incluir admitidos depois da janela independe do juiz de atribuição das batidas e da fila do recálculo. `app/docs/BACKLOG.md:826,1949`; `app/ponto/services/fechamento.py:558-572`.
- Os testes atuais do universo cobrem desligamentos e cortes por empresa. O cenário de admissão posterior cabe como regressão do mesmo contrato. `app/ponto/tests/test_fechamento_tela_escopo.py:180-203`.

## 28/12 18:30 · sessao d6dc030783e8 · PROVA-NA-MEMORIA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: item (1) e seguir a fila | onde: .claude/skills/infra-operacional/SKILL.md:14

**DIVERGENCIA**

Nenhuma. O item 4 revisado fecha as duas divergências anteriores (x_3_primeira_leitura.md:5-6, x_4_segunda_leitura.md:5-7).

**OBSERVACAO**

1. A montagem temporária de 1 GB, a leitura do pico pelo núcleo e a parada obrigatória sem prova dos dois limites atendem ao item (3) do aval (x_1_aval.txt:7, CLAUDE.md:29-33).
2. A cerca da VM foi preservada inteira, inclusive o teto padrão de 2 GB. Se impedir a prova, cabe a medição pelo titular do aval na pista 2 vazia, antes da instalação (bin/recursos.sh:68,81, .claude/skills/infra-operacional/SKILL.md:14).
3. A rota pela VM respeita a indisponibilidade das duas pistas e a espera dentro do limite (bin/suite.sh:589-606).
4. O certificador confere os argumentos do `manage.py test`. A opção `--tmpfs` não altera seus critérios de aceitação. O leitor de CPUSET também permanece compatível (bin/pista_certifica.sh:48-115, app/core/tests/test_ambiente_do_run.py:30-56, bin/tests/test_cpuset_de_teste.sh:41-44).
5. `bin/pista_roda.sh` está fora da lista fechada. O Codex construtor pode escrever o executor e o selo previsto (bin/codex_pergunta.sh:329-358, CLAUDE.md:330-332).
6. Recuperação, instalação, comparação e volta atrás permanecem dentro do aval. As portas necessárias existem (x_1_aval.txt:5-15, bin/pista.sh:254-287).
7. Nenhuma ampliação de escopo identificada na terceira leitura (x_1_aval.txt:6-14, x_4_segunda_leitura.md:14-15).

**NAO VERIFICADO**

- Limites efetivos do núcleo, swap, faltas de memória, paralelismo e estado atual das pistas. [nao verificado]
- Registro do novo aval na main e ordem efetiva da fila de 28/12. [nao verificado]

## 28/12 18:27 · sessao 42e22ab327e6 · PROVA-NA-MEMORIA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 5 | proximo: executar item (1) e corrigir a medida na VM | onde: .claude/skills/infra-operacional/SKILL.md:14

**DIVERGENCIA**

1. O novo item 4 exige «as mesmas opcoes da funcao suite». Esse executor não define CPUSET, enquanto a lei viva exige que toda suíte na VM respeite `$TESTE_DOCKER`. A configuração padrão da VM também limita cada contêiner a 2 GB. O aval não dispensa essa cerca. (bin/pista_roda.sh:83-90, bin/recursos.sh:60-81, x_1_aval.txt:7).
   
   Correção mínima: preservar a cerca de recursos da VM e, se ela impedir a medição nas condições exigidas, parar antes da instalação. (.claude/skills/infra-operacional/SKILL.md:14).

**OBSERVACAO**

1. O novo método responde à falha da primeira leitura ao impor limites de 1 GB e 5 GB durante a execução. A amostragem fica informativa, condicionada à comprovação dos limites efetivos pelo núcleo. (x_3_primeira_leitura.md:5-6, CLAUDE.md:29-33).
2. A rota pela VM exige que ambas as pistas estejam indisponíveis ou sem previsão de vaga dentro do limite. (bin/suite.sh:589-606).
3. O certificador examina os argumentos do `manage.py test`. A nova opção do Docker não altera seus critérios. (bin/pista_certifica.sh:48-110, app/core/tests/test_ambiente_do_run.py:30-56).
4. `bin/pista_roda.sh` está fora da lista fechada. O Codex construtor pode escrevê-lo. (bin/codex_pergunta.sh:329-358, bin/mao_unica.py:155-169).
5. Nenhuma outra mudança de escopo identificada nesta segunda leitura. A recuperação imediata continua autorizada. (x_1_aval.txt:5, bin/pista.sh:254-273).

**NAO VERIFICADO**

- Limites efetivos do núcleo, swap, contador cumulativo de OOM, capacidade de paralelismo da VM e medições reais das pistas. [nao verificado]

## 28/12 18:24 · sessao aca2922f61a8 · PROVA-NA-MEMORIA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 7 | proximo: executar item (1) e corrigir a medicao antes de instalar | onde: bin/pista_roda.sh:83

**DIVERGENCIA**

1. O aval exige medir «o pico com ela» antes da instalação (x_1_aval.txt:7). A fotografia usa o executor instalado, cuja `/tmp` ainda está em disco. A amostragem de 5 s também pode perder picos. A LEI-AKITA exige medição na fonte e cumprimento das condições do aval (CLAUDE.md:28-33, bin/pista.sh:167, bin/pista_roda.sh:83-89).
   Correção mínima: estabelecer um limite superior comprovado para o pico de memória com a `/tmp` em memória. Se a medição não permitir demonstrar os limites de segurança, parar antes da instalação.

**OBSERVACAO**

1. A recuperação pelo `cancela` está autorizada. Se o pedido já tiver rc terminal, a porta apenas informa que terminou. Conferir o estado antes do job curto (x_1_aval.txt:5, bin/pista.sh:254-273).
2. A instalação deve adaptar o molde, trocando somente `roda.sh`. As portas existentes `--fecha` e `--abre` permitem drenar a pista sem alterar `pista.sh` nem migrar seu histórico (bin/pista.sh:147-148,281-300).
3. O certificador não examina opções do `docker run`. Confere camadas, SHA, recibo, OOM, rótulos e contagem de testes. O `argv` registrado pertence ao `manage.py test`. A opção proposta não altera esses critérios (bin/pista_certifica.sh:48-115, app/core/tests/test_ambiente_do_run.py:30-56).
4. `bin/pista_roda.sh` está fora da lista fechada. O Codex construtor pode escrevê-lo e construir o selo nos limites do wrapper (bin/codex_pergunta.sh:329-358, CLAUDE.md:330-332).
5. O rito proposto respeita o pouso próprio de instrumento, a volta intermediária, os mutantes uma vez e o APROVA-DIFF. O import tardio antecipado é facultativo nesta fatia de `bin/` (app/docs/LEIS.md:133, CLAUDE.md:150-154, app/docs/CORTES.md:921,2381-2384).
6. O selo deve demonstrar a presença da montagem e a propagação do vermelho por pasta cheia. O executor já conserva o rc do processo, mas o selo atual simula retornos genéricos (bin/pista_roda.sh:96-115, bin/tests/test_pista_admissao.sh:473-483).
7. Registrar o contrato de instrumento antes da construção. Após o pouso, manter a obra como pendente de efeito até a comparação real. Se o ganho ficar abaixo do limite, retirar a linha da main e restaurar o executor instalado (x_1_aval.txt:9, .claude/skills/fila-e-dossie/SKILL.md:36, .claude/skills/raias-e-pouso/SKILL.md:68-72).

**NAO VERIFICADO**

- Estado atual das pistas, medições de disco e memória, ordem efetiva de 28/12 e registro do novo aval na main. [nao verificado]
- A moratória foi expressamente excepcionada para esta fatia pelo texto fornecido (x_1_aval.txt:11). Nenhuma outra divergência identificada.

## 28/12 18:21 · sessao acd02f9b3da8 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: entregue | produto 28 linhas | testes 101 linhas | proximo: Code roda | onde: app/chamados/services/resolver_lavrado.py:43

### Decisões

- D-1/D-2. A releitura usa o alcance completo de `_alcances` e filtra os chamados antes da partição, em lote. `reler_alcance` está desligado por padrão. (app/chamados/services/resolver_lavrado.py:41, app/chamados/services/resolver.py:42)
- D-3. A reconciliação dispensa a leitura e a montagem de HE. A tela continua montando a HE em `_he_atual`. (app/chamados/services/lista_resolver_lavrada.py:141, app/chamados/services/resolver.py:156, app/chamados/services/resolver_lavrado.py:48)
- D-4/D-5. O comando mantém o comportamento original e o escritor único. O teste `test_credito_global_e_ancora_do_destino` permanece intacto. (app/chamados/services/lista_resolver_lavrada.py:456,472, app/chamados/tests/test_lista_resolver_lavrada.py:275)
- D-6. Três testes novos cobrem igualdade campo a campo, alcance, HE, cinco decisões, troca de motivo e quantidade de consultas. (app/chamados/tests/test_resolver_lavrado.py:766,800,826)
- D-7. O observador existente aceita o novo parâmetro por `wraps`. Ajustei também a expectativa de partição global do teste 58 ao alcance autorizado. (app/chamados/tests/test_resolver_lavrado.py:758,420)

### RED — defeitos a plantar

| Arquivo e linha | Troca do mutante | Teste que deve derrubá-lo | [nao verificado]
|---|---|---|
| resolver_lavrado.py:43 | `pessoas=alcance` por `pessoas=pessoas` | 766 |
| resolver.py:45 | Remover o filtro anterior à partição | 404, 766, 826 |
| lista_resolver_lavrada.py:456 | Acrescentar `reler_alcance=True` no comando | 800 |
| lista_resolver_lavrada.py:142 | Retirar a condição e executar a leitura de HE sempre | 800 |
| resolver.py:156 | Executar `casos_de_he(he_central)` sempre | 800 |
| lista_resolver_lavrada.py:141 | Manter `he = None` e retirar a leitura do comando | 800 |
| resolver.py:46 | Consultar os IDs separadamente por pessoa antes de reuni-los | 826 |
| resolver_lavrado.py:45 | Trocar o retorno por `return linhas` | 826 |

Os testes estão em `app/chamados/tests/test_resolver_lavrado.py`. Resultado dos REDs e mutantes [nao verificado].

### Verificação

Sintaxe em memória conferida nos quatro arquivos alterados. O teto foi respeitado, com 17 adições e 11 remoções de produto, 99 adições e duas remoções de teste. [nao verificado]

Nenhum item de construção ficou de fora. Suite, mutantes, igualdade na sombra, tempos dos cliques e verificação final ficam para o rito do Code [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/resolver.py:42, testemunha=app/chamados/services/painel.py:135, RED=app/chamados/tests/test_resolver_lavrado.py:766,800,826, quem-mais-le=app/chamados/services/resolver.py:176,299 e app/chamados/services/lista_resolver_lavrada.py:456, juizes novos=0, padrao=Single Source of Truth.

## 28/12 18:14 · sessao a407bca07b05 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: entregue | produto 8 linhas | testes 89 linhas | proximo: Code roda | onde: app/templates/base.html:150

## Decisões

- D-1 e D-2. O item passa a se chamar Folha e aponta para `/folha/gestao/`. A guarda exige somente `ver_folha`. `app/templates/base.html:137-156`, `app/folha/views_gestao.py:31-34`.
- D-3. Teste com conta de gestão que só vê, cobrindo a ausência dos botões e a recusa das três portas de gravação. `app/folha/tests/test_gestao_folha.py:247-279`.
- D-4. Retrato e tela anterior preservados. O teste segue o endereço de Tela anterior em Mais e exige 200. `app/folha/tests/test_gestao_folha.py:264-267`.
- D-5 e D-6. Selos do menu atualizados, incluindo a casca do colaborador e a unicidade do item. `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:113-185`.
- D-7. Smoke Chromium escrito para clicar no menu a partir do retrato e da Folha, com a conta que só tem `ver_folha`. `app/folha/tests/test_smoke_gestao_folha.py:609-633`.
- D-8. Diff restrito aos sete arquivos autorizados. Entrega sem commit. [nao verificado]

## RED — defeitos a plantar pelo Code

| Defeito a plantar | Teste que deve derrubá-lo | [nao verificado]
|---|---|
| Voltar o href para `folha:retrato_folha` em `base.html:150` | `test_o48_passo6_menu_abre_o_retrato.py:113` |
| Restaurar Fechamento no title ou sr-only em `base.html:150-154` | `test_o48_passo6_menu_abre_o_retrato.py:153` |
| Duplicar o item em `base.html:138-156` | `test_o48_passo6_menu_abre_o_retrato.py:113-136` |
| Fazer o leitor retornar somente o primeiro item em `test_o48_passo6_menu_abre_o_retrato.py:76` | `test_o48_passo6_menu_abre_o_retrato.py:138` |
| Acrescentar o item Folha em `base_app.html` | `test_o48_passo6_menu_abre_o_retrato.py:179` |
| Restaurar a exigência de `ver_saude_sistema` em `views_gestao.py:33` | `test_gestao_folha.py:97`, `test_smoke_gestao_folha.py:609` |
| Retirar a guarda de `views_gestao.py:33-34` | `test_gestao_folha.py:97,665` |
| Retirar `and pode_editar` de `views_gestao.py:264` | `test_gestao_folha.py:247` |
| Retirar a guarda de edição em `folha/services/gestao_fechamento.py:134` | `test_gestao_folha.py:268-279` |
| Retirar a exigência de edição em `folha/views.py:132` ou `ponto/views.py:1487,1512` | `test_gestao_folha.py:262-279` |
| Suprimir o link Tela anterior em `views_gestao.py:293` | `test_gestao_folha.py:264-267` |

## Verificação e saldo

- Apetite respeitado contando as linhas acrescentadas ou substituídas. Foram retiradas 11 linhas de produto e 42 de testes. [nao verificado]
- Sintaxe Python conferida em memória nos seis arquivos Python alterados. Sintaxe Django e JavaScript [nao verificado].
- Nenhuma decisão funcional ficou de fora. Suite, Chromium, RED executado, mutantes e comparação em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/base.html:150 e app/folha/views_gestao.py:31, testemunha=app/docs/CORTES.md:2974, RED=app/folha/tests/test_gestao_folha.py:97, quem-mais-le=app/folha/views_gestao.py:298,394,402 e app/folha/views.py:131, juizes novos=0, padrao=Single Source of Truth.

## 28/12 18:12 · sessao 5726c11175c1 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: sessão certificar RED, F1–F8 e DIFF na sombra | onde: app/chamados/services/disputa_emissao.py:797

### Cura entregue na cópia

- D-1 a D-4 implementadas. O carimbo corrigido ou desconhecido segue a proteção do turno aberto concorrente. Instantes equivalentes em fusos distintos casam. A saída órfã integra a fonte legada. `app/chamados/services/disputa_emissao.py:800-834`
- D-5 implementada com reaproveitamento da carga de turnos, inclusive em lote. `app/escala/servico_jornada.py:256-268,372-415`
- D-7 implementada pelo juiz `competencia_ja_paga`, com a causa `competencia_paga_na_virada` e dono `admin`. `app/chamados/services/disputa_emissao.py:835-842`; `app/chamados/services/pergunta_no_app.py:42`

**Teto respeitado.** Produto: 55 adições e 25 remoções, total 80. Testes: 145 adições e 6 remoções, total 151. Zero novos tratamentos `except`, conferido por AST. `app/chamados/services/disputa_emissao.py:804`

### RED-CERTO

Resultados esperados na BASE por inspeção. Execução ORM [nao verificado].

| Prova | Resposta esperada na BASE | Teste | [nao verificado]
|---|---|---|
| R1 | `None`, falha na igualdade com `VIRADA`. | `app/chamados/tests/test_guard_cross_meianoite.py:212` |
| R2 | Verde, controle que derruba F2. | `app/chamados/tests/test_guard_cross_meianoite.py:228` |
| R3 | `None` para o fechado, falha na igualdade com `VIRADA`. | `app/chamados/tests/test_guard_cross_meianoite.py:239` |
| R4 | `VIRADA`, falha em `assertIsNone`. | `app/chamados/tests/test_guard_cross_meianoite.py:247` |
| R5 | `(None, None, None)`, falha na comparação com `('S', 'orfao_14h', 'SAIU')`. | `app/escala/tests/test_noturno_completo_intervalo.py:71` |
| R6 | Verde, controle que derruba F6. | `app/escala/tests/test_noturno_completo_intervalo.py:96` |
| R7 | `None` na competência entregue, falha na igualdade com a causa nova. | `app/chamados/tests/test_guard_cross_meianoite.py:256` |

H13 invertido conforme D-1 e H16 com relógio congelado. `app/chamados/tests/test_guard_cross_meianoite.py:286,298`

### Defeitos plantados para a sessão

| Mutante | Patch a aplicar individualmente | Prova |
|---|---|---|
| F1 | Após resolver `chave`, retornar `None` quando `carimbo` existe e `chave` é `None`. `disputa_emissao.py:815` | R1, H13 |
| F2 | Substituir `furo_sem_identidade` por `False`. `disputa_emissao.py:816` | R2 |
| F3 | Restaurar `chave_do_turno` nas duas comparações de identidade. `disputa_emissao.py:815,831` | R3 |
| F4 | Excluir `t.entrada is None` de `fontes_legadas`. `disputa_emissao.py:823` | R4 |
| F5 | Remover o veto por furo e restaurar a seleção do turno próprio ou da véspera. `servico_jornada.py:258-261` | R5 |
| F6 | Usar somente `candidatos = do_dia`. `servico_jornada.py:261` | R6 |
| F7 | Substituir `if fechado_antes:` por `if False:`. `disputa_emissao.py:838` | R7 |
| F8 | Substituir `if fechado_antes:` por `if True:`. `disputa_emissao.py:838` | R7, cobrança preexistente |

Morte dos oito mutantes [nao verificado].

### Catracas

Conferidas localmente pelos instrumentos estáticos, sem inicializar Django.

| Medida | Resultado |
|---|---:|
| J na main `fe233b5b6` | 23 |
| J na BASE | 21 |
| J na cópia | **21** |
| B1 na cópia | 42 |
| Ocorrências da catraca de derivações | 95 |

`app/ponto/tests/test_contract_no_batida_date.py:173-174,406,427`; `app/core/tests/test_medida_turno_do_par.py:140-141,211,267`

### Alcance e lei

LEI-AKITA: origem=disputa_emissao.py:797 e servico_jornada.py:220, testemunha=ponto/turnos.py:319,1864, RED=R1–R7, quem-mais-le=repasse, fio, modal, alertas, detector e passivo, juizes novos=0, padrao=Single Source of Truth.

Leitores adicionais conferidos em `app/chamados/services/acoes_disputa.py:250`, `app/chamados/services/fio.py:759`, `app/chamados/views.py:1012`, `app/ponto/management/commands/processar_alertas_turno.py:382`, `app/ponto/management/commands/processar_alertas_avancados.py:189` e `app/ponto/management/commands/detectar_ausencias.py:815`.

D-6. Nenhum consumidor direto de cálculo de folha localizado para as duas funções. Os consumidores encontrados decidem cobrança, vitalidade e emissão. `app/chamados/services/disputa_emissao.py:1394,1427`; `app/chamados/juizes.py:813,1693`; `app/chamados/detector_anomalias.py:47`. Minutos na frota e efeitos indiretos de regularização [nao verificado].

### Sonda somente leitura

```python
import json
from chamados.catalogo.motor import VIVOS
from chamados.models import (
    ChamadoColaborador,
    MAPA_CATEGORIA_PARA_MOTIVO_DISPUTA,
    MAPA_SUBCATEGORIA_PARA_MOTIVO_DISPUTA,
)
from chamados.juizes import dia_do_fato
from chamados.services.disputa_emissao import motivo_fora_da_fabrica
from escala.servico_jornada import classificar_falta
from ponto.janelas import janela_atual

qs = (
    ChamadoColaborador.objects.filter(status_local__in=VIVOS)
    .select_related('colaborador__empresa', 'celula')
    .order_by('pk')
)

for ch in qs.iterator(chunk_size=500):
    cat = (ch.categoria or '').lower().strip()
    sub = (ch.subcategoria or '').lower().strip()
    motivo = (
        MAPA_CATEGORIA_PARA_MOTIVO_DISPUTA.get(cat)
        or MAPA_SUBCATEGORIA_PARA_MOTIVO_DISPUTA.get(sub)
    )
    if motivo not in ('orfao_14h', 'saida_sem_entrada'):
        continue
    c = ch.colaborador
    dia = dia_do_fato(ch)
    comp = janela_atual(dia, c.empresa_id)[1] if dia else None
    print(json.dumps({
        'colab': f'col{c.pk:03d}',
        'ch': ch.pk,
        'dia': dia.isoformat() if dia else None,
        'comp': comp.strftime('%Y-%m') if comp else None,
        'empresa': c.empresa_id,
        'fabrica': motivo_fora_da_fabrica(ch),
        'falta': classificar_falta(c, dia) if dia else None,
    }, ensure_ascii=False))
print('FIM')
```

**Pendência da sessão:** RED na BASE, mutantes, H1–H17, suíte e DIFF financeiro na sombra [nao verificado]. Nenhum commit realizado. [nao verificado]

## 28/12 18:08 · sessao 2e2b467fb31e · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: abrir construtor na vez do aval | onde: app/chamados/services/resolver_lavrado.py:30

**DIVERGENCIA**

Nenhuma encontrada. Escopo, teto, ordem e rito respeitam os cortes e as leis vigentes. (x_1_aval.txt:11-14; CLAUDE.md:175-178; app/docs/CORTES.md:921,3120-3126)

**OBSERVACAO**

1. Crédito — `particionar_verbos` consulta o universo vivo para decidir quem recebe a pergunta. Destino vivo prevalece sobre o chamado pai, inclusive entre pessoas diferentes. `_alcances` percorre ambos os vínculos até estabilizar. Cobre essa dependência. (app/chamados/services/verbos.py:30-46; app/chamados/services/raiox.py:178-186; app/chamados/services/lista_resolver_lavrada.py:104-135)

2. Âncora — a resposta e a pergunta exibida seguem o destino ou o chamado pai. `_alcances` cobre ambos e os vínculos guardados na projeção. (app/chamados/services/fio.py:98-118; app/chamados/services/resolver.py:231-254; app/chamados/services/lista_resolver_lavrada.py:115-135)

3. Transferência — o alcance reúne o dono atual do chamado e o dono registrado na lista anterior. Existe teste envolvendo três pessoas e destino encerrado. Incluir também destino vivo de outra pessoa na prova. (app/chamados/services/lista_resolver_lavrada.py:107-134; app/chamados/tests/test_resolver_lavrado.py:746-761)

4. Deduplicação — o crédito usa conjuntos de IDs, e a montagem produz uma linha por chamado. O encerramento por duplicata é lido do estado da pergunta. Nenhuma dependência adicional entre pessoas foi encontrada nessa etapa. (app/chamados/services/raiox.py:178-186; app/chamados/services/resolver.py:56-61; app/chamados/models.py:4243-4288)

5. Fonte comum — tela `_reconciliar` → `fonte_lista_resolver` → `montar_casos`. Comando `handle` → `lavrar_lista_resolver` → a mesma fonte. O parâmetro desligado por padrão protege a reconstrução integral e individual. O teste exigido verifica expressamente a partição global. (app/chamados/services/resolver_lavrado.py:30-46; app/chamados/services/lista_resolver_lavrada.py:138-144,443-455; app/chamados/management/commands/reconstruir_lista_resolver.py:73; app/chamados/tests/test_lista_resolver_lavrada.py:275-283)

6. HE — evitar tanto `pendentes_na_central` quanto a montagem descartada de `casos_de_he`. Preservar `_he_atual` e conferir a permissão de visualização. (app/chamados/services/lista_resolver_lavrada.py:140-144; app/chamados/services/resolver.py:152; app/chamados/services/resolver_lavrado.py:48-56)

7. Prova — explicitar a comparação do alcance inteiro de cada lote e a saída dos cinco casos decididos, inclusive depois da troca de motivo. São condições literais do aval. (x_1_aval.txt:4,8,14)

8. Rito — por estar empilhada sobre o conserto do relógio, fazer a dupla checagem de import tardio. Preservar também o `cmp` da árvore certificada e a linha LEI-AKITA no commit. (app/docs/CORTES.md:2386; .claude/skills/raias-e-pouso/SKILL.md:41-42; CLAUDE.md:62-69)

**NAO VERIFICADO**

- Presença do commit 012abac2f na árvore candidata, estado atual do comboio, vagas e volta do relógio em produção. [nao verificado]
- Igualdade efetiva na sombra, tempos dos cliques, aprovação dos testes e cumprimento dos portões de pouso. [nao verificado] [nao verificado]

## 28/12 18:06 · sessao bca45ebbb9f9 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: 4 fatias | andam sem a parte (2): 2 | primeira: J10 e J11 | proximo: autorizar a fatia 1 apos pouso da parte (1) | onde: app/ponto/motor_calculo_v2.py:1470

## 1. Contrato dos 17 lugares

**Limites comuns**

- As três fatias do motor exigem `!` próprio e seguem o rito de mão única. O fechamento fica reservado para decisão posterior. `CLAUDE.md:163-177`
- Os números abaixo são da fotografia de 24/12, por troca isolada. O impacto conjunto de cada fatia depois da parte (1) permanece [nao verificado].
- `Turno.data_turno` fornece o dia da jornada. `Turno.cross_meianoite` informa a virada efetivamente ocorrida num turno completo. A virada prevista continua sendo respondida por `turno_cruza_meia_noite`, inclusive nos plantões de 24 horas. `app/ponto/turnos.py:320-331`, `app/escala/servico_jornada.py:104`
- Cada fatia conserva o portão dos casos da MOTOR, os mutantes, a suíte inteira e a prova pela lei. Competência exportada intocada. `app/docs/CORTES.md:1017`, `app/docs/LEIS.md:138`, `CLAUDE.md:172-177`

### Fatia 1 — Previsto e intervalo descontado (2 lugares)

| Lugar | Função e linha atual | Troca |
|---|---|---|
| J10 | `_previsto_do_dia` — app/ponto/motor_calculo_v2.py:1470 | Recebe o dia declarado da jornada. |
| J11 | `_intervalo_descontado_no_dia` — app/ponto/motor_calculo_v2.py:1556 | Recebe o mesmo dia do previsto. |

**Sai:** a conversão `quando.date()` nos dois leitores. Os chamadores passam a fornecer o dia, incluindo o cálculo do intervalo mínimo no partido. `app/ponto/motor_calculo_v2.py:3214`, `:3284-3289`, `:3424`, `:3681`, `:3719-3720`

**ANDA SEM A PARTE (2).** O mensal já entrega `dia_jornada` a `calcular_periodo`. A fatia aproveita esse caminho, cuja origem definitiva será `Turno.data_turno`. Enquanto existir a herança, o dia recebido ainda poderá carregar seu efeito. A chamada avulsa usa a resolução existente de J09. `app/ponto/motor_calculo_v2.py:1045-1060`, `:2798-2826`, `:2878`

| Competência | Pessoas | Minutos | Linha da tabela |
|---|---:|---:|---|
| 10/2026 | 0 | 0 | x_3, J10 e J11 |
| 11/2026 | 0 | 0 | x_3, J10 e J11 |
| 12/2026 | 0 | 0 | x_3, J10 e J11 |
| 01/2027 | 0 | 0 | x_6, J10 e J11 |

- **RED primeiro:** jornada da madrugada com previstos e pausas cadastradas diferentes entre dois dias; previsto zero; cálculo avulso; partido com intervalo atravessando a meia-noite. `app/ponto/motor_calculo_v2.py:1470`, `:1556`, `:3424`
- **Testes que protegem hoje:** `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:70`, `:93`, `:107`; `app/ponto/tests/test_ramo2b_c2_base_da_he.py:343`, `:524`; catraca em `app/ponto/tests/test_contract_no_batida_date.py:301-302`.
- **Risco:** deslocar o piso da intrajornada ou o limite da HE para o dia errado. Quais testes efetivamente cairiam está [nao verificado]. [nao verificado]
- **Teto proposto:** 35 linhas de produto, 100 de teste, 1 volta. Estimativa [nao verificado]. [nao verificado]

### Fatia 2 — Pontualidade inteira (6 lugares)

Todos pertencem a `_julgar_pontualidade`, em `app/ponto/motor_calculo_v2.py:2400`.

| Lugar | Linha atual | Troca |
|---|---|---|
| J12 | app/ponto/motor_calculo_v2.py:2441 | Marcos pelo dia da jornada. |
| J13 | app/ponto/motor_calculo_v2.py:2481 | Entrada prevista nesse dia. |
| J14 | app/ponto/motor_calculo_v2.py:2506 | Dia entregue à régua da volta da pausa. |
| J15 | app/ponto/motor_calculo_v2.py:2586 | Retira o recuo manual de um dia. |
| J16 | app/ponto/motor_calculo_v2.py:2588 | Dia inicial recebido. |
| J17 | app/ponto/motor_calculo_v2.py:2598 | Saída prevista no próprio dia, quando o turno previsto não cruza. |

**Sai:** a derivação pelas datas da entrada real e efetiva e o recuo pela comparação de horas. A saída prevista continua sendo montada pelo juiz da virada prevista. `app/ponto/motor_calculo_v2.py:2573-2602`

**ANDA SEM A PARTE (2).** Comercial e 12x36 já recebem `dia_jornada` e chamam a mesma função de pontualidade. Os seis lugares precisam mudar juntos, pois J15 atualmente compensa uma derivação que será retirada. `app/ponto/motor_calculo_v2.py:3638`, `:3741`, `:3995-4006`, `:2586`

| Competência | Pessoas | Minutos | Linha da tabela |
|---|---:|---|---|
| 10/2026 | 5 | +2.312,4 atraso | x_4, J13 `horas_atraso` |
| 11/2026 | 7 | +1.771,2 atraso; −33 antecipada | x_4, J13 `horas_atraso` e `horas_saida_antecipada` |
| 12/2026 | 6 | +1.716 atraso | x_4, J13 `horas_atraso` |
| 01/2027 | 0 | 0 | x_6, J12–J17 |

J12, J14, J15, J16 e J17 tiveram zero mudança isolada nas quatro competências (x_3 e x_6, respectivas linhas). O efeito dos seis juntos está [nao verificado].

- **RED primeiro:** entrada após meia-noite, saída prevista em D+1, saída diurna que escorrega para D+1, volta legítima da pausa e teto L-093. `app/docs/LEIS.md:113`, `:119`
- **Testes que protegem hoje:** `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:190-193`; `app/ponto/tests/test_o271_pontualidade_no_comercial.py:177`, `:237`; `app/ponto/tests/test_l093_teto_pontualidade.py:90`.
- **Risco:** aumento indevido de desconto, especialmente pelo J13. O resultado da troca conjunta e os testes que cairão estão [nao verificado]. [nao verificado]
- **Teto proposto:** 70 linhas de produto, 140 de teste, 1 volta. Estimativa [nao verificado]. [nao verificado]

### Fatia 3 — O motor recebe o par com seu dia (6 lugares)

| Lugar | Função e linha atual | Troca |
|---|---|---|
| J06 | `_periodos_pelo_marco` — app/ponto/motor_calculo_v2.py:635 | Células pelo dia julgado. |
| J07 | `_periodos_pelo_marco` — app/ponto/motor_calculo_v2.py:743 | Período com dia recebido. |
| J08 | `_periodos_pelo_marco` — app/ponto/motor_calculo_v2.py:744 | Intervalo pertencente ao mesmo turno. |
| J09 | `_dia_do_turno_do_par` — app/ponto/motor_calculo_v2.py:1060 | Dia entregue pelo juiz à janela. |
| J18 | `calcular_mes` — app/ponto/motor_calculo_v2.py:2798 | Dia recebido com o período. |
| J19 | `calcular_mes` — app/ponto/motor_calculo_v2.py:2826 | Retira a herança de seis horas. |

**Sai:** o segundo pareamento para obter o mapa de dias, a reconstrução pela data civil, a substituição de pares pela ata dentro do motor e a herança por distância. O adaptador conserva `Turno.data_turno` junto às pontas e aos intervalos. `app/ponto/motor_calculo_v2.py:587-588`, `:976-1004`, `:2734-2736`, `:2798-2826`, `app/ponto/adaptador_motor.py:80-82`

**SÓ ANDA COM A PARTE (2) PRONTA.** A parte (1) corrige minutos da entrada. O desaparecimento da herança exige que o juiz já reconheça a jornada inteira, inclusive a pausa e o papel das marcas. Além disso, os quatro motores passam pelo mesmo adaptador. `app/ponto/motor_calculo_v2.py:587`, `:3177`, `:3325`, `:3636`, `:3979`

| Linha da tabela | 10/2026 | 11/2026 | 12/2026 | 01/2027 |
|---|---|---|---|---|
| J06 — x_3/x_4/x_6 | 0 | 1 pessoa; −240 trabalhados, −205,2 noturnos, −239,4 HE | 0 | 0 |
| J07 e J08 — x_3/x_6 | 0 | 0 | 0 | 0 |
| J09 — x_4/x_6 | 0 | 0 | 1 pessoa; +239,4 trabalhados, +178,2 noturnos | 0 |
| J18 — x_3/x_6 | 0 | 4 pessoas | 7 pessoas | 0 |
| J19 — x_3/x_4/x_6 | 8 pessoas | 9 pessoas | 10 pessoas | 7 pessoas |

J06/11 também reduz HE100 e HE100 feriado em 239,4 cada e HE100 noturna em 179,4, rubricas sobrepostas da x_4. J18 muda furos, distribuição diária e DSR, sem delta mensal de minutos listado na x_4.

**Minutos do J19, sem repetição:**

| Competência | Trabalhados | Noturnos | Atraso | Antecipada | Demais rubricas |
|---|---:|---:|---:|---:|---|
| 10/2026 | +1.020,6 | +143,4 | +217,2 | +133,8 | +499,8 HE; +60 intrajornada |
| 11/2026 | −1,2 | 0 | +53,4 | +1.350 | +63 HE; −326,8 DSR |
| 12/2026 | −1.486,8 | −712,8 | +439,8 | +369 | +60 intrajornada |
| 01/2027 | +1.027,2 | +484,2 | +466,2 | +87,6 | 6 furos |

Fontes das quatro linhas: x_4 `J19/competência/rubrica` e x_6 `J19/2027-01`.

O mês inteiro refeito da x_5 registra 31, 46 e 59 pessoas nas competências 10, 11 e 12. O resultado exclusivo desta fatia, depois das duas primeiras, e o mensal refeito de janeiro estão [nao verificado].

- **RED primeiro:** as 14 noites partidas do x_2, a col200 com os 240 minutos e a falta falsa, os pares da troca de vínculo, pausa fechada com tipo invertido e duas jornadas verdadeiras próximas. `app/ponto/turnos.py:158`, `app/docs/LEIS.md:119`, `:155`, `:158`
- **Testes que travam:** `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:215-227`; `app/ponto/tests/test_motor_partido_dia_do_turno.py:110`; `app/ponto/tests/test_pausa_deslocada.py:46`, `:59`; `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:105`, `:168`, `:679,`; `app/ponto/tests/test_dupla_contagem_dia20.py:30`.
- **Bloqueio confirmado no gabarito atual:** `test_ramo2_heranca_vao.py:437-464` ainda exige 540 minutos na véspera. Para a troca de vínculo descrita, a L-132 exige 240 + 300 nos respectivos dias. `app/docs/LEIS.md:155`
- **Teto proposto:** 350 linhas de produto, 320 de teste, 1 volta. Estimativa [nao verificado]. [nao verificado]

### Fatia 4 — Fechamento, somente no papel (3 lugares)

| Lugar | Função e linha atual | Contrato |
|---|---|---|
| J21 | `apurar_por_fatia` — app/ponto/services/fechamento.py:255 | Selecionar pelo `Turno.data_turno`, conservando a borda física. |
| J22 | `recalcular_fechamento_mes` — app/ponto/services/fechamento.py:1048 | Descobrir dias órfãos pelo dia julgado. |
| J23 | `recalcular_fechamento_mes` — app/ponto/services/fechamento.py:1094 | Apropriar o período órfão pelo dia recebido. |

Sai a projeção civil como dona do período. A carga física continua necessária para alcançar a saída do turno. `app/ponto/services/fechamento.py:255-257`, `:1048-1098`

**DEPENDE DA PARTE (2) E DA FATIA 3.** O motor ainda pode reatribuir o dia de um período recebido e descartá-lo fora da janela. `app/ponto/motor_calculo_v2.py:2798-2849`

Impacto isolado: zero pessoas e zero minutos nas quatro competências (x_3 e x_6, J21–J23). A medida da troca conjunta com o motor permanece [nao verificado].

**RED primeiro:** perda, duplicação, fotografia simultânea de marcas e juiz e conservação do envelope O85. Os testes existentes de referência são `app/ponto/tests/test_dupla_contagem_dia20.py:30` e `app/ponto/tests/test_o85_buraco_de_vinculo.py:82-103`. Testes exatos da D na árvore atual [nao verificado].

**Teto autorizado agora:** zero linhas de produto, zero de teste, zero voltas. `app/docs/CORTES.md:1484-1486`

## 2. Por que a causa D parou

- A última volta perdeu 300 minutos na troca noturno → diurno, manteve duas fotografias dos fatos, encurtou a janela O85 e terminou com 17 vermelhos (x_8, verif_D4b).
- O aval encerrou D sem nova volta. Permanece o caminho de descarte pelo dia reatribuído dentro do motor. `app/docs/CORTES.md:1484-1486`, `app/ponto/motor_calculo_v2.py:2847-2850`
- Reabrir exige parte (2) pronta, fatia 3 certificada, fotografia comum, envelope O85 preservado, REDs nos dois sentidos da troca e novo aval. `app/ponto/services/fechamento.py:1048-1098`, `app/docs/LEIS.md:155`

## 3. Ordem recomendada

**1 → 2 → 3 → 4**, com a origem do dia estabilizada antes da retirada da herança e com autorização própria para reabrir o fechamento. `app/docs/CORTES.md:1017`, `:1484-1486`

**Ronald, autoriza a fatia 1 (J10 e J11) assim que a parte (1) estiver no ar, para passar o dia já recebido aos leitores do previsto e do intervalo, com risco de alterar o piso e a HE e teto proposto de 35 linhas de produto, 100 de teste e uma volta, conforme `app/ponto/motor_calculo_v2.py:1470` e `:1556`?**

## 4. O que a DIA solta

| Obra ou programa registrado | O que falta | Peça da DIA que contribui para soltar |
|---|---|---|
| ESPELHO-VERDADE | Geometria única, equivalência entre desenho e soma, certificação | Parte (2), fatia 3 e fechamento. `app/docs/BACKLOG.md:1536` |
| FOLHA-ONLINE | Fechamento e leitores sobre o mesmo fato | Fatias do motor e fechamento. Programa E5 registrado em `app/docs/BACKLOG.md:1536` |
| MOTOR-PASSA-O-TURNO-A-VOLTA | Régua recebe o turno inteiro | Parte (2) e fatia 3. `app/docs/BACKLOG.md:962` |
| O68 — Aposentar plano B | Pareamento do dinheiro pela autoridade | Parte (2) e fatia 3. `app/docs/BACKLOG.md:1571` |
| DIA-ULTIMO-DIA-SALDO | Pareamento auxiliar da virada e medida | Fatia 3 e fechamento. `app/docs/BACKLOG.md:1950` |
| DIA-GUARDA-E-PISO-SALDO | Causas F/H e proteção do dia publicado | Cobrança na virada, parte (2) e fatia 3. `app/docs/BACKLOG.md:1951` |
| JUIZ-DO-PAR-GRUPO-1 | Segundo pouso, detector | Parte (2), seguida da medida própria. `app/docs/BACKLOG.md:961` |
| E1-A2-VAZIO-MEDIR | Origem sem dia no fecho | Fechamento, após medida própria. `app/docs/BACKLOG.md:952` |
| BATERIA-DINHEIRO | Quarto parâmetro, após as espúrias | Conclusão das fatias do motor e demais pré-requisitos registrados. `app/docs/BACKLOG.md:2123` |
| APOSENTA-ORACULO | Remoção após o propositor | Parte (2) e fatia 3, além das peças restantes da DIA. `app/docs/BACKLOG.md:2969` |
| ESMERIL-V2 e O243 | Portão 20/20 e disparo autorizado | DIA completa, incluindo os lugares restantes fora deste contrato. `app/core/contratos_estruturais.py:225-230`, `app/docs/BACKLOG.md:1965`, `:1691` |

A obra específica FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO está encerrada; a dependência acima pertence ao programa de fechamento online. `app/docs/BACKLOG.md:2664`, `:1536`

**Situação:** contrato em papel. Tetos propostos, medidas atuais e execução dos testes [nao verificado]. [nao verificado]

## 28/12 18:05 · sessao fa255270b1fb · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: falta lei | teto 120/240 linhas | os 78 dias: sozinhos nao | proximo: responder as duas perguntas de lei | onde: app/ponto/turnos.py:1177

## 1. Por que nascem as pioras

A numeração da volta 3 vem do patch x_3. A numeração de hoje foi conferida diretamente na cópia. A execução de cada ramo em produção permanece [nao verificado].

| Causa | Dias explicados e caso | Volta 3 | Hoje |
|---|---|---|---|
| Luz de ata incompleta ganha autoridade sobre o dia e interrompe a jornada em curso. | 3 pioras: col1109 21/12, col868 14/10 e 18/10. | `turnos.py:1199,1366,1768,301` | `turnos.py:319,1697,1820` |
| Fechamento ampliado para 26 h entrega outro período à herança de até 6 h do motor. | 2 pioras: col820 05/10 e 28/10. | `turnos.py:1529`, `motor_calculo_v2.py:2819-2843` | `turnos.py:1453`, `motor_calculo_v2.py:2802-2826` |

Os dois dias de col820 preservam suas jornadas originais no juiz. O motor acrescenta períodos do dia seguinte, respectivamente 1.228,2 e 436,7 minutos. Isso viola a L-085. `app/docs/LEIS.md:119`, x_5 itens 4 e 15, x_a.

**As 14 jornadas longas** comportam a seguinte repartição pelo formato observado nos anexos. A contagem por ramo executado permanece [nao verificado].

| Causa | Dias | Volta 3 | Hoje |
|---|---|---|---|
| Fechamento de entrada antes aberta pelo envelope ampliado. | 3: col451 05/10 e 23/10, col302 06/12. | `turnos.py:1058,1149,1529` | `turnos.py:1071,1162,1453` |
| Continuidade aceita dentro de 26 h, mesmo com saída concorrente ou jornada seguinte. | 7: col879 26/09, col297 21/09, col924 13/09 e 21/09, col788 24/09 e 02/10, col627 17/12. | `turnos.py:1372-1432,1529` | `turnos.py:1328-1341,1474-1487` |
| Fechamento ampliado com exposição à herança do motor. | 4: col820 05/10 e 28/10, col879 16/10, col788 30/09. | `turnos.py:1529`, `motor_calculo_v2.py:2819-2843` | `turnos.py:1453`, `motor_calculo_v2.py:2802-2826` |

Há ainda um agravante transversal. A volta 3 transforma atas curtas em atas recusadas para o leitor do motor. A conta pode então divergir da jornada exibida. Quantos dias dependem dessa condição [nao verificado]. Volta 3 `app/ponto/turnos.py:1568-1586`, `app/ponto/adaptador_motor.py:54-56`. Hoje `app/ponto/adaptador_motor.py:54-77`, `app/ponto/motor_calculo_v2.py:673,743-748`.

## 2. Um desenho só

**Regra para o DP.** Cada jornada pertence ao dia em que começou. Uma pausa comprovada conserva a jornada inteira. Uma nova entrada comprovada abre outra jornada. Quando falta uma ponta e as marcas admitem mais de uma interpretação, fica uma pergunta em aberto. L-085, L-087 e L-088 (`app/docs/LEIS.md:119-122`).

| Ordem da decisão | Lei | Função existente |
|---|---|---|
| Trabalhar com marcas apuráveis e vínculo vigente. Respeitar a troca de vínculo. | L-025 e L-132 | `app/ponto/turnos.py:2997,1930` |
| Aproveitar o papel comprovado da ata. Luz isolada protege a marca, sem decidir sua jornada. | L-087 | `app/ponto/turnos.py:873,1653-1702` |
| Reconhecer a continuidade pelas marcas de trabalho dos dois lados da pausa, respeitando jornadas distintas. | L-031, L-032 e corte da cirurgia | `app/ponto/turnos.py:393,1474`; `app/docs/CORTES.md:3074` |
| Depois de pausa fechada, reconhecer a saída pela posição. | L-115 | `app/ponto/turnos.py:928` |
| Atribuir o dia uma vez, pela entrada pertencente à jornada. | L-085 | `app/ponto/turnos.py:255,319` |
| Aplicar os separadores existentes por classe, conservar o limite de 26 h e transformar previsto + 4 h em aviso C9. | TETO-VIRA-AVISO e PAR-PELO-TURNO-V6 | `app/docs/CORTES.md:922,3074`; `app/docs/PROMPTS.md:2852` |

**Entrada:** `parear_turnos` recebe batidas, marcos, papel da ata, vínculo e limites da classe. **Saída:** os `Turno` existentes, com dia, entrada, saída, marcas da pausa e estado aberto. A pausa reconhecida segue por `intervalos_do_turno`. `app/ponto/turnos.py:1177,319,485`.

A alimentação precisa usar os mesmos limites no juiz do colaborador e no caminho do motor. Hoje o primeiro usa os padrões do pareador, enquanto o segundo passa os limites da classe. `app/ponto/turnos.py:1177,1964`; `app/ponto/motor_calculo_v2.py:559-563,835-836,3310,3956`.

**Como impedir jornadas falsas de mais de 18 h:** decidir primeiro a quem pertence cada ponta. Somente depois aplicar o envelope e emitir C9. Uma saída faltante permanece em aberto quando o fechamento não está comprovado. O limite de 18 h serve à conferência, pois uma jornada real pode ultrapassá-lo pela lei vigente. `app/docs/LEIS.md:122`; `app/docs/CORTES.md:922`.

### O que esse desenho alcança nos casos já lidos

- **174 dias:** x_6 registra 53 acertos novos, 87 certos nos dois, 22 errados nos dois, 11 à parte e 1 piora. A ficha individual completa não foi fornecida. Total que o desenho acertaria [nao verificado].
- **Caso de origem, col922 20/12:** uma jornada, 525 trabalhados e zero de pausa paga. É o primeiro RED do desenho. `app/docs/CORTES.md:3072`.
- **14 casos das quatro causas anteriores:** o reconhecimento da continuidade alcança C1 a C3. C4 exige resolver a pausa com tipos invertidos. O dia segue a L-085. `app/ponto/turnos.py:308,1283-1289,1389,1474-1482`; x_8.
- **136 dias:** a volta 2 teve 54 acertos, 15 pioras, 48 erros nas duas contas, 16 sem lei e 3 de cadastro. O desenho protege os 11 dias de pausa incompleta (A/B), o dia de saída faltante (C) e os 2 de troca de vínculo (D). O dia de col820 (E) depende do motor. `app/docs/LEIS.md:82,119,122,155`; x_7. Resultado integral [nao verificado].
- **20 dias:** dos 13 acertos da volta 3, oito envolvem a parte (1), dois a pausa incompleta e três a saída posicional. Preserva-se o gabarito de col1109. Col130 29/10 entra na prova da saída posicional. `app/docs/CORTES.md:927`; `app/docs/LEIS.md:82,119,158`; x_6.

**Dependência do motor:** ainda que o juiz entregue o dia certo, a herança pode transferir o período para outro dia. Os dois casos de col820 exigem que o contrato próprio do motor elimine essa contradição. `app/ponto/motor_calculo_v2.py:2798-2826`; `app/docs/CORTES.md:3077`.

### Duas perguntas que faltam à lei

1. **Saída concorrente dentro de 26 h**, como col451 23/10 e col879 26/09. A L-087 define quem julga o papel da marca, mas o teto apenas limita a duração. Deve-se (A) manter o par em aberto quando duas interpretações subsistem, aguardando o DP, ou (B) aceitar a saída disponível quando nenhuma entrada concorrente foi comprovada? `app/docs/LEIS.md:121-122`; `app/docs/CORTES.md:922`.
2. **Pausa com tipos invertidos e ata inconclusiva**, como col220 10/11 e 12/11. A L-115 exige pausa fechada. Deve-se (A) exigir confirmação dos papéis internos pelos marcos ou pela ata, ou (B) reconhecer a pausa pela posição das quatro marcas quando houver uma única interpretação temporal? `app/docs/LEIS.md:121,158`; `app/ponto/turnos.py:897-915`.

**Teto proposto:** 120 linhas de produto, concentradas em `app/ponto/turnos.py`, e 240 de testes. Estimativa de construção [nao verificado]. O contrato do motor tem teto próprio.

## 3. Os 78 dias saem sozinhos?

**Não, com a prova disponível.** Os 14 acertos em 23 lidos são promissores, mas a mudança de pausa na volta 3 depende também do novo carimbo `_intra_posicional`, produzido pelo reconhecimento ampliado de continuidade. Isolar seu leitor não reproduz necessariamente os acertos. Volta 3 `app/ponto/turnos.py:840-843,1398-1413`; hoje `app/ponto/turnos.py:862-865`.

O x_a fornecido não discrimina individualmente os 78 dias com geometria preservada. A causa comum aos 78 permanece [nao verificado].

- Teto para eventual fatia independente: **20 linhas de produto e 80 de teste**, em `app/ponto/turnos.py:781`. Estimativa [nao verificado].
- Falta provar a independência dos produtores do carimbo, ler os 55 dias restantes pela lei e demonstrar que a fatia não altera dia, pontas, vínculo ou turno aberto. `app/docs/LEIS.md:119,159`.

## 4. O que o desenho não resolve

| Destino | Casos |
|---|---|
| Cadastro | col988 16/10, col876 08/11, col820 20/10, col899 26/09 e col949 03/11. Vigências ou jornadas cadastradas incompatíveis. L-084, L-132 (`app/docs/LEIS.md:118,155`). |
| Batida / DP | col879 26/09, col451 05/10 e 23/10, col924 13/09 e 21/09, enquanto faltar confirmação das pontas. L-087/L-088 (`app/docs/LEIS.md:121-122`). |
| Motor | col263 24/08, col911 08/09 e col788 19/12, expressamente separados pelo corte anterior. `app/docs/CORTES.md:3076`. |
| Motor | col879 16/10, herança e autorização de HE de outro dia. `app/docs/CORTES.md:978`; `app/ponto/motor_calculo_v2.py:2826`. |
| Motor | Erros de pontualidade em folga, como col1026 11/11 e col865 27/12, quando a geometria já estiver correta. L-093 (`app/docs/LEIS.md:113`). |

A classificação completa dos erros remanescentes dos 174 casos está [nao verificado]. O critério de destino é a L-099 (`app/docs/LEIS.md:124`).

## 5. Recomendação única

Ronald, aprova fechar as duas perguntas de lei antes de autorizar a construção de até 120/240 linhas no juiz existente, mantendo os 78 dias na mesma obra e a cura da herança no contrato próprio do motor? (`app/docs/CORTES.md:3077`; `app/ponto/turnos.py:1177`).

## 28/12 18:04 · sessao 46e9ede36739 · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 10 | proximo: acertar o rito dos mutantes e reconferir | onde: app/docs/CORTES.md:921

**DIVERGENCIA**

1. O plano (6) antecipa a prova dos defeitos plantados à volta intermediária. A regra viva manda: “Mutante roda UMA vez por obra, na cadeia que abre o opus final”. O aval exige os defeitos plantados, mas não dispensa essa ordem. Correção mínima: RED-CERTO e testes nas voltas intermediárias, mutantes na cadeia final. (x_1_aval.txt:12; app/docs/CORTES.md:921)

**OBSERVACAO**

1. Escopo, teto, prioridade, dependência do relógio e registro da próxima fatia conferem com os anexos. O padrão escolhido consta do glossário. (x_1_aval.txt:6-14; x_3_dia_na_frente.txt:11; app/docs/GLOSSARIO.md:11)
2. Explicitar que errar o alvo de 1 s permite pousar somente com ganho de velocidade. Repetir também o caso de origem dos cinco casos decididos seguido da troca de motivo. (x_1_aval.txt:4,12-14; CLAUDE.md:46-49)
3. A comparação deve abranger todas as pessoas do alcance expandido, campo a campo, na mesma fotografia. Diferença segura o pouso. (x_1_aval.txt:8) [nao verificado]
4. O tempo duplicado está confirmado no código: `montar_casos` reparte todos os chamados e lê HE antes do corte. `_he_atual` descarta essas linhas de HE e as refaz. (app/chamados/services/resolver.py:151-155; app/chamados/services/resolver_lavrado.py:48-56)
5. Caminho compartilhado: comando → `lavrar_lista_resolver` → `fonte_lista_resolver` → `montar_casos`. A tela entra na mesma fonte por `_reconciliar`. O parâmetro desligado por padrão protege ambos os modos do comando. (app/chamados/management/commands/reconstruir_lista_resolver.py:73; app/chamados/services/lista_resolver_lavrada.py:138-143,443-454; app/chamados/services/resolver_lavrado.py:43)
6. Crédito: destino vivo vence o chamado pai. Cortar o destino indevidamente transfere o crédito ao pai. `_alcances` cobre ambos os extremos e o titular da disputa, repetindo até fechar o conjunto. (app/chamados/services/raiox.py:78-82,178-187; app/chamados/services/lista_resolver_lavrada.py:114-135)
7. Âncora: a resposta pertence ao destino ou, na sua ausência, ao chamado da disputa. O mesmo fechamento cobre essa ligação e preserva o contexto de `lidas`. (app/chamados/services/fio.py:98-119; app/chamados/services/resolver.py:231-250; app/chamados/services/lista_resolver_lavrada.py:114-135)
8. Transferência: o alcance consulta o dono atual, as referências dos avisos e as linhas antigas da projeção. Cobre a ligação entre origem e destino quando existe referência ao chamado. (app/chamados/services/resolver_lavrado.py:37-42; app/chamados/services/lista_resolver_lavrada.py:106-135)
9. Deduplicação: o crédito usa conjuntos de IDs de chamados e a partição usa mapa por ID. Não encontrei deduplicação entre pessoas nesse trecho. O teste existente exige expressamente a partição global do comando. (app/chamados/services/raiox.py:178-187; app/chamados/services/verbos.py:34-56; app/chamados/tests/test_lista_resolver_lavrada.py:275-293)
10. O restante do rito confere, incluindo import tardio, volta intermediária, certificação, pouso conjunto e limite de 30 minutos. Permanecem obrigatórios o RED evidenciado, a linha LEI-AKITA no commit e a conferência da árvore certificada. (app/docs/CORTES.md:2384-2386,3120; CLAUDE.md:62-68,150-155; .claude/skills/raias-e-pouso/SKILL.md:41-49)

**NAO VERIFICADO**

- Registro dos dois cortes novos na cópia, presença do commit do relógio no comboio e sua volta concluída em produção. [nao verificado] [nao verificado]
- Igualdade na sombra, tempos efetivos e cobertura dos vínculos existentes nos dados reais. [nao verificado]

## 28/12 17:54 · sessao d7865623248b · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: abrir leituras e conferir arquivos do construtor H | onde: .claude/skills/raias-e-pouso/SKILL.md:36

### DIVERGENCIA

Nenhuma encontrada. Os avais fornecidos emendam expressamente as restrições anteriores de construção, pouso, espera da 12 e prioridade. (app/docs/CORTES.md:3077-3082; x_1_aval.txt:10-11; x_4_a_12.txt:5-8)

### OBSERVACAO

1. Parte (1): preservar o teto de 20 linhas de produto e todas as condições de retorno previstas no aval. (x_1_aval.txt:5)
2. A entrada antecipada altera somente trabalhado e noturno, com pontualidade intacta e turno partido excluído. (app/docs/CORTES.md:927)
3. O rito de prova e pouso está correto. O checador de import tardio roda após o commit do construtor. Antes do merge, conferir os arquivos contra a árvore certificada. (app/docs/CORTES.md:2385-2387; .claude/skills/raias-e-pouso/SKILL.md:41-47)
4. A regravação exige também prova de frota depois do apply, no mesmo marco, além da medida da porta. A L-124 continua vigente. (.claude/skills/dinheiro-e-exportacao/SKILL.md:20-35; app/docs/CORTES.md:1403)
5. Causa H: incluir no pronto a prova de redução da dívida em pelo menos dois lugares. (x_1_aval.txt:14)
6. **Juiz da competência paga:** `competencia_ja_paga`, K10, responde pelos dois casos, TXT vigente ou marca externa ativa. (app/folha/services/competencia_paga.py:23-62)
7. A composição existente para cobrança já consulta a competência pelo corte da empresa, chama K10 e encaminha os excluídos ao DP. (app/chamados/services/cobranca_folha.py:72-82)
8. As leituras 6 e 7 podem abrir em paralelo, pois são somente leitura. (x_1_aval.txt:7-8,12)
9. Os arquivos autorizados para H são `app/chamados/services/disputa_emissao.py:786` e `app/escala/servico_jornada.py:220`. Confirmar ausência de arquivo comum antes de abrir o construtor. (.claude/skills/raias-e-pouso/SKILL.md:36-38)

### NAO VERIFICADO

- Interseção efetiva dos arquivos das cópias vivas da falta com abono, fila da batida, avisos da Resolver e TXT da rescisão. A cópia disponível não contém seus diffs. [nao verificado]
- Hashes dos candidatos, prova r_p2, 18 defeitos, medidas de produção e teto de 80/260 linhas da causa H. [nao verificado]
- Registro dos cortes posteriores no repositório. A conferência considerou os anexos fornecidos. [nao verificado]

## 28/12 17:50 · sessao 389433ff3291 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: entregue | testes 100 linhas (+2 removidas) | sonda 330 linhas | proximo: Code roda | onde: app/folha/tests/test_gestao_volta1.py:137

**Decisões entregues**

- D-1 e D-2. As seis situações e o desaparecimento da pessoa. `app/folha/tests/test_gestao_volta1.py:137,204`
- D-3. 0% vermelho e ausência de cálculo no W5. `app/folha/tests/test_gestao_volta1.py:231`
- D-4 a D-12. Sonda dos dois pares pelo HTML, paginação, três exceções, releitura, transação somente leitura, erro plantado e saída JSON. `app/folha/tests/_sonda_pares_da_folha.py:20,92,107,175,217,257,270,295,306`

**Defeitos a plantar para o RED**

| Teste | Mutante no produto | [nao verificado]
|---|---|
| D-1 | Em `app/folha/views_gestao.py:169`, substituir o teste de pertinência pela conservação exclusiva de `sem_escala`. |
| D-2 | Em `app/folha/views_gestao.py:169`, limpar `estado['situacao']` quando a pessoa desaparecer do recorte. |
| D-3, 0% | Em `app/templates/folha/_gestao_pessoa.html:9`, trocar `elif r.pront` por `elif r.pront and r.pront.pct`. |
| D-3, sem cálculo | Em `app/templates/folha/_gestao_pessoa.html:14`, retirar o aviso `sem cálculo`. |

**Verificação.** Sintaxe conferida em memória nos dois arquivos. Execução dos testes, mutantes e sonda [nao verificado]. [nao verificado]

**Ficou de fora.** Nenhuma entrega prevista. Zero linhas de produto alteradas. A sessão deve levar a sonda para logs.

LEI-AKITA: origem=folha/views_gestao.py:163, testemunha=ponto/services/fechamento_lista.py:52, RED=folha/tests/test_gestao_volta1.py:137, quem-mais-le=folha/views_retrato.py:298 e ponto/views.py:1121, juizes novos=0, padrao=n/a (instrumento)

## 28/12 17:40 · sessao f7ebfd67e40e · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: abrir construtor na vez autorizada | onde: app/docs/CORTES.md:2974

**DIVERGENCIA**

Nenhuma contradição comprovada com lei viva não dispensada. (CLAUDE.md:31, app/docs/LEIS.md:813)

**OBSERVACAO**

1. A retirada da espera da 12 e o segundo pouso próprio respeitam as emendas expressas de x_1 e x_3. O limite de 30 minutos permanece. (.claude/skills/raias-e-pouso/SKILL.md:41-45)
2. A comparação entre telas é prova de equivalência de apresentação, compatível com a L-110 enquanto nenhuma conta for alterada. (app/docs/LEIS.md:60,138)
3. Fechamento mora em `app/templates/base.html:153`, com rótulo na linha 157. A casca do colaborador não possui esse item. (app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:167-192)
4. A troca toca obrigatoriamente o template base e exige smoke de clique nas duas cascas antes do pouso. O código permite realizar a troca sem alterar static ou service worker. (.claude/skills/front-ui/SKILL.md:15, app/templates/base.html:153-157)
5. **Permissão:** quem possui `ver_folha` já acessa ambas as telas antigas. A nova apresenta dados dessas mesmas fontes. Histórico e rescisão também possuem portas anteriores com essa permissão. Não identifiquei categoria adicional de dado acessível. (app/ponto/views.py:1123, app/folha/views_retrato.py:302, app/folha/views.py:651, app/folha/views_rescisao.py:61-77)
6. Aprovar e reabrir continuam exigindo `editar_folha`. A tela anterior esconde Reabrir quando trancada, embora a porta aceite o ato. Preservar essa distinção. (app/ponto/views.py:1467-1493, app/templates/ponto/_fech_linha.html:61)
7. A sonda precisa interceptar somente a gravação da preferência. O usuário de leitura não pode escrever nem dentro de transação posteriormente desfeita. (bin/sonda_leitura.sh:9-16, app/folha/views_retrato.py:164, app/colaboradores/models.py:212-217)
8. Comparar efetivamente todos os lotes. A tela anterior entrega contextos diferentes na primeira página e nos lotes seguintes. (app/ponto/views.py:1113-1118,1207-1214)
9. Permanecem obrigatórios o caso de origem no navegador a 1920 e 1366, a tabela de inventário das telas, o teto de três voltas do primeiro pouso e a abertura sem aumento de tempo. (app/docs/CORTES.md:2975-2978)
10. Preservar a emenda sobre retrato desatualizado, explicando que a situação é atual e a lista por motivo pertence à foto. (app/docs/CORTES.md:2989)

**NAO VERIFICADO**

- Registro dos dois cortes de 28/12 nos documentos da cópia. [nao verificado]
- Conteúdo exato do commit cc1e1bce3, os dois testes pedidos e a releitura. [nao verificado]
- Equivalência em produção, permissões efetivamente atribuídas aos usuários e tempos de abertura. [nao verificado]

## 28/12 17:38 · sessao af007b4213c0 · AUSENCIA-UMA-VIGENTE · construtor · origem=Code

RESUMO: achado | produto 150 de 160, teste 293 de 320 | proximo: Code executar REDs, mutantes e suite | onde: app/folha/export.py:139

Diff entregue na cópia, dentro dos dois tetos, sem commit ou `git add`. [nao verificado]

## Decisões

| Decisão | Entrega |
|---|---|
| D-1 | Fonte única por registro e dia, compartilhada entre minutos e datas. `app/folha/export.py:139,185,228` |
| D-2 | Exclusão exclusiva da falta aprovada coberta por abono integral vencedor. `app/folha/export.py:150` |
| D-3 | Horizonte 12/2026, competência da empresa, mapa vazio de exceções por CNPJ e respeito à guarda. `app/folha/export.py:126,130` |
| D-4 | Rateio anterior à exclusão, preservando parcelas e multiplicidade das datas. `app/folha/export.py:148,228` |
| D-5 | Reutilização dos dias inteiros carregados pelo fechamento e pelo espelho. `app/ponto/services/fechamento.py:1182`, `app/ponto/services/espelho.py:1380` |
| D-6 | Preservação dos dias decididos e apresentação do desconto histórico no cartão livre. `app/relatorios/cartao_pela_celula.py:427,443`, `app/ponto/services/espelho.py:1399` |
| D-7 | Férias contam o registro pela data inicial e examinam sua extensão inteira. `app/ferias/models.py:144`, `app/folha/export.py:170` |
| D-8 | Resumo, absenteísmo, ranking, score e alertas migrados. `app/inteligencia/resumo.py:44`, `app/relatorios/views.py:214`, `app/inteligencia/views.py:15`, `app/inteligencia/management/commands/calcular_scores.py:12`, `app/inteligencia/management/commands/gerar_alertas.py:54` |
| D-9 | Exclusão aplicada na leitura das parcelas. `app/folha/export.py:139` |

## REDs e mutantes propostos

Testes escritos em `app/folha/tests/test_falta_coberta_por_abono.py`.

| RED | Defeito literal na BASE | Mutante proposto | Teste | [nao verificado]
|---|---|---|---|
| F1 | `out[d] = out.get(d, 0.0) + m` — export.py:142 | Suprimir a condição de exclusão da parcela. | :75 |
| F2 | `for a in ausencias_na_janela(...)` — export.py:140 | Considerar qualquer abono aprovado, ignorando o vencedor. | :110 |
| F3 | `for d, m in _rateio_por_dia(a, ini, fim).items()` — export.py:141 | Retirar o dia antes de calcular o denominador. | :121 |
| F4 | `descontam_vigentes()` — export.py:181 | Estender a retirada aos demais tipos descontáveis ou aos abonos parciais. | :131 |
| F5 | `return _datas_ausencia_tipo_janela(...)` — export.py:182 | Eliminar a vigência, a exceção por empresa ou a guarda. | :148 |
| F6 | `datas_decididas = _fx_falta_janela(...)` — cartao_pela_celula.py:419 | Usar somente datas descontáveis no conjunto dos decididos ou omitir a atualização do recorte livre. | :168 |
| F7 | `.count()` — ferias/models.py:152 | Contar todos os registros ou limitar a prova de cobertura ao período aquisitivo. | :187 |
| F8 | `_min_falta_por_dia(colab, _data_ini, _data_fim)` — fechamento.py:1182 | Descartar a cobertura recebida e consultá-la novamente. | :205 |
| F9 | `out[d] = out.get(d, 0.0) + m` — export.py:142 | Consultar cobertura para cobrança, admitindo pendentes, ou restaurar o desconto integral. | :236,244 |
| D8 | `.exclude(tipo__in=sorted(abonam_vigentes())).count()` — calcular_scores.py:13 | Restaurar a contagem dos registros brutos. | :264 |

## Verificação

- Sintaxe AST dos 14 arquivos e `git diff --check` conferidos.
- Em memória, as funções extraídas da cópia reproduziram o defeito da BASE e a resposta esperada para F1–F5, F7, F8 e F9. O mutante central restaurou o desconto indevido. `app/folha/export.py:139`
- Em memória, F6 preservou o dia decidido no recorte livre. O mutante que retira o dia abonado do conjunto dos decididos voltou a abri-lo. `app/relatorios/cartao_pela_celula.py:427`
- Os três testes de `app/folha/tests/test_rescisao_periodo.py:10` passaram.
- A execução dos novos testes Django foi bloqueada pela ausência de `django.contrib`. Suíte, RED-CERTO completo, PDF, DSR e contagem real de consultas **[nao verificado]**. [nao verificado]

## Vizinhos que precisam de ajuste

Conforme a guarda do brief, permanecem para o Code:

- `app/folha/tests/_inventario_c3_mutantes.py:625` — o mutante AST precisa acompanhar a nova fonte das parcelas.
- `app/relatorios/tests/test_lavratura_parcial.py:33`, `app/relatorios/tests/test_ramo2_c15_pdf.py:197`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:279` e `app/chamados/tests/e3_lu3_apoio.py:181` — os dublês precisam expor a nova resposta por registro e dia.

Nenhuma decisão D-1 a D-8 ficou de fora. A certificação permanece pendente.

**AVISO AO RONALD** — A medida fornecida indica dois dias e 1.100 minutos potencialmente corrigíveis em dezembro, zero em janeiro e zero mudanças de faixa de férias. A medida na sombra após a cura permanece [nao verificado].

LEI-AKITA: origem=app/folha/export.py:139, testemunha=app/ponto/turnos.py:2817,2872, RED=app/folha/tests/test_falta_coberta_por_abono.py:75, quem-mais-le=folha, rescisão, fechamento, espelho, cartão, férias e inteligência, juizes novos=0, padrao=Single Source of Truth.

_8084 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
