### DESCRIÇÃO

O sistema ira incluir o aluno cadastrado em uma turma

### ATORES

1.Secretária

### PRÉ-CONDIÇÕES

1.Cadastrar Aluno

2.Cadastrar Turma

### FLUXO PRINCIPAL

1. usuário responsável pela efetuação da enturmação acessa a tela de enturmação

2.Sistema mostra a seleção de turmas do ano atual

3.Usuário seleciona turma desejada

4.Sistema vai exibir os alunos que já estão inseridos na turma

5.Usuário seleciona consulta de alunos

6.Sistema exibe tela de consulta

7.Usuário seleciona aluno(s) a serem enturmados e clica no botão enturmar

8.Validar RN1

9.Validar RN2 

10.Validar RN3 

11.Sistema atualiza a tela de enturmação 

12.Usuário seleciona os alunos que serão inseridos na turma

13vgb.Usuário clica em "ENTURMAR"

15.Sistema valida as informações de acordo com as regras: RN1

16.Sistema exibe mensagem "Enturmação realizada"

### FLUXOS ALTERNATIVOS

Fluxo alternativo - Passo 8 (verificar o limite de alunos por turma)

1.Usuário seleciona mais alunos do que permitido no limite do cadastro da turma

2.O sistema exibe mensagem "Limite de turma excedido"

3.O sistema não autoriza a enturmação

### ESTRUTURA DE DADOS

1.ENTURMAÇÃO

2.TURMA

3.ALUNO

4.DATA

5.FUNCIONÁRIO

### REGRAS DE NEGÓCIO

RN1.Validar limite de alunos por turma

RN2.Se a quantidade de alunos exceder o limite, o sistema nao efetua a enturmação

RN3. O Sistema não deve permitir enturmação de alunos que estão com debito referente a mensalidade em aberto