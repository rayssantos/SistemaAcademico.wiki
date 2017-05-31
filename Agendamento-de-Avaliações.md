### DESCRIÇÃO

1.Agendar avaliação para ser realizada em alguma turma em específico  

### ATORE(S)

1.Professor

### PRÉ-CONDIÇÕES

1.Cadastrar aluno

2.Cadastrar turma

3.Cadastrar disciplina

4.Cadastrar professor

### FLUXO PRINCIPAL

1.O professor acessa a tela de agendar avaliação

2.Sistema abre a seleção de turma que fazem parte da grade de aulas do referido professor

3.Ele seleciona a(s) turma(s) para a qual será marcada uma avaliação e seleciona a opção "agendar avaliação"

4.Uma tela de opções de disciplina é exibida

5. O professor seleciona a disciplina desejada, os assuntos que cairá na prova e a data que ocorrerá a prova

6.Clica em "Finalizar agendamento"

7. Validação da RN1

### FLUXOS ALTERNATIVOS

1.Usuário digita uma data de final de semana, feriado ou num horário que já existe uma prova marcada, ou ainda em algum dia que não terá aula da referida disciplina

2.O sistema exibe mensagem "Data não permitida"

3.O sistema não conclui o agendamento

### ESTRUTURA DE DADOS

1.NOTAS DO ALUNOS

### REGRAS DE NEGÓCIO

RN1 (Validar data de agendamento)

1.O sistema permite que seja agendado provas em finais de semana, feriados ou em dias em que não há a referida disciplina

2.O sistema não permite que sejam marcadas duas provas no mesmo horário

3.É obrigatório preencher o campo de "conteúdo da prova" para realizar o agendamento, caso contrário o mesmo não poderá ser concluído