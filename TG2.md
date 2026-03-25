# TG2 - Modelagem de negócio e prototipação

## 3. Modelo de Domínio

### Como a modelagem foi realizada
Para a elaboração do Modelo de Domínio, utilizamos uma abordagem híbrida, combinando duas das três formas clássicas de modelagem:

1. Baseada nos Casos de Uso (Extração de Substantivos): 
Analisamos as descrições dos Casos de Uso definidos no TG1 (UC01 a UC04) e extraímos os principais conceitos de negócio. Termos como Culto, Liturgia, Escala, Patrimônio e Membro foram rapidamente identificados como classes conceituais, pois representam os dados vitais que o sistema precisa manipular e armazenar.

2. Uso de Padrões de Análise (Analysis Patterns): 
Para refinar o modelo e evitar redundâncias, aplicamos o padrão de análise "Role" (Papel) na modelagem dos usuários. Em vez de criar classes separadas e engessadas para "Pastor", "Administrador" e "Voluntário", criamos uma classe central Membro que assume diferentes Papeis dentro do sistema. Isso garante a flexibilidade necessária para a hierarquia de acesso (RBAC) exigida no projeto. Também utilizamos o padrão "Item-Descriptor" na parte de acervo, separando a classe Patrimonio (o item físico único, como um microfone específico) da sua descrição genérica.

### Diagrama do Modelo de Domínio

<img width="902" height="824" alt="image" src="https://github.com/user-attachments/assets/3f88a464-efd0-4c0d-92bb-6a521fa8a774" />

## 4. Prototipação (Wireframes de Baixa Fidelidade)

Tendo em vista as interações mapeadas nos Casos de Uso, elaboramos wireframes de baixa fidelidade no Figma. O foco desta etapa é validar a navegabilidade, a disposição da informação e a hierarquia de acessos antes do desenvolvimento das interfaces finais.

🔗 [Clique aqui para acessar o protótipo interativo no Figma](https://www.figma.com/proto/B5f5qeMrnQQaNy5aMYLa0f/Sem-t%C3%ADtulo?node-id=0-1&t=NZECdSNzUcMVjqfd-1)

🔗 [Clique aqui para acessar o protótipo interativo no próprio Site com mais detalhes](https://www.ipserv.com.br/demo)

### Tela 1: Dashboard Administrativo (Visão do Pastor/Admin)

Objetivo: Fornecer um panorama gerencial rápido assim que a liderança acessa o sistema.

Principais Elementos: * Menu lateral de navegação (Cultos, Membros, Acervo, Configurações).

Cards de resumo no topo (Próximo culto, Voluntários pendentes de confirmação).

Atalhos rápidos para ações críticas, como "Novo Culto" (UC01) e "Cadastrar Membro" (UC02).

<img width="1920" height="600" alt="Frame 1" src="https://github.com/user-attachments/assets/3ff2a2e6-7e9d-418a-b610-2fd4fc1a85c5" />

### Tela 2: Gerenciamento de Escalas e Liturgia (Referente ao UC01)

Objetivo: Centralizar a criação da ordem do culto e a convocação das equipes em uma única interface.

Principais Elementos:

Formulário superior para os dados base (Data, Tema).

Bloco central de texto rico (Text Area) para a digitação da Liturgia.

Painel lateral ou inferior de seleção de voluntários, com filtros por departamento (Louvor, Mídia, Diaconato) e botões de "Adicionar à Escala".

<img width="1920" height="600" alt="Frame 2" src="https://github.com/user-attachments/assets/6b3eb003-4847-4611-9d37-cfcc0be42adf" />

### Tela 3: Painel do Voluntário (Referente ao UC04)

Objetivo: Entregar uma interface extremamente limpa e focada, garantindo a simplicidade de uso para os membros das equipes.

Principais Elementos:

Ausência do menu administrativo completo (aplicando a restrição de segurança do cenário de negócio).

Exibição de uma lista ou calendário com os "Meus Próximos Cultos".

Área de expansão que mostra a Liturgia do dia e botões para download de anexos (como letras de músicas ou cifras).

<img width="1920" height="600" alt="Frame 3" src="https://github.com/user-attachments/assets/ec26bdd3-ec19-4196-aabf-27f1b47dbab1" />


