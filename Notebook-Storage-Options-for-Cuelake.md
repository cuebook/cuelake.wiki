### Github
Go to file `/zeppelin/conf/zeppelin-site.xml` and add
```xml
<property>
  <name>zeppelin.notebook.git.remote.access-token</name>
  <value>ghp_yKH9q9fCqQWwgD0BX0l8Cg1KLm2U0Rul</value>     <!-- REPLACE WITH YOUR TOKEN -->
  <description>from https://github.com/settings/tokens</description>
</property>

<property>
  <name>zeppelin.notebook.git.remote.origin</name>
  <value>org.apache.zeppelin.notebook.repo.GitHubNotebookRepo</value>
  <description>notebook persistence layer implementation</description>
</property>
```

``` bash
cd /zeppelin
git clone <your repo> notebook
cd notebook
```

For auto push on commit:
Go to your local repo, in the `.git/hooks` folder, and create a `post-commit` file and add:

```bash
#!/bin/sh
git push origin master
```
make it executable `chmod +x post-commit`

