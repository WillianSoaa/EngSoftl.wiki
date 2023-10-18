# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ 
# ESCOLA POLITÉCNICA


Gerenciador de Agendamento


## Equipe (engenheiro e desenvolvedores):		
   Prof. Radamés Pereira
   Estudante. Juan Angel Sarmiento Rodriguez

	
### Chapecó, 09 de outubro de 2023.


# 1. Introdução
## 1.1	Resumo do Projeto

Um Sistema Gerenciador de Agendamentos é uma ferramenta essencial em ambientes nos quais a programação e coordenação de compromissos, reuniões e eventos são cruciais. Esse sistema computacional permite a indivíduos e organizações otimizarem suas operações ao centralizarem e automatizarem a administração de agendas. Através de uma interface intuitiva, os usuários podem criar e modificar compromissos, alocar recursos e salas, além de receber notificações e lembretes. Além disso, a capacidade de sincronização com calendários pessoais e corporativos garante uma gestão eficiente do tempo. Com funções de visualização e busca, o sistema facilita a identificação de janelas de disponibilidade e a detecção de possíveis conflitos, simplificando a tomada de decisões informadas. Em resumo, um Sistema Gerenciador de Agendamentos simplifica a complexidade do planejamento e promove uma maior organização e produtividade tanto para indivíduos quanto para empresas.

Esse sistema se destaca como uma solução tecnológica que revoluciona a maneira como compromissos e eventos são gerenciados. Com uma interface amigável acessível a partir de vários dispositivos, oferece a flexibilidade de agendar, modificar ou cancelar compromissos com facilidade. Ao integrar lembretes automatizados e notificações, ajuda a evitar esquecimentos e mal entendidos, garantindo que todas as partes envolvidas sejam informadas pontualmente. A capacidade de personalização de regras e preferências adiciona um nível de adaptabilidade que atende às diversas necessidades dos usuários. Seja na área médica, empresarial, educacional ou em outras áreas, esse sistema agiliza as operações diárias ao evitar duplicação de esforços e sobreposição de horários. Em última análise, um Sistema Gerenciador de Agendamentos se torna um aliado tecnológico essencial para otimizar a administração do tempo e dos recursos em um mundo cada vez mais agitado.

 

## 1.2	Plataforma de desenvolvimento (O equipamento dos desenvolvedores e ferramentas de software)
O desenvolvimento do Sistema Gerenciador de Agendamentos utilizará as seguintes tecnologias e ferramentas:

Linguagem de Programação: Node.js e TypeScript serão as linguagens principais para o desenvolvimento, proporcionando um código mais robusto e de fácil manutenção.
Framework de Front-End: Vue.js será empregado para criar a interface do sistema, aproveitando sua capacidade de construir interfaces de usuário interativas.
Framework de Back-End: Express.js será utilizado como o framework do lado do servidor para facilitar o desenvolvimento das API's e lógica de negócios.
Banco de Dados: O PostgreSQL será o sistema de gerenciamento de banco de dados escolhido para armazenar e gerenciar os dados do sistema.
Ferramentas de Desenvolvimento: Para a gestão do código-fonte e colaboração entre a equipe, serão usadas ferramentas de controle de versão, como Git e GitHub.

## 1.3	Plataforma de operação (O equipamento do cliente/usuário do sistema)
Os usuários do Sistema Gerenciador de Agendamentos poderão acessá-lo a partir de diversos dispositivos, incluindo computadores, tablets e smartphones. A plataforma de operação abrange:

Dispositivos de Acesso: O sistema estará acessível através de navegadores web em computadores desktop, bem como em dispositivos móveis, permitindo uma ampla gama de dispositivos para os usuários finais.
Sistemas Operacionais: O sistema será compatível com os principais sistemas operacionais, como Windows, macOS, Linux, Android e iOS.
Navegadores Web: Será otimizado para funcionar perfeitamente nos principais navegadores, como Google Chrome, Mozilla Firefox, Safari e Microsoft Edge.
Conexão à Internet: A operação do sistema dependerá de uma conexão à internet para acessar os recursos centralizados e as funcionalidades de sincronização.

## 1.5	Perspectiva do produto

### 1.5.1	Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)
O Sistema Gerenciador de Agendamentos terá diversos modos de operação, permitindo flexibilidade de acesso e uso. Estes modos incluem:

Front-End Web: Os usuários poderão acessar o sistema a partir de navegadores web em seus dispositivos, seja em computadores ou dispositivos móveis.
Aplicativo Móvel: Está prevista a disponibilização de um aplicativo móvel para sistemas Android e iOS, proporcionando uma experiência otimizada em dispositivos móveis.
Acesso Stand-Alone: O sistema também será acessível de forma autônoma, não exigindo necessariamente uma conexão constante à internet para funcionalidade básica. Os dados podem ser sincronizados quando a conexão estiver disponível.

## 1.6	Funções do produto (Funções básicas, R1.1 ..., R1.2 … No geral, o que o sistema deve fazer?)
O Sistema Gerenciador de Agendamentos desempenhará as seguintes funções principais:

R1.1 - Criação e Modificação de Compromissos: Os usuários poderão criar e modificar compromissos em suas agendas de forma intuitiva.
R1.2 - Alocação de Recursos e Salas: O sistema permitirá a alocação de recursos e salas para compromissos e eventos.
R1.3 - Notificações e Lembretes: Os usuários receberão notificações e lembretes para compromissos agendados.
R1.4 - Sincronização com Calendários Pessoais e Corporativos: O sistema será capaz de sincronizar com calendários pessoais e corporativos dos usuários.
R1.5 - Visualização e Busca: Os usuários poderão visualizar suas agendas e buscar por janelas de disponibilidade.
R1.6 - Prevenção de Conflitos: O sistema ajudará na detecção de possíveis conflitos, facilitando a tomada de decisões informadas.

## 1.7	Características dos usuários (identificação da formação dos usuários para suas especialidades no uso do sistema, tal como ensino-médio, graduação, especialista, engenheiro, doutor, etc...)
As características dos usuários esperados para o Sistema Gerenciador de Agendamentos variarão, incluindo:

Cargo ou Função: Os usuários podem ser profissionais de diversos campos, como executivos, médicos, professores, estudantes, etc.
Permissão de Acesso: A permissão de acesso pode variar, com alguns usuários tendo privilégios administrativos e outros apenas de visualização e edição de suas agendas.
Frequência de Uso: A frequência de uso pode variar de uso diário a esporádico, dependendo das necessidades dos usuários.
Nível de Instrução: Os usuários podem variar desde níveis de ensino médio até doutorado.
Proficiência no Processo de Negócio: A proficiência no uso do sistema pode variar de iniciantes a especialistas no gerenciamento de agendas.
Proficiência em Informática: Os usuários podem ter diferentes níveis de habilidade em tecnologia da informação, desde iniciantes até especialistas em informática.

### 2.2.1	Diagramas de casos de uso (Modelo UML de Casos de Uso)

![Use Cases](https://github.com/Parxivall/Engenharia/blob/f9d5f58668ba84456b26e328996a1cb415bfcb8e/Diagrama-De-Casos-De-Usos.png)
> 
@startuml

left to right direction

actor Usuario as User
actor Administrador as Admin
actor SistemaExterno as ExternalSystem

rectangle Sistema {
  User -- (Agendar compromisos)
  User -- (Modificar eventos)
  User -- (Cancelar compromisos)
  User -- (Recibir notificaciones y lembretes)
  User -- (Buscar eventos)
  User -- (Personalizar regras e preferencias)
  User -- (Evitar conflitos de horario)

  Admin -- (Gerenciar compromissos)
  Admin -- (Configurar sistema)
  Admin -- (Gerar relatórios)

  ExternalSystem -- (Integração com calendários externos)

  (Agendar compromisos) -- (Modificar eventos) : <<include>>
  (Agendar compromisos) -- (Cancelar compromisos) : <<include>>
  (Agendar compromisos) -- (Recibir notificaciones y lembretes) : <<include>>
  (Agendar compromisos) -- (Alocar recursos e salas) : <<include>>
  (Modificar eventos) -- (Evitar conflitos de horario) : <<include>>
  (Evitar conflitos de horario) -- (Maximizar organização e produtividade) : <<extend>>
}

@enduml

![Use Cases](https://github.com/Parxivall/Engenharia/blob/5bfe4dfa80de57317748c0345f23834ce54cea75/diagrama%20de%20actividades.png)
> 
@startuml

!define ICONURL https://www.plantuml.com/plantuml/img/
!define RECTANGLE class
!define ROUND_RECTANGLE class
!define DIAMOND entity
!define CLASS class
!define INTERFACE interface

|Usuario|
start

:Agendar compromissos;
:Seleccionar fechas y horarios;
:Seleccionar participantes y recursos;
if (Modificar eventos) then (Sí)
  :Modificar detalles de compromissos existentes;
else (No)
  :Cancelar compromissos;
endif
:Alocar recursos e salas;
:Recibir notificaciones y lembretes;
:Sincronizar calendarios;
:Visualizar disponibilidade;
:Buscar eventos específicos;
:Personalizar regras e preferencias;
:Evitar conflitos de horario;
:Maximizar organização e produtividade;
:Facilitar tomada de decisões;
:Adaptar-se a diferentes contextos;
:Melhorar comunicação;
:Evitar esquecimentos;
:Aproveitar a flexibilidade;

stop

@enduml

![Use Cases](https://github.com/Parxivall/Engenharia/blob/eacbc16038c6c64da9c73c1feecfbd18cb8a6334/mapa%20mental.png)
> 
@startmindmap

* Sistema de Gestión de Agendamientos
** Introducción
*** Descripción del sistema
*** Beneficios
** Casos de Uso Principales
*** Usuario
**** Agendar compromissos
**** Modificar eventos
**** Cancelar compromissos
*** Administrador
**** Gerenciar compromissos
**** Configurar sistema
*** Sistema Externo
**** Integração con calendários externos
** Procedimiento del Usuario
*** Agendar compromissos
*** Modificar eventos
*** Cancelar compromissos
** Contextos de Uso
*** Ambiente Empresarial
*** Setor Médico
*** Ámbito Educacional
** Beneficios Clave
*** Optimización de la administración del tiempo y recursos
*** Agilidad en operaciones diarias
*** Toma de decisiones informadas

@endmindmap

### 2.2.2	Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)
Nesta seção, descreveremos os fluxos dos casos de uso para o Sistema Gerenciador de Agendamentos.

Diagrama de Atividades:
O diagrama de atividades representa o fluxo de trabalho ou o conjunto de ações que um usuário ou sistema segue para realizar uma tarefa ou função específica. Neste contexto do Sistema Gerenciador de Agendamentos, o diagrama de atividades demonstra o processo que um usuário segue ao interagir com o sistema para gerenciar seus compromissos e eventos.

Start (Início): O processo começa com o usuário iniciando uma ação, como "Agendar compromissos".
Agendar compromissos: Esta ação representa o desejo do usuário de criar um novo compromisso em sua agenda.
Selecionar fechas y horarios (Selecionar datas e horários): O usuário prossegue selecionando datas e horários para o compromisso.
Seleccionar participantes y recursos (Selecionar participantes e recursos): O usuário especifica quem participará do compromisso e os recursos necessários.
Modificar eventos: Se o usuário optar por modificar um compromisso existente, o processo seguirá para "Modificar eventos". Neste ponto, o usuário pode ajustar os detalhes de um compromisso já agendado.
Cancelar compromissos: Alternativamente, se o usuário decidir cancelar um compromisso, ele seguirá para "Cancelar compromissos".
Alocar recursos e salas: O usuário aloca os recursos e salas necessários para o compromisso.
Recibir notificaciones y lembretes (Receber notificações e lembretes): O sistema fornece notificações e lembretes ao usuário para garantir que ele esteja ciente do compromisso.
Sincronizar calendarios (Sincronizar calendários): O usuário pode optar por sincronizar seu calendário com calendários externos.
Visualizar disponibilidad (Visualizar disponibilidade): O usuário pode visualizar sua agenda para verificar a disponibilidade e verificar possíveis conflitos de horário.
Buscar eventos específicos (Buscar eventos específicos): Se o usuário desejar procurar eventos específicos, ele pode usar essa opção.
Personalizar regras e preferencias (Personalizar regras e preferências): O usuário tem a opção de personalizar regras e preferências para o sistema.
Evitar conflitos de horario (Evitar conflitos de horário): O sistema verifica se há conflitos de horário nos compromissos agendados e notifica o usuário, se necessário.
Maximizar organização e produtividade: O resultado desejado é maximizar a organização e produtividade do usuário.
Facilitar tomada de decisões: O sistema ajuda o usuário a tomar decisões informadas ao mostrar disponibilidade e conflitos.
Adaptar-se a diferentes contextos: O sistema é flexível e pode ser adaptado a diferentes contextos e necessidades.
Melhorar comunicação: Através das notificações e lembretes, o sistema ajuda a melhorar a comunicação entre os participantes dos compromissos.
Evitar esquecimentos: O sistema ajuda o usuário a evitar esquecimentos por meio de lembretes automáticos.
Aproveitar a flexibilidade: Os usuários podem aproveitar a flexibilidade do sistema para gerenciar seus compromissos de acordo com suas preferências.
Diagrama de Casos de Uso:
O diagrama de casos de uso é uma representação visual das funções ou ações que os atores (usuários ou sistemas) podem executar em um sistema. No contexto do Sistema Gerenciador de Agendamentos, os casos de uso representam as principais interações entre os usuários e o sistema.

Agendar Compromissos: Este caso de uso permite aos usuários criar novos compromissos em sua agenda, especificando detalhes como data, hora, local e participantes.

Modificar Eventos: Os usuários podem modificar os detalhes de compromissos existentes, como alterar a data, hora ou local.

Cancelar Compromissos: Os usuários têm a capacidade de cancelar compromissos agendados que não são mais necessários.

Receber Notificações e Lembretes: O sistema envia notificações e lembretes aos usuários para mantê-los informados sobre compromissos.

Buscar Eventos: Os usuários podem buscar eventos específicos em sua agenda, facilitando a localização de compromissos passados ou futuros.

Personalizar Regras e Preferências: Os usuários podem personalizar as regras e preferências do sistema para atender às suas necessidades específicas.

Evitar Conflitos de Horário: O sistema verifica automaticamente se há conflitos de horário nos compromissos agendados e notifica os usuários quando detecta um conflito.

Estes casos de uso representam as principais funcionalidades do sistema, fornecendo aos usuários a capacidade de gerenciar eficazmente seus compromissos e melhorar a organização e produtividade.