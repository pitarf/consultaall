# Manual do Usuário - Detetive Buscas

## Consultas de Alta Performance
- **Velocidade e Precisão:** Utilize diferentes chaves (CPF, Nome, Telefone, E-mail). Graças ao nosso sistema de cache inteligente, se você buscar os mesmos dados nas últimas 48 horas, o resultado é instantâneo.
- **Transparência:** O sistema informa exatamente o custo de cada módulo antes de você confirmar a busca.

## Painel Financeiro e Usabilidade
- **Extrato Real:** Acompanhe cada movimentação de saldo. Recargas via Pix são creditadas automaticamente em segundos.
- **Fluxo Inteligente:** Faltou saldo? A plataforma sugere atalhos diretos e botões rápidos ("Recarregar Agora") para você colocar saldo sem interromper sua jornada.
- **Acessibilidade Mobile:** Uma experiência 100% responsiva. No celular, utilize o menu lateral (hambúrguer) para acessar facilmente o seu histórico, perfil e suporte.
- **Histórico Eterno:** Suas consultas ficam salvas para sempre. Você pode revisitar qualquer resultado anterior sem pagar nada a mais por isso.

## Segurança e Perfil
- **Login Instantâneo:** Acesse ou crie sua conta em segundos utilizando sua conta Google (Google OAuth2).
- **Proteção:** Suas informações e senhas (quando aplicável) são criptografadas com tecnologia de ponta.
- **Suporte Direto:** Em caso de dúvidas, utilize o botão de WhatsApp na barra lateral para falar com um atendente humano.

## Recursos de Administrador
- **Dashboard Analítico:** Visualize a saúde financeira do site e o ranking dos serviços mais procurados.
- **Modo Teste:** Possibilidade de realizar consultas de demonstração sem custo para validação do sistema.
- **Gestão de Auditoria:** Acesso completo aos logs de sistema para suporte técnico rápido ao cliente, incluindo a aba para monitorar solicitações de bloqueio de dados.
- **Gestão de Usuários e Ajustes de Saldo:** Capacidade de adicionar/remover saldos via Ajuste Simples ou validar transações Pix manualmente de forma rápida e simplificada (sem a necessidade de digitar o ID externo do Pix, caso o administrador queira apenas confirmar pelo valor recebido no banco), garantindo o crédito ágil na conta do cliente e o faturamento do site atualizado com precisão.

## Conformidade LGPD & Proteção de Dados (Opt-out)
- **Bloqueio de Visualização (Opt-out):** Em conformidade com a LGPD, os titulares de dados podem, a qualquer momento, solicitar o bloqueio e a restrição da exibição de suas informações de CPF nas buscas internas.
- **Como Solicitar:** Acesse o link "Proteção de Dados (LGPD)" no rodapé da página principal corporativa, preencha o formulário formal informando Nome, CPF, E-mail e o motivo. As solicitações são recebidas instantaneamente pelo administrador e processadas de forma prioritária em até 48 horas comerciais.

## Alternador de Visualização (Tema Clean / Dark)
Para proporcionar o maior conforto visual aos usuários e administradores da plataforma, implementamos um sistema dinâmico de temas:
- **Modo Clean (Claro):** Ideal para uso diurno ou ambientes corporativos, com excelente contraste, fundo branco leve e sombras sutis de design minimalista.
- **Modo Dark (Escuro):** Ideal para uso noturno ou sessões de busca prolongadas, reduzindo a fadiga ocular com o tradicional design glassmorphism premium.
- **Como Alternar:** No painel do usuário (`/dashboard`) ou painel de controle do administrador (`/admin`), clique no ícone de Sol ☀️ ou Lua 🌙 localizado no cabeçalho superior (ao lado do saldo da sua carteira). A plataforma memoriza instantaneamente a sua escolha para todas as próximas visitas. O alternador também está disponível no canto superior direito das telas de login e cadastro.## Gestão de Páginas SEO & Blog (Apenas Administradores)
No painel administrativo, há duas novas ferramentas para gerenciar a indexação orgânica e o tráfego do site:
- **Páginas SEO:** No menu lateral do admin, clique em "Páginas SEO". Lá você pode criar páginas personalizadas (ex: `/consulta-cpf`). Ao preencher o formulário, o sistema criará as meta tags corretas para o Google, adicionará a página ao Sitemap automático e cuidará dos cabeçalhos. Se você mudar a URL de uma página existente, o sistema fará um redirecionamento 301 automático (impedindo erros 404).
- **Blog & Conteúdo:** Clique em "Blog" para gerenciar artigos e categorias. Você pode cadastrar categorias de postagens e criar artigos completos informando autor, imagem de capa, descrição meta e o conteúdo em HTML rico. O blog ficará disponível publicamente em `/blog` para atrair tráfego e consolidar a marca de forma orgânica.

## Novidades da Versão (v0.9.1)

### 1. Teste de Busca Interativo na Homepage
Agora você pode experimentar a ferramenta antes mesmo de se cadastrar:
- Na página inicial do site, digite um CPF, Placa de Veículo ou Telefone no campo de busca.
- A plataforma simulará o processo de checagem em tempo real e exibirá uma prévia resumida (com dados parcialmente ocultos/mascarados) mostrando o que foi localizado.
- Para revelar o relatório completo, basta clicar no botão de revelação e criar sua conta grátis.

### 2. Busca Segura por Nome (Escolha de Homônimo)
Ao pesquisar por Nome e Sobrenome, o sistema exibe uma tela com os homônimos encontrados (com dados parciais mascarados de Nascimento e Mãe para identificação):
- A pesquisa inicial é inteiramente gratuita e serve para você confirmar que achou a pessoa certa.
- O seu saldo só será consumido no momento em que você clicar no perfil correspondente e confirmar a abertura da consulta detalhada.

### 3. Links Rápidos de Consulta
Na página inicial do site, você encontra atalhos diretos para as páginas explicativas de cada tipo de pesquisa:
- Consulta de CPF
- Consulta de telefone
- Consulta de placa
- Consulta de CNPJ
- Consulta por nome
- Consulta de processos judiciais
Cada uma destas páginas explica o funcionamento técnico de cada consulta e a finalidade recomendada para cada busca.

## Consulta de Processos Judiciais (/dashboard/processos)
Agora você pode consultar o histórico de processos judiciais de qualquer pessoa física ou jurídica diretamente no painel:
- **Pessoa Física (CPF):** Localiza ações cíveis, criminais, trabalhistas e execuções no âmbito Estadual (TJ) e Federal (TRF).
- **Pessoa Jurídica (CNPJ):** Pesquisa processos cíveis, fiscais e trabalhistas em que a empresa figura como ré, autora ou executada.
- **Nome Completo:** Permite buscar pelo nome completo com filtro opcional por Estado (UF). O sistema lista os candidatos homônimos primeiro de forma gratuita, permitindo que você confirme a pessoa antes de debitar seu saldo.
- **Opções de Consulta e Tabela de Preços:**
  - **Processos Judiciais (Completo) - R$ 1,00:** Varas Cíveis, Família, Criminais, Fazenda Pública, Juizados Especiais e Execuções Fiscais em Tribunais de Justiça (TJs), Tribunais Regionais Federais (TRFs) e Justiça do Trabalho (TRTs).
  - **Certidões Negativas e Falências - R$ 1,00:** Certidões judiciais de distribuição, antecedentes cíveis, falências, concordatas e recuperações judiciais.
  - **Score e Risco de Crédito - R$ 2,00:** Avaliação de probabilidade de inadimplência e capacidade financeira associada ao histórico judicial.
- **Cálculo Dinâmico:** Você pode marcar ou desmarcar cada opção individualmente ou usar o botão "Marcar todos". O custo total é recalculado automaticamente e exibido no botão de consulta antes do débito no saldo.
- **Relatório Completo e Visualizador Dedicado:**
  - **Número CNJ Formatado:** Exibição oficial no padrão CNJ (`0000000-00.0000.0.00.0000`) com botão "Copiar" direto no celular ou desktop.
  - **Badges de Tribunal e Status:** Indicação imediata do tribunal (ex: TJ-SP, TRF), instância e status da ação (`Em Andamento`, `Arquivado`, `Julgado`, `Suspenso`).
  - **Dados da Causa:** Detalhamento do órgão julgador, comarca, data de distribuição, valor da causa e assunto principal/secundário.
  - **Partes Envolvidas:** Separação visual entre Polo Passivo (réu/apelante) e Polo Ativo (autor/apelado), com destaque especial para a pessoa consultada e identificação de advogados e defensores com número da OAB.
  - **Nada Consta:** Se a pessoa não possuir processos judiciais, o sistema exibe um card de segurança confirmando a inexistência de apontamentos.

## Bloqueios LGPD e Controle de Consultas por Nome (Apenas Administradores)
No painel administrativo, foram integrados dois recursos fundamentais de governança e conformidade:
- **Bloqueio de Nomes no Painel LGPD (`/admin/bloqueios`):**
  - Agora você pode bloquear pessoas diretamente pelo **Nome Completo** (além de CPF, CNPJ, Placa e Telefone).
  - O sistema normaliza automaticamente a digitação (remove acentos e espaços extras). Uma vez bloqueado, qualquer tentativa de pesquisar por esse nome em qualquer módulo da plataforma será impedida imediatamente, protegendo a privacidade do titular.
  - Caso o titular apareça em uma listagem de homônimos de terceiros, o sistema também remove automaticamente o perfil da lista sem cobrar do cliente.
- **Desativação Global de Consultas por Nome (`/admin/configuracoes`):**
  - Caso prefira que os usuários realizem consultas exclusivamente por chaves exatas (CPF, CNPJ, Placa ou Telefone), basta acessar `/admin/configuracoes` > "Regras de Consulta e LGPD" e desativar o botão **"Permitir Consulta por Nome"**.
  - Com essa opção desmarcada, a opção "Nome" é automaticamente ocultada do Dashboard, da busca de Processos Judiciais e demais telas da plataforma.

## Garantia de Integridade e Proteção de Saldo
- **Cobrança Atômica Segura:** O saldo da sua conta é debitado estritamente após a conclusão bem-sucedida da consulta. Caso o servidor de provedor de dados apresente instabilidade, lentidão ou tempo limite excedido em horários de pico, o sistema interrompe a operação imediatamente e **nenhum valor é cobrado da sua carteira**.
- **Tolerância Aumentada para Consultas Completas:** Consultas volumosas que reúnem dezenas de fontes (dados pessoais, histórico de trabalho, poder aquisitivo e processos judiciais) contam com uma janela estendida de processamento para garantir que todos os dados sejam entregues com fidelidade mesmo sob alto tráfego nos tribunais e bases nacionais.

## Termos de Uso e Responsabilidade (Cadastro e Primeiro Acesso)
- **Aceite Prévio no Cadastro:** Para criar uma conta, é obrigatório marcar as caixas de ciência e aceite dos Termos de Uso e da Política de Privacidade. Clicando em "Termos de Uso e Responsabilidade", o texto explicativo sobre o uso legítimo das informações e vedação de ilícitos é expandido para conferência. Esse bloqueio se aplica tanto ao cadastro tradicional quanto ao cadastro com conta Google (o botão do Google fica bloqueado até o aceite).
- **Termo de Ciência e Uso Legítimo:** No primeiro acesso à plataforma, é apresentado o pop-up formal de responsabilidade nos termos da LGPD (Lei nº 13.709/2018). Basta clicar em "Prosseguir" para confirmar a adesão e liberar as funcionalidades do painel.## Filtros de Período no Painel Administrativo ("Mês Atual")
- **Visão do Mês Atual:** No topo do Painel Administrativo (`/admin`), o botão de filtro rápido agora traz a opção **"Mês Atual"** (substituindo o antigo "30 Dias").
- **Fechamento Mensal Transparente:** Ao selecionar essa opção (que é o padrão ao entrar no painel), todos os cartões de faturamento bruto Pix, custos operacionais de APIs, taxas de gateway, lucro operacional e novos usuários cadastrados passam a considerar estritamente as movimentações ocorridas a partir do primeiro dia do mês corrente até a data e hora atual.
- **Gráfico de Evolução:** O gráfico de desempenho diário plota toda a sequência de dias do mês atual de forma contínua, permitindo visualizar com facilidade o crescimento acumulado no mês.

## Experiência Mobile no Painel Administrativo
- **Interface Inteligente em Smartphones:** Administradores agora podem gerenciar clientes, recargas e métricas diretamente pelo celular sem quebras de layout. Em telas menores, as tabelas se transformam automaticamente em cartões modulares fáceis de visualizar e tocar.
- **Paginação Rápida de Usuários:** A tela de gestão de clientes carrega em blocos de 25 usuários, garantindo navegação rápida e sem travamentos.
- **Aprovação de Pix de 1-Toque:** Botões de ação como "Aprovar Pix" contam com botões destacados e feedback instantâneo no celular.


## Consultas por CPF com Enriquecimento Completo
- **Filiação e Dados Cadastrais Garantidos:** Sempre que você pesquisar um CPF na plataforma, os dados básicos (Nome Completo, CPF, Data de Nascimento, Idade, Signo e Filiação: Nome da Mãe e Nome do Pai) serão sempre incluídos no resultado, mesmo que você opte por consultar apenas módulos adicionais específicos como telefones ou endereços.
- **Enriquecimento com Busca Avançada:** Caso a base de dados cadastral inicial não possua o nome da mãe registrado para aquele documento, a plataforma aciona automaticamente o motor de Pesquisa Avançada para localizar a filiação materna e paterna, entregando o dossiê mais completo e detalhado do mercado pelo mesmo valor de consulta.

## Exportação de Relatórios e Consultas em PDF
- **Como Exportar:** Ao concluir qualquer consulta no sistema (seja de CPF, Nome, Telefone, E-mail, CNPJ, Veículos, Processos Judiciais ou no Histórico de Consultas), você verá o botão roxo **"Exportar PDF"** no canto superior direito do relatório.
- **Dossiê Formatado:** Ao clicar no botão, uma janela de impressão é aberta automaticamente com o documento já organizado no padrão A4 timbrado, exibindo o número de protocolo do relatório, data/hora de emissão e aviso de conformidade LGPD.
- **Salvando o Arquivo:** No diálogo de impressão do seu navegador ou celular, basta selecionar o destino como **"Salvar como PDF"** para gravar o relatório completo diretamente em seu computador ou smartphone com textos nítidos e selecionáveis.

## Prévia de Perfis e Candidatos (Antes de Confirmar)
- **Seleção Segura de Candidatos:** Ao realizar pesquisas por Telefone ou Nome que retornem múltiplos perfis, o sistema lista os candidatos encontrados para que você selecione a pessoa exata antes de ser tarifado.
- **Proteção dos Dados na Prévia:** Em pesquisas por telefone, o nome do titular e dados complementares (filiação, data de nascimento e endereço) ficam protegidos e identificados como **"Resultado após confirmar e consultar"**. O único dado de conferência exibido é o CPF parcial (com 3 dígitos centrais). O dossiê completo com nome desmascarado, telefones e endereços é liberado imediatamente após a confirmação e débito da consulta.

## Consulta por Telefone com Pesquisa Avançada V2
- **Dossiê Completo de Titularidade:** A consulta por telefone agora utiliza a Pesquisa Avançada oficial. Ao confirmar o perfil localizado, você recebe o dossiê detalhado de Pessoa Física contendo nome completo, filiação (nome da mãe e pai), CPF, RG, data de nascimento e situação cadastral, além dos módulos adicionais contratados.
- **Garantia de Filiação Materna:** O sistema realiza o enriquecimento automático de filiação caso a operadora ou base inicial não contenha o nome da mãe, entregando a identificação completa do titular.
