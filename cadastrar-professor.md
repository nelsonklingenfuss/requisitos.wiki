### DESCRIÇÃO
Efetuar o cadastro do aluno no sistema.

### ATORES
Secretaria.

### PRÉ-CONDIÇÕES
Ser responsável por uma disciplina.

### FLUXO PRINCIPAL
1. O usuário acessa o cadastro de professores.
2. Sistema exibe os professores já cadastrados.
3. Usuário seleciona "INCLUIR".
4. Sistema exibe a tela de cadastro de professores com os campos: NOME, TURNO, CURSO, DISCIPLINA.
5. O usuário preenche todos os campos.
6. Usuário clica em "SALVAR".
7. O sistema valida as informações de acordo com as regras: RN1, RN2.
8. Sistema exibe mensagem de sucesso "Professor cadastrado feito com sucesso".

### FLUXOS ALTERNATIVOS
* Nome de professor duplicado
* Sistema valida regra de negocio RN1.

### ESTRUTURAS DE DADOS

(professor)

* Nome.
* Disciplina responsável.

### REGRAS DE NEGÓCIO

(R1) Validar o nome de professor

O sistema deve permitir o cadastro de professores com um nome já existente se eles tiverem um cadastro diferente.