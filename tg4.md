![Imagem do WhatsApp de 2024-11-07 à(s) 15 07 28_c7b143b9](https://github.com/user-attachments/assets/877d9474-f5b1-40b6-9936-945f3ce76ff4)

### Descreva como os padrões foram aplicados e o motivo de sua utilização.
1. Information Expert (Especialista de Informação)
Motivo de Uso: O padrão Information Expert foi aplicado para que cada objeto tenha as responsabilidades para permitir que as operações sejam realizadas de forma eficiente porque cada objeto é especialista nas informações que contém.

No Diagrama:
Autenticador: Como ele possui as informações necessárias para verificar as credenciais, ele é o responsável por validar o login do usuário (método validaCredenciais()).
VideoChamada: Esse objeto tem as informações sobre os participantes e o link da chamada, armazenando essas informações e notificando os participantes quando a chamada é criada. (notificarVideochamada()).

Colaborador: O colaborador é o responsável por ingressar na chamada, executando a operação entrarNaChamada() e se conectando usando o link fornecido.Por que usar?
O Information Expert facilita a alta coesão e baixo acoplamento ao garantir que cada objeto seja responsável por suas próprias informações, além de não depender de dados de outros objetos para realizar suas operações.

2. Creator (Criador)
Motivo de Uso: O padrão Creator foi aplicado para a criação de um objeto que possui uma associação lógica ou um relacionamento com o novo objeto.

No Diagrama:
VideoChamadaController: O VideoChamadaController é responsável por criar a chamada de vídeo, solicitando a instância de VideoChamada com a operação criarChamada(), se o login for bem-sucedido, o usuário inicia a chamada. Ele controla o início e término da chamada.
Por que usar?
O Creator ajuda a manter alta coesão e baixo acoplamento, centralizando a criação de objetos em um ponto apropriado, o que facilita o controle e a organização do sistema.

3. Controller (Controlador)
Motivo de Uso: O padrão Controller centraliza a lógica de controle em um único objeto, separando-a da interface e da lógica de negócio.


No Diagrama:
VideoChamadaController: O VideoChamadaController gerencia todo o a videoconferência, do início até o fim. Ele coordena o início da chamada (solicitarInicioVideochamada()), sua criação e o encerramento (solicitaEncerraVideochamada()), interagindo com a "Tela", "VideoChamada", "Colaborador" e outros objetos relacionados..
Por que usar?
O Controller ajuda a organizar o sistema, tornando mais fácil de manter e expandir. Ele cuida das ações da videoconferência, mantendo tudo separado e facilitando o uso da interface (Tela), que fica mais simples e sem complicações.

4. Low Coupling (Baixo Acoplamento)
Motivo de Uso: O princípio de baixo acoplamento foi adotado para minimizar as dependências entre os objetos, aumentando a flexibilidade e facilitando a manutenção do sistema. Dessa forma, cada objeto tem uma responsabilidade claramente definida e não necessita interagir diretamente com outros objetos para executar suas funções.

No Diagrama:
Cada objeto no sistema, como "Autenticador", "VideoChamada" e "Colaborador", é responsável por suas próprias funções, sem depender excessivamente de outros objetos, assim facilitando as mudanças em um objeto sem afetar os outros.
Por que usar?
Baixo acoplamento foi usado para tornar o sistema mais fácil de manter e expandir, pois alterações em um objeto afetam menos os outros, permitindo que o sistema evolua de forma mais independente.

5. High Cohesion (Alta Coesão)
Motivo de Uso: O princípio de alta coesão foi aplicado para garantir que cada objeto tenha uma única responsabilidade bem definida, o que torna o sistema mais fácil de entender e organizar.
No Diagrama:
Autenticador: Sua única função é validar as credenciais, garantindo um propósito claro e focado.

VideoChamada: Este objeto se concentra exclusivamente em armazenar e gerenciar as informações relacionadas à chamada de vídeo e seus participantes, mantendo uma responsabilidade bem definida.


Por que usar?
Alta coesão facilita a compreensão e modularidade do sistema, tornando cada objeto fácil de 
entender e reutilizar. Objetos com alta coesão são mais fáceis de modificar, testar e manter.

6. Indirection (Indireção)
Motivo de Uso: O padrão Indirection é aplicado para introduzir uma camada intermediária que gerencia a interação entre objetos, o que aumenta a flexibilidade e garante uma separação clara de responsabilidades.


Exemplo no Diagrama:
O VideoChamadaController funciona como intermediário entre a interface (tela) e a lógica de criação e controle da chamada. Ele coordena a interação entre a tela, o autenticador, a videochamada e o colaborador, sem que a tela precise se comunicar diretamente com esses componentes.
Por que usar?
Usar esse tipo de intermediário reduz o acoplamento entre a interface e a lógica de negócios, o que significa que mudanças em uma parte do sistema não afetam diretamente a outra. Isso torna o sistema mais flexível e fácil de modificar.