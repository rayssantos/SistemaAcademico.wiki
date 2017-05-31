### DESCRIÇÃO
O sistema irá cadastrar informações sobre o professor no sistema acadêmico

### ATORES
1.Professor

2.Secretário

### PRÉ-CONDIÇÕES
1. Cadastrar turma
2. Cadastrar curso
3. Cadastrar Disciplina

### FLUXO PRINCIPAL

1. A secretária responsável pelos cadastramentos acessa o sistema com seu perfil de usário;

2. Acessa a tela de cadastros ;

3. Inseri informações sobre o professor (Nome, CPF, Endereço, Data de nascimento, telefone, disciplinas);

4. Salvar todos os dados;

5. O cadastro é gerado após a confirmação do sistema através da mensagem "Cadastro efetuado com sucesso!";

### FLUXOS ALTERNATIVOS
1. O professor já tem cadastro no sistema;
2. Caso o professor já tenha cadastro no sistema é exibido a mensagem de alerta "Já possui cadastro";



### ESTRUTURA DE DADOS 
1. Nome
2. Nome do responsável 
3. CPF do aluno (caso haja)
4. CPF do responsável (obrigatório)
5.Telefone do responsável
6.Endereço do aluno e responsável 


### REGRAS DE NEGÓCIO

RN1. Caso o aluno seja menor de idade é necessário que haja um responsável para o cadastro.
RN2. É indispensável que o responsável pelo aluno tenha CPF
RN3. O Sistema deve negar a realização do cadastro caso já haja um cadastro feito com CPF utilizado