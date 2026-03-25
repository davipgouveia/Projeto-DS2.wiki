# TG2 - Modelagem de negócio e prototipação

## 3. Modelo de Domínio

### Como a modelagem foi realizada
Para a elaboração do Modelo de Domínio, utilizamos uma abordagem híbrida, combinando duas das três formas clássicas de modelagem:

1. Baseada nos Casos de Uso (Extração de Substantivos): 
Analisamos as descrições dos Casos de Uso definidos no TG1 (UC01 a UC04) e extraímos os principais conceitos de negócio. Termos como Culto, Liturgia, Escala, Patrimônio e Membro foram rapidamente identificados como classes conceituais, pois representam os dados vitais que o sistema precisa manipular e armazenar.

2. Uso de Padrões de Análise (Analysis Patterns): 
Para refinar o modelo e evitar redundâncias, aplicamos o padrão de análise "Role" (Papel) na modelagem dos usuários. Em vez de criar classes separadas e engessadas para "Pastor", "Administrador" e "Voluntário", criamos uma classe central Membro que assume diferentes Papeis dentro do sistema. Isso garante a flexibilidade necessária para a hierarquia de acesso (RBAC) exigida no projeto. Também utilizamos o padrão "Item-Descriptor" na parte de acervo, separando a classe Patrimonio (o item físico único, como um microfone específico) da sua descrição genérica.

### Diagrama do Modelo de Domínio

Snippet de código
classDiagram
    class Membro {
        +String nome
        +String email
        +String telefone
        +Date dataNascimento
    }
    
    class Papel {
        +String nivelAcesso
        +String departamento
    }
    
    class Culto {
        +Date data
        +Time horario
        +String tema
    }
    
    class Liturgia {
        +String ordemDoCulto
        +String observacoes
    }
    
    class Escala {
        +String funcao
        +Boolean statusConfirmacao
    }
    
    class Patrimonio {
        +String identificador
        +String estadoConservacao
        +String localizacao
    }

    Membro "1" -- "1..*" Papel : assume
    Culto "1" *-- "1" Liturgia : possui
    Culto "1" *-- "*" Escala : contem
    Escala "*" -- "1" Membro : aloca
    Igreja "1" -- "*" Membro : congrega
    Igreja "1" -- "*" Patrimonio : administra


## 4. Prototipação (Wireframes de Baixa Fidelidade)

Tendo em vista as interações mapeadas nos Casos de Uso, elaboramos wireframes de baixa fidelidade no Figma. O foco desta etapa é validar a navegabilidade, a disposição da informação e a hierarquia de acessos antes do desenvolvimento das interfaces finais.

🔗 [Clique aqui para acessar o protótipo interativo no Figma](link...)

## Tela 1: Dashboard Administrativo (Visão do Pastor/Admin)

Objetivo: Fornecer um panorama gerencial rápido assim que a liderança acessa o sistema.

Principais Elementos: * Menu lateral de navegação (Cultos, Membros, Acervo, Configurações).

Cards de resumo no topo (Próximo culto, Voluntários pendentes de confirmação).

Atalhos rápidos para ações críticas, como "Novo Culto" (UC01) e "Cadastrar Membro" (UC02).

## Tela 2: Gerenciamento de Escalas e Liturgia (Referente ao UC01)

Objetivo: Centralizar a criação da ordem do culto e a convocação das equipes em uma única interface.

Principais Elementos:

Formulário superior para os dados base (Data, Tema).

Bloco central de texto rico (Text Area) para a digitação da Liturgia.

Painel lateral ou inferior de seleção de voluntários, com filtros por departamento (Louvor, Mídia, Diaconato) e botões de "Adicionar à Escala".

## Tela 3: Painel do Voluntário (Referente ao UC04)
Objetivo: Entregar uma interface extremamente limpa e focada, garantindo a simplicidade de uso para os membros das equipes.

Principais Elementos:

Ausência do menu administrativo completo (aplicando a restrição de segurança do cenário de negócio).

Exibição de uma lista ou calendário com os "Meus Próximos Cultos".

Área de expansão que mostra a Liturgia do dia e botões para download de anexos (como letras de músicas ou cifras).