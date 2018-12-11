# verificar as configurações atuais

`git remote -v`

***
origin  git@github.com:USERNAME/REPOSITORY.git (fetch)

origin  git@github.com:USERNAME/REPOSITORY.git (push)
***

# alterar para acesso https

`git remote set-url origin https://github.com/USERNAME/REPOSITORY.git`


`git remote -v`

***
origin  https://github.com/USERNAME/REPOSITORY.git (fetch)

origin  https://github.com/USERNAME/REPOSITORY.git (push)
***


# alterar para acesso ssh

`git remote set-url origin git@github.com:USERNAME/REPOSITORY.git`


`git remote -v`

***
origin  git@github.com:USERNAME/REPOSITORY.git (fetch)

origin  git@github.com:USERNAME/REPOSITORY.git (push)
***

