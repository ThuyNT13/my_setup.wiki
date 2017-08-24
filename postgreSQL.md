Install postgreSQL
---

Get packages:

```bash
sudo apt-get install postgresql libpq-dev
```

Install gem:

```bash
gem install pg
```

Check that postgreSQL installed:

```bash
pg -V
```

Setup PostgreSQL user role
---

 For whatever reasons, it wasn't auto-created when I set up *postgreSQL* so I had to do it manually. To start off, sudo to *su* (Superuser/root) and as superuser access *postgres*:

```bash
user@ $ sudo su
root@ # su postgres
```

From *postgres* command prompt, enter code to create user:
```bash
postgres@ $ createuser thuy -d -s -r
```

Exit from *postgres* and from *su*:

```bash
postgres@ $ exit
root@ # exit
```

PostgreSQL code explanation:
- **-d** = *can create new databases* 
- **-s** = *superuser* 
- **-r** = *can create new roles*)

Note that you will most certainly want superuser privileges in order to disable *referential integrity* and other issues that can pop up.

---

References
---
- [How to use roles and manage grant permissions in postgreSQL](https://www.digitalocean.com/community/tutorials/how-to-use-roles-and-manage-grant-permissions-in-postgresql-on-a-vps--2)
