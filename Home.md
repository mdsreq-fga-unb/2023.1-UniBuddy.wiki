### Bem Vindo a UniBuddy Wiki!
### Esse documento é responsável por padronizar todo o desenvolvimento dentro desse repositório.

## Regras Importantes!!
* Nunca commitar direto na main
* O GitFlow será algo parecido com a imagem abaixo:

![image](https://github.com/mdsreq-fga-unb/2023.1-UniBuddy/assets/62120616/0c5820a7-625b-4699-9a9d-926282ea5cee)

## Padrões de Commit
* feat: São adições de novas funcionalidades ou de quaisquer outras novas implantações ao código.
* fix: Essencialmente definem o tratamento de correções de bugs.
* refactor: Utilizado em quaisquer mudanças que sejam executados no código, porém não alterem a funcionalidade final da tarefa impactada.
* docs: Inclusão ou alteração somente de arquivos de documentação.
* chore: Atualização de tarefas que não ocasionam alteração no código de produção, mas mudanças de ferramentas, mudanças de configuração e bibliotecas.

## Padrões de Branch

* O nome da branch deve seguir o padrão snake-case e ser abstraído do nome da issue de usuário a qual se refere, precedido pelo ID da mesma.

**Exemplo:**

```
1_create_development_environment
```