User@DESKTOP-64EMC0D MINGW64 ~
$ cd Desktop

User@DESKTOP-64EMC0D MINGW64 ~/Desktop
$ mkdir Azumbrado_IT120_Act1

User@DESKTOP-64EMC0D MINGW64 ~/Desktop
$ cd Azumbrado_IT120_Act1

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1
$ touch Profile.txt Education.txt Background.txt Readme.txt Test.py

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1
$ git init
Initialized empty Git repository in C:/Users/User/Desktop/Azumbrado_IT120_Act1/.gi
t/

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (master)
$ git add .

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (master)
$ git commit -m "Initial Commit"
[master (root-commit) 39a48a4] Initial Commit
 5 files changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 Background.txt
 create mode 100644 Education.txt
 create mode 100644 Profile.txt
 create mode 100644 Readme.txt
 create mode 100644 Test.py

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (master)
$ git branch Azumbrado_B1

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (master)
$ git branch Azumbrado_B2

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (master)
$ git branch Azumbrado_B3

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (master)
$ git branch Azumbrado_B4

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (master)
$ git branch
  Azumbrado_B1
  Azumbrado_B2
  Azumbrado_B3
  Azumbrado_B4
* master

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (master)
$ git add .

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (master)
$ git commit -m "Initial Commit"

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (master)
$ git checkout Azumbrado_B1
Switched to branch 'Azumbrado_B1'

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B1)
$ git status
On branch Azumbrado_B1
nothing to commit, working tree clean

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B1)
$ git merge master
Updating 39a48a4..af6d6a1
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 55 +++++++++++++++++++++++++++++++++++++++++++++++++++++++
 Test.py        |  3 +++
 5 files changed, 70 insertions(+)

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B1)
$ git add Profile.txt

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B1)
$ git add Readme.txt

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B1)
$ git commit -m "New insertion in this file"

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B1)
$ git checkout Azumbrado_B2
Switched to branch 'Azumbrado_B2'

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B2)
$ git merge master
Updating 39a48a4..af6d6a1
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 55 +++++++++++++++++++++++++++++++++++++++++++++++++++++++
 Test.py        |  3 +++
 5 files changed, 70 insertions(+)

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B2)
$ git checkout Azumbrado_B1 -- Readme.txt

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B2)
$ git add Education.txt

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B2)
$ git add Readme.txt

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B2)
$ git commit -m "New insertion in this file"

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B2)
$ git checkout Azumbrado_B3
Switched to branch 'Azumbrado_B3'

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B3)
$ git merge master
Updating 39a48a4..af6d6a1
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 55 +++++++++++++++++++++++++++++++++++++++++++++++++++++++
 Test.py        |  3 +++
 5 files changed, 70 insertions(+)

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B3)
$ git rm Test.py
rm 'Test.py'

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B3)
$ git checkout Azumbrado_B2 -- Readme.txt

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B3)
$ git add Background.txt

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B3)
$ git add Readme.txt

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B3)
$ git commit -m "New insertion in this file"

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B3)
$ git checkout Azumbrado_B4
Switched to branch 'Azumbrado_B4'

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B4)
$ git merge master
Updating 39a48a4..af6d6a1
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 55 +++++++++++++++++++++++++++++++++++++++++++++++++++++++
 Test.py        |  3 +++
 5 files changed, 70 insertions(+)

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B4)
$ git rm Test.py
rm 'Test.py'

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B4)
$ git checkout Azumbrado_B3 -- Readme.txt

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B4)
$ git add Readme.txt

User@DESKTOP-64EMC0D MINGW64 ~/Desktop/Azumbrado_IT120_Act1 (Azumbrado_B4)
$ git commit -m "New insertion in this file"
