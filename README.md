root@ubuntu:~$ git config --global user.name "Nguyen Van A" 
root@ubuntu:~$ git config --global user.email "nguyenvana@example.com"
root@ubuntu:~$ git config --global init.defaultBranch main
root@ubuntu:~$ mkdir du-an-gitignore
root@ubuntu:~$ cd du-an-gitignore
root@ubuntu:~/du-an-gitignore$ git init
Initialized empty Git repository in /root/du-an-gitignore/.git/
root@ubuntu:~/du-an-gitignore$ echo "Nhat ky loi he thong > app.log
> 
> ^C
root@ubuntu:~/du-an-gitignore$ echo "Nhat ky loi he thong" > app.log
root@ubuntu:~/du-an-gitignore$ echo "Du lieu tam thoi" > temp.tmp
root@ubuntu:~/du-an-gitignore$ echo "Ma nguon chinh" > app.js
root@ubuntu:~/du-an-gitignore$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        app.js
        app.log
        temp.tmp

nothing added to commit but untracked files present (use "git add" to track)
root@ubuntu:~/du-an-gitignore$ echo "*.log >> .gitignore
> ^C
root@ubuntu:~/du-an-gitignore$ echo "*.log" >> .gitignore
root@ubuntu:~/du-an-gitignore$ echo "*.tmp" >> .giitgnore
root@ubuntu:~/du-an-gitignore$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .giitgnore
        .gitignore
        app.js
        temp.tmp

nothing added to commit but untracked files present (use "git add" to track)
root@ubuntu:~/du-an-gitignore$ cat << 'EOF' > .gitignore 
> ^C
root@ubuntu:~/du-an-gitignore$ echo "Nhat ky he thong bat buoc theo doi" > important.log
root@ubuntu:~/du-an-gitignore$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .giitgnore
        .gitignore
        app.js
        temp.tmp

nothing added to commit but untracked files present (use "git add" to track)
root@ubuntu:~/du-an-gitignore$ git status -s
?? .giitgnore
?? .gitignore
?? app.js
?? temp.tmp
root@ubuntu:~/du-an-gitignore$ echo "" >> .gitignore
root@ubuntu:~/du-an-gitignore$ echo "# Tep bien moi truong chua thong tin nhay cam" >> .gitignore
root@ubuntu:~/du-an-gitignore$ echo ".env" >> .gitignore
root@ubuntu:~/du-an-gitignore$ echo "*.key" >> .gitignore
root@ubuntu:~/du-an-gitignore$ echo "# Tep rac do he dieu hanh tu dong tao" >> .gitignore
root@ubuntu:~/du-an-gitignore$ echo ".DS_store" >> .gitignore
root@ubuntu:~/du-an-gitignore$ echo "Thumbs.db" >> .gitignore 
root@ubuntu:~/du-an-gitignore$ echo "DB_HOST=localhost" > .env.example  
root@ubuntu:~/du-an-gitignore$ echo "DB_PORT=5432" >> .env.example 
root@ubuntu:~/du-an-gitignore$ echo "API_KEY=your_api_key_here" >> .env.example 
root@ubuntu:~/du-an-gitignore$ echo "DB_PASSWORD=secret_password_123" > .env 
root@ubuntu:~/du-an-gitignore$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .env.example
        .giitgnore
        .gitignore
        app.js
        temp.tmp

nothing added to commit but untracked files present (use "git add" to track)
root@ubuntu:~/du-an-gitignore$ echo "SECRET_TOKEN=xyz789" > secrets.txt
root@ubuntu:~/du-an-gitignore$ git add secrets.txt
root@ubuntu:~/du-an-gitignore$ git commit -m "Lo commit tep secrets vao he thong"
[main (root-commit) 7d7b357] Lo commit tep secrets vao he thong
 1 file changed, 1 insertion(+)
 create mode 100644 secrets.txt
root@ubuntu:~/du-an-gitignore$ git rm --cached secrets.txt
rm 'secrets.txt'
root@ubuntu:~/du-an-gitignore$ echo "secrets.txt" >> .gitignore
root@ubuntu:~/du-an-gitignore$ git add .gitignore
root@ubuntu:~/du-an-gitignore$ git commit -m "Huy theo doi secrets.txt va cap nhat .gitignore"
[main 4c2f11c] Huy theo doi secrets.txt va cap nhat .gitignore
 2 files changed, 9 insertions(+), 1 deletion(-)
 create mode 100644 .gitignore
 delete mode 100644 secrets.txt
root@ubuntu:~/du-an-gitignore$ git rm -r --cached .
rm '.gitignore'
root@ubuntu:~/du-an-gitignore$ git add . 
root@ubuntu:~/du-an-gitignore$ git commit -m "Lam sach toan bo idex de ap dung .gitignore moi"
[main 67b2abf] Lam sach toan bo idex de ap dung .gitignore moi
 4 files changed, 6 insertions(+)
 create mode 100644 .env.example
 create mode 100644 .giitgnore
 create mode 100644 app.js
 create mode 100644 temp.tmp
root@ubuntu:~/du-an-gitignore$ git check-ignore -v app.log 
.gitignore:1:*.log      app.log
root@ubuntu:~/du-an-gitignore$ git check-ignore -v .env
.gitignore:4:.env       .env
root@ubuntu:~/du-an-gitignore$ git check-ignore -v secrets.txt
.gitignore:9:secrets.txt        secrets.txt
root@ubuntu:~/du-an-gitignore$ echo "Error log" > logs/error.log 
bash: logs/error.log: No such file or directory
root@ubuntu:~/du-an-gitignore$ echo "Access log" > logs/access.log
bash: logs/access.log: No such file or directory
root@ubuntu:~/du-an-gitignore$ echo "Keep log" > logs/keep.log
bash: logs/keep.log: No such file or directory
root@ubuntu:~/du-an-gitignore$ echo "logs/*.log" >> .gitignore
root@ubuntu:~/du-an-gitignore$ echo  

root@ubuntu:~/du-an-gitignore$ echo "!logs/keep.log" >> .gitignore
bash: !logs/keep.log: event not found
root@ubuntu:~/du-an-gitignore$ git status -s
 M .gitignore
root@ubuntu:~/du-an-gitignore$ echo '{"port": 8080}' > config.json
root@ubuntu:~/du-an-gitignore$ git add config.json
root@ubuntu:~/du-an-gitignore$ git commit -m "Add config.json"
[main bbc4fef] Add config.json
 1 file changed, 1 insertion(+)
 create mode 100644 config.json
root@ubuntu:~/du-an-gitignore$ echo "config.json" >> .gitignore
root@ubuntu:~/du-an-gitignore$ git rm --cached config.json
rm 'config.json'
root@ubuntu:~/du-an-gitignore$ git add .gitignore 
root@ubuntu:~/du-an-gitignore$ git commit -m "Untrack config.json and update .gitignore" 
[main 50e3f90] Untrack config.json and update .gitignore
 2 files changed, 2 insertions(+), 1 deletion(-)
 delete mode 100644 config.json
root@ubuntu:~/du-an-gitignore$ git check-ignore -v config.json
.gitignore:11:config.json       config.json
root@ubuntu:~/du-an-gitignore$ 
