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

UC01 - Gerenciar Escalas e Liturgia: Permite ao Pastor definir a ordem do culto, inserir os estudos/músicas e escalar os voluntários necessários para cada departamento, centralizando o planejamento.

UC02 - Gerenciar Membros: Permite o cadastro completo de membros, acesso a relatórios e dados sensíveis, restrito apenas a contas com privilégios administrativos.

UC03 - Controlar Patrimônio e Biblioteca: Permite catalogar e gerenciar o estado e a localização de equipamentos (como mesas de som digital tipo Behringer X-Air, microfones, cabeamentos e instrumentos musicais), além de controlar o empréstimo e devolução de livros da biblioteca.

UC04 - Consultar Programação do Culto: Permite ao voluntário logar no sistema para verificar os dias em que está escalado e acessar apenas os materiais pertinentes à sua função (ex: ordem do culto e letras de música).

### Descrever 1 caso de uso crítico/mais importante do sistema de forma completa

UC01 - Gerenciar Escalas e Liturgia

Ator Principal: Pastor / Administrador.

Atores Secundários: Sistema (para envio de notificações aos voluntários).

Pré-condições: O Pastor deve estar autenticado no sistema com credenciais de administrador.

### Fluxo Principal:

O Pastor acessa o módulo "Agenda" e inicia um novo registro.

O Pastor define a data, o horário e o tema principal do culto.

O Pastor adiciona a ordem litúrgica do dia (ex: sequência de louvores, momento de avisos, inserção do texto base do estudo/pregação).

O Pastor acessa a aba de "Escalas" e seleciona os voluntários disponíveis para as equipes de Louvor, Mídia e Diaconato.

O sistema verifica a disponibilidade e confirma se não há choque de horários para os voluntários escolhidos.

O Pastor salva e publica o planejamento do culto.

O sistema atualiza o painel dos voluntários escalados (liberando a visão restrita da liturgia) e envia um aviso para eles.

### Fluxos Alternativos:

Conflito de Escala (Passo 5): Se o sistema detectar que um voluntário já está alocado ou relatou indisponibilidade prévia, um alerta é exibido. O Pastor remove o voluntário e seleciona um substituto da lista.

Pós condições: O culto fica documentado digitalmente, a escala é travada para a data e as equipes de apoio ganham acesso ao roteiro necessário.

## Diagrama de casos de uso:

![Diagrama de casos de uso](https://private-user-images.githubusercontent.com/52936230/560906992-35f3d4b6-83ab-4981-a0f3-b781e6c5f07e.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzMxNDQ5NjUsIm5iZiI6MTc3MzE0NDY2NSwicGF0aCI6Ii81MjkzNjIzMC81NjA5MDY5OTItMzVmM2Q0YjYtODNhYi00OTgxLWEwZjMtYjc4MWU2YzVmMDdlLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjAzMTAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYwMzEwVDEyMTEwNVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWU5NGJkZjQwNjhlNzA0MGJjOGY4MTc0YTc4ZDY5YmRkZjdiMGVjOTIwMjIzNDY1ZGRjZWEwOWJiODJlNGRmZWYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.HjZ-PiS8VUHGkIWsXroc6NFcYYioI1zcVFGl2PlpES8)