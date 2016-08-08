Dependencies [git](https://git-scm.com/downloads) and [vagrant](https://www.vagrantup.com/)

# Ubuntu
```bash
git clone git@github.com:unkindest/ng2-typescript-atom.git
cd ng2-typescript-atom
vagrant up --provider virtualbox
vagrant ssh
make


```
# Windows 10
install 
[xming](https://sourceforge.net/projects/xming/) and [git](https://git-scm.com/downloads)

1. run xming
2. Open git bash

```bash
git clone https://github.com/unkindest/ng2-typescript-atom.git
cd ng2-typescript-atom
vagrant up --provider virtualbox
DISPLAY=localhost:0 vagrant ssh
make


```
