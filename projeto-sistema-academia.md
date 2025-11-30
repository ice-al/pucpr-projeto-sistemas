**PONTIFÍCIA UNIVERSIDADE CATÓLICA DO PARANÁ (PUCPR)**

Alice Fernanda Soldi Nardelli

**Atividade Prática da disciplina de Projeto de Sistemas de Informação**

Curso de Análise e Desenvolvimento de Sistemas

Curitiba - Paraná

2025

Alice Fernanda Soldi Nardelli

**Atividade Prática da disciplina de Projeto de Sistemas de Informação**

Curso de Análise e Desenvolvimento de Sistemas

> Relatório final, apresentado a Universidade PUCPR, como requisito parcial de avaliação para a conclusão da disciplina de Projeto de sistemas de Informação.

Curitiba, Paraná 25 de novembro de 2025.

# Sumário

[1. Diagrama de Casos de Uso - Sistema da Academia [4](#diagrama-de-casos-de-uso---sistema-da-academia)](#diagrama-de-casos-de-uso---sistema-da-academia)

[2. Especificação do Caso de Uso - Agendar Avaliação Física [6](#_Toc215345469)](#_Toc215345469)

[3. Diagrama de Classes — Sistema Academia [9](#section-2)](#section-2)

# 1. Diagrama de Casos de Uso - Sistema da Academia

O diagrama sintetiza o escopo funcional do Sistema Academia, relacionando atores (Aluno, Professor, Administrador e Médico) às funcionalidades em três contextos de uso: terminais internos, web/mobile e backoffice. As integrações com autenticação e financeiro aparecem como pontos de acoplamento para preservar o sistema legado de pagamentos. A seleção de casos prioriza consulta de treinos, agendamento, acompanhamento de evolução, comunicação exportações gerenciais, alinhando fidelização do aluno e controle operacional.<img src="imagens/media/image1.png" style="width:3.64861in;height:7.56383in" /><span id="_Toc215345469" class="anchor"></span>

## 

## 

## 2. Especificação do Caso de Uso - Agendar Avaliação Física

Permite ao aluno agendar, reagendar ou cancelar uma avaliação física com profissional habilitado, com confirmação/notificação e integração financeira quando aplicável.

Atores envolvidos: Aluno (principal); Sistema de Autenticação (login); Médico/Profissional (notificado); Sistema Financeiro (quando houver cobrança).

Condições  
• Aluno autenticado no sistema.  
• Agenda de profissionais com slots disponíveis.  
• Políticas definidas de antecedência, no-show e remarcação.

Fluxo principal

1.  Acesso à função “Agendar Avaliação Física”.

2.  Exibição de datas e horários disponíveis (local, profissional, duração).

3.  Seleção do slot pelo aluno.

4.  Validação de políticas (antecedência, conflito de agenda).

5.  Reserva do slot e registro do agendamento.

6.  Envio de confirmação ao aluno e notificação ao profissional.

7.  Registro do compromisso nas agendas do aluno e do profissional.

8.  Marcação para exportação ao financeiro quando houver cobrança.

9.  Agendamento confirmado.

Fluxos alternativos  
A1 — Reagendar: liberação do slot anterior, retorno à seleção e atualização da marcação financeira quando aplicável.  
A2 — Cancelar: verificação de política; liberação do slot; notificação ao profissional; registro na agenda; possível estorno/cobrança.  
A3 — Avaliação gratuita/promocional: não há marcação para exportação e o caso encerra após a confirmação.

Exceções  
E1 — Ausência de slots: apresentação de indisponibilidade e sugestão de alternativas ou lista de espera.  
E2 — Conflito de agenda: solicitação de nova escolha.  
E3 — Falha de notificação: confirmação in-app com protocolo e reenvio programado.

Regras  
RN-01: antecedência mínima (ex.: 24 h) para agendar, reagendar ou cancelar.  
RN-02: política de no-show (multas/limites) quando aplicável.  
RN-03: integração financeira com marcação de aluno, profissional, data e valor.  
RN-04: acessibilidade (WCAG AA) nas telas e avisos.  
RN-05: auditoria de operações (timestamp, usuário, motivo).

Resultados  
Agendamento registrado e visível nas agendas; notificações enviadas ou reprogramadas; marcação para exportação financeira quando aplicável.

<img src="imagens/media/image2.png" style="width:2.03191in;height:8.16497in" alt="Diagrama O conteúdo gerado por IA pode estar incorreto." />

### 

### 

### 

### 3. Diagrama de Classes — Sistema Academia

A modelagem adota herança de Usuário para Aluno, Professor, Médico e Administrador, evitando duplicidade de atributos comuns. As associações centrais ligam Aluno a Treino, Avaliação Física e Evolução Física, e introduzem Agenda e Item Agenda para compromissos com início, fim, tipo e status. Exportação Financeira é mantida como artefato de integração associado ao aluno e gerado por rotinas administrativas. O resultado é um núcleo mínimo, coeso e extensível.<img src="imagens/media/image3.png" style="width:5.90556in;height:3.47361in" alt="Texto O conteúdo gerado por IA pode estar incorreto." />Parte superior do formulário

Parte inferior do formulário

<img src="imagens/media/image4.png" style="width:5.89792in;height:2.91667in" />
