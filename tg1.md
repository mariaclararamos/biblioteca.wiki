TG1) CONTEXTO:

Em uma biblioteca de São Paulo ocorreu um número muito grande de atrasos de devoluções, ausências delas e até a mesma dificuldade dos alunos em encontrar os livros que precisavam pela falta de organização e informações. 
1-O grande problema por ela enfrentada é a falta de um sistema para ajudar na busca de livros e contabilizar os números de livros emprestados, reembolsos e atrasos. 
2-A principal razão dessa demanda é o tamanho da biblioteca e de seus livros, onde fica inviável a contabilização das atividades em um caderno ou em algo sem atividade tecnológica. O esquecimento dos alunos das datas de devolução e a falta da presença de um calendário para as bibliotecárias conseguirem cobrar os alunos são os grandes desafios. 
3- O sistema da biblioteca primeiramente terá um banco de dados com todos os livros ali presentes e onde estão localizados, após o público achar seu livro escolhido é necessário realizar um cadastro em nosso sistema com seus principais dados, email, telefone e dados em que ocorreu o empréstimo. Logo após ele poderá utilizar o livro até seu data limite, mas quando se aproximar da data de devolução receberá SMS e e-mails sinalizando que a data de entrega se aproxima e que se não devolver sua conta ficará bloqueada e não poderá mais recuperar livros emprestados, além disso aparecerá para os trabalhadores da biblioteca seu nome e telefone para contribuir para a cobrança. 
4- Serão todos aqueles que fazem uso da biblioteca e aqueles que trabalham lá.
5- A localização exata do livro procurado, o alarme no dia certo para a devolução, o cadastro feito pelo aluno com os seus dados. 
6- Demora na entrega do software, erros no cadastro e localização de livros.

TG1.2) DIAGRAMA DE CASO DE USO:

Link diagrama: https://drive.google.com/file/d/1Uh1Ay4C87LEV0Tv9G4wcOhjH92kS8-yZ/view?usp=drivesdk

![image](https://github.com/mariaclararamos/biblioteca/assets/129768937/6cdbf0b4-97e7-442b-aed2-2751b553c5a3)
Caso de Uso Principal: Gerenciar Empréstimo de Livros na Biblioteca Presencial
Ator Primário: Bibliotecário
Ator Secundário: Cliente
Resumo: Este caso de uso descreve como o bibliotecário gerencia o processo de empréstimo 
de livros na biblioteca presencial.
Pré-condições:
• O bibliotecário está autenticado no sistema da biblioteca.
• O usuário deseja emprestar um livro físico da biblioteca.
Fluxo Básico:
1. O usuário se aproxima do balcão de atendimento da biblioteca.
2. O bibliotecário cumprimenta o usuário e solicita a identificação do livro desejado.
3. O usuário fornece as informações do livro desejado.
4. O bibliotecário busca o livro no sistema da biblioteca ou fisicamente nas prateleiras.
5. O bibliotecário verifica a disponibilidade do livro.
6. Se o livro estiver disponível:
1. O bibliotecário registra o empréstimo do livro no sistema, associando-o ao 
usuário.
2. O bibliotecário empresta o livro ao usuário.
3. O bibliotecário registra a data de devolução do livro.
7. O bibliotecário confirma o empréstimo ao usuário e fornece quaisquer instruções 
relevantes.
8. O usuário conclui o processo de empréstimo e deixa o balcão de atendimento.
Pós-condições:
• O livro é emprestado ao usuário.
• O status do livro é atualizado para "emprestado" no sistema da biblioteca.
Fluxo Alternativo:
6a. Se o livro não estiver disponível:
1. O bibliotecário informa ao usuário que o livro não está disponível no momento.
2. O bibliotecário oferece ao usuário a opção de reservar o livro ou buscar outra 
alternativa.
Fluxo de Exceção:
1. Falha na conexão com o sistema da biblioteca:
1. Se o bibliotecário não conseguir acessar o sistema, ele registra manualmente o 
empréstimo do livro em um registro físico.
2. O bibliotecário informa ao usuário sobre a situação e orienta sobre o processo 
de devolução

TG2)ESPECIFICAÇÃO DO CASO DE USO:
Sistema bibliotecário;
![image](https://github.com/mariaclararamos/biblioteca/assets/162518972/56e3338c-79a1-433f-85e0-1a3b1e241188)

TG3) DIAGRAMA DE CLASSES:

https://drive.google.com/file/d/1Fr2ZOZGDo1cAbBs2moEJ72Ahau0drxc7/view?usp=sharing

![diagrama drawio](https://github.com/mariaclararamos/biblioteca/assets/162518972/dc7f9358-1642-4a7d-9699-ab247fdbb792)
![DiagramadeClasse](https://github.com/mariaclararamos/biblioteca/assets/162518972/41dcb151-00ac-4544-81bc-ff8f5a1c7720)


TG4) DIAGRAMA DE SEQUENCIA:
![image](https://github.com/mariaclararamos/biblioteca/assets/162518972/d4e1049d-d83c-4a88-9e27-26f565b9b76a)

TG5 - Diagrama de Sequência Detalhado (Projeto) - EMPRESTIMO. (usuario = bibliotecario)
![Captura de tela_22-5-2024_93018_](https://github.com/mariaclararamos/biblioteca/assets/162518972/1a58beee-8cfa-4460-b35c-b240b9fca115)


TG6) - DIAGRAMA DE PROJETO:

![Captura de tela_21-5-2024_84042_](https://github.com/mariaclararamos/biblioteca/assets/162518972/2c0dd1fe-922f-4890-b37c-fd16a8d6eae4)

