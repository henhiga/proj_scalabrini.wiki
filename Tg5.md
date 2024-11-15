1. Componentes Principais
Interface do Usuário (UI)

Este componente gerencia a interação com o usuário (gestores, colaboradores e clientes).
Ele envia e recebe dados do controlador e exibe informações para o usuário final.
Conectado ao controlador para direcionar as solicitações do usuário para os componentes apropriados.
Controlador de Videoconferência

Gerencia a lógica de criação, participação e encerramento de chamadas de vídeo.
Este componente coordena a interação entre a Interface do Usuário e o componente de Videoconferência.
Conectado à Interface do Usuário para receber comandos do usuário, ao componente de Autenticação para verificar permissões e ao componente de Videoconferência para iniciar e gerenciar chamadas.
Autenticador

Responsável pela validação de credenciais e permissões dos usuários.
Conectado ao Controlador de Videoconferência e à Interface do Usuário para validar acesso e garantir segurança no sistema.
Este componente também se comunica com o Banco de Dados para verificar credenciais.
Banco de Dados

Armazena dados dos usuários, informações de videoconferências, feedbacks e logs de atividades.
Conectado ao Autenticador para armazenar e validar credenciais, e ao Controlador de Feedback para salvar e recuperar feedbacks.
Videoconferência

Gerencia a infraestrutura de videoconferência, incluindo a criação de links de chamada e notificações de participantes.
Conectado ao Controlador de Videoconferência para iniciar chamadas e enviar notificações aos participantes.
Controlador de Feedback

Gerencia o fluxo de coleta e análise de feedback dos usuários.
Conectado ao Banco de Dados para salvar feedbacks e ao Controlador de Videoconferência, permitindo que o feedback seja coletado após reuniões.
Gerenciamento de Usuários

Administra a criação, atualização e exclusão de contas de usuário.
Conectado ao Banco de Dados para armazenamento de dados e ao Autenticador para validar alterações de permissões.
![image](https://github.com/user-attachments/assets/5e29bee3-316f-4eac-b4a5-f8e4fdf505d4)


