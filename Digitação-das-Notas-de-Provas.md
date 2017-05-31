### DESCRIÇÃO
1.Inserir notas das avaliações, trabalhos ou boletim no sistema

### ATORE(S)
1.Professor

### PRÉ-CONDIÇÕES
1.Cadastrar aluno

2.Cadastrar turma

3.Cadastrar disciplina

4.Cadastrar professor

5.Cadastrar responsável

### FLUXO PRINCIPAL
1.Usuário acessa a tela de gerenciamento de notas dos alunos

2.Sistema mostra a seleção de turmas na qual o professor dá aula (apenas do ano letivo atual)

3.Usuário seleciona turma na qual está o(s) aluno(s) que terá sua nota inserida

4.Sistema vai exibir alunos enturmados naquela turma, com um text box para a nota de cada avaliação feita

5.Usuário digita as notas dos alunos no text box

6.Usuário clica em "ATUALIZAR NOTA DAS AVALIAÇÕES"

7.Validar RN1 (Validar nota)

8.Sistema vai atualizar a tela de gerenciamento de notas do aluno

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
