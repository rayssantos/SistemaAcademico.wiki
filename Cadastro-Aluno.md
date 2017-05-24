### Cadastro aluno

### DESCRIÇÃO
O sistema irá cadastrar o aluno no banco de dados do sistema acadêmico.

### ATORES

1. Aluno

2. Responsável

3. Secretário

### PRÉ-CONDIÇÕES
1. Cadastrar turma

2. Cadastrar curso

3. Cadastrar Disciplina

### FLUXO PRINCIPAL

1. A secretária responsável pelo cadastramento do aluno entra com seu perfil de usuário;

2. Acessa a tela de cadastros;

3. A secretária inseri informações sobre o usuário (Nome, CPF, Endereço, Data de nascimento, Opção de curso);

4. Salvar todos os dados;

5. O cadastro é gerado após a confirmação do sistema através da mensagem "Cadastro efetuado com sucesso!";

### FLUXOS ALTERNATIVOS
1. Aluno já tem cadastro no sistema;

2. Caso o aluno já tenha cadastro no sistema é exibido a mensagem de alerta "Já possui cadastro";

3. CPF não registrado;

4. Caso o aluno esteja com o CPF inativo;



### ESTRUTURA DE DADOS 
1. Nome

2. Nome do responsável 

3. CPF do aluno (caso haja)

4. CPF do responsável (obrigatório)

5. Telefone do responsável

6. Endereço do aluno e responsável 


### REGRAS DE NEGÓCIO

RN1. Caso o aluno seja menor de idade é necessário que haja um responsável para o cadastro.

RN2. É indispensável que o responsável pelo aluno tenha CPF

RN3. O Sistema deve negar a realização do cadastro caso já haja um cadastro feito com CPF utilizado