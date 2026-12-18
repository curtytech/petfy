1. Requisitos Funcionais (RF)
Código	Módulo	Descrição
RF-01	Auth & Perfis	Cadastro, login e recuperação de senha com papéis: cliente, prestador e admin.
RF-02	Gestão de Pets	CRUD de pets do cliente (nome, espécie, raça, porte, idade, vacinas/observações médicas, comportamento).
RF-03	Catálogo de Serviços	Cadastro de serviços pelos prestadores nas categorias banho_e_tosa, passeio, veterinario e outros (ex.: adestramento, creche, táxi pet), com preço, duração e modalidade (presencial, clínica ou domicílio).
RF-04	Busca e Filtros	Busca por categoria, localização/bairro, faixa de preço, porte do pet, data/horário disponível e avaliação média.
RF-05	Agenda do Prestador	Definição de dias/horários de atendimento, bloqueios pontuais e capacidade simultânea (ex.: quantos pets por slot).
RF-06	Agendamento	Seleção de pet, serviço, prestador e horário livre; criação de reserva com status inicial pendente ou confirmado.
RF-07	Gestão de Reservas	Confirmação, recusa, reagendamento, check-in/conclusão e cancelamento por cliente ou prestador.
RF-08	Avaliações	Avaliação por estrelas (1–5) e comentário apenas após agendamento concluido.
RF-09	Histórico & Prontuário	Consulta de atendimentos passados, registros veterinários/observações de tosa e comprovantes.
RF-10	Notificações	Alertas internos no app (e opcionalmente webhook/e-mail) para solicitações, confirmações e lembretes.
RF-11	Painel Admin	Moderação de prestadores, categorias, denúncias e visualização de métricas gerais.

2. Requisitos Não Funcionais (RNF)
Código	Categoria	Especificação
RNF-01	Performance	Endpoints de leitura (GET) com resposta p95 abaixo de 300 ms em carga local/moderada e paginação obrigatória em listagens.
RNF-02	Persistência (SQLite)	Uso de SQLite com modo WAL, chaves estrangeiras ativadas (PRAGMA foreign_keys = ON) e índices em provider_id, category, scheduled_at e status.
RNF-03	Segurança	Senhas com bcrypt/argon2, JWT em cookie HttpOnly ou header seguro, validação de schema (Zod/Joi), rate limiting e CORS restrito.
RNF-04	Responsividade	Interface mobile-first em Vue.js + Tailwind CSS, utilizável em telas de 360px a desktops sem quebra de layout.
RNF-05	Confiabilidade	Controle transacional (BEGIN IMMEDIATE / transações SQLite) na criação de agendamentos para evitar duplo agendamento no mesmo slot.
RNF-06	Manutenibilidade	API REST versionada (/api/v1), separação em routes, controllers, services, repositories e migrations SQL versionadas.
RNF-07	Observabilidade	Logs estruturados de erro e requisições (sem expor tokens ou dados sensíveis) + endpoint de /health.

3. Regras de Negócio (RN)
•	RN-01 (Conflito de horário): Um prestador não pode ter dois agendamentos ativos (pendente, confirmado, em_andamento) sobrepostos no mesmo slot, respeitando sua capacidade configurada.
•	RN-02 (Restrição por porte e espécie): O sistema deve impedir ou alertar se o pet não se enquadra nas restrições do serviço (ex.: serviço exclusivo para cães de pequeno porte).
•	RN-03 (Validação sanitária em banho/creche): Para banho, tosa, creche e serviços coletivos, pode ser exigido status vacinal atualizado ou aviso explícito de responsabilidade do tutor.
•	RN-04 (Janela de cancelamento): Cancelamentos feitos dentro do prazo mínimo (ex.: menos de 12h ou 24h antes) podem aplicar taxa/multa ou marcar falta (no_show) do cliente.
•	RN-05 (Elegibilidade para review): Só é permitido publicar avaliação após o status do agendamento mudar para concluido, limitado a 1 avaliação por agendamento.
•	RN-06 (Comissão do marketplace): A taxa da plataforma é calculada no backend no momento da reserva (nunca confiada ao payload do frontend), preservando o snapshot de preço e comissão no registro.
•	RN-07 (Escopo veterinário): Funcionalidades de teleorientação/prontuário não substituem atendimento emergencial presencial; serviços clínicos exigem registro profissional (CRMV) verificado pelo admin.
•	RN-08 (Integridade de exclusão): Usuários, pets ou serviços com histórico de agendamentos não devem ser apagados fisicamente (usar soft delete / is_active = 0).

