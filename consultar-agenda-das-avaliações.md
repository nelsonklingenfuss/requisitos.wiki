DESCRIÇÃO

Permite a consulta para verificar o agendamento de atividades

ATORES

Professor
PRÉ-CONDIÇÕES

Agendamento de avaliações
FLUXO PRINCIPAL

O usuário entra no sistema de avaliações
O sistema verifica o ID do professor
O sistema verifica a disciplina associada
O usuário entra no sistema turma
o sistema verifica os dados de turma
O usuário verifica as atividade agendadas
o usuário finaliza a operação
O sistema exibe a mensagem "Um código de consulta foi gerado e armazenado"
FLUXOS ALTERNATIVOS

Não existe atividade agendadas
o sistema verifica os dados de turma
O sistema exibe a mensagem "Não existem atividades agendadas"
O sistema retorna a tela inicial
ESTRUTURA DE DADOS

Disciplina
Turma
Professor
Agendamentos
REGRAS DE NEGÓCIO

(RN1)Caso não haja agendamentos, o sistema deve informar o usuário e retornar a tela inicial