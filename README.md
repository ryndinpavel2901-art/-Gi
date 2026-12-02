# Описание
PC@Unknown UCRT64 ~/git-practice (main)
$ git commit -m "Добавлен .gitignore"
[main 519df98] Добавлен .gitignore
 1 file changed, 2 insertions(+)
 create mode 100644 .gitignore

PC@Unknown UCRT64 ~/git-practice (main)
$ git push
fatal: The current branch main has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin main

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.


PC@Unknown UCRT64 ~/git-practice (main)
$ git switch -c feature/insert-data
Switched to a new branch 'feature/insert-data'

PC@Unknown UCRT64 ~/git-practice (feature/insert-data)
$ git branch
* feature/insert-data
  main

PC@Unknown UCRT64 ~/git-practice (feature/insert-data)
$ cat > insert_data.sql << 'SQL'
> INSERT INTO students (name, group_name) VALUES
> ('Иван Петров', 'ИС-21'),
> ('Анна Смирнова', 'ИС-21');
> SQL

PC@Unknown UCRT64 ~/git-practice (feature/insert-data)
$ git add insert_data.sql
warning: in the working copy of 'insert_data.sql', LF will be replaced by CRLF the next time Git touches it

PC@Unknown UCRT64 ~/git-practice (feature/insert-data)
$ git commit -m "Добавлен скрипт наполнения таблицы"
[feature/insert-data 95fbb6f] Добавлен скрипт наполнения таблицы
 1 file changed, 3 insertions(+)
 create mode 100644 insert_data.sql

PC@Unknown UCRT64 ~/git-practice (feature/insert-data)
$ git push -u origin feature/insert-data
remote: Repository not found.
fatal: repository 'https://github.com/ryndinpavel2901-art/git-practice.git/' not found

PC@Unknown UCRT64 ~/git-practice (feature/insert-data)
$ git switch main
Switched to branch 'main'

PC@Unknown UCRT64 ~/git-practice (main)
$ git pull
remote: Repository not found.
fatal: repository 'https://github.com/ryndinpavel2901-art/git-practice.git/' not found

PC@Unknown UCRT64 ~/git-practice (main)
$ ls
git log --oneline --graph
README.md  create_table.sql  debug.log  notes.txt  secret.txt
git log --oneline --graph
git log --oneline --graph

PC@Unknown UCRT64 ~/git-practice (main)
$ git log --oneline --graph
* 519df98 (HEAD -> main) Добавлен .gitignore
* 4ee39d8 Добавлены README, заметки и SQL-скрипт

PC@Unknown UCRT64 ~/git-practice (main)
$
