**1) Requisitos Iniciais:**

 **Plataforma suportada**: Web

 **Principais funcionalidades**: 

  -Cadastrar usuário

   -Armazenar links;

   -Criar Pastas;

   -Pesquisa de link/pasta;

   -Categorizar links/pastas;

**2) Decisões Arquiteturais**

**Frontend**:

A principio a aplicação terá quatro páginas(Landing Page, Cadastro, Login e Dashboard)usando as tecnologias React(Next.js) e TypeScript.

**Backend**:

 O backend será implementado em Node.js usando o framework Express.js e TypeORM.

**Banco de Dados**: 

 Usaremos Redis para autenticar os usuários e MongoDB para armazenas os links e pastas.
