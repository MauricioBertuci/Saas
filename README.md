# SaaS de Agendamento para Profissionais de Beleza
Plataforma SaaS para agendamento online, voltada a microempreendedores da área da beleza (cabeleireiros, barbeiros, manicures, esteticistas etc.), com foco em organização de agenda, redução de faltas e gestão simples do dia a dia.

## 🎯 Objetivo do Produto

Resolver problemas comuns de profissionais autônomos:

Agenda desorganizada
Conflito de horários
Clientes que esquecem ou faltam
Falta de visão clara dos agendamentos

O sistema fornece:

Link público de agendamento
Agenda interna para o profissional
Serviços configuráveis
Notificações automáticas
Modelo de assinatura mensal

## 🧩 Funcionalidades Principais

Público (Clientes)
Acesso via link público do profissional
Visualização de serviços e preços
Seleção de data e horário disponíveis
Confirmação de agendamento
Recebimento de notificações

Profissional

Cadastro e autenticação
Configuração de perfil público
Cadastro de serviços (duração e preço)
Agenda diária e semanal
Cancelamento e remarcação de horários
Histórico de agendamentos

Sistema

Controle de conflitos de horário
Regras de funcionamento por dia da semana
Logs de notificações
Estrutura preparada para monetização por planos

## 🏗️ Arquitetura
Backend
Python
FastAPI
Arquitetura MVC
Autenticação JWT
API REST

Frontend
React
HTML5 + CSS3
Consumo de API REST
Separação por telas e componentes

Banco de Dados
Relacional (PostgreSQL ou MySQL)
Modelagem orientada a produção
Integridade referencial

Infraestrutura
Deploy em cloud (ex: Azure)
Variáveis de ambiente
HTTPS
Migrações versionadas

## 🗂️ Modelagem de Dados (resumo)

Entidades principais:
users
professionals
services
appointments
business_hours
blocked_times
plans
subscriptions
notification_logs
O modelo foi desenhado para escala futura, evitando refatorações estruturais.

## 🔔 Notificações

Canal principal: Email
Tipos:
Confirmação de agendamento
Lembrete 24h antes
Lembrete 1h antes
Cancelamento
Todas as tentativas são registradas em log
A arquitetura está preparada para futura integração com SMS e WhatsApp.

## 🧪 Qualidade e Confiabilidade

Validação de dados no backend
Tratamento global de erros (404 / 500)
Logs de erros e eventos críticos
Histórico imutável de agendamentos
Backup de banco recomendado em produção

## 📦 Padrão de Commits

O projeto utiliza Conventional Commits.
Exemplo:
feat(appointments): criar lógica de bloqueio de horários
fix(agenda): corrigir conflito ao remarcar agendamento

Tipos aceitos:
feat
fix
refactor
perf
test
docs
chore
build

## 🚀 Status do Projeto

MVP em desenvolvimento
Arquitetura preparada para produção
Evolução planejada por sprints
Roadmap focado em escalabilidade e monetização

## 📌 Observações Importantes

Não utiliza automações não oficiais (bots ilegais)
Prioriza estabilidade e regras de negócio claras
Funcionalidades fora do MVP são planejadas, não improvisadas

## 📄 Licença

Projeto proprietário.
Uso comercial sujeito à autorização do mantenedor.

## 🔧 Próximos Passos Planejados

Integração com gateway de pagamento
SMS como canal complementar
WhatsApp como feature premium

Multi-profissionais por conta

Relatórios operacionais
