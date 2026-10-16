# EBAC - Testes de API (Postman) | Hub de Leitura
Projeto de testes da API Hub de Leitura utilizando Postman.
A coleção reúne requisições para explorar e validar funcionalidades
de gestão de usuários, autenticação, catálogo de livros e reservas.

O objetivo é praticar testes de API, incluindo cenários de sucesso
e erro, validação de códigos de status HTTP e verificação de mensagens
retornadas pela aplicação.

## Tecnologias utilizadas

- Postman para organizar e executar as requisições.
- JavaScript para escrever as validações automatizadas.
- JSON para os dados enviados e os arquivos exportados.

## Funcionalidades contempladas

- **Usuários:** cadastro, consulta, atualização e exclusão.
- **Autenticação:** login de usuário padrão e administrador.
- **Livros:** consultas, filtros, categorias, atualização e exclusão.
- **Reservas:** criação, listagem e cancelamento.
- **Administração de reservas:** atualização e extensão do prazo de devolução.

Algumas requisições possuem testes automatizados para verificar
status HTTP e conteúdo das respostas, incluindo cenários como
cadastro com e-mail inválido e consulta de livro inexistente.


## Arquivos
- `Hub de Leitura.postman_collection.json` (Collection)
- `Hub de Leitura.postman_test_run.json` (Collection Runner / execução)
- `localhost.postman_environment.json` (Environment)

## Como executar no Postman
1. Abra o Postman
2. Importe a Collection: `Hub de Leitura.postman_collection.json`
3. (Opcional) Importe o Environment: `localhost.postman_environment.json`
4. Selecione o environment `localhost`
5. Execute pelo **Collection Runner** ou rode as requests manualmente.

## Observações
- Para endpoints que exigem autenticação, utilize o token no formato:
  `Authorization: Bearer {{token}}`
