## Para controlar as versões

Você deve marcar os arquivos que serão efetivados para alteração
```markdown
>git add <arquivo>

>git add *
```
Para confirmar estas mudanças use

```markdown
>git commit -m "comentários das alterações"
```

O arquivo possui histórico local, mas ainda não no repositório remoto. Isso pode ser feito com o seguinte comando

```markdown
>git push origin master
```
caso tenha clonado o repositorio do github o comando ser o seguinte:
```markdown
>git push github master
```
O comando git push possui dois argumentos:

- O nome do repositorio remoto, por exemplo, **github** ou **origin**
- O nome do branch ou ramificação  **master**
  
## Para fazer alterações em uma ramificação separada

Você pode criar uma ramificação com o seguinte comando
```markdown
>git checkout -b <nome-da-ramificacao>
```

E disponibilizá-la no servidor remoto com o seguinte comando
```markdown
>git push <remote_name> <nome-da-ramificacao>
```

## Para anexar as alterações desta ramificação no controle principal

Você deve voltar para o ramo principal com o seguinte comando
```markdown
>git checkout master
```
E anexar as alterações da ramificação <nome-da-ramificacao> a este ramo com o seguinte comando
```markdown
>git merge <nome-da-ramificacao>
```
Caso a ramificação <nome-da-ramificacao> não seja mais importante, apague-a com o seguinte comando
```markdown
>git branch -d <nome-da-ramificacao>
```
Caso deseje forçar a exclusão
```markdown
>git branch -D <nome-da-ramificacao>
```  
Para deletar uma ramificação(branch) no servidor remoto
```markdown
>git push <remote_name> --delete <nome-da-ramificacao>
```    
Ou
```markdown
>git push <remote_name> :<nome-da-ramificacao>
```      
 
## Para pegar a última versão do servidor

Você deve buscar os dados do servidor remoto com o seguinte comando
```markdown
>git fetch <remote_name>
```
E atualizar o git com o seguinte comando
```markdown
>git pull
```

## Para tagear uma versão

Você deve adicionar uma tag com o seguinte comando
```markdown
>git tag -a v1.0 -m 'descrição para a versão 1.0'
```
para listar as tags use um dos seguintes comandos
```markdown
>git tag
>git tag -l 'v1.*'
```
para ver detalhes da versão
```markdown
>git show v1.0
```
Por padrão, o comando git push não transfere tags para os servidores remotos. Você deve enviar as tags explicitamente para um servidor compartilhado após tê-las criado. Este processo é igual ao compartilhamento de branches remotos – você executa 

```markdown
>git push <remote_name> <nome-tag>
>git push origin V1.0  
```
