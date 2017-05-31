DESCRIÇÃO

Agenda uma avaliação

ATORES

Professor
PRÉ-CONDIÇÕES

cadastro de alunos
cadastro de professor
cadastro de disciplina
cadastro de turma
FLUXO PRINCIPAL

O usuário entra no sistema de avaliações
O sistema verifica o ID do professor
O sistema verifica a disciplina associada
O usuário entra no sistema turma
O sistema verifica os dados da turma
O usuário agenda uma avaliação ou trabalho
O sistema verifica a integridade do agendamento
O sistema exibe a mensagem "Atividade agendada com sucesso, um código foi gerado e armazenado"
FLUXOS ALTERNATIVOS

Já existe uma atividade nesse dia por esse professor
O usuário agenda uma avaliação ou trabalho
O sistema verifica a integridade do agendamento
O sistema exibe a mensagem "Já existe uma atividade agendada para esse dia"
O sistema retorna a tela inicial
ESTRUTURA DE DADOS

Disciplina
Turma
Professor
Código de atividade
REGRAS DE NEGÓCIO

(RN1)O sistema não deve permitir o agendamento de mais que uma atividade no mesmo dia para o mesmo professor
(RN2)O sistema não deve permitir um agendamento com o mesmo código de atividade