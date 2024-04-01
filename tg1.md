TG1) CONTEXTO:

Uma pequena biblioteca na cidade de Higienópolis tem enfrentado dificuldades no atendimento aos seus clientes, visto que todo o cadastro é feito de forma manual pelo bibliotecário local. Diante desses impasses, o proprietário do estabelecimento decidiu aprimorar o sistema de atendimento com a implementação de um software para auxiliar no atendimento ao cliente, visando mitigar possíveis atrasos e transtornos na entrega dos livros.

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

