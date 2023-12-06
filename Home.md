# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ 
# ESCOLA POLITÉCNICA


### Titulo.   Processo de compras no mercado 


## Equipe (engenheiro e desenvolvedores):		
   Prof. Radamés Pereira

   Estudante. Willian Lucas Soares 

	
### Chapecó, 06 de dezembro de 2023.


# 1. Introdução
## 1.1	Resumo do Projeto

O projeto de código para o processo de compras em um mercado propõe a criação de um sistema eficiente e simplificado para aquisição de produtos. Inspirado nas funcionalidades de um Processo de Compras em um Mercado, o sistema de compras visa facilitar a experiência dos clientes, oferecendo uma interface amigável e acessível em diferentes dispositivos. Por meio de funcionalidades de pesquisa e visualização, os usuários podem encontrar facilmente os itens desejados, revisar suas escolhas e finalizar as compras de forma conveniente.

 

## 1.2	Plataforma de desenvolvimento (O equipamento dos desenvolvedores e ferramentas de software)
O desenvolvimento do Processo de Compras em um Mercado utilizará as seguintes tecnologias e ferramentas:

Linguagem de Programação: Node.js e TypeScript serão as linguagens principais para o desenvolvimento, proporcionando um código mais robusto e de fácil manutenção.
Framework de Front-End: Vue.js será empregado para criar a interface do sistema, aproveitando sua capacidade de construir interfaces de usuário interativas.
Framework de Back-End: Express.js será utilizado como o framework do lado do servidor para facilitar o desenvolvimento das API's e lógica de negócios.
Banco de Dados: O PostgreSQL será o sistema de gerenciamento de banco de dados escolhido para armazenar e gerenciar os dados do sistema.
Ferramentas de Desenvolvimento: Para a gestão do código-fonte e colaboração entre a equipe, serão usadas ferramentas de controle de versão, como Git e GitHub.

## 1.3	Plataforma de operação 
Os usuários do Processo de Compras em um Mercado terão a facilidade de acessar a plataforma a partir de uma variedade de dispositivos, como computadores, tablets e smartphones. Eles poderão utilizar o sistema por meio de navegadores da web em computadores de mesa, bem como em dispositivos móveis, garantindo flexibilidade e acessibilidade para todos os usuários.

Além disso, o sistema será projetado para ser compatível com os principais sistemas operacionais, abrangendo Windows, macOS, Linux, Android e iOS. Isso permitirá que os usuários desfrutem da funcionalidade completa do sistema, independentemente do dispositivo que estejam utilizando.

## 1.5	Perspectiva do produto

### 1.5.1	Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)
O projeto terá diversos modos de operação, permitindo flexibilidade de acesso e uso. Estes modos incluem:

Front-End Web: Os usuários poderão acessar o sistema a partir de navegadores web em seus dispositivos, seja em computadores ou dispositivos móveis.
Aplicativo Móvel: Está prevista a disponibilização de um aplicativo móvel para sistemas Android e iOS, proporcionando uma experiência otimizada em dispositivos móveis.
Acesso Stand-Alone: O sistema também será acessível de forma autônoma, não exigindo necessariamente uma conexão constante à internet para funcionalidade básica. Os dados podem ser sincronizados quando a conexão estiver disponível.

## 1.6	Funções do produto (Funções básicas, R1.1 ..., R1.2 … No geral, o que o sistema deve fazer?)
O Processo de Compras em um Mercado desempenhará as seguintes funções principais:

R1.1 - Gestão e Modificação de Pedidos: Os usuários devem ser capazes de criar e modificar pedidos de forma intuitiva e eficiente no sistema de compras.
R1.2 - Atribuição de Fornecedores e Inventário: O sistema deve permitir a alocação de fornecedores e controle de inventário para os pedidos e produtos relacionados.
R1.3 - Alertas e Notificações de Pedido: Os usuários devem receber alertas e notificações sobre o status dos pedidos, incluindo confirmações de entrega e atualizações de estoque.
R1.4 - Integração com Sistemas de Gerenciamento de Estoque: O sistema deve ser capaz de sincronizar com sistemas de gerenciamento de estoque existentes para garantir uma visão precisa dos níveis de inventário e demanda.
R1.5 - Visualização e Busca de Produtos: Os usuários devem ser capazes de visualizar o catálogo de produtos e buscar por itens específicos, levando em consideração preços, disponibilidade e especificações.
R1.6 - Detecção de Conflitos de Pedido: O sistema deve ajudar na detecção de conflitos potenciais, como atrasos na entrega, pedidos duplicados ou problemas de disponibilidade de produtos, facilitando a resolução proativa de problemas.

## 1.7	Características dos usuários (identificação da formação dos usuários para suas especialidades no uso do sistema, tal como ensino-médio, graduação, especialista, engenheiro, doutor, etc...)
As características dos usuários esperados para o Sistema de Processo de compras no mercado  variarão, incluindo:

Cargo ou Função: Os usuários podem ser profissionais de diversos campos, pois como esse processo se volta para a compra de produtos em um mercado, não necessita nenhuma capacitação tecnica para utilizar o programa.
Permissão de Acesso: A permissão de acesso pode variar, com alguns usuários tendo privilégios administrativos e outros apenas de visualização e edição de suas compras.
Frequência de Uso: A frequência de uso pode variar de uso diário a esporádico, dependendo das necessidades dos usuários.
Nível de Instrução: Os usuários podem variar desses niveis, utilizando sem nenhum auxilio ou com tutoriais.
Proficiência no Processo de Negócio: A proficiência no uso do sistema pode variar de iniciantes a especialistas no gerenciamento de compras.
Proficiência em Informática: Os usuários podem ter diferentes níveis de habilidade em tecnologia da informação, desde iniciantes até especialistas em informática.

### 2.2.1	Diagramas de casos de uso (Modelo UML de Casos de Uso)
## Casos de uso

![Screenshot_1](https://github.com/WillianSoaa/EngSoftl/assets/147007877/740fe5c0-5ed1-442d-b43b-003129eb8833)

@startuml

|Cliente|
start
:Planejamento das Compras;
:Deslocamento até o Mercado;
|Mercado|
:Entrada no Mercado;
:Obtenção de Carrinho de Compras;
while (Navegação pelos Corredores) is (Itens a comprar) do (sim)
    :Selecionar Item;
    :Comparar Preços e Marcas;
    :Adicionar Produto ao Carrinho;
    :Listar Item no Aplicativo;
    :Consultar Ofertas e Promoções;
    if (Necessário fazer decisões de última hora?) then (sim)
        :Pausar para Decisões;
    endif
endwhile
:Conclusão das Compras;
|Caixa|
:Passagem pelo Caixa;
:Escaneamento de Produtos;
:Pagamento;
:Embalagem dos Produtos;
:Recebimento do Comprovante;
|Mercado|
:Saída do Mercado;
end
:Retorno para Casa;
:Desembalagem e Armazenamento;
:Utilização dos Produtos;
|Cliente|
stop

@enduml


## Diagramas de atividades 


![part1](https://github.com/WillianSoaa/EngSoftl/assets/147007877/3707ce74-aeab-4c4c-bd5a-c000fb8c422a)
@startuml
title Modificar Pedido

|Cliente|
start
:Visualizar Pedidos;
:Selecionar Pedido;
if (Pedido Selecionado?) then (sim)
  :Modificar Detalhes do Pedido;
  if (Modificações Concluídas?) then (sim)
    :Confirmar Modificações;
  else (não)
    :Descartar Modificações;
  endif
else (não)
  :Selecionar Novo Pedido;
endif
|Cliente|
stop
@enduml

![part2](https://github.com/WillianSoaa/EngSoftl/assets/147007877/32fc793d-71a8-40b8-9be0-ae6546b9e48f)

@startuml
title Adicionar ao Carrinho

|Cliente|
start
:Buscar Produto;
if (Produto Encontrado?) then (sim)
  :Adicionar ao Carrinho;
  if (Outros Produtos Desejados?) then (sim)
    repeat
      :Buscar Outro Produto;
      if (Produto Encontrado?) then (sim)
        :Adicionar ao Carrinho;
      endif
    repeat while (Outros Produtos Desejados?)
  endif
endif
|Cliente|
stop
@enduml


![part3n](https://github.com/WillianSoaa/EngSoftl/assets/147007877/cf0c315c-09c4-4c27-982c-8909bed79243)

@startuml
title Buscar Produtos

|Cliente|
start
:Iniciar Pesquisa;
:Inserir Palavras-chave;
if (Resultados Encontrados?) then (sim)
  :Exibir Resultados;
  if (Produto Desejado?) then (sim)
    :Visualizar Detalhes do Produto;
  else (não)
    :Refinar Pesquisa;
  endif
else (não)
  :Exibir Mensagem de Não Encontrado;
endif
|Cliente|
stop
@enduml

## Modelo de classe de analise

![](https://www.plantuml.com/plantuml/img/jPD1JiCm44NtFOMNhRX1X52h98XAgAgumH1FOQHufXqxMO0u56VWOamKaOGsY0riBETxylpzFLx719gQK2yMLGqnkct2a4iuAhZNXNDNso9pnCccEmcFYfcBIOcVJDWhLYIPEzG2NK4EdCY3xtzu-oBcDI4d_1LN1g1wyfqB9uM87-ymg0DqumCncGfUz6_HEQW9pt9EjMGuPkxUThqUKxgnbOqd2u91Etb9DcIJ75TMyO11Mlnv_POOQde1xQNbQhHJnYId1cVSX5XGF0fJY_G_nWOJEqbqe0egk8Ybon8RBvDu2qXGSjlrXeU48sQl4cI6KM2irF3V8AOPUkYl0N9dvnIhbjvbl33KzzlPnVN5NkQ2ClGQsNUlu1C0)
@startuml

class ItemCompra {
  +ID: int
  Nombre: string
  Precio: float
  Cantidad: int
}

class Cliente {
  +ID: int
  Nombre: string
  Email: string
  Contraseña: string
}

class Administrador {
  +ID: int
  Nombre: string
  Email: string
  Contraseña: string
}

class Carrinho {
  +ID: int
  Itens: List<ItemCompra>
  AdicionarItem(item: ItemCompra)
  RemoverItem(item: ItemCompra)
  FinalizarCompra()
}

class Estoque {
  +ID: int
  ItemsDisponiveis: List<ItemCompra>
  AdicionarItem(item: ItemCompra)
  RemoverItem(item: ItemCompra)
}

class Notificacao {
  +ID: int
  Conteudo: string
  DataEnvio: date
}

class Promocao {
  +ID: int
  Descricao: string
  Desconto: float
}

class HistoricoCompras {
  +ID: int
  ClienteID: int
  ItensComprados: List<ItemCompra>
}

@enduml



## Modelo de dominio
 
![](https://www.plantuml.com/plantuml/img/jLH1Rjim4Bph5OHEIGCVSYMA8eRi9W6ID6Y1t3VaEbrKv3eaxKE3FAflwCUweYo7SkMYbrm4Q3YS6SqkT14JXBHnRLMjmVo09rJrDue97TJgfLBAj12ZkXQWORSEa46bpguNMf5F-UMEtMD0hM8Av9yoT1_G46krQXbwKWC-aGKxN7kjzkfDI-WJ_gVqqW6r8wHXdm94_FqB2hmmc5j7NhugWENmVZOD106_yvI3DEYZLZUIukDRcv_osToIbEKXT0Sd90zTD7wQEL_HyHR_nVXC7bhw2Q47Jqx7uPOnyVC6ZsHpSK5npPwsIEyPimXqnubMPC30P65TsxYnF1h10X8i_RRRB0i9nuBtWHqVKLjWD47C3kG45PjYJmkvA-c0vGxtwUDao7vp_nfqVyNoT9NPP5ZwsMo_DrhgooDKEyjA7Qoka7TprEeI0tf3C21PTDZ0-hpkoFM7kXY0xajrXNl1A-RH1J7uc2M7lJcYU0ixnGdUC12jlgmahC63xpviMAi7YflSGCVSptDKqNpTIiXAEhn0Rxi_rny0)
@startuml

package "Sistema" {
  class ItemCompra {
    +ID: int
    Nombre: string
    Precio: float
    Cantidad: int
  }

  class Cliente {
    +ID: int
    Nombre: string
    Email: string
    Contraseña: string
  }

  class Administrador {
    +ID: int
    Nombre: string
    Email: string
    Contraseña: string
  }

  class Carrinho {
    +ID: int
    Itens: List<ItemCompra>
    AdicionarItem(item: ItemCompra)
    RemoverItem(item: ItemCompra)
    FinalizarCompra()
  }

  class Estoque {
    +ID: int
    ItemsDisponiveis: List<ItemCompra>
    AdicionarItem(item: ItemCompra)
    RemoverItem(item: ItemCompra)
  }

  class Notificacao {
    +ID: int
    Conteudo: string
    DataEnvio: date
  }

  class Promocao {
    +ID: int
    Descricao: string
    Desconto: float
  }

  class HistoricoCompras {
    +ID: int
    ClienteID: int
    ItensComprados: List<ItemCompra>
  }

  Cliente -- Carrinho: Realiza Compras
  Administrador -- Estoque: Gerencia Estoque

  Carrinho "1" -- "*" ItemCompra: Contem
  Cliente "1" -- "*" Notificacao: Recebe

  Estoque "1" -- "*" ItemCompra: Mantem
  Estoque "1" -- "*" Promocao: Oferece

  Cliente -- HistoricoCompras: Visualiza

  Promocao -- Carrinho: Aplica
}

@enduml

## Diagrama de sequencias 

![](https://www.plantuml.com/plantuml/img/jP7D3S8m34RlcSBglGlqW8egMA1Y09CQrLAJL4cAW7KuC00ZT34SMebVYHEN9BBp_A8lPOZeus0wfNeviEOUROIgOxAH00Di0lcNNbPpY6GG6eBAcTvZoDB5-fZAIg6El4U1xsHQ85_CtGAMZSnn5Zrm91i07MZqdcth7kGyQjeW5poDAKHdT-mDZfVnx5H3xy27RSqMEpw9RNhf7nG2XA6J5A6LNCQhP-rID7gAvhTnTU0jFS7Vf2NP9dtI3G00)

@startuml

participant Cliente as User
participant "Sistema de Compras" as System

activate User
User -> System: Adicionar itens ao carrinho
activate System
System --> User: Confirmação
deactivate System

User -> System: Finalizar Compra
activate System
System --> User: Confirmação
deactivate System

User -> System: Consultar histórico de compras
activate System
System --> User: Exibe histórico
deactivate System

@enduml


## Diagrama de estado 

![](https://www.plantuml.com/plantuml/img/XLAnJWCn3Dtp5PwH-WCTK4-tm88GbReW1kikGAHSWfna0V4r39qwyGdtOyH9hvUcLx7Ppyz-zaispYFvC6WXdczUOBMwXLOhQRnyGDi47oFLOM-5Y4Glbulm9G2czbXwac_AUU8sECyJeqZNKyBCYbOAhE7Ug4uXmLOwD_vOyLrjT6sTrCVJSv0lb4H8F0bvT4vFa-6yVjKIxhJcLT607LOAJS-XGMfiYqJAl3FzX4ASE-7LQjQueEERt4KhBAdkA9D1O7JyPNWsO4chT60hjSo4Hx9zyAnuWKtYwHngxV11M1n8gMFS7_sfUBFFiMLdqwOOaV70riylTNbRkUTEkO1QVHRrM5r0_zVRIDFpd_u3)

@startuml

[*] --> ClienteNaoAutenticado

state ClienteNaoAutenticado {
  [*] --> NaoRegistrado
  NaoRegistrado --> Registrado : Registro
  Registrado --> Autenticado : Iniciar Sessão
}

state ClienteAutenticado {
  [*] --> Inicio
  Inicio --> CerrarSessao : Cerrar Sessão
  CerrarSessao --> ClienteNaoAutenticado : Confirmacao
  Inicio --> AdicionarAoCarrinho : Adicionar ao Carrinho
  Inicio --> ConsultarHistorico : Consultar Histórico
}

state AdicionarAoCarrinho {
  [*] --> SelecionarProduto
  SelecionarProduto --> ConfirmarCompra : Confirmar Seleção
  ConfirmarCompra --> Inicio : Voltar a Início
}

state ConsultarHistorico {
  [*] --> VisualizarHistorico
  VisualizarHistorico --> Inicio : Voltar a Início
}

@enduml

## Diagrama de componentes 

![](https://www.plantuml.com/plantuml/img/bPF1JiCm38RlUGghzxq2sYYJu310sWK9xM2I015fNPmK8I4U1d7O0_08UJ7IXdLbAv6uL7NzrVR_nvaxZ-pRoWhHe7p21mt5sZYlAopWJG3SBXfh98Pj-2HOQPQew6RJ9LRXIxMMG6aegMeOtKQy2o4jjGgA4gskLVXWGmwMhrvpJQu0t0Le4u7iX53eyGvTx7tQFMF5izZ6_Knm4QT97Vg-fJMwzhf_NwZAr75SZZYdB3AR-f7wOEayFRS9lIHlxgCIYIbtpLJHBZYFDOYDfB6IQUamcvrCYy_-C1QHumPrEUX0ThRUu4UE6epAGRySp85xQtFKiUSv_7Xh_dyy4ryFvV-9x7tCDIwkMiznuTUQNqpOZbTVY7aSlBjftm00)

@startuml

package "Sistema" {
  [Aplicação MercadoX]
  [Módulo de Compras]
}

cloud "Calendários Externos" as ExternalCalendars

database "Base de Dados" {
  [ItemCompra]
  [Cliente]
  [Administrador]
  [Carrinho]
  [Estoque]
  [Notificacao]
  [Promocao]
  [HistoricoCompras]
}

[Aplicação MercadoX] --> [Módulo de Compras]

[Aplicação MercadoX] --> [ItemCompra]
[Aplicação MercadoX] --> [Cliente]
[Aplicação MercadoX] --> [Administrador]
[Aplicação MercadoX] --> [Carrinho]
[Aplicação MercadoX] --> [Estoque]
[Aplicação MercadoX] --> [Notificacao]
[Aplicação MercadoX] --> [Promocao]
[Aplicação MercadoX] --> [HistoricoCompras]

[Aplicação MercadoX] --> ExternalCalendars
[Aplicação MercadoX] --> [Módulo de Compras]

[Módulo de Compras] --> [Estoque]
[Módulo de Compras] --> [Carrinho]

[Aplicação MercadoX] --> "Outros Serviços Externos"

@enduml




### 2.2.2	Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)
Nesta seção, descreveremos os fluxos dos casos de uso para o Processo de Compras em um Mercado.

Diagrama de Atividades:
O diagrama de atividades representa o fluxo de trabalho ou o conjunto de ações que um usuário ou sistema segue para realizar uma tarefa ou função específica. Neste contexto do Processo de Compras em um Mercado, o diagrama de atividades demonstra o processo que um usuário segue ao interagir com o sistema para gerenciar seus compromissos e eventos.

Start (Início): Iniciar Processo de Compras: O processo começa com a iniciativa do usuário em buscar produtos para comprar no mercado.

Adicionar ao Carrinho: Esta ação permite ao usuário adicionar itens desejados ao carrinho de compras para uma possível aquisição.

Modificar Pedido: Se o usuário precisa ajustar detalhes de um pedido existente, o sistema permite modificações, como alterar a quantidade de produtos ou ajustar as preferências de entrega.

Cancelar Pedido: Se necessário, o usuário pode cancelar pedidos que não sejam mais necessários, com a opção de reembolso, se aplicável.

Receber Notificações e Lembretes: O sistema envia notificações e lembretes aos usuários para mantê-los informados sobre os produtos de sua preferencia. 

Receber Atualizações de Pedido: O sistema fornece atualizações e notificações ao usuário sobre o status do pedido, como confirmações de pagamento, envio e entrega.

Buscar Produtos: Os usuários têm a capacidade de pesquisar produtos específicos no catálogo do mercado, facilitando a localização de itens desejados.

Personalizar Preferências de Compra: Os usuários podem personalizar suas preferências de compra, como métodos de pagamento preferidos, opções de entrega e configurações de notificação.

Evitar Conflitos de Estoque: O sistema verifica automaticamente a disponibilidade de estoque dos produtos e notifica os usuários se algum item selecionado estiver esgotado ou indisponível.
