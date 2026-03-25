# TG1 - Cenário de Negócio, Concepção do Sistema e Modelo de Caso de Uso

## 1. Cenário de Negócio e Concepção do Sistema 

### O problema ou oportunidade percebida
A gestão administrativa da igreja consome tempo excessivo de pastores e líderes, desviando o foco do ministério e do cuidado com as pessoas. Atualmente, há uma grande desorganização nas escalas de voluntários (feitas por meio de planilhas dispersas e mensagens informais), falta de centralização na liturgia dos cultos, dificuldade no rastreamento do patrimônio e riscos na manipulação de dados sensíveis dos membros.

### A razão ou justificativa para esta demanda
A criação de uma plataforma centralizada eliminará os ruídos de comunicação e a confusão nas escalas, garantindo que cada voluntário saiba sua função antecipadamente. A implementação de níveis rígidos de acesso (hierarquia) protegerá os dados da membresia, enquanto a gestão de patrimônio evitará perdas de equipamentos. Em suma, a automação trará organização, segurança e permitirá que a liderança foque no trabalho pastoral.

### A descrição sucinta do produto de software que será produzido
Uma plataforma web de gestão eclesiástica responsiva e moderna (idealizada com tecnologias como React e Node.js para garantir desempenho e facilitar integrações e deploys na nuvem, como na Vercel). O sistema contará com módulos de gestão de escalas, estruturação de liturgia, controle de acervo/patrimônio e gestão de membros sob rigoroso controle de acesso (RBAC). Toda a estrutura servirá como backend e fundação para o futuro lançamento de um aplicativo mobile oficial da igreja.

### Identifique os clientes, usuários e demais envolvidos/impactados com o produto

Clientes/Patrocinadores: Liderança da Igreja (Pastores, Diretoria e Conselho).

Usuários Diretos (Admin): Pastores e Administradores (acesso irrestrito a cadastros, relatórios e dados sensíveis).

Usuários Diretos (Limitados): Voluntários das equipes de Mídia, Louvor e Diaconato (acesso apenas a escalas, letras de músicas e ordem do culto).

Usuários Futuros (Indiretos): Membros da congregação (consumidores do futuro aplicativo mobile).

### Identifique os principais critérios de qualidade para o produto

Usabilidade e Simplicidade: A interface deve ser extremamente intuitiva, permitindo que qualquer pessoa familiarizada com redes sociais ou e-mails consiga utilizar o sistema sem treinamento complexo.

Segurança e Privacidade: O isolamento de dados deve ser garantido por arquitetura, assegurando que usuários sem privilégios administrativos não consigam acessar endereços, dados pessoais ou relatórios sensíveis da membresia.

Disponibilidade e Escalabilidade: O sistema precisa estar acessível 24/7, especialmente nos finais de semana (picos de uso nos cultos), e sua arquitetura já deve prever o consumo de dados via APIs para o futuro aplicativo mobile.

## 2. Modelo de Caso de Uso
### Identificar casos de uso de negócio por ator

Ator: Pastor / Administrador

UC01 - Gerenciar Escalas e Liturgia

UC02 - Gerenciar Membros

UC03 - Controlar Patrimônio e Biblioteca

Ator: Voluntário (Mídia / Louvor / Diaconato)

UC04 - Consultar Programação do Culto

### Descrever os casos de uso de forma resumida

UC01 - Gerenciar Escalas e Liturgia: 
O Pastor acessa o sistema e solicita a criação de um culto. O sistema apresenta o formulário de liturgia e disponibilidade de equipes. O Pastor preenche os dados litúrgicos, seleciona os voluntários e salva. O sistema registra o planejamento e envia notificações aos voluntários escalados.

UC02 - Gerenciar Membros: 
O Administrador solicita o cadastro ou edição de um membro. O sistema exibe o formulário de dados pessoais e permissões. O Administrador insere as informações e confirma. O sistema valida os dados, armazena no banco e atualiza a lista de membros.

UC03 - Controlar Patrimônio e Biblioteca: 
O Administrador acessa o módulo de acervo e solicita a inclusão de um item (equipamento ou livro). O sistema disponibiliza os campos de catalogação. O Administrador preenche o estado e localização e salva. O sistema registra o item e atualiza o inventário visível na plataforma e cria Códigos QR de acordo com a quantidade para futura verificação.

UC04 - Consultar Programação do Culto: 
O Voluntário acessa a plataforma e solicita a visualização da sua agenda. O sistema recupera os dados no banco e exibe as datas em que o voluntário está escalado, liberando o acesso exclusivo à ordem do culto e letras de músicas daqueles dias específicos.

### Descrever 1 caso de uso crítico/mais importante do sistema de forma completa

UC01 - Gerenciar Escalas e Liturgia

Ator Principal: Pastor / Administrador.

Atores Secundários: Sistema (para envio de notificações aos voluntários).

Pré-condições: O Pastor deve estar autenticado no sistema com credenciais de administrador.

### Fluxo Principal:

1. O Pastor acessa o módulo "Agenda" e clica em "Novo Culto".

2. O sistema exibe a tela de planejamento com os campos de data, horário e tema.

3. O Pastor preenche os dados principais, adiciona a ordem litúrgica do dia e acessa a aba "Escalas".

4. O sistema processa a data escolhida e lista apenas os voluntários de Louvor, Mídia e Diaconato disponíveis.

5. O Pastor seleciona os voluntários desejados e clica em "Salvar e Publicar".

6. O sistema valida as informações, salva o planejamento no banco de dados, atualiza o painel dos voluntários escalados e dispara um aviso para eles.

### Fluxos de Exceção:

Conflito ou Erro de Disponibilidade (Passo 6): Se, no momento do salvamento, o sistema detectar que um voluntário selecionado acabou de ser alocado em outro evento ou relatou indisponibilidade de última hora, o sistema exibe uma mensagem de erro ("Voluntário indisponível") e interrompe o salvamento. O Pastor deve remover o voluntário do conflito, selecionar um substituto na lista e tentar salvar novamente.

## Diagrama de casos de uso:

<pre>
usecaseDiagram
    actor &quot;Pastor / Administrador&quot; as Pastor
    actor &quot;Voluntário&quot; as Voluntario
    
    package &quot;Plataforma Eclesiástica&quot; {
        usecase &quot;UC01 - Gerenciar Escalas e Liturgia&quot; as UC01
        usecase &quot;UC02 - Gerenciar Membros&quot; as UC02
        usecase &quot;UC03 - Controlar Patrimônio e Biblioteca&quot; as UC03
        usecase &quot;UC04 - Consultar Programação do Culto&quot; as UC04
    }
    
    Pastor --&gt; UC01
    Pastor --&gt; UC02
    Pastor --&gt; UC03
    Voluntario --&gt; UC04
</pre>