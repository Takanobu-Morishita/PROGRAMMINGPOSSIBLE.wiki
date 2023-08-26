https://teratail.com/questions/128129
 
(base) rei@ZukkaBook PROGRAMMINGPOSSIBLE-4 % git rm --cached ./rails_docker_app   

(base) rei@ZukkaBook PROGRAMMINGPOSSIBLE-4 % git submodule
//ここでサブモジュールがないことを確認
(base) rei@ZukkaBook PROGRAMMINGPOSSIBLE-4 % ls
README.md               rails_docker_app
(base) rei@ZukkaBook PROGRAMMINGPOSSIBLE-4 % ls rails_docker_app 
Dockerfile              Rakefile                config.ru               log                     tmp
Gemfile                 app                     db                      public                  vendor
Gemfile.lock            bin                     docker-compose.yml      storage
README.md               config                  lib                     test
//しっかりファイルがあることを確認
(base) rei@ZukkaBook PROGRAMMINGPOSSIBLE-4 % git add rails_docker_app/*

(base) rei@ZukkaBook PROGRAMMINGPOSSIBLE-4 % git commit -m "Add contents of rails_docker_app as regular files"

[main 62daab5] Add contents of rails_docker_app as regular files
 69 files changed, 1240 insertions(+)
 create mode 100644 rails_docker_app/Dockerfile
 create mode 100644 rails_docker_app/Gemfile
 create mode 100644 rails_docker_app/Gemfile.lock
.....
(base) rei@ZukkaBook PROGRAMMINGPOSSIBLE-4 % git status         
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        rails_docker_app/.DS_Store
        rails_docker_app/.gitattributes
        rails_docker_app/.gitignore
        rails_docker_app/.ruby-version

nothing added to commit but untracked files present (use "git add" to track)
(base) rei@ZukkaBook PROGRAMMINGPOSSIBLE-4 % git push origin main
Enumerating objects: 80, done.
Counting objects: 100% (80/80), done.
Delta compression using up to 8 threads
Compressing objects: 100% (63/63), done.
Writing objects: 100% (79/79), 19.99 KiB | 3.33 MiB/s, done.
Total 79 (delta 2), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (2/2), done.
To https://github.com/Takanobu-Morishita/PROGRAMMINGPOSSIBLE.git
   a8ad489..62daab5  main -> main