# Команды GIT
* **git config --global http.sslVerify false**      - Отключить проверку ssl сертификата глобально
* **git config --global--unset credential.helper** - отключить использование кэша учетных данных Git (под админом)
* **git config --global user.name "evgeny.pershin"**  - имя
* **git config --global user.email evgeny.pershin@megafon.ru** - почта
* **git config --list --show-origin** - посмотреть все текущие настройки гита
* **git log --graph --pretty=oneline --abbrev-commit --all --decorate**  -  посмотреть дерево в консоли
* **git config --global core.autocrlf input** - перенос строк [о чем речь](https://qna.habr.com/q/189351)
* **git checkout --amend** - внести изменения в последний коммит, а также возможность переписать текст коммита
* **git branch [nameBranch]** - создание отдельной ветки в репозитории 