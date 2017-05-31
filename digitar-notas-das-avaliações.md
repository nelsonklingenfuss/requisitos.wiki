DESCRIÇÃO

Insere a nota de avaliações previamente corrigidas

ATORES

Professor
PRÉ-CONDIÇÕES

Cadastro de alunos
Cadastro de professor
Cadastro de Disciplina
Cadastro de Turmas
FLUXO PRINCIPAL

Usuário entra na sistema de avaliações
O sistema verifica o ID do professor
O sistema Verifica a disciplina associada
O usuário entra nas turmas e seleciona o aluno
O sistema verifica a seleção
o usuário seleciona a avaliação
O sistema verifica a seleção
O usuário digita a nota da avaliação
O sistema verifica a integridade da nota
O sistema exibe a mensagem "Nota atualizada com sucesso"
FLUXOS ALTERNATIVOS

Nota já existe
O usuário digita a nota
O sistema verifica a integridade da nota
O sistema exibe a mensagem "Nota já publicada"
O sistema retorna a tela inicial
Aluno não fez a prova
O usuário seleciona a avaliação
O sistema verifica a seleção
O sistema exibe a mensagem "O aluno não realizou essa prova"
O sistema volta a tela inicial
Aluno não existe
O usuário entra nas turmas e seleciona o aluno
O sistema verifica a seleção
O sistema exibe a mensagem "Aluno inexistente ou inválido"
O Sistema volta a tela inicial
REGRAS DE NEGÓCIO

Nome do aluno
Disciplina
Turma
Professor
Código da avaliação
REGRAS DE NEGÓCIO

(RN1)O sistema não deve admitir notas duplicadas
(RN2)O sistema não deve permitir a digitação de uma nota que o aluno não possui
(RN3)O sistema não deve permitir a inclusão de uma nota associada a um aluno inválido ou inexistente