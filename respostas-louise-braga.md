## Perguntas (Git e GitHub - básico)
1. Qual a diferença entre `git init` e `git clone`?
Git init é usado quando se começa um projeto novo e deseja ligar o git nele.
Git clone é usado quando se copia o projeto do github.

2. O que faz o comando `git status`?
Mostra o status atual do projeto. Mostra quais arquivos foram modificados, quais são novos e quais já estão prontos para serem salvos.

3. Para que serve o `git add` antes do `git commit`?
Git add serve para mover as alterações do seu diretório de trabalho para a área de preparação, para então, ao dar o git commit, essas alterações serem salvas no histórico local do computador.

4. Qual a diferença entre `git pull` e `git fetch`?
Ambos baixam uma versão online para o diretório local, mas o git fetch não dá o merge automaticamente, enquanto o git pull dá.

5. O que é um branch e por que ele é usado?
Branch é uma ramificação de um projeto, um espaço de trabalho separado do original. Ela é usada para que as alterações feitas não sejam inseridas diretamente no projeto principal, possibilitando testes, evitando erros e que esse projeto seja perdido.

6. O que é um Pull Request no GitHub?
É uma solicitação para acrescentar o que foi editado ou implementado no código original.

7. Explique a diferença entre branch de origem e branch de destino em um PR.
Branch de origem é onde são feitas as edições, o que será acrescentado. Branch de destino é o ramo principal, onde essas alterações serão acrescentadas. 

8. O que acontece se duas pessoas alterarem a mesma linha de um arquivo em branches diferentes?
Acontece um conflito de merge. O git interrompe o processo de merge para que seja resolvido manualmente.

9. Para que serve o arquivo `.gitignore`?
É um arquivo para listar arquivos que devem ser ignorados, para evitar que arquivos desnecessários sejam versionados.

10. Qual é a função do `README.md` em um projeto?
Fornecer informações para que os usuários e/ou os desenvolvedores entendam o projeto sem precisar ler o código-fonte. Faz parte da documentação do projeto.
