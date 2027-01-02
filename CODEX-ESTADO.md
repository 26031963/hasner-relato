# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 15:28** · publicado em **02/01/2027 15:28** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 15:28 · sessao 60bea4f6a6bc · AEJ-GERADOR · leitura · origem=Code

RESUMO: cabe | proximo: construir com N-9 reescrita | onde: app/ponto/livro_marcacao.py:39

## 1. B1 — Gravar primeiro

- API core e API alternativa chegam ao livro por `request.user.colaborador`. Essa relação carrega o colaborador, sem carregar a empresa. A autenticação JWT também não consulta Empresa. `app/api/views_core.py:393-401`, `app/api/views.py:416-424`, `app/api/credencial.py:106-123,189-203`, `app/colaboradores/mixins.py:340-345`.
- Navegador consulta o campo `onboarding_completo` do colaborador e entra no livro antes da triagem. `app/ponto/views.py:264-285`.
- Portanto, a consulta fiscal introduz uma espera pela empresa antes do toque nas três portas examinadas. `app/ponto/livro_marcacao.py:40-47`. Comportamento efetivamente observado em produção [nao verificado].
- Sem hora lida e sem hora crua, nenhuma das duas constraints condicionais de unicidade se aplica. A inserção com devolução de PK independe do marco. Não há FK para Empresa. `app/ponto/models.py:120-138`, `app/ponto/migrations/0084_livro_da_marcacao.py:14-37`.

Trocar `app/ponto/livro_marcacao.py:39-56` por:

```python
        with transaction.atomic():
            ToqueMarcacao.objects.bulk_create(
                [toque], ignore_conflicts=bool(toque.hora_lida or toque.hora_aparelho))
        registra_fiscal(toque, colab.cpf, None, prazo)
```

Retirar `FalhaFiscal, ler_configuracao,` do import da linha 22.

**Recomendo uma segunda transação, contendo a configuração do limite, a leitura da empresa e, quando necessário, a numeração.** Aproveitar o objeto carregado exigiria uma leitura anterior ao toque. Aproveitar uma consulta posterior da porta deixaria de cobrir recusas anteriores a essa consulta. `app/api/views_core.py:397-418`, `app/api/views.py:420-441`.

| Marco vazio | Antes da P2A | Atual | Proposto |
|---|---:|---:|---:|
| Comandos SQL incluindo transação própria | 3 | 4 | 7 |
| Comandos dentro do TestCase | 3 | 4 | 9 |

Contagem pelo desenho de `app/ponto/livro_marcacao.py:40-47`, `app/ponto/services/livro_fiscal.py:125-145` e `app/ponto/tests/test_livro_da_marcacao.py:282-293`. Medição da proposta [nao verificado].

**N-9 proposta:** uma consulta adicional de dados, um comando de limite e a delimitação da transação fiscal. Marco vazio sem trava consultiva nem registro fiscal. Falha ao consultar o marco gera registro de falha. A N-9 literal precisa dessa alteração.

## 2. B2 — Prazo acumulado

Em `app/ponto/services/livro_fiscal.py`:

- 30-37: receber `prazo` em `ler_configuracao` e chamar `_preparar_sql(prazo)` imediatamente antes do SELECT. Conservar a sanitização da exceção.
- 94-96: trocar a condição por `if restante < 0.001:` e o retorno por `return int(restante * 1000)`.
- Acrescentar após a linha 96:

```python
def _preparar_sql(prazo):
    _limitar_sql(_restante_ms(prazo))
    _restante_ms(prazo)
```

- 59-67: `_identificar(toque, prazo)` e `_preparar_sql(prazo)` antes do `.get()`.
- 79-80: `_tentar_trava(cnpj, prazo)` chama `_preparar_sql(prazo)`.
- 99-117: `_gravar` recebe `prazo`. Chamar `_preparar_sql(prazo)` imediatamente antes das consultas das linhas 100, 105, 110 e da criação da 115. Desdobrar a expressão condicional da linha 109 em `if ultimo[1] != '7':` para limitar também aquela leitura.
- 121-140: `_registrar(toque, cpf, configuracao, prazo)`. Dentro do `atomic`, após guardar os limites anteriores, executar `marco, cnpj_bruto = configuracao or ler_configuracao(toque.empresa_id, prazo)`. Identificação, comparação de hora, trava e `_gravar` ficam sob `if marco is not None:`.
- 140-145: conferir `_restante_ms(prazo)` antes da confirmação, conservar a restauração no aninhado e conferir novamente após restaurar. Mover `return nsr` para fora do `atomic`, precedido de:

```python
    if not aninhada and clock_gettime(CLOCK_MONOTONIC) >= prazo:
        with engolir(LOGGER, 'confirmacao_fiscal', colaborador_id=toque.colaborador_id):
            raise FalhaFiscal('prazo fiscal ultrapassado após confirmação')
```

- 148-153: retirar o desempacotamento e retorno antecipado. Chamar `_registrar(toque, cpf, configuracao, prazo)` dentro da proteção existente.

A soma passa a descontar o tempo já gasto antes de cada operação. O comando de configuração, a confirmação, a comunicação com o banco e o próprio INSERT do livro ainda podem ultrapassar o prazo. Uma confirmação tardia bem-sucedida conserva o NSR. `app/ponto/livro_marcacao.py:27-39`, `app/ponto/services/livro_fiscal.py:73-96,121-159`.

**Frase do cabeçalho e da mensagem:** “Tentativa fiscal com prazo de 20 ms, recalculado a cada operação. Confirmação pode ultrapassar o prazo. Falhas fiscais são registradas.”

O relógio e os motivos de disputa ainda podem atravessar uma mudança de vigência. Igualdade absoluta da resposta [nao verificado]. `app/chamados/detector_anomalias.py:73-93`.

Nenhuma das três entradas examinadas abre transação antes do livro. O perfil SaaS também não configura `ATOMIC_REQUESTS`. O ramo aninhado serve aos testes examinados. `app/config/settings/saas.py:83-92`, `app/api/views_core.py:393-401`, `app/api/views.py:416-424`, `app/ponto/views.py:264-311`, `app/ponto/tests/test_livro_fiscal.py:74`.

## 3. B3 — Migration 0068

Inserir antes do `AddField` e depois dele, respectivamente, as operações da 0067. `app/colaboradores/migrations/0068_marco_zero_fiscal.py:6-12`, `app/colaboradores/migrations/0067_uniformes_pessoa.py:7,14`.

```python
migrations.RunSQL("SET LOCAL lock_timeout = '4s'", reverse_sql=migrations.RunSQL.noop),
migrations.RunSQL(migrations.RunSQL.noop, reverse_sql="SET LOCAL lock_timeout = '4s'"),
```

## 4. Fila

- **1 entra.** CNPJ com verificador errado deve ficar sem NSR, conforme N-5. Em `app/ponto/services/livro_fiscal.py:54-56`, acrescentar rejeição de dígitos todos iguais e conferir os dois verificadores por módulo 11, com pesos de 5 a 2 cíclicos para o primeiro e de 6 a 2 para o segundo. Algoritmo proposto [nao verificado].
- **2 e 3 ficam na fila.** Exigem tratar identidade histórica e reconstrução da cadeia fiscal mascarada. `bin/sombra_mascara.py:42-70,87-89`, `bin/sombra_selo_pessoal.py:31-33`, `app/ponto/services/hash_afd.py:16-21`.
- **4 entra na mensagem.** A ordem do aval é parte 3, AFD, comprovante. Mensagens originais dos commits [nao verificado]. [nao verificado]

## 5. RED dentro do teto

- **B1:** retirar `test_RED_consulta_empresa_falha_preserva_livro` (`app/ponto/tests/test_livro_fiscal_portas.py:90-102`). Repor em `app/ponto/tests/test_livro_concorrencia.py:95` usando `sessao`, `Barrier(1)` e dois `Event`. Manter `LOCK TABLE colaboradores_empresa IN ACCESS EXCLUSIVE MODE` na conexão principal. O wrapper da outra conexão sinaliza no `finally` do SELECT fiscal e aguarda liberação. Antes de liberar, exigir `ToqueMarcacao.objects.count() == 1` na principal. Depois, exigir resposta `(200, 'ok')`, batida em `FIXO` e zero fiscais. Limitar a espera dos eventos. O teste usa marco vazio.
- **B2:** substituir o prazo artificialmente zerado de `app/ponto/tests/test_livro_fiscal_portas.py:103-109`. Guardar o patch de 2s da linha 37 de `test_livro_fiscal.py` como `self.prazo_alargado` e pará-lo neste caso. Simular `clock_gettime` começando em zero, acrescentando 6,25 ms após cada SELECT da configuração, trava, NSR existente e último NSR. Capturar chamadas de `_limitar_sql` e exigir `[20, 13, 7, 1]`, zero fiscais, um toque e batida aceita em `FIXO`.
- B1 libera a tabela após provar o toque confirmado e o retorno da tentativa fiscal. Manter a tabela travada até a resposta poderia bloquear consultas antigas da própria batida. `app/ponto/registro_batida.py:235-236,274-284`, `app/ponto/services/fechamento.py:875`.
- Trocar o CNPJ `123` por `00000000000190` no RED da linha 83 de `test_livro_fiscal_portas.py`. Ajustar os tetos para 9 nas linhas 43 desse arquivo e 289,293 de `test_livro_da_marcacao.py`. A linha 46 passa a exigir `RETURNING`, pois o toque sem hora ganha PK.
- Economizar seis linhas da captura em `test_livro_fiscal_portas.py:25-38`, usando diretamente `CaptureQueriesContext` dentro de `medir`. Incorporar o retorno do NSR de `test_livro_fiscal.py:163-170` ao subteste do reenvio das linhas 84-93, acrescentando três linhas. Retirar a conferência redundante da linha 137, mantida na 152. Retirar a conferência de comprimento do texto de ensaio em `test_hash_afd.py:21`, mantendo a conferência integral do código.

## 6. Conta

Estimativa de entradas da volta contra o teto fornecido:

- Programa: `livro_marcacao.py` até +5, `livro_fiscal.py` aproximadamente +12, migration 0068 +2. **Até 316/350.**
- Teste: `test_livro_fiscal_portas.py` −12, `test_livro_concorrencia.py` +21, `test_livro_fiscal.py` −6, `test_hash_afd.py` −1, `test_livro_da_marcacao.py` +0. **460/460.** [nao verificado]

A cópia não disponibiliza o repositório Git. Numstat contra o pai, execução dos RED e medição em banco [nao verificado].

## 02/01 15:25 · sessao a8b2537577b1 · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: zerar a espera semanal inteira inferior a um segundo antes do fechamento | onde: app/ponto/calculador/ajustes_semanais.py:107

**1. Chamadores e ruído**

- Os chamadores das linhas 55, 56, 58, 60, 75 e 97 não fornecem `espera`. Somente `extra_50`, `extra_50_noturna` e `reflexo` fornecem esse argumento. `app/ponto/calculador/fechamento.py:93-95`
- Em Python puro, somei minutos com fator 8/7. A precisão ao redor de 2.520 minutos é de 2,7 × 10⁻¹¹ segundo. Mesmo cem operações ficam na ordem de 10⁻⁸ segundo. Nenhum ruído acima do limite encontrado. Casos com quantidade extrema de trechos [nao verificado]. `app/ponto/calculador/ajustes_semanais.py:87-107`

**2. Bloqueador — espera inteira abaixo de um segundo**

- As linhas 96–97 zeram o excedente pequeno. Porém, a linha 108 filtra somente a causa. A linha 111 conserva `pendente` positivo. `app/ponto/calculador/ajustes_semanais.py:96-111`
- Reproduzi pelas funções da cópia, em memória. Cinco jornadas das 13h19 às 23h10, pausa das 17h às 18h. Cada jornada soma 531 + 70/7 = 541 minutos legais. Segunda-feira com atraso tolerado de 239,5 segundos. Carga semanal de 2.160 minutos. Sexta recusada, quinta sem decisão. `app/ponto/calculador/pontualidade.py:183`, `app/ponto/calculador/noturno.py:27`
- Excedente = 5 × 541 − 239,5/60 − 2160 = 541,008333 minutos. Sexta absorve 541 recusados. Restam 0,5 segundo noturno à espera. A semana publica esse valor sem causa. `app/ponto/calculador/ajustes_semanais.py:103-111`
- Antes, as três rubricas respondiam zero. Agora `extra_50` e `extra_50_noturna` publicam `(None,0,0.008333333,'decisao')`, gerando duas pendências. O reflexo continua zero pelo filtro anterior à divisão. Viola R-1 de x_4. `app/ponto/calculador/fechamento.py:37,93-95,113`, `app/ponto/calculador/ajustes_semanais.py:157`
- Porta de produção identificada. Batidas fracionárias, decisão por dia e carga semanal independente da grade. Incidência gravada [nao verificado]. `app/ponto/models.py:28`, `app/ponto/calculador/dia_e_pares.py:82,97`, `app/ponto/calculador/cadastro.py:54`
- O teste de 0,9 segundo cobre o reflexo e a espera diária zerada. A rubrica diária pode continuar em decisão, comportamento anterior ao conserto. `app/ponto/tests/test_o280_fechamento.py:220-229`, `app/ponto/calculador/he_diaria.py:245`

**3. Parte autorizada e parte à espera pequena**

- Na mesma reprodução, autorizando a sexta, a HE50 passa de 541 minutos respondidos para `(None,541,0.008333333,'decisao')`. O reflexo permanece respondido em 541/6 = 90,166667 minutos. A mudança de estado contraria o limite mantido por x_2 e x_4. Mesma causa do bloqueador. `app/ponto/calculador/fechamento.py:37,93`, `app/ponto/calculador/ajustes_semanais.py:157`

**4. Col218**

- Espera exata de x_5: 0,018533333 minuto = 1,112 segundo. Reflexo = 1,112/6 = 0,185333 segundo, ou 0,003088889 minuto. `app/ponto/calculador/ajustes_semanais.py:151-157`
- O mês publica as três rubricas sem valor. Esperas de `extra_50`, `extra_50_noturna` e `reflexo` respectivamente 0,018533333, 0 e 0,003088889 minuto. Estado `decisao` nas parcelas demonstradas. Subtotais conhecidos do mês inteiro [nao verificado]. `app/ponto/calculador/fechamento.py:39,43-46,60-69,95`
- Cinco pendências conforme x_5, quatro do dia 14 e uma de reflexo no dia 15. `app/ponto/calculador/fechamento.py:113`

**5. Testes e teto** [nao verificado]

- Nenhum `assert` existente alterado em x_1. A prova x_6 informa 452 testes executados com sucesso, incluindo 19 falhas esperadas. Suíte reexecutada nesta leitura [nao verificado]. [nao verificado]
- M8 derruba o teste novo por asserção. Com o filtro antigo, o reflexo de 1,1 segundo volta respondido. M9 derruba o teste existente da causa semanal, sem cobrir a nova dúvida encontrada acima. `app/ponto/tests/test_o280_fechamento.py:226`, `app/ponto/tests/test_v3_ajustes_semanais.py:219`
- Teto de x_1 cumprido. Produto 1/10, teste 25/25, zero `except` e zero `fallback` novos. `app/ponto/calculador/fechamento.py:37`, `app/ponto/tests/test_o280_fechamento.py:6-7,218-241`

Fila 9 herdada de x_3, sem revalidação nesta leitura [nao verificado].

## 02/01 15:13 · sessao f8598e2d6cfb · O280 · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED-CERTO e mutantes | onde: app/ponto/calculador/dia_e_pares.py:81

Diff entregue na cópia. Sintaxe e `git diff --check` passaram. Suíte, REDs e mutantes [nao verificado]. [nao verificado]

### R-1 a R-6

- **R-1:** competência oficial carregada em lote, preservando o recorte pedido na resposta. `app/ponto/calculador/dia_e_pares.py:81`
- **R-2:** caminho `agora=None` preservado. `app/ponto/calculador/dia_e_pares.py:82`
- **R-3:** mês fora do emprego zerado quando não há marcas. Havendo marcas, pendência de vínculo com minutos conhecidos. `app/ponto/calculador/fechamento.py:104`
- **R-4:** `extra_total` calculada em um único lugar pela `_soma`. `app/ponto/calculador/fechamento.py:127`
- **R-5:** propriedade da soma exigida em `confere`. `app/ponto/tests/test_o280_fechamento.py:60`
- **R-6:** asserções existentes preservadas. Regressões [nao verificado].

O teste de caracterização dos 240 minutos de folga e reflexos de 0 e 20 já existe na base. `app/ponto/tests/test_v3_ajustes_semanais.py:321`

### Consultas

Zero novas consultas introduzidas, pela conta estática do carregador.

- 1 de batidas, 1 de células, 1 de vínculos, 1 de últimas batidas e 1 de decisões.
- 2 comandos transacionais.
- Total ordinário de 7, com eventual consulta complementar de vínculos já prevista na autoridade existente.

`app/ponto/calculador/dia_e_pares.py:93`, `app/escala/alimentacao.py:167`. Contagem em execução [nao verificado].

### Teto

| Arquivo | Linhas que entram |
|---|---:|
| `app/ponto/calculador/dia_e_pares.py` | 29 |
| `app/ponto/calculador/fechamento.py` | 16 |
| **Produto** | **45/45** |
| `app/ponto/tests/test_o280_fechamento.py` | 45 |
| `app/ponto/tests/test_v3_ajustes_semanais.py` | 35 |
| **Testes** | **80/90** | [nao verificado]

Contagem pelo `git diff --numstat` contra a base indicada.

### RED-CERTO — seis mutantes propostos

| Local | Troca literal | Teste que deve cair | [nao verificado]
|---|---|---|
| `dia_e_pares.py:128` | `a_carga <= a <= z <= z_carga` → `ini <= a <= z <= fim` | `test_RED_folga_na_borda_da_competencia` |
| `dia_e_pares.py:132` | Substituir a atribuição condicional de `fonte` por `fonte = r` | Mesmo teste, escala errada fora do período | [nao verificado]
| `dia_e_pares.py:93` | `timestamp__lt=limite_carga` → `timestamp__lt=limite` | Mesmo teste, borda direita | [nao verificado]
| `fechamento.py:108` | `com_vinculo or fora` → `com_vinculo` | `test_RED_fora_do_emprego_nao_deve_nada` |
| `fechamento.py:115` | `_rubrica(None, conhecido=cru)` → `_rubrica(None)` | Mesmo teste, perda dos 120 minutos conhecidos | [nao verificado]
| `fechamento.py:127` | `('extra_50', 'extra_100')` → `('extra_50',)` | `test_RED_extra_total_do_mes` |

Motivos esperados do RED na base:

- Borda da competência: classificação indisponível. `app/ponto/tests/test_v3_ajustes_semanais.py:354`
- Fora do emprego: pendência indevida. `app/ponto/tests/test_o280_fechamento.py:312`
- Extra total: rubrica ausente. `app/ponto/tests/test_o280_fechamento.py:326`

Morte efetiva dos mutantes [nao verificado].

**Balanço do diff:** 0 `except` novos, 0 fallbacks novos, 0 juízes novos. `_rubrica` preservada em `app/ponto/calculador/fechamento.py:35`.

Perguntas de lei: **0**.

## 02/01 15:10 · sessao 35e5ea4775cf · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO | onde: app/ponto/calculador/fechamento.py:37

**Cura aplicada.** `_rubrica` conserva a espera acima de `1e-7`. O teste cobre o reflexo, a pendência, a parcela noturna e o limite de 0,9 segundo. `app/ponto/tests/test_o280_fechamento.py:218`

**Teto conferido**

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto | 1 | 10 |
| Teste | 25 | 25 | [nao verificado]

**Mutantes a plantar**

1. `app/ponto/calculador/fechamento.py:37` — trocar `sobra(espera,minimo=1e-7)` por `sobra(espera)`. Deve cair na asserção da linha 226.
2. `app/ponto/calculador/ajustes_semanais.py:157` — trocar `0 if not sobra(v)` por `0 if not sobra(v,minimo=1e-7)`. Deve cair na mesma asserção, no caso de 0,9 segundo.

Ambos em `test_RED_duvida_do_reflexo_segue_a_extra`. Execução dos mutantes [nao verificado].

Sintaxe e `git diff --check` aprovados. `except` novos: **0**. `fallback` novos: **0**.

Diff entregue na cópia, sem commit. Suíte e RED efetivo [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 02/01 15:09 · sessao 39a9aa1ed87a · O280 · leitura · origem=Code

RESUMO: achado 3 | proximo: escrever os RED da fatia pequena | onde: app/ponto/calculador/pontualidade.py:183

**O280 — Dossiê de leitura**

Referências abreviadas: `C/` = `app/ponto/calculador/`, `T/` = `app/ponto/tests/`, `D/` = `app/docs/`.

### 1. Pausa fora da hora

**O que há hoje**

- `_pontas` identifica corretamente as bordas externas e as bordas dos blocos partidos, mas registra também as variações internas da pausa. C/pontualidade.py:95-108.
- A tolerância usa todas essas variações. Uma pausa deslocada pode, portanto, fazer cobrar pontas dentro dos 5 minutos. C/pontualidade.py:180-186.
- O caso informado é col28, 08/11/2026, comp 11. A medida abrange 900 dias, com até 2.559 minutos envolvidos. Cadastro e horários exatos desse caso [nao verificado].

**Quem lê e quem escreve**

| Campo | Escritor | Leitores |
|---|---|---|
| `variacoes`, `tolerada` | C/pontualidade.py:95-108,183,205 | C/noturno.py:92-97, C/he_diaria.py:133-138,191,219, C/lavratura_dia.py:94-97 |
| `atraso`, `antecipada`, `cobertura` | C/pontualidade.py:184-205 | C/lavratura_dia.py:65,82-101 |
| Rubricas lavradas | C/lavratura_dia.py:108-114 | C/fechamento.py:27-28,59-75,115 |

O noturno usa a tolerância para valorar a volta da pausa. A HE usa-a para classificar e perdoar excedentes. A semana consome esses trechos classificados. C/noturno.py:48-55,97, C/he_diaria.py:133-138,219-220, C/ajustes_semanais.py:26-40.

**Cura menor**

- Em `_pontas`, separar as variações das pontas já identificadas pelo predicado da linha 101. Aplicar os mesmos limites cadastrados por marcação e por dia somente a esse conjunto para descontar pontualidade. C/pontualidade.py:95-108,181-186.
- Acrescentar à resposta a variação tolerada das pontas. Conservar `tolerada` e `variacoes` originais para noturno e HE. A lavratura consome a nova resposta para fechar o saldo tolerado quando a tolerância antiga falhar. C/pontualidade.py:18,205, C/lavratura_dia.py:92-105.
- Estimativa de 20 linhas de programa e 42 de teste [nao verificado]. [nao verificado]

**Casos pela regra**

Cadastro CLT, tolerância 5/10, dia de trabalho, HE autorizada. Noturno com prorrogação e hora reduzida. Exemplos sintéticos para a bateria, com contas pela régua de C/noturno.py:23-45 e C/he_diaria.py:213-220. Execução [nao verificado].

| Cadastro e batidas | Resposta em minutos |
|---|---|
| 22–07, pausa 02–03. Batidas 22:04 / 01:20 / 02:20 / 06:57 | Previsto 480. Trabalho 196+277=473. Atraso 0, antecipada 0, tolerado 7. Noturno 473 relógio, 540,57 legais. HE 0. |
| Mesmo cadastro. Batidas 21:56 / 01:20 / 02:20 / 07:04 | Trabalho 488. Noturno 484 relógio, 553,14 legais. HE50 8, integralmente noturna. Atraso e antecipada 0. |
| Partido 08–12 e 15–19. Batidas 08:04 / 11:57 / 15:00 / 18:57 | Previsto 480, trabalho 470. Soma das quatro variações 10. Atraso e antecipada 0, tolerado 10. |
| Partido, cadastro 07–19, pausas 09:15–10:40 e 14:15–17:15. Batidas 07:02 / 09:30 / 10:55 / 14:13 / 17:18 / 18:57 | Previsto 455, trabalho 148+198+99=445. Pontas somam 10. Atraso e antecipada 0, tolerado 10. |

Nos quatro casos, falta, abono e intrajornada indenizada valem zero. Nas variantes diurnas, noturno e HE valem zero. D/LEIS.md:79-80,113, C/intrajornada.py:48-59.

**Controle que precisa passar:** 22–07, pausa 02–03, batidas 22:00 / 02:00 / 03:05 / 07:00. Realizado 475, trabalho valorado 480, noturno 480 relógio e 548,57 legais, HE zero. A volta valorada continua pela regra atual. C/noturno.py:48-55,97.

### 2. Segunda pausa

**O que há hoje**

- O cadastro novo já conhece as duas pausas e calcula o declarado completo. C/cadastro.py:73-82, app/ponto/juiz_batida.py:154-161.
- A presença de qualquer pausa batida impede a verificação da pausa ausente em `pausa_janela`. C/pausa_janela.py:80-97.
- A intrajornada só pergunta pela ausência quando todas as fontes são `sem pausa julgada`. Uma pausa batida esconde a outra e pode fazer indenizar indevidamente em escala desmarcada. C/intrajornada.py:48-60.

**Quem lê e quem escreve**

- `PausaJanela.pausas`, `fonte`, `abaixo_piso` e `pendencias` nascem em C/pausa_janela.py:101-133,142-154. Leitores em C/pontualidade.py:134-145,193, C/intrajornada.py:25-27,52-56,81, C/noturno.py:72-82,92, C/he_diaria.py:122,169,176 e C/lavratura_dia.py:42.
- `Intrajornada.indenizado`, `devolucao` e `causa` são compostos em C/intrajornada.py:48-59,86-102. Leitores em C/noturno.py:77,105,116,125-134, C/he_diaria.py:139,178-180,213-226 e C/lavratura_dia.py:107-114.
- O leitor de primeira pausa permanece intocado. C/cadastro.py:77-82 já contorna essa limitação. App/escala/utils.py:2395-2426, app/ponto/motor_calculo_v2.py:1580-1585.

**Cura menor**

Em `_parcela`, contar as pausas efetivamente julgadas, incluindo os pares curtos e os vãos da mesma jornada já reconhecidos. Se faltar uma das duas cadastradas e a escala estiver desmarcada, registrar a dúvida e deixar indenização e devolução indeterminadas. O noturno propaga essa causa. A escala marcada segue pela conta existente de suprimido, com a exceção SDF preservada. C/intrajornada.py:25-59, C/noturno.py:77-82.

Estimativa de 18 linhas de programa e 44 de teste [nao verificado]. [nao verificado]

**Casos pela regra**

O desenho de col221 está registrado em T/../.. e, concretamente, em `app/escala/tests/test_previsto_desconta_as_duas_pausas.py:42-66`. Cadastro 07–19, pausas 09:15–10:40 e 14:15–15:40. Previsto 720−85−85=550. Batidas abaixo são propostas de teste [nao verificado].

| Batidas | Marca da escala | Trabalho conhecido / gozo / indenização / HE |
|---|---|---|
| 07 / 09:15 / 10:40 / 14:15 / 15:40 / 19 | Ambas | 550 / 170 / 0 / 0 |
| 07 / 09:15 / 10:40 / 19 | Marcada | 635 / 85 / 85 / 0 |
| 07 / 14:15 / 15:40 / 19 | Marcada | 635 / 85 / 85 / 0 |
| Cada uma das duas variantes anteriores | Desmarcada | 635 / 85 / dúvida / dúvida |
| 07 / 09:15 / 10:40 / 14:15 / 15:25 / 19 | Ambas | 565 / 155 / 15 / 0 |
| Segunda pausa de 75 min, HE autorizada | Ambas | 560 / 160 / 0 / 10 |

Contas: devido 170, suprimido igual ao devido menos gozado. Até 10 minutos suprimidos, indenização zero. Acima disso, indenização integral do suprimido. D/LEIS.md:79-81, C/intrajornada.py:48-60,94-99.

Casos diurnos, sem falta, abono, atraso ou antecipada. Na pausa ausente desmarcada, realizado e trabalho conhecido são 635, e o trabalho definitivo e o adicional permanecem em dúvida. C/noturno.py:94-96, C/lavratura_dia.py:53-59,82-88,109-113.

Controle de pausa única: 07–19, pausa 09:15–10:40 batida integralmente. Previsto e trabalho 635, indenização e HE zero. App/escala/tests/test_previsto_desconta_as_duas_pausas.py:51-53,68-76.

### 3. Justificativa aprovada com turno aberto

**O que há hoje**

- A fatia 10 reconhece a aprovação, mas calcula `saldo` somente quando conhece o trabalho definitivo. Com turno aberto, `trabalho=None`, logo o abono também fica indeterminado. C/pontualidade.py:55-57,137-152, C/lavratura_dia.py:56-62,87.
- O teste B09 aberto confirma esse comportamento escrito. T/test_v3_lavratura_dia.py:71.

**Quem lê e quem escreve**

- `justificadas` nasce em C/pontualidade.py:55,67 e é lido em C/lavratura_dia.py:62.
- `abono` nasce em C/lavratura_dia.py:87, participa do saldo em :92-105 e é publicado em :109. Fechamento lê em C/fechamento.py:27,59,72,115. O descanso lê `falta_descoberta` em C/ajustes_semanais.py:136-146.

**Cura menor**

Somente na conta do abono, para justificativa aprovada com turno aberto e previsto conhecido, usar o trabalho confirmado dos pares, já disponível em `p.trabalho`. Abono = máximo entre zero e previsto menos trabalho conhecido. Preservar as demais dúvidas e a guarda de conflito. C/lavratura_dia.py:75-87,109, D/CORTES.md:922.

Estimativa de 7 linhas de programa e 28 de teste [nao verificado]. [nao verificado]

**Casos pela regra**

A cópia contém o cenário de col789, 11/10/2026, comp 10, cadastro 10:00–18:20, pausa 14:00–15:00, entrada 11:00:49, sem saída. T/test_v3_justificativa_ate_previsto.py:60-80.

| Decisão | Previsto | Trabalho conhecido | Abono | Atraso / antecipada |
|---|---:|---:|---:|---|
| Aprovada | 440 | 0 | 440−0=440 | 0 / 0 |
| Pendente | 440 | 0 | 0 | dúvida / dúvida |
| Rejeitada | 440 | 0 | 0 | dúvida / dúvida |
| Aprovada, variante com 240 min já fechados | 440 | 240 | 440−240=200 | 0 / 0 |

Nos quatro, falta zero; trabalho definitivo, noturno, HE e intrajornada continuam indeterminados pelo turno aberto. Na aprovada, falta descoberta é falsa. C/lavratura_dia.py:62,81-114, D/CORTES.md:922. Execução [nao verificado].

Controle fechado: previsto 480, batidas 08–10, justificativa aprovada. Trabalho 120, abono 360, falta, atraso e antecipada zero. T/test_v3_lavratura_dia.py:69.

### 4. Convivência com a 11b

- Folga na borda afeta a consulta de escala certa em C/dia_e_pares.py:106-119.
- Mês fora do emprego e total mensal afetam C/fechamento.py:101-117.
- As três curas propostas ficam nos produtores das rubricas. O fechamento consome essas respostas e terá de ser conferido após a 11b. C/fechamento.py:136-150. Diff efetivo da 11b [nao verificado].

### 5. Perguntas de lei — 0

- L-084 delimita quando o cadastro não descreve o turno. L-093 limita os descontos ao saldo efetivamente faltante. D/LEIS.md:113,118.
- Art. 58, §1º, conforme referência local, dá 5/10. O corte manda usar os limites do sindicato por marcação e por dia. O aval novo separa a tolerância das pontas. D/CORTES.md:4640, D/PROMPTS.md:3636. Texto integral do artigo [nao verificado].
- L-031 decide ausência, pausa curta, tolerância de dez minutos e SDF. L-097 mantém a decisão da HE. D/LEIS.md:79-81,117.
- O abono aprovado completa o previsto, contando todo trabalho conhecido. D/CORTES.md:922. Os casos acima seguem a ordem exigida pela L-110, D/LEIS.md:138.

### 6. Cabe no teto?

| Ponto | Programa | Teste | [nao verificado]
|---|---:|---:|
| Pontualidade | 20 | 42 |
| Segunda pausa | 18 | 44 |
| Justificativa | 7 | 28 |
| **Total estimado** | **45/60** | **114/120** |

Cabe no papel, com margem pequena nos testes. Estimativa e capacidade de fechar em duas voltas [nao verificado]. Se houver estouro, separar primeiro a justificativa, mantendo-a como bloqueio da troca. [nao verificado]

As curas adicionais seguem o aval x_1, item (3), até 15 linhas de programa e 40 de teste por cura, respeitado o limite de três curas por fatia. [nao verificado]

Nenhum arquivo alterado. Nenhum teste executado. [nao verificado]

## 02/01 15:07 · sessao 3a7c936d7ec7 · O280 · leitura · origem=Code

RESUMO: nada em contrario | ressalvas 8 | proximo: fechar | onde: leitura/parecer_04.md:47

**1. Extra exclusivamente semanal a 50%**

- Não trata — parecer_03.md:32, Q10/P8 — “percentual pela norma ou maior aplicável se omissa”.
- Não trata — parecer_04.md:168, C7 — “usar o maior percentual entre os efetivamente incidentes na mesma hora”.
- Não trata — dossie_v3.md:39, PA4 — “A cláusula concreta e a rubrica de 75% no Domínio estão [nao verificado]”.
- Não trata — PR000251_2026.txt:526-527, cláusula 25, p. 12. Nenhuma previsão de 100% exclusivamente semanal encontrada — “não acarretando, portanto, pagamento das horas em dobro ou horas extras a 100%”.
- Diz o mesmo — PR000573_2026.txt:384, cláusula 9, p. 10 — “Os adicionais de horas extras serão pagos nos termos da legislação em vigor.”
- Diz o mesmo — PR000687_2026_ocr.txt:442, cláusula 7 — “Os adicionais de horas extras serão pagos nos termos da legislação em vigor.”

**2. Folga trabalhada em dobro fora da base do reflexo**

- Não trata — parecer_03.md:33, Q11 — “Sem resposta específica sobre reflexos.”
- Não trata — parecer_04.md:131, C5 — “excluir sobreposição remuneratória com extras”.
- Não trata — dossie_v3.md:41, PA4 — “480 min em dobro e 0 min de HE repetida”.
- Não trata — PR000251_2026.txt:502-503, cláusula 25, p. 11 — “reflexos de horas extras no DSR”. Trata do regime SDF.
- Não trata — PR000573_2026.txt:427, cláusula 13, p. 11 — “sobre que valor as comissões e o repouso semanal remunerado foram calculados”.
- Não trata — PR000687_2026_ocr.txt:473, cláusula 10 — “sobre que valor as comissões e o repouso semanal remunerado foram calculados”.

**3. Perda do DSR somente por falta injustificada**

- Diz o mesmo quanto à falta — parecer_03.md:25, Q3/P3 — “Falta injustificada mantém limite e sinaliza DSR”. Atraso [nao verificado].
- Diz o mesmo quanto à falta — parecer_04.md:153, C6 — “registrar falta e consequência remuneratória no DSR”. Atraso [nao verificado].
- Não trata da perda por atraso — dossie_v3.md:85, PA11 — “Com falta decidida”, registra “uma semana com efeito remuneratório de DSR”.
- Não trata — PR000251_2026.txt:327-328, cláusula 15, p. 7 — “sua falta abonada pelo empregador”.
- Não trata — PR000573_2026.txt:1140, cláusula 37, p. 26 — “Serão abonadas as faltas dos empregados vestibulandos”.
- Não trata — PR000687_2026_ocr.txt:1554, cláusula 36 — “Serão abonadas as faltas dos empregados vestibulandos”.

**4. Média mensal da 12x36**

- Diz o mesmo quanto à construção — parecer_03.md:92, §6 — “não uma ordem de implementação”.
- Diz o mesmo quanto à exclusão semanal — parecer_04.md:47, C1 — “Referência/alerta, não gatilho autônomo de extra”.
- Diz o mesmo quanto à exclusão semanal — dossie_v3.md:51, PA6 — “usar a semana como alerta”.
- Diz o mesmo — PR000251_2026.txt:763-764, cláusula 38, p. 17 — “inclusive na semana em que for ultrapassado o limite de 44 horas semanais, à face da compensação”.
- Diz o mesmo — PR000573_2026.txt:1588-1589, cláusula 64, p. 36 — “não ensejará adicional de hora extra, inclusive para aquelas semanas que ultrapassarem as 44 (quarenta e quatro) horas semanais”.
- Diz o mesmo — PR000687_2026_ocr.txt:1573, cláusula 38 — “não ensejará adicional de hora extra, inclusive para aquelas semanas que ultrapassarem as 44 (quarenta e quatro) horas semanais”.

**Ressalvas**

- (1) PR000251_2026.txt:1049-1052, cláusula 54, p. 23 — “Havendo dúvidas, a decisão a ser adotada será a que for mais benéfica ao trabalhador.” Sem percentual específico.
- (1) PR000573_2026.txt:1076-1080, p. 25, e PR000687_2026_ocr.txt:1457-1460, cláusulas 30 — “uma hora de trabalho por duas horas de descanso”. Compensação em banco de horas.
- (1) dossie_v3.md:39, PA4 — “Resultado 60 min de HE a 75%”. Exemplo sintético com instrumento específico [nao verificado].
- (4) parecer_03.md:90, §6 — “15h de excedente mensal na fase de 42h”. Exemplo posteriormente corrigido pelo parecer_04.md:95, C3.
- (4) parecer_04.md:48, C1 — “Critério remuneratório, deduzindo extras já classificadas”. Orientação geral para regime especial, com implementação sob decisão da equipe (parecer_04.md:225-227).
- (4) parecer_04.md:77, C2 — “divergência que requer confirmação pontual do advogado”. Trata do piso condicionado em vínculo parcial.
- (4) dossie_v3.md:5,7,15,61, PA1/PA7 — “A construção fica condicionada ao pouso de PAR+INTERVALO”. Aplicabilidade aos vínculos reais [nao verificado]. [nao verificado]
- (4) dossie_v3.md:77-79, PA10 — “Aberto — liquidação após o corte”. Homologação [nao verificado].

## 02/01 15:07 · sessao 368bf407b2f0 · O280 · leitura · origem=Code

RESUMO: achado 10 casos para a bateria da 12 | proximo: fechar o contrato da 11b e escrever os casos | onde: app/ponto/calculador/fechamento.py:101

**O280 — Dossiê da fatia 12**

Referências abreviadas: C = `app/ponto/calculador/`, S = `app/ponto/services/`, T = `app/ponto/tests/`, B = `app/ponto/tests/test_o280_bateria_da_lei.py`, D = `app/ponto/management/commands/diff_calculador.py`, L = `app/docs/LEIS.md`.

## 1. 12a — A medida

**O que falta**

- A porta `fechar_mes_v3` já entrega mensal, dias, ajustes, pendências, dias lavrados, semanas e descansos. A rota nova do comparador ainda imprime dias lavrados e semanas, sem comparar o mensal. C/fechamento.py:22-33,101-150; D:65-78.
- A rota antiga exclui rubricas indeterminadas, pessoas sem mensal gravado e diferenças de até 0,02 h, equivalentes a 1,2 minuto. D:99-112,123-136,574-644.
- Acrescentar modo de impacto à rota independente. Usar `universo_da_competencia`, incluir ausência de mensal gravado e consultar a situação de cada competência pelo juiz existente. S/fechamento.py:511-573,1909-1968.
- Medir 11/2026, 12/2026 e 01/2027 no mesmo instante, pelas janelas das empresas. A situação efetiva dessas competências está [nao verificado]. C/fechamento.py:120-128; app/ponto/janelas.py:23-75; anexo x_1, V3-FECHA-O-MES (6).

**Campos da medida proposta**

| Grupo | Rubricas e unidade | Fonte |
|---|---|---|
| Trabalho | Trabalhado, noturno, folga trabalhada | C/fechamento.py:27-33 |
| Extras | HE50, HE100, respectivas noturnas, HE100 feriado, total HE50+HE100 | C/fechamento.py:29-33; S/fechamento.py:1247-1257 |
| Descontos | Atraso, saída antecipada, falta | C/fechamento.py:27-28 |
| Outros pagamentos | Intra indenizada, reflexo, descanso do horista | C/fechamento.py:27-33,97-99 |
| Grade | Previsto, realizado, abono | C/fechamento.py:27 |
| Sem resposta | Banco de horas e média mensal quando aplicável | C/fechamento.py:115-116 |

- Uma linha por competência, empresa, colNN, rubrica, valor gravado, valor candidato, diferença, conhecido, espera, estado e motivo. Mostrar minutos e HH:MM, mantendo precisão integral na soma. D:598,711-715; C/fechamento.py:35-47.
- Contar pessoas distintas, aumentos, reduções, total líquido, valores ausentes, dúvidas e consultas indisponíveis. Publicar também dias de falta e ajustes. C/fechamento.py:104-117; D:613-661.
- Aproveitar `InsumosDoDono.dono` e `dono_da_divergencia`. Cadastro e batida seguem para o DP. Estrutura exige conferência pela regra para identificar qual motor erra. app/ponto/management/commands/e6_oraculo.py:54-116,195-213; L:124,138.
- O mensal gravado tem campos limitados a duas casas decimais em horas. A medida precisa distinguir essa precisão da diferença real nas parcelas. app/ponto/models.py:439-454; S/dia_pago.py:33-46.

### Família do menos de um segundo

- A conta única está em `sobra`. Ela elimina diferenças inferiores a um segundo. A lavratura já conserva partes pequenas quando, somadas, alcançam um segundo. C/pontualidade.py:73; C/lavratura_dia.py:98-101.
- Reconhecer a família pela origem demonstrada da diferença em aplicação dessa conta, com as mesmas batidas, cadastro e decisões. A magnitude isolada é insuficiente. O texto integral do aval original V3-MENOS-DE-UM-SEGUNDO, item (2), está [nao verificado].
- A medida precisa conservar a parcela antes da supressão e a resposta correspondente após a aplicação da regra. Os totais mensais sozinhos não conservam todas essas informações. C/fechamento.py:35-47,114-117.
- Somar `abs(diferença em minutos)` por ocorrência identificada, na chave empresa, colNN, competência e rubrica. Evitar dupla contagem da mesma parcela em `valor` e `conhecido`. Marcar total ≥ 1 minuto e qualquer alteração do estado do dia. Anexo x_1, MOTOR-NOVO-NAO-PARA (2).
- Exemplo fornecido, col218: 1,1 s de extra pendente gera 1,1/6 = 0,1833 s de reflexo pendente. Nesta árvore, `_rubrica` pode publicar o reflexo como respondido por seu tamanho. A correção pertence à 11a. C/ajustes_semanais.py:157; C/fechamento.py:35-40,96.
- Provar o acumulador com sinais opostos, 59,9 segundos, 60 segundos, pessoas e rubricas distintas e alteração de estado com diferença inferior a um segundo. Proposta de teste [nao verificado]. [nao verificado]

## 2. 12b — Os seis papéis

Todos recebem a mesma fotografia mensal, com parâmetro opcional preenchido em teste. A 11b precisa fornecer os estados, a procedência e o recorte exigido pelos leitores. C/fechamento.py:22-33,101-117.

| Papel | Onde recebe o dinheiro hoje | Menor entrada proposta |
|---|---|---|
| Espelho | S/espelho.py:477-483,826-880,1398-1406 | Passar mês candidato a `montar_dias` e `folha_manda`. |
| TXT | app/folha/export.py:860-929 | Já aceita `fechamentos`, `faltas_por_colaborador` e `itens`. |
| Rescisão | app/folha/services/rescisao_txt.py:145-209 | Receber dias, faltas, ajuste e decisão de HE do candidato. |
| Calendário | app/colaboradores/services/calendario.py:552,834-865,919-960 | Receber linhas diárias, estado e abertos candidatos. |
| Cartão | app/relatorios/cartao_pela_celula.py:59-152,330-412 | Receber mensal e soma do recorte no mesmo mapeamento. |
| PDF | app/relatorios/pdf_espelho.py:235-248,289-295,538-562,615-631 | Propagar parâmetro ao espelho e aos totais do cartão. |

**Cuidados obrigatórios**

- TXT: a entrada existente resolve a montagem, mas a retenção ainda consulta célula e HE pendente do caminho atual. Alimentar o juiz existente com as pendências candidatas antes das operações numéricas. app/folha/export.py:955-1000,1171-1261,1422-1459.
- Rescisão: preservar recorte até ontem ou desligamento, e excluir ajuste mensal na soma parcial. A função `_he_de_fora` também precisa receber o candidato. app/folha/services/rescisao_txt.py:47-100,145-189; S/dia_pago.py:836-915.
- Os leitores têm conversões que absorvem valores desconhecidos como zero. A adaptação precisa preservar o rótulo de dúvida e a parcela conhecida. S/dia_pago.py:988-1010; app/relatorios/cartao_pela_celula.py:89-119; app/relatorios/pdf_espelho.py:629-631.
- Comparar TXT mensal e rescisão byte a byte, os outros quatro campo a campo, com mesmo instante e recorte. Repetir os casos da 11, inclusive 8069, falta datada, HE noturna, dobra, isento e retenção individual. app/folha/export.py:475-538,866-929; T/test_o280_fechamento.py:69-125; anexo x_1(5).

## 3. Os dez casos pela regra, antes do código

Valores em minutos. T = trabalho; P = previsto; I = intra indenizada; N = noturno; FT = folga trabalhada. As decisões, convenções e rubricas sem lastro suficiente ficam [nao verificado].

**1. Col37 — 14/11/2026, comp 11**

- Regra: início previsto 19h, entrada ausente, S 02h, E 03h, S 07h01. T confirmado = 241. N confirmado de relógio = 120 até 05h, ou 241 com prorrogação. Dia em dúvida, sem falta automática, retido no TXT. Cadastro completo e demais parcelas [nao verificado]. Anexo x_3; L:83,85,122.
- Novo: pode emitir `saida orfa`, `aberto` ou `marca sem par`. Esta última exige AVISO conforme o pedido. Preserva o par fechado se atribuído à jornada correta. C/dia_e_pares.py:45-73; app/ponto/turnos.py:1431-1437,1556-1559.
- Teste literal [nao verificado]. Há prova genérica de par confirmado e dia aberto. T/test_o280_fechamento.py:121-133.

**2. Col109 — 05/10/2026, comp 10**

- Regra: início previsto 10h, E 22h, S 22h10. T confirmado = 10; N de relógio = 10. Entrada faltante exige dúvida e retenção. Final de escala, outras rubricas e decisão [nao verificado]. Anexo x_3; L:83,122.
- Novo: pode fechar o único par e escapar das duas dúvidas exigidas. A pontualidade depende do cadastro e da ata. C/dia_e_pares.py:45-73; C/pontualidade.py:133-149. Teste literal [nao verificado].

**3. Col349 — 07/10/2026, comp 10**

- Regra: 6x1, 07h–15h20, pausa 13h–14h, P=440. E 07h02, S 12h59, E 13h53, sem saída. Veredito justificado. T=357 rotulados; falta, atraso e antecipada=0; saldo=83. Abono integral e demais parcelas [nao verificado]. T/test_bob_dia_pago_se_contradiz.py:19-21,61-65,131-141; L:122.
- Novo: T conhecido=357, valor integral indeterminado, saldo=83 se não houver abono. C/fechamento.py:71-75,108-114. Teste semelhante T/test_o280_fechamento.py:121-125.

**4. Col577 — 15/10/2026, comp 10**

- Regra: mesmo cadastro, E 12h34, S 17h01, E 18h, E 20h51 (saída pela posição). T=267+171=438; P=440; atraso, antecipada, falta, N, HE e I=0. Pausa gozada=59, supressão de 1 tolerada. Cadastro x realidade. T/test_bob_dia_pago_se_contradiz.py:22-23,157-165; L:80,118,158.
- Novo: se julgar ambos os pares no mesmo dia, conserva 438 sem corte. Descontos, intra e HE podem ficar indeterminados pela divergência de cadastro. C/pausa_janela.py:60-73,109-120; C/noturno.py:108-121; C/pontualidade.py:133-149.

**5. Variante noturna do corte**

- Regra: 12x36, 19h–07h, pausa 01h–02h, P=660. E 22h30, S 04h30, E 05h30, E 10h30. T=360+300=660, I, HE e descontos=0. N relógio=360 sem prorrogação ou 660 com prorrogação. Se reduzida, multiplicar por 8/7. T/test_bob_dia_pago_se_contradiz.py:24-26,169-187; L:85-86,118,158.
- Novo: saída posicional depende da pausa reconhecida e da ligação à jornada. O teste antigo registra a divisão indevida do dia. Reprodução integral pela porta nova [nao verificado]. app/ponto/turnos.py:1003-1027,1563-1594.

**6. Col627 — 18/12/2026, comp 12**

- Regra: folga após plantão 12x36 de 18h56–06h56. E 07h06, S 13h03, E 14h03, S 19h, autorizada. FT=357+297=654; P, HE comuns, descontos e reflexo=0. app/docs/RELATO.md:7; anexo x_3; T/test_o280_fechamento.py:153-159.
- Novo: paga FT=654 se o juiz separar a nova jornada. Sem prova da nova entrada, o vão de 10 minutos pode manter a jornada da véspera. app/ponto/turnos.py:393-405,1331-1349; C/he_diaria.py:160-193. Teste literal [nao verificado].

**7. F2b — Jornada de 4h a 6h**

- Caso proposto: CLT, 6x1, E 21h, S 03h, jornada bruta 360, decisão autorizada. Cadastro 60 marcado: T=360, gozo=0, I=60. Cadastro zero marcado: I=15. Cadastro 60 desmarcado e pausa declarada confirmada: T=300, I=0. N=300×8/7=342,857; HE e descontos=0. L:79-82; app/docs/PROMPTS.md:1221,3652.
- Novo: já lê o cadastro e calcula o maior entre cadastro e piso. Testes das parcelas existem. C/intrajornada.py:30-60; T/test_v3_intrajornada_julgada.py:76-88. Pino antigo da releitura B:3764-3789.

**8. F7e — Descanso gozado**

- Regra: 5x2, 08h–17h, pausa 12h–13h, P=480. E 08h, S 15h30, E 16h, S 19h. Autorizado. T=450+180=630; gozo=30; I=60−30=30; HE50=630−480−30=120. Demais HE, N, FT e descontos=0. B:3936-3987; L:79-82.
- Novo: reconhece gozo e suprime apenas o restante. Sem decisão, 120 ficam à espera. Prova parcial existente, em outra grade. C/intrajornada.py:26-29; C/he_diaria.py:212-244; T/test_v3_he_diaria_dos_julgados.py:133-139.

**9. I28 — Minuto fora do marco**

- Regra: 12x36, 19h–07h, P=720, E 18h51, S 07h04, E 07h32, S 07h43, sem decisão. Pares=733+11=744; base=720, pontas=24; HE50 paga=0. Com pausa e cadastro confirmados, espera=24. B:5457-5478,6754; L:117.
- Novo: há recorte pela jornada; publicação da espera depende da devolução da pausa. Outras rubricas integrais [nao verificado]. C/pausa_janela.py:109-120; C/he_diaria.py:210-244.

**10. B27 — Ordem das batidas**

- Regra: 5x2, 08h–17h, pausa 12h–13h, P=480. Marcas 08h, 12h, 13h, 18h. Nas 24 permutações: T=240+300=540, gozo=60, I=0. Autorizada, HE50=60; sem decisão, espera=60. Demais HE e descontos=0. B:5558-5585; CLAUDE.md:39-45.
- Novo ordena e deduplica as batidas. Existem teste de inversão e propriedade mensal; falta prova das 24 ordens na porta independente. C/dia_e_pares.py:22-27; B:6659-6660; T/test_o280_fechamento.py:217-222.

Os outros nove pinos exercitam o motor velho: F2b, F10h (dois), F7g, F7c, A6, C6c, FN2 e FD6. Destino 13. B:1420,1748,1762,1997,2169,2373,3422,6432,6461.

## 4. Leitores e escritores dos arquivos previstos

| Arquivo | Chamadores e escritores relevantes |
|---|---|
| D | `handle`:80; testes T/test_v3_lavratura_dia.py:38 e T/test_s5b_porta_unica.py:59-72; escrita opcional de CSV D:711-715. |
| S/espelho.py | app/ponto/views.py:166, app/api/views.py:1325; monta resposta em memória S/espelho.py:1399-1429. |
| app/folha/export.py | app/folha/views.py:314; escritor da entrega app/folha/views.py:343-367. |
| app/folha/services/rescisao_txt.py | app/folha/services/rescisao_veredito.py:213; escritor app/folha/services/rescisao_emissao.py:98-110. |
| app/colaboradores/services/calendario.py | app/colaboradores/views.py:2269; contexto em memória no calendário:1130-1147. |
| app/relatorios/cartao_pela_celula.py | S/espelho.py:1398-1406; modifica resumo em memória no cartão:396-412. |
| app/relatorios/pdf_espelho.py | app/relatorios/services.py:72,110; registro auditável em app/relatorios/pdf_base.py:92-100,164. |

Os escritores do dinheiro atual continuam em S/fechamento.py:1211-1217,1404-1424 e S/dia_pago.py:380-383. A 12 deve exercitar os leitores com objetos em memória.

## 5. Perguntas de lei — zero

L-033 e L-088 distinguem pausa faltante de entrada/saída faltante. L-084 e L-115 resolvem o corte e a saída posicional. L-031 responde a supressão. L-097 responde os minutos sem autorização. L:79-83,117-122,158.

Os 60 de fábrica estão respondidos em app/docs/PROMPTS.md:1221,3652 e no aval QUATRO-LETRAS. As cinco respostas posteriores do aval JURIDICO-JA-RESPONDIDO dispensam novas perguntas. Pareceres externos [nao verificado].

## 6. Cabe nos tetos?

- **12a, 85/55:** orçamento proposto de 25 linhas para universo e mapeamento, 35 para comparação e donos, 25 para acumulador; 55 de testes. Cabe condicionado à disponibilidade das parcelas anteriores à supressão. Estimativa [nao verificado]. [nao verificado]
- **12b, 75:** espelho 16, cartão 12, calendário 8, PDF 6, export 12, rescisão 21. Cabe condicionado à fotografia completa da 11b. Estimativa [nao verificado].
- **Testes 150+20:** 105 para papéis, casos e propriedades, 45 para rescisão, 20 para as duas entradas escondidas. A suficiência ainda está [nao verificado]. [nao verificado]
- Se estourar, retirar primeiro apresentação redundante da medida e testes duplicados. A procedência necessária aos papéis pertence à 11b. As curas pequenas seguem o aval MOTOR-NOVO-NAO-PARA (3). Provas obrigatórias permanecem. [nao verificado]
- Depois da candidata pronta, a medida única, a prova de conservação nas quatro competências e o AVISO consolidado. O ensaio de volta segue pendente conforme x_2 [nao verificado].

Nenhum arquivo alterado, teste executado ou banco consultado. O diretório é uma cópia sem metadados Git, portanto a identidade do hash indicado está [nao verificado]. [nao verificado]

## 02/01 15:06 · sessao 7ded822d431a · - · - · origem=Ronald (tmux)

**Quatro casos da 12, pela regra e pela leitura.** Referências B = `app/ponto/tests/test_o280_bateria_da_lei.py`, C = `app/ponto/calculador/`.

- **F2b:** 6x1, 21h–03h, CLT, autorizado, 360 min de presença. Com cadastro 60 e flag marcada, trabalho 360, gozo 0, intra 60. Desmarcada com pausa declarada confirmada, trabalho 300, gozo 60, intra 0. Cadastro zero marcado, trabalho 360, intra 15. Nas três variantes, HE zero, noturno 300 relógio/342,86 legais. B:1210,3764; C/intrajornada.py:25-60; C/noturno.py:48-61. Regra `app/docs/PROMPTS.md:1221-1222,3652`, LEIS.md:79-82. Testes parciais `app/ponto/tests/test_v3_intrajornada_julgada.py:76-88` e `test_v3_noturno_dos_julgados.py:268-273`.
- **F7e:** 5x2 08–17, pausa 12–13, previsto 480, E08 S15:30 E16 S19. Trabalho 450+180=630; gozo 30, intra 60−30=30, HE50 autorizada 630−480−30=120. Sem decisão, 120 à espera. Novo agrega o descanso pela identidade da jornada, em `app/ponto/turnos.py:393-404`, C/intrajornada.py:26-29 e C/he_diaria.py:212-223. B:3936-3987. Teste parcial `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:133-139`, com outro previsto.
- **I28:** 12x36 19–07, janela HE ativa piso 0/teto 60, previsto 720, E18:51 S07:04 E07:32 S07:43. Trabalho 733+11=744, base 720, 24 fora do marco. Sem decisão, HE50 conhecida zero e 24 à espera quando a devolução estiver definida. Na CLT 12x36, noturno 420 relógio/480 legais, conforme LEIS.md:85,117. Se confirmado como mesma jornada, gozo 28, intra 32, devolução zero. B:5315-5351,5457-5478. Novo recorta a base pelo dia da jornada C/pausa_janela.py:109-120, C/he_diaria.py:210-244. Geometria e base testadas B:6754. Prova integral da rubrica mensal [nao verificado].
- **B27:** 5x2 08–17, pausa 12–13, previsto 480. E08 S12 E13 S18: 240+300=540, gozo 60, intra 0, HE50 autorizada 60. Sem decisão, 60 à espera. Todas 24 permutações devem ter mesma resposta. B:5482-5504,5558-5585. Novo ordena por instante/PK em C/dia_e_pares.py:22-27. Existe inversão/deduplicação B:6659-6660 e teste mensal `app/ponto/tests/test_o280_fechamento.py:217-222`. Prova das 24 ordens pela porta mensal [nao verificado].

Os quatro pinos originais usam releitura do v2 e cadastro sem regime explícito. A porta independente acusa cadastro indeterminado nessas condições. B:1182-1183,3704-3719,4924-4946; `app/colaboradores/models.py:152-160`; `app/core/regua_cct.py:424-436`; C/cadastro.py:65-66. Os resultados numéricos acima pressupõem cadastro válido e as decisões especificadas.

**Nove pinos do velho:** F2b B:1420, F10h intervalo B:1748, F10h prorrogação B:1762, F7g B:1997, F7c B:2169, A6 B:2373, C6c B:3422, FN2 B:6432, FD6 B:6461. Chamam `rodar`, que usa o v2 B:1307-1314,145-176. A6 deve atualizar o gabarito para 1.020 min fechados com aviso, já escrito na porta independente B:6576 e `app/docs/CORTES.md:1042`.

**Perguntas de lei novas, zero.** F2b já respondido pelo aval x_1 e PROMPTS.md:1221-1222,3652; F7e pelo vão de seis horas CORTES.md:3640 e LEIS.md:79-82; I28 pela L-097, LEIS.md:117; B27 pela propriedade fixa CLAUDE.md:39-45 e B:5559-5585. A prorrogação do F7g/F10h está respondida em PROMPTS.md:1937. Nenhum teste executado. Nenhum arquivo alterado. [nao verificado]

## 02/01 15:06 · sessao 49acd12f8d52 · AEJ-GERADOR · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: devolver ao construtor | onde: app/ponto/livro_marcacao.py:41

## Bloqueios

**B1 — N-5 e N-9. A data vazia não protege a batida contra espera no banco.**

A consulta nova à empresa acontece antes da inserção do toque, sem aplicar `statement_timeout` nem `lock_timeout`. Se a tabela estiver sob trava exclusiva, o toque fica esperando antes de ser gravado. A espera fiscal de 20 ms não limita essa consulta. `app/ponto/livro_marcacao.py:40-47`, `app/ponto/services/livro_fiscal.py:30-37`

As três portas descontam a duração devolvida:

- API core — `app/api/views_core.py:401,508`.
- API alternativa — `app/api/views.py:424,531`.
- Navegador — `app/ponto/views.py:274`, `app/ponto/services/triagem_batida.py:128,645`.

Esse desconto preserva a referência da hora da batida, mas existem decisões anteriores que consultam o relógio corrente. Uma espera adicional pode atravessar o início ou fim de uma ordem de substituição e alterar os motivos de disputa devolvidos pelas APIs. `app/chamados/detector_anomalias.py:73-93`, `app/api/views_core.py:821`, `app/api/views.py:839`

Se a consulta efetivamente levantar uma exceção e o rollback funcionar, existe recuperação da inserção original. O RED exercita uma divisão por zero, sem testar uma consulta bloqueada. `app/ponto/livro_marcacao.py:48-53`, `app/ponto/tests/test_livro_fiscal_portas.py:90-101`

**B2 — N-5. Os 20 ms não são um limite para a operação fiscal inteira.**

O tempo restante vira limite individual de cada comando SQL. A leitura do último número, a inserção e o commit podem acumular espera. O último controle do relógio acontece antes da saída do `atomic`, deixando o commit fora da conferência do prazo. `app/ponto/services/livro_fiscal.py:73-76,99-140`

Em transação aninhada, a trava consultiva adquirida com sucesso permanece até o encerramento da transação externa. Outros toques do mesmo CNPJ podem esgotar o prazo enquanto essa transação continua. `app/ponto/services/livro_fiscal.py:79-85,123-145`

A prova de concorrência fornecida usa prazo ampliado para dois segundos no cenário principal. Ela não demonstra o comportamento com o prazo real. `app/ponto/tests/test_livro_fiscal.py:37`, `app/ponto/tests/test_livro_concorrencia.py:42`

**B3 — A migration 0068 pode interromper acesso ao cadastro vivo durante a subida.**

`AddField` sobre `Empresa` exige trava exclusiva da tabela, mesmo acrescentando uma coluna anulável sem valor inicial. Não há limite local para aquisição dessa trava, nem na ida nem na volta. A migration imediatamente anterior já emprega essa proteção. `app/colaboradores/migrations/0068_marco_zero_fiscal.py:6-11`, `app/colaboradores/migrations/0067_uniformes_pessoa.py:7,14`

Uma transação longa pode fazer a migration esperar e enfileirar novas consultas à empresa. A duração e a ocorrência em produção estão [nao verificado].

## Fila

1. **CNPJ inválido.** A validação fiscal verifica comprimento e caracteres ASCII, aceitando inclusive 14 zeros. O contrato precisa esclarecer se N-5 também exige conferir os dígitos verificadores do CNPJ. `app/ponto/services/livro_fiscal.py:52-56`, `app/core/identifiers.py:46-62`

2. **Máscara diante de histórico inconsistente.** Registro fiscal sem toque aborta toda a transação da máscara. Toque sem colaborador cadastrado é tratado pelo identificador histórico. Identificadores separados por 100 milhões produzem o mesmo CPF falso e podem colidir na restrição de unicidade do cadastro. `bin/sombra_mascara.py:42-70,87-89`, `app/colaboradores/models.py:323`

3. **Código fiscal na sombra.** Trocar o CPF deixa o código calculado com o CPF original. Uma futura conferência da cadeia sobre registros fiscais mascarados encontrará divergência. O selo também confere somente os nove primeiros dígitos do CPF falso quando o colaborador foi excluído. `bin/sombra_mascara.py:65-69`, `bin/sombra_selo_pessoal.py:31-33`, `app/ponto/services/hash_afd.py:16-21`

4. **Mensagem das duas peças.** A previsão de que o gerador AFD lerá a tabela na parte 3 diverge da ordem definida pelo aval fornecido, que coloca o AFD depois da parte 3. [nao verificado]

## Demais pontos investigados

| Ponto | Resultado |
|---|---|
| Número repetido ou pulado | Não encontrei caminho de duplicação ou consumo de NSR após rollback confirmado. A confirmação do commit perdida por desconexão não foi exercitada. `app/ponto/services/livro_fiscal.py:99-145`, `app/ponto/tests/test_livro_fiscal.py:98-112` |
| Vazamento dos timeouts | No encerramento normal da transação, os limites locais expiram. No aninhado bem-sucedido são restaurados explicitamente. No erro, o rollback do savepoint restaura os valores anteriores. `app/ponto/services/livro_fiscal.py:73-76,121-145` |
| Exceção original | As novas exceções são levantadas fora dos respectivos `except`, eliminando o encadeamento original no fluxo examinado. Os registros SQL do servidor de banco estão [nao verificado]. `app/ponto/services/livro_fiscal.py:30-37,147-159`, `app/core/observ.py:74-92` |
| Migration 0085 | Atua sobre tabela nova, sem chave estrangeira para o livro. A reversão remove os gatilhos e a função antes de remover a tabela. `app/ponto/migrations/0085_registro_fiscal.py:14-55` |
| Teste de migration alterado | A restauração para a última migration de colaboradores evita deixar o esquema sem o campo novo. `app/colaboradores/tests/test_uniformes_pessoa.py:283` |
| Sombra vazia ou sem tabela | A ausência está protegida por `to_regclass`. A tabela vazia produz uma lista vazia de identificadores. `bin/sombra_mascara.py:54-70`, `bin/sombra_selo_pessoal.py:25-36` |
| Compatibilidade das duas peças | A divisão descrita é compatível com os imports: o consumidor fiscal entra depois dos modelos. A composição individual dos commits e os módulos efetivamente carregados nos processos vivos estão [nao verificado]. `app/ponto/livro_marcacao.py:22`, `app/ponto/services/livro_fiscal.py:16-20`, `bin/deploy.sh:295-305` |

## Contrato e teto

Decisões comprometidas pelos bloqueios: **N-5 e N-9**. A ressalva da transação aninhada também alcança N-4. `app/ponto/livro_marcacao.py:40-53`, `app/ponto/services/livro_fiscal.py:121-145`

Pelo numstat fornecido em x_4, produto **297/350** e teste **458/460**. Contagem independente dos commits [nao verificado]. [nao verificado]

As frases da segunda mensagem sobre o limite de 20 ms e a preservação incondicional da batida precisam de correção juntamente com B1 e B2. `app/ponto/livro_marcacao.py:40-56`, `app/ponto/services/livro_fiscal.py:121-145`

**Não aprovo a subida neste estado.** B1 atinge diretamente o caminho que entrará em produção com o marco vazio. `app/ponto/livro_marcacao.py:41`

## 02/01 15:05 · sessao 94abfa1eeabd · - · - · origem=Ronald (tmux)

**12b — seis leitores e portas propostas**

- Espelho lê DiaPago em `app/ponto/services/espelho.py:477-483`, publica rubricas em :826-880 e chama `folha_manda` em :1398-1406. Injetar a fotografia candidata em ambas as chamadas.
- Cartão lê mensal por `app/relatorios/cartao_pela_celula.py:59-75`, converte rubricas em :77-121 e usa a lavratura diária em :123-152. Injetar mensal e recorte no mesmo mapeamento.
- TXT já recebe `fechamentos`, `faltas_por_colaborador` e `itens` em `app/folha/export.py:866-929`. A classificação ainda consulta célula e retrato de HE em :1170-1224. Alimentar o juiz existente com as pendências candidatas antes da conversão numérica.
- Rescisão lê dias, ajuste e faltas em `app/folha/services/rescisao_txt.py:145-179`, calcula a situação da HE em :187 e monta TXT em :203-208. Injetar dias, faltas e situação da HE no recorte até ontem/demissão. A soma parcial exclui ajuste mensal (`app/ponto/services/dia_pago.py:836-915`).
- Calendário recebe linhas em `app/colaboradores/services/calendario.py:552`, abertos/recortes em :834-843, rubricas em :923-960 e estado do dia em :864-865. Injetar as três respostas candidatas.
- PDF reutiliza espelho em `app/relatorios/pdf_espelho.py:235-248`, totais em :289-295 e rubricas em :538-562,615-631. Propagar parâmetro no coletor e entradas :314-323,772-780,831-849.

A adaptação exige a fotografia da 11b. A 11a fornece rubricas e estados em minutos (`app/ponto/calculador/fechamento.py:22-33,101-117`). Conversões atuais absorvem valores desconhecidos como zero (`app/ponto/services/dia_pago.py:988-1010`, `app/relatorios/cartao_pela_celula.py:89-119`).

**Teto proposto, condicionado à 11b** [nao verificado]

Espelho 16, cartão 12, calendário 8, PDF 6, export 12, rescisão 21 = 75. Provas 105 dos seis leitores, 45 de rescisão e 20 de entradas escondidas = 170. Se também for preciso construir a adaptação de estados e procedência, o teto não está demonstrado.

Escritores atuais permanecem nas portas `app/ponto/services/fechamento.py:1211-1217,1424`, `app/ponto/services/dia_pago.py:382`, `app/folha/views.py:343-367`, `app/folha/services/rescisao_emissao.py:98-110` e `app/relatorios/pdf_base.py:92-100,164`. Os testes candidatos exercitam a montagem dos conteúdos em memória.

## 02/01 15:05 · sessao 16d171364fe0 · - · - · origem=Ronald (tmux)

- **col37, 14/11:** entrada prevista 19h ausente, S 02h, E 03h, S 07h01. Trabalho confirmado 241 min. Dia em dúvida, retido para decisão; demais rubricas dependem da entrada. Cadastro completo e decisão [nao verificado]. O motor pode reconhecer `saida orfa`, `aberto` ou `marca sem par`. Esta terceira possibilidade exige AVISO conforme o anexo. `app/ponto/turnos.py:1431-1437,1556-1559`, `app/ponto/calculador/dia_e_pares.py:45-73`, `app/docs/LEIS.md:83,122`. Caso literal em teste [nao verificado].
- **col109, 05/10:** início 10h, E 22h, S 22h10. Trabalho confirmado 10 min. Entrada faltante exige dúvida e retenção. O novo pode formar par fechado sem reconhecer a entrada ausente. Cadastro completo, batidas vizinhas e decisão [nao verificado]. `app/ponto/calculador/dia_e_pares.py:45-73`, `app/ponto/calculador/pontualidade.py:133-149`. Caso literal em teste [nao verificado].
- **col349, 07/10:** 6x1, 07h–15h20, pausa 13h–14h, previsto 440; E 07h02, S 12h59, E 13h53, sem saída; veredito justificado. Trabalho confirmado 357; aberto; atraso, antecipada e falta zero no teste antigo. O novo conserva 357 em `conhecido`, trabalho integral e demais rubricas dependentes em dúvida. Saldo 83 se não houve abono. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:19-21,61-65,131-141`, `app/ponto/calculador/fechamento.py:71-75`. Caso semelhante do novo `app/ponto/tests/test_o280_fechamento.py:121-125`.
- **col577, 15/10:** mesmo cadastro; E 12h34, S 17h01, E 18h, E 20h51 (saída posicional). 267+171=438, fora janela zero, CxR, atraso e antecipada zero. Pausa real 59, intra zero pela tolerância. HE diária zero pelo previsto 440; decisão real [nao verificado]. Novo desliga corte se ambos pares julgados no mesmo dia, conserva trabalho; intra, descontos e HE em dúvida nessa ramificação. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:22-23,157-165`, `app/docs/LEIS.md:118,158`, `app/ponto/calculador/pausa_janela.py:63-73,109-120`, `app/ponto/calculador/noturno.py:108-121`, `app/ponto/calculador/pontualidade.py:133-149`.
- **Variante noturna:** 12x36 19h–07h, pausa 01h–02h; E 22h30, S 04h30, E 05h30, E 10h30. Trabalho 360+300=660, CxR, fora janela e descontos zero, intra zero, HE diária zero pelo previsto 660. Noturno relógio 360 ou 660 conforme prorrogação, minutos legais ×8/7 se reduzida. Convenção [nao verificado]. Teste velho pinado e gêmeo afirmam trabalho 360 no velho, juiz 300. Novo pode recuperar saída posicional se pausa carimbada e candidato compatível; reprodução integral [nao verificado]. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:24-26,167-187`, `app/ponto/turnos.py:1003-1027,1563-1594`, `app/ponto/calculador/noturno.py:23-45`.
- **col627, 18/12:** folga após plantão noturno 18h56–06h56; E 07h06, S 13h03, E 14h03, S 19h. Autorizada; folga 357+297=654 próprios do dia; previsto, HE comuns e reflexo zero. Com ata comprovando entrada nova, juiz separa; sem prova nem troca de vínculo, vão 10 min e envelope 24h04 podem ligar à véspera. `app/docs/RELATO.md:7`, `app/ponto/turnos.py:393-405,1331-1349`, `app/ponto/calculador/he_diaria.py:160-193`. Teste genérico `app/ponto/tests/test_o280_fechamento.py:153-159`; literal [nao verificado]. Dados do anexo x_3; ata e vínculo reais [nao verificado].

Nenhuma pergunta nova de lei. R3 e L-033/L-088 resolvem os dias abertos, L-084/L-115 resolvem o corte e a borda posicional. `app/docs/PROMPTS.md:1356-1358`, `app/docs/LEIS.md:83,118,122,158`. Nenhum teste executado. Nenhum arquivo alterado.

## 02/01 15:04 · sessao 94dc2c134ae3 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: abrir construtores da 11a e 11b | onde: CLAUDE.md:31 [nao verificado]

**Conferência por item**

- (1) Conforme. A volta adicional está expressamente autorizada pelo novo aval. Permanecem os portões de prova e leitura. CLAUDE.md:167-177, x_1_aval.txt:5.
- (2) Conforme. O limite novo emenda expressamente os bloqueios anteriores dessa família. app/docs/CORTES.md:5398,5758, x_1_aval.txt:6.
- (3) Conforme. A exceção ao teto e ao laço está expressa no aval. CLAUDE.md:234,277-281, x_1_aval.txt:7.
- (4) Conforme. A construção antecipada da 11b está expressamente autorizada. app/docs/CORTES.md:3966,5769, x_1_aval.txt:8.
- (5) Conforme quanto à autonomia. CLAUDE.md:195-207, x_1_aval.txt:9.
- (6) Conforme. Complementa a obrigação diária existente. app/docs/CORTES.md:5771, x_1_aval.txt:10.
- (7) Conforme quanto às ações previstas. app/docs/CORTES.md:5774.

**Observações**

1. A suíte inteira da árvore da 11a deve anteceder o opus final, além da bateria do comboio. .claude/skills/cura-e-selos/SKILL.md:50-51.
2. Cada caso novo da família deve registrar também as batidas e a resposta da regra no MAPA. x_1_aval.txt:6.
3. O teto registrado da 11b é 145/80. Os 90 testes cabem na folga de 15%, com AVISO. O contrato específico de 45/90 está [nao verificado]. app/docs/CORTES.md:5299,5310.
4. O item (5) enumera sete motivos: lei faltante, número pago indevido, trava exclusiva, peça guardada, total da família, resposta jurídica e pedido da 13. Preservar todos. x_1_aval.txt:9.
5. A linha diária também deve identificar nominalmente as pendências que seguram. app/docs/CORTES.md:5771.
6. Faltou explicitar no item (7) a proibição de trocar quem paga e de criar lei nova. x_1_aval.txt:13.
7. A árvore guardada, o ensaio executado, a situação dos comboios e os números de produção estão [nao verificado].

**Alcance do conserto**

8. A parte noturna cabe no item (1). É parcela da mesma extra reconhecida, cuja decisão continua pendente. O aval autoriza expressamente a versão do ensaio que fecha o caso, e a regra existente protege a dúvida conhecida. app/docs/CORTES.md:5300, x_1_aval.txt:4-5.

A linha ensaiada merece prova adicional com decisões misturadas: ela também alcança `extra_50` quando sua espera isolada é inferior a um segundo. Confirmar que a extra inteira abaixo do limite continua zero na origem. app/ponto/calculador/ajustes_semanais.py:94-111, app/ponto/calculador/pontualidade.py:73.

O `fechamento.py` da peça guardada está [nao verificado] na cópia. A conclusão sobre seu alcance vem dos anexos x_4 e x_5.

## 02/01 15:04 · sessao 21197c6cdd57 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: leitura única do item (6) | onde: CLAUDE.md:213 [nao verificado]

**Conferência item por item**

- (1) Verde. As duas convenções remetem à legislação vigente. A extra semanal a 50% já foi decidida pelo Ronald. LEIS.md:1053,1108; CORTES.md:5804. [nao verificado]
- (2) Verde. A exclusão da folga trabalhada aprovada está expressamente decidida no item (3) e na EMENDA. CORTES.md:5805,5808. [nao verificado]
- (3) Verde. O atraso conserva o descanso, conforme a decisão da casa. motor_calculo_v2.py:3067-3070; RELATO.md:120. [nao verificado]
- (4) Verde. A cláusula 38 sustenta a exclusão semanal, e a medida mensal pertence à lista de cadastro do DP. LEIS.md:1028; CORTES.md:1243. [nao verificado]
- (5) Verde. Horista continua em dúvida e minuto continua como medida. A troca do responsável está na EMENDA do novo aval. CORTES.md:5301,5400; x_1_aval.txt:12. [nao verificado]
- (6) Verde para iniciar a leitura única. O encaminhamento respeita CLAUDE.md:200-216. [nao verificado]
- (7) Verde. Exigir leitura prévia das fontes segue a regra vigente. CLAUDE.md:203-207. [nao verificado]

**Observações**

1. Pareceres 03 e 04, dossiê v3, convenções integrais e texto legal original do mínimo de 50% [nao verificado]. A leitura do item (6) continua devida.
2. O AVISO já registra a interpretação mais ampla da Portaria sobre perda do descanso. Ronald resolveu expressamente esse ponto em favor do trabalhador. RELATO.md:120.
3. A cópia ainda apresenta a classe convencional da HE semanal como indeterminada. O acerto pertence à construção já autorizada, respeitando a última frase preservada do item (5). ajustes_semanais.py:96,109; CORTES.md:5807.
4. Falta explicitar no roteiro a manutenção da contagem de pessoas em 12x36 por competência no AVISO final. CORTES.md:5301.
5. Os registros novos de x_2 e o aval MOTOR-NOVO-NAO-PARA na cópia [nao verificado].

**Pronto e Proibido:** o roteiro cobre a tabela, a frase abaixo, a média mensal e a linha no RELATO. Respeita o limite de zero linhas de programa e mantém a fatia 13 fechada. MAPA-MOTOR-V3.md:43-47,85; x_1_aval.txt:14-15.

Nenhum arquivo alterado.

## 02/01 14:07 · sessao 4b3b25eb8151 · O280 · leitura · origem=Code

RESUMO: achado | proximo: executar a sonda e decidir pela incidencia real | onde: app/ponto/calculador/fechamento.py:94

**A. Mesma classe? Sim.**

- Anterior: “O fechamento descarta também a espera conhecida da outra jornada.” `x_2_leitura_anterior.md:11`.
- Atual: “O filtro individual elimina os 0,571429 segundos noturnos”. `x_1_leitura_desta_volta.md:7`.
- Em ambos, o mês perde uma parcela conhecida da espera. Dispara o LAÇO por classe. `CLAUDE.md:222-226`.

**B. É real? Sim, em memória.**

Reexecutei as funções reais de apuração semanal e publicação, com trechos montados em Python puro. `app/ponto/calculador/ajustes_semanais.py:26-112`, `app/ponto/calculador/fechamento.py:81-98`.

| Parcela | Segundos |
|---|---:|
| Excedente semanal | 1 + 4/7 |
| HE50 publicada à espera | 1 + 4/7 | [nao verificado]
| Noturna à espera na semana | 4/7 |
| Noturna à espera publicada | 0 | [nao verificado]

A rubrica noturna fica `(0,0,0,'respondida')`, perdendo também a pendência. `app/ponto/calculador/fechamento.py:37-40,94,113`.

Há indício de preexistência, pois a leitura anterior já documentava as parcelas semanais separadas e o corte pelo total diário. `x_2_leitura_anterior.md:20,25`. A origem histórica exata da linha 94 permanece [nao verificado].

**C. A família e os avais**

- **É da família.** A parcela eliminada tem 4/7 de segundo. A objeção de que o excedente inteiro supera um segundo é respondida literalmente por “seja qual for a soma ou o efeito”. `x_3_aval_do_um_segundo.txt:6`.
- **O x_4 preservou o item (2) de x_3 para a 11.** A emenda identifica expressamente somente a frase relativa à abertura da 13. `x_4_aval_da_porta.txt:20`.
- Tentei derrubar essa interpretação pelo item (5), que manda guardar defeito remanescente da mesma família, e pela propriedade de conservar a soma mensal. A exceção específica de incidência real continua expressamente vigente. O teste de conservação diária de meio segundo está presente. `x_4_aval_da_porta.txt:17,20`, `app/ponto/tests/test_o280_fechamento.py:223-232`.

**D. Outros cortes**

Todos os chamadores de `_rubrica` que fornecem espera diretamente estão na semana. `app/ponto/calculador/fechamento.py:35-40,93-95`.

- Linha 93, `extra_50`: corta a espera semanal inferior a um segundo mesmo quando o excedente distribuído supera esse limite, caso haja decisões diferentes.
- Linha 94, `extra_50_noturna`: corta o subtotal noturno independentemente da HE50 inteira.
- Linha 95, `reflexo`: corta a espera do reflexo independentemente da HE que lhe deu origem. No caso acima, com divisor seis, perde também `11/42` segundo de reflexo. `app/ponto/calculador/ajustes_semanais.py:130-152`.

O dia conserva as oito rubricas da lista quando a espera principal total supera o corte. A soma mensal simplesmente agrega os valores publicados. `app/ponto/calculador/fechamento.py:44-46,59-69,114`.

**E. Sonda**

Usa a janela de cada empresa, incluindo a semana que cruza a competência, e separa as supressões legais dos isentos. O controle utiliza o mesmo detector dos dados reais. `app/ponto/calculador/fechamento.py:77,81-103,120-151`, `app/ponto/turnos.py:3104-3134`.

```python
import datetime as dt
from collections import defaultdict
from django.utils import timezone
from colaboradores.models import Empresa, Colaborador
from core.constants import isento_ponto
from escala.services.semana_do_posto import limites_da_semana
from ponto.turnos import batidas_apuraveis
from ponto.calculador import fechamento as f
from ponto.calculador.ajustes_semanais import Semana, Trecho, Descanso
from ponto.janelas import janela_fechamento

agora = timezone.make_aware(dt.datetime(2027, 1, 2, 14, 0))
td = dt.timedelta

def instante(d):
    return timezone.make_aware(dt.datetime.combine(d, dt.time.min))

def partes(s):
    ts = [t for t in s.trechos
          if t.decisao not in ('autorizado', 'nao')]
    return ts, sum(t.minutos for t in ts), sum(t.noturnos for t in ts)

def perdas(r, fontes):
    saida = []
    for k, espera, total in fontes:
        p = r.get(k)
        if p is None or espera is None or espera <= 0 or p.espera != 0:
            continue
        saida.append((k, espera*60, p.espera*60,
                      None if total is None else total*60,
                      None if p.valor is None else p.valor*60, p.estado))
    return saida

def julga_semana(s, descanso, rubricas):
    _, espera, noite = partes(s)
    total = sum(t.minutos for t in s.trechos)
    return perdas(rubricas, (
        ('extra_50_noturna', noite, espera),
        ('extra_50', espera if f.sobra(total) else 0, total),
        ('reflexo', descanso.reflexo_pendente, None),
    ))

# Controle positivo sobre a função real de publicação semanal.
seg = dt.date(2026, 12, 21)
dom = seg + td(days=6)
sab = seg + td(days=5)
z = instante(sab) + td(hours=22)
n = (0.5*8/7)/60
e = 1/60 + n
ts = (Trecho(sab, z, z+td(seconds=.5), n, n, None, 50),
      Trecho(sab, z-td(seconds=1), z, 1/60, 0, None, 50))
s = Semana(seg, dom, (12, 2026), 2520, 2520+e, 0, e,
           0, e, ts, 'falta decisão da HE semanal', 50, 0)
d = Descanso(seg, dom, (12, 2026), 'conservado', 0, 0, e/6, None, s.causa)
controle = julga_semana(s, d, f._semana(s, d, {}))
print('CONTROLE OK' if any(x[0]=='extra_50_noturna' for x in controle)
      else 'CONTROLE FALHOU', controle)

for mes, ano in ((11, 2026), (12, 2026), (1, 2027)):
    pessoas_vistas = set()
    semanas = com_espera = com_noite = 0
    minimo = None
    achados = defaultdict(list)
    for emp in Empresa.objects.order_by('pk'):
        ini, fim = janela_fechamento(mes, ano, emp, corte_minimo=1)
        seg, _ = limites_da_semana(ini)
        marcas = batidas_apuraveis(None, ini=instante(seg-td(days=2)),
                                   fim=agora).filter(timestamp__lt=instante(fim+td(days=4)))
        pessoas = list(Colaborador.objects.filter(
            empresa=emp, pk__in=marcas.values('colaborador_id')
        ).select_related('empresa').order_by('pk'))
        if not pessoas:
            continue
        isentos = {p.pk for p in pessoas if isento_ponto(p)}
        for cid, m in f.fechar_mes_v3(emp, pessoas, mes, ano, agora=agora).items():
            pessoas_vistas.add(cid)
            for s, descanso in zip(m.semanas, m.descansos):
                ts, espera, noite = partes(s)
                semanas += 1
                com_espera += bool(ts)
                com_noite += noite > 0
                if noite > 0:
                    minimo = noite*60 if minimo is None else min(minimo, noite*60)
                for hit in julga_semana(s, descanso, m.ajuste.get(s.domingo, {})):
                    tipo = 'NOITE' if hit[0]=='extra_50_noturna' else 'SEMANA'
                    achados[tipo].append((cid, s.domingo, *hit))
            for dia, r in m.dias.items():
                n = m.lavrados[dia]['noturno_detalhe']
                if cid in isentos or not n or not n.trechos:
                    continue
                es = f.valores_dos_trechos(n.trechos, 'espera')
                total = sum(es[k] for k in ('he50_min', 'he100_min', 'folga_trabalhada_min'))
                if f.sobra(total):
                    for hit in perdas(r, ((k, es[v], total) for k, v in f.DAS_COTAS.items())):
                        achados['DIA'].append((cid, dia, *hit))
    print(mes, ano, 'UNIVERSO', len(pessoas_vistas), semanas, com_espera, com_noite)
    print('MENOR NOTURNA A ESPERA (s)', minimo)
    print('col, data, rubrica, espera s, publicada s, total fonte s, valor s, estado') [nao verificado]
    afetados = set()
    minutos = defaultdict(float)
    for tipo in ('NOITE', 'SEMANA', 'DIA'):
        linhas = achados[tipo]
        print(tipo, len(linhas), 'casos', len({x[0] for x in linhas}), 'pessoas')
        for linha in sorted(linhas):
            print(*linha)
            afetados.add(linha[0])
            minutos[linha[2]] += linha[3]/60
    print('AFETADOS', len(afetados), 'minutos por rubrica', dict(minutos))
print('FIM')
```

`None` no total-fonte do reflexo indica que a espera original da semana inteira não está exposta diretamente no mês. `app/ponto/calculador/ajustes_semanais.py:152`, `app/ponto/calculador/fechamento.py:117`. Execução em produção [nao verificado].

**F. Linha para a fila**

O280 — CLT, 6x1, carga 2520, redução 8/7, seg grade 08–17:01, ter–sex 08–17, pausa 12–13, sáb 20–22:01, dom descanso. Batidas seg 08:00:00/12:00:00/13:00:00/17:00:01, ter–sex conforme grade, sáb 20:00:00/22:00:00,5. Sem decisão. HE50 espera 11/7 s, dos quais 4/7 s noturnos; conservar ambos. `app/ponto/calculador/fechamento.py:94`. Cadastro proposto ponta a ponta [nao verificado].

Menor troca literal para esse caso, em `app/ponto/calculador/fechamento.py:94`:

- Sai `None if certa is None else noite[0]`.
- Entra `None if certa is None or (noite[1] and sobra(s.pendente or 0)) else noite[0]`.
- Acrescentar `decisao='falta decisão da HE semanal' if certa is not None else None` à chamada, preservando o estado da pendência.

**G. DECIDIDO PELA LEI | contestável**

- **Apareceu:** segura a 11a. Guarda a peça e volta ao Ronald com pessoas, competências e minutos por rubrica. As duas voltas estão esgotadas. `x_3_aval_do_um_segundo.txt:6`, `x_4_aval_da_porta.txt:17`, `CLAUDE.md:230-233`.
- **Não apareceu:** verde quanto a este achado, registra o caso na fila e no mapa da O280, encerra o LAÇO e segue aos demais portões da 11a. `x_3_aval_do_um_segundo.txt:6`, `x_4_aval_da_porta.txt:5,20`, `CLAUDE.md:234-235`. [nao verificado]

Incidência nas três competências [nao verificado].

## 02/01 14:05 · sessao 427225cb504e · AEJ-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes, suíte e opus verificador | onde: app/ponto/services/livro_fiscal.py:121

Construção entregue na cópia, sobre a base `07ceac51b86ed12bb82209870a8dab6ceba49466`, sem commit.

Conferência estática realizada. Execução dos RED, concorrência PostgreSQL, latência e suíte inteira [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação | Onde |
|---|---|---|
| N-1 | Numeração antes da apuração, incluindo recusas, férias e confirmações. | `app/ponto/livro_marcacao.py:25` |
| N-2 | Tabela fiscal, unicidades, limite do NSR e gatilhos de imutabilidade. | `app/ponto/models.py:141`, `app/ponto/migrations/0085_registro_fiscal.py:11` |
| N-3 | Escritor único declarado e cálculo puro do código. | `app/core/portas.py:117`, `app/ponto/services/hash_afd.py:16` |
| N-4 | Trava por schema e CNPJ, sequência e gravação na mesma transação. | `app/ponto/services/livro_fiscal.py:79`, `:121` |
| N-5 | Prazo de 20 ms incluindo o livro, aquisição sem bloqueio e registro sanitizado das falhas. | `app/ponto/services/livro_fiscal.py:22`, `:147` |
| N-6 | Validação dos dígitos verificadores e recusa do CPF reservado. | `app/ponto/services/livro_fiscal.py:40` |
| N-7 | Marco nulo, não editável, recusado pelas portas de empresa. | `app/colaboradores/models.py:48`, `app/colaboradores/services/estrutura.py:82`, `:91` |
| N-8 | Hora original até a chegada, coletor pelo canal persistido, fuso e conexão provisórios. | `app/ponto/services/livro_fiscal.py:132`, `:113` |
| N-9 | Uma consulta adicional e inserção original preservada quando o marco está vazio. | `app/ponto/livro_marcacao.py:41`, `app/ponto/tests/test_livro_fiscal_portas.py:20` |
| N-10 | Recuperação do toque persistido e do NSR existente. Chegadas sem hora recebem identidade própria. | `app/ponto/services/livro_fiscal.py:59`, `:100`, `app/ponto/livro_marcacao.py:43` |
| N-11 | Duração devolvida depois da operação fiscal. | `app/ponto/livro_marcacao.py:56` |
| N-12 | Máscara fiscal na transação da sombra, com inventário e conferência do CPF mascarado. | `bin/sombra_mascara.py:51`, `bin/sombra_regras_pessoais.py:223`, `bin/sombra_selo_pessoal.py:25` |
| N-13 | Mapas e documentação reservados à sessão. | `app/core/portas.py:117` |

**LEI-AKITA:** origem=`app/ponto/livro_marcacao.py:25`; testemunha=ToqueMarcacao; RED=`app/ponto/tests/test_livro_fiscal.py:75` e `app/ponto/tests/test_livro_concorrencia.py:42`; padrão=Single Writer Principle; juízes novos=0.

O censo estático encontrou um único escritor fiscal em `app/ponto/services/livro_fiscal.py:115`.

## Teto

Linhas de entrada, contabilizando os arquivos novos por `git diff --no-index --numstat`.

| Produto | Linhas |
|---|---:|
| `app/ponto/models.py:141` | 22 |
| `app/ponto/migrations/0085_registro_fiscal.py:1` | 56 |
| `app/colaboradores/models.py:48` | 1 |
| `app/colaboradores/migrations/0068_marco_zero_fiscal.py:1` | 12 |
| `app/colaboradores/services/estrutura.py:82` | 4 |
| `app/ponto/livro_marcacao.py:25` | 20 |
| `app/ponto/services/livro_fiscal.py:1` | 159 |
| `app/ponto/services/hash_afd.py:1` | 21 |
| `app/core/portas.py:43` | 2 |
| **Total** | **297/350** |

| Testes | Linhas | [nao verificado]
|---|---:|
| `app/ponto/tests/test_livro_fiscal.py:1` | 187 |
| `app/ponto/tests/test_hash_afd.py:1` | 24 |
| `app/ponto/tests/test_livro_concorrencia.py:1` | 95 |
| `app/ponto/tests/test_livro_fiscal_portas.py:1` | 119 |
| `app/colaboradores/tests/test_marco_fiscal.py:1` | 30 |
| `app/ponto/tests/test_livro_da_marcacao.py:289` | 2 |
| `app/colaboradores/tests/test_uniformes_pessoa.py:283` | 1 |
| **Total** | **458/460** |

Fora do teto, 36 linhas de máscara e inventário, distribuídas entre `bin/sombra_mascara.py:51` (23), `bin/sombra_regras_pessoais.py:223` (1) e `bin/sombra_selo_pessoal.py:25` (12).

## Listas e testes existentes [nao verificado]

- O teto de consultas passa de três para quatro em `app/ponto/tests/test_livro_da_marcacao.py:289`.
- O teste de migration de uniformes passa a restaurar a última migration disponível, pois o alvo fixo anterior deixaria o campo fiscal ausente. `app/colaboradores/tests/test_uniformes_pessoa.py:283`.
- O censo estático de usos de data manteve a classificação existente. `app/core/tests/test_medida_turno_do_par.py:648`.
- A coluna CPF fiscal passa a integrar o inventário pessoal. `bin/sombra_regras_pessoais.py:223`.
- A inscrição da nova porta fiscal foi conferida pelo leitor do mapa. `app/core/mapa/contrato.py:153`.

## Doze defeitos principais a plantar

A execução e o resultado dos mutantes estão [nao verificado].

| Nº | Trecho literal e troca | RED que deve pegar |
|---:|---|---|
| 1 | Substituir a aquisição `pg_try_advisory_xact_lock` por `return True`. `livro_fiscal.py:79` | `test_livro_concorrencia.py:42` |
| 2 | Trocar `f'{schema}:registro_fiscal:{cnpj}'` por `f'{schema}:registro_fiscal'`. `livro_fiscal.py:84` | `test_livro_concorrencia.py:79` |
| 3 | Apagar `if existente is not None: return existente`. `livro_fiscal.py:100` | `test_livro_fiscal.py:163` |
| 4 | Trocar `filter(toque_id=toque.pk)` por `filter(cnpj=cnpj, cpf=cpf_bruto, marcacao__minute=marcacao.minute)`. `livro_fiscal.py:100` | `test_livro_fiscal.py:75`, `:171` |
| 5 | Trocar `if ligado:` por `if ligado and tipo == 'E':`. `livro_marcacao.py:55` | `test_livro_fiscal.py:75` |
| 6 | Trocar `if ligado:` por `if ligado and colab.situacao != 'ferias':`. `livro_marcacao.py:55` | `test_livro_fiscal.py:75` |
| 7 | Trocar `with transaction.atomic():` por `with nullcontext():`, importando `nullcontext`. `livro_fiscal.py:125` | `test_livro_fiscal.py:98` |
| 8 | Trocar `if marcacao >= datetime.combine(...)` por `if toque.chegada >= datetime.combine(...)`. `livro_fiscal.py:134` | `test_livro_fiscal.py:114` |
| 9 | Substituir a obtenção de `anterior = ultimo[2] if ...` por `anterior = ''`. `livro_fiscal.py:109` | `test_livro_concorrencia.py:42` |
| 10 | Retirar `CREATE TRIGGER registro_fiscal_fixo BEFORE UPDATE OR DELETE` e sua reversão correspondente. `0085_registro_fiscal.py:46` | `test_livro_fiscal.py:132` |
| 11 | Substituir o corpo de `_cpf_fiscal` por `return _so_digitos(valor)`. `livro_fiscal.py:40` | `test_livro_fiscal_portas.py:50` |
| 12 | Trocar `ligado = configuracao[0] is not None` por `ligado = True`. `livro_marcacao.py:42` | `test_livro_fiscal_portas.py:20` |

**Mutantes complementares para os demais RED:**

- Retirar `{anterior}` da concatenação do hash. `hash_afd.py:19` → `test_hash_afd.py:9`.
- Trocar `return normalizar_cnpj(digitos)` por `return valor`. `livro_fiscal.py:56` → `test_livro_fiscal.py:154`, `test_livro_fiscal_portas.py:81`.
- Trocar `restante = prazo - clock_gettime(CLOCK_MONOTONIC)` por `restante = 1`. `livro_fiscal.py:93` → `test_livro_fiscal_portas.py:103`.
- Relançar a exceção original no `except Exception`. `livro_fiscal.py:156` → `test_livro_fiscal_portas.py:67`.
- Retirar a recuperação da escrita do livro após falha da consulta da empresa. `livro_marcacao.py:48` → `test_livro_fiscal_portas.py:90`.
- Capturar a duração antes de `registra_fiscal` e devolvê-la depois. `livro_marcacao.py:56` → `test_livro_fiscal_portas.py:67`.
- Retirar individualmente as unicidades e a proteção de TRUNCATE. `0085_registro_fiscal.py:18`, `:33`, `:8` → `test_livro_fiscal.py:181`, `:132`.
- Trocar `editable=False` por `editable=True` e retirar individualmente as recusas do marco. `colaboradores/models.py:48`, `estrutura.py:82`, `:91` → `test_marco_fiscal.py:13`, `:20`.
- Retirar a declaração da família ou do escritor fiscal. `core/portas.py:43`, `:117` → `test_livro_fiscal_portas.py:113`.

## Divisão em duas subidas

1. **Fundação:** modelos, migrations 0068 e 0085, guardas do marco, conta pura, máscara, inventário, respectivos testes de marco e hash e ajuste da restauração de migration de uniformes. [nao verificado]
2. **Encaixe:** escritor fiscal, chamada pelo livro, registro em `core/portas.py`, RED de gravação, concorrência, portas e teto de consultas.

A ordem preserva a existência da tabela, do campo e da conta pura antes da entrada de seus consumidores. `app/ponto/services/livro_fiscal.py:19`.

**Pergunta pronta ao Ministério:** o SHA-256 deve usar ISO-8859-1, hexadecimal minúsculo, segundos `00`, campos concatenados e o código da última marcação tipo 7, mesmo quando existirem registros intermediários de outros tipos? A representação permanece provisória em `app/ponto/services/hash_afd.py:1`.

## 02/01 14:00 · sessao cae9788ba47f · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: conservar a espera noturna semanal no fechamento mensal | onde: app/ponto/calculador/fechamento.py:94

**Bloqueador — R-6: o mês perde parte da espera semanal.**

- Caso fora do sorteio. Carga semanal de 2.520 minutos, cinco dias de 480 minutos mais um segundo na segunda-feira, sábado das 20h às 22h00min00,5s, sem decisão.
- A semana apura `5 × 480 + 120 + (1 + 0,5 × 8/7)/60 − 2520 = 0,026190476` minuto excedente, dos quais `0,009523810` noturnos, todos à espera. Confirmei em Python puro. `app/ponto/calculador/ajustes_semanais.py:96`
- O fechamento publica a espera de HE50, mas publica a parte noturna como `(0,0,0,'respondida')`. O filtro individual elimina os 0,571429 segundos noturnos, embora o excedente semanal inteiro supere um segundo. Também desaparece a pendência dessa rubrica. `app/ponto/calculador/fechamento.py:37,94,113`
- A porta de produção aceita batidas com segundos fracionários e carga semanal independente da grade diária. `app/ponto/models.py:28`, `app/ponto/calculador/cadastro.py:53`, `app/ponto/calculador/dia_e_pares.py:132`, `app/ponto/calculador/fechamento.py:138,146`. Incidência real [nao verificado].

**Conferência dos oito pontos**

1. **R-1 — Fonte única.** A entrada publicada vem do mesmo `_medir(e,be,...)` que determina `fe`. O teto sinaliza o excesso sem truncá-lo. Exemplo, 05h30–08h = 150 minutos excluídos para teto de 120. `app/ponto/janela_he.py:136`, `app/ponto/calculador/pausa_janela.py:114,122,133`.
   - Cada bloco publica seus próprios trechos. Turno que cruza meia-noite mantém a entrada no trabalho. O desconto por duração da entrada é aplicado uma vez, separadamente do trabalho. `app/ponto/calculador/pausa_janela.py:124,151`, `app/ponto/calculador/noturno.py:53,60`.
   - Construtores posicionais encontrados no produto e no teste. Os defaults preservam a chamada antiga. A comparação integral confronta duas publicações do mesmo construtor. `app/ponto/calculador/pausa_janela.py:20,131`, `app/ponto/tests/test_v3_intrajornada_julgada.py:29`, `app/ponto/tests/test_o280_bateria_da_lei.py:6642`.

2. **R-2 — Indeterminado.** A semana exclui a peça dos candidatos e suspende a resposta quando a quantidade diária é desconhecida. O descanso herda a dúvida semanal. `app/ponto/calculador/ajustes_semanais.py:31,83,86,144`.
   - O mês e a lavratura leem as rubricas e causas publicadas. O comando `diff_calculador` imprime a lavratura, semanas e descansos. Nenhum outro leitor de `q.destino` do produto encontrado. `app/ponto/calculador/fechamento.py:60`, `app/ponto/calculador/lavratura_dia.py:88,107`, `app/ponto/management/commands/diff_calculador.py:74`.

3. **R-3 — Decisão própria.** `_decisao` dá prioridade à consulta indisponível, exige unanimidade dos blocos e devolve `None` na divergência. O ramo de recusa coletiva exige todas as jornadas recusadas. Os demais ramos usam a decisão da própria jornada. `app/ponto/calculador/he_diaria.py:121`, `app/ponto/calculador/noturno.py:102,120,129`.
   - A alimentação atual da produção fornece uma decisão por dia. Divergência real entre blocos [nao verificado]. `app/ponto/calculador/dia_e_pares.py:102`, `app/ponto/calculador/pausa_janela.py:59`.

4. **R-4 — Espera parcial.** Os 240 minutos conhecidos de folga entram na rubrica mesmo com outra jornada sem quantidade. O total considera HE50 + HE100 + folga. As rubricas noturnas e de feriado permanecem subtotais. `app/ponto/calculador/fechamento.py:63,114`.
   - A pendência é escrita por rubrica. O teste dos 240 minutos injeta a classificação por jornada, que a porta atual do mês ainda não fornece. Incidência real [nao verificado]. `app/ponto/tests/test_o280_fechamento.py:254,261,265`, `app/ponto/calculador/fechamento.py:138`.

5. **R-5 — Partido.** B09 conserva `540 × 8/7 − 480 = 137,142857`. Autorização paga, ausência de decisão e consulta indisponível aguardam, recusa zera. `app/ponto/calculador/he_diaria.py:212,214,225`.
   - Conferi também o partido com saída às 11h e 60 minutos declarados depois das 10h. Pago/espera em minutos legais: autorizado 205,714286/0, ausente 68,571429/137,142857, recusado 68,571429/0, consulta indisponível 68,571429/137,142857. `app/ponto/calculador/he_diaria.py:207,230,244`.

6. **R-6 — Classe semanal.** `2700 − 2520 = 180`, todos a 50%, nos dois regimes. 12x36, SDF e PR000573 continuam com seus impedimentos. A ressalva é o bloqueador da espera noturna acima. `app/ponto/calculador/ajustes_semanais.py:17,66,98`.

7. **R-9 — Respostas alteradas.** As expectativas substituídas em x_1 correspondem a R-5 e R-6, mais o acerto expressamente autorizado da decisão mista. A duração de fábrica continua em 60 minutos. `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:64,140`, `app/ponto/tests/test_o280_fechamento.py:187`, `app/escala/models.py:168`.

8. **Teto.** Contagem manual das adições de x_1, 35/104 linhas de produto e 218/222 de testes. Zero `except` e zero `fallback` novos. Conferência por `git diff --numstat` [nao verificado], pois a cópia não contém `.git`. [nao verificado]

**Fila 9**

- Quatro questões D2–D5 já encaminhadas, conforme x_5. `app/ponto/calculador/ajustes_semanais.py:107,121,161`.
- Duas confirmações jurídicas de x_6, classe semanal e folga fora do reflexo. `app/ponto/calculador/ajustes_semanais.py:98,118`.
- Três ressalvas herdadas, resíduos inferiores a um microssegundo, sobreposição de cotas fornecidas a `_classifica` e cota positiva sem trecho físico. Porta de produção dos casos extremos [nao verificado]. `app/ponto/calculador/he_diaria.py:31,86,111`.

Nenhum arquivo criado, editado ou apagado. Banco e logs [nao verificado].

## 02/01 13:51 · sessao 29b77bbd96dd · O-PROJECOES · leitura · origem=Code

RESUMO: achado 3 | proximo: construtor da medida das telas | onde: app/templates/escala/plano_folgas.html:68

**Achados**

1. O Plano de Folgas também entrega todas as pessoas do recorte ao navegador, inclusive linhas ocultas. `app/templates/escala/plano_folgas.html:68-87`.
2. No Situacional, a busca por matrícula alcança a primeira resposta, mas pode perder pessoas nos lotes seguintes. `app/colaboradores/views.py:2987`, `:3145`.
3. O x_2 informa sete empresas, três em operação, sem distribuir as pessoas entre elas. A proporção da maior empresa real é [nao verificado].

## 1. Painel Situacional

- **Endereço** `/colaboradores/painel-situacional/`, `colaboradores:painel_situacional`, login e `ver_painel_situacional`. Na abertura normal, `/` (`core:dashboard`) pede esse fragmento automaticamente. `app/colaboradores/urls.py:91`, `app/colaboradores/views.py:2922-2933`, `app/templates/core/dashboard2.html:19-23,43-48`.
- **Preparo** `call_command('lavrar_placar_situacional','--apply')`. Grava PlacarSituacional global e por empresa. Sem placar, monta e conta todo o recorte ao vivo. Mesmo com placar, calcula plataformas da população inteira. `app/config/crons.py:430`, `app/core/management/commands/lavrar_placar_situacional.py:55-108`, `app/colaboradores/views.py:3024-3053`.
- **Filtro pesado** `?periodo=30d&plataforma=app`, com plataforma povoada no cenário. Amplia a janela de batidas, monta toda a população antes do corte Python e, a cada lote, relê os IDs do recorte. Peso relativo [nao verificado]. `app/colaboradores/services/situacional.py:17,97-114,189-214`.
- Qualquer praça, plataforma, busca ou `periodo` não vazio abandona o placar, inclusive `periodo=7d` explícito. Só empresa preserva o caminho lavrado. `app/colaboradores/views.py:3009-3015`.
- Os cartões e a busca digitada na interface ainda escondem linhas localmente. `app/templates/colaboradores/partials/painel_situacional.html:43-62,252`.

**Pedidos próprios**

- `/colaboradores/painel-situacional/linhas/?offset=30`, depois 130, 230 etc. Um por sentinela, `load delay:150ms`, cresce com N. `app/templates/colaboradores/partials/_ps_lote.html:12`.
- `/colaboradores/disponibilidade/` — uma vez em `load`, inclusive aba oculta, trabalho cresce com ativos. `app/templates/colaboradores/partials/painel_situacional.html:321`, `app/colaboradores/views.py:3218-3245`.
- `/colaboradores/pendencias-disputa/` — uma vez em `load`, cresce com disputas e perguntas. `app/templates/colaboradores/partials/painel_situacional.html:325`, `app/chamados/relatorios_disputa.py:47-59`.
- `/static/js/live-cell.js` — uma vez, se ainda indisponível. `app/templates/colaboradores/partials/painel_situacional.html:329`.
- `/live-cell/colab-status/<id>%3A<periodo>/` — por linha registrada e visível, aproximadamente a cada 45s, com variação e teto de seis simultâneas. Quantidade efetiva depende da visibilidade e do registro das linhas. `app/templates/colaboradores/partials/_ps_linha.html:1`, `app/static/js/live-cell.js:10-38,58-85`.

**Puxa todos? SIM.**

- Primeira resposta traz 30, subsequentes trazem 100 até esgotar. Sem teto global. A paginação visual apenas esconde linhas. `app/colaboradores/views.py:3022,3068,3122,3164-3173`, `app/templates/colaboradores/partials/painel_situacional.html:130-145`.
- Sem navegador, contar `tr.ps-row`, extrair e decodificar o `hx-get` da sentinela em cada resposta, pedir a URL com o mesmo cliente e repetir até a sentinela desaparecer. Conferir IDs únicos e `data-ps-total`. `app/templates/colaboradores/partials/_ps_linha.html:1`, `app/templates/colaboradores/partials/_ps_lote.html:11-12`, `app/templates/colaboradores/partials/painel_situacional.html:277`.
- Se o universo operacional for exatamente 600, 1.800 e 5.000, serão respectivamente 6, 18 e 50 pedidos de lotes, deixando N linhas no DOM. Mais dois pedidos das abas. `app/colaboradores/views.py:3068,3167-3173`, `app/templates/colaboradores/partials/painel_situacional.html:321,325`.

## 2. Central de Chamados

- **Endereço** `/chamados/painel/`, `chamados:painel_gestao`, login e staff ou grupo `dp_rh`, `gestor`, `admin_ti`. `app/chamados/urls.py:27`, `app/chamados/views.py:44,55,848-855`.
- **Preparo** `call_command('lavrar_perguntas_stale','--apply')` até drenar, teto padrão 500 por rodada. Depois `call_command('lavrar_he_pendente','--apply')` e `call_command('lavrar_badge_navbar','--apply')`. `app/config/crons.py:450,1713,436`, `app/chamados/management/commands/lavrar_perguntas_stale.py:35-67`.
- Lê PlacarNavbar, vereditos lavrados e MetricaSnapshot de HE. A primeira resposta ainda calcula estados, fila e agrupamentos. Sem placar, recalcula equipe/aceite. Sem retrato HE, informa indisponibilidade. `app/core/management/commands/lavrar_badge_navbar.py:92`, `app/chamados/services/painel.py:226-316`, `app/ponto/services/gestao_he.py:502-535`.
- **Filtro pesado candidato** `?status=historico&modo=resumo`, inclui todos os encerrados sem limite temporal e agrupa antes de paginar. Alternativa para o cenário com fila viva, `?q=<prefixo-sintetico-comum>`, três `icontains`. Ranking efetivo [nao verificado]. `app/chamados/services/painel.py:114-137,332-375,483-521`.
- `status,verbo,urgencia,q,colab_id,empresa_id,praca_id,supervisor_id` ativos abandonam o placar preparado na abertura. `app/chamados/services/painel.py:261-264`.

**Pedidos próprios**

- `/chamados/propostas-da-lista/?colab_id=...` — após primeiro frame, uma vez para até 25 grupos, zero em lista vazia ou detalhada. Independente de N. `app/templates/chamados/partials/_lista_resumo.html:112-129`.
- `/chamados/placar/?<filtros>` — próxima fronteira de 120s, depois a cada 120s enquanto visível. Filtrado recalcula, global lê lavrado, 304 possível. `app/templates/chamados/painel_gestao.html:261-272,323-327`, `app/chamados/views.py:993-1038`.
- `/chamados/modal/<id>/` — uma vez, somente entrada direcionada a fio. `app/templates/chamados/painel_gestao.html:407-421`, `app/chamados/urls.py:54`.

**Puxa todos? NÃO.** Limite de 25 grupos ou chamados por página, embora agrupe o universo no servidor. `app/chamados/services/painel.py:375,520-523`.

## 3. Resolver

- **Endereço** `/chamados/resolver/`, `chamados:resolver`, regra da Central mais `ver_saude_sistema`. `app/chamados/urls.py:32`, `app/colaboradores/mixins.py:368-371`.
- **Preparo** `call_command('lavrar_he_pendente','--apply')` e `call_command('reconstruir_lista_resolver','--apply')`. Lê CasoResolverLavrado, controle AvisoResolver, retratos HE e decisões. Controle ausente, vencido após 25min, inválido ou divergente aciona fila viva. `app/config/crons.py:434,1713`, `app/chamados/services/resolver_lavrado.py:20-56,122-151`.
- **Filtro pesado candidato** `?ver_todos=1`. Retira a janela inicial, incluindo casos antigos e sem dia. Nenhum filtro isoladamente invalida a lavra. Peso efetivo [nao verificado]. `app/chamados/views_resolver.py:144-174`, `app/chamados/services/resolver_lavrado.py:122-151`.
- **Pedidos próprios** zero na abertura normal. Com `?pessoa=<id>`, `/chamados/resolver/<id>/` abre gaveta uma vez e pode antecipar a próxima pessoa em até três tentativas espaçadas em 60s. `app/templates/chamados/resolver.html:145-149`, `app/templates/chamados/partials/_js_resolver.html:283-311`.
- **Puxa todos? NÃO.** 50 pessoas por página, avanço por ação. `app/chamados/views_resolver.py:454-464`, `app/templates/chamados/resolver.html:137-139`.

## 4. Folha nova

- **Endereço** `/folha/gestao/`, `folha:gestao_folha`, login e `ver_folha`. `app/folha/urls.py:8`, `app/folha/views_gestao.py:31,352-355`.
- **Preparo** `call_command('lavrar_retrato_folha','--apply')`, após gravar os fechamentos do cenário. Lê RetratoFolha por empresa/competência e agrega motivos em memória. Sem retrato, aviso explícito. `app/config/crons.py:1791`, `app/folha/management/commands/lavrar_retrato_folha.py:175-189`, `app/folha/views_retrato.py:202-246`, `app/templates/folha/_gestao_lista.html:4`.
- **Base** `?empresa=todas&mes=M&ano=A`, neutralizando a empresa preferida. `app/folha/views_retrato.py:163-174`.
- **Filtro pesado candidato** `?empresa=E&mes=M&ano=A&modo=colunas&situacao=sem_ancora`. Calcula prontidão e classificação TXT ao vivo antes de paginar. Na ausência da fotografia de prontidão, recalcula grade. Peso efetivo [nao verificado]. `app/folha/views_gestao.py:282-289`, `app/ponto/services/fechamento_lista.py:85-103`, `app/folha/export.py:1290-1344`.
- **Pedidos próprios** zero. Busca, cliques e submissões acionam HTMX/fetch. `app/templates/folha/gestao.html:36,171-211`, `app/templates/folha/_gestao_lista.html:11,29,56`.
- **Puxa todos? NÃO.** Motivos fechados inicialmente, zero linhas de pessoas. Aberto um motivo, ou no modo colunas, pagina 50. `app/folha/views_gestao.py:87-105,180-184`.

## 5. Plano de Folgas

- **Endereço** `/escala/plano-folgas/?empresa=E&mes=M&ano=A`, `escala:plano_folgas`, login e `ver_escalas`, usuário sem recorte de posto. Sem empresa, abre sem grade. `app/escala/urls.py:8`, `app/escala/views_plano_folgas.py:28-71`.
- **Preparo** `call_command('lavrar_foto_folgas','--apply')`, seguido de `call_command('gerar_celulas')`. Foto cobre competências corrente e seguinte. Gerador permite `ini='AAAA-MM-DD',fim='AAAA-MM-DD'` para o mês escolhido. `app/config/crons.py:492-493`, `app/escala/management/commands/lavrar_foto_folgas.py:59-82,140-166`, `app/ponto/management/commands/gerar_celulas.py:330-353`.
- Lê vínculos, CelulaDia, FolgaDia inclusive histórica e feriados. Monta a grade vínculo×dia ao vivo. Sem célula, calcula previsão quando possível, ou sinaliza ausência de previsão. `app/escala/views_plano_folgas.py:74-129`, `app/escala/models.py:1361-1370`.
- **Filtro** maior custo estrutural com empresa inteira e mês de 31 dias. Segunda medida com `&posto=P` do maior posto plantado, que reduz trabalho. `&ec=V` apenas seleciona visibilidade. `app/escala/views_plano_folgas.py:44-48,81-117`, `app/templates/escala/plano_folgas.html:68-87`.
- **Pedidos próprios** zero. Fetch somente mediante Aplicar, mudanças de recorte por ação. `app/templates/escala/plano_folgas.html:12-32,194-201`.
- **Puxa todos? SIM**, todos os vínculos da empresa/recorte, mesmo ocultos. As 30 sugestões do seletor são limite visual. `app/templates/escala/plano_folgas.html:68-87,322-333,368-378`.
- **Empresa** escolher a maior das três operacionais do cenário após plantio. Quantidades em 600, 1.800 e 5.000 e fatia da maior real [nao verificado]. O x_2 não fornece essa distribuição.

## 6. Desenho da medida — 150 linhas de teste, zero de programa [nao verificado]

Proposta em `app/chamados/tests/test_projecoes_telas.py`, reutilizando o plantador de `test_projecoes_escala.py`, previsto no x_2. Molde existente de ensaio explícito em `app/chamados/tests/test_resolver_lavrado.py:127,873-899`.

| Linhas propostas | Responsabilidade |
|---:|---|
| 30 | Tabela de rotas, filtros e preparações |
| 25 | Cronômetro, consultas, bytes e JSON |
| 30 | Seguir sentinelas e contar linhas/pedidos |
| 25 | `ensaio_telas`, tamanho pelo ambiente, label explícito |
| 30 | `test_telas_com_gente`, cinco subtestes |
| **140** | Total estimado [nao verificado] |

- Uma linha JSON por combinação, 30 medidas, com `tela,pessoas,filtro,segundos,consultas,bytes,pedidos_sozinhos,linhas_no_navegador`. Primeira resposta cronometrada isoladamente, recorrências registradas como frequência e alcance. Proposta conforme x_1 [nao verificado].
- Teste pequeno exige HTTP 200 e testemunha de população. Na Folha, contador positivo e abertura do primeiro motivo povoado. `app/folha/tests/test_gestao_folha.py:246-262`.
- Cortar primeiro repetições, percentis e parser genérico. Preservar as 30 medidas, contagem do Situacional e teste pequeno. Proposta [nao verificado]. [nao verificado]

## 7. Moldura comum e neutralização

- Badges de chamados e pautas vêm no HTML inicial. Preparar `lavrar_badge_navbar --apply` e `lavrar_pautas --apply`. Sem lavra, chamados recalcula e pautas retorna zero. `app/core/context_processors.py:65-119`, `app/pautas/context_processors.py:16-35`, `app/config/crons.py:436,442`.
- `/hora/` uma vez ao abrir. `/sw.js` no registro/atualização e a cada 15 minutos, foco ou retorno da conexão. Estáticos dependem do cache. Independentes de N. `app/static/pwa.js:11-27,83-95,359-365`.
- IA consulta serviço remoto `/api/status/` com cache de 60s. Usar dublê da porta de rede igualmente nas cinco telas. `app/core/context_processors_ia.py:22-34`, `app/core/views_ia.py:39-64`.
- **Cache quente** padronizar cache frio ou aquecido por rodada. **DEBUG** usar `override_settings(DEBUG=False)`, pois CI e produção divergem. `app/config/settings/ci.py:3`, `app/config/settings/prod.py:4`.
- **Consultas** contador inteiro por `connection.execute_wrapper`, sem deque de consultas. `app/chamados/tests/e4b_c4_medir_queries.py:49-68`.
- **Conexão e compilação** aquecer conexão e template fora do cronômetro, limpar caches de dados conforme protocolo e usar relógio monotônico real. Proposta [nao verificado].
- **Preferência** usuário staff novo, praça vazia, empresa explícita na Folha e estado local limpo. `app/colaboradores/views.py:2937-2942`, `app/folha/views_retrato.py:165-167`, `app/templates/colaboradores/partials/painel_situacional.html:26-28`.

**Resultado temporal:** nenhuma das cinco faixas de passagem de 1 segundo está verificada. A medida futura usa exclusivamente o cenário inventado, conforme x_1. Nenhum arquivo alterado.

## 02/01 13:50 · sessao 828f1bbd8e72 · - · - · origem=Ronald (tmux)

- Central `/chamados/painel/`, `chamados:painel_gestao`, usuário autenticado staff ou grupo `dp_rh`, `gestor`, `admin_ti`. `app/chamados/urls.py:27`, `app/chamados/views.py:44,55,848`.
- `lavrar_badge_navbar --apply` grava o placar. A primeira resposta calcula fila, contagens e agrupamentos, aproveitando equipe e aceite lavrados no recorte sem filtros. Sem lavra, calcula novamente. `app/config/crons.py:436`, `app/core/management/commands/lavrar_badge_navbar.py:92`, `app/chamados/services/painel.py:226-316`.
- Preparar também `lavrar_perguntas_stale --apply` (teto 500 por rodada) e `lavrar_he_pendente --apply`. Perguntas stale conservam o veredito antigo, HE ausente mostra indisponibilidade. `app/config/crons.py:450,1713`, `app/chamados/management/commands/lavrar_perguntas_stale.py:35-67`, `app/chamados/services/raiox.py:138-166`, `app/ponto/services/gestao_he.py:523`.
- Filtro candidato `?status=historico&modo=resumo` agrupa todos os encerrados sem limite temporal, ainda calcula os vivos e perde o placar pronto na abertura. O template reconhece Histórico e permite limpar. Entrada por botão [nao verificado]. Alternativa selecionável `?q=<termo amplo>` acrescenta três `icontains`. Ranking efetivo [nao verificado]. `app/chamados/services/painel.py:114-137,261,332,483-521`, `app/templates/chamados/partials/_acoes_filtro.html:6-12`.
- `/chamados/propostas-da-lista/?colab_id=...` após primeiro frame, uma requisição para até 25 grupos, nenhuma quando vazia ou no modo detalhado. `app/templates/chamados/partials/_lista_resumo.html:112-129`, `app/chamados/views.py:909-918`.
- `/chamados/placar/?...` na próxima fronteira de 120s e a cada 120s enquanto visível. Sem filtro lê lavrado, com `q,urgencia,empresa_id,praca_id,supervisor_id,colab_id` recalcula; ETag permite 304. `app/templates/chamados/painel_gestao.html:261-272,323-327`, `app/chamados/views.py:993-1038`.
- `/chamados/modal/<pk>/` abre automaticamente uma vez apenas na entrada direcionada a fio (`colab_id` ou `_abrir_volta`, respeitando `so_filtro`). `app/templates/chamados/painel_gestao.html:407-421`, `app/chamados/urls.py:54`.
- Central não envia todos espontaneamente. 25 pessoas no resumo ou 25 chamados no detalhado, com paginação por ação. `app/chamados/services/painel.py:375,520-523`.

- Resolver `/chamados/resolver/`, `chamados:resolver`, regra da Central mais `rbac_ver_saude_sistema`. `app/chamados/urls.py:32`, `app/chamados/views_resolver.py:49-52,330-345`, `app/colaboradores/mixins.py:348-371`.
- `lavrar_he_pendente --apply`, seguido de `reconstruir_lista_resolver --apply`. Lê `CasoResolverLavrado`, controle `AvisoResolver`, retratos HE e decisões. Controle inválido, vencido após 25min, falha ou referências/respostas divergentes acionam fila viva. `app/config/crons.py:434,1713`, `app/chamados/services/resolver_lavrado.py:20-56,122-151`, `app/chamados/views_resolver.py:438-445`.
- `?ver_todos=1` retira período inicial, incluindo antigos e sem dia, potencializando a conferência de respostas. Nenhum filtro sozinho invalida a fotografia. Ranking efetivo [nao verificado]. `app/chamados/views_resolver.py:144-174`, `app/chamados/services/resolver_lavrado.py:122-151`.
- A abertura comum não dispara pedidos próprios. Com `?pessoa=<pk>`, `/chamados/resolver/<pk>/` abre gaveta automaticamente uma vez. A gaveta visível pode antecipar a próxima pessoa em até três tentativas, espaçadas em 60s. `app/templates/chamados/resolver.html:145-149`, `app/templates/chamados/partials/_js_resolver.html:283-311`.
- Resolver não envia todos automaticamente. 50 pessoas por página e links anterior/próxima dependentes de ação. `app/chamados/views_resolver.py:454-464`, `app/templates/chamados/resolver.html:137-139`.

## 02/01 13:49 · sessao d6232cd18dff · - · - · origem=Ronald (tmux)

**Folha nova**

- `/folha/gestao/`, `folha:gestao_folha`, login e `ver_folha`. `app/config/urls.py:36`, `app/folha/urls.py:8`, `app/folha/views_gestao.py:31,352`.
- Preparo `call_command('lavrar_retrato_folha','--apply')`. Lê `RetratoFolha` por competência e empresa, agrega motivos em memória. Sem foto, aviso explícito. `app/config/crons.py:1791`, `app/folha/management/commands/lavrar_retrato_folha.py:175–189`, `app/folha/views_retrato.py:202–246`, `app/templates/folha/_gestao_lista.html:4`.
- Base `?empresa=todas&mes=M&ano=A`. Filtro pesado previsto `?empresa=E&mes=M&ano=A&modo=colunas&situacao=sem_ancora`, aciona juiz TXT vivo e prontidão individual antes de paginar. `app/folha/views_retrato.py:163–174`, `app/folha/views_gestao.py:282–289`, `app/ponto/services/fechamento_lista.py:85–103`. Peso efetivo [nao verificado].
- Pedidos automáticos próprios zero. Busca por input, links por clique e fetch decorrente de submit. `app/templates/folha/gestao.html:36,171–211`, `app/templates/folha/_gestao_lista.html:11,29,56`.
- Não puxa todos. Default abre motivos fechados e zero linhas; ambos modos paginam 50. Smoke verifica contadores e abre primeiro motivo com número positivo. `app/folha/views_gestao.py:98–104,180–184`, `app/folha/tests/test_gestao_folha.py:246–262`.

**Plano de Folgas**

- `/escala/plano-folgas/`, `escala:plano_folgas`, login e `ver_escalas`. `app/config/urls.py:29`, `app/escala/urls.py:8`, `app/escala/views_plano_folgas.py:28–40`.
- Preparo `call_command('lavrar_foto_folgas','--apply')`, depois `call_command('gerar_celulas')`. A foto é restrita aos meses tocados pelas competências corrente e seguinte. `app/config/crons.py:492–493`, `app/escala/management/commands/lavrar_foto_folgas.py:59–82,140–166`.
- Lê vínculos, células, folgas históricas e do mês, feriados. Sem célula há cálculo aritmético. `app/escala/views_plano_folgas.py:74–129`, `app/escala/models.py:1361–1370`.
- Base `?empresa=E&mes=M&ano=A`. Maior custo estrutural com todos os postos e 31 dias. Filtro servidor `&posto=P` reduz universo; `&ec=V` seleciona visibilidade. `app/escala/views_plano_folgas.py:44–48,81–117`, `app/templates/escala/plano_folgas.html:68–87`.
- Puxa todos os vínculos do recorte, inclusive ocultos. Picker exibe até 30 sugestões locais. Pedidos automáticos próprios zero; fetch dispara após Aplicar. `app/templates/escala/plano_folgas.html:68–87,194–201,238–250,322–333`.
- Selecionar maior empresa fictícia após plantio, registrando contagem por tamanho [nao verificado]. Distribuição pelos sete cadastros e proporção da maior empresa real [nao verificado].

## 02/01 13:49 · sessao a31e87d6d607 · - · - · origem=Ronald (tmux)

**Moldura comum**

- Chamados: badge e idade no HTML inicial, uma leitura de `PlacarNavbar`. Ausência da lavra provoca contagem viva. `lavrar_badge_navbar --apply`, a cada cinco minutos. `app/core/context_processors.py:65-119`, `:139-157`, `app/config/crons.py:436`.
- Pautas: badge no HTML, contador lavrado nas escritas e por `lavrar_pautas --apply`, a cada cinco minutos. Cache de 30 segundos, ausência devolve zero. `/pautas/aba/<aba>/` somente ao clicar. `app/pautas/context_processors.py:16-35`, `app/pautas/services.py:404-423`, `app/config/crons.py:442`, `app/templates/core/_copiloto.html:340-368`.
- IA: estado no HTML, cache de 60 segundos. Cache frio consulta serviço remoto `/api/status/`. Neutralizar com dublê da porta de rede. `app/core/context_processors_ia.py:22-34`, `app/core/views_ia.py:39-64`.
- `/hora/` uma consulta por abertura. `/sw.js` registro e atualização inicial, depois a cada 15 minutos, foco ou retorno da conexão. Independentes do total de pessoas. Quantidade HTTP efetiva do navegador [nao verificado]. `app/static/pwa.js:11-27`, `:83-95`, `:359-365`, `app/core/urls.py:35-36`.
- Estáticos da moldura, manifest, logo, CDN HTMX e quatro estáticos adicionais na instalação do SW. Pedidos dependem do cache do navegador, independentes da população. `app/templates/base.html:8-20`, `:83-88`, `:118`, `:416`, `app/static/sw.js:3-14`.
- Sincronização de batidas, inscrição push e ping geográfico só para perfil colaborador. `app/static/pwa.js:146-150`, `:365-378`, `:455-459`.

**Desenho proposto [nao verificado]**

- Arquivo próprio `test_projecoes_telas.py`, reutilizando plantador de `test_projecoes_escala.py`, ausente nesta cópia. `TransactionTestCase`, método `ensaio_telas`, tamanho e tela pelo ambiente, label explícito e processo isolado. Molde `app/chamados/tests/test_resolver_lavrado.py:127`, `:873-899`.
- `test_telas_com_gente`, com cinco subtests, exige HTTP 200 e testemunha de pessoa ou caso efetivamente presente. Preparação fora do relógio. JSON com todos os campos solicitados. Cortar primeiro repetições, percentis e parser genérico.
- Medir relógio monotônico, `len(response.content)` e inteiro incrementado por `connection.execute_wrapper`. `app/chamados/tests/e4b_c4_medir_queries.py:49-68`. Limite efetivo de `CaptureQueriesContext` [nao verificado].
- CI declara DEBUG=True e produção False. Usar `override_settings(DEBUG=False)`, cursor sem debug. `app/config/settings/ci.py:3`, `app/config/settings/prod.py:4`.
- Padronizar cache, aquecer conexão e template fora do relógio, limpar caches de dados conforme protocolo e registrar condição [nao verificado].
- Neutralizar preferências persistidas por usuário antes de medir e localStorage em simulação de navegador. `app/colaboradores/models.py:199-222`, `app/colaboradores/views.py:2937-2942`, `app/folha/views_retrato.py:165-167`, `app/static/js/hasner-table.js:45-70`.
- Ensaio fora da suite, dados inventados e pista própria seguem precedente `app/docs/CORTES.md:2635`. Papel de leitura confirmado em `.claude/skills/codex-e-agentes/SKILL.md:16-23`. L14 ainda ausente nesta cópia [nao verificado], pois `app/docs/LEIS-UI.md:222-233` termina em L13.

_3643 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
