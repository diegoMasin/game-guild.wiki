# Criando Clone do Sistema para Novas Guildas
### Segue um passo a passo detalhado do procedimento:

1. Criar Servidor no Heroku com pipeline;
2. Utilizar o nome "nomeguilda-app-gameguild" para o projeto e "nomeguilda-pipe-gameguild" para o pipeline;
3. Set o Pipeline como "production";
4. Após criado projeto, redirecione o código fonte à branch master do projeto;
5. Habilite Deploy Automático;
6. Criando e vinculando Heroku Postgres em Resources;
7. Na env do heroku, adicionar todas as variáveis iguais a do projeto start da Oxion;
8. Set em buildplack o Python;
9. SE HOUVER DOMINIO PRÓPRIO, set o domínio(set em LOCAL_URL, a variável url do projeto);
10. Faça o primeiro deploy, mesmo sem realizar as migrates;
11. Em seguida realize uma execução de "python manage.py migrate";
12. Se achar necessário, caso o sistema não suba em DEBUG = False, executar "python manage.py collectstatic";
13. Solicitar ao cliente imagens da logo da guilda em 60x60, e commitar para master;
14. Iniciar os passos com o cliente de acesso do primeiro usuário, o líder;