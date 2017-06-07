### DESCRIÇÃO

1.Inserir notas dos trabalhos no sistema

### ATORE(S)
1.Professor

### PRÉ-CONDIÇÕES
1.Cadastrar aluno

2.Cadastrar turma

3.Cadastrar disciplina

4.Cadastrar professor

### FLUXO PRINCIPAL
1.Usuário acessa o menu de notas de trabalho

2.Sistema mostra a seleção de turmas na qual o professor dá aula

3.Usuário seleciona turma na qual o aluno a receber a nota esta inserido

4.Usuário digita as notas dos alunos no campo notas

6.Usuário clica em "atualizar notas"

7.Validar RN1 (Validar nota)

8.Sistema vai atualizar a tela de menu de notas de trabalho

### FLUXOS ALTERNATIVOS
1.Usuário digita uma nota inválida

2.O sistema exibe a mensagem "Nota inválida!"

3.O sistema não efetua a atualização e deixa como estava antes

### ESTRUTURA DE DADOS
1.CPF ALUNO

2.NÚMERO TURMA

3.NOTA

### REGRAS DE NEGÓCIO

RN1 Validar nota

1.O sistema não aceita notas maiores que dez ou menores que 7

RN2 Validar prazo de entrega de nota

1.As notas devem ser entregues no prazo especificado