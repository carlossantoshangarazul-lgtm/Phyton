
# GOVERNANÇA IA - V32_REV32

Esta é a descrição técnica e funcional do seu Portal de Governança IA V32_Rev32 (Versão Ouro). O código foi desenvolvido em Python para o ambiente Google Colab, integrando uma interface de usuário rica com armazenamento em nuvem e automação de alertas.

🛡️ Descrição do Sistema: Dashboard Governança IA
O sistema é um Hub de Gestão de Riscos e Ativos de Inteligência Artificial, projetado para catalogar, monitorar e auditar o uso de IAs dentro de uma organização. Ele transforma uma planilha do Google Sheets em um software de gestão com controle de acesso e automação.

1. Arquitetura e Integrações
Interface (Front-end): Construída com ipywidgets e estilizada com CSS Inline, garantindo um visual moderno (Inter Font, Shadow Cards, Responsive Layout) dentro do próprio notebook.

Banco de Dados (Back-end): Utiliza o Google Sheets como banco de dados relacional via biblioteca gspread.

Automação (Alertas): Integração com o protocolo SMTP (Gmail) para envio de e-mails transacionais em tempo real.

Segurança: Sistema de login com dois níveis de privilégio (Admin e Usuário) e autenticação OAuth2 do Google.

2. Módulos Funcionais (As 5 Abas)
📝 Registro (Inventário)
É o coração do sistema. Permite a entrada de 10 pontos de dados críticos para a governança:

Identificação: Nome do projeto e Tecnologia (ChatGPT, Gemini, etc).

Financeiro/Estratégico: Valor esperado (ROI) e Aprovador.

Segurança e Dados: Origem das fontes, Tipo de Conta (Corporativa vs Pessoal), Classificação de Confidencialidade e impacto LGPD.

Ação: Ao salvar, os dados vão para a planilha e um e-mail é disparado imediatamente.

📊 Métricas (Dashboard Analítico)
Exclusivo para o perfil Admin, este módulo processa os dados brutos e gera:

KPIs de Volume: Total de projetos e contagem por tipo de conta.

KPIs de Risco: Monitoramento crítico de quantos projetos envolvem dados LGPD.

Visão por Tecnologia: Gráficos de barras textuais indicando a popularidade de cada IA na empresa.

🖼️ Diagrama (Workflow)
Uma visualização educativa que ensina ao usuário o ciclo de vida de uma IA na empresa, passando pelas fases de Registro, Triagem de Risco, Auditoria de Compliance e Monitoramento Final.

📋 Histórico
Permite que o administrador visualize as últimas 10 entradas da planilha mestre sem precisar sair da interface do portal, facilitando auditorias rápidas.

💡 Manual / FAQ
Documentação integrada para guiar o preenchimento correto, explicando termos técnicos e políticas de classificação de dados da empresa.

3. Diferenciais Técnicos da "Versão Ouro"
Log de Atividades: Um terminal estilo "Matrix" (preto e amarelo) no topo da tela que informa cada ação do sistema (sucesso no login, erro de conexão, envio de e-mail).

Feedback Visual de Risco: Campos sensíveis como "LGPD" e "Confidencialidade" possuem bordas vermelhas (card-risk) para alertar o usuário sobre a importância daquela informação.

Resiliência: Tratamento de exceções (try/except) em todas as operações de rede (Planilha e E-mail).

📑 Resumo dos Fluxos de Dados
Entrada: Usuário preenche o formulário.

Processamento: O Python valida os campos e gera um carimbo de data/hora (Timestamp).

Saída A (Persistência): Gravação em linha na Google Sheet mestre.

Saída B (Notificação): Envio de HTML formatado do Remetente (GOVIA) para o Destinatário (COLABS).

[Google Colabs_Governança de IA_Fase 01_Mapeamento Inicial_rev08.ipynb](https://colab.research.google.com/drive/18QWYZeqyB5AtVlMOhfVKip2BwRQvFED4#scrollTo=3PEkx-cdlIHV
)