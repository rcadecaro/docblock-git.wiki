## Adicione a Chave publica no servidor do GIT

No github você pode copiar a chave publica gerada na sua máquina para a seguinte [url do github](https://github.com/settings/keys)

## Clonar Repositórios

Para clonar um repositório este é o comando mais comum no github utilizando ssh:
```markdown
> git clone git@github.com:<username>/<nome-projeto>.git <pasta_local>
```
Por exemplo, este repositório poderia ser clonado com o seguinte comando:
```markdown
> git clone git@github.com:rcadecaro/docblock-git.git
```

**se você clonar o projeto não é preciso inicializar o git no diretorio clonado nem adicionar a referência ao github**

### Iniciar o controle git em um diretório

Para iniciar um repositório este é o comando:
```markdown
~/pasta-raiz-do-projeto> git init
```

### adicionar a referencia ao github a um diretorio existente

Para iniciar um repositório este é o comando:
```markdown
>git remote add github git@github.com:rcadecaro/docblock-git.git
```

O comando git remote add possui dois argumentos:

- O nome do repositorio remoto, por exemplo, **github**
- Uma URL, por exemplo, https://github.com/user/repo.git ou neste caso, por ser ssh: **git@github.com:rcadecaro/docblock-git.git**

## Para descartar alterações antes do commit
```markdown
>git checkout <nome-do-arquivo>
```
