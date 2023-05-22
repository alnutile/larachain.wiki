For simplicity sake I use Forge to manage many database. When done setting up a Database server Postgres v15 I just run as root

```bash
apt update
apt install postgresql-15-pgvector
```

then 
```bash
sudo -u postgres psql -d YOUR_DB_NAME
CREATE EXTENSION vector;
```

If that does not work try:

The command `sudo apt-get install postgresql-server-dev-15` is for installing the PostgreSQL development package, which includes header files and libraries necessary to compile PostgreSQL and extensions. 

It doesn't install the `pgvector` extension. `pgvector` (as of my knowledge cutoff in September 2021) needs to be built from source and then installed.

Here's a recap on how to do that:

1. Install dependencies:

   ```bash
   sudo apt-get install git gcc postgresql-server-dev-15 libpq-dev
   ```

2. Clone the `pgvector` repository and build the extension:

   ```bash
   git clone https://github.com/ankane/pgvector.git
   cd pgvector
   make
   sudo make install
   ```

After these steps, you should be able to find `pgvector.control` and `pgvector--*.sql` in the directory `/usr/share/postgresql/15/extension/`, which are the files needed to install the `pgvector` extension in a PostgreSQL database.

Finally, log into your PostgreSQL database and run the SQL command to enable the extension:

```sql
CREATE EXTENSION pgvector;
```

