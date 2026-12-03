# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 20:24** · publicado em **03/12/2026 20:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 20:24 · sessao 75d5326404de · ABONO-X-SAIDA-ANTECIPADA · sonda · origem=Code

### 1. Stdout raspado fornecido

A transcrição abaixo vai das duas linhas `sonda_leitura` até `ADJUDICA-C19`. A reexecução ficou pendente. O arquivo executável `sonda.py` não foi localizado nas cópias disponíveis [nao verificado], e o wrapper grava um arquivo de credenciais e cria uma cópia temporária da sonda. [bin/sonda_leitura.sh:126](/home/ronald/wt-codex-abono-pouso-144436/bin/sonda_leitura.sh:126) · [bin/sonda_leitura.sh:216](/home/ronald/wt-codex-abono-pouso-144436/bin/sonda_leitura.sh:216) [nao verificado]

```text
sonda_leitura: sonda.py [26b6c19d2d6704ff] no cpuset 4-7, lendo sombra como leitor (LEITURA)
sonda_leitura: arvore=/home/ronald/wt-codex-abono-pouso-144436/app (copia), banco segue sombra como leitor [nao verificado]

EVIDENCIA classe=A colab=42 data=2026-10-01 fonte=dias.txt:2 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4673,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-28T08:27:17.458365-03:00","periodo":{"data_inicio":"2026-10-01","hora_inicio":"13:00:00","data_fim":"2026-10-01","hora_fim":"17:00:00","data_fim_cadastro":null},"limites_min":[780,1020],"minutos_declarados":240}],"parciais_atribuidas":[4673],"ausencia_id_grade":4673,"cobertura_parcial":true,"ata":{"ausencia_id":4673,"minutos_abonados":217,"chave_abono":true,"julgada_em":"2026-12-03T15:07:08.284473-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","11:00"],["E","hfi","12:12"],["S","hf","17:00"]],"minutos_grade":528,"minutos_lavrados":528,"trechos_grade":[["2026-10-01T07:00:00-03:00","2026-10-01T11:00:00-03:00"],["2026-10-01T12:12:00-03:00","2026-10-01T17:00:00-03:00"]]},"batidas":[["E","2026-10-01T06:59:33.876000-03:00",false],["S","2026-10-01T11:00:18.164000-03:00",false],["E","2026-10-01T12:12:03.831000-03:00",false],["S","2026-10-01T13:22:50.766000-03:00",false]],"tipo_dia":"trabalho","realizado_min":311,"turno_aberto":false,"saida_real":"2026-10-01T13:22:50.766000-03:00","saida_antecipada_min":217.15,"saldo_jornada_min":217,"abono_grade_min":217,"chave_abono_grade":true,"antes_chave":false,"obra_chave":true}
DIA classe=A colab=42 data=2026-10-01 antes_min=0.00 obra_min=217.00 devido_min=217.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=42 data=2026-10-08 fonte=dias.txt:3 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4803,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-26T12:10:03.857761-03:00","periodo":{"data_inicio":"2026-10-08","hora_inicio":null,"data_fim":"2026-10-08","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":240},{"id":4816,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-28T08:26:23.526958-03:00","periodo":{"data_inicio":"2026-10-09","hora_inicio":"13:30:00","data_fim":"2026-10-09","hora_fim":"17:00:00","data_fim_cadastro":null},"limites_min":[810,1020],"minutos_declarados":240}],"parciais_atribuidas":[],"ausencia_id_grade":4803,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-12T14:14:51.279306-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","11:00"],["E","hfi","12:12"],["S","hf","17:00"]],"minutos_grade":528,"minutos_lavrados":528,"trechos_grade":[["2026-10-08T07:00:00-03:00","2026-10-08T11:00:00-03:00"],["2026-10-08T12:12:00-03:00","2026-10-08T17:00:00-03:00"]]},"batidas":[["E","2026-10-08T06:58:49.088000-03:00",false],["S","2026-10-08T11:00:41.646000-03:00",false],["E","2026-10-08T12:12:17.937000-03:00",false],["S","2026-10-08T12:58:16.353000-03:00",false]],"tipo_dia":"trabalho","realizado_min":288,"turno_aberto":false,"saida_real":"2026-10-08T12:58:16.353000-03:00","saida_antecipada_min":241.73,"saldo_jornada_min":240,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=42 data=2026-10-08 antes_min=240.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=42 data=2026-10-09 fonte=dias.txt:4 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4803,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-26T12:10:03.857761-03:00","periodo":{"data_inicio":"2026-10-08","hora_inicio":null,"data_fim":"2026-10-08","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":240},{"id":4816,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-28T08:26:23.526958-03:00","periodo":{"data_inicio":"2026-10-09","hora_inicio":"13:30:00","data_fim":"2026-10-09","hora_fim":"17:00:00","data_fim_cadastro":null},"limites_min":[810,1020],"minutos_declarados":240}],"parciais_atribuidas":[4816],"ausencia_id_grade":4816,"cobertura_parcial":true,"ata":{"ausencia_id":4816,"minutos_abonados":210.0,"chave_abono":true,"julgada_em":"2026-12-03T15:07:08.284473-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","11:00"],["E","hfi","12:12"],["S","hf","17:00"]],"minutos_grade":528,"minutos_lavrados":528,"trechos_grade":[["2026-10-09T07:00:00-03:00","2026-10-09T11:00:00-03:00"],["2026-10-09T12:12:00-03:00","2026-10-09T17:00:00-03:00"]]},"batidas":[["E","2026-10-09T06:59:46.649000-03:00",false],["S","2026-10-09T11:00:23.145000-03:00",false],["E","2026-10-09T12:12:30.860000-03:00",false],["S","2026-10-09T13:25:15.132000-03:00",false]],"tipo_dia":"trabalho","realizado_min":314,"turno_aberto":false,"saida_real":"2026-10-09T13:25:15.132000-03:00","saida_antecipada_min":214.75,"saldo_jornada_min":214,"abono_grade_min":210.0,"chave_abono_grade":true,"antes_chave":false,"obra_chave":true}
DIA classe=A colab=42 data=2026-10-09 antes_min=0.00 obra_min=210.00 devido_min=210.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=42 data=2026-10-15 fonte=dias.txt:5 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4867,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-26T12:35:58.310715-03:00","periodo":{"data_inicio":"2026-10-15","hora_inicio":null,"data_fim":"2026-10-15","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":240},{"id":4883,"tipo":"atestado","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-26T12:50:30.646331-03:00","periodo":{"data_inicio":"2026-10-16","hora_inicio":null,"data_fim":"2026-10-16","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":0}],"parciais_atribuidas":[],"ausencia_id_grade":4867,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-12T14:14:50.230332-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","11:00"],["E","hfi","12:12"],["S","hf","17:00"]],"minutos_grade":528,"minutos_lavrados":528,"trechos_grade":[["2026-10-15T07:00:00-03:00","2026-10-15T11:00:00-03:00"],["2026-10-15T12:12:00-03:00","2026-10-15T17:00:00-03:00"]]},"batidas":[["E","2026-10-15T07:01:36.652000-03:00",false],["S","2026-10-15T11:00:13.530000-03:00",false],["E","2026-10-15T12:12:14.542000-03:00",false],["S","2026-10-15T13:27:36.425000-03:00",false]],"tipo_dia":"trabalho","realizado_min":314,"turno_aberto":false,"saida_real":"2026-10-15T13:27:36.425000-03:00","saida_antecipada_min":212.39,"saldo_jornada_min":214,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=42 data=2026-10-15 antes_min=214.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=205 data=2026-09-21 fonte=dias.txt:6 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4359,"tipo":"abon_hr","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-23T10:49:06.312929-03:00","periodo":{"data_inicio":"2026-09-21","hora_inicio":null,"data_fim":"2026-09-21","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":60}],"parciais_atribuidas":[],"ausencia_id_grade":4359,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-02T04:25:34.015313-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","13:00"],["E","hfi","14:00"],["S","hf","15:20"]],"minutos_grade":440,"minutos_lavrados":440,"trechos_grade":[["2026-09-21T07:00:00-03:00","2026-09-21T13:00:00-03:00"],["2026-09-21T14:00:00-03:00","2026-09-21T15:20:00-03:00"]]},"batidas":[["E","2026-09-21T08:17:02.351000-03:00",false],["S","2026-09-21T13:02:33.773000-03:00",false],["E","2026-09-21T13:56:29.563000-03:00",false],["S","2026-09-21T15:20:16.531000-03:00",false]],"tipo_dia":"trabalho","realizado_min":369,"turno_aberto":false,"saida_real":"2026-09-21T15:20:16.531000-03:00","saida_antecipada_min":0.0,"saldo_jornada_min":71,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=205 data=2026-09-21 antes_min=71.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=258 data=2026-09-28 fonte=dias.txt:7 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4548,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-23T13:16:17.414224-03:00","periodo":{"data_inicio":"2026-09-28","hora_inicio":null,"data_fim":"2026-09-28","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":150}],"parciais_atribuidas":[],"ausencia_id_grade":4548,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-02T04:25:34.015313-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","12:00"],["E","hfi","13:00"],["S","hf","16:00"]],"minutos_grade":480,"minutos_lavrados":480,"trechos_grade":[["2026-09-28T07:00:00-03:00","2026-09-28T12:00:00-03:00"],["2026-09-28T13:00:00-03:00","2026-09-28T16:00:00-03:00"]]},"batidas":[["E","2026-09-28T06:58:52.546000-03:00",false],["S","2026-09-28T12:01:24.601000-03:00",false],["E","2026-09-28T13:00:03.664000-03:00",false],["S","2026-09-28T14:31:45.245000-03:00",false]],"tipo_dia":"trabalho","realizado_min":394,"turno_aberto":false,"saida_real":"2026-09-28T14:31:45.245000-03:00","saida_antecipada_min":88.25,"saldo_jornada_min":86,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=258 data=2026-09-28 antes_min=86.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=258 data=2026-10-02 fonte=dias.txt:8 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4702,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-05T08:22:33.606747-03:00","periodo":{"data_inicio":"2026-10-02","hora_inicio":null,"data_fim":"2026-10-02","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":180}],"parciais_atribuidas":[],"ausencia_id_grade":4702,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-02T04:25:34.015313-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","12:00"],["E","hfi","13:00"],["S","hf","16:00"]],"minutos_grade":480,"minutos_lavrados":480,"trechos_grade":[["2026-10-02T07:00:00-03:00","2026-10-02T12:00:00-03:00"],["2026-10-02T13:00:00-03:00","2026-10-02T16:00:00-03:00"]]},"batidas":[["E","2026-10-02T06:58:23.608000-03:00",false],["S","2026-10-02T12:00:10.309000-03:00",false],["E","2026-10-02T13:00:06.479000-03:00",false],["S","2026-10-02T13:59:39.432000-03:00",false]],"tipo_dia":"trabalho","realizado_min":361,"turno_aberto":false,"saida_real":"2026-10-02T13:59:39.432000-03:00","saida_antecipada_min":120.34,"saldo_jornada_min":119,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=258 data=2026-10-02 antes_min=119.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=258 data=2026-10-05 fonte=dias.txt:9 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4775,"tipo":"atestado","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-06T10:04:45.518564-03:00","periodo":{"data_inicio":"2026-10-05","hora_inicio":"14:30:00","data_fim":"2026-10-05","hora_fim":"16:00:00","data_fim_cadastro":null},"limites_min":[870,960],"minutos_declarados":180}],"parciais_atribuidas":[4775],"ausencia_id_grade":4775,"cobertura_parcial":true,"ata":{"ausencia_id":4775,"minutos_abonados":84,"chave_abono":true,"julgada_em":"2026-12-03T15:05:41.982047-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","12:00"],["E","hfi","13:00"],["S","hf","16:00"]],"minutos_grade":480,"minutos_lavrados":480,"trechos_grade":[["2026-10-05T07:00:00-03:00","2026-10-05T12:00:00-03:00"],["2026-10-05T13:00:00-03:00","2026-10-05T16:00:00-03:00"]]},"batidas":[["E","2026-10-05T06:59:35.811000-03:00",false],["S","2026-10-05T12:00:09.289000-03:00",false],["E","2026-10-05T13:00:15.009486-03:00",false],["S","2026-10-05T14:35:14.918000-03:00",false]],"tipo_dia":"trabalho","realizado_min":396,"turno_aberto":false,"saida_real":"2026-10-05T14:35:14.918000-03:00","saida_antecipada_min":84.75,"saldo_jornada_min":84,"abono_grade_min":84,"chave_abono_grade":true,"antes_chave":false,"obra_chave":true}
DIA classe=A colab=258 data=2026-10-05 antes_min=0.00 obra_min=84.00 devido_min=84.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=258 data=2026-10-16 fonte=dias.txt:10 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4902,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-19T08:20:18.091451-03:00","periodo":{"data_inicio":"2026-10-16","hora_inicio":"15:00:00","data_fim":"2026-10-16","hora_fim":"17:00:00","data_fim_cadastro":null},"limites_min":[900,1020],"minutos_declarados":120}],"parciais_atribuidas":[4902],"ausencia_id_grade":4902,"cobertura_parcial":true,"ata":{"ausencia_id":4902,"minutos_abonados":60.0,"chave_abono":true,"julgada_em":"2026-12-03T15:05:41.982047-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","12:00"],["E","hfi","13:00"],["S","hf","16:00"]],"minutos_grade":480,"minutos_lavrados":480,"trechos_grade":[["2026-10-16T07:00:00-03:00","2026-10-16T12:00:00-03:00"],["2026-10-16T13:00:00-03:00","2026-10-16T16:00:00-03:00"]]},"batidas":[["E","2026-10-16T06:59:52.503000-03:00",false],["S","2026-10-16T12:00:26.984000-03:00",false],["E","2026-10-16T13:00:01.151000-03:00",false],["S","2026-10-16T14:47:22.645000-03:00",false]],"tipo_dia":"trabalho","realizado_min":408,"turno_aberto":false,"saida_real":"2026-10-16T14:47:22.645000-03:00","saida_antecipada_min":72.62,"saldo_jornada_min":72,"abono_grade_min":60.0,"chave_abono_grade":true,"antes_chave":false,"obra_chave":true}
DIA classe=A colab=258 data=2026-10-16 antes_min=0.00 obra_min=60.00 devido_min=60.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=258 data=2026-10-19 fonte=dias.txt:11 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4910,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-19T14:09:00.803578-03:00","periodo":{"data_inicio":"2026-10-19","hora_inicio":null,"data_fim":"2026-10-19","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":150}],"parciais_atribuidas":[],"ausencia_id_grade":4910,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-02T04:25:34.015313-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","12:00"],["E","hfi","13:00"],["S","hf","16:00"]],"minutos_grade":480,"minutos_lavrados":480,"trechos_grade":[["2026-10-19T07:00:00-03:00","2026-10-19T12:00:00-03:00"],["2026-10-19T13:00:00-03:00","2026-10-19T16:00:00-03:00"]]},"batidas":[["E","2026-10-19T09:23:08.153000-03:00",false],["S","2026-10-19T12:00:58.549000-03:00",false],["E","2026-10-19T13:00:09.336000-03:00",false],["S","2026-10-19T16:00:12.616000-03:00",false]],"tipo_dia":"trabalho","realizado_min":337,"turno_aberto":false,"saida_real":"2026-10-19T16:00:12.616000-03:00","saida_antecipada_min":0.0,"saldo_jornada_min":143,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=258 data=2026-10-19 antes_min=143.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=259 data=2026-09-30 fonte=dias.txt:12 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4603,"tipo":"atestado","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-12-03T10:15:30.187574-03:00","periodo":{"data_inicio":"2026-09-30","hora_inicio":"14:00:00","data_fim":"2026-09-30","hora_fim":"15:15:00","data_fim_cadastro":null},"limites_min":[840,915],"minutos_declarados":75}],"parciais_atribuidas":[4603],"ausencia_id_grade":4603,"cobertura_parcial":true,"ata":{"ausencia_id":4603,"minutos_abonados":75.0,"chave_abono":true,"julgada_em":"2026-12-03T15:05:41.982047-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","14:00"],["S","hii","18:00"],["E","hfi","19:00"],["S","hf","22:00"]],"minutos_grade":420,"minutos_lavrados":420,"trechos_grade":[["2026-09-30T14:00:00-03:00","2026-09-30T18:00:00-03:00"],["2026-09-30T19:00:00-03:00","2026-09-30T22:00:00-03:00"]]},"batidas":[["E","2026-09-30T15:44:58.331000-03:00",false],["S","2026-09-30T18:03:33.786000-03:00",false],["E","2026-09-30T19:05:04.596000-03:00",false],["S","2026-09-30T21:57:16.690000-03:00",false]],"tipo_dia":"trabalho","realizado_min":311,"turno_aberto":false,"saida_real":"2026-09-30T21:57:16.690000-03:00","saida_antecipada_min":2.72,"saldo_jornada_min":109,"abono_grade_min":75.0,"chave_abono_grade":true,"antes_chave":false,"obra_chave":true}
DIA classe=A colab=259 data=2026-09-30 antes_min=0.00 obra_min=75.00 devido_min=75.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=259 data=2026-10-14 fonte=dias.txt:13 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4859,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-19T08:27:36.658520-03:00","periodo":{"data_inicio":"2026-10-14","hora_inicio":null,"data_fim":"2026-10-14","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":150},{"id":4884,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-19T08:18:52.579461-03:00","periodo":{"data_inicio":"2026-10-15","hora_inicio":null,"data_fim":"2026-10-15","hora_fim":null,"data_fim_cadastro":null},"limites_min

[truncado em 20000 de 77973 caracteres]

## 03/12 20:22 · sessao 0a76fb7b3aa4 · FIO-DUP · construtor · origem=Code

**Leitura b.** Restaurei as consultas de `c4b20682b` para o O168 e o C6. O materializador e o gate agora usam o mesmo predicado de entrada, que exige um chamado persistido da categoria `disputa_supervisao`. Restaurei `test_MORDE_destino_vivo_nao_segura_o_pai` ao lado do teste de delegação. [app/chamados/models.py:713] [app/chamados/models.py:726] [app/ponto/supra_juiz.py:573] [app/chamados/services/materializacao.py:1378] [app/chamados/tests/test_laco_hx_x_bug31.py:132]

**Roteiro RED-CERTO.** Sobrepor exatamente estes quatro arquivos de produção de `c4b20682b` e manter os testes da C11. [app/chamados/juizes.py:2729] [app/chamados/models.py:726] [app/chamados/services/materializacao.py:1378] [app/ponto/services/cartorio.py:1707]

- `app/chamados/juizes.py`
- `app/chamados/models.py`
- `app/chamados/services/materializacao.py`
- `app/ponto/services/cartorio.py`

O teste que deve cair é `LacoHxBug31Test.test_RED_materializacao_delega_o_fecho_do_pai_ao_o168`. Em memória, ele passou na cópia e caiu na asserção final com a base e com o mutante. O mutante substitui a atribuição de `pend` por `pend = irmas_respondidas_sem_consumo(alvo)`. Quando o destino fica terminal, essa chamada registra `destino_retido_irma_orfa` e impede que a segunda tentativa chegue ao gate O168. [app/chamados/services/materializacao.py:1378] [app/chamados/tests/test_laco_hx_x_bug31.py:142] [app/chamados/tests/test_laco_hx_x_bug31.py:167] [nao verificado]

Passaram 49 testes sem banco. O teste do corte histórico também passou em memória com a base sobreposta. O resultado dos quatro cenários do cartório contra a base em PostgreSQL e a certificação da C11 pelo Code e pelo opus ficam [nao verificado]. [app/chamados/tests/test_os6_relogio_memoria.py:452] [app/chamados/tests/e4b_c12_selo.py:21] [app/ponto/tests/test_fechar3_troca_escala_gate.py:463] [nao verificado]

`LEI-AKITA: origem=app/chamados/models.py:713, app/chamados/models.py:726, app/ponto/supra_juiz.py:573-575, app/chamados/services/materializacao.py:1378 | testemunha=app/chamados/models.py:738 | RED=app/chamados/tests/test_laco_hx_x_bug31.py:142 | quem-mais-le=app/ponto/supra_juiz.py:589, app/chamados/juizes.py:2731, app/chamados/services/materializacao.py:1378, app/chamados/reconciliador.py:451, app/chamados/services/disputa_emissao.py:2148, app/chamados/management/commands/auditar_invariantes_chamados.py:983 | padrao=juiz unico | juizes novos=0`

As alterações ficaram na cópia de trabalho. O brief proíbe `git commit`, então a C11 ficou sem SHA próprio. [nao verificado]

C11-FIODUP: commit=nao_criado | leitura=b | arquivos=app/chamados/models.py,app/chamados/services/materializacao.py,app/chamados/tests/e4b_c12_ast.py,app/chamados/tests/test_laco_hx_x_bug31.py,app/chamados/tests/test_os6_relogio_memoria.py,app/ponto/supra_juiz.py,app/ponto/tests/test_os6_turno_aberto_saida.py | red_base=app/chamados/juizes.py,app/chamados/models.py,app/chamados/services/materializacao.py,app/ponto/services/cartorio.py [nao verificado]

## 03/12 20:17 · sessao 8c01f548c481 · RAMO2-HERANCA-VAO · construtor · origem=Code

Atualizei somente as duas entradas B1 confirmadas pelo censo. `_so_a_data` ficou com `[1757]` e `recalcular_fechamento_mes` com `[802, 804, 810, 830, 901, 941, 987, 999]`. [Registro:326](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:326) · [Registro:328](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:328)

A execução pelo Django falhou na importação de `django.core`. Com `unittest.TestCase` como classe-base em memória, os 36 testes do módulo passaram. O RED anterior à edição falhou na igualdade do registro. Cada mutante restaurou em memória os números antigos de uma das duas entradas, separadamente, e provocou a mesma falha. [manage.py:11](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/manage.py:11) · [Catraca:569](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:569) [nao verificado]

O commit ficou pendente porque os metadados Git da worktree estão fora das pastas graváveis. [.git:1](/home/ronald/wt-codex-ramo2-heranca-vao-184823/.git:1) [nao verificado]

C3-HERANCA: commit=nenhum | catraca=FALHA | arquivos=app/core/tests/test_medida_turno_do_par.py [nao verificado]

## 03/12 20:12 · sessao c741466f43d6 · RAMO2-HERANCA-VAO · leitura · origem=Code

1. A catraca exige igualdade exata entre `LINHAS_REGISTRADAS` e os números de linha que o censo encontra para as ocorrências A1, B1 e nomeadas. O registro deve acompanhar a alteração no mesmo commit. [app/core/tests/test_medida_turno_do_par.py:25](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:25) · [app/core/tests/test_medida_turno_do_par.py:569](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:569) [nao verificado]

2. A falha é de **REGISTRO**. O commit `03a73709f` (`espelho_c1`) trocou uma linha por cinco em `apurar_por_fatia`. O retorno B1 de `_so_a_data` ficou idêntico e passou de `1753` no pai `6e8c40463` para `1757`. As oito ocorrências B1 de `recalcular_fechamento_mes` também avançaram quatro linhas. O censo isolado encontrou exatamente essas duas divergências e a catraca passou com as duas entradas corrigidas em memória. Isso explica a falha independentemente da ordem da suíte. [app/ponto/services/fechamento.py:407](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/services/fechamento.py:407) · [app/ponto/services/fechamento.py:1757](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/services/fechamento.py:1757) · [app/core/tests/test_medida_turno_do_par.py:328](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:328) · [app/core/tests/test_medida_turno_do_par.py:569](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:569)

3. A cura é substituir as duas entradas existentes no registro. O bloco que deslocou as linhas implementa a regra da obra. O adaptador conserva o `t.data_turno` publicado pelo pareador, e o fechamento só conta a anomalia na fatia que cobre esse dia. Os testes exigem uma única contagem para a saída órfã em vínculos sobrepostos e atribuem a entrada de 21/11 às 03h ao turno de 20/11, na competência de novembro. O efeito colateral é o deslocamento dos endereços B1. [app/ponto/adaptador_motor.py:45](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/adaptador_motor.py:45) · [app/ponto/services/fechamento.py:410](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/services/fechamento.py:410) · [app/ponto/tests/test_ramo2_heranca_vao.py:852](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:852) · [app/ponto/tests/test_ramo2_heranca_vao.py:865](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:865) [nao verificado]

Substituições exatas nas linhas [326](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:326) e [328](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:328) do registro.

```python
                       ('ponto/services/fechamento.py::_so_a_data', 'B1'): [1757],
                       ('ponto/services/fechamento.py::recalcular_fechamento_mes', 'B1'): [802, 804, 810, 830, 901, 941, 987, 999],
```

Nova execução da suíte inteira [nao verificado]. [nao verificado]

**Brief de construtor** — Atualize as duas entradas B1 em `app/core/tests/test_medida_turno_do_par.py` no commit de `espelho_c1` e rode a catraca isolada. [app/core/tests/test_medida_turno_do_par.py:569](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:569)

TRIA-HERANCA: REGISTRO | arquivos: app/core/tests/test_medida_turno_do_par.py | prova: app/core/tests/test_medida_turno_do_par.py:569

## 03/12 20:12 · sessao 34a0b5010cb4 · - · - · origem=Ronald (tmux)

**REGISTRO.** A catraca exige igualdade entre `LINHAS_REGISTRADAS` e os números das linhas que o censo AST encontra para cada ocorrência A1/B1 e nomeada. A atualização deve entrar no mesmo commit. O teste lê fontes em `setUpClass` e compara os resultados, sem consultar banco ou histórico Git. [app/core/tests/test_medida_turno_do_par.py:25] [app/core/tests/test_medida_turno_do_par.py:509] [app/core/tests/test_medida_turno_do_par.py:568] [app/core/medida_turno_do_par.py:446] [nao verificado]

`03a73709f` (`espelho_c1`) deslocou em quatro linhas a ocorrência B1 de `_so_a_data`, de `1753` no pai `6e8c40463` para `1757`, e as oito ocorrências de `recalcular_fechamento_mes`. O registro permaneceu com os números anteriores. [app/ponto/services/fechamento.py:405] [app/ponto/services/fechamento.py:1757] [app/core/tests/test_medida_turno_do_par.py:326] [app/core/tests/test_medida_turno_do_par.py:328]

Substituições exatas em `LINHAS_REGISTRADAS`. [app/core/tests/test_medida_turno_do_par.py:326] [app/core/tests/test_medida_turno_do_par.py:328]

```python
                       ('ponto/services/fechamento.py::_so_a_data', 'B1'): [1757],
                       ('ponto/services/fechamento.py::recalcular_fechamento_mes', 'B1'): [802, 804, 810, 830, 901, 941, 987, 999],
```

O censo em memória reproduziu exatamente essas duas divergências. Com as fontes do pai, o registro antigo conferiu. Com as duas substituições em memória, o próprio método da catraca passou. [app/core/tests/test_medida_turno_do_par.py:28] [app/core/tests/test_medida_turno_do_par.py:568] [nao verificado]

A regra funcional usa o `t.data_turno` publicado pelo pareador para contar anomalias nos dias cobertos pelo vínculo da fatia. As testemunhas verificam a exclusão fora da competência, a contagem única em vínculos sobrepostos e a entrada aberta de madrugada atribuída ao turno da véspera. A regra explica o acréscimo no código e o consequente deslocamento das ocorrências B1. [app/ponto/adaptador_motor.py:45] [app/ponto/adaptador_motor.py:54] [app/ponto/services/fechamento.py:326] [app/ponto/services/fechamento.py:405] [app/ponto/tests/test_ramo2_heranca_vao.py:796] [app/ponto/tests/test_ramo2_heranca_vao.py:834] [app/ponto/tests/test_ramo2_heranca_vao.py:855] [nao verificado]

TRIA-HERANCA: REGISTRO | arquivos: app/core/tests/test_medida_turno_do_par.py | prova: app/core/tests/test_medida_turno_do_par.py:569

## 03/12 20:10 · sessao d7da5f5693d4 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

A c16 contou **24 remoções de chave**, somando **−5.415 min**. São 16 dias da competência 10 (−3.436 min) e 8 da competência 11 (−1.979 min). As datas de setembro nas primeiras linhas pertencem à competência 10 do dump. A competência 12 não tem remoção nesse recorte. `r_dia_c16.md:23`, `dias.txt:3–23`, `dias.txt:34–42`, `dias.txt:44`.

| Competência | Dias de remoção da c16, por colab |
|---|---|
| 10/2026 | col42 08/10 e 15/10, col205 21/09, col258 28/09, 02/10 e 19/10, col259 14/10 e 15/10, col266 20/10, col349 07/10, col354 19/10, col368 21/09, col369 28/09, col655 30/09, col892 28/09, col905 16/10. `dias.txt:3–22`. |
| 11/2026 | col42 22/10, col327 10/11 e 14/11, col354 21/10, col655 21/10, col707 16/11, col892 09/11, col936 04/11. `dias.txt:23`, `dias.txt:34–42`. |

A extração A acrescenta **11 inclusões de chave** dos mesmos colabs, com +646 min na competência 10, +423 na 11 e +164 na 12. Assim, A fecha em **35 dias e −4.182 min**. Os 9 pares do aval somam **10 dias e +1.442 min**, com dois dias de col622 na competência 11. O universo da sonda fecha em **45 dias**. `dias.txt:2–46`, `r_dia_c16.md:7–10`, `app/docs/PROMPTS.md:3442`.

A sintaxe e `carregar_dias()` foram conferidas em memória, inclusive a falha ao retirar uma linha. `dias.txt:2–46`. A execução na árvore da obra, os vereditos e a causa por dia ficam **[nao verificado]**. O envelope monta `SONDA_ARVORE` somente para leitura, e o relato identifica a árvore usada na c15. `bin/sonda_leitura.sh:226–240`, `app/docs/RELATO.md:280`.

`DEVIDO_ANTES` sai com `motivo=bug_efeito_colateral`. Se a ata reproduzir o valor do diff da obra enquanto a grade viva reproduzir o antes, a hipótese é divergência na projeção da ata. Se o abono sumir e a ata da parcial estiver sem o campo de abono, a sonda aponta a hipótese já registrada na obra. A confirmação de cada causa depende da execução. `app/docs/PROMPTS.md:3442`, `app/folha/export.py:329`, `app/escala/services/leitor_celula.py:350`, `app/docs/RELATO.md:36`, `app/docs/PROMPTS.md:3411`.

| Import | Arquivo:linha |
|---|---|
| `datetime`, `json`, `sys`, `ExitStack`, `SimpleNamespace` | `sonda_c18.py:1–5` |
| `django.db.connection`, `django.db.models.Q`, `django.utils.timezone` | `sonda_c18.py:7–9`, `app/ponto/turnos.py:2844`, `app/escala/utils.py:1368` |
| `Colaborador` | `app/colaboradores/models.py:283` |
| `CelulaDia` | `app/escala/models.py:1646`, `app/escala/models.py:1683` |
| `_marcar_ausencias`, `montar_grade_prevista_periodo_por_turno` | `app/escala/utils.py:1195`, `app/escala/utils.py:1322`. Os locais específicos da candidata seguem o anexo `sonda_c18.py` e ficam [nao verificado]. |
| `Ausencia`, `TipoAusencia` | `app/ponto/models.py:663`, `app/ponto/models.py:565` |
| `_dia_das_batidas_puro`, `_q_cobertura`, `batidas_apuraveis` | `app/ponto/turnos.py:3034`, `app/ponto/turnos.py:2842`, `app/ponto/turnos.py:2941` |
| `limites_da_parcial_no_dia` | `app/docs/RELATO.md:280`, `app/docs/RELATO.md:648`. Linha da definição na candidata [nao verificado]. |

=== SONDA.PY ===
import datetime
import json
import sys
from contextlib import ExitStack
from types import SimpleNamespace

from django.db import connection
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador
from escala.models import CelulaDia
from escala.utils import _marcar_ausencias, montar_grade_prevista_periodo_por_turno
from ponto.models import Ausencia, TipoAusencia
from ponto.turnos import (
    _dia_das_batidas_puro, _q_cobertura, batidas_apuraveis, limites_da_parcial_no_dia,
)

# (classe, colab, data ISO, antes_min, obra_min, fonte). None = chave ausente.
DIAS = (
    ("A", 42, "2026-10-01", None, 217, "dias.txt:2"),
    ("A", 42, "2026-10-08", 240, None, "dias.txt:3"),
    ("A", 42, "2026-10-09", None, 210, "dias.txt:4"),
    ("A", 42, "2026-10-15", 214, None, "dias.txt:5"),
    ("A", 205, "2026-09-21", 71, None, "dias.txt:6"),
    ("A", 258, "2026-09-28", 86, None, "dias.txt:7"),
    ("A", 258, "2026-10-02", 119, None, "dias.txt:8"),
    ("A", 258, "2026-10-05", None, 84, "dias.txt:9"),
    ("A", 258, "2026-10-16", None, 60, "dias.txt:10"),
    ("A", 258, "2026-10-19", 143, None, "dias.txt:11"),
    ("A", 259, "2026-09-30", None, 75, "dias.txt:12"),
    ("A", 259, "2026-10-14", 88, None, "dias.txt:13"),
    ("A", 259, "2026-10-15", 96, None, "dias.txt:14"),
    ("A", 266, "2026-10-20", 242, None, "dias.txt:15"),
    ("A", 349, "2026-10-07", 83, None, "dias.txt:16"),
    ("A", 354, "2026-10-19", 480, None, "dias.txt:17"),
    ("A", 368, "2026-09-21", 66, None, "dias.txt:18"),
    ("A", 369, "2026-09-28", 420, None, "dias.txt:19"),
    ("A", 655, "2026-09-30", 114, None, "dias.txt:20"),
    ("A", 892, "2026-09-28", 314, None, "dias.txt:21"),
    ("A", 905, "2026-10-16", 660, None, "dias.txt:22"),
    ("A", 42, "2026-10-22", 307, None, "dias.txt:23"),
    ("PAR", 204, "2026-11-11", None, 80, "dias.txt:24"),
    ("PAR", 222, "2026-10-28", None, 240, "dias.txt:25"),
    ("A", 258, "2026-10-23", None, 60, "dias.txt:26"),
    ("A", 258, "2026-10-26", None, 60, "dias.txt:27"),
    ("A", 258, "2026-10-30", None, 101, "dias.txt:28"),
    ("A", 258, "2026-11-06", None, 100, "dias.txt:29"),
    ("A", 258, "2026-11-09", None, 102, "dias.txt:30"),
    ("PAR", 288, "2026-10-30", None, 185, "dias.txt:31"),
    ("PAR", 298, "2026-10-31", None, 146, "dias.txt:32"),
    ("PAR", 307, "2026-11-06", None, 180, "dias.txt:33"),
    ("A", 327, "2026-11-10", 109, None, "dias.txt:34"),
    ("A", 327, "2026-11-14", 95, None, "dias.txt:35"),
    ("A", 354, "2026-10-21", 116, None, "dias.txt:36"),
    ("PAR", 622, "2026-11-11", None, 200, "dias.txt:37"),
    ("PAR", 622, "2026-11-19", None, 200, "dias.txt:38"),
    ("A", 655, "2026-10-21", 101, None, "dias.txt:39"),
    ("A", 707, "2026-11-16", 432, None, "dias.txt:40"),
    ("A", 892, "2026-11-09", 343, None, "dias.txt:41"),
    ("A", 936, "2026-11-04", 476, None, "dias.txt:42"),
    ("PAR", 991, "2026-11-17", None, 84, "dias.txt:43"),
    ("A", 354, "2026-12-01", None, 164, "dias.txt:44"),
    ("PAR", 371, "2026-11-27", None, 37, "dias.txt:45"),
    ("PAR", 504, "2026-12-01", None, 90, "dias.txt:46"),
)
ESPERADO = {"A": (35, -4182), "PAR": (10, 1442)}  # dias.txt:2–46
VEREDITOS = ("DEVIDO_OBRA", "DEVIDO_ANTES", "NAO_SEI")
UM_DIA = datetime.timedelta(days=1)


def carregar_dias():
    dias = []
    chaves = set()
    contagens = dict.fromkeys(ESPERADO, 0)
    deltas = dict.fromkeys(ESPERADO, 0)
    for numero, (classe, cid, data, antes, obra, fonte) in enumerate(DIAS, start=2):
        dia = datetime.date.fromisoformat(data)
        chave = (cid, dia)
        if (classe not in ESPERADO or chave in chaves or fonte != f"dias.txt:{numero}"
                or (antes or 0) == (obra or 0)
                or any(v is not None and (type(v) is not int or v < 0) for v in (antes, obra))):
            raise ValueError(f"DIAS: registro invalido ou repetido em {fonte}: colab={cid} data={dia}")
        chaves.add(chave)
        contagens[classe] += 1
        deltas[classe] += (obra or 0) - (antes or 0)
        dias.append((classe, cid, dia, antes, obra, fonte))
    observado = {c: (contagens[c], deltas[c]) for c in ESPERADO}
    if len(dias) != 45 or observado != ESPERADO:
        raise RuntimeError(
            f"DIAS diverge de dias.txt:2–46: dias={len(dias)} esperado=45; "
            f"(contagem, delta_min) observado={observado} esperado={ESPERADO}"
        )
    return dias


def meia_noite(dia):
    return timezone.make_aware(datetime.datetime.combine(dia, datetime.time.min))


def local(instante):
    return timezone.localtime(instante).isoformat() if instante is not None else None


def minutos(centesimos):
    return "NA" if centesimos is None else f"{centesimos / 100:.2f}"


def periodo(a, limites):
    fim = a["data_fim"]
    if limites is not None:
        fim = max(fim or a["data"], a["data"] + UM_DIA * (limites[1] // 1440))
    elif fim is None and a["tipo"] not in Ausencia.TIPOS_EM_ABERTO:
        fim = a["data"]
    return {
        "data_inicio": a["data"], "hora_inicio": a["hora_ini"], "data_fim": fim,
        "hora_fim": a["hora_fim"], "data_fim_cadastro": a["data_fim"],
    }


def grade_do_dia(colab, dia, batidas, agora):
    dados = {"origens": (), "bordas": None}
    codigo_grade = montar_grade_prevista_periodo_por_turno.__code__

    def inspecionar(frame, evento, retorno):
        if evento != "return":
            return
        valores = frame.f_locals
        if frame.f_code is _marcar_ausencias.__code__:
            por_dia = valores.get("parciais_com_ponta") or {}
            dados["origens"] = tuple(a.pk for a, _ in por_dia.get(dia, ()))
        elif frame.f_code is codigo_grade and retorno is not None:
            previstos = valores.get("_trechos_previstos")
            dados["previstos"] = None if previstos is None else previstos.get(dia, ())
            dados["turnos"] = valores["_turnos_juiz"]
            dados["realizado_do_dia"] = valores["realizado_do_dia"]
        elif frame.f_back is not None and frame.f_back.f_code is codigo_grade:
            realizado = frame.f_back.f_locals.get("realizado_do_dia")
            if (frame.f_code is getattr(realizado, "__code__", None)
                    and valores.get("data") == dia and valores.get("bordas") is not None):
                dados["bordas"] = tuple(valores["bordas"])

    # Janela de julgamento para um dia com a cabeca D+1. app/ponto/services/cartorio.py:1188–1210
    with ExitStack() as pilha:
        pilha.callback(sys.setprofile, sys.getprofile())
        sys.setprofile(inspecionar)
        grade = montar_grade_prevista_periodo_por_turno(
            colab, batidas, dias=2, ref=dia + UM_DIA, agora=agora,
        )
    dados["dia"] = grade["dias"][1]
    return dados


def sondar(cid, dia, antes, obra, agora):
    colab = Colaborador.objects.filter(pk=cid).first()
    if colab is None:
        return None, "NAO_SEI", "colaborador_ausente", {}
    cel = CelulaDia.objects.filter(colaborador_id=cid, data=dia).values(
        "pk", "trabalha", "dna", "ata", "julgada_em",
    ).first() or {}
    ata = cel.get("ata") or {}
    marcos = CelulaDia.marcos_presentes((cel.get("dna") or {}).get("marcos"))
    batidas = [
        SimpleNamespace(**b)
        for b in batidas_apuraveis(colab, meia_noite(dia - UM_DIA))
        .filter(timestamp__lt=meia_noite(dia + 3 * UM_DIA))
        .values("pk", "timestamp", "tipo", "is_intervalo")
    ]
    vivo = grade_do_dia(colab, dia, batidas, agora)
    linha = vivo["dia"]
    tipo_dia = linha["tipo_dia"]
    trechos = vivo["previstos"]
    ids_vivos = (set(vivo["origens"]) | {linha.get("ausencia_id")}) - {None}
    ids = (ids_vivos | {ata.get("ausencia_id")}) - {None}
    ausencias = list(Ausencia.objects.filter(colaborador_id=cid).filter(
        _q_cobertura(dia - UM_DIA, dia + UM_DIA) | Q(pk__in=ids),
    ).order_by("data", "pk").values(
        "pk", "tipo", "status", "data", "data_fim", "hora_ini", "hora_fim",
        "minutos", "aprovado_por_id", "aprovada_em",
    ))
    tipos = {t["codigo"]: t for t in TipoAusencia.objects.filter(
        codigo__in={a["tipo"] for a in ausencias},
    ).values("codigo", "efeito", "ativo", "parcial")}
    registros = []
    for a in ausencias:
        tipo = tipos.get(a["tipo"], {})
        limites = limites_da_parcial_no_dia(SimpleNamespace(**a))
        registros.append({
            "id": a["pk"], "tipo": a["tipo"], "efeito": tipo.get("efeito"),
            "tipo_ativo": tipo.get("ativo"), "tipo_aceita_parcial": tipo.get("parcial"),
            "status": a["status"], "aprovada": a["status"] == "aprovada",
            "tem_aprovador": a["aprovado_por_id"] is not None, "aprovada_em": local(a["aprovada_em"]),
            "periodo": periodo(a, limites), "limites_min": limites, "minutos_declarados": a["minutos"],
        })

    aberto = linha.get("realizado_turno_aberto")
    realizado = linha.get("minutos_realizados")
    previsto = linha.get("minutos_previstos")
    bordas = vivo["bordas"]
    if bordas is None and realizado and not aberto:
        bordas = []
        vivo["realizado_do_dia"](colab, dia, turnos=vivo["turnos"], bordas=bordas)
    saida = max(bordas) if bordas and not aberto else None
    saida_antecipada = None
    if saida is not None and trechos:
        saida_antecipada = round(sum(
            max(0, (fim - max(ini, saida)).total_seconds()) for ini, fim in trechos
        ) / 60, 2)
    alocacao = _dia_das_batidas_puro(vivo["turnos"], batidas)
    saldo = None if previsto is None or realizado is None else max(0, previsto - realizado)
    valor = linha.get("minutos_abonados")
    evidencia = {
        "fonte_regra": f"app/escala/utils.py:{montar_grade_prevista_periodo_por_turno.__code__.co_firstlineno}",
        "ausencias": registros, "parciais_atribuidas": vivo["origens"],
        "ausencia_id_grade": linha.get("ausencia_id"), "cobertura_parcial": linha.get("cobertura_parcial"),
        "ata": {"ausencia_id": ata.get("ausencia_id"), "minutos_abonados": ata.get("minutos_abonados"),
                "chave_abono": "minutos_abonados" in ata, "julgada_em": local(cel.get("julgada_em"))},
        "previsto": {"trabalha": cel.get("trabalha"), "marcos_dna": marcos, "minutos_grade": previsto,
                     "minutos_lavrados": ata.get("minutos_previstos"),
                     "trechos_grade": None if trechos is None else [[local(i), local(f)] for i, f in trechos]},
        "batidas": [[b.tipo, local(b.timestamp), b.is_intervalo] for b in batidas if alocacao[b.pk] == dia],
        "tipo_dia": tipo_dia, "realizado_min": realizado, "turno_aberto": aberto,
        "saida_real": local(saida), "saida_antecipada_min": saida_antecipada,
        "saldo_jornada_min": saldo, "abono_grade_min": valor,
        "chave_abono_grade": "minutos_abonados" in linha,
        "antes_chave": antes is not None, "obra_chave": obra is not None,
    }

    motivos = []
    if not cel:
        motivos.append("celula_ausente")
    if (tipo_dia == "trabalho" or previsto) and (
        not trechos or not {"hi", "hf"}.issubset(chave for _, chave, _ in marcos)
    ):
        motivos.append("previsto_sem_bordas")
    if ids_vivos - {a["id"] for a in registros}:
        motivos.append("ausencia_referenciada_ausente")
    vigentes = [a for a in registros if a["id"] in ids_vivos]
    if any(a["efeito"] is None for a in vigentes):
        motivos.append("efeito_do_tipo_ausente")
    if any(not a["aprovada"] for a in vigentes):
        motivos.append("ausencia_sem_aprovacao")
    if aberto:
        motivos.append("turno_aberto")
    elif realizado and saida is None:
        motivos.append("saida_do_juiz_indisponivel")

    # Fonte do valor: campo da grade viva. Guardas usam PROMPTS.md:3031 e CORTES.md:564.
    devido = None if valor is None else round(valor * 100)
    if tipo_dia == "ausencia" and not (linha.get("cobertura_parcial") or vivo["origens"]):
        motivos.append("ausencia_integral_fora_da_regra_da_parcial")
        devido = None
    elif valor is None and not ids_vivos and tipo_dia in ("trabalho", "folga"):
        devido = 0
    elif valor is None:
        motivos.append("abono_da_regra_indisponivel")
    elif valor > 0 and not any(
        a["aprovada"] and a["efeito"] == "abona" and a["limites_min"] is not None for a in vigentes
    ):
        motivos.append("abono_sem_parcial_paga_com_periodo")
    if devido is not None and (saldo is None or not 0 <= devido <= round(saldo * 100)):
        motivos.append("abono_fora_do_saldo_ou_saldo_indisponivel")

    if motivos:
        return devido, "NAO_SEI", ",".join(motivos), evidencia
    if devido == (obra or 0) * 100:
        return devido, "DEVIDO_OBRA", "grade_confere_obra", evidencia
    if devido == (antes or 0) * 100:
        evidencia["causa_provavel"] = "[nao verificado]"
        ata_min = ata.get("minutos_abonados")
        if ata_min is not None and round(ata_min * 100) == (obra or 0) * 100:
            evidencia["causa_provavel"] = "projecao_da_ata_diverge_da_grade_viva"
            evidencia["fonte_causa"] = "app/folha/export.py:329 app/escala/services/leitor_celula.py:350"
        elif obra is None and linha.get("cobertura_parcial") and ata and "minutos_abonados" not in ata:
            evidencia["causa_provavel"] = "ata_de_parcial_sem_campo_de_abono"
            evidencia["fonte_causa"] = "app/docs/RELATO.md:36 app/docs/PROMPTS.md:3411"
        return devido, "DEVIDO_ANTES", "bug_efeito_colateral", evidencia
    return devido, "NAO_SEI", "grade_diverge_dos_dois", evidencia


def main():
    dias = carregar_dias()
    if connection.settings_dict["NAME"] != "sombra" or connection.schema_name != "juliani":
        raise RuntimeError("A sonda requer o banco sombra e o schema juliani.")

    erros_sql = []

    def registrar_erro(tipo, erro, traceback):
        if erro is not None:
            erros_sql.append(erro)

    def somente_select(execute, sql, params, many, context):
        with ExitStack() as consulta:
            consulta.push(registrar_erro) [nao verificado]
            if many or not sql.lstrip().upper().startswith("SELECT "):
                raise RuntimeError("A sonda aceita somente consultas SELECT.")
            return execute(sql, params, many, context)

    grupos = ("C19", *ESPERADO)
    contagens = {g: dict.fromkeys(VEREDITOS, 0) for g in grupos}
    somas = {g: dict.fromkeys(VEREDITOS[:2], 0) for g in grupos}
    agora = timezone.now()
    with connection.execute_wrapper(somente_select):
        for classe, cid, dia, antes, obra, fonte in dias:
            devido, veredito, motivo, evidencia = sondar(cid, dia, antes, obra, agora)
            if erros_sql:
                raise erros_sql[0]
            for grupo in ("C19", classe):
                contagens[grupo][veredito] += 1
                if veredito in somas[grupo]:
                    somas[grupo][veredito] += devido
            prefixo = f"classe={classe} colab={cid} data={dia}"
            dados = json.dumps(evidencia, separators=(",", ":"), default=str)
            print(f"EVIDENCIA {prefixo} fonte={fonte} dados={dados}", flush=True)
            print(
                f"DIA {prefixo} antes_min={minutos((antes or 0) * 100)} "
                f"obra_min={minutos((obra or 0) * 100)} devido_min={minutos(devido)} "
                f"veredito={veredito} motivo={motivo}", flush=True,
            )
    for grupo in ("A", "PAR", "C19"):
        c, s = contagens[grupo], somas[grupo]
        print(
            f"ADJUDICA-{grupo}: obra_certa={c['DEVIDO_OBRA']} antes_certo={c['DEVIDO_ANTES']} "
            f"nao_sei={c['NAO_SEI']} min_obra={minutos(s['DEVIDO_OBRA'])} "
            f"min_antes={minutos(s['DEVIDO_ANTES'])}", flush=True,
        )


main()
=== FIM ===

SONDA-C19: pronta | dias=45 | prova: dias.txt:2–46

## 03/12 20:07 · sessao 63bfec0bbb26 · E4C-F5-82-FALTA · construtor · origem=Code

```diff
--- a/app/chamados/tests/test_e4c_f5_82_falta.py
+++ b/app/chamados/tests/test_e4c_f5_82_falta.py
@@ -11,5 +11,7 @@
     def test_RED_c24_disponibilidade_rele_a_eleita_sob_a_trava(self):
         chamado = self.chamado()
+        container = self.chamado()
         pergunta = self.pergunta(destino=chamado, resposta_colab='07:13', respondida_em=RESPOSTA_EM)
+        DisputaSupervisao.objects.filter(pk=pergunta.disputa_id).update(chamado=container)
         self.responder_por_ato(pergunta)
         em_memoria = DisputaSupervisao.objects.get(pk=pergunta.disputa_id)
```

O segundo chamado pertence ao mesmo colaborador. Vinculá-lo à disputa inclui a pergunta na carga do cartão de destino e permite que o teste chegue ao `assertTrue` antes de gravar o contador. `app/chamados/tests/cortes_f2_f9_apoio.py:65`, `app/chamados/services/fio.py:148`, `app/chamados/services/fio.py:343`, `app/chamados/tests/test_e4c_f5_82_falta.py:18`

**RED esperado com `MUT_C23_SELF_NA_ELEITA`.** Trocar `eleita.permite_correcao_no_cartao(...)` por `self.permite_correcao_no_cartao(...)` faz a regra usar a instância em memória, cujo contador ainda vale `0`. Sob a trava, a eleita relida tem contador `2`. O mutante retorna `True` e falha no `assertFalse`. `app/chamados/models.py:2473`, `app/chamados/models.py:2495`, `app/chamados/tests/test_e4c_f5_82_falta.py:24`, `app/chamados/tests/test_e4c_f5_82_falta.py:30`

Sintaxe conferida. Execução do teste e do mutante [nao verificado]. `app/chamados/tests/test_e4c_f5_82_falta.py:11`

C25: pronta | arquivos: app/chamados/tests/test_e4c_f5_82_falta.py | prova: app/chamados/tests/test_e4c_f5_82_falta.py:15

## 03/12 20:06 · sessao fb44e1bea642 · E4C-F5-82-FALTA · leitura · origem=Code

1. **FIXTURE.** A c24 (`282841f11`) adicionou o teste para matar `MUT_C23_SELF_NA_ELEITA`. A cura já está na c23 (`d82c43376`), que chama `eleita.permite_correcao_no_cartao(...)` na instância relida. A falha registrada ocorre na pré-condição da linha 16, antes de gravar o contador `2` e entrar no bloco sob a trava. `wt_log.txt:1`, `wt_log.txt:2`, `app/chamados/models.py:2495`, `app/chamados/tests/test_e4c_f5_82_falta.py:16`

2. `_correcao_disponivel_no_fio` lê os cartões vinculados do colaborador, a disputa eleita e as perguntas carregadas para o cartão. A fixture preenche `chamado_destino` na pergunta e deixa `disputa.chamado_id` nulo. A eleição ainda encontra a disputa pelo destino, mas a carga de perguntas exclui disputas sem container. A lista da eleita fica vazia, e `bool(perguntas_da_disputa)` devolve `False` mesmo com a resposta gravada. `app/chamados/models.py:2472`, `app/chamados/models.py:2479`, `app/chamados/models.py:2493`, `app/chamados/tests/cortes_f2_f9_apoio.py:77`, `app/chamados/services/fio.py:148`, `app/chamados/services/fio.py:178`, `app/chamados/services/fio.py:329`

3. A fixture contraria o comportamento já coberto pelo teste de disputa sem container, que confirma a eleição com a lista de perguntas vazia. Passagem no `--only` e efeito de ordem ou estado compartilhado seguem [nao verificado]. `app/chamados/tests/test_e4c_f5_82_render_le_o_juiz.py:170`

4. Em `app/chamados/tests/test_e4c_f5_82_falta.py:13`, dê à disputa da fixture um chamado-container distinto do destino, do mesmo colaborador, e confira `True` antes da gravação e `False` sob a trava após o contador chegar a `2`, conforme `app/chamados/tests/test_e4c_f5_82_falta.py:16` e `app/chamados/tests/test_e4c_f5_82_falta.py:22`.

TRIA-E4C: FIXTURE | arquivos: app/chamados/tests/test_e4c_f5_82_falta.py | prova: app/chamados/services/fio.py:148

## 03/12 19:54 · sessao e8f816826415 · TELA-VOLTA-AO-CONTEXTO · construtor · origem=Code

**TELA-VOLTA-AO-CONTEXTO c3.** As seis ocorrências da LU3 passaram após a correção. O Ruff passou nos dois arquivos alterados e na raiz do app, com o `ruff.toml` da cópia. O diff ficou restrito aos dois arquivos de teste, com as asserções existentes preservadas. [e3_lu3_apoio.py:70](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/e3_lu3_apoio.py:70) · [test_e3_r3_c14_sem_banco.py:113](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_r3_c14_sem_banco.py:113) · [ruff.toml:4](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/ruff.toml:4) [nao verificado]

| Cura | Contraexemplo e mutante | Quem mais lê |
|---|---|---|
| A fixture LU3 carrega o `_filtros_de_volta` real no namespace do calendário. [e3_lu3_apoio.py:70](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/e3_lu3_apoio.py:70) | Removi essa linha em memória e reproduzi o RED dos quatro métodos, com **5 falhas e 1 erro**. M8 publicou `nao_sei` nos dois turnos, o recorte emitiu três avisos, C6 devolveu `None` nos dois instantes e a chamada direta levantou `NameError`. [test_e3_degrau_dono_e_porta.py:763](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_degrau_dono_e_porta.py:763) · [test_e3_degrau_dono_e_porta.py:800](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_degrau_dono_e_porta.py:800) · [calendario.py:866](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/colaboradores/services/calendario.py:866) | A tarefa do dia lê a oferta pela consulta plural. O parcial do calendário lê `filtros_volta` para os formulários da grade e do lote. [tarefa_do_dia.py:764](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/services/tarefa_do_dia.py:764) · [calendario_partial.html:67](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/colaboradores/calendario_partial.html:67) |
| Os dois laços do teste de navegação usam `alvo_`. [test_e3_r3_c14_sem_banco.py:113](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_r3_c14_sem_banco.py:113) · [test_e3_r3_c14_sem_banco.py:120](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_r3_c14_sem_banco.py:120) | Restaurei `alvo` em um laço por vez via stdin. Cada mutante voltou a acusar **F402** na linha do próprio laço. [test_e3_r3_c14_sem_banco.py:22](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_r3_c14_sem_banco.py:22) | `C2ResidualDecidirDizDecidir` chama o `alvo` importado. `test_ruff_zero` usa a saída do Ruff para verificar o contrato. [test_e3_r3_c14_sem_banco.py:133](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_r3_c14_sem_banco.py:133) · [test_contract_esmeril.py:22](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/tests/test_contract_esmeril.py:22) | [nao verificado]

**Resultado local.** A classe LU3 passou com **11 testes**, e o módulo C14 passou com **19**. O `test_ruff_zero` passou isolado com `unittest.TestCase` no lugar de `SimpleTestCase`; a execução pelo Django ficou pendente por falta de `django.test`. Na rodada ampliada de **94 testes**, o único erro foi no teste vizinho `test_consulta_default_preserva_em_lote_e_agora_atual`, por falta de `django.utils`. [test_e3_degrau_dono_e_porta.py:676](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_degrau_dono_e_porta.py:676) · [test_e3_r3_c14_sem_banco.py:3](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_r3_c14_sem_banco.py:3) · [test_contract_esmeril.py:9](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/tests/test_contract_esmeril.py:9) · [juizes.py:8](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/juizes.py:8) [nao verificado]

**Commit pendente.** O brief proíbe `git commit` e a sessão dá acesso somente de leitura a `.git`. A certificação fica com o Code e o opus. [LEIS.md:147](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/docs/LEIS.md:147) [nao verificado]

## 03/12 19:53 · sessao e10997a19eb1 · SITUACAO-LEITOR-CRU · leitura · origem=Code

| Condição | Valor lido | Passa/falha | Prova |
|---|---|---|---|
| `_eh_final` no primeiro prompt de `ae66e33648feec936` | O prompt diz `opus final NOVO e independente`. `_FINAL_RE` não encontra `final` na mesma linha que `leitura`, `verificacao`, `review` ou `revisao`. `_DESENHO_RE` também não casa. | **Falha decisiva.** `_eh_final=False` faz `_veredito_e_obra` retornar `(None, None)` no primeiro prompt. O agente fica fora de `selos`. | `agent-ae66e33648feec936.jsonl:1`, `bin/disjuntor.py:193`, `bin/disjuntor.py:613`, `bin/disjuntor.py:714`, `bin/disjuntor.py:963` |
| `_obra_de` no mesmo prompt | Avaliado isoladamente, retorna `SITUACAO-LEITOR-CRU`, lido de `Obra SITUACAO-LEITOR-CRU`. A varredura retorna antes dessa chamada. O `.meta.json` tem `agentType=verificador`. | Passa isoladamente. | `agent-ae66e33648feec936.jsonl:1`, `agent-ae66e33648feec936.meta.json:1`, `bin/disjuntor.py:185`, `bin/disjuntor.py:618`, `bin/disjuntor.py:714`, `bin/disjuntor.py:950` |
| `_candidata_solta` — selo de `a8e42cfb377df01af` | `REPROVADO`, `classe=ACHADO`, `opus=True` (`claude-opus-5-5`), `ts=2026-12-03T12:31:52.337Z` (`1796301112.337`), árvore `1d3f7f6f54efd523962c2d9e6ec1a7760e6ff7f5`. O primeiro prompt é final e identifica a obra. | Passa. | `agent-a8e42cfb377df01af.meta.json:1`, `agent-a8e42cfb377df01af.jsonl:1`, `agent-a8e42cfb377df01af.jsonl:125`, `bin/disjuntor.py:681`, `bin/disjuntor.py:1491` |
| `_candidata_solta` — selo de `a7b77bfc9fedbc29f` | `REPROVADO`, `classe=ACHADO`, `opus=True` (`claude-opus-5-5`), `ts=2026-12-03T19:54:11.557Z` (`1796327651.557`), árvore `e47a7416f72e689099a90239f70811480ff2ec3d`. O primeiro prompt é final e identifica a obra. Este `ts` é `ult`. | Passa. | `agent-a7b77bfc9fedbc29f.meta.json:1`, `agent-a7b77bfc9fedbc29f.jsonl:1`, `agent-a7b77bfc9fedbc29f.jsonl:90`, `bin/disjuntor.py:681`, `bin/disjuntor.py:1491`, `bin/disjuntor.py:1500` |
| Histórico completo e união das árvores reprovadas | O anexo informa `arvores_completas=True` e os dois prefixos. Os dois selos fornecem os OIDs integrais acima. | Passa com o histórico reconstruído. Os OIDs completos no JSON de estado estão [nao verificado]. | Anexo `fatos.md`, `bin/disjuntor.py:1028`, `bin/disjuntor.py:1047`, `bin/disjuntor.py:1495` |
| Aprovador fora de `fora_aprov` e sem reprovação própria | `ae66e33648feec936` é distinto dos dois reprovadores ativos e seus dois handbacks são `APROVADO`. Os campos `rearmado` e `liberado` do estado estão [nao verificado]. | Passa quanto às reprovações. A exclusão completa está [nao verificado]. | `agent-ae66e33648feec936.jsonl:72`, `agent-ae66e33648feec936.jsonl:78`, `bin/disjuntor.py:1494`, `bin/disjuntor.py:1503` |
| `ini > ult` | Primeiro registro `user` às `2026-12-03T22:46:56.908Z` (`1796338016.908`), posterior a `ult=1796327651.557`. O leitor retorna antes de atribuir `ini`. | Passaria se o prompt fosse reconhecido. | `agent-ae66e33648feec936.jsonl:1`, `bin/disjuntor.py:714`, `bin/disjuntor.py:718`, `bin/disjuntor.py:1511` |
| Primeiro `APROVADO` — `ts`, `opus` e `erro_bobo` | `ts=2026-12-03T22:47:53.287Z` (`1796338073.287`) `> ult`, `opus=True` (`claude-opus-5-5`). A linha `ERRO-BOBO SITUACAO-LEITOR-CRU arvore=6837513086ee14b8a99fc87824dbf9299613b41a` não tem `:`. Seu selo isolado dá `erro_bobo=None`. | Falha no formato desse handback. O leitor, se chegasse aos handbacks, guardaria o segundo `APROVADO`. | `agent-ae66e33648feec936.jsonl:72`, `bin/disjuntor.py:690`, `bin/disjuntor.py:737`, `bin/disjuntor.py:821` |
| Segundo `APROVADO` — mesma obra, `ts`, `opus` e `erro_bobo` | `ts=2026-12-03T22:48:25.259Z` (`1796338105.259`) `> ult`, `opus=True` (`claude-opus-5-5`). O selo isolado aceita `ERRO-BOBO SITUACAO-LEITOR-CRU: c11 refaz … arvore=6837513086ee14b8a99fc87824dbf9299613b41a`. Seria `apr`, com `k=2`, se o prompt passasse. | Passa isoladamente. A varredura não produz esse `apr`. | `agent-ae66e33648feec936.jsonl:78`, `bin/disjuntor.py:690`, `bin/disjuntor.py:737`, `bin/disjuntor.py:1508` |
| `_candidata_solta` — `aprs` não vazio | Sem o agente em `selos`, nenhum dos dois handbacks dele entra em `aprs`. Com os selos dos três transcripts citados, `aprs=[]` e a candidata é `None`. | **Falha.** `decide_b3` só encaminha uma candidata existente à prova Git. | `bin/disjuntor.py:963`, `bin/disjuntor.py:1399`, `bin/disjuntor.py:1462`, `bin/disjuntor.py:1502`, `bin/disjuntor.py:1513` |
| `_prova_solta` → `_solta_vale` — `provas`, `reps` e veto do histórico | Uma candidata com o segundo `APROVADO` teria uma prova e duas árvores ativas em `reps`. Os três OIDs são distintos. O veto exige verificar as árvores reprovadas e comparar seus caminhos com a aprovada fora de `app/docs/`. Os resultados dessas comparações estão [nao verificado]. | `provas` e `reps` estariam preenchidos. O veto está [nao verificado]. | `agent-a8e42cfb377df01af.jsonl:125`, `agent-a7b77bfc9fedbc29f.jsonl:90`, `agent-ae66e33648feec936.jsonl:78`, `bin/disjuntor.py:1018`, `bin/disjuntor.py:1079`, `bin/disjuntor.py:1093`, `bin/disjuntor.py:1527`, `bin/disjuntor.py:1962` |
| `_tree_da_obra` — aprovada `6837513086ee…` | `git rev-parse` registra a árvore de `5bfb8cb76`, e a worktree c11 aparece com esse HEAD. O registro de pouso tem `OBRA: SITUACAO-LEITOR-CRU`. O corpo completo do commit e a lista de todos os commits alcançáveis com a mesma árvore estão [nao verificado]. | [nao verificado] | `agent-ae66e33648feec936.jsonl:18`, `agent-ae66e33648feec936.jsonl:48`, `agent-ae66e33648feec936.jsonl:58`, `agent-ae66e33648feec936.jsonl:63`, `bin/disjuntor.py:1131`, `bin/disjuntor.py:1138` |
| `_tree_da_obra` — reprovada `1d3f7f6f54ef…` | O transcript liga a árvore a `90e4e083a` e registra `OBRA: SITUACAO-LEITOR-CRU` na mensagem desse commit. O alcance e a declaração de cada commit que carrega a árvore no momento da decisão estão [nao verificado]. | [nao verificado] | `agent-a8e42cfb377df01af.jsonl:17`, `agent-a8e42cfb377df01af.jsonl:18`, `bin/disjuntor.py:1131`, `bin/disjuntor.py:1138` |
| `_tree_da_obra` — reprovada `e47a7416f72e…` | `git rev-parse HEAD HEAD^{tree}` liga a árvore a `fdd9e1a78`. A saída de `%B` para esse commit foi filtrada para hashes e `LEI-AKITA`. A declaração `OBRA:` e o alcance no momento da decisão estão [nao verificado]. | [nao verificado] | `agent-a7b77bfc9fedbc29f.jsonl:17`, `agent-a7b77bfc9fedbc29f.jsonl:18`, `agent-a7b77bfc9fedbc29f.jsonl:24`, `agent-a7b77bfc9fedbc29f.jsonl:25`, `bin/disjuntor.py:1131`, `bin/disjuntor.py:1138` |
| Remédio permitido à sessão | A obra parada pode receber um novo verificador. Abrir um Opus independente com `OBRA: SITUACAO-LEITOR-CRU` e `LEITURA FINAL` no primeiro prompt. Se aprovar a volta curada, o verificador entrega `ERRO-BOBO SITUACAO-LEITOR-CRU: <motivo> arvore=<OID inteiro>`. A solta ainda depende da prova Git. | Via permitida. Resultado Git [nao verificado]. | `bin/disjuntor.py:193`, `bin/disjuntor.py:1093`, `bin/disjuntor.py:2072`, `bin/disjuntor.py:3106`, `.claude/agents/verificador.md:21` |

B3-SOLTA: falha=_eh_final(primeiro prompt de ae66e33648feec936) == False, logo o agente fica fora de selos e aprs fica vazio | remedio=abrir novo verificador Opus independente com OBRA e LEITURA FINAL no primeiro prompt e, se aprovar a volta curada, colher ERRO-BOBO com motivo e arvore inteira para a prova Git

## 03/12 19:49 · sessao 3aaa68e7e2dd · TELA-VOLTA-AO-CONTEXTO · leitura · origem=Code

A base da TELA antecede o pouso do RESOLVER, mas a chamada a `_filtros_de_volta` reproduziu em memória os cinco `FAIL` e o `ERROR` do calendário. Os quatro métodos passaram na cópia e voltaram a passar com um dublê do helper no namespace da fixture. [RELATO.md:248](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/docs/RELATO.md:248) [RELATO.md:257](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/docs/RELATO.md:257) [e4_catracas.py:8](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/chamados/tests/e4_catracas.py:8) [e3_lu3_apoio.py:59](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/chamados/tests/e3_lu3_apoio.py:59)

| Teste | Classe a/b/c | Prova | Cura proposta | [nao verificado]
|---|---|---|---|
| `test_nao_perguntado_intencional_preserva_o_juiz_da_oferta` | **a** | A chamada direta expõe o `NameError` em `colaboradores/services/calendario.py:866` do job. A fixture compila `contexto_calendario` isoladamente e o namespace precisa receber o helper. `falhas.txt:7881` e `falhas.txt:7898`. [e3_lu3_apoio.py:59](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/chamados/tests/e3_lu3_apoio.py:59) [e4_apoio.py:8](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/chamados/tests/e4_apoio.py:8) | Carregar `_filtros_de_volta` e suas dependências na fixture LU3. |
| `test_M8_carga_inteira_nao_engole_relogio` (`turno_aberto=False`) | **a** | A consulta plural captura a exceção e devolve `None`. A tarefa publica `('nao_sei', None, None)`. `falhas.txt:7949`. [calendario.py:194](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/colaboradores/services/calendario.py:194) [tarefa_do_dia.py:787](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/chamados/services/tarefa_do_dia.py:787) [tarefa_do_dia.py:821](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/chamados/services/tarefa_do_dia.py:821) | Corrigir o namespace da fixture LU3. |
| `test_M8_carga_inteira_nao_engole_relogio` (`turno_aberto=True`) | **a** | O turno aberto percorre a mesma consulta plural e recebe o mesmo `None`. `falhas.txt:7981`. [test_e3_degrau_dono_e_porta.py:769](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/chamados/tests/test_e3_degrau_dono_e_porta.py:769) [calendario.py:200](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/colaboradores/services/calendario.py:200) | Corrigir o namespace da fixture LU3. |
| `test_RED_resolver_dia_recorta_devolucao_antes_de_reduzir` | **a** | O teste consulta três instantes. Cada chamada cai no `except` que emite o aviso do anexo, totalizando três avisos. `falhas.txt:8008`. [test_e3_degrau_dono_e_porta.py:846](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/chamados/tests/test_e3_degrau_dono_e_porta.py:846) [calendario.py:202](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/colaboradores/services/calendario.py:202) | Corrigir o namespace da fixture LU3. |
| `test_resolver_dia_so_e_bloqueado_por_c6_com_resposta_ate_agora` (`segundos=0`) | **a** | A consulta devolve `None` pelo caminho de exceção. A asserção espera `False`. `falhas.txt:8014`. [calendario.py:203](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/colaboradores/services/calendario.py:203) [test_e3_degrau_dono_e_porta.py:806](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/chamados/tests/test_e3_degrau_dono_e_porta.py:806) | Corrigir o namespace da fixture LU3. |
| `test_resolver_dia_so_e_bloqueado_por_c6_com_resposta_ate_agora` (`segundos=1`) | **a** | A mesma exceção devolve `None` no subteste que espera `True`. O resultado consta no traceback da asserção em `chamados/tests/test_e3_degrau_dono_e_porta.py:806` do job. [calendario.py:203](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/colaboradores/services/calendario.py:203) [test_e3_degrau_dono_e_porta.py:810](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/chamados/tests/test_e3_degrau_dono_e_porta.py:810) | Corrigir o namespace da fixture LU3. |
| `test_ruff_zero` | **a, provável** | **F402** em `app/chamados/tests/test_e3_r3_c14_sem_banco.py:113:22` no job. A variável de laço `alvo` sombreia o import da linha 22. A cópia usa `alvo_` nesse teste de navegação, e a inteira anterior da TELA não lista Ruff entre as falhas. A atribuição ao diff exato da TELA fica [nao verificado]. [test_contract_esmeril.py:23](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/core/tests/test_contract_esmeril.py:23) [test_e3_r3_c14_sem_banco.py:81](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/chamados/tests/test_e3_r3_c14_sem_banco.py:81) [RELATO.md:229](/home/ronald/codex_ws/e07173f150d15554975978e4c8cf6235311f9520/app/docs/RELATO.md:229) | Renomear a variável de laço para `alvo_`, como na cópia. |

TRIAGEM-TELA: obra=7 base=0 ambiente=0 | proximo=curar na obra

## 03/12 19:43 · sessao b179c234d63c · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

O anexo identifica **24 colab-dias, 15 IDs e redução de 5.415,00 min**. As datas, os valores diários de ANTES e OBRA e as linhas de origem de cada par estão **[nao verificado]**. A sonda recebe esses dados em `DIAS` e confere a contagem, os IDs e a redução total antes de consultar a sombra. `r_dia_c16.md:23`; `app/docs/RELATO.md:224,252`; `sonda.py:25,31`.

O `devido_min` vem da grade da obra `a558b4740`, que chama o juiz da ponta coberta e aplica o teto do saldo da jornada. `saida_antecipada_min` mostra os minutos de trabalho previstos após a saída apurada, antes do abono. `min_obra` e `min_antes` somam os minutos devidos dos casos adjudicados a cada lado. `app/docs/PROMPTS.md:3031`; `app/docs/CORTES.md:564`; `app/escala/utils.py:2145,2161`; `sonda.py:164,228`.

`SONDA_ARVORE` seleciona a árvore da obra. A sonda restringe o SQL a `SELECT`. O lançador provisiona a role e grava a própria trilha. A execução na sombra está **[nao verificado]**. `bin/sonda_leitura.sh:126,140,232,239,248`; `sonda.py:211`.

=== SONDA.PY ===
import datetime
import json
import sys
from contextlib import ExitStack
from types import SimpleNamespace

from django.db import connection
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador
from escala.models import CelulaDia
from escala.utils import _marcar_ausencias, montar_grade_prevista_periodo_por_turno
from ponto.models import Ausencia, TipoAusencia
from ponto.turnos import (
    _dia_das_batidas_puro, _q_cobertura, batidas_apuraveis, limites_da_parcial_no_dia,
)


# r_dia_c16.md:23; app/docs/RELATO.md:224,252.
COLABS_A = {42, 205, 258, 259, 266, 327, 349, 354, 368, 369, 655, 707, 892, 905, 936}
# Cada tupla: (pk, data ISO, antes_cent, obra_cent, linha_comparacao,
#              linha_antes_wrapper, linha_obra_wrapper).
# Valores em centésimos de minuto. None em obra_cent indica chave ausente.
DIAS = (
    # As linhas individuais dos dumps e do comparativo estão [nao verificado].
)
UM_DIA = datetime.timedelta(days=1)


def carregar_dias():
    dias = []
    for cid, data, antes, obra, l_cmp, l_antes, l_obra in DIAS:
        dia = datetime.date.fromisoformat(data)
        obra_min = 0 if obra is None else obra
        if not 0 <= obra_min < antes or min(l_cmp, l_antes, l_obra) < 1:
            raise ValueError(f"Linha da classe A invalida: colab={cid} data={dia}")
        dias.append((cid, dia, antes, obra_min, obra is not None, l_cmp, l_antes, l_obra))
    if (len(dias) != 24 or len({(d[0], d[1]) for d in dias}) != 24
            or {d[0] for d in dias} != COLABS_A
            or sum(d[2] - d[3] for d in dias) != 541500):
        raise RuntimeError("DIAS precisa dos 24 pares da classe A, com reducao total de 5415.00 min.")
    return sorted(dias)


def meia_noite(dia):
    return timezone.make_aware(datetime.datetime.combine(dia, datetime.time.min))


def local(instante):
    return timezone.localtime(instante).isoformat() if instante is not None else None


def compacto(valor):
    return json.dumps(valor, separators=(",", ":"), default=str)


def minutos(centesimos):
    return "NA" if centesimos is None else f"{centesimos / 100:.2f}"


def periodo(a):
    limites = limites_da_parcial_no_dia(SimpleNamespace(**a))
    fim = a["data_fim"]
    if limites is not None:
        fim = max(fim or a["data"], a["data"] + UM_DIA * (limites[1] // 1440))
    elif fim is None and a["tipo"] not in Ausencia.TIPOS_EM_ABERTO:
        fim = a["data"]
    return {
        "data_inicio": a["data"], "hora_inicio": a["hora_ini"], "data_fim": fim,
        "hora_fim": a["hora_fim"], "data_fim_cadastro": a["data_fim"],
    }


def grade_do_dia(colab, dia, batidas, agora):
    dados = {}

    def inspecionar(frame, evento, retorno):
        if evento != "return" or retorno is None:
            return
        if frame.f_code is _marcar_ausencias.__code__:
            origens = frame.f_locals["parciais_com_ponta"].get(dia, ())
            dados["origens"] = [a.pk for a, _ in origens]
        elif frame.f_code is montar_grade_prevista_periodo_por_turno.__code__:
            valores = frame.f_locals
            dados["previstos"] = valores["_trechos_previstos"].get(dia, ())
            dados["turnos"] = valores["_turnos_juiz"]
            dados["realizado_do_dia"] = valores["realizado_do_dia"]
            dados["bordas"] = valores["bordas_realizadas"]
            dados["coberto"] = valores["coberto"] if dados["bordas"] is not None else None

    # app/ponto/services/cartorio.py:1192,1207,1208,1213.
    with ExitStack() as pilha:
        pilha.callback(sys.setprofile, sys.getprofile())
        sys.setprofile(inspecionar)
        grade = montar_grade_prevista_periodo_por_turno(
            colab, batidas, dias=2, ref=dia + UM_DIA, agora=agora,
        )
    dados["dia"] = grade["dias"][1]
    return dados


def sondar(cid, dia, antes, obra, agora):
    colab = next(iter(Colaborador.objects.filter(pk=cid)), None)
    if colab is None:
        return None, "NAO_SEI", "colaborador_ausente", {}
    celula = next(iter(CelulaDia.objects.filter(colaborador_id=cid, data=dia).values(
        "pk", "trabalha", "dna", "ata", "julgada_em",
    )), None)
    cel = celula or {}
    ata = cel.get("ata") or {}
    marcos = CelulaDia.marcos_presentes((cel.get("dna") or {}).get("marcos"))
    batidas = [
        SimpleNamespace(**b)
        for b in batidas_apuraveis(colab, meia_noite(dia - UM_DIA))
        .filter(timestamp__lt=meia_noite(dia + 3 * UM_DIA))
        .values("pk", "timestamp", "tipo", "is_intervalo")
    ]
    vivo = grade_do_dia(colab, dia, batidas, agora)
    linha = vivo["dia"]
    trechos = vivo["previstos"]
    ids_vivos = (set(vivo["origens"]) | {linha.get("ausencia_id")}) - {None}
    ids = (ids_vivos | {ata.get("ausencia_id")}) - {None}
    ausencias = list(Ausencia.objects.filter(colaborador_id=cid).filter(
        _q_cobertura(dia, dia) | Q(pk__in=ids),
    ).values("pk", "tipo", "status", "data", "data_fim", "hora_ini", "hora_fim",
             "minutos", "aprovado_por_id", "aprovada_em"))
    tipos = {t["codigo"]: t for t in TipoAusencia.objects.filter(
        codigo__in={a["tipo"] for a in ausencias},
    ).values("codigo", "efeito", "ativo", "parcial")}

    motivos = []
    if celula is None:
        motivos.append("celula_ausente")
    if linha["tipo_dia"] == "trabalho" and (
        not trechos or not {"hi", "hf"}.issubset(chave for _, chave, _ in marcos)
    ):
        motivos.append("previsto_sem_bordas")
    if ids - {a["pk"] for a in ausencias}:
        motivos.append("ausencia_referenciada_ausente")
    if any(a["tipo"] not in tipos for a in ausencias):
        motivos.append("efeito_do_tipo_ausente")
    if any(a["pk"] in ids_vivos and (
        a["status"] != "aprovada" or a["aprovado_por_id"] is None or a["aprovada_em"] is None
    ) for a in ausencias):
        motivos.append("aprovacao_sem_trilha")
    if linha.get("realizado_turno_aberto"):
        motivos.append("turno_aberto")

    registros = [{
        "id": a["pk"], "tipo": a["tipo"], "efeito": tipos.get(a["tipo"], {}).get("efeito"),
        "tipo_ativo": tipos.get(a["tipo"], {}).get("ativo"),
        "tipo_aceita_parcial": tipos.get(a["tipo"], {}).get("parcial"),
        "status": a["status"], "aprovada": a["status"] == "aprovada",
        "tem_aprovador": a["aprovado_por_id"] is not None, "aprovada_em": local(a["aprovada_em"]),
        "periodo": periodo(a), "minutos_declarados": a["minutos"],
    } for a in sorted(ausencias, key=lambda a: (a["data"], a["pk"]))]
    alocacao = _dia_das_batidas_puro(vivo["turnos"], batidas)
    bordas = vivo["bordas"]
    if bordas is None and trechos and linha.get("minutos_realizados"):
        bordas = []
        vivo["realizado_do_dia"](colab, dia, turnos=vivo["turnos"], bordas=bordas)
    saida = max(bordas) if bordas and not linha.get("realizado_turno_aberto") else None
    saida_antecipada = None
    if saida is not None and trechos:
        saida_antecipada = round(sum(
            max(0, (fim - max(ini, saida)).total_seconds()) for ini, fim in trechos
        ) / 60, 2)
    evidencia = {
        "ausencias": registros, "parciais_atribuidas": vivo["origens"],
        "ausencia_id_grade": linha.get("ausencia_id"),
        "ata": {"ausencia_id": ata.get("ausencia_id"), "minutos_abonados": ata.get("minutos_abonados"),
                "julgada_em": local(cel.get("julgada_em"))},
        "previsto": {"trabalha": cel.get("trabalha"), "marcos": marcos,
                     "trechos": [[local(ini), local(fim)] for ini, fim in trechos],
                     "minutos": linha.get("minutos_previstos")},
        "batidas": [[b.tipo, local(b.timestamp), b.is_intervalo] for b in batidas if alocacao[b.pk] == dia],
        "tipo_dia": linha["tipo_dia"], "realizado_min": linha.get("minutos_realizados"),
        "saida_real": local(saida), "saida_antecipada_min": saida_antecipada,
        "ponta_coberta_min": vivo["coberto"], "abono_grade_min": linha.get("minutos_abonados"),
    }

    # A grade aplica o juiz da ponta e o teto (app/escala/utils.py:2155,2161).
    # A rubrica lê o campo explícito quando presente (app/ponto/services/dia_pago.py:423,431).
    valor = linha.get("minutos_abonados")
    if valor is None and linha["tipo_dia"] == "ausencia" and not linha.get("cobertura_parcial"):
        motivos.append("ausencia_integral_fora_da_regra_da_parcial")
        devido = None
    else:
        devido = round((valor or 0) * 100)
    if motivos:
        return devido, "NAO_SEI", ",".join(motivos), evidencia
    if devido == obra:
        return devido, "DEVIDO_OBRA", "grade_confere_obra", evidencia
    if devido == antes:
        return devido, "DEVIDO_ANTES", "grade_confere_antes", evidencia
    return devido, "NAO_SEI", "grade_diverge_dos_dois", evidencia


def main():
    dias = carregar_dias()
    if connection.settings_dict["NAME"] != "sombra" or connection.schema_name != "juliani":
        raise RuntimeError("A sonda requer o banco sombra e o schema juliani.")

    erros_sql = []

    def registrar_erro(tipo, erro, traceback):
        if erro is not None:
            erros_sql.append(erro)

    def somente_select(execute, sql, params, many, context):
        with ExitStack() as consulta:
            consulta.push(registrar_erro) [nao verificado]
            if many or not sql.lstrip().upper().startswith("SELECT "):
                raise RuntimeError("A sonda aceita somente consultas SELECT.")
            return execute(sql, params, many, context)

    contagem = dict.fromkeys(("DEVIDO_OBRA", "DEVIDO_ANTES", "NAO_SEI"), 0)
    somas = dict.fromkeys(("DEVIDO_OBRA", "DEVIDO_ANTES"), 0)
    agora = timezone.now()
    with connection.execute_wrapper(somente_select):
        for cid, dia, antes, obra, chave_obra, l_cmp, l_antes, l_obra in dias:
            devido, veredito, motivo, evidencia = sondar(cid, dia, antes, obra, agora)
            if erros_sql:
                raise erros_sql[0]
            contagem[veredito] += 1
            if veredito in somas:
                somas[veredito] += devido
            prefixo = f"colab={cid} data={dia}"
            print(f"EVIDENCIA {prefixo} comparacao.txt:{l_cmp} antes.wrapper:{l_antes} "
                  f"obra.wrapper:{l_obra} obra_chave={int(chave_obra)} dados={compacto(evidencia)}", flush=True)
            print(f"DIA {prefixo} antes_min={minutos(antes)} obra_min={minutos(obra)} "
                  f"devido_min={minutos(devido)} veredito={veredito} motivo={motivo}", flush=True)
    print(f"ADJUDICA-A: obra_certa={contagem['DEVIDO_OBRA']} antes_certo={contagem['DEVIDO_ANTES']} "
          f"nao_sei={contagem['NAO_SEI']} min_obra={minutos(somas['DEVIDO_OBRA'])} "
          f"min_antes={minutos(somas['DEVIDO_ANTES'])}", flush=True)


main()
=== FIM ===

| import | arquivo:linha |
|---|---|
| `datetime`, `json`, `sys`, `ExitStack`, `SimpleNamespace` | `sonda_c15.py:8–12` |
| `connection`, `Q`, `timezone` | `sonda_c15.py:14–16` |
| `Colaborador` | `app/colaboradores/models.py:283` |
| `CelulaDia` | `app/escala/models.py:1646` |
| `_marcar_ausencias`, `montar_grade_prevista_periodo_por_turno` | `app/escala/utils.py:1195,1342` |
| `Ausencia`, `TipoAusencia` | `app/ponto/models.py:663,565` |
| `_dia_das_batidas_puro`, `_q_cobertura`, `batidas_apuraveis`, `limites_da_parcial_no_dia` | `app/ponto/turnos.py:3056,2864,2963,2663` |

SONDA-ADJUDICA-A: pronta | dias=24 | prova: r_dia_c16.md:23

## 03/12 19:39 · sessao 55c4462c48d2 · RAZAO-DA-SOBRA · leitura · origem=Code

=== MUT.JSON ===
{
  "mutantes": [
    {
      "nome": "MUT_FOLHA_ACUMULADOR_DEFAULTDICT",
      "arquivo": "app/folha/tests/_celulas.py",
      "antes": "import datetime\nfrom django.utils import timezone\n\n\nclass _EmissorMudo:\n    def _abrir_chamado(self, *a, **k):\n        return None\n\n    def _espelhar_marcos(self, chamado, marcos, *, reaberto):\n        return False\n\n\ndef materializar_e_julgar(colab, empresa, mes, ano, hoje=None):\n    from folha.export import janela_competencia\n    from ponto.management.commands.gerar_celulas import gerar_celulas_periodo\n    from ponto.services.cartorio import contadores, julgar_colab\n    from escala.models import CelulaDia\n    ini, fim = janela_competencia(empresa, mes, ano)\n    hoje = hoje or fim + datetime.timedelta(days=1)\n    gerar_celulas_periodo(ini, fim, hoje=hoje, colaborador_id=colab.id)\n    cels = list(CelulaDia.objects.filter(colaborador=colab, data__range=(ini, fim)).order_by('data'))\n    if not cels:\n        return 0\n    out = contadores()\n",
      "depois": "import datetime\nfrom collections import defaultdict\nfrom django.utils import timezone\n\n\nclass _EmissorMudo:\n    def _abrir_chamado(self, *a, **k):\n        return None\n\n    def _espelhar_marcos(self, chamado, marcos, *, reaberto):\n        return False\n\n\ndef materializar_e_julgar(colab, empresa, mes, ano, hoje=None):\n    from folha.export import janela_competencia\n    from ponto.management.commands.gerar_celulas import gerar_celulas_periodo\n    from ponto.services.cartorio import julgar_colab\n    from escala.models import CelulaDia\n    ini, fim = janela_competencia(empresa, mes, ano)\n    hoje = hoje or fim + datetime.timedelta(days=1)\n    gerar_celulas_periodo(ini, fim, hoje=hoje, colaborador_id=colab.id)\n    cels = list(CelulaDia.objects.filter(colaborador=colab, data__range=(ini, fim)).order_by('data'))\n    if not cels:\n        return 0\n    out = defaultdict(int)\n"
    },
    {
      "nome": "MUT_OS6_CARTORIO_NAMESPACE_DA_BASE",
      "arquivo": "app/ponto/tests/test_os6_turno_aberto_saida.py",
      "antes": "        ambiente = dict(\n            dt=dt, hashlib=hashlib, Counter=Counter, VIVOS=VIVOS, _tl=N(), _tz=tz, _tx_fecho=transacao,\n            carimbar=carimbar, chamados_que_falam_de_batida=lambda c: {dia.isoformat(): chamados},\n            versao_para=lambda *a: None, sem_adesao_no_horizonte=lambda *a: False, com_insumo_dia_sem_trabalho=com_insumo_dia_sem_trabalho,\n            emissao_no_horizonte=lambda *a: False, parcial_so_lista=lambda *a: False,\n            fatos_do_status=lambda *a, **kw: {}, insumos_da_ata=lambda *a: (True, len(batidas) == 2),\n            aplicar_precedencia_na_celula=Mock(), _MOTIVO_REJEICAO_NAO_PROTESTO='nao_protesto',\n        )\n        extrair(CARTORIO, {'ata_do_dia', 'lampadas_do_dia', '_carimbar_isencao', 'dispensar_por_ausencia',\n                          'ata_deste_julgamento', 'veredito_deste_julgamento', 'julgar_celula', 'julgar_colab',\n                          '_julgar_colab_corpo', '_dia_novo_no_ato', 'contadores', 'impressao_insumos',\n                          '_cob_parcial_da_impressao', '_ata_ate_o_teto', 'julgada_antes_deste_julgamento',\n                          'VERSAO_RAZAO_SOBRA', 'medir_razoes_sobras'},\n                ambiente, fonte_real(CARTORIO))\n",
      "depois": "        ambiente = dict(\n            dt=dt, hashlib=hashlib, VIVOS=VIVOS, _tl=N(), _tz=tz, _tx_fecho=transacao,\n            carimbar=carimbar, chamados_que_falam_de_batida=lambda c: {dia.isoformat(): chamados},\n            versao_para=lambda *a: None, sem_adesao_no_horizonte=lambda *a: False, com_insumo_dia_sem_trabalho=com_insumo_dia_sem_trabalho,\n            emissao_no_horizonte=lambda *a: False, parcial_so_lista=lambda *a: False,\n            fatos_do_status=lambda *a, **kw: {}, insumos_da_ata=lambda *a: (True, len(batidas) == 2),\n            aplicar_precedencia_na_celula=Mock(), _MOTIVO_REJEICAO_NAO_PROTESTO='nao_protesto',\n        )\n        extrair(CARTORIO, {'ata_do_dia', 'lampadas_do_dia', '_carimbar_isencao', 'dispensar_por_ausencia',\n                          'ata_deste_julgamento', 'veredito_deste_julgamento', 'julgar_celula', 'julgar_colab',\n                          '_julgar_colab_corpo', '_dia_novo_no_ato', 'contadores', 'impressao_insumos',\n                          '_cob_parcial_da_impressao', '_ata_ate_o_teto', 'julgada_antes_deste_julgamento'},\n                ambiente, fonte_real(CARTORIO))\n"
    }
  ]
}
=== FIM ===

- `MUT_FOLHA_ACUMULADOR_DEFAULTDICT` é morto pelo teste novo `test_materializar_e_julgar_acumula_razao_da_sobra`. Com o mutante em memória, `defaultdict(int)` entrega `0` para `sobras_por_razao`, e a soma com `Counter` lança `TypeError`. `app/folha/tests/_celulas.py:25`, `app/folha/tests/test_celulas_acumulador_sem_banco.py:15`, `app/ponto/services/cartorio.py:1164`.
- `MUT_OS6_CARTORIO_NAMESPACE_DA_BASE` é morto pelos oito testes de OS6 que já existiam na base, incluindo `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa`. Esse caso detecta a falha do receiver depois que `contadores()` lança `NameError` por falta de `Counter` no ambiente extraído. O teste novo da folha passou com este mutante. A reversão cobre o bloco `ambiente`/`extrair`, e o import de `Counter` fica fora do trecho. `app/ponto/tests/test_os6_turno_aberto_saida.py:91` (base `027e07fb7`), `app/ponto/tests/test_os6_turno_aberto_saida.py:2`, `app/ponto/tests/test_os6_turno_aberto_saida.py:273`, `app/ponto/tests/test_os6_turno_aberto_saida.py:613`, `app/ponto/services/cartorio.py:2079`, `app/folha/tests/test_celulas_acumulador_sem_banco.py:29`.

Os nove casos do recorte c2 passaram no HEAD. Na rodada adicional, dois casos de renderização ficaram sem validação porque o ambiente não tinha `django.template`. A correspondência com os 14 caídos informados é [nao verificado]. `app/folha/tests/test_celulas_acumulador_sem_banco.py:15`, `app/ponto/tests/test_os6_turno_aberto_saida.py:91`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:408`.

A lista inclui a bateria de fonte, lavra, leitores e PDF, os contratos do horizonte e dos leitores e os inventários que exercitam a fixture na v5. `app/escala/tests/test_razao_sobra_fonte.py:101`, `app/ponto/tests/test_razao_sobra_lavra.py:109`, `app/ponto/tests/test_razao_sobra_leitores.py:131`, `app/ponto/tests/test_razao_sobra_porta_pdf.py:179`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:391`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:148`, `app/ponto/tests/test_o219_versao_da_regra.py:79`, `app/ponto/tests/test_e3_isento_na_impressao.py:103`, `app/chamados/tests/test_e1_v6_horizonte.py:36`, `app/escala/tests/test_contract_juiz_escala.py:164`, `app/colaboradores/tests/test_calendario_le_dia_pago.py:276`, `app/colaboradores/tests/test_espuria_tela_retratar_orfa.py:43`, `app/ponto/tests/test_impar_em_aberto.py:94`, `app/folha/tests/test_inventario_competencia.py:237`, `app/ponto/tests/test_inventario_escala.py:160`, `app/ponto/tests/test_inventario_escala.py:242`.

=== MOD ===
chamados.tests.test_e1_v6_horizonte colaboradores.tests.test_calendario_le_dia_pago colaboradores.tests.test_espuria_tela_retratar_orfa escala.tests.test_contract_juiz_escala escala.tests.test_razao_sobra_fonte folha.tests.test_celulas_acumulador_sem_banco folha.tests.test_inventario_competencia ponto.tests.test_c7_razao_sobra_sem_banco ponto.tests.test_e3_isento_na_impressao ponto.tests.test_impar_em_aberto ponto.tests.test_inventario_escala ponto.tests.test_o219_versao_da_regra ponto.tests.test_os6_turno_aberto_saida ponto.tests.test_razao_sobra_c11_sem_banco ponto.tests.test_razao_sobra_lavra ponto.tests.test_razao_sobra_leitores ponto.tests.test_razao_sobra_porta_pdf
=== FIM ===
MUTANTES: n=2

## 03/12 19:37 · sessao 3fc3cefcd5d7 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

### 1. Condição do aval

**CONDIÇÃO: fura** — nas competências 11 e 12, **9 pares colab–competência fora dos sete** tiveram delta mensal positivo de abono, somando **+1.442,00 min em 10 colab-dias**. No recorte completo 10–12, **25 dos 36 pares** tiveram algum delta fora dos sete e **14 dos 28 colab-dias da classe B** ficaram fora da lista, somando **+2.024,00 min**. `app/docs/PROMPTS.md:3031`, `app/docs/BACKLOG.md:2247`, `antes.wrapper:4–6`, `obra.wrapper:24–26`, `comparacao.txt:2–45`.

O literal do aval é “DIFF frota comp 11 e 12 por rubrica, fora dos 7 colabs (col258 327 354 827 885 + 2 da 12) >0 = PAREI”. Os cinco da 11 são **col258, col327, col354, col827 e col885**. Os dois da 12 são **col294 e col306**, identificados no DIFF anterior. Em `CORTES.md`, a regra associada determina que a justificativa aprovada paga até completar o previsto. A linha dessa regra na cópia é **564**, referida como 558 no BACKLOG. O literal do aval do motor em `CORTES.md` fica **[nao verificado]**. `app/docs/PROMPTS.md:3031`, `app/docs/RELATO.md:1137`, `app/docs/CORTES.md:564`, `app/docs/BACKLOG.md:2247`.

| Competência do aval | Deltas mensais positivos fora dos sete |
|---|---|
| 11/2026 | col204 +80, col222 +240, col288 +185, col298 +146, col307 +180, col622 +400, col991 +84 min. `comparacao.txt:21–36`. |
| 12/2026 | col371 +37, col504 +90 min. `comparacao.txt:44–45`. |

### 2. Competências

**COMPETÊNCIAS: 10/2026=7 colab-dias, +937,00 min · 11/2026=15 colab-dias, +2.055,00 min · 12/2026=6 colab-dias, +626,34 min · 09/2026=0 colab-dias, 0 min.** `antes.wrapper:4–6`, `obra.wrapper:24–26`, `comparacao.txt:2–45`.

A guarda da cópia contém somente **09/2026**. Nenhuma exportada foi identificada entre as competências atingidas nos registros disponíveis. A 10 consta como paga à mão e sem TXT, e a medição registrada para 11 e 12 indica `exportada=N`. O anexo da dia_c12 não traz o estado da exportação por empresa naquela execução **[nao verificado]**. `app/ponto/services/fechamento.py:37–51`, `app/docs/BACKLOG.md:2100`, `app/docs/RELATO.md:185,254,313`.

### 3. Publicação

| Classe | IDs | Colab-dias | Delta de abono | Devido / indevido | Regra ou lei citada |
|---|---|---:|---:|---|---|
| **B — chave ausente → abono positivo** | col42, col204, col222, col258, col259, col274, col288, col294, col298, col306, col307, col354, col371, col504, col622, col827, col885, col991 | 28 | +3.618,34 min | **28 devidos, 0 indevidos**, pela dia_c15 | A parcial cobre os trechos previstos descobertos pelas batidas, até o saldo da jornada. O aval cita a opção B e a Lei 605/49, art. 6º. `r_dia_c15.md:1,7–36`, `app/docs/CORTES.md:564`, `app/docs/PROMPTS.md:3031`. |
| **Abono removido — classe A [nao verificado]** | col42, col205, col258, col259, col266, col327, col349, col354, col368, col369, col655, col707, col892, col905, col936 | 24 | −5.415,00 min | **24 sem adjudicação** | Faltam a saída antecipada por dia e o intervalo de trabalho que o abono cobria para aplicar a regra da ponta coberta. `abono_diff22_dump.py:114`, `antes.wrapper:4–6`, `obra.wrapper:14–26`, `comparacao.txt:2–36`, `app/docs/PROMPTS.md:3031`. |

A dia_c13 atribui o código e os testes do DIFF à ABONO e registra a presença de outras obras em `app/docs`. Os 52 deltas fecham com a FM da própria execução em **−1.796,66 min**, e a referência anterior registra **34 pares e −8.167,66 min**. `app/docs/RELATO.md:254,261,302`, `comparacao.txt:18,39,47`.

**DIFF-PUBLICAVEL: nao** — como DIFF de pouso, ainda faltam as explicações dos 24 dias com abono removido e o tratamento dos deltas positivos fora dos sete. A dia_c15 fecha a adjudicação da classe B. `app/docs/PROMPTS.md:3031,3411`, `r_dia_c15.md:36`, `antes.wrapper:4–6`, `obra.wrapper:24–26`.

### 4. Próxima etapa

O `opus_final20` reprovou por desenho, com alcance ampliado, problema na grade gravada antiga e falta de DIFF de frota e reversão. O aval posterior fechou o escopo em C1–C6. A volta 21 tem **RED-CERTO verde** registrado. A inteira da volta 22 terminou com **1 falha**, e o módulo isolado passou depois. O laudo integral, uma inteira verde posterior, um novo `APROVA` e a reversão com SHA da volta candidata ficam **[nao verificado]**. `app/docs/RELATO.md:36,346,363,377,402,497`, `app/docs/PROMPTS.md:3411`.

**PROXIMO: fechar a explicação dos 24 dias e resolver o PAREI do DIFF. Para o pouso, comprovar RED-CERTO e inteira verde na árvore candidata, obter novo opus final APROVA, publicar o DIFF de frota 10/11/12 com cada dia explicado e comprovar a reversão em `logs/` com SHA e o hash das exportadas antes do pouso.** `app/docs/BACKLOG.md:2247`, `app/docs/PROMPTS.md:3031,3382,3411`, `app/docs/RELATO.md:346,363,402`.

## 03/12 19:36 · sessao e4ad41c1e78d · RAZAO-DA-SOBRA · construtor · origem=Code

Corrigi as duas causas compartilhadas pelos 14 casos de OBRA. Os oito testes de turno aberto passaram com as asserções originais. Para os seis inventários, o novo teste sem banco reproduziu o erro da fixture comum e passou após a cura. A execução integral dos seis inventários ficou [nao verificado]. [folha/tests/_celulas.py:25](/home/ronald/wt-codex-razao-da-sobra-181451/app/folha/tests/_celulas.py:25) [test_os6_turno_aberto_saida.py:92](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:92) [test_celulas_acumulador_sem_banco.py:15](/home/ronald/wt-codex-razao-da-sobra-181451/app/folha/tests/test_celulas_acumulador_sem_banco.py:15) [nao verificado]

### Acumulador da folha — 6 casos

A fixture entregava `defaultdict(int)`, que fornecia `0` para `sobras_por_razao`. A regra do cartório inicializa esse campo como `Counter`. A fixture passou a chamar `contadores()` na origem. O RED `test_materializar_e_julgar_acumula_razao_da_sobra` caiu antes da cura com `TypeError` na soma. O mutante que repõe `out = defaultdict(int)` reproduziu o mesmo erro. Com a cura, o teste confirmou uma ocorrência na razão esperada. [folha/tests/_celulas.py:25](/home/ronald/wt-codex-razao-da-sobra-181451/app/folha/tests/_celulas.py:25) [cartorio.py:2077](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:2077) [cartorio.py:1164](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:1164) [test_celulas_acumulador_sem_banco.py:49](/home/ronald/wt-codex-razao-da-sobra-181451/app/folha/tests/test_celulas_acumulador_sem_banco.py:49) [nao verificado]

Casos da triagem que passam pela fixture:

- `CMP_02` e `ESC_13`. [test_inventario_competencia.py:204](/home/ronald/wt-codex-razao-da-sobra-181451/app/folha/tests/test_inventario_competencia.py:204) [test_inventario_escala.py:470](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_inventario_escala.py:470)
- `FOL_03`, `FOL_04`, `FOL_10` e `FOL_11`, via `linhas()` e `fechar()`. [test_inventario_folha.py:88](/home/ronald/wt-codex-razao-da-sobra-181451/app/folha/tests/test_inventario_folha.py:88) [test_inventario_escala.py:159](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_inventario_escala.py:159)

### Dependências da fixture de turno aberto — 8 casos

A extração por AST passou a receber `Counter` e a carregar `VERSAO_RAZAO_SOBRA` e `medir_razoes_sobras` diretamente do cartório. São as dependências usadas para inicializar o acumulador, aplicar o horizonte e contar as sobras. Antes da cura, os oito testes falharam. Em memória, remover `Counter` voltou a derrubar os oito. Remover a versão ou o medidor, um por vez, derrubou `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` com o `NameError` correspondente. [test_os6_turno_aberto_saida.py:273](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:273) [cartorio.py:2079](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:2079) [cartorio.py:1496](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:1496) [cartorio.py:1162](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:1162) [nao verificado]

Os oito casos são saída no corte, reserva no outbox, falhas de C7, C6 e carimbo, retenção de setembro, falha no INSERT K6 e falha da fábrica. [test_os6_turno_aberto_saida.py:92](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:92)

**Verificação local:** passaram 13 testes, incluindo o novo RED após a cura, os oito de turno aberto e quatro de razão da sobra. A rodada ampliada encontrou 24 erros de importação por ausência de `django.utils` ou `django.template`. O caso Chromium classificado como AMBIENTE no anexo ficou [nao verificado]. A certificação da inteira, dos REDs e dos mutantes cabe ao Code e ao Opus. [test_celulas_acumulador_sem_banco.py:15](/home/ronald/wt-codex-razao-da-sobra-181451/app/folha/tests/test_celulas_acumulador_sem_banco.py:15) [test_os6_turno_aberto_saida.py:92](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:92) [test_c7_razao_sobra_sem_banco.py:138](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_c7_razao_sobra_sem_banco.py:138) [core/fmt.py:8](/home/ronald/wt-codex-razao-da-sobra-181451/app/core/fmt.py:8) [test_razao_sobra_c11_sem_banco.py:408](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:408) [docs/LEIS.md:147](/home/ronald/wt-codex-razao-da-sobra-181451/app/docs/LEIS.md:147) [nao verificado]

LEI-AKITA: origem=folha/tests/_celulas.py:25 + ponto/tests/test_os6_turno_aberto_saida.py:273, testemunha=ponto/services/cartorio.py:2077 + ponto/services/cartorio.py:1496 + ponto/services/cartorio.py:804, RED=folha/tests/test_celulas_acumulador_sem_banco.py:15 + ponto/tests/test_os6_turno_aberto_saida.py:92, quem-mais-le=prontidão folha/tests/test_prontidao.py:42 e folha/tests/test_prontidao_cap_dia.py:45 + cartão relatorios/tests/test_s3_cartao_le_dia_pago.py:335 + lote ponto/management/commands/processar_cartorio.py:43 + julgamento avulso ponto/services/cartorio.py:2163, juizes novos=0, padrao=fonte unica

## 03/12 19:34 · sessao ccf428f9b05e · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

=== MUT.JSON ===
{
  "mutantes": [
    {
      "nome": "MUT_A1_DONO_LOCAL_DA_RETENCAO",
      "arquivo": "app/folha/portas_retencao.py",
      "antes": "    from folha.retrato_folha import DONO_DO_FIO, FIO_GRAVADO_DO_CARTORIO, PORTA_DA_ACAO\n\n    fio = _fio_da_porta(porta)\n    dono = DONO_DO_FIO.get(FIO_GRAVADO_DO_CARTORIO.get(fio, fio))\n    tem_porta = dono in ('admin', 'colab')",
      "depois": "    from folha.retrato_folha import PORTA_DA_ACAO\n\n    fio = _fio_da_porta(porta)\n    dono = {'admin': 'admin', 'colab': 'colaborador', 'chamado': 'admin'}.get(fio)\n    tem_porta = bool(dono)"
    },
    {
      "nome": "MUT_A2_TELAS_DA_TAREFA_LOCAIS",
      "arquivo": "app/folha/portas_retencao.py",
      "antes": "    from folha.retrato_folha import _link_da_tarefa",
      "depois": "    TELAS_DA_TAREFA = {\n        'validar': ('Validar no fio', 'chamados:modal_fio'),\n        'decidir': ('Decidir no fio', 'chamados:modal_fio'),\n        'colab': ('Cobrar no fio', 'chamados:modal_fio'),\n        'chamado': ('Abrir no fio', 'chamados:modal_fio'),\n        'resolver_dia': ('Resolver dia no calendário', 'colaboradores:calendario_ponto'),\n        'decidir_ausencia': ('Decidir ausência', 'ponto:painel_ausencia'),\n    }\n\n    def _link_da_tarefa(tela, chave, *, dia_do_turno=None):\n        porta = TELAS_DA_TAREFA.get(tela)\n        if porta is None or chave is None:\n            return None\n\n        from django.urls import reverse\n        from urllib.parse import urlencode\n\n        consulta = {}\n        if tela == 'resolver_dia':\n            if dia_do_turno is None:\n                return None\n            consulta = {'ano': dia_do_turno.year, 'mes': dia_do_turno.month, 'dia': dia_do_turno.day}\n        elif tela == 'decidir_ausencia':\n            consulta = {'somente_decisao': 1}\n        rotulo, rota = porta\n        href = reverse(rota, args=[chave])\n        if consulta:\n            href += '?' + urlencode(consulta)\n        return {'rotulo': rotulo, 'href': href}"
    },
    {
      "nome": "MUT_A3_RETRATO_GRAVADO_SEM_PORTA_DO_TIPO",
      "arquivo": "app/folha/retrato_folha.py",
      "antes": "        # A porta do tipo complementa os dias sem destino causal, como na leitura do legado.\n        if somente_com_destino or (publicacoes and all(registro['causal'] for registro in publicacoes)):\n            return botoes\n        return _com_porta_do_tipo(linha, botoes, {porta['href'] for _, porta in portas})",
      "depois": "        return botoes"
    },
    {
      "nome": "MUT_A4_BLOQUEIO_PUBLICA_FIO_ADMIN",
      "arquivo": "app/chamados/services/tarefa_do_dia.py",
      "antes": "    from folha.fora_da_folha import _fio_da_porta\n    from folha.portas_retencao import telas_da_retencao\n    from folha.retrato_folha import DONO_DO_FIO, FIO_GRAVADO_DO_CARTORIO, _fio_cru\n\n    tarefa = item.get('tarefa')\n    fio = (_fio_da_porta(porta_da_tarefa(tarefa, para_retencao=True)) if tarefa is not None\n           else _fio_cru(item.get('status'), motivo, None))",
      "depois": "    from folha.portas_retencao import telas_da_retencao\n    from folha.retrato_folha import DONO_DO_FIO, FIO_GRAVADO_DO_CARTORIO\n\n    fio = 'admin'"
    }
  ]
}
=== FIM ===

- **A1** — `test_RED_publicacao_le_o_dono_de_cada_fio_do_retrato` mata o mutante na comparação do dono publicado. `app/folha/portas_retencao.py:97` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:119`
- **A2** — `test_RED_retencao_e_legado_leem_a_mesma_rota_da_acao` mata o mutante na comparação dos `href` de `resolver_dia` e `decidir_ausencia`. `app/folha/portas_retencao.py:187` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:144`
- **A3** — `test_RED_retrato_gravado_preserva_a_porta_do_tipo` mata o mutante pela ausência dos botões de escala e cadastro. `app/folha/retrato_folha.py:1084` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:162`
- **A4** — `test_RED_bloqueio_publica_o_fio_da_tarefa` mata o mutante na comparação de `(fio, dono)` para `colab` e `chamado`. `app/chamados/services/tarefa_do_dia.py:905` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:183`

=== MOD ===
folha.tests.test_os6_fio_unico_sem_banco folha.tests.test_retrato_folha_drawer
=== FIM ===
MUTANTES: n=4

## 03/12 19:34 · sessao f68c28d7a777 · ABONO-X-SAIDA-ANTECIPADA · sonda · origem=Code

A saída raspada mostra `ata_min` igual a `abono_grade_min` nos 28 dias. Pela regra da cópia `a558b4740`, a grade cruza o período da parcial com os trechos previstos descobertos pelas batidas e limita o abono ao saldo da jornada. A tabela usa os minutos já calculados pela sonda. `app/escala/utils.py:2145`, `app/escala/utils.py:2161`, `app/ponto/motor_calculo_v2.py:475`, `app/ponto/services/dia_pago.py:431`.

Reexecução na sombra [nao verificado]. O lançador grava arquivos de credencial e de trilha. `bin/sonda_leitura.sh:126`, `bin/sonda_leitura.sh:248`.

| colab_id | dia | minutos | DEVIDO/INDEVIDO | prova |
|---:|---|---:|---|---|
| 42 | 2026-10-01 | 217 | DEVIDO | `app/escala/utils.py:2161` |
| 42 | 2026-10-09 | 210 | DEVIDO | `app/escala/utils.py:2161` |
| 258 | 2026-10-05 | 84 | DEVIDO | `app/escala/utils.py:2161` |
| 258 | 2026-10-16 | 60 | DEVIDO | `app/escala/utils.py:2161` |
| 259 | 2026-09-30 | 75 | DEVIDO | `app/escala/utils.py:2161` |
| 274 | 2026-10-04 | 80 | DEVIDO | `app/escala/utils.py:2161` |
| 885 | 2026-09-28 | 211 | DEVIDO | `app/escala/utils.py:2161` |
| 204 | 2026-11-11 | 80 | DEVIDO | `app/escala/utils.py:2161` |
| 222 | 2026-10-28 | 240 | DEVIDO | `app/escala/utils.py:2161` |
| 258 | 2026-10-23 | 60 | DEVIDO | `app/escala/utils.py:2161` |
| 258 | 2026-10-26 | 60 | DEVIDO | `app/escala/utils.py:2161` |
| 258 | 2026-10-30 | 101 | DEVIDO | `app/escala/utils.py:2161` |
| 258 | 2026-11-06 | 100 | DEVIDO | `app/escala/utils.py:2161` |
| 258 | 2026-11-09 | 102 | DEVIDO | `app/escala/utils.py:2161` |
| 288 | 2026-10-30 | 185 | DEVIDO | `app/escala/utils.py:2161` |
| 298 | 2026-10-31 | 146 | DEVIDO | `app/escala/utils.py:2161` |
| 307 | 2026-11-06 | 180 | DEVIDO | `app/escala/utils.py:2161` |
| 622 | 2026-11-11 | 200 | DEVIDO | `app/escala/utils.py:2161` |
| 622 | 2026-11-19 | 200 | DEVIDO | `app/escala/utils.py:2161` |
| 827 | 2026-10-27 | 248 | DEVIDO | `app/escala/utils.py:2161` |
| 885 | 2026-10-27 | 69 | DEVIDO | `app/escala/utils.py:2161` |
| 991 | 2026-11-17 | 84 | DEVIDO | `app/escala/utils.py:2161` |
| 294 | 2026-11-21 | 40 | DEVIDO | `app/escala/utils.py:2161` |
| 306 | 2026-11-24 | 185.34 | DEVIDO | `app/escala/utils.py:2161` |
| 306 | 2026-11-26 | 110 | DEVIDO | `app/escala/utils.py:2161` |
| 354 | 2026-12-01 | 164 | DEVIDO | `app/escala/utils.py:2161` |
| 371 | 2026-11-27 | 37 | DEVIDO | `app/escala/utils.py:2161` |
| 504 | 2026-12-01 | 90 | DEVIDO | `app/escala/utils.py:2161` |

ADJUDICA: devido=28 indevido=0 min_devido=3618.34 min_indevido=0

## 03/12 19:30 · sessao 1ca1c4059369 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

A cura A1–A4 está na cópia. O [r.md](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-192108/app/r.md:1) registra os sítios antes e depois, as saídas dos testes, os mutantes e o censo de leitores. [nao verificado]

Os quatro REDs e a asserção legada isolada falharam na base e passaram com a cura. Os mutantes restauraram o mapa de donos duplicado, a rota fixa de Resolver dia, a supressão da porta do tipo e o fio fixo `admin`. Cada mutante fez falhar a asserção correspondente. O teste de lastro também falhou quando removi o filtro do motivo em memória. [Resultados locais](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-192108/app/r.md:69) [nao verificado]

`ponto.tests.test_os6_lastro_sem_banco` passou com 3 testes. Drawer, Por Que por Dia e Tarefa do Dia pararam no import de `django.contrib`. Inventário parou no import de `freezegun`. Os quatro módulos completos e a certificação pelo Code e pelo opus estão [nao verificado]. [Veredito por módulo](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-192108/app/r.md:73) [nao verificado]

No A4, o caso com tarefa usa uma fixture. Os itens agregados do export da cópia chegam sem `tarefa` e leem `_fio_cru`. [Caso e autoridade](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-192108/app/r.md:54)

LEI-AKITA: origem=app/folha/portas_retencao.py:94 e app/folha/retrato_folha.py:1064 e app/chamados/services/tarefa_do_dia.py:899, testemunha=app/folha/retrato_folha.py:231 e :389 e :996 e :1005 e :1018 e app/chamados/services/tarefa_do_dia.py:878, RED=app/folha/tests/test_os6_fio_unico_sem_banco.py:103 e :123 e :147 e :164 e app/folha/tests/test_retrato_folha_drawer.py:141, quem-mais-le=app/r.md:87, juizes novos=0, padrao=juiz unico

## 03/12 19:26 · sessao eeafc2134b65 · RAZAO-DA-SOBRA · leitura · origem=Code

| Teste | Classe | Causa | [nao verificado]
|---|---|---|
| `test_CMP_02_feriado_municipal_trabalhado_sem_compensacao` | OBRA | O novo acumulador soma um `Counter` ao `0` fornecido por `defaultdict(int)`, causando `TypeError`. [app/folha/tests/_celulas.py:26](/home/ronald/wt-codex-razao-da-sobra-181451/app/folha/tests/_celulas.py:26), [app/ponto/services/cartorio.py:1164](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:1164) |
| `test_ESC_13_comercial_trabalhado_em_feriado_dispensado` | OBRA | O fechamento do feriado chega à nova soma de `int` com `Counter`. [app/ponto/tests/test_inventario_escala.py:470](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_inventario_escala.py:470), [app/ponto/services/cartorio.py:1164](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:1164) |
| `test_FOL_03_dsr_trabalhado_em_rubrica_propria` | OBRA | O fechamento do DSR chega à nova soma de `int` com `Counter`. [app/folha/tests/test_inventario_folha.py:172](/home/ronald/wt-codex-razao-da-sobra-181451/app/folha/tests/test_inventario_folha.py:172), [app/ponto/services/cartorio.py:1164](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:1164) |
| `test_FOL_04_feriado_trabalhado_em_rubrica_propria` | OBRA | O fechamento do feriado chega à nova soma de `int` com `Counter`. [app/folha/tests/test_inventario_folha.py:188](/home/ronald/wt-codex-razao-da-sobra-181451/app/folha/tests/test_inventario_folha.py:188), [app/ponto/services/cartorio.py:1164](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:1164) |
| `test_FOL_10_partes_do_trabalhado_e_desconto` | OBRA | A preparação das rubricas chega à nova soma de `int` com `Counter`. [app/folha/tests/test_inventario_folha.py:284](/home/ronald/wt-codex-razao-da-sobra-181451/app/folha/tests/test_inventario_folha.py:284), [app/ponto/services/cartorio.py:1164](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:1164) |
| `test_FOL_11_quatro_dias_de_borda_do_corte` | OBRA | O fechamento dos dias de borda chega à nova soma de `int` com `Counter`. [app/folha/tests/test_inventario_folha.py:307](/home/ronald/wt-codex-razao-da-sobra-181451/app/folha/tests/test_inventario_folha.py:307), [app/ponto/services/cartorio.py:1164](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:1164) |
| `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | OBRA | A fixture extrai `contadores()` sem o import de `Counter`. O receiver engole o `NameError` e a checagem do contador falha. [app/ponto/tests/test_os6_turno_aberto_saida.py:280](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:280), [app/ponto/services/cartorio.py:2079](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:2079), [app/ponto/signals.py:88](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/signals.py:88), [app/ponto/tests/test_os6_turno_aberto_saida.py:611](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:611) |
| `test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | OBRA | O `Counter` ausente na fixture aborta o julgamento. Sem célula absolvente, o lote retorna antes de chegar ao C7 injetado. [app/ponto/tests/test_os6_turno_aberto_saida.py:280](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:280), [app/ponto/services/cartorio.py:2079](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:2079), [app/chamados/reconciliador.py:678](/home/ronald/wt-codex-razao-da-sobra-181451/app/chamados/reconciliador.py:678), [app/ponto/tests/test_os6_turno_aberto_saida.py:575](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:575) |
| `test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | OBRA | O `Counter` ausente na fixture aborta o julgamento. Sem célula absolvente, o lote retorna antes do carimbo injetado. [app/ponto/tests/test_os6_turno_aberto_saida.py:280](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:280), [app/ponto/services/cartorio.py:2079](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:2079), [app/chamados/reconciliador.py:678](/home/ronald/wt-codex-razao-da-sobra-181451/app/chamados/reconciliador.py:678), [app/ponto/tests/test_os6_turno_aberto_saida.py:575](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:575) |
| `test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | OBRA | O `Counter` ausente na fixture impede a nova ata. Sem o marco aceso, a pergunta fica sem vínculo e o C6 injetado exige esse vínculo para falhar. [app/ponto/tests/test_os6_turno_aberto_saida.py:280](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:280), [app/ponto/services/cartorio.py:2079](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:2079), [app/chamados/rejuncao.py:146](/home/ronald/wt-codex-razao-da-sobra-181451/app/chamados/rejuncao.py:146), [app/ponto/tests/test_os6_turno_aberto_saida.py:549](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:549) |
| `test_RED_e2_retem_setembro_entregue_e_processa_novembro` | OBRA | O `Counter` ausente na fixture aborta o julgamento. Setembro copia a célula ainda em `furo`, que o seletor exclui. [app/ponto/tests/test_os6_turno_aberto_saida.py:280](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:280), [app/ponto/services/cartorio.py:2079](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:2079), [app/ponto/tests/test_os6_turno_aberto_saida.py:524](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:524), [app/chamados/reconciliador.py:767](/home/ronald/wt-codex-razao-da-sobra-181451/app/chamados/reconciliador.py:767) |
| `test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | OBRA | O `Counter` ausente na fixture impede o julgamento que habilitaria o carimbo. A fábrica falha como previsto e encontra `materializada_em=None`. [app/ponto/tests/test_os6_turno_aberto_saida.py:280](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:280), [app/ponto/services/cartorio.py:2079](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:2079), [app/chamados/reconciliador.py:678](/home/ronald/wt-codex-razao-da-sobra-181451/app/chamados/reconciliador.py:678), [app/ponto/tests/test_os6_turno_aberto_saida.py:563](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:563) |
| `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | OBRA | O `Counter` ausente na fixture deixa a célula copiada em `furo`. O seletor exclui setembro e a asserção falha antes do INSERT K6. [app/ponto/tests/test_os6_turno_aberto_saida.py:280](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:280), [app/ponto/services/cartorio.py:2079](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:2079), [app/chamados/reconciliador.py:767](/home/ronald/wt-codex-razao-da-sobra-181451/app/chamados/reconciliador.py:767), [app/ponto/tests/test_os6_turno_aberto_saida.py:534](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:534) |
| `test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | OBRA | O receiver engole o `NameError` do `Counter` ausente na fixture. A falha aparece na checagem final de `engolidos()`. [app/ponto/tests/test_os6_turno_aberto_saida.py:280](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:280), [app/ponto/services/cartorio.py:2079](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/cartorio.py:2079), [app/ponto/signals.py:88](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/signals.py:88), [app/ponto/tests/test_os6_turno_aberto_saida.py:611](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_os6_turno_aberto_saida.py:611) |
| `test_salvar_atestado_como_falta_atualiza_efeito_chips_e_painel` | AMBIENTE | O DevTools do Chromium devolveu `Invalid InterceptionId.` enquanto a sonda aguardava o GET após o clique. [app/core/tests/smoke_feriado_chromium.js:51](/home/ronald/wt-codex-razao-da-sobra-181451/app/core/tests/smoke_feriado_chromium.js:51), [app/core/tests/test_smoke_clique_ausencia_efeito.py:168](/home/ronald/wt-codex-razao-da-sobra-181451/app/core/tests/test_smoke_clique_ausencia_efeito.py:168) |

TRIAGEM: obra=14 ambiente=1 pre=0

## 03/12 19:25 · sessao c55e69ab72de · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

=== SONDA.PY ===
```python
# Use a arvore da obra a558b4740. A copia c9599e293 ainda le pelo saldo
# (app/ponto/services/dia_pago.py:430 da copia c9599e293).
# SONDA_ARVORE=~/wt-codex-abono-pouso-144436/app bin/sonda_leitura.sh --sombra sonda.py
# O lancador seleciona a arvore e o schema em bin/sonda_leitura.sh:232 e :239.
# O lancador provisiona a role e escreve a trilha em bin/sonda_leitura.sh:126,
# :140 e :248. A execucao com dados da sombra esta [nao verificado].

import datetime
import json
import sys
from contextlib import ExitStack
from types import SimpleNamespace

from django.db import connection
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador
from escala.models import CelulaDia
from escala.utils import _marcar_ausencias, montar_grade_prevista_periodo_por_turno
from ponto.models import Ausencia, TipoAusencia
from ponto.turnos import (
    _dia_das_batidas_puro, _q_cobertura, batidas_apuraveis, limites_da_parcial_no_dia,
)


# r_dia_c13.md, tabela de 28 dias (comparacao.txt:2 a :45 no anexo).
# O sufixo NN de colNN e usado como PK conforme o enunciado.
DIAS = (
    (42, "2026-10-01"), (42, "2026-10-09"),
    (258, "2026-10-05"), (258, "2026-10-16"),
    (259, "2026-09-30"), (274, "2026-10-04"), (885, "2026-09-28"),
    (204, "2026-11-11"), (222, "2026-10-28"),
    (258, "2026-10-23"), (258, "2026-10-26"), (258, "2026-10-30"),
    (258, "2026-11-06"), (258, "2026-11-09"),
    (288, "2026-10-30"), (298, "2026-10-31"), (307, "2026-11-06"),
    (622, "2026-11-11"), (622, "2026-11-19"),
    (827, "2026-10-27"), (885, "2026-10-27"), (991, "2026-11-17"),
    (294, "2026-11-21"), (306, "2026-11-24"), (306, "2026-11-26"),
    (354, "2026-12-01"), (371, "2026-11-27"), (504, "2026-12-01"),
)
UM_DIA = datetime.timedelta(days=1)


def meia_noite(dia):
    return timezone.make_aware(datetime.datetime.combine(dia, datetime.time.min))


def local(instante):
    return timezone.localtime(instante).isoformat() if instante is not None else None


def compacto(valor):
    return json.dumps(valor, separators=(",", ":"), default=str)


def periodo(a):
    limites = limites_da_parcial_no_dia(SimpleNamespace(**a))
    fim = a["data_fim"]
    if limites is not None:
        fim_das_horas = a["data"] + UM_DIA * (limites[1] // 1440)
        fim = max(fim, fim_das_horas) if fim is not None else fim_das_horas
    elif fim is None and a["tipo"] not in Ausencia.TIPOS_EM_ABERTO:
        fim = a["data"]
    return {
        "data_inicio": a["data"], "hora_inicio": a["hora_ini"],
        "data_fim": fim, "hora_fim": a["hora_fim"], "data_fim_cadastro": a["data_fim"],
    }


def grade_do_dia(colab, dia, batidas, agora):
    dados = {}

    def inspecionar(frame, evento, retorno):
        if evento != "return" or retorno is None:
            return
        if frame.f_code is _marcar_ausencias.__code__:
            # Origem civil das parciais atribuidas a jornada
            # (app/escala/utils.py:1238 e app/ponto/services/credito_parcial.py:90).
            origens = frame.f_locals["parciais_com_ponta"].get(dia, ())
            dados["origens"] = [ausencia.pk for ausencia, _ in origens]
        elif frame.f_code is montar_grade_prevista_periodo_por_turno.__code__:
            valores = frame.f_locals
            dados["previstos"] = valores["_trechos_previstos"].get(dia, ())
            dados["turnos"] = valores["_turnos_juiz"]
            # A ultima iteracao e D (app/escala/utils.py:2122).
            # A grade chama _minutos_da_ponta_cobertos (app/ponto/motor_calculo_v2.py:453)
            # e guarda a soma antes do teto (app/escala/utils.py:2155).
            if valores["_dk"] == dia and valores["bordas_realizadas"] is not None:
                dados["coberto"] = valores["coberto"]

    # Janela do cartorio para uma celula, D..D+1 (app/ponto/services/cartorio.py:1208).
    with ExitStack() as pilha:
        pilha.callback(sys.setprofile, sys.getprofile())
        sys.setprofile(inspecionar)
        grade = montar_grade_prevista_periodo_por_turno(
            colab, batidas, dias=2, ref=dia + UM_DIA, agora=agora,
        )
    # O cartorio indexa a mesma grade por ref - i (app/ponto/services/cartorio.py:1213).
    dados["dia"] = grade["dias"][1]
    return dados


def sondar(cid, dia, agora):
    prefixo = f"colab={cid} data={dia}"

    def falta(motivo):
        return f"FALTA {prefixo} motivo={motivo}"

    colab = next(iter(Colaborador.objects.filter(pk=cid)), None)
    if colab is None:
        return falta("colaborador_ausente")
    celula = next(iter(CelulaDia.objects.filter(colaborador_id=cid, data=dia).values(
        "pk", "trabalha", "dna", "ata", "julgada_em",
    )), None)
    if celula is None:
        return falta("celula_ausente")

    # Campo lavrado em app/ponto/services/cartorio.py:784, transportado em
    # app/escala/services/leitor_celula.py:439 e lido em app/ponto/services/dia_pago.py:431.
    ata = celula["ata"] or {}
    ata_min = ata.get("minutos_abonados")
    marcos = CelulaDia.marcos_presentes((celula["dna"] or {}).get("marcos"))

    # Recorte da lavra unitaria (app/ponto/services/cartorio.py:1192 e :1207).
    batidas = [
        SimpleNamespace(**b)
        for b in batidas_apuraveis(colab, meia_noite(dia - UM_DIA))
        .filter(timestamp__lt=meia_noite(dia + 3 * UM_DIA))
        .values("pk", "timestamp", "tipo", "is_intervalo")
    ]
    vivo = grade_do_dia(colab, dia, batidas, agora)
    ata_id = ata.get("ausencia_id")
    ids = set(vivo["origens"])
    ids.update(pk for pk in (ata_id, vivo["dia"].get("ausencia_id")) if pk is not None)
    ausencias = list(Ausencia.objects.filter(colaborador_id=cid).filter(
        _q_cobertura(dia, dia) | Q(pk__in=ids),
    ).values("pk", "tipo", "status", "data", "data_fim", "hora_ini", "hora_fim",
             "minutos", "aprovado_por_id", "aprovada_em"))
    tipos = {t["codigo"]: t for t in TipoAusencia.objects.filter(
        codigo__in={a["tipo"] for a in ausencias},
    ).values("codigo", "efeito", "ativo")}

    motivos = []
    if not ata:
        motivos.append("ata_ausente")
    elif not ata.get("cobertura_parcial"):
        motivos.append("ata_sem_cobertura_parcial")
    elif ata_min is None:
        motivos.append("ata_sem_minutos_explicitos")
    if not {"hi", "hf"}.issubset(chave for _, chave, _ in marcos):
        motivos.append("marcos_de_borda_ausentes")
    if not vivo["previstos"]:
        motivos.append("trechos_previstos_ausentes")
    if not ausencias:
        motivos.append("ausencia_ausente")
    if ids - {a["pk"] for a in ausencias}:
        motivos.append("ausencia_referenciada_ausente")
    if any(a["tipo"] not in tipos for a in ausencias):
        motivos.append("tipo_ausente_no_cadastro")
    if any(a["status"] == "aprovada" and (
        a["aprovado_por_id"] is None or a["aprovada_em"] is None
    ) for a in ausencias):
        motivos.append("trilha_de_aprovacao_incompleta")
    if "coberto" not in vivo:
        motivos.append("grade_sem_calculo_de_pontas")
    if motivos:
        return falta(",".join(motivos))

    registros = [{
        "modelo": Ausencia._meta.label,
        "id": a["pk"], "tipo": a["tipo"], "efeito": tipos[a["tipo"]]["efeito"],
        "tipo_ativo": tipos[a["tipo"]]["ativo"],
        "status": a["status"], "aprovado_por_id": a["aprovado_por_id"],
        "aprovada_em": local(a["aprovada_em"]), "periodo": periodo(a),
        "minutos_declarados": a["minutos"],
    } for a in sorted(ausencias, key=lambda a: (a["data"], a["pk"]))]
    ausencia = {
        "registros": registros,
        "parciais_na_jornada_ids": vivo["origens"],
        "ata": {"celula_id": celula["pk"], "julgada_em": local(celula["julgada_em"]),
                "ausencia_id": ata_id, "tipo_dia": ata.get("tipo_dia"),
                "cobertura_parcial": ata["cobertura_parcial"],
                "periodo_parcial": ata.get("periodo_parcial")},
        "abono_grade_min": vivo["dia"].get("minutos_abonados"),
    }
    previsto = {
        "trabalha": celula["trabalha"], "marcos": marcos,
        "trechos": [[local(ini), local(fim)] for ini, fim in vivo["previstos"]],
    }
    alocacao = _dia_das_batidas_puro(vivo["turnos"], batidas)
    horas = [[b.tipo, local(b.timestamp)] for b in batidas if alocacao[b.pk] == dia]
    return (
        f"DIA {prefixo} ausencia={compacto(ausencia)} ata_min={ata_min} "
        f"previsto={compacto(previsto)} batidas={compacto(horas)} "
        f"coberto_min={vivo['coberto']:.8f}"
    )


def main():
    if connection.settings_dict["NAME"] != "sombra" or connection.schema_name != "juliani":
        raise RuntimeError("A sonda requer o banco sombra e o schema juliani.")

    erros_sql = []

    def registrar_erro(tipo, erro, traceback):
        if erro is not None:
            erros_sql.append(erro)

    def somente_select(execute, sql, params, many, context):
        with ExitStack() as consulta:
            consulta.push(registrar_erro) [nao verificado]
            if many or not sql.lstrip().upper().startswith("SELECT "):
                raise RuntimeError("A sonda aceita somente consultas SELECT.")
            return execute(sql, params, many, context)

    agora = timezone.now()
    with connection.execute_wrapper(somente_select):
        for cid, data_iso in DIAS:
            linha = sondar(cid, datetime.date.fromisoformat(data_iso), agora)
            # Relanca falha SQL sob os fallbacks da grade (app/escala/utils.py:1245).
            if erros_sql:
                raise erros_sql[0]
            print(linha, flush=True)


main()
```
=== FIM ===

| Import | Arquivo:linha na árvore `a558b4740` |
|---|---|
| `datetime` | `app/escala/utils.py:15` |
| `json` | `app/config/esteira.py:13` |
| `sys` | `app/manage.py:4` |
| `ExitStack` | `app/ponto/services/vigia_de_hora.py:131` |
| `SimpleNamespace` | `app/ponto/services/credito_parcial.py:13` |
| `connection` | `app/escala/management/commands/hub_smoke.py:5` |
| `Q` | `app/ponto/turnos.py:2866` |
| `timezone` | `app/escala/utils.py:16` |
| `Colaborador` | `app/colaboradores/models.py:283` |
| `CelulaDia` | `app/escala/models.py:1646`, `app/escala/models.py:1683`, `app/escala/models.py:1791` |
| `_marcar_ausencias` | `app/escala/utils.py:1195` |
| `montar_grade_prevista_periodo_por_turno` | `app/escala/utils.py:1342` |
| `Ausencia` | `app/ponto/models.py:663`, `app/ponto/models.py:666`, `app/ponto/models.py:676`, `app/ponto/models.py:771`, `app/ponto/models.py:818` |
| `TipoAusencia` | `app/ponto/models.py:565`, `app/ponto/models.py:584` |
| `_dia_das_batidas_puro` | `app/ponto/turnos.py:3056` |
| `_q_cobertura` | `app/ponto/turnos.py:2864` |
| `batidas_apuraveis` | `app/ponto/turnos.py:2963` |
| `limites_da_parcial_no_dia` | `app/ponto/turnos.py:2663` |

SONDA-ADJUDICA: pronta | dias=28 | prova: app/escala/utils.py:2155, app/ponto/motor_calculo_v2.py:453, app/ponto/services/dia_pago.py:431

_10052 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
