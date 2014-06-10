The default installation of LogicPull comes with an `admin` user for logging into the system. This user should be deleted once the necessary user accounts have been added.

```
$ mongo LogicPull
$ db.users.remove({id:1})
```