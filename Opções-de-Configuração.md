A configuração do SATHub é feita através de um arquivo no formato json com um conteúdo semelhante a:

```json
{
    "debug": true,
    "usuario": "sathub",
    "senha": "sathub",
    "descricao": "Equipamento SAT 1",
    "codigo_ativacao": "12345678",
    "caminho_biblioteca": "/opt/fabricante/libsat.so",
    "convencao_chamada": 1,
}
```

Para mais detalhes sobre o nome do arquivo e sua localização, [consulte a documentação](https://sathub.readthedocs.io/) do projeto.

| Atributo             | Tipo      | Descrição                                                                                                                                                                                      |
|----------------------|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `debug`              | `boolean` | Ativa o modo depuração (veja `flask.Flask.debug` para mais detalhes).                                                                                                                          |
| `usuario` e `senha`  | `string`  | Para visualizar certas informações ou executar comandos através da aplicação web fornecida pelo SATHub é necessário efetuar um login, e apenas o usuário e senha indicados aqui serão aceitos. |
| `descricao`          | `string`  | Uma descrição livre. Aqui normalmente é utilizado o nome e modelo do equipamento SAT acessado por esta instância do SATHub.                                                                    |
| `codigo_ativacao`    | `string`  | Código necessário para acessar certas funções do equipamento SAT. Este código acompanha o equipamento, mas pode ser substituído.                                                               |
| `caminho_biblioteca` | `string`  | Caminho completo para a biblioteca fornecida pelo fabricante para acesso ao equipamento SAT.                                                                                                   |
| `convencao_chamada`  | `integer` | Convenção de chamada para acesso à biblioteca. Use `1` para "STANDARD C" ou `2` para "Windows StdCall".                                                                                        |